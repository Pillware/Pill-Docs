# The GPU renderer

## Summary

The GPU renderer, `pill_renderer`, draws the render frame with the graphics card through [wgpu](https://wgpu.rs). It is the renderer a project normally uses everywhere except on an embedded device, and the only rendering crate that links a graphics library.

Every update, its `render` method does as little work as it can. It keeps one GPU copy of every asset and rebuilds only the copies whose asset changed. It sorts the scene's instances so that everything sharing a shader, a material and a mesh becomes one instanced draw. It builds the pass chain's GPU objects once and reuses them until the chain, a shader or texture, or the window size changes. An update in which nothing changed rebuilds nothing.

This page assumes you have read [How each update is drawn](frame_drawing.md).

## At a glance

```text
  render(frame, assets)
        │
  1. apply the UI textures ─────── once for the whole update
        │
  2. collect the surfaces that draw ── minimized, not ready, or no camera: left out
        │
  3. prepare, once for every surface
        │   sync assets ────────── rebuild only the GPU copies whose asset changed
        │   build the queue ────── one entry per instance, sorted by a 64-bit key
        │   build instances ────── one model matrix per instance, on the thread pool
        │   upload instances ───── into one buffer every pass of every surface reads
        │
  4. plan the primary surface's chain ── rebuild pass objects only if something moved
        │
  5. for each surface: passes, appended passes, overlay, UI, submit, present
        │
     then: record this update's snapshots (picks and previews), each on its own
```

## What does `render` do every update?

Five steps, in this order. Each step has a Tracy zone, named in brackets, inside one `renderer: frame` zone.

1. **Apply the UI textures** the render frame carries, once for the whole update. A UI texture belongs to the update, not to one surface.
2. **Collect the surfaces that draw.** A surface that is minimized, not ready to present, or has no camera this update is left out. If no surface draws, every snapshot request is refused and `render` returns `Skipped`.
3. **Prepare the shared data**, once for every surface:
    - sync the GPU copy of the assets (`renderer: sync assets`);
    - build and sort the draw queue (`renderer: build queue`);
    - build one model matrix per queued instance (`renderer: build instances`);
    - upload them into one instance buffer (`renderer: upload instances`);
    - while ray tracing is on, refresh the structures the rays are traced against.
4. **Plan the primary surface's chain** (`renderer: plan`): rebuild its GPU objects if needed, decide what each pass draws, and log the chain when it changed.
5. **Draw each surface** (`renderer: submit`): acquire the swapchain image, write the engine, light and camera parameters, trace the surface's shadows and reflections when asked, record one render pass per planned pass, then the appended passes, the overlay and the UI, then submit and present. A surface other than the primary one plans its own chain here, from the same render frame, because its size, and so its targets, can differ.

After the surfaces, the renderer records this update's snapshots: every pick, and at most one preview, each with its own submission, so a preview never delays a presented picture.

A failure on a secondary surface is logged, and the other surfaces still draw. Only a failure on the primary surface ends `render` with an error.

`RenderMetrics` records the CPU time of steps 3 and 5, the number of passes and of passes that drew, and the instance bytes. The player logs `[render] frame draws` whenever the number of passes that drew changes.

## How does the GPU copy of the assets stay current?

The renderer keeps one GPU object per live asset, tagged with the content version it was built from, and rebuilds only the objects whose version moved.

`RenderingResourcesManager` holds one column per asset type: shaders, textures, meshes and materials. Each entry is a GPU handle plus the content version it was built from. The sync runs at the start of every `render`:

1. **If the store's revision is the one it synced last time, it does nothing.** That is the common case.
2. **Textures and shaders first**, because materials bind them. Each column walks the store's own list for its type: an asset whose version moved is rebuilt, and an entry whose asset is gone is freed.
3. **Meshes.** The draw path looks a mesh up every update, so a rebuilt mesh needs nothing else.
4. **Materials.** A material built against a texture or shader that was just rebuilt is rebuilt too, even though its own content did not change. Then every material whose own version moved is rebuilt.
5. **The resource epoch.** If any shader or texture object changed, the epoch goes up by one. The pass chain reads the epoch, because its bind groups hold shaders and textures.

> **Example:** you edit `brick.png` while the project runs. The asset watcher reimports it, which raises its content version and the store's revision. On the next `render`, the texture column rebuilds that one texture, every material that binds it is rebuilt, and the epoch moves, so each surface's chain rebuilds its bind groups. The other textures, every mesh and every other material keep the objects they had.

A failure is per asset and never fatal. A texture that does not upload, a shader that does not compile or a material whose pipeline does not build is named in the log and skipped. Its version stays unrecorded, so the next store revision tries it again.

`PillRenderer::invalidate_assets` drops every version record, so the next sync rebuilds everything. The host calls it when it can no longer trust the recorded versions.

### What happens when an asset is missing?

The renderer falls back instead of failing. When it starts, before any asset store exists, it builds a **default shader and material** from the simple pipeline's lit shader: the vertex stage `common_shaders/default_vertex.wgsl` and the fragment `simple_pipeline/default_lit_fragment.wgsl`, embedded from the shared shader crate.

| Situation                                      | What the instance draws with       |
| ---------------------------------------------- | ---------------------------------- |
| its mesh never uploaded                        | nothing: the instance is left out  |
| its material never built                       | the default material               |
| its material names no shader                   | the default shader                 |
| its material names a shader that is not loaded | the default shader, with a warning |

The default shader is a shader like any other, so a pass still has to draw it. A chain whose geometry pass writes the surface does (see [Which instances does a geometry pass draw?](#which-instances-does-a-geometry-pass-draw)). The PBR chain does not, so under the default pipeline a fallback instance is not visible.

## How are thousands of draws batched?

The renderer draws every instance that shares a rendering order, a shader, a material and a mesh with **one instanced draw**.

`build_queue` turns each `RenderInstance` into a queue entry: the shader, material and mesh GPU handles it binds, its index in the render frame's instance list, and a 64-bit sort key. After sorting, equal keys sit next to each other, and the mesh drawer records each run as one instanced draw. Equal keys are ordered by instance index, so instances keep the render frame's order inside their run.

The key comes from `pill_rendering_core::draw_order`, so both renderers would sort the same way:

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

Each index and version keeps only its low byte. The key is only ever compared, and the entry carries its real handles beside it, so a value above 255 can merge or split runs but never draws with the wrong objects.

> **Example:** a scene has 900 green cubes and 100 red spheres, both materials on the PBR shader. The queue sorts into two runs: 900 entries with (PBR shader, green, cube), then 100 with (PBR shader, red, sphere). The opaque pass records two instanced draws instead of 1,000.

### How do positions reach the GPU?

As one model matrix per queued instance, in queue order, in one buffer that every pass of every surface reads.

`build_queued_instances` builds the matrices on the shared thread pool (`pill_core::rayon`), in chunks. It sends only the top three rows of each matrix, because the fourth row of a transform matrix is always `0, 0, 0, 1`. The default vertex stage reads the three rows as instance attributes and rebuilds the matrix.

Because a queue position is also the position in the instance buffer, a pass that draws a run of the queue draws the same run of the buffer, with nothing copied. The overlay's outline mask and the pick snapshot rely on that too. The buffer starts at room for `INSTANCE_BATCH_SIZE` (10,000) instances and grows in steps of that size. That number is a growth step, not a limit.

## What is the default PBR chain?

The chain a project runs when it selects no pipeline of its own. The GPU renderer installs the PBR pipeline when it registers, unless the project already selected one.

```text
 order  pass                            kind        reads          writes
 ─────  ──────────────────────────────  ──────────  ─────────────  ─────────────────
   0    pill.pbr.pass.opaque            geometry    -              hdr
   0    pill.pbr.pass.sky               sky         depth          hdr
   1    pill.pbr.pass.bloom             fullscreen  hdr            bloom (half size)
   2    pill.pbr.pass.bloom.composite   fullscreen  hdr, bloom     lit
   3    pill.pbr.pass.tonemap           fullscreen  lit            ldr
   4    pill.pbr.pass.lens              fullscreen  ldr, grain     surface
```

The sky pass draws the scene's `SkyComponent` material when that material names the same shader, and is skipped otherwise. The opaque pass draws the PBR shader's instances into `hdr`, keeping values above 1.0. Bloom takes the bright parts at half size, the composite adds them back, the tonemap brings the brightness into display range, and the lens pass adds grain, colour grading and a vignette as it writes the surface.

The pipeline's passes and shaders are installed by `pill_rendering_shaders::pipelines` (`pbr_pipeline`, `post_processing`, `sky`). The GPU renderer's `config` module re-exports them.

## How is the pass chain turned into GPU objects?

Each surface owns a `GpuChain`: one GPU object per pass of the chain, plus the offscreen targets the chain writes. It is rebuilt only when something it depends on changed.

`GpuChain::ensure` checks in two steps, from cheap to expensive:

1. **A tuple of four numbers**: the chain generation, the resource epoch, and the surface's width and height. If it equals the last tuple, nothing happens. That is one comparison per surface per update.
2. **The chain itself.** If the tuple moved, the chain is compared with the copy its objects were built from, and the offscreen layout with the layout its targets were built for. Only what differs is rebuilt.

When it rebuilds, it walks the chain in order and builds one slot per pass:

| Slot                  | When                                                     | What it holds                           |
| --------------------- | -------------------------------------------------------- | --------------------------------------- |
| `Drawable`            | the pass names a shader the renderer built               | a pipeline for the pass's own targets   |
| `Unshaded`            | a geometry pass with no shader, writing only the surface | nothing: each material's pipeline draws |
| `NoSky`               | a sky pass with no sky to draw                           | nothing: the frame keeps its clear      |
| `Unsupported(reason)` | the pass cannot work                                     | the reason, logged once                 |

A pass is refused, and named once in the log with `pass not drawn; the chain runs without it`, when:

- it is a geometry or sky pass with a `target_scale` above 1. Both use the surface's full-size depth buffer, and every attachment of a render pass must have the same size;
- it is a geometry pass with no shader that writes an offscreen target. Material pipelines are built for the surface's format;
- it is a fullscreen pass with no shader;
- it reads a target no earlier pass declared;
- its shader is not loaded, or did not build.

### What are offscreen targets?

Named colour textures that one pass writes and later passes read. They let the chain hand pictures from pass to pass.

- **They belong to the surface.** Every surface has its own set, sized to it.
- **They are half-float** (`Rgba16Float`), because a lit picture holds values well above 1.0, and an 8-bit target would cut them off before the tonemap pass can bring them back.
- **The first pass that names a target decides its size**, through its `target_scale`.
- **A pass can write several targets at once** with `extra_targets`, in the order the shader's `SV_TARGET1`, `SV_TARGET2` and so on name them. That is how a geometry pass can leave a normal buffer for a later pass.

## Which instances does a geometry pass draw?

That depends on whether the pass names a shader. `GpuChain::plan` decides it again every update, which is cheap: it only cuts the sorted queue into ranges.

- **A geometry pass that names a shader** draws the runs of the queue whose shader is that one, through the pass's own pipeline. Each run still binds its own material's parameters and textures. The pass's pipeline decides the target formats, depth writing and culling, which no material may choose.
- **A geometry pass that names no shader** draws the whole queue, each run through its own material's pipeline. This is the built-in chain.
- **Instances no pass claimed** are drawn by the first geometry pass that names a shader and writes only the surface, each through its own material's pipeline. So in a chain that writes the surface directly, an assigned material is never silently missing. A debug line, `pass draws the instances no pass in the chain claimed`, reports it.

A pass that writes an offscreen target never takes the unclaimed runs, because a material's pipeline is built for the surface's format. **The PBR chain's geometry pass writes `hdr`, so under the default pipeline an instance whose material does not use the PBR shader is not drawn at all.** The fix is a geometry pass for that shader, writing `hdr`; the [user guide](../../user_guide/rendering/rendering.md#which-pass-draws-my-shader) shows it.

> **Example:** a pipeline holds the simple pipeline's one geometry pass, which names the simple lit shader and writes the surface. You add a cube whose material uses a project shader, `toon`, that no pass names. The pass draws its own shader's runs through its pipeline, then the toon cube through the toon material's pipeline. Under the PBR chain, the same cube would draw nothing, and `[render] frame draws` would not change.

### Which pass clears the picture?

A chain with nothing recordable in it still plans one empty pass, `frame.clear`, because a swapchain image that nobody cleared presents whatever memory it held. The clearing every chain does, and the three pass kinds, are in [Which rules does every renderer follow when it runs the chain?](frame_drawing.md#which-rules-does-every-renderer-follow-when-it-runs-the-chain).

## How do materials and passes feed a shader?

Through four fixed bind groups, and a packing rule that walks the shader's own slot list.

| Group | Holds                                                        | Bound                                                                 |
| ----- | ------------------------------------------------------------ | --------------------------------------------------------------------- |
| 0     | engine parameters at binding 0, the light block at binding 1 | when the shader declares `engine_parameters`                          |
| 1     | the camera                                                   | when the shader declares `camera_parameters`                          |
| 2     | the material's (or pass's) parameters                        | per material in a geometry pass; the scene's material in a matched fullscreen pass; the pass's own otherwise |
| 3     | the material's (or pass's) textures and samplers             | the same, except that a matched post-processing pass keeps its own texture group |

- **Engine parameters** are rewritten for each surface: the fog colour and density (always zero today, because no frontend sets fog), the frame's size in pixels, and the time (seconds, delta, frame number). The shared HLSL `EngineParams` in `common.hlsl` declares only the fog pair.
- **The light block** sits beside them in group 0, so every lit shader reads it without a group of its own. Its HLSL form is `LightParams` in `common.hlsl`; [How are lights packed?](frame_drawing.md#how-are-lights-packed) lists the fields.
- **Camera parameters** hold `camera_position`, `camera_view_projection` and `camera_inverse_view_projection`. The camera looks along its rotation's `-Z`, right-handed, with wgpu's 0-to-1 depth range. A field of view, near or far value the projection cannot use is replaced before the matrix is built, and the log says so.

### How are parameters packed?

By walking **the shader's slot list**, in the order its `.hlsl.meta` declares the slots, and taking each slot's value from the material by name. Every slot is 16 bytes.

| Slot type | Packed as                                |
| --------- | ---------------------------------------- |
| `Scalar`  | one `f32` in the first 4 bytes           |
| `Bool`    | a `u32` of 0 or 1 in the first 4 bytes   |
| `Color`   | three `f32`, the fourth word left as 0.0 |

Walking the shader's slots rather than the material's values is what makes the rule safe:

- A value whose name the shader does not declare is ignored. A misspelt name cannot shift the values after it.
- A declared slot the material does not set packs as zero.
- A value whose type does not match its slot is ignored, and the slot packs as zero.
- A slot name declared twice keeps its first declaration, with a warning.

The shipped shaders therefore declare one `float4` per slot. Two values in one `float4` would read padding.

### How are textures bound?

By slot name, against the shader's texture slots. Each slot names its texture binding, its sampler binding and a kind.

| Kind       | Uploaded as                                  | An empty slot reads                               |
| ---------- | -------------------------------------------- | ------------------------------------------------- |
| `Color`    | sRGB, read as linear light                   | one white texel                                   |
| `Normal`   | linear data                                  | one flat normal, (128, 128, 255)                  |
| `Equirect` | `Rgba16Float` panorama                       | one black texel                                   |
| `Cubemap`  | `Rgba16Float`, six faces projected at import | six black faces                                   |
| `Depth`    | not an asset                                 | nothing: a pass must name `depth` in its `inputs` |

A pass binds both `textures` (assets) and `inputs` (targets). A slot named in both takes the input, which is the picture an earlier pass of the same chain produced.

## How does a scene get a sky?

A scene stands in a sky by giving an entity a `SkyComponent`: a handle to a
sky material. A sky material is an ordinary `Material` - one of the two sky
shaders with a panorama in its `sky` slot and the `sky_tint`,
`sky_exposure` and `sky_rotation` parameters that shader reads - so a
project writes it as a `.material` file, builds it with
`pill_rendering_shaders::sky::sky_material`, or starts from the
`materials/pill.pbr.material.sky` the shaders crate ships. A Radiance `.hdr`
imports as an `Equirect` texture when its `.meta` says so, so the panorama keeps
the values above 1 where its lamps are.

Three things follow from that one component:

- **the picture behind the scene.** The chain installs an enabled sky pass
  right after the lit pass, and the scene's material reaches it through the
  frame: the frame finds the first sky pass the chain runs, compares the
  shader it names with the shader the material names, and carries the sky - the
  material, with its panorama and appearance - only when the two agree. The
  renderer binds that material for the pass the way it binds a mesh's material,
  so the pass keeps only the shader the chain accepts and a scene that swaps or
  edits its sky rebuilds no chain. The pass draws a fullscreen triangle at the
  far plane and tests it against the depth the geometry wrote, so the sky shows
  only where nothing else did. Nothing is authored at runtime: no system writes
  the chain, so an editor lists the material like any other and a hot reload of
  it reaches the sky. A material with another shader, a chain with no sky
  pass, a switched-off pass and a material with no panorama each skip the sky
  and log one line saying which of them it was.
- **the light the sky gives the scene.** Each lit pixel takes its ambient light
  from the part of the panorama its normal faces, divided by pi, so a surface
  facing a bright window is lit by it and one facing a dark corner is not. The
  frame also folds the panorama's *average* into the ambient term - that is what
  a scene with a sky and no per-pixel sampling draws with - so the shader takes
  that average back out before adding the directed value, and the sky is never
  counted twice. A scene with neither is unchanged.
- **what a traced reflection sees when it misses.** A reflected ray that leaves
  the scene returns the part of the panorama it points at, drawn with the same
  exposure, tint and rotation as the sky pass, so a polished surface shows the
  room around it rather than one colour.

Both of those read the panorama from one place. An equirectangular texture the
renderer uploads is also copied into a **texel buffer** - a storage buffer of
its own texels, one `Rgba16Float` texel per two `u32`s - because the ray
tracing pass builds its descriptor set by hand and has no sampler and no image
view to give a shader. The buffer holds any whole image; today the sync copies
equirectangular ones, which are the images something reads by direction.
That buffer is bound in the camera group (`5` for the texels, `6` for the block
saying how the sky is drawn) for the lit shaders, and on the reflection pass's
own set for the ray generation stage. The direction-to-texel rule is stated once
in Rust, as `equirect_footprint` beside `equirect_uv`, and repeated in the two
shaders that read the buffer.

What is not built yet: a **prefiltered** sky. The texel buffer has no mips, so a
rough metal reflects as sharp a sky as a mirror, and there is no split-sum
specular chain; the specular half of a sky-lit surface is the traced reflection.

## How does a post-processing pass get a scene's material?

The same way the sky does: the chain declares the pass and its shader, the
scene declares the values, and the frame carries them to the renderer as one
material per pass. The scene's half is a `PostProcessingComponent`, which names
a `PostProcessProfile` - a `.post_profile` asset listing materials. The shaders
crate ships one default material per built-in pass and a profile that lists
them; `post_processing::install` imports both and builds each pass from its
material's values, so a pass no scene overrides draws exactly what the shipped
file says.

- **Matching is by shader.** A material matches the running fullscreen pass
  whose shader equals its own, because a material's bind groups are built from
  its shader's layout and fit no other pipeline. A material that names another
  shader, or one no running pass uses, is reported once and skipped.
- **The pass keeps its textures.** A matched pass binds the material's
  parameter group in place of its own and keeps the texture group holding what
  earlier passes wrote (`hdr`, `bloom`, `ldr`, ...). The sky is the one
  exception, because its material's textures are the panorama it draws.
- **The frame carries keys, the renderer binds objects.** `RenderFrame`
  carries a `PostProcessMaterial` per match - the shader key, the material key
  and the material's name - and the renderer resolves each to the object the
  store built, once per frame. A profile swap therefore rebuilds no chain.
- **Value-only edits are rewritten, not rebuilt.** When a material's shader and
  texture bindings are the ones its GPU object was built from, the sync writes
  the new values into the buffer the shader already reads. A new shader or a
  different texture still builds a new object.

The chain log names the material a pass draws with: an entry reads
`pill.pbr.pass.tonemap(1)/pill.pbr.material.tonemap`.

Each post shader declares **named** `Scalar` slots, and a material sets them by name. The
shipped materials are therefore also the list of what a project can tune: the bloom
prefilter reads `threshold` and `knee`, the bloom composite reads `strength`, the tonemap
reads `contrast`, `shoulder`, `hdr_max`, `mid_grey_in` and `mid_grey_out`, and the lens
reads `barrel_k1`, `vignette_strength`, `chromatic_aberration`, `gamma_red`, `gamma_green`,
`gamma_blue`, `grade_edge0`, `grade_edge1`, `grade_mix`, `grain_amplitude`,
`grain_pixels_per_texel` and `grain_tile_size`. The tonemap solves its curve constants from
those five values inside the shader, so the pass carries numbers a person can set instead
of a precomputed curve. The files are `materials/pill.pbr.material.*` and
`profiles/pill.pbr.post_profile.default`, under
`pill_rendering_core/modules/runtime/shaders/res/`.

## Can the GPU renderer trace rays?

Yes, for shadows and reflections, but only when it was built with that option. Hardware ray tracing is a **build option**: `modules.pill_renderer.build.ray_tracing: true` in the project's settings turns on the `ray_tracing` cargo feature. It is off by default, so an ordinary build carries no ray tracing code and opens the device it always did.

A run traces rays only when three things hold, and the startup log says which one failed:

1. the build carried the feature (`ray tracing | state=off reason="feature not compiled"`);
2. the device is on the Vulkan backend (`reason="not the Vulkan backend"`);
3. the adapter offers the ray tracing extensions wgpu asks for.

When everything holds, the log line is `ray tracing | state=on`.

**The provider host.** Ray tracing is the first provider the renderer hosts. It declares itself before the device exists - its name, its backend, the device features it wants, the roles it fills and how finely it works - and the renderer's host asks four gates in order: compile (is the code in this build?), project (did the project ask for it?), device (can this instance run it?) and update (does the game want it this frame?). The first gate that says no is the one printed, once per provider:

```text
rendering provider | provider="ray_tracing" state="off" gate="compile" reason="feature not compiled"
```

The device request is built from the declarations of the providers that can run, so a build without the feature asks for nothing it cannot use, and the answer is taken once instead of twice. The line above sits beside the `ray tracing` line, which keeps its exact text.

**Shadows.** A traced pass writes a mask of how much of the first directional light reaches each pixel, and the PBR shader multiplies that light by it. When the pass does not run, the mask reads as fully lit, so a build without ray tracing draws unshadowed light. There are no shadow maps: without ray tracing, nothing casts a shadow.

**Reflections.** A second traced pass finds the surface each pixel shows, mirrors the camera ray about that surface's normal, and writes the colour the mirrored ray finds, lit by the scene's first light - or, when the mirrored ray leaves the scene, the part of the sky panorama it points at. The PBR shader blends it in by how metallic and smooth the material is, so a matte surface is unchanged and a polished one shows what it faces.

**Switching them per update.** The project decides with the `RayTracedShadows` and `RayTracedReflections` resources. Both default to on, so a build that can trace does. The render frame carries one toggle set keyed by role name - `shadow_visibility` and `reflection_colour` - rather than a boolean per feature, so a renderer never reads the world for it and a project can drop a role without a new field. A provider runs while any role it fills is wanted. A renderer that cannot trace ignores the set. Play leaves them alone, because they are a viewing setting rather than project state.

**The shaders.** Six stages live in the GPU renderer's own `res/shaders/raytracing/`: a ray generation, miss and closest-hit stage for shadows, and the same three for reflections. They cook to SPIR-V (`.spv`), because the renderer records the dispatch with raw Vulkan (`vkCmdTraceRaysKHR`), which takes SPIR-V modules and nothing else. wgpu 31's own ray tracing pipeline is not a replacement yet: it parses its stages through naga, which refuses a SPIR-V ray tracing module with `UnsupportedCapability(RayTracingKHR)`, so it would need all six stages in WGSL first. A WGSL pipeline does build and dispatch through wgpu 31's API - its miss stage runs and its payload round-trips - but on the machine that tried it (wgpu 31.0.1 over Vulkan) no ray ever reached geometry, with no validation error, so the port of the passes waits until that is understood. Editing a stage reloads the renderer rather than hot reloading the shader.

If building the acceleration structures fails, the log says `ray tracing structures are off`, and the update draws without traced shadows and reflections. A driver problem never stops the picture.

## How is a present mode chosen?

Surfaces present with vsync (`Fifo`) by default. The project's `engine.present_mode` setting asks for `immediate` or `low_latency`, and an extra surface can ask through its `SurfaceOptions`. A mode the driver does not offer falls back to vsync, with a warning. The log line `present mode chosen` says which mode each surface got. A shipped build bakes the setting at build time; `PILL__ENGINE__PRESENT_MODE` overrides it for one run.

## How do I see what the GPU renderer is doing?

### Which log lines matter?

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
| `ray tracing                                        | state=...`                                                                | whether this run traces rays, and why not |
| `renderer reattached to the window`                 | the renderer was hot reloaded and is drawing again (`engine::hot_reload`) |
| `rendering paused` / `rendering resumed`            | the data layout changed and the renderer could not, or now can, follow    |

### How do I measure GPU time?

Set `engine.gpu_profiling: true`, or `PILL__ENGINE__GPU_PROFILING=1` for one run. The renderer then logs each pass's GPU time, and the geometry passes' shader invocation counts, every 120 frames. A device without timestamp or pipeline statistics queries says so and runs without them. Tracy shows the CPU side through the zones named in [What does `render` do every update?](#what-does-render-do-every-update).

Run these from the repository root:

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

A shipped build reads no environment variable at runtime, so set the setting or the variable before `pill.py build` to bake it into that build.

See [Profiling](../other/profiling.md) for Tracy and [Environment variables](../configurations/environment_variables.md) for every switch.

## What are its current limitations?

- **Directional and ambient lights only.** There are no point or spot lights, and only the first four directional lights reach the shaders.
- **Shadows need ray tracing.** There are no shadow maps.
- **Fog is always off.** The engine parameters keep the fog pair at zero, and no frontend sets it.
- **Under the PBR chain, unclaimed instances are not drawn**, and neither are the default-material fallbacks (see [Which instances does a geometry pass draw?](#which-instances-does-a-geometry-pass-draw)).
- **No surface reports HDR output.** `RenderCapabilities::hdr` is `false`.
- **Meshes import from `.obj` only.**
- **A build carries two wgpu versions.** The renderer links wgpu 31, and the editor's `egui-wgpu` painter still requires wgpu 30, so a development or editor build links both. They never share a device or a resource, and `devops/tests/crate_budget.json` names the duplicate versions so the second copy stays a visible decision.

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

- [Rendering resources](rendering_resources.md): how materials, shaders and textures reach the renderer.
- [Surfaces and overlays](surfaces_and_overlays.md): several windows, the overlay, picking and previews.
- [The software renderer](software_renderer.md): the same render frame, drawn without a GPU.
- [Optional rendering providers](rendering_providers.md): how ray tracing, DLSS and similar features plug into the renderer, and how a build leaves them out.
