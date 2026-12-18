---
layout: default
title: Large Scale Voxel Terrain Generation and Rendering
parent: Extra Chapter
nav_order: 50
---

The original blog post is on [Brickadia Devlog #9: Large Scale Terrain Generation](https://brickadia.com/blog/devlog-9-large-scale-terrain-generation/). Read the original blog post for the full article, with all of the images and videos.

<iframe src="https://store.steampowered.com/widget/2199420/" frameborder="0" width="646" height="190" style="max-width: 100%;"></iframe>

<video autoplay muted loop playsinline width="100%">
    <source src="https://static.brickadia.com/resources/2026-12-17%2018-34-45%20Brickadia%20(edit%201)-sdr.mp4" type="video/mp4">
</video>

# Intro
I've been working with Brickadia for a few years in my off time, and helped with the creation of this terrain system. It implements many of the features this blog has, like the draw indirect logic seen in the GPU-driven chapter. This game is made in Unreal Engine, but we have forked it extensively to implement new rendering logic and backends.

I wrote the blog post above on the Brickadia website, but there are a couple of extra technical details I can talk about in here that fit the vkguide blog audience better.

The terrain system is fully custom; we are using nothing from Unreal Engine on it, other than the rest of the deferred renderer. It does not use Nanite, and instead renders through our own draw indirect paths to draw vegetation and the brick-based look.

# Voxel-Impostors for LOD vegetation
The Brickadia terrain has a very high amount of placed trees. Using the full detail brick-based rendering, even through indirect GPU-driven renderers, is still simply far too many triangles. The LODs work through a voxel draw system, in a way, a more evolved one vs the ones seen in the Ascendant project. We tried various approaches, and benchmarked them properly to find what's the best one in practice. Note that we are using the Unreal Engine deferred path, so our pixel shaders have to output a GBuffer and thus overdraw is a rather serious concern.

## Experiment 1, full-tree raytraced voxel
Because the trees are voxels, and we are trying to lower the amount of triangles, there is nothing that has fewer triangles than just rendering 1 quad for the whole tree, and raytracing the voxels fully in the pixel shader.

This approach did in fact lower the amount of triangles a lot, but it came at a big cost. The overdraw for a full tree is massive. In a forest scenario, where there is a lot of overdraw, the much heavier pixel shader raytracing harmed perf, so this wasn't the most optimal approach.

## Experiment 2, 4x4x4 raytraced voxel chunks
So what if we remove the acceleration structures, and instead just pack a 4x4x4 voxel chunk into a single u64? Then we can do simple DDA and our memory is incredibly cheap because it's only 1 load. A tree now becomes multiples of these chunks, which have less overall overdraw.

While this was faster than the experiment 1, this was still not the fastest way. When testing these shaders on a PS5 devkit, which has very accurate GPU timing information, we found that overdraw and pixel shader dispatches still were too expensive. In fact, this approach would win or lose vs full-tree raytracing depending on the scene, as from a horizontal "tree canopy" view it ended up having more overdraw. 

In both experiments 1 and 2, a big problem was the GPU being unable to early-z test the result. We were modifying depth, so the GPU couldn't skip quite as well as normal. But here comes the 3rd approach, which was the winning experiment. We no longer modify depth; instead we splat quads.

## Experiment 3, multi-quad splatter
A render path where we had 3 quads per voxel was completely unviable; too many triangles. But we can skip a bit if we instead do a 4x4x4 chunk of voxels within up to 12 quads.
This approach splits the chunk into cards, with each card covering 4x4 voxels. In the pixel shader, a single bit check is done against the u64 opacity mask, and we then discard() the pixel or not, with alpha-tested geometry. This proved to be the fastest system. While overdraw is not truly that solved, it helped a lot because at least depth testing worked better.

This image shows the result, on the minimum vegetation quality setting. If you zoom in, you will see that the trees become voxels. It's not easy to see, they blend very well. In higher settings the draw distance is multi-kilometer huge.
![Tree LODs]({{site.baseurl}}/diagrams/brickadia/tree_lods.webp)

# Dual-pass HZB GPU Culling
Both the bricks for the terrain and the vegetation work in a fully indirect GPU-driven pipeline with a dual-pass HZB cull.

The cull pass for the vegetation first begins by launching 1 compute shader per tree, and culling that. After the trees, we have an expansion step where we cull on a per-voxel-chunk basis. The final result is a list of those 4x4x4 chunks of voxels in an SSBO, which the renderer can draw either through Multidraw Indirect or Mesh Shaders.

For the terrain and static geometry/constructions, there is only 1 pass. We already store the bricks in clusters of maybe 30-50 bricks per cluster. The bricks have various possible shapes, like cubes, ramps, or even a frog brick. Each cluster vertex data samples from a global data array that contains the meshes of every brick we have, so 1 cluster can have 30 brick types and it does not matter. After culling, we have a list of clusters. These are, again, either rendered through draw indirect or mesh shaders, depending on the GPU.

The dual pass first will draw the objects that drew last frame, then it creates a depth pyramid from that partial result, and then does the culling a second pass to render the objects that missed being rendered from the first pass. This happens within 1 frame, so the culling is completely solid and has no holes/1 frame lag like normal Unreal Engine culling does.

We found out that on Steam Deck, mesh shaders would improve geometry performance by up to 30%. On Nvidia cards we also saw big wins. We did not test on Intel GPUs, so they go with fallback paths.

If you own an ancient GPU that's not a problem. We have fallback paths even for DirectX 11. In that case, the game renders using normal instanced draws. Those machines will run the vegetation and terrain systems on the low quality preset, so their raw geometry output will be much lower than on high settings. We made sure that even on those machines, the draw paths still go fast and it's playable.

Here is the final result, maxed out, showing terrain generation and vegetation up to the horizon. The fancy clouds are Ultra Dynamic Sky, and the general lighting setup is Unreal Engine itself.
![Terrain]({{site.baseurl}}/diagrams/brickadia/terrain_shot.webp)


If you want to see more about it, especially in regard to game features and the procedural generation systems, that's on the other blog. 
[Read the full devlog on the Brickadia blog](https://brickadia.com/blog/devlog-9-large-scale-terrain-generation/).

The update that brings this to the game comes up December 19th. If you find it interesting, grab it!

{% include comments.html term="Brickadia Terrain Blogpost Comments" %}
