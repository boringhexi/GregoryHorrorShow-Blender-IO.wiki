Welcome to the blender3d_GregoryHorrorShow wiki!

## How to use

First use [ghs-tools](https://github.com/boringhexi/ghs-tools) to extract files from the game:

1. Run `ghs_filestm_unpack.py -v FILE.STM` to unpack the EU version's FILE.STM contents.
   - The resulting folder will be named `GHS_EU_FILE_STM`.
2. Then, use `ghs_modelmeta_extract.py [path_to_executable]` on the EU version executable file.
   - The EU version executable file is named `SLES_519.33`.
   - This will extract `###.ghs` files into the existing `GHS_EU_FILE_STM` folder structure.

Then use this Blender addon to import the resulting .ghs, .map-pm2, or .pm2 files into Blender.
- **.ghs**: characters, room props
- **.map-pm2**: rooms
- **.pm2**: model parts
  - Usually you don't import these directly. Rather the addon imports them behind the scenes (from a nearby folder in the case of .ghs, or from inside the .map-pm2 file in the case of map-pm2).
  - However, some models can only be imported via pm2 files (such as objects found on the ground).
  - Textures need to be loaded manually. See [this answer](#problems-and-solutions-in-no-particular-order).


## Problems and solutions, in no particular order

### I imported .pm2 files directly. Why are they invisible in Blender's textured view modes?

Because their textures aren't imported yet. (Textures are automatically imported with .ghs and .map-pm2 files, but not if you import the .pm2 files by themselves.)

1. Go to the Shading tab
2. In the Outliner (list of objects in the current scene, on the right side), chose the mesh you wish to texture
3. Some nodes should appear below in the Shader Editor below
4. Look for the Image Texture node. It has an Open button that will let you choose a texture.

### Some animations look weird, is this a bug?

See [this list of known animation oddities](https://github.com/boringhexi/blender3d_GregoryHorrorShow/issues/1). If it isn't one of those, it might be a bug, so please let me know.


