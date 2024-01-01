In no particular order.

## I used `ghs-tools` to extract everything, including the .ghs files. Now I've got a folder full of numbers and I have no idea where anything is.

See [[Extracted contents of EU FILE.STM]]

## I imported .pm2 files directly. Why are they invisible in Blender's textured view modes?

Because their textures aren't imported yet. (Textures are automatically imported with .ghs and .map-pm2 files, but not if you import the .pm2 files by themselves.)

1. Go to the Shading tab
2. In the Outliner (list of objects in the current scene, on the right side), find the mesh you wish to texture (orange triangle icon). Expand it to show the Mesh data block (green triangle), then expand that to show any Materials (red checkered circles).
3. Click on a Material
4. Some nodes should appear below in the Shader Editor below
5. Look for the Image Texture node. It has an Open button that will let you choose a texture.
6. Repeat for any other Materials in the mesh.

## Animated models look blocky/polygonal with sharp creases as they animate

It stems from a Blender limitation...
- Vertex animations are supposed to use 2 sets of vertex positions (start and end) and 2 sets of normals (start and end).
- Blender supports vertex animations (vertex position start and end) but only 1 set of custom normals (start)
- Since normals control shading and smoothing, meshes become inaccurately shaded as they animate from beginning to end

There is sort of a way around this (merge vertices and use Blender's automatic normals with auto-smoothing). If there's enough demand, I'll make it an option you can choose before importing.

(Note to those hoping to upload to The Models Resource: You're stuck with the blocky models, as merging vertices modifies the geometry, which is against the rules for their model uploads)


## Some animations look weird, is this a bug?

See [this list of known animation oddities](https://github.com/boringhexi/blender3d_GregoryHorrorShow/issues/1). If it isn't one of those, it might be a bug, so please let me know.

## vertex colors
TODO

## ghs_unmatched
TODO

## using Blender as an animation viewer
TODO