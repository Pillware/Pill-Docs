# The software renderer

## Summary

The software renderer, `pill_software_renderer`, draws the render frame on the processor, one triangle at a time, into an **RGB565 framebuffer** at the display's resolution. It links no graphics library and no windowing library, so it runs on an embedded device with no GPU, such as an ESP32 driving a small display.

It reads the same render frame as the GPU renderer and fills it with the same shared code, so the same project draws on both. What changes is how much it can afford. On an embedded device, a **software renderer config** decides which shading methods, which kinds of pass and how much memory the renderer may use. A **capability check** compares the project with that config before the build compiles anything, so the picture the build reports is the picture the device draws. Outside an embedded device, the same renderer runs as a preview of the embedded device, with its display frame enlarged into a window.

This page assumes you have read [How each update is drawn](frame_drawing.md). It explains how the renderer draws first, then the config and the check that limit it on an embedded device.

## At a glance

```text
  render(frame, assets)
        │
  1. nothing to draw? ──────────── minimized, or no camera for the display: Skipped
  2. pick the framebuffer ──────── with double buffering, the one not being sent
  3. the camera's matrices ─────── at the display's aspect ratio, not the window's
  4. size the offscreen targets ── only those the software renderer config has memory for
  5. clear, then run the chain
        │   geometry pass ──────── every instance, rasterized and depth-tested
        │   fullscreen pass ────── its shader once per pixel, if it has generated code
        │   sky pass ───────────── the background colour: no panorama is drawn yet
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

::: warning A sky or a post-processing profile changes nothing here
The software renderer puts neither the scene's `SkyComponent` nor its `PostProcessingComponent` into the render frame, and the host does not warn about either, because both renderers report the same component list (see [What warns about components the renderer ignores?](renderers_split.md#what-warns-about-components-the-renderer-ignores)). The `FogComponent` does apply, with its fixed `color`.
:::

## How does it draw a triangle?

Every geometry pass draws every instance of the render frame. There is no batching and no sort key: the depth buffer decides what is visible, so the order instances arrive in does not change the picture.

For each instance, the rasterizer:

1. **transforms each vertex once**, from the mesh into world and clip space, and shares it between the triangles that use it;
2. **clips each triangle at the camera's near side** and drops the parts behind it;
3. **culls back faces**, following the pass's cull mode and the material's `double_sided` slot;
4. **walks the covered rows**. A triangle is convex, so the pixels it covers on one row are one unbroken run. The run's ends come from where the three edges cross the row, and every pixel inside it is drawn without testing the edges again;
5. **tests and writes depth** in a 16-bit depth buffer, stepping depth along the run as a fixed-point integer;
6. **writes the colour** as packed RGB565.

::: details Why this much care?
On a core without a floating point unit, every float operation is a library call of about 340 ns. The pixel loop of an untextured triangle therefore does no floating point work at all, and depth is stepped as an integer.
:::

**Lighting** uses the same light block as the GPU renderer: up to four directional lights, plus the summed ambient term. **Fog** uses the fog's own `color`, because this renderer has no sky to take a horizon colour from. The flat shading method shades each triangle once, from its face normal, with Lambert lighting and no specular highlight. The face is shaded from the side the camera sees, so a mesh whose winding points inward still draws lit.

## What are shading methods?

A **shading method** says how often the renderer runs a material's shader. More often looks better and costs more.

| Shading method | The shader runs                  | Looks like                                                | Costs                          |
| -------------- | -------------------------------- | --------------------------------------------------------- | ------------------------------ |
| `flat`         | once per triangle, from its face | faceted: each triangle one colour (texture still applies) | one dot product per triangle   |
| `gouraud`      | once per corner, blended across  | smooth shading, no sharp highlights                       | three shader runs per triangle |
| `per_pixel`    | once per covered pixel           | normal maps, toon ramps, specular highlights              | one shader run per pixel       |

The shading method a material draws at comes from three places:

1. **The material asks** through its `software_shading_method` slot: the cheapest shading method it still looks right at. A material that does not ask uses the renderer's shading method.
2. **The software renderer config caps it.** An embedded device without a floating point unit allows only `flat` and `gouraud`.
3. **The renderer's own shading method** is the config's `default_shading_method`. A material the plan does not name never draws finer than it.

The renderer applies these three rules itself, wherever it runs. The capability check also plans each material's shading method at build time and reports it; the shipped image carries that plan, and the renderer follows it, so the check and the draw agree (see [What does the capability check do?](#what-does-the-capability-check-do)).

> **Example:** a material sets `software_shading_method` to per pixel, because it has a normal map. On an ESP32-S3 embedded device, which allows all three shading methods, the plan keeps it at per pixel. On an ESP32-C6, which allows only `flat` and `gouraud`, the check caps it to Gouraud (`shading_method_capped`) and the build prints a warning; if the build sets `on_unsupported: refuse`, the build stops instead. The plan names Gouraud for that material, so the embedded device draws it at Gouraud even when the config's `default_shading_method` is `flat`. A material the plan does not name still draws at the default.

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

**What if a shader has no generated code?** The draw falls back to the flat shading method, which shades from the material's base colour, its base colour texture and the lights.

### Can a project's own shader run on the software renderer?

Not on an embedded device yet. The capability check marks a material that uses a project's own shader with the `project_shader_to_default` fallback, which is allowed by default, and the material draws without its shader, at the flat shading method. The fallback's name tells the build log why.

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

That turns on the renderer's `interpreter` cargo feature, which links the `pill_dev_interpreter` crate. The crate embeds the cooked WGSL of the four stages it compares, so building it also runs the shader cook: `slangc` has to be on your `PATH` ([How are shaders compiled?](../../user_guide/rendering/rendering.md#how-are-shaders-compiled)).

### Why is the software renderer's folder made of several crates?

Because an embedded device must compile only what it runs, and two of the crates link naga. Each crate sits in `modules/extensions/rendering/pill_software_renderer/modules/runtime/`:

| Crate                           | Folder                      | What it is                                                            | In an embedded device build                  |
| ------------------------------- | --------------------------- | --------------------------------------------------------------------- | -------------------------------------------- |
| `pill_software_renderer`        | `runtime/core`              | the renderer: rasterizer, shading methods, targets, texture cache, UI | yes                                          |
| `pill_software_renderer_config` | `runtime/config`            | the software renderer config, the fallbacks and the check's logic     | yes                                          |
| `pill_shader_runtime`           | `runtime/shader_runtime`    | the maths generated shaders call; `no_std`, `libm` only               | yes                                          |
| `pill_shader_generated`         | `runtime/shader_generated`  | the built-in shaders as generated Rust                                | yes                                          |
| `pill_dev_interpreter`          | `runtime/dev_interpreter`   | runs a shader from its WGSL text; links naga                          | no: only with the `interpreter` build option |
| `pill_shader_translator`        | `runtime/shader_translator` | the translator and the `pill_shader_check` command; links naga        | no: a tool on your machine                   |

`pill_shader_runtime` is also its own crate so that generated code can depend on it without depending on the renderer. A bundle's generated code links it the same way the built-ins do.

`pill_software_renderer_config` is its own crate because three different programs need the config, and only one of them is the renderer:

- the **software renderer** follows the config while it draws;
- **`pill_shader_check`** runs on the developer's machine and links naga, which an embedded device must never carry;
- the **shipping bundle** writes the config as Rust values the embedded device's image builds.

The config crate links neither naga nor the renderer, so the check can use it without pulling in the renderer, and the renderer can use it without pulling in naga. It also keeps the config out of the renderer contract: the contract carries the render frame, and the config belongs to the one renderer that draws under it.

## How are textures stored?

As packed RGB565 copies, converted once per content version, not once per update. A 256x256 colour texture is 128 KiB in RGB565, so converting it every update would cost more than drawing with it.

- **RAM or flash.** Each texture is placed in RAM or left on the flash side of the config's texture RAM budget, by size, unless its own `.meta` names a placement. A texture on flash is sampled from its stored bytes.
- **Filtering.** Nearest-neighbour at the base level, or bilinear at a level of the mip chain, as the config's `filtering` allows.
- **Mip chains.** Built once per content version, only when the config asks for them, and only for textures in RAM. A chain is a third of the base picture again, and a texture on flash is sampled at its base level.
- **Only colour and normal textures** are converted. An environment texture holds half-float texels and is never a material's colour map.
- **sRGB.** Texels are stored sRGB-encoded, as the file and the display both are. Sampling decodes them to linear light for lighting, and writing the display encodes them again.

The cache is keyed by asset key, which includes the asset's generation, so a slot reused for a new texture never reads the old texels. `invalidate_assets` only empties this cache: meshes are read from the asset store every update, so nothing else needs to be forgotten.

## Can it run a pass chain?

Yes, within what the software renderer config allows. The software renderer installs no pipeline of its own. It draws whatever chain the project selected, or the built-in chain when the project selected nothing: one geometry pass that draws every instance through its own material.

| Pass kind    | What the software renderer does                                                                                                                                                                                                                                            |
| ------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `Geometry`   | rasterizes every instance into the pass's target, with the pass's cull and depth settings. A scaled geometry pass is refused, because it could not share the depth buffer.                                                                                                 |
| `Fullscreen` | runs the pass's shader once per pixel of its target, if the shader has generated code. Any other fullscreen pass is reported once and skipped, so post-processing shaders such as bloom do not run yet.                                                                    |
| `Sky`        | wipes the target to the frame's background colour (`sky_to_clear_colour`), unless the config's `sky` is `per_pixel` and its `pass_kinds` include `Sky`. Then it runs like a fullscreen pass, but no sky shader has generated code yet, so it is reported once and skipped. |

**Offscreen targets** hold `RGBA8` or `RGBA16F` pixels, sized from the display and the scale of the pass that names them, in the format the config allows. A config with no offscreen memory allocates none, and the pass that wanted one is reported once instead of failing the update.

## How do the pixels reach a screen?

Through `PillRenderer::display_frame`, which returns the finished pixels: packed RGB565, row-major from the top-left, borrowed from the renderer's own buffer, so showing them copies nothing. Where they go next depends on the frontend.

**In a window**, the player's display blit widens each pixel to 32-bit colour and stretches the picture over the window, so a 240x240 frame appears as a sharp enlargement. It calls Windows' GDI `StretchDIBits` directly rather than through a crate.

On a platform with no blit, the frames are still drawn and logged, but the window stays blank.

::: details Why no graphics crate for the blit?
A windowing or graphics crate added to a renderer, or anywhere in the host's dependency graph, changes the dependencies every module build resolves. The engine's shared DLLs would then differ between the host and the modules, and a module could no longer load.
:::

**In the browser**, `pill_web` widens each pixel to RGBA bytes and draws them into a canvas at the display's size, which it then stretches over the page's canvas without smoothing. It logs `[web] showing the renderer's frames on the canvas` once, at the first frame, and `[web] the renderer's frames cannot be shown on the canvas` once instead when the blit cannot be made, such as when another kind of context already holds the canvas.

**On an embedded device**, there is no window. The project inserts a `DisplayOutputSlot` resource holding its own display driver, and the player hands each finished frame to it. The project owns the output because it chose the display and wired it, so the player names no display, no bus and no SDK. The output declares what differs from one display to the next:

- **The byte order** its display reads a pixel in. The ST7789 reads the high byte first, while the ESP32 stores a `u16` low byte first. The renderer stores its pixels in the display's order, so the driver sends the frame's memory as it is, by DMA, without swapping every pixel.
- **Whether a frame is still being sent** when `begin_present` returns. An output that can send by DMA starts the transfer and returns, and the player waits in `finish_present` only when the renderer is about to draw into the same pixels again.
- **Whether a frame can go out in bands** (`strip_rows`). A display that can set its row window takes the frame one band at a time, so it reads one band while the processor copies the next.

With **double buffering**, the renderer alternates between two framebuffers, so the frame it hands out is never the one the display is still reading. The software renderer config's `double_buffering` decides whether a second buffer exists, and where: see [How does the software renderer use the config?](#how-does-the-software-renderer-use-the-config).

### How large is the display?

On an embedded device, the display is the size of the `DisplayOutputSlot` the project registered. Everywhere else, it starts at 240x240, the ST7789 display the first embedded device build targets, and the project's `engine.display_size` setting changes it. A value that is not two positive whole numbers is ignored, so a typo leaves the default display rather than a buffer with no pixels. The software renderer config's `max_resolution` still caps the surface.

The window's size never changes the display. Resizing the window only stretches the same frame, which is what a preview needs: the picture looks the same on the display and in a 960x960 window.

## How much memory does it use?

| What                    | Cost                                                     | At 240x240             |
| ----------------------- | -------------------------------------------------------- | ---------------------- |
| the framebuffer         | `width * height * 2` bytes of RGB565                     | 112.5 KiB              |
| the depth buffer        | `width * height * 2` bytes of 16-bit depth               | 112.5 KiB              |
| a second framebuffer    | the same as the first, only with double buffering        | 112.5 KiB              |
| a cached texture in RAM | `width * height * 2` bytes, plus a third for a mip chain | depends on the texture |
| an offscreen target     | `width * height * 4` in `RGBA8`, `* 8` in `RGBA16F`      | 225 KiB in `RGBA8`     |

The framebuffer and the depth buffer are allocated at start-up, and both must fit in one unbroken run of free memory. That is what the config's `surface_budget_bytes` describes, and what the capability check measures at `max_resolution`.

## What is a software renderer config?

A **software renderer config** describes what the software renderer may draw on one embedded device: which shading methods, which kinds of pass, which texture features, and how much memory the renderer may use. The capability check and the renderer on the embedded device read the same config, so the build and the embedded device agree on the answer.

Only the software renderer follows one. The GPU renderer takes its limits from the GPU it opened. The `standalone` build target names no embedded device config, so a standalone build carries no config, and the software renderer keeps its own defaults there.

A config is plain data, and nothing asks the hardware. The numbers live in the embedded device's own software renderer file, `pill_software_renderer.yaml`, beside its ESP-IDF settings under `modules/frontends/pill_embedded/res/embedded_device_configs/<name>/`. That file is the raw input; the config is what the settings resolver reads out of it, with the project's and the build target's choices applied. The build, the development host, the capability check and the shipping bundle all read one resolution of it:

```text
 embedded_device_configs/<name>/pill_software_renderer.yaml
        + the project's and the build target's choices
        │
        ▼
 the settings resolver ──► the software renderer config
        │
        ├──► pill_shader_check ──► the report, and resolved_plan.json
        │
        └──► the shipping bundle ──► the config, built into the image
                                     (the plan picks the shaders to compile and each material's shading method)
                                             │
                                             ▼
                                     the software renderer follows the config and the plan
```

| Embedded device config folder | Shading methods | Offscreen targets | Second framebuffer     |
| ----------------------------- | --------------- | ----------------- | ---------------------- |
| `esp32_c6_devkitc_1_n8`       | flat, Gouraud   | none              | none                   |
| `xiao_esp32c6`                | flat, Gouraud   | none              | none                   |
| `xiao_esp32s3`                | all three       | none              | strips in internal RAM |
| `xiao_esp32s3_psram`          | all three       | RGBA8, in PSRAM   | a whole one in PSRAM   |

> **Example:** the ESP32-C6 has no floating point unit, so its file allows only the two cheaper shading methods and no offscreen target:
>
> ```yaml
> # No floating point unit, so a material is shaded once per triangle or once per
> # vertex, never once per pixel.
> shading_methods: [flat, gouraud]
> default_shading_method: flat
> pass_kinds: [Geometry]
> offscreen_formats: []
> offscreen_memory: unavailable
> texture_ram_budget_bytes: 8192
> double_buffering: unavailable
> sky: clear_or_gradient
> filtering: nearest
> max_resolution: [240, 240]
> ```

A key in that file is either a **capability**, which only the embedded device config may state, or a **choice**, which a project or a build target may change:

- **Capabilities** are what the hardware can do: `shading_methods`, `pass_kinds`, `offscreen_formats`, `filtering`, `mipmaps`, `cubemaps`, `shader_features` and the others the renderer marks as embedded-device-only. A project that writes one is refused, because a project cannot give a chip a feature it does not have.
- **Choices** include `default_shading_method`, the three memory budgets, `max_extra_outputs`, `depth_bits`, `max_resolution`, `double_buffering`, `on_unsupported` and `accept_fallbacks`. A build target sets them in its own overlay instead of needing an embedded device config file of its own.

> **Example:** the cube example's display is 240x280, while the C6's file assumes 240x240. Each of the example's builds sets `max_resolution: [240, 280]` under `modules.pill_software_renderer`, so the capability check measures the framebuffer and depth buffer at the display's real size.

Memory budgets are measured, not guessed. A budget stays unset until an embedded device reports it, because an unmeasured budget is not the same as a budget of zero.

## What does the capability check do?

The capability check compares what a project draws with a build target's software renderer config, before the build compiles anything. For each thing the config cannot draw, it either takes a fallback with a warning or stops the build.

It runs at build time because an embedded device has no build log to read. A material it cannot draw would otherwise show up only as a wrong picture on a small screen. Checking at build time turns that into a report in the console where the build was started.

The check is a command, `pill_shader_check`, from the software renderer's `shader_translator` crate. `pill.py build` runs it for every build with an embedded device config. It:

1. reads the project's `*.material` and `*.render_pass` files;
2. reads each material's shader with naga, to find the features the shader needs: derivatives, `discard` and storage buffers;
3. checks that the framebuffer and depth buffer at `max_resolution` fit the config's surface budget;
4. compares each requirement with the config and writes one finding per requirement.

A **fallback** is a fixed substitute for something the config cannot draw. Some fallbacks are allowed by default. The others change how the picture looks, not just how precisely it is filtered, so a build target has to accept them in `accept_fallbacks`:

| Fallback                    | What changes                                                                              | Allowed by default |
| --------------------------- | ----------------------------------------------------------------------------------------- | ------------------ |
| `shading_method_capped`     | a shading method is lowered to the highest one the config allows                          | yes                |
| `sky_to_clear_colour`       | a sky becomes a clear colour                                                              | yes                |
| `bilinear_to_nearest`       | bilinear filtering becomes nearest                                                        | yes                |
| `mipmaps_dropped`           | a texture's mipmaps are dropped                                                           | yes                |
| `project_shader_to_default` | a project's own shader does not run on the embedded device; the material draws without it | yes                |
| `hdr_to_ldr`                | an HDR offscreen target becomes RGBA8                                                     | no                 |
| `skip_fullscreen_pass`      | a fullscreen pass is skipped                                                              | no                 |
| `default_shader`            | a material whose shader needs a missing feature uses the default shader                   | no                 |

`on_unsupported` decides what happens to everything else. `degrade`, the default, takes every allowed fallback and prints each one as a warning. `refuse` stops the build at anything the config cannot draw as written, for a build target that must match the editor exactly.

> **Example:** a material asks for per-pixel shading, and the build target uses the ESP32-C6 embedded device, which draws flat and Gouraud only. `shading_method_capped` is allowed by default, so with `on_unsupported: degrade` the check prints a warning and plans the material at Gouraud. With `on_unsupported: refuse`, the same material stops the build.

The command exits with 0 when everything draws as written or degraded, 1 when the build target refuses something, and 2 when the check could not run, for example because the build target does not exist or a file does not read. The build stops on 1 and on 2, because a check that could not run is not a pass.

The check writes its decisions to `resolved_plan.json`: the **resolved plan**. It records each material's shading method, what each pass does and how each texture is stored. The bundle generator embeds the plan, uses it to choose which of the project's own shaders are compiled into the image as code, and hands it to the software renderer when the renderer attaches. Today the check sends every project shader to `project_shader_to_default`, so the plan keeps none and no project shader is compiled in. The renderer draws each material at the shading method the plan names, so the picture matches what the check reported.

You can run the check on its own, from the repository root:

```powershell
cargo run --quiet --manifest-path modules/extensions/rendering/pill_software_renderer/modules/runtime/shader_translator/Cargo.toml --bin pill_shader_check -- check --project examples/cube_esp32/cube_esp32_rust --target embedded_device.esp32_c6
```
```cmd
cargo run --quiet --manifest-path modules/extensions/rendering/pill_software_renderer/modules/runtime/shader_translator/Cargo.toml --bin pill_shader_check -- check --project examples/cube_esp32/cube_esp32_rust --target embedded_device.esp32_c6
```
```bash
cargo run --quiet --manifest-path modules/extensions/rendering/pill_software_renderer/modules/runtime/shader_translator/Cargo.toml --bin pill_shader_check -- check --project examples/cube_esp32/cube_esp32_rust --target embedded_device.esp32_c6
```

Add `--plan <path>` to also write the resolved plan.

## How does the software renderer use the config?

The shipping bundle carries the whole software renderer config, with the build target's changes already applied, as a value the generated code builds, and the resolved plan as the JSON the check wrote. When the renderer attaches, it applies the config and reads the plan once, then follows both from the first update. The config decides the defaults and limits, and the plan decides each material's shading method, so the embedded device draws what the check agreed to.

Applying the config and the plan changes five things:

- **Each material's shading method** follows the three rules in [What are shading methods?](#what-are-shading-methods): the plan's answer when the material has one, else the material's own request, else the renderer's shading method, and never finer than the config allows.
- **The renderer's default shading method** becomes `default_shading_method`, lowered to a shading method the config allows. It is what a material without an entry of its own uses.
- **The texture budget and the use of mipmaps** follow the config.
- **The largest surface** is `max_resolution`: the renderer allocates its framebuffer and depth buffer at the smaller of that size and the size the display driver reports.
- **`double_buffering`** decides how each finished picture reaches the display:

| `double_buffering`  | How each finished picture reaches the display                                                                                                 |
| ------------------- | --------------------------------------------------------------------------------------------------------------------------------------------- |
| `unavailable`       | one framebuffer: drawing and the transfer to the display take turns                                                                           |
| `internal_strips`   | the picture goes out in strips through a second buffer in internal RAM, while the next strip is drawn; only for a display that accepts strips |
| `psram_framebuffer` | a second framebuffer in PSRAM: the display reads one picture while the next one is drawn                                                      |

> **Example:** the C6 embedded device draws flat by default. A material whose plan names Gouraud still draws at Gouraud on a C6, because the config allows both shading methods and the plan's answer is not lowered to the default. The cube example's `esp32_c6_gouraud` build target sets `default_shading_method: gouraud`, which changes the materials that ask for no shading method of their own: they draw at Gouraud, while a material that asks for flat, or whose plan says flat, still draws flat. A flat-against-Gouraud comparison is one build apart.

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

`embedded_device_display` is a complete project, a textured quad, a light, a UI panel and debug lines, that enables `pill_software_renderer` and nothing else.

## Where is this configured?

| Setting or file                                                                        | Where                                                                 | What it does                                                                       |
| -------------------------------------------------------------------------------------- | --------------------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| `modules.pill_software_renderer.build.interpreter`                                     | `project_settings.yaml`                                               | links the interpreter, for live shader edits in development; off by default        |
| `engine.display_size`                                                                  | `project_settings.yaml`                                               | the display's size outside an embedded device; empty keeps 240x240                 |
| `build_target_overrides.embedded_device.targets.<name>.modules.pill_software_renderer` | `project_settings.yaml`                                               | one build target's software renderer config choices                                |
| `pill_software_renderer.yaml`                                                          | `modules/frontends/pill_embedded/res/embedded_device_configs/<name>/` | one embedded device's software renderer file: its capabilities and default choices |

## Where does each part live?

All paths below are inside `modules/extensions/rendering/pill_software_renderer/modules/runtime/` unless they start with `modules/`.

| What                                                   | Where                                                                                            |
| ------------------------------------------------------ | ------------------------------------------------------------------------------------------------ |
| The crate root and its memory notes                    | `runtime/core/src/pill_software_renderer.rs`                                                     |
| The `PillRenderer` implementation and the display size | `runtime/core/src/renderer.rs`                                                                   |
| The `rendering` system                                 | `runtime/core/src/frame.rs`                                                                      |
| The rasterizer and the flat shading method             | `runtime/core/src/rasterizer.rs`                                                                 |
| The Gouraud and per-pixel shading methods              | `runtime/core/src/shaded.rs`                                                                     |
| Reading a material's slots                             | `runtime/core/src/materials.rs`                                                                  |
| The framebuffer and RGB565 packing                     | `runtime/core/src/framebuffer.rs`                                                                |
| The texture cache                                      | `runtime/core/src/texture_cache.rs`                                                              |
| Offscreen targets; the sky's cube                      | `runtime/core/src/targets.rs`, `runtime/core/src/cubemap.rs`                                     |
| The UI and the debug lines                             | `runtime/core/src/ui.rs`, `runtime/core/src/debug_draw.rs`                                       |
| The interpreter's use in a draw                        | `runtime/core/src/interpret.rs`                                                                  |
| The module settings and the `interpreter` build option | `runtime/core/src/settings.rs`, `runtime/core/Cargo.toml`                                        |
| The software renderer config and the check's logic     | `runtime/config/src/lib.rs`                                                                      |
| The shader maths                                       | `runtime/shader_runtime/src/`                                                                    |
| The built-in shaders as Rust                           | `runtime/shader_generated/generated/`                                                            |
| The translator and the capability check command        | `runtime/shader_translator/src/` (`main.rs`, `check.rs`)                                         |
| The interpreter                                        | `runtime/dev_interpreter/src/`                                                                   |
| The window blit                                        | `modules/hosting/pill_player/src/frame_blit.rs`                                                  |
| Drawing for an embedded device's display               | `modules/hosting/pill_player/src/display_rendering.rs`                                           |
| The display output a project registers                 | `modules/rendering/pill_renderer_api/src/display_output.rs`                                      |
| Each embedded device's software renderer file          | `modules/frontends/pill_embedded/res/embedded_device_configs/<name>/pill_software_renderer.yaml` |

## Where to read next

- [Embedded device builds](../configurations/targets/embedded_device_target.md): how an embedded device build is made, the embedded device config folders, and how a frame reaches the display.
- [Build configurations inside the engine](../configurations/build_configurations.md): where the capability check sits in a build, and what stops it.
- [Why rendering is split into crates and renderers](renderers_split.md): the crates around the renderer, the contract, and how one renderer is picked.
- [Rendering resources](rendering_resources.md): materials, slots and shaders from the data side.
