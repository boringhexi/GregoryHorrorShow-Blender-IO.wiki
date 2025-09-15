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
  - The default import option for `GHS animation` is `Easy animation viewer`, don't change it.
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


## Some animations look weird, is this a bug?

See [this list of known animation oddities](https://github.com/boringhexi/blender3d_GregoryHorrorShow/issues/1). If it isn't one of those, it might be a bug, so please let me know.


## I imported .pm2 files directly. Why are they invisible in Blender's textured view modes?

By default, textures are not imported when .pm2 files are imported directly, but there is an advanced option to get around this.

In the import options, open the Advanced panel, and among the advanced options you will see `PM2 texture directory`. Paste in the absolute path to the directory containing the textures, then import the .pm2 files.


## Why isn't Catherine's syringe displaying correctly?
This is a consequence of alpha transparency sorting. Long story short, the PS2 is doing something differently than Blender and there isn't much I can do about it.

However, there is a workaround we can do which will get us 99% of the way there.
### Blender 4.2+
1. Import Catherine's syringe.
2. In the Outliner panel at the top right, do a search for `0x020_ds_blend`.
3. Select the material (red checkered circle) that appears in the list. Under Material Settings, change its Blend Mode to Dithered.

To get to Material Settings, use the Properties Editor panel at the bottom right. Click the icon of a red checkered sphere (you may need to hover your mouse over the icons and scroll down to see it). Hover your mouse over the Properties panel and scroll down until you see Settings. 

(Or better yet, if you want smoother number outlines instead of the slightly grainy dither effect, you can use a Shader Node setup to replicate Blender 4.1's Alpha Clip mode. See the *Mask* section under https://docs.blender.org/manual/en/latest/addons/import_export/scene_gltf2.html#alpha-modes)

### Blender 4.1 and earlier
1. Import Catherine's syringe.
2. In the Outliner panel at the top right, do a search for `0x020_ds_blend`.
3. Select the material (red checkered circle) that appears in the list. Under Material Settings, change its Blend Mode to Alpha Clip.

To get to Material Settings, use the Properties Editor panel at the bottom right. Click the icon of a red checkered sphere (you may need to hover your mouse over the icons and scroll down to see it). Hover your mouse over the Properties panel and scroll down until you see Settings. 


## The ghs_unmatched folder, or: Is it just me or are there some missing .ghs files?

So, the game does not make it obvious which .ghs file matches with which models (a .ghs file does not contain models, so the models have to come from somewhere). To find a match between a .ghs file and its models, one must specially hack and observe the game.

Currently there are over sixty unmatched .ghs files. Among them are probably Gregory Mama attack effects, some characters' Horror Show effects, etc...

Also, some .ghs files are unused and have no models to go with them. These ones will never be matched to models.
