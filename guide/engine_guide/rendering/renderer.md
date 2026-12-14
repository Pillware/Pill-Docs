# The GPU renderer

## Summary

The GPU renderer, `pill_renderer`, draws the render frame on the graphics card through [wgpu](https://wgpu.rs). It is the renderer a project uses everywhere except on an embedded device, and the only rendering crate that links a graphics library.

Its rule is to do as little as it can each update. It keeps one GPU copy of every asset and rebuilds only the copies whose asset changed. It turns everything that shares a shader, a material and a mesh into one instanced draw. It builds the pass chain's GPU objects once and keeps them until the chain, a shader, a texture or the window size changes. This page assumes you have read [How each update is drawn](frame_drawing.md).

## At a glance

One call to `render` does the shared work once, then draws each surface:

```mermaid
flowchart TB
  start(["render(frame, assets)"])
  subgraph once["Once per update"]
    direction LR
    textures["Apply the UI textures"] --> sync["Sync the GPU copies<br/>of changed assets"] --> queue["Sort the draw queue"] --> upload["Upload one matrix<br/>per instance"]
  end
  subgraph each["For each surface that draws"]
    direction LR
    plan["Plan its chain"] --> passes["Record the chain's passes"] --> extras["Appended passes,<br/>overlay, UI"] --> present["Submit and present"]
  end
  snapshots(["Then: picks and previews"])
  start --> once --> each --> snapshots
```

## What does `render` do every update?

Five steps, each with a Tracy zone (in brackets) inside one `renderer: frame` zone:

1. **Apply the UI textures**, once for the whole update.
2. **Collect the surfaces that draw.** A surface that is minimized, not ready to present, or has no camera is left out. If none draws, `render` refuses every snapshot request and returns `Skipped`.
3. **Prepare the shared data**: sync the assets (`renderer: sync assets`), build and sort the draw queue (`renderer: build queue`), build one model matrix per instance (`renderer: build instances`) and upload them all into one buffer (`renderer: upload instances`). With ray tracing on, it also refreshes the structures rays are traced against.
4. **Plan the primary surface's chain** (`renderer: plan`): rebuild its GPU objects if needed, decide what each pass draws, and log the chain when it changed.
5. **Draw each surface** (`renderer: submit`): write the engine, light and camera values, trace shadows and reflections when asked, record each planned pass, then the appended passes, the overlay and the UI, and present. Every other surface plans its own chain here, because its size, and so its targets, can differ.

Then it records the update's snapshots, every pick and at most one preview, each in its own submission so a preview never delays a picture. A failure on a secondary surface is logged and the others still draw; only a failure on the primary surface makes `render` return an error.

## How does the GPU copy of the assets stay current?

**Each GPU object is tagged with the content version it was built from, and only objects whose version moved are rebuilt.** `RenderingResourcesManager` holds one column per asset type and syncs at the start of every `render`. When the store's revision has not moved, which is the usual case, the sync does nothing.

> **Example:** you edit `brick.png` while the project runs. That one texture is rebuilt, then every material that binds it, and the resource epoch moves so each chain rebuilds its bind groups. Every other object stays as it was.

A failure is per asset and never fatal: the asset is named in the log and skipped, and the next store revision tries it again.

::: details In what order does the sync run?
1. **Textures and shaders**, first because materials bind them. A changed asset is rebuilt; an entry whose asset is gone is freed.
2. **Meshes**, which the draw path looks up every update, so nothing else follows.
3. **Materials** built against a texture or shader that was just rebuilt, then every material whose own version moved.
4. **The resource epoch** goes up by one if any shader or texture changed. Each chain's bind groups hold shaders and textures, so they watch it.

A failed asset's version stays unrecorded, which is why the next revision retries it. `PillRenderer::invalidate_assets` drops every version record, so the next sync rebuilds everything; the host calls it when it can no longer trust them.
:::

### What happens when an asset is missing?

**The renderer falls back.** At start-up, before any asset store exists, it builds a default shader and material from the simple pipeline's lit shader (`common_shaders/default_vertex.wgsl` and `simple_pipeline/default_lit_fragment.wgsl`, embedded from the shared shader crate).

| Situation                                      | What the instance draws with       |
| ---------------------------------------------- | ---------------------------------- |
| its mesh never uploaded                        | nothing: the instance is left out  |
| its material never built                       | the default material               |
| its material names no shader                   | the default shader                 |
| its material names a shader that is not loaded | the default shader, with a warning |

The default shader still needs a pass to draw it, and the PBR chain has none (see [Which instances does a geometry pass draw?](#which-instances-does-a-geometry-pass-draw)). Under the default pipeline, a fallback instance is not visible.

## How are thousands of draws batched?

**Instances that share a rendering order, a shader, a material and a mesh become one instanced draw.** `build_queue` gives each `RenderInstance` a 64-bit sort key from `pill_rendering_core::draw_order`. After sorting, equal keys sit together, and the mesh drawer records each run as one draw. The material's `rendering_order` is in the top byte, so it decides the order first.

> **Example:** 900 green cubes and 100 red spheres, both on the PBR shader, sort into two runs, and the opaque pass records two draws instead of 1,000.

::: details What is in the sort key?
| Bits  | Part of the key                                                             |
| ----- | --------------------------------------------------------------------------- |
| 56-63 | the material's `rendering_order`, inverted, so a higher value sorts earlier |
| 48-55 | the shader's slot index                                                     |
| 40-47 | the shader slot's version                                                   |
| 32-39 | the material's slot index                                                   |
| 24-31 | the material slot's version                                                 |
| 16-23 | the mesh's slot index                                                       |
| 8-15  | the mesh slot's version                                                     |
| 0-7   | unused                                                                      |

Each index and version keeps only its low byte. The key is only ever compared, and each entry carries its real handles, so a value above 255 can merge or split runs but never draws with the wrong objects. Equal keys keep the render frame's order.
:::

**Positions reach the GPU as one model matrix per instance, in queue order, in one buffer** that every pass of every surface reads. `build_queued_instances` builds them on the shared thread pool and sends only the top three rows, because the fourth is always `0, 0, 0, 1`. A queue position is also a buffer position, so a pass that draws a run of the queue draws the same run of the buffer, and so do the outline mask and the pick snapshot. The buffer grows in steps of `INSTANCE_BATCH_SIZE` (10,000); that is a growth step, not a limit.

## What is the default PBR chain?

**The chain a project runs when it selects no pipeline of its own.** The GPU renderer installs it when it registers, unless the project already selected one. Each box is a pass and each cylinder a picture it hands on:

```mermaid
flowchart LR
  opaque["pill.pbr.pass.opaque<br/>geometry"] --> hdr[("hdr")]
  opaque --> depth[("depth buffer")]
  depth --> sky["pill.pbr.pass.sky"]
  sky --> hdr
  hdr --> bloom["pill.pbr.pass.bloom<br/>half size"]
  bloom --> bloomtarget[("bloom")]
  hdr --> composite["pill.pbr.pass.bloom.composite"]
  bloomtarget --> composite
  composite --> lit[("lit")]
  lit --> tonemap["pill.pbr.pass.tonemap"]
  tonemap --> ldr[("ldr")]
  ldr --> lens["pill.pbr.pass.lens"]
  lens --> window["the window"]
```

The opaque pass draws the PBR shader's instances into `hdr`, which keeps values above 1.0. The sky fills `hdr` wherever no mesh drew. Bloom takes the bright parts at half size and the composite adds them back. The tonemap brings brightness into display range, and the lens pass adds grain (from the generated `pill.pbr.grain` texture), colour grading and a vignette as it writes the window. `pill_rendering_shaders::pipelines` installs the passes and shaders (`pbr_pipeline`, `post_processing`, `sky`).

## How is the pass chain turned into GPU objects?

**Each surface owns a `GpuChain`: one GPU object per pass, plus the offscreen targets the chain writes.** `GpuChain::ensure` decides whether to rebuild, cheapest check first:

1. **Four numbers**: the chain generation, the resource epoch, and the surface's width and height. Unchanged means nothing to do, at one comparison per surface per update.
2. **The chain itself**, compared with the copy its objects were built from. Only what differs is rebuilt.

A rebuild walks the chain in order and gives each pass a slot:

| Slot                  | When                                                     | What it holds                           |
| --------------------- | -------------------------------------------------------- | --------------------------------------- |
| `Drawable`            | the pass names a shader the renderer built               | a pipeline for the pass's own targets   |
| `Unshaded`            | a geometry pass with no shader, writing only the surface | nothing: each material's pipeline draws |
| `NoSky`               | a sky pass with no sky to draw                           | nothing: the frame keeps its clear      |
| `Unsupported(reason)` | the pass cannot work                                     | the reason, logged once                 |

A pass is refused, and logged once with `pass not drawn; the chain runs without it`, when:

- it is a geometry or sky pass with a `target_scale` above 1. Both use the surface's full-size depth buffer, and every attachment of a render pass must be the same size;
- it is a geometry pass with no shader that writes an offscreen target, because material pipelines are built for the surface's format;
- it is a fullscreen pass with no shader;
- it reads a target no earlier pass declared;
- its shader is not loaded, or did not build.

**Offscreen targets** are the named pictures one pass writes and later passes read. Each surface has its own set, sized to it, and the first pass that names a target sets its size through `target_scale`. They are half-float (`Rgba16Float`), because a lit picture holds values above 1.0 that an 8-bit target would cut off before the tonemap. A pass writes several at once with `extra_targets`, in the order of the shader's `SV_TARGET1`, `SV_TARGET2` and so on, which is how a geometry pass can leave a normal buffer for a later pass.

## Which instances does a geometry pass draw?

**It depends on whether the pass names a shader.** `GpuChain::plan` decides again every update, which is cheap: it only cuts the sorted queue into ranges.

| The pass                                                     | Draws                                                                                                      | Through                          |
| ------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------- | -------------------------------- |
| names a shader                                               | the runs whose shader is that one                                                                          | the pass's pipeline              |
| names no shader (the built-in chain)                         | the whole queue                                                                                            | each run's own material pipeline |
| is the first that names a shader and writes only the surface | also every run no pass claimed, logged at debug as `pass draws the instances no pass in the chain claimed` | each run's own material pipeline |

Each run still binds its own material's values and textures. The pass's pipeline decides target formats, depth writing and culling, which no material may choose. A pass that writes an offscreen target never takes unclaimed runs, because a material's pipeline is built for the surface's format.

::: warning Under the default PBR chain, a non-PBR material draws nothing
The PBR chain's geometry pass writes `hdr`, not the surface, so nothing claims an instance whose material uses another shader. The fix is a geometry pass for that shader that also writes `hdr`; the [user guide](../../user_guide/rendering/rendering.md#which-pass-draws-my-shader) shows it.
:::

> **Example:** a pipeline holds the simple pipeline's one geometry pass, which names the simple lit shader and writes the surface. A cube whose material uses a project shader, `toon`, is drawn after the pass's own runs, through the toon material's pipeline. Under the PBR chain, the same cube draws nothing.

A chain with nothing recordable still plans one empty pass, `frame.clear`, because a swapchain image nobody cleared presents whatever memory it held. [Which rules does every renderer follow when it runs the chain?](frame_drawing.md#which-rules-does-every-renderer-follow-when-it-runs-the-chain) covers clearing and the three pass kinds.

## How do materials and passes feed a shader?

**Through four fixed bind groups, filled by walking the shader's own slot list.**

| Group | Holds                                                                              | Bound                                                                                                        |
| ----- | ---------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------ |
| 0     | engine parameters at binding 0, the light block at binding 1, the fog at binding 2 | when the shader declares `engine_parameters`                                                                 |
| 1     | the camera                                                                         | when the shader declares `camera_parameters`                                                                 |
| 2     | the material's (or pass's) parameters                                              | per material in a geometry pass; the scene's material in a matched fullscreen pass; the pass's own otherwise |
| 3     | the material's (or pass's) textures and samplers                                   | the same, except that a matched post-processing pass keeps its own texture group                             |

- **Engine parameters** (`EngineParams` in `common.hlsl`): the surface's size in pixels and one over each, and the time (seconds, this update's duration, the update's number), written per surface.
- **The light block** (`LightParams`) sits in group 0 so every lit shader reads it without a group of its own. [How are lights packed?](frame_drawing.md#how-are-lights-packed) lists its fields.
- **The fog** (`FogParams`: a colour and a density) has its own binding, so it can gain settings without moving the values every shader reads.
- **Camera parameters** are `camera_position`, `camera_view_projection` and `camera_inverse_view_projection`. The camera looks along its rotation's `-Z`, right-handed, with wgpu's 0-to-1 depth. An unusable field of view, near or far value is replaced, with a log line.

### How are parameters packed?

**By walking the shader's slots, in the order its `.hlsl.meta` declares them, and taking each slot's value from the material by name.** Every slot is 16 bytes.

| Slot type | Packed as                                |
| --------- | ---------------------------------------- |
| `Scalar`  | one `f32` in the first 4 bytes           |
| `Bool`    | a `u32` of 0 or 1 in the first 4 bytes   |
| `Color`   | three `f32`, the fourth word left as 0.0 |

Walking the shader's slots rather than the material's values is what makes this safe. A value the shader does not declare is ignored, so a misspelt name cannot shift the values after it. A slot the material does not set, or sets with the wrong type, packs as zero. A slot declared twice keeps its first declaration, with a warning. The shipped shaders declare one `float4` per slot, because two values in one `float4` would read padding.

### How are textures bound?

**By slot name, against the shader's texture slots.** Each slot names its texture binding, its sampler binding and a kind:

| Kind       | Uploaded as                                  | An empty slot reads                               |
| ---------- | -------------------------------------------- | ------------------------------------------------- |
| `Color`    | sRGB, read as linear light                   | one white texel                                   |
| `Normal`   | linear data                                  | one flat normal, (128, 128, 255)                  |
| `Equirect` | `Rgba16Float` panorama                       | one black texel                                   |
| `Cubemap`  | `Rgba16Float`, six faces projected at import | six black faces                                   |
| `Depth`    | not an asset                                 | nothing: a pass must name `depth` in its `inputs` |

A pass binds both `textures` (assets) and `inputs` (targets). A slot named in both takes the input: the picture an earlier pass of the chain produced.

## How does a scene get a sky?

**Give one entity a `SkyComponent` that names a sky material:** an ordinary `Material` on one of the two sky shaders (equirectangular or cubemap), with the panorama in its `sky` texture slot. The quickest start is the shipped `materials/pill.pbr.material.sky`; `pill_rendering_shaders::sky::sky_material` builds one in code. A Radiance `.hdr` image imports as an `Equirect` texture when its `.meta` says so, keeping its values above 1.

That one component changes four things:

| What                          | How the sky is used                                                                   |
| ----------------------------- | ------------------------------------------------------------------------------------- |
| the picture behind the scene  | the chain's sky pass draws the panorama at the far plane, wherever no mesh drew       |
| the ambient light             | each lit pixel takes its ambient light from the part of the panorama its normal faces |
| what a traced reflection sees | a reflected ray that leaves the scene returns the part of the panorama it points at   |
| the fog                       | a fog whose colour source is `Sky` takes the sky's horizon colour                     |

**The sky pass finds the material by shader.** The frame carries the scene's sky material only when its shader is the one the chain's first sky pass names, so swapping or editing a sky rebuilds no pass objects. When the pass cannot draw, one log line says why, and [Why is there no sky?](rendering_troubleshooting.md#why-is-there-no-sky) gives the fix for each reason. A sky that is not drawn also gives no light, no fog colour and nothing to reflect.

::: details How does the sky light the scene without counting light twice?
In two parts. The frame adds the panorama's average brightness to the ambient colour, scaled by `sky_exposure` and `sky_tint` and divided by π, so even a shader that never samples the sky gets a sky-coloured ambient term. The lit shaders then sample the panorama in the direction each normal faces and take the average back out, so a surface facing a bright window is lit by it and one facing a dark corner is not. Exposure, tint and `sky_rotation` apply wherever the panorama is read, so a reflection shows the sky exactly as the sky pass draws it.

The ray tracing pass cannot sample a texture (it builds its descriptor set by hand, with no sampler or image view), so every equirectangular texture is also copied into a **texel buffer**, one `Rgba16Float` texel per two `u32`s. The lit shaders read it from the camera group (binding 5 for the texels, binding 6 for how the sky is drawn). The rule that turns a direction into a texel is written once in Rust, as `equirect_footprint` beside `equirect_uv`, and repeated in the two shaders that read the buffer: change one, and change the other two with it.
:::

**Not built yet: a prefiltered sky.** The texel buffer has no mips and there is no split-sum specular chain, so a rough metal reflects the sky as sharply as a mirror, and a surface's specular sky light comes only from traced reflections.

## How does post-processing get its values?

**The chain declares the passes; the scene's `PostProcessingComponent` declares their values.** The component names a `PostProcessProfile`, a `.post_profile` asset listing one material per pass shader, and the frame carries one material per pass to the renderer. The engine ships a default material for each built-in pass and a profile listing them, `pill.pbr.post_profile.default`. `post_processing::install` builds each pass from its material's values, so a pass no scene overrides draws exactly what the shipped file says.

- **A material reaches the pass whose shader is its own**, because its bind groups are built from its shader's layout and fit no other pipeline. A material whose shader no running pass uses is reported once and skipped.
- **The pass keeps its texture group**, which holds what earlier passes wrote (`hdr`, `bloom`, `ldr`, ...), and binds the material's values in place of its own.
- **Swapping a profile rebuilds nothing.** The frame carries keys (`PostProcessMaterial`: the shader key, the material key and the name), which the renderer resolves once per update.
- **Changing only values rewrites one buffer.** A new shader or a different texture builds a new object.

The chain log names the material each pass draws with, for example `pill.pbr.pass.tonemap(1)/pill.pbr.material.tonemap`.

### Which values can a project tune?

Each post-processing shader declares named `Scalar` slots, and a material sets them by name, so the shipped materials are also the list of what a project can change:

| Pass            | Slots                                                                                                                                                                                                         |
| --------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| bloom prefilter | `threshold`, `knee`                                                                                                                                                                                           |
| bloom composite | `strength`                                                                                                                                                                                                    |
| tonemap         | `contrast`, `shoulder`, `hdr_max`, `mid_grey_in`, `mid_grey_out`                                                                                                                                              |
| lens            | `barrel_k1`, `vignette_strength`, `chromatic_aberration`, `gamma_red`, `gamma_green`, `gamma_blue`, `grade_edge0`, `grade_edge1`, `grade_mix`, `grain_amplitude`, `grain_pixels_per_texel`, `grain_tile_size` |

The tonemap shader works out its curve from its five values, so a material holds numbers a person can set. The files are `materials/pill.pbr.material.*` and `profiles/pill.pbr.post_profile.default`, under `pill_rendering_core/modules/runtime/shaders/res/`.

## Can the GPU renderer trace rays?

**Yes, for shadows and reflections, in a build with the ray tracing option that runs on Vulkan.** `modules.pill_renderer.build.ray_tracing: true` turns on the `ray_tracing` cargo feature. It is off by default, so an ordinary build carries no ray tracing code. `examples/cube/cube_rt_rust` has it on, and its `1` and `2` keys switch shadows and reflections.

A run traces rays only when all three of these hold, and the startup log names the first that failed:

| Condition                                                   | Log line when it fails                                     |
| ----------------------------------------------------------- | ---------------------------------------------------------- |
| the build carried the feature                               | `ray tracing \| state=off reason="feature not compiled"`   |
| the device is on the Vulkan backend                         | `ray tracing \| state=off reason="not the Vulkan backend"` |
| the adapter offers the ray tracing extensions wgpu asks for | `ray tracing \| state=off`, with the reason                |

- **Shadows:** a traced pass writes how much of the **first** directional light reaches each pixel, and the PBR shader multiplies that light by it, whatever the light's `casts_shadows` field says.
- **Reflections:** a second pass mirrors each camera ray about the surface it hits and writes the colour it finds, lit by the first light, or the sky when the ray leaves the scene. The PBR shader blends it in by how metallic and smooth the material is.

The `RayTracedShadows` and `RayTracedReflections` resources switch each one per update, and both are on by default. The ray tracing stages are embedded in the renderer when it is built, so editing one rebuilds and reloads the renderer instead of hot reloading the shader.

::: warning Without ray tracing, nothing casts a shadow
There are no shadow maps. A build without the `ray_tracing` option, or a run that is not on Vulkan, draws every directional light unshadowed.
:::

::: details How is ray tracing plugged into the renderer?
As the first **rendering provider**. Before the device exists, a provider declares its name, backend, the device features it wants and the roles it fills. The provider host asks four gates in order (compile, project, device, update), logs the first that says no, once, as in `rendering provider | provider="ray_tracing" state="off" gate="compile" reason="feature not compiled"`, and requests the device with only the features of providers that can run. [Optional rendering providers](rendering_providers.md) describes the framework.

The render frame turns the two resources into one set of toggles keyed by role name (`shadow_visibility`, `reflection_colour`), so a renderer never reads the world for them, and one that cannot trace ignores the set. Play leaves both resources alone, because they are a viewing setting. When the shadow pass does not run, its mask reads as fully lit. If building the acceleration structures fails, the log says `ray tracing structures are off` and the update draws without them: a driver problem never stops the picture.

The six stages (ray generation, miss and closest-hit, for shadows and for reflections) live in the renderer's own `res/shaders/raytracing/`. They cook to SPIR-V, because the renderer records the dispatch with raw Vulkan (`vkCmdTraceRaysKHR`, through the `ash` crate).

wgpu 31's own ray tracing pipeline cannot run them yet: naga refuses a SPIR-V ray tracing module with `UnsupportedCapability(RayTracingKHR)`, so all six would first have to be rewritten in WGSL. A WGSL pipeline does build and dispatch through wgpu 31's API, but on the machine that tried it (wgpu 31.0.1 over Vulkan), no ray ever reached geometry, and no validation error said why. Moving the passes to wgpu waits until that is understood.
:::

## How is a present mode chosen?

**Vsync (`Fifo`) unless something asks otherwise.** The project's `engine.present_mode` setting asks for `immediate` or `low_latency`, and an extra surface can ask through its `SurfaceOptions`. A mode the driver does not offer falls back to vsync, with a warning, and the log line `present mode chosen` says what each surface got. A shipped build bakes the setting at build time; `PILL__ENGINE__PRESENT_MODE` overrides it for one run.

## How do I see what the GPU renderer is doing?

The renderer logs under `engine::rendering`. Set `engine::rendering: debug` under `host.logging.targets` in `project_settings.yaml` for per-shader, per-material and per-run detail.

| Log line                                            | Means                                                                     |
| --------------------------------------------------- | ------------------------------------------------------------------------- |
| `using GPU`, `present mode chosen`                  | the adapter, backend and present mode the renderer started with           |
| `[render] First frame: Presented; camera=true; ...` | the first update that drew reached the window                             |
| `[render] frame draws`                              | the number of passes that drew changed: a pass started or stopped drawing |
| `pass chain: <pass>(<draws>) ...`                   | the primary surface's planned chain, logged once per change               |
| `pass not drawn; the chain runs without it`         | a pass was refused, with the reason                                       |
| `surface N first frame presented`                   | surface `N` presented for the first time                                  |
| `material ... names a shader that is not loaded`    | a material fell back to the default shader                                |
| `ray tracing \| state=...`                          | whether this run traces rays, and why not                                 |
| `renderer reattached to the window`                 | the renderer was hot reloaded and is drawing again (`engine::hot_reload`) |
| `rendering paused` / `rendering resumed`            | the data layout changed and the renderer could not, or now can, follow    |

[Troubleshooting rendering](rendering_troubleshooting.md) starts from what you see on screen and points to the line that explains it.

**To measure GPU time**, set `engine.gpu_profiling: true`, or `PILL__ENGINE__GPU_PROFILING=1` for one run. The renderer then logs each pass's GPU time, and the geometry passes' shader invocation counts, every 120 frames. A device without timestamp or pipeline statistics queries says so and runs without them. Tracy shows the CPU side through the zones in [What does `render` do every update?](#what-does-render-do-every-update). From the repository root:

```powershell
$env:PILL__ENGINE__GPU_PROFILING = "1"
$env:PILL__ENGINE__PRESENT_MODE = "immediate"   # uncap the frame rate while measuring
python devops/tools/pill.py run examples/cube/cube_rust
```
```cmd
set PILL__ENGINE__GPU_PROFILING=1
REM Uncap the frame rate while measuring
set PILL__ENGINE__PRESENT_MODE=immediate
python devops/tools/pill.py run examples/cube/cube_rust
```
```bash
export PILL__ENGINE__GPU_PROFILING="1"
export PILL__ENGINE__PRESENT_MODE="immediate"   # uncap the frame rate while measuring
python devops/tools/pill.py run examples/cube/cube_rust
```

A shipped build reads no environment variable at runtime, so set the setting or the variable before `pill.py build` to bake it in. See [Profiling](../other/profiling.md) for Tracy and [Environment variables](../configurations/environment_variables.md) for every switch.

## What are its current limitations?

[What can each renderer draw today?](rendering_overview.md#what-can-each-renderer-draw-today) lists the lights, shadows and effects it draws. Beyond that table:

- **No prefiltered sky**, so a rough metal reflects the sky like a mirror.
- **No HDR output.** No surface reports it: `RenderCapabilities::hdr` is `false`.
- **Meshes import from `.obj` only.**

Two things to watch for:

- **wgpu's validation cannot see the ray tracing commands.** They are raw Vulkan, so only the Vulkan validation layers catch a mistake there; `devops/tests/test_ray_tracing_validation.py` runs the traced scene under them.
- **A build carries two wgpu versions.** The renderer links wgpu 31 and the editor's `egui-wgpu` painter still needs wgpu 30, so a development or editor build links both. They never share a device or a resource, and `devops/tests/crate_budget.json` names the duplicate so it stays a visible decision.

## Where does each part live?

All paths below are inside `modules/extensions/rendering/pill_renderer/modules/runtime/` unless they start with `modules/`.

| What                                                    | Where                                                                                     |
| ------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| The crate root, `register`, installing the PBR pipeline | `src/pill_renderer.rs`                                                                    |
| The `rendering` system                                  | `src/frame.rs`                                                                            |
| `Renderer::render` and per-surface recording            | `src/renderer.rs`                                                                         |
| Asset sync, the default shader and material             | `src/rendering_resources_manager.rs`                                                      |
| GPU copies of each asset type, the bind group layouts   | `src/resources/`                                                                          |
| The draw queue                                          | `src/render_queue.rs`                                                                     |
| The sort key                                            | `modules/extensions/rendering/pill_rendering_core/modules/runtime/core/src/draw_order.rs` |
| Instance matrices; instanced drawing                    | `src/instance.rs`, `src/drawers/mesh_drawer.rs`                                           |
| Pass objects, offscreen targets, planning               | `src/chain.rs`, `src/resources/renderer_pass.rs`                                          |
| The PBR, simple, post-processing and sky pipelines      | `modules/extensions/rendering/pill_rendering_core/modules/runtime/shaders/src/pipelines/` |
| Swapchains and present modes                            | `src/surface.rs`                                                                          |
| The overlay                                             | `src/overlay/`                                                                            |
| Snapshots: picks and previews                           | `src/snapshot.rs`, `src/readback.rs`                                                      |
| The UI painter                                          | `src/ui/`                                                                                 |
| Ray tracing                                             | `src/ray_tracing/`, `res/shaders/raytracing/`                                             |
| GPU profiling                                           | `src/profiler.rs`                                                                         |
| The shader reload export                                | `src/shader_hot_reload.rs`                                                                |
| The attach and detach exports                           | `src/module_entry.rs`                                                                     |

## Where to read next

- [Troubleshooting rendering](rendering_troubleshooting.md): from a symptom to its cause and fix.
- [Rendering resources](rendering_resources.md): how materials, shaders and textures reach the renderer.
- [Surfaces and overlays](surfaces_and_overlays.md): several windows, the overlay, picking and previews.
- [The software renderer](software_renderer.md): the same render frame, drawn without a GPU.
- [Optional rendering providers](rendering_providers.md): how ray tracing and similar features plug into the renderer, and how a build leaves them out.
