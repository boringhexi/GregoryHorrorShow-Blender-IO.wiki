In no particular order.

## I imported .pm2 files directly. Why are they invisible in Blender's textured view modes?

Because their textures aren't imported yet. (Textures are automatically imported with .ghs and .map-pm2 files, but not if you import the .pm2 files by themselves.)

1. Go to the Shading tab
2. In the Outliner (list of objects in the current scene, on the right side), chose the mesh you wish to texture
3. Some nodes should appear below in the Shader Editor below
4. Look for the Image Texture node. It has an Open button that will let you choose a texture.

## Some animations look weird, is this a bug?

See [this list of known animation oddities](https://github.com/boringhexi/blender3d_GregoryHorrorShow/issues/1). If it isn't one of those, it might be a bug, so please let me know.