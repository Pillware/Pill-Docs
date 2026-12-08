# The software renderer

## Summary

The software renderer, `pill_software_renderer`, draws the render frame on the processor, one triangle at a time, into an **RGB565 framebuffer** at the display's resolution. It links no graphics library and no windowing library, so it runs on an embedded device with no GPU, such as an ESP32 driving a small display.

It reads the same render frame as the GPU renderer and fills it with the same shared code, so the same project draws on both. What changes is how much it can afford. An embedded device config's **render profile** decides which shading tiers, which kinds of pass and how much memory the renderer may use. Outside an embedded device, the same renderer runs as a preview of the embedded device, with its display frame enlarged into a window.

This page assumes you have read [How each update is drawn](frame_drawing.md). [Why rendering is split into crates and renderers](renderers_split.md#what-is-a-render-profile) explains render profiles and the capability check.

## At a glance

```text
  render(frame, assets)
        │
  1. nothing to draw? ──────────── minimized, or no camera for the display: Skipped
  2. pick the framebuffer ──────── with double buffering, the one not being sent
  3. the camera's matrices ─────── at the display's aspect ratio, not the window's
  4. size the offscreen targets ── only those the render profile has memory for
  5. clear, then run the chain
        │   geometry pass ──────── every instance, rasterized and depth-tested
        │   fullscreen pass ────── its shader once per pixel, if it has generated code
        │   skybox pass ────────── per pixel, or a clear colour, as the profile allows
  6. the UI, then debug lines and labels
        │
        ▼
  RGB565 framebuffer ──► display_frame ──► a window (preview)
                                     └─► the project's display output (embedded device)
```

## Why does a second renderer exist?

So that a project can run on an embedded device that has no GPU. An embedded device like the ESP32 has a few hundred kilobytes of RAM, no graphics hardware and, on some chips, no floating point unit. wgpu cannot run there.

The software renderer implements the same renderer contract as the GPU renderer and names the same data crate, so a project does not change to move between them. It needs nothing an embedded device lacks:

- **no graphics library and no window**: it writes pixels into its own buffer;
- **no build script**: it builds for any target Rust builds for;
- **no allocation per triangle or per pixel**: its big buffers are sized once.

In a window it serves a second purpose: it shows what the embedded device will draw, at the embedded device's resolution, without flashing an embedded device.

## How does it draw a triangle?

Every geometry pass draws every instance of the render frame. There is no batching and no sort key: the depth buffer decides what is visible, so the order instances arrive in does not change the picture.

For each instance, the rasterizer:

1. **transforms each vertex once**, from the mesh into world and clip space, and shares it between the triangles that use it;
2. **clips each triangle at the camera's near side** and drops the parts behind it;
3. **culls back faces**, following the pass's cull mode and the material's `double_sided` slot;
4. **walks the covered rows**. A triangle is convex, so the pixels it covers on one row are one unbroken run. The run's ends come from where the three edges cross the row, and every pixel inside it is drawn without testing the edges again;
5. **tests and writes depth** in a 16-bit depth buffer, stepping depth along the run as a fixed-point integer;
6. **writes the colour** as packed RGB565.

**Why this much care?** On a core without a floating point unit, every float operation is a library call of about 340 ns. The pixel loop of an untextured triangle therefore does no floating point work at all, and depth is stepped as an integer.

**Lighting** uses the same light block as the GPU renderer: every directional light the scene declares, plus the summed ambient term. The flat tier shades each triangle once, from its face normal, with Lambert lighting and no specular highlight. The face is shaded from the side the camera sees, so a mesh whose winding points inward still draws lit.

## What are shading tiers?

A **shading tier** says how often the renderer runs a material's shader. More often looks better and costs more.

| Tier        | The shader runs                      | Looks like                                                    | Costs                               |
| ----------- | ------------------------------------ | ------------------------------------------------------------- | ----------------------------------- |
| `flat`      | once per triangle, from its face     | faceted: each triangle one colour (texture still applies)     | one dot product per triangle        |
| `gouraud`   | once per corner, blended across      | smooth shading, no sharp highlights                           | three shader runs per triangle      |
| `per_pixel` | once per covered pixel               | normal maps, toon ramps, specular highlights                  | one shader run per pixel            |

The tier a material draws at comes from three places:

1. **The material asks** through its `software_tier` slot: the cheapest tier it still looks right at. A material that does not ask uses the renderer's tier.
2. **The render profile caps it.** An embedded device without a floating point unit allows only `flat` and `gouraud`.
3. **The renderer's own tier** is the profile's `default_tier`. A material the plan does not name never draws finer than it.

The renderer applies these three rules itself, wherever it runs. The capability check also plans each material's tier at build time and reports it; the shipped image carries that plan, and the renderer follows it, so the check and the draw agree (see [What does the capability check do?](renderers_split.md#what-does-the-capability-check-do)).

> **Example:** a material sets `software_tier` to per pixel, because it has a normal map. On an ESP32-S3 embedded device, which allows all three tiers, the plan keeps it at per pixel. On an ESP32-C6, which allows only `flat` and `gouraud`, the check caps it to Gouraud (`tier_capped`) and the build prints a warning; if the build sets `on_unsupported: refuse`, the build stops instead. The plan names Gouraud for that material, so the embedded device draws it at Gouraud even when the profile's `default_tier` is `flat`. A material the plan does not name still draws at the default.

## How do shaders run on the processor?

As Rust code generated from the shader's WGSL. A GPU runs WGSL itself, but a processor needs ordinary compiled code, and an embedded device cannot carry a shader compiler.

```text
 HLSL source ──slangc──► WGSL ──pill_shader_translator (naga, on your machine)──► Rust module
                                                                                   │
                                                  compiled into the renderer ◄─────┘
                                                  calls pill_shader_runtime for vec4, dot, pow, ...
```

- **`pill_shader_translator`** reads a shader's WGSL with naga and writes a Rust module from it. It runs on the developer's machine only. Its tests compare the generated files byte for byte, so the committed code is exactly what the translator writes.
- **`pill_shader_generated`** holds the generated modules of the four built-in shaders: unlit, lambert, toon and simple lit. A shader is found by its asset's name, so a draw can pick the code for its material's shader.
- **`pill_shader_runtime`** is what generated code calls: vector and matrix types, `dot`, `normalize`, `pow`, texture sampling, sRGB conversion. Every maths function comes from `libm`, and sums are added in a fixed order, so a shader gives **the same bits on every platform**. A picture must not change because one platform's `pow` differs in the last few bits.

The translator also works out how often each expression has to run: once per draw, per instance, per vertex or per pixel. An expression's rate is the highest rate among the values it reads, so anything computed from an interpolated value belongs to the pixel. The generated code is written from that analysis.

A shader that reads derivatives (`dpdx`, `dpdy`) cannot be shaded one pixel at a time, because a derivative is a difference to the neighbouring pixel. Those shaders are shaded in 2x2 blocks, the way a GPU does, with the block's four pixels available to each other.

**What if a shader has no generated code?** The draw falls back to the flat tier, which shades from the material's base colour, its base colour texture and the lights.

### Can a project's own shader run on the software renderer?

Not on an embedded device yet. The capability check marks a material that uses a project's own shader with the `project_shader_to_default` fallback, which is allowed by default, and the material draws without its shader, at the flat tier. The fallback's name tells the build log why.

In a development run, the `interpreter` build option can run some of them (see the next section).

### What does the interpreter add?

The interpreter runs a shader from its WGSL text, on the processor, without generated code. It exists for live editing in development.

A built-in's generated code only matches the text it was generated from. Edit the built-in shader, and the generated code is out of date until someone runs the translator again. With the interpreter on, a built-in whose text changed is parsed and evaluated from its new text instead, so the edit shows up without a build. A project's own shader can run through it too, when its vertex stage is the shared default one, because the renderer knows that stage's inputs.

The interpreter parses WGSL with naga, and an embedded device must never carry naga. So it is a **build option**, off by default:

```yaml
modules:
  pill_software_renderer:
    build:
      interpreter: true
```

That turns on the renderer's `interpreter` cargo feature, which links the `pill_dev_interpreter` crate.

### Why is the software renderer's folder made of several crates?

Because an embedded device must compile only what it runs, and two of the crates link naga. Each crate sits in `modules/extensions/rendering/pill_software_renderer/modules/runtime/`:

| Crate                            | Folder                      | What it is                                                     | In an embedded device build                             |
| -------------------------------- | --------------------------- | -------------------------------------------------------------- | -------------------------------------------- |
| `pill_software_renderer`         | `runtime/core`              | the renderer: rasterizer, tiers, targets, texture cache, UI    | yes                                          |
| `pill_software_renderer_profile` | `runtime/profile`           | the render profile, the fallbacks and the check's logic        | yes                                          |
| `pill_shader_runtime`            | `runtime/shader_runtime`    | the maths generated shaders call; `no_std`, `libm` only        | yes                                          |
| `pill_shader_generated`          | `runtime/shader_generated`  | the built-in shaders as generated Rust                         | yes                                          |
| `pill_dev_interpreter`           | `runtime/dev_interpreter`   | runs a shader from its WGSL text; links naga                   | no: only with the `interpreter` build option |
| `pill_shader_translator`         | `runtime/shader_translator` | the translator and the `pill_shader_check` command; links naga | no: a tool on your machine                   |

`pill_shader_runtime` is also its own crate so that generated code can depend on it without depending on the renderer. A bundle's generated code links it the same way the built-ins do.

## How are textures stored?

As packed RGB565 copies, converted once per content version, not once per update. A 256x256 colour texture is 128 KiB in RGB565, so converting it every update would cost more than drawing with it.

- **RAM or flash.** Each texture is placed in RAM or left on the flash side of the profile's texture RAM budget, by size, unless its own `.meta` names a placement. A texture on flash is sampled from its stored bytes.
- **Filtering.** Nearest-neighbour at the base level, or bilinear at a level of the mip chain, as the profile's `filtering` allows.
- **Mip chains.** Built once per content version, only when the profile asks for them, and only for textures in RAM. A chain is a third of the base picture again, and a texture on flash is sampled at its base level.
- **Only colour and normal textures** are converted. An environment texture holds half-float texels and is never a material's colour map.
- **sRGB.** Texels are stored sRGB-encoded, as the file and the display both are. Sampling decodes them to linear light for lighting, and writing the display encodes them again.

The cache is keyed by asset key, which includes the asset's generation, so a slot reused for a new texture never reads the old texels. `invalidate_assets` only empties this cache: meshes are read from the asset store every update, so nothing else needs to be forgotten.

## Can it run a pass chain?

Yes, within what the render profile allows. The software renderer installs no pipeline of its own. It draws whatever chain the project selected, or the built-in chain when the project selected nothing: one geometry pass that draws every instance through its own material.

| Pass kind    | What the software renderer does                                                                                      |
| ------------ | -------------------------------------------------------------------------------------------------------------------- |
| `Geometry`   | rasterizes every instance into the pass's target, with the pass's cull and depth settings. A scaled geometry pass is refused, because it could not share the depth buffer. |
| `Fullscreen` | runs the pass's shader once per pixel of its target, if the shader has generated code. Any other fullscreen pass is reported once and skipped, so post-processing shaders such as bloom do not run yet. |
| `Skybox`     | draws the sky per pixel where the profile's `skybox` allows it; otherwise wipes the target to a clear colour (`skybox_to_clear_colour`). |

**Offscreen targets** hold `RGBA8` or `RGBA16F` pixels, sized from the display and the scale of the pass that names them, in the format the profile allows. A profile with no offscreen memory allocates none, and the pass that wanted one is reported once instead of failing the update.

## How do the pixels reach a screen?

Through `PillRenderer::display_frame`, which returns the finished pixels: packed RGB565, row-major from the top-left, borrowed from the renderer's own buffer, so showing them copies nothing. Where they go next depends on the frontend.

**In a window**, the player's display blit widens each pixel to 32-bit colour and stretches the picture over the window, so a 240x240 frame appears as a sharp enlargement. It calls Windows' GDI `StretchDIBits` directly rather than through a crate.

**Why no graphics crate for the blit?** A windowing or graphics crate added to a renderer, or anywhere in the host's dependency graph, changes the dependencies every module build resolves. The engine's shared DLLs would then differ between the host and the modules, and a module could no longer load. On a platform with no blit, the frames are still drawn and logged, but the window stays blank.

**In the browser**, `pill_web` widens each pixel to RGBA bytes and draws them into a canvas at the display's size, which it then stretches over the page's canvas without smoothing. It logs `[web] showing the renderer's frames on the canvas` once, at the first frame, and `[web] the renderer's frames cannot be shown on the canvas` once instead when the blit cannot be made, such as when another kind of context already holds the canvas.

**On an embedded device**, there is no window. The project inserts a `DisplayOutputSlot` resource holding its own display driver, and the player hands each finished frame to it. The project owns the output because it chose the display and wired it, so the player names no display, no bus and no SDK. The output declares what differs from one display to the next:

- **The byte order** its display reads a pixel in. The ST7789 reads the high byte first, while the ESP32 stores a `u16` low byte first. The renderer stores its pixels in the display's order, so the driver sends the frame's memory as it is, by DMA, without swapping every pixel.
- **Whether a frame is still being sent** when `begin_present` returns. An output that can send by DMA starts the transfer and returns, and the player waits in `finish_present` only when the renderer is about to draw into the same pixels again.
- **Whether a frame can go out in bands** (`strip_rows`). A display that can set its row window takes the frame one band at a time, so it reads one band while the processor copies the next.

With **double buffering**, the renderer alternates between two framebuffers, so the frame it hands out is never the one the display is still reading. The render profile's `double_buffering` decides whether a second buffer exists, and where: see [How does the software renderer use the render profile?](renderers_split.md#how-does-the-software-renderer-use-the-render-profile).

### How large is the display?

On an embedded device, the display is the size of the `DisplayOutputSlot` the project registered. Everywhere else, it starts at 240x240, the ST7789 display the first embedded device build targets, and the project's `engine.display_size` setting changes it. A value that is not two positive whole numbers is ignored, so a typo leaves the default display rather than a buffer with no pixels. The render profile's `max_resolution` still caps the surface.

The window's size never changes the display. Resizing the window only stretches the same frame, which is what a preview needs: the picture looks the same on the display and in a 960x960 window.

## How much memory does it use?

| What                       | Cost                                                    | At 240x240           |
| -------------------------- | ------------------------------------------------------- | -------------------- |
| the framebuffer            | `width * height * 2` bytes of RGB565                     | 112.5 KiB            |
| the depth buffer           | `width * height * 2` bytes of 16-bit depth               | 112.5 KiB            |
| a second framebuffer       | the same as the first, only with double buffering        | 112.5 KiB            |
| a cached texture in RAM    | `width * height * 2` bytes, plus a third for a mip chain | depends on the texture |
| an offscreen target        | `width * height * 4` in `RGBA8`, `* 8` in `RGBA16F`      | 225 KiB in `RGBA8`   |

The framebuffer and the depth buffer are allocated at start-up, and both must fit in one unbroken run of free memory. That is what the profile's `surface_budget_bytes` describes, and what the capability check measures at `max_resolution`.

## How do I see what it is doing?

The renderer fills the same `RenderMetrics` as the GPU renderer, plus counters a GPU does not need:

- **`sections`**: the parts of the draw it timed, in order: clearing the buffer, the scene, the UI and the debug lines. A frontend logs each one as a section of the frame breakdown.
- **`triangles`**: the triangles the rasterizer took in.
- **`pixels_visited`**, **`pixels_covered`**, **`pixels_written`**: the pixels the pixel loop looked at, the ones inside a triangle, and the ones that passed the depth test. With exact spans, visited equals covered; a gap between them is wasted work.

On an embedded device, the player adds its own sections around the draw: waiting for the display, the draw, and handing the frame over. On an embedded device those three set the frame rate.

To run the renderer's own example project in a window, from the repository root:

```powershell
$env:PILL__ENGINE__DISPLAY_SIZE = "240,280"
python devops/tools/pill.py run modules/extensions/rendering/pill_software_renderer/examples/embedded_device_display
```
```cmd
set PILL__ENGINE__DISPLAY_SIZE=240,280
python devops/tools/pill.py run modules/extensions/rendering/pill_software_renderer/examples/embedded_device_display
```
```bash
export PILL__ENGINE__DISPLAY_SIZE="240,280"
python devops/tools/pill.py run modules/extensions/rendering/pill_software_renderer/examples/embedded_device_display
```

The same value can be written as `engine.display_size: [240, 280]` in `project_settings.yaml`. A shipped build bakes it at build time, so a program reads no environment variable for it at runtime.

`embedded_device_display` is a complete project, a textured quad, a light, a UI panel and debug lines, that enables `pill_rendering` and `pill_software_renderer` and nothing else.

## Where does each part live?

All paths below are inside `modules/extensions/rendering/pill_software_renderer/modules/runtime/` unless they start with `modules/`.

| What                                                   | Where                                                                                   |
| ------------------------------------------------------ | --------------------------------------------------------------------------------------- |
| The crate root and its memory notes                    | `runtime/core/src/pill_software_renderer.rs`                                            |
| The `PillRenderer` implementation and the display size   | `runtime/core/src/renderer.rs`                                                          |
| The `rendering` system                                 | `runtime/core/src/frame.rs`                                                             |
| The rasterizer and the flat tier                       | `runtime/core/src/rasterizer.rs`                                                        |
| The Gouraud and per-pixel tiers                        | `runtime/core/src/shaded.rs`                                                            |
| Reading a material's slots                             | `runtime/core/src/materials.rs`                                                         |
| The framebuffer and RGB565 packing                     | `runtime/core/src/framebuffer.rs`                                                       |
| The texture cache                                      | `runtime/core/src/texture_cache.rs`                                                     |
| Offscreen targets; the sky's cube                      | `runtime/core/src/targets.rs`, `runtime/core/src/cubemap.rs`                            |
| The UI and the debug lines                             | `runtime/core/src/ui.rs`, `runtime/core/src/debug_draw.rs`                              |
| The interpreter's use in a draw                        | `runtime/core/src/interpret.rs`                                                         |
| The module settings and the `interpreter` build option | `runtime/core/src/settings.rs`, `runtime/core/Cargo.toml`                               |
| The render profile                                     | `runtime/profile/src/lib.rs`                                                            |
| The shader maths                                       | `runtime/shader_runtime/src/`                                                           |
| The built-in shaders as Rust                           | `runtime/shader_generated/generated/`                                                   |
| The translator and `pill_shader_check`                 | `runtime/shader_translator/src/`                                                        |
| The interpreter                                        | `runtime/dev_interpreter/src/`                                                          |
| The window blit                                        | `modules/hosting/pill_player/src/frame_blit.rs`                                         |
| Drawing for an embedded device's display                            | `modules/hosting/pill_player/src/display_rendering.rs`                                    |
| The display output a project registers                   | `modules/rendering/pill_renderer_api/src/display_output.rs`                               |
| Each embedded device config's render profile                            | `modules/frontends/pill_embedded/res/embedded_device_configs/<name>/pill_software_renderer.yaml` |

## Where to read next

- [Why rendering is split into crates and renderers](renderers_split.md#what-is-a-render-profile): render profiles and the capability check.
- [Embedded device builds](../configurations/targets/embedded_device_target.md): how an embedded device build is made, and how a frame reaches the display.
- [Rendering resources](rendering_resources.md): materials, slots and shaders from the data side.
