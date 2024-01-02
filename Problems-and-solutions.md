In no particular order.


## I used `ghs-tools` to extract everything, including the .ghs files. Now I've got a folder full of numbers and I have no idea where anything is.

See [[Extracted contents of EU FILE.STM]]

## How can I use Blender as an animation viewer?

First, set up a new Workspace tab to use as your animation viewer.
1. Right-click the Animation tab and hit Duplicate.
  - You can rename this new tab if you want by double-clicking it. I chose "Anim Viewer".
2. Change the left panel to Nonlinear Animation.
  - The button in the top-left corner of the left panel controls Editor Type (it will say so when you hover your mouse over it). Click it, and from the drop-down choose Nonlinear Animation.
3. While hovering your mouse over the left panel, hit the <kbd>N</kbd> key
  - This gets rid of the sidebar that blocks everything.
4. If you quit Blender, you'll have to do this all over again the next time you open Blender. To prevent this, go to File &rarr; Defaults &rarr; Save Startup File and confirm.


Now, to play an animation:
1. Import an animated .ghs model if you haven't already. The left panel will fill up with orange bars. Each bar is an animation.
  - The default import option for `GHS animation` is `NLA Tracks`, don't change it.
2. Activate an animation: Next to the animation you wish to play, click the star so it turns white.
3. Set the playback range so it loops correctly: Click the orange bar of the animation you wish to play. It will become surrounded with a white dashed line. Now hit <kbd>Ctrl</kbd> + <kbd>Alt</kbd> + <kbd>P</kbd>, and a red shaded "border" of sorts will appear around the orange bar.
4. Now hit <kbd>Space</kbd> to play or pause the animation.

### Customizing the animation view

To show textures:
- With your mouse hovering over the 3D Viewport, hit the <kbd>Z</kbd> key and choose "Material Preview".
- You can also use the toolbar at the top of the 3D Viewport. With your mouse over hovering over the toolbar, scroll down with your mouse wheel. Then click any of the 4 sphere buttons at the far right.

To hide the bones (long gray triangle-looking things):
- With your mouse hovering over the 3D Viewport, hit <kbd>Shift</kbd> + <kbd>Alt</kbd> + <kbd>Z</kbd>. This will hide everything except the model itself.
- You can also use the toolbar at the top of the 3D Viewport. With your mouse over hovering over the toolbar, scroll down with your mouse wheel. Then click the button that looks like 2 overlapping circles, one white and one black (it will say "Show Overlays" when you hover over it).

## Animated models look blocky/polygonal with sharp creases as they animate

It stems from a Blender limitation...
- Vertex animations are supposed to use 2 sets of vertex positions (start and end) and 2 sets of normals (start and end).
- Blender supports vertex animations (vertex position start and end) but only 1 set of custom normals (start)
- Since normals control shading and smoothing, meshes become inaccurately shaded as they animate from beginning to end

There is sort of a way around this (merge vertices and use Blender's automatic normals with auto-smoothing). If there's enough demand, I'll make it an option you can choose before importing.

(Note to those hoping to upload to The Models Resource: You're stuck with the blocky models, as merging vertices modifies the geometry, which is against the rules for their model uploads)


## Some animations look weird, is this a bug?

See [this list of known animation oddities](https://github.com/boringhexi/blender3d_GregoryHorrorShow/issues/1). If it isn't one of those, it might be a bug, so please let me know.


## I imported .pm2 files directly. Why are they invisible in Blender's textured view modes?

Because their textures aren't imported yet. (Textures are automatically imported with .ghs and .map-pm2 files, but not if you import the .pm2 files by themselves.)

1. Go to the Shading tab
2. In the Outliner (list of objects in the current scene, on the right side), find the mesh you wish to texture (orange triangle icon). Expand it to show the Mesh data block (green triangle), then expand that to show any Materials (red checkered circles).
3. Click on a Material
4. Some nodes should appear below in the Shader Editor below
5. Look for the Image Texture node. It has an Open button that will let you choose a texture.
6. Repeat for any other Materials in the mesh.


## Vertex colors, or: Why isn't the inside of Mummy Dog's pill showing?
TODO


## The ghs_unmatched folder, or: Is it just me or are there some missing .ghs files?
TODO
