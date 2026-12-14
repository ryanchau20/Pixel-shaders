# Pixel Shaders

Pixel-art shaders, written for [Shadertoy](https://www.shadertoy.com/new) in my free time.
They are inspired by DaFluffyPotato's video *Pixel Planet Shader with No Geometry!*
([@DaFluffyPotato](https://www.youtube.com/@DaFluffyPotato)).

Every shader paints its whole frame in one fragment shader. There is no mesh, no texture
and no vertex data. The planet shaders get their look from three steps:

1. The fragment snaps to a square block of `PIXEL_SIZE` pixels (4 px by default).
2. Light is cut into a small number of steps (`LIGHT_BANDS`), so the disc has flat bands.
3. A Bayer 4x4 threshold spreads each step boundary over one block, so the gradient reads
   as a stable dither instead of a hard stair.

All the tuning values are `const` at the top of each file.

## Shaders

| File | What it draws |
| --- | --- |
| [`Gas_giant.glsl`](Gas_giant.glsl) | Ringed gas giant. Seven latitude bands, a storm oval, night side, and a ring set from 1.35 to 2.20 planet radii with 14 bands and gaps. The rings drop a shadow on the disc. |
| [`Planet shader.glsl`](Planet%20shader.glsl) | Earth-like planet. Oceans, shallow water, lowland and highland come from fBm terrain; clouds turn at their own speed; an atmosphere ring glows at the rim; the axis tilts 18°. |
| [`Star.glsl`](Star.glsl) | Boiling star surface with limb darkening, a corona that reaches 0.45 star radii, and flares. |
| [`galaxy.glsl`](galaxy.glsl) | Two-arm spiral, tilted 55° and rolled 25°. Dust lanes cut the arms; pink star-forming knots sit on the arm pixels. |
| [`Tesseract`](Tesseract) | Raymarched 4D hypercube. The 16 vertices rotate through the fourth dimension and project back to 3D; near parts are cyan, far parts are magenta. |

The first four are pixel shaders. The tesseract is not: its `PIXEL_SIZE` is 1 by default, and
`POSTERIZE` and `DITHER` are there if you want a flat, stippled look instead.

## Running a shader

1. Open [shadertoy.com/new](https://www.shadertoy.com/new).
2. Paste the file into the **Image** tab.
3. Press the play button to compile.

`iTime` drives all motion. `iResolution` sets the block grid, so the blocks stay the same
size in pixels at any window size. No channels are used, so you do not need to load any
textures.

Two shaders also read the mouse:

- `Planet shader.glsl` — drag left and right to spin the surface and the clouds.
- `Tesseract` — X orbits the camera; Y sets the pitch while the button is held.

## Notes

- The palette is built with a `HEX(0x......)` macro that uses `>>` and `&`. Shadertoy
  compiles GLSL ES 3.00, so this works. A WebGL 1 port (three.js `ShaderMaterial`, ES 1.00)
  has no bit shifts, and the macro must become plain `vec3` literals.
- Each file repeats the small helpers (`hash31`, `vnoise`, `fbm`, `bayer4`). A shader here
  is one self-contained block of code, so it can be pasted into Shadertoy on its own.
- The sky in every file is the same near-black `#05060d`, with a sparse twinkling starfield
  on a hash per block.

## Credits

The idea and the starting point come from DaFluffyPotato's *Pixel Planet Shader with No
Geometry!*. These files are my own versions of that idea: different bands, palettes,
storm, ring algebra, terrain, corona and the 4D cube.
