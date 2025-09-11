For creating 2D sprites and art arrangements I've created some helpful starter files.

## Automatic Bayer Matrix Dithering

There are no good solutions for 1-bit bayer matrix dithering as a filter in image editing and painting software.
So I've created a setup in Krita to handle this.
-> https://github.com/JulienKaspar/PlayJam8/tree/main/workfiles/bayer_matrix_setup

<img width="2879" height="1919" alt="image" src="https://github.com/user-attachments/assets/2b54f43a-3876-4a72-bc8b-ee97b226b95f" />

This file uses the native 400x240 pixel resolution and colors the artwork to a similar appearance as the Playdate screen.
Saving images out with these colors will still be correctly interpreted by the Playdate.

Any painted layers in the "artwork to clone" group will be dithered and converted to what you see. Even textured brush strokes.

## Sprite Arrangement File

I've also created a test file for placing sprites and various other artworks in a Blender scene. This should help with visualizing the origin points of images and sprites and where their coordinates should be in the code.
-> https://github.com/JulienKaspar/PlayJam8/blob/main/workfiles/art_coordinates.blend

<img width="2880" height="1920" alt="image" src="https://github.com/user-attachments/assets/73adebe1-11e5-46e4-97e0-32765e5bcc3d" />

The Blender file uses one unit (meter) as an equivalent to one pixel. Snapping to Increments is already enabled and will help to place images correctly on the Grid. 

When importing new images, use the Add menu with `Shift A` and choose "Image" -> "Mesh Plane".
Then make sure to tick some import options to import them correctly:
- Shader = Emission
- Render Method = Blended
- Interpolation = Closest
- Size Mode = Pixels per Blender Unit
- Definition = 100

Ideally save this as a new "Operator Preset" at the top of the import options.