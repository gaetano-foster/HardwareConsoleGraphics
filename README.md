# Hardware Accelerated Console Graphics

![Voxel terrain demo rendered](https://github.com/user-attachments/assets/8c9827a2-33a1-43df-9e7d-19ed04d36ab1)

*Voxel terrain demo (`minecraft` branch). Every "pixel" is a character cell in a Windows console window.*

## Overview
A C framework that renders real-time 3D graphics to the Windows console. Scenes are drawn
with OpenGL 3.3 to an offscreen render target, then each pixel is converted to a console
cell, either a true-color block or an ASCII glyph. The renderer is configured through
`cmd_render.cfg`. The included demo lets you fly a camera around a textured cube.

## Requirements
- Windows 10/11, 64-bit only (it is built on the Win32 console API)
- Visual Studio 2022 (v17+) to build from source, or download the prebuilt exe from [Releases](../../releases)
  
## Configuration (cmd_render.cfg)
The config file sets up global variables used by the renderer. Options include:

`columns: <0-255>` sets the number of columns of glyphs, AKA the width of the console.

`rows: <0-255>` sets the number of rows of glyphs, AKA the height of the console.

`width: <0-255>` sets the width of the font in pixels.

`height: <0-255>` sets the height of the font in pixels.

`hud: <0 or 1>` defines whether the hud message should be displayed (used for FPS in the sample program).

`renderer: <0 or 1>` sets the rendering mode. 0 = true color and 1 = ascii.

`mask: <0x00-0xF0>` sets the bit mask applied to each color channel in true color mode. 0xF0 discards the 4 least significant bits of each channel, reducing the number of possible colors and improving rendering performance.

`palette: "<string>"` sets the characters to be used by the ascii renderer.

`blue/green/red/intense: <0-255>` sets the threshold for when a pixel should have its corresponding color attribute.

## Dependencies

* [SDL2](https://github.com/libsdl-org/SDL)
* [assimp](https://github.com/assimp/assimp)
* [cglm](https://github.com/recp/cglm)
* [glad-3.3](https://glad.dav1d.de/)
* [stb_image](https://github.com/nothings/stb)

## Usage
Documentation is spread throughout the code in comments (mostly in the header files) for how the framework is to be used by the user. Here is a brief overview of how this framework is meant to be used:

```c
/// --snip--
/// Note: error checking is omitted for clarity
/// Initialization:
configure("cmd_render.cfg"); // set the global configuration variables
conscr_init(); // open the command line window and initialize opengl context
// initialize object
object_t sample = {
  .mesh = mesh_load("res/sample.obj"),
  .shader = shader_compile(VERT_SOURCE, FRAG_SOURCE),
  .texture = texture_load("res/sample.jpg")
};
object_init(&sample);
object_setpos(&sample, (vec3) { 0.0f, 0.0f, -1.0f });
// configure camera
struct camera_config_t config = {
	.x = -0.5,
	.y = 0,
	.z = -0.5,
	.pitch = 0,
	.yaw = 0,
	.roll = 0,
	.fov = 90,
	.aspect = (float)S_WIDTH / (float)S_HEIGHT
};
camera_init(config);
/// --snip--
/// Render Loop:
render_target_bind();
// draw
glClearColor(0.0f, 0.0f, 0.0f, 0.0f);
glClear(GL_COLOR_BUFFER_BIT | GL_DEPTH_BUFFER_BIT);
object_draw(&sample);
conscr_render();
conscr_renderhud();
// swap buffers
conscr_swap();
/// --snip--
/// Clean Up:
mesh_cleanup(sample.mesh);
shader_cleanup(sample.shader);
texture_cleanup(sample.texture);
conscr_destroy();
```


