# Why rendering is split into crates and renderers

## Summary

Rendering is split so that **only the renderer links a graphics library**. The host talks to the renderer through a small contract crate, a project talks only to the rendering data crate, and both renderers share the code that builds the render frame. Everything outside the renderer is plain data or plain functions.

That split is what lets the same project run headless, draw with the GPU in a window or a web page, or on the processor on an embedded device, and hot reload its renderer while it keeps running. This page explains each crate, how Pill picks the one renderer a run uses, how that renderer is attached and reloaded, and how an embedded device config's render profile limits what the software renderer draws.

This page assumes you have read the [Rendering overview](rendering_overview.md).

## At a glance

```text
                 pill_renderer_api   ◄─────────── the host links this, in every mode
                 the renderer contract
                          ▲
       ┌──────────────────┼────────────────────────┐
       │                  │                        │
  pill_rendering     pill_rendering_core     pill_rendering_shaders
  the data crate     the shared logic        the shared shader sources
       ▲                  ▲                        ▲
       │                  │                        │  (GPU renderer only)
       ├──────────────────┼────────────────────────┤
       │                  │                        │
  pill_renderer                         pill_software_renderer
  the GPU renderer (wgpu)               the software renderer (no graphics library)
```

| Crate                    | Holds                                                                        | Links a graphics library | Registers                                   | In a run                                         |
| ------------------------ | ---------------------------------------------------------------------------- | ------------------------ | ------------------------------------------- | ------------------------------------------------ |
| `pill_renderer_api`      | the contract: `PillRenderer`, `RenderFrame`, the camera, surfaces, the light block | no                  | nothing                                     | always: the host links it                        |
| `pill_rendering`         | the components, the six asset types, `RenderingManager`                     | no                       | every rendering component and asset type    | always; first of all modules when a renderer is selected |
| `pill_rendering_core`    | filling the render frame, camera and projection maths, draw order, picking maths | no                   | nothing                                     | compiled into whichever renderer runs            |
| `pill_rendering_shaders` | the built-in HLSL shaders and, for the GPU renderer, their cooked WGSL       | no                       | nothing                                     | compiled into the GPU renderer                   |
| `pill_renderer`          | the GPU renderer                                                             | **wgpu**                 | the `rendering` system only                 | only when there is a window to draw into         |
| `pill_software_renderer` | the software renderer and its rasterizer                                     | no                       | the `rendering` system only                 | only when there is a window or a display           |

## Why is drawing kept apart from everything else?

So that the only thing the world and the renderer share is plain data.

The `rendering` system writes the render frame with values from the contract crate: asset keys instead of handles, a copy of each camera instead of a reference, owned strings, `BTreeMap`s. The renderer reads that value for the length of one `render` call and keeps nothing that points back into it.

Three things follow from that:

- **A headless run uses the same update loop.** The frontend calls `HeadlessRenderer::render`, which returns `FrameOutcome::Skipped`, exactly where it would call a real renderer.
- **The renderer can be replaced while the project runs.** The host only needs the `PillRenderer` trait. It never names wgpu or a rasterizer.
- **The render frame is easy to test.** A test can fill a world, run the frame-building code and check the render frame without a GPU.

## What is the renderer contract?

The renderer contract is `pill_renderer_api`: the trait every renderer implements and the plain data it is handed. The host links it directly, so it is the only rendering crate the host knows by name.

The trait, `PillRenderer`, is what a frontend calls every update:

| Method                                  | What it does                                                                              |
| --------------------------------------- | ----------------------------------------------------------------------------------------- |
| `render(frame, assets)`                 | draws one render frame from the asset store and presents it; returns `Presented` or `Skipped` |
| `resize_surface`, `set_surface_viewport`| tells the renderer a surface's new size, or a rectangle inside it to draw into            |
| `attach_surface`, `detach_surface`, `set_surface_ready` | adds or removes another window, or says whether one may present now      |
| `invalidate_assets`                     | forgets what was uploaded, so the next `render` rebuilds everything                       |
| `take_snapshot_results`                 | hands over the editor's picks and previews the GPU has finished                           |
| `display_frame`, `set_frame_byte_order`   | for a renderer that draws on the processor: the finished pixels, and the byte order to store them in |
| `capabilities`, `metrics`, `frame_handover` | what the renderer can do, what the last update cost, and how it hands frames to a display |

Only `render`, `resize_surface`, `set_surface_viewport` and `invalidate_assets` have no default. The others answer "not supported" or "nothing", which is what a renderer with one surface and no display needs.

Besides the trait, the contract holds the data that crosses between the world and any renderer:

- the render frame (`RenderFrame`) and the pass vocabulary it carries (`PassKind`, `PassTarget`, `PassSettings`, `MaterialParameter`);
- `CameraComponent`, because every renderer draws through a camera;
- the light block (`LightBlock`), in the byte layout every lit shader reads;
- surfaces and camera bindings (`SurfaceId`, `SurfaceCameras`);
- debug drawing and component gizmos (`DebugDraw`, `GizmoRegistry`);
- the editor's requests: selection outlines, picks, previews and snapshots, under `editor`;
- where an embedded device's pixels go when no window shows them (`DisplayOutputSlot`).

### Why isn't the renderer's own data in the contract?

Because the host links the contract, so changing it means restarting the host. Keeping it small keeps that rare.

`MeshRendererComponent`, the material asset and the bloom chain are rendering data, not part of the contract, so they live in the data crate, which hot reloads. Only what every renderer must understand stays in the contract. A renderer says which data crate it draws with through `renderer_data` in its own manifest, so two renderers can share one data crate, as `pill_renderer` and `pill_software_renderer` share `pill_rendering`.

## Why are the data and the drawing separate crates?

Because they are needed in different places and change at different speeds.

- **A project depends on the data, never on a renderer.** A project names `MeshRendererComponent`, `Material` and `RenderingManager`, so its DLL links the crate that defines them. If that crate linked wgpu, every project build, and every project hot reload, would carry it.
- **A headless run needs the data but cannot draw.** Test suites and servers spawn cameras, load materials and save scenes. The host therefore loads the data crate in every run, headless too, and loads a renderer only when there is something to draw into. When a renderer is selected, the data crate loads before every other module, because extensions and the project may use its components. Without the data crate, a scene loader would not know `MeshRendererComponent` and would drop it.
- **Reloading the drawing code must not touch the world.** When a module registers a component or asset type, the world keeps pointers into that module's DLL. The data crate registers every rendering type. A renderer registers only its `rendering` system, so reloading it touches no component column and no asset table.
- **The editor and C# need the data, not the drawing.** The Inspector shows a mesh renderer's fields, and C# projects reach the same types through the data crate's `managed/` folder. None of that draws anything.

> **Example:** you change how the GPU renderer batches draws. The host rebuilds only `pill_renderer`, detaches the old renderer, attaches the new one and logs `renderer reattached to the window`. The 10,000 `MeshRendererComponent`s in the world are not touched, migrated or checked.
>
> Now you add a field to `MeshRendererComponent`. That is a real data change: the host reloads the data crate, migrates every stored `MeshRendererComponent` to the new layout, and then rebuilds the renderer against the new data, all at the same update boundary.

| Question                                 | `pill_rendering` (data)         | a renderer                     |
| ---------------------------------------- | ------------------------------- | ------------------------------ |
| Does the project depend on it?           | yes                             | no                             |
| Loaded in a headless run?                | yes                             | no                             |
| Links a graphics library?                | no                              | the GPU renderer links wgpu    |
| Registers components and asset types?    | all of them                     | none                           |
| Registers systems?                       | none                            | the `rendering` system         |
| Does reloading it touch the world?       | yes: it migrates its components | no                             |

The split has one cost. A renderer compiles in its own copy of the data crate's types, so when the data crate changes, the renderer must be rebuilt too, even if its own code did not change. The development host does that automatically (see [What happens when rendering code is hot reloaded?](#what-happens-when-rendering-code-is-hot-reloaded)).

## Why is there a shared logic crate?

Because two renderers draw the same render frame. `pill_rendering_core` holds the part every renderer needs and none of them owns:

- filling the render frame from the world (`frame`);
- turning a camera and a transform into matrices (`camera`), and an instance into its model matrix (`instance`);
- the key a draw queue sorts by (`draw_order`);
- projecting debug geometry to the screen (`projection`);
- turning a screen point into a ray and testing it against a mesh (`picking`);
- the 5 by 7 bitmap font debug labels are drawn in (`debug_font`).

It links the data crate and the contract, links no graphics library and registers nothing. Each renderer compiles it into its own image, so the GPU renderer and the software renderer fill the render frame with the same code, and only the drawing differs.

### And the shared shader crate?

`pill_rendering_shaders` holds the built-in shaders' HLSL sources: the shared headers, the lit, fullscreen and skybox stages, and the unlit, lambert and toon built-ins. It is a crate of its own so that neither renderer has to depend on the other to find its shaders, and the data crate stays free of them.

Its `wgsl` feature decides whether the sources are cooked to WGSL and embedded. The GPU renderer and the development host turn it on. The software renderer does not link the crate at all: it runs the built-in shaders as generated Rust from its own `shader_generated` crate (see [The software renderer](software_renderer.md#how-do-shaders-run-on-the-processor)).

## How does Pill pick the renderer?

A run uses **exactly one** renderer, and the project's settings decide which.

A module counts as a renderer when its manifest names the data crate it draws with, under `[package.metadata.pill]`:

```toml
[package.metadata.pill]
renderer_data = "pill_rendering"
```

The rules, in order:

1. **`host.renderer: none`** in `project_settings.yaml` selects no renderer. The run is headless.
2. **`host.renderer: <module>`** selects that module. It must be enabled under `modules:`, and so must the data crate it names.
3. **`host.renderer` empty** selects the one enabled module that names a data crate. Two such modules are an error naming both; none means headless.

The same rules apply in a development run (`pill_development_host`'s `resolve_renderer`) and in a shipping build (the bundle generator's `load_renderer`, and the settings resolver for a build target). A shipping bundle links only the renderer the rules select, so the executable carries one renderer and never both.

### Why only one renderer per run?

Because both renderers register a system named `rendering`, and both write the same render frame. Two of them would fill the frame twice and draw twice. Picking one also keeps the other renderer's code out of the build: an embedded device never carries wgpu, and a standalone build never carries the rasterizer it does not use.

### Which renderer may an embedded device use?

Only one tagged for it. A renderer declares the targets it serves with `renderer_target` in its manifest:

```toml
[package.metadata.pill]
renderer_data = "pill_rendering"
renderer_target = 'cfg(target_os = "espidf")'
```

`pill_software_renderer` declares `espidf`, and `pill_renderer` declares nothing. The tag does not choose a renderer. It only lets the build refuse a wrong one: an embedded device build whose selected renderer is not tagged for `espidf` stops before cargo runs.

> **Example:** a project enables `pill_renderer`. A standalone build links `pill_renderer`. An embedded device build of the same project stops with an error saying `pill_renderer` is not written for the device. To build for an embedded device, the project enables `pill_software_renderer` instead, as `examples/cube_esp32/cube_esp32_rust` does. That project then draws with the software renderer in a window too, as a preview of the embedded device.

### Does the editor follow `host.renderer`?

The editor ignores `host.renderer: none`, because an editor without a renderer has nothing to show in its Scene and Game views. It still uses the renderer the project enables.

## How is the renderer attached in each mode?

The same renderer code is reached in four ways, and a headless run uses a stub.

| Mode                            | Where the renderer comes from               | How it is attached                                                         |
| ------------------------------- | ------------------------------------------- | -------------------------------------------------------------------------- |
| development, windowed           | a DLL the development host builds and loads | the `pill_renderer_attach` export, which blocks until the renderer exists  |
| shipping, windowed              | linked statically into the executable       | the crate's `attach` function, which returns an `AttachFuture` the frontend blocks on |
| browser                         | linked statically, compiled to WebAssembly  | the same future, awaited, because a browser cannot block                   |
| embedded device           | linked statically into the image            | attached with no window, at the size of the display the project registered   |
| headless, any mode              | not loaded                                  | `HeadlessRenderer`                                                         |

`attach` returns a future because creating a GPU device takes time, and a browser only finishes that work once control returns to its event loop. The software renderer returns a future too, so both renderers are attached the same way, even though it only allocates its framebuffer.

In development, the renderer crosses the DLL boundary as a boxed `PillRenderer` behind a raw pointer. The host wraps it in a module renderer, calls the trait through it, and hands it back to the module's `pill_renderer_detach` export to be dropped. The module allocated the renderer, so the module frees it, while its DLL is still loaded. Attach and detach are two separate named exports, so a missing one fails at load time with its name.

On an embedded device, there is no window. The project inserts a `DisplayOutputSlot` resource holding the code that sends pixels to its display, and the player attaches the renderer at that display's size. [The software renderer](software_renderer.md#how-do-the-pixels-reach-a-screen) explains what happens to the pixels after that.

## What happens when rendering code is hot reloaded?

Rendering survives a hot reload because **the world never holds anything that belongs to the renderer**. A new renderer starts with empty caches and builds everything again from the world and the asset store.

### What happens when a renderer is edited?

The development host keeps the renderer out of its general extension list, because a renderer reload needs one step a normal reload does not have: the old renderer must be dropped before its DLL is unloaded.

1. The host builds and loads the new renderer DLL. The old renderer keeps drawing until this succeeds.
2. In the reload's before-commit step, the host detaches the old renderer. Its destructor runs inside the old DLL, which is still loaded.
3. The host attaches the new renderer to the same window through `pill_renderer_attach`, and replays the primary surface's viewport and pacing and every extra surface onto it.
4. The new renderer starts with empty caches, so its first `render` uploads every asset and builds every chain.

The host logs `renderer reattached to the window`, with the number of `rendering` systems, which must be exactly one.

The first load happens when the window opens, after the project has filled the world. A first load that fails clears only the renderer's own systems. The window stays blank and the scene is untouched until the next renderer edit builds.

### What happens when the shared logic is edited?

The renderer reloads, exactly as if one of its own files had changed.

A renderer compiles `pill_rendering_core` into its own image, so a change there needs a rebuild of the renderer. The host watches the source folders of every crate a renderer depends on by path under `extensions/`, not only the renderer's own `src`. A save in `pill_rendering_core`, or in one of the software renderer's own crates such as `shader_runtime`, therefore rebuilds and reloads the renderer that links it.

The engine's own crates are not watched this way. The host links them too, so changing one needs a host restart, not a module reload.

### What happens when the data crate reloads?

The renderer holds a compiled copy of the data crate's types, so it is rebuilt **at the same update boundary**, before any update runs with mismatched code.

1. The data crate reloads like any extension. Its `register` runs again: it points the component and asset tables at the new DLL.
2. The host compares the data crate's component layouts from before and after, logs `the renderer's data crate reloaded; rebuilding the renderer against it`, and asks the renderer to rebuild.
3. The renderer reloads as described above.

If a component's layout changed and the renderer could not be rebuilt, loaded or attached, the host turns off the renderer's systems and logs `rendering paused`. The window keeps its last picture, because drawing with a renderer compiled against the old layout would read components as the wrong type. The next renderer build that loads logs `rendering resumed`.

### What must the render frame never hold?

Anything that points into a DLL, because a value in the world outlives the DLL that created it.

- **Asset keys, not handles or pointers.** An `AssetKey` packs the asset's generation above its slot index, so a key to a deleted asset never matches the asset that later reuses its slot.
- **`BTreeMap`, never `HashMap`.** An empty `HashMap` points at a static inside the DLL that created it. After that DLL is unloaded, reading the map crashes. The render frame, `Material` and `RenderPass` all use `BTreeMap` for this reason.
- **Owned copies.** Each surface's camera is copied into the frame. `RenderCapabilities::consumed_components` is a `Vec<String>`, not a `&'static` slice, because a renderer builds it inside its own DLL.
- **No state that belongs to one renderer generation.** "Which UI producer did I last log" is a static inside the renderer. A reload gives the new generation fresh statics, so it starts over.

The resources that cross the DLL boundary each have a **pinned shared name**: the host and every generation of a renderer find the same resource by it. Tests assert the exact strings. A name is an identity, not a path, so "correcting" one would register a second resource and leave the first one stale.

| Resource or component                                   | Pinned shared name                                    |
| ------------------------------------------------------- | ----------------------------------------------------- |
| `RenderFrame`                                           | `pill_rendering::RenderFrame`                         |
| `RenderingManager`                                      | `pill_rendering::RenderingManager`                    |
| `CameraComponent`                                       | `pill_rendering::CameraComponent`                     |
| `MeshRendererComponent`, `DirectionalLightComponent`, `AmbientLightComponent` | `pill_rendering::<type name>`   |
| `TransformComponent`                                    | `pill_engine::TransformComponent`                     |
| `SurfaceCameras`, `DebugDraw`, `GizmoRegistry`, `DisplayOutputSlot` | `pill_renderer_api::<type name>`            |
| `SelectionOutlines`, `PickRequests`, `PickResults`, `PreviewRequests`, `PreviewResults`, `SnapshotRequests`, `SnapshotResults` | `pill_renderer_api::<type name>` |

A resource can also list the names it was stored under before. `RenderFrame` still answers to `pill_master_renderer::RenderFrame`, so a snapshot saved before the rename still finds its value.

### What does each kind of edit rebuild?

| Edit                                         | What is rebuilt                                                   | What is kept                         |
| -------------------------------------------- | ----------------------------------------------------------------- | ------------------------------------ |
| a material, texture or mesh file             | that asset's copy in the renderer, plus the materials that use it | everything else                      |
| an `.hlsl` source                            | that shader, its materials and the passes that use it             | every module                         |
| a renderer's code                            | the whole renderer and its caches                                 | the world, the assets, the pipeline  |
| `pill_rendering_core`                        | the renderer that links it                                        | the world, the assets, the pipeline  |
| `pill_rendering` code                        | the data crate, then the renderer                                 | the world's values, migrated         |
| `pill_renderer_api`                          | nothing: it needs a host restart                                  | n/a                                  |
| the project's code                           | nothing in rendering                                              | everything                           |

[Rendering resources](rendering_resources.md#what-happens-when-a-shader-is-edited-while-the-project-runs) follows a shader edit in detail.

### What does Play do to rendering state?

Each rendering resource declares what an editor Play session does with it.

- `RenderingManager` is copied when Play starts and put back at Stop, so a pipeline the project selects while playing is undone.
- `SurfaceCameras`, `SelectionOutlines` and the pick, preview and snapshot resources are left alone. They are the editor's own infrastructure, not project state.
- Assets are not world state, so a material changed during Play stays changed after Stop.

## What is a render profile?

A **render profile** describes what one embedded device config's software renderer may draw: which shading tiers, which kinds of pass, which texture features, and how much memory the renderer may use. The capability check and the renderer on the embedded device read the same profile, so the build and the embedded device agree on the answer.

Only the software renderer follows a render profile. The GPU renderer takes its limits from the GPU it opened. The `standalone` build target names no embedded device config, so a standalone build carries no profile, and the software renderer keeps its own defaults there.

A render profile is plain data, and nothing asks the hardware. The numbers live in the embedded device config's own file, `pill_software_renderer.yaml`, beside its ESP-IDF settings under `modules/frontends/pill_embedded/res/embedded_device_configs/<name>/`. The build, the development host, the capability check and the shipping bundle all read one resolution of that file.

| Embedded device config folder | Shading tiers | Offscreen targets | Second framebuffer     |
| ----------------------- | ------------- | ----------------- | ---------------------- |
| `esp32_c6_devkitc_1_n8` | flat, Gouraud | none              | none                   |
| `xiao_esp32c6`          | flat, Gouraud | none              | none                   |
| `xiao_esp32s3`          | all three     | none              | strips in internal RAM |
| `xiao_esp32s3_psram`    | all three     | RGBA8, in PSRAM   | a whole one in PSRAM   |

> **Example:** the ESP32-C6 has no floating point unit, so its file allows only the two cheaper tiers and no offscreen target:
>
> ```yaml
> # No floating point unit, so a material is shaded once per triangle or once per
> # vertex, never once per pixel.
> tiers: [flat, gouraud]
> default_tier: flat
> pass_kinds: [Geometry]
> offscreen_formats: []
> offscreen_memory: unavailable
> texture_ram_budget_bytes: 8192
> double_buffering: unavailable
> skybox: clear_or_gradient
> filtering: nearest
> max_resolution: [240, 240]
> ```

A key in that file is either a **capability**, which only the embedded device config may state, or a **choice**, which a project or a build target may change:

- **Capabilities** are what the hardware can do: `tiers`, `pass_kinds`, `offscreen_formats`, `filtering`, `mipmaps`, `cubemaps`, `shader_features` and the others the renderer marks as embedded-device-only. A project that writes one is refused, because a project cannot give a chip a feature it does not have.
- **Choices** include `default_tier`, the three memory budgets, `max_extra_outputs`, `depth_bits`, `max_resolution`, `double_buffering`, `on_unsupported` and `accept_fallbacks`. A build target sets them in its own overlay instead of needing an embedded device config file of its own.

> **Example:** the cube example's display is 240x280, while the C6 embedded device config's file assumes 240x240. Each of the example's builds sets `max_resolution: [240, 280]` under `modules.pill_software_renderer`, so the capability check measures the framebuffer and depth buffer at the display's real size.

Memory budgets are measured, not guessed. A budget stays unset until an embedded device reports it, because an unmeasured budget is not the same as a budget of zero.

## What does the capability check do?

The capability check compares what a project draws with a build target's render profile, before the build compiles anything. For each thing the profile cannot draw, it either takes a fallback with a warning or stops the build.

**Why check at build time?** An embedded device has no build log to read. A material it cannot draw would otherwise show up only as a wrong picture on a small screen. Checking at build time turns that into a report in the console where the build was started.

The check is a command, `pill_shader_check`, from the software renderer's `shader_translator` crate. `pill.py build` runs it for every build with an embedded device config. It:

1. reads the project's `*.material` and `*.render_pass` files;
2. reads each material's shader with naga, to find the features the shader needs: derivatives, `discard` and storage buffers;
3. checks that the framebuffer and depth buffer at `max_resolution` fit the profile's surface budget;
4. compares each requirement with the profile and writes one finding per requirement.

A **fallback** is a fixed substitute for something the profile cannot draw. Some fallbacks are allowed by default. The others change how the picture looks, not just how precisely it is filtered, so a build target has to accept them in `accept_fallbacks`:

| Fallback                    | What changes                                                            | Allowed by default |
| --------------------------- | ----------------------------------------------------------------------- | ------------------ |
| `tier_capped`               | a shading tier is lowered to the highest one the profile allows         | yes                |
| `skybox_to_clear_colour`    | a skybox becomes a clear colour                                         | yes                |
| `bilinear_to_nearest`       | bilinear filtering becomes nearest                                      | yes                |
| `mipmaps_dropped`           | a texture's mipmaps are dropped                                         | yes                |
| `project_shader_to_default` | a project's own shader does not run on the embedded device; the material draws without it | yes        |
| `hdr_to_ldr`                | an HDR offscreen target becomes RGBA8                                   | no                 |
| `skip_fullscreen_pass`      | a fullscreen pass is skipped                                            | no                 |
| `default_shader`            | a material whose shader needs a missing feature uses the default shader | no                 |

`on_unsupported` decides what happens to everything else. `degrade`, the default, takes every allowed fallback and prints each one as a warning. `refuse` stops the build at anything the profile cannot draw as written, for a build target that must match the editor exactly.

> **Example:** a material asks for per-pixel shading, and the build target uses the ESP32-C6 embedded device, which draws flat and Gouraud only. `tier_capped` is allowed by default, so with `on_unsupported: degrade` the check prints a warning and plans the material at Gouraud. With `on_unsupported: refuse`, the same material stops the build.

The command exits with 0 when everything draws as written or degraded, 1 when the build target refuses something, and 2 when the check could not run, for example because the build target does not exist or a file does not read. The build stops on 1 and on 2, because a check that could not run is not a pass.

The check writes its decisions to `resolved_plan.json`: the **resolved plan**. It records each material's tier, what each pass does and how each texture is stored. The bundle generator embeds the plan, uses it to choose which of the project's own shaders are compiled into the image as code, and hands it to the software renderer when the renderer attaches. The renderer draws each material at the tier the plan names, so the picture matches what the check reported.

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

## How does the software renderer use the render profile?

The shipping bundle carries the whole render profile, with the build target's changes already applied, as a value the generated code builds, and the resolved plan as the JSON the check wrote. When the renderer attaches, it applies the profile and reads the plan once, then follows both from the first update. The profile decides the defaults and limits, and the plan decides each material's tier, so the embedded device draws what the check agreed to.

```text
 embedded_device_configs/<name>/pill_software_renderer.yaml
        + the project's and the build target's choices
        │
        ▼
 the settings resolver ──► the render profile
        │
        ├──► pill_shader_check ──► the report, and resolved_plan.json
        │
        └──► the shipping bundle ──► the profile, built into the image
                                     (the plan picks the shaders to compile and each material's tier)
                                             │
                                             ▼
                                     the software renderer follows the profile and the plan
```

Applying the profile and the plan changes five things:

- **Each material's shading tier** is the tier the plan names, lowered to what the profile allows. A material the plan does not name draws at the renderer's tier, and a material without a plan falls back to its own request.
- **The renderer's default shading tier** becomes `default_tier`, lowered to a tier the profile allows. It is what a material without an entry of its own uses.
- **The texture budget and the use of mipmaps** follow the profile.
- **The largest surface** is `max_resolution`: the renderer allocates its framebuffer and depth buffer at the smaller of that size and the size the display driver reports.
- **`double_buffering`** decides how each finished picture reaches the display:

| `double_buffering`  | How each finished picture reaches the display                                                      |
| ------------------- | ------------------------------------------------------------------------------------------------ |
| `unavailable`       | one framebuffer: drawing and the transfer to the display take turns                                |
| `internal_strips`   | the picture goes out in strips through a second buffer in internal RAM, while the next strip is drawn; only for a display that accepts strips |
| `psram_framebuffer` | a second framebuffer in PSRAM: the display reads one picture while the next one is drawn           |

> **Example:** the C6 embedded device draws flat by default, so on a C6 every material draws flat, even one that asks for Gouraud. The cube example's `esp32_c6_gouraud` build target sets `default_tier: gouraud`, which raises the renderer's tier: materials that ask for Gouraud, or for no tier at all, then draw at Gouraud. A flat-against-Gouraud comparison is one build apart.

### Why is the render profile a crate of its own?

The profile types live in `pill_software_renderer_profile`, a small crate beside the software renderer, because three different programs need them and only one of them is the renderer:

- the **software renderer** follows the profile while it draws;
- **`pill_shader_check`** runs on the developer's machine and links naga, which an embedded device must never carry;
- the **shipping bundle** writes the profile as Rust values the embedded device's image builds.

The profile crate links neither naga nor the renderer, so the check can use it without pulling in the renderer, and the renderer can use it without pulling in naga. It also keeps the profile out of the renderer contract: the contract carries the render frame, and the profile belongs to the one renderer that draws under it.

## What warns about components the renderer ignores?

The host does. A renderer lists the components it reads in `RenderCapabilities::consumed_components`: the transform, the camera, the mesh renderer and the two light components. The host compares that list with the rendering components the project's entities carry, and logs `entities carry a render component the active renderer does not draw; it has no effect on the picture` when it finds one the renderer ignores.

This catches a component that only another renderer's data crate draws. The list is built from the component types themselves, so it cannot drift from them.

## Where is this configured?

| Setting or tag                                       | Where                                        | What it does                                                    |
| ---------------------------------------------------- | -------------------------------------------- | --------------------------------------------------------------- |
| `host.renderer`                                      | `project_settings.yaml`                      | names the renderer, or `none` for headless; empty picks the enabled one |
| `modules.<renderer>.enabled`                         | `project_settings.yaml`                      | enables a renderer module                                       |
| `renderer_data`                                      | a renderer's `Cargo.toml`, `[package.metadata.pill]` | makes a module a renderer, and names its data crate     |
| `renderer_target`                                    | a renderer's `Cargo.toml`, `[package.metadata.pill]` | the targets a renderer serves; only checked, never used to choose |
| `build_target_overrides.embedded_device.targets.<name>.modules.pill_software_renderer` | `project_settings.yaml` | one build target's render profile choices      |
| `pill_software_renderer.yaml`                        | `modules/frontends/pill_embedded/res/embedded_device_configs/<name>/` | one embedded device config's render profile                |

## Where does each part live?

| What                                             | Where                                                                                                                            |
| ------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------- |
| `PillRenderer`, `HeadlessRenderer`, `DisplayFrame` | `modules/rendering/pill_renderer_api/src/api.rs`                                                                                 |
| The render frame and the pass vocabulary         | `modules/rendering/pill_renderer_api/src/frame.rs`                                                                               |
| The light block                                  | `modules/rendering/pill_renderer_api/src/lights.rs`                                                                              |
| The display output an embedded device registers               | `modules/rendering/pill_renderer_api/src/display_output.rs`                                                                        |
| The data crate                                   | `modules/extensions/rendering/pill_rendering_core/modules/runtime/data/`                                                         |
| The shared logic                                 | `modules/extensions/rendering/pill_rendering_core/modules/runtime/core/`                                                         |
| The shared shader sources                        | `modules/extensions/rendering/pill_rendering_core/modules/runtime/shaders/`                                                      |
| The GPU renderer                                 | `modules/extensions/rendering/pill_renderer/modules/runtime/`                                                                    |
| The software renderer and its crates             | `modules/extensions/rendering/pill_software_renderer/modules/runtime/`                                                           |
| The render profile and the check's logic         | `.../pill_software_renderer/modules/runtime/profile/src/lib.rs`                                                                  |
| The capability check command                     | `.../pill_software_renderer/modules/runtime/shader_translator/src/main.rs`, `check.rs`                                           |
| Picking a renderer in a development run          | `modules/hosting/pill_development_host/src/config.rs` (`resolve_renderer`)                                                       |
| Picking a renderer in a shipping build           | `devops/tools/generate_shipping_bundle.py` (`load_renderer`), `modules/hosting/pill_settings/src/resolve.rs` (`chosen_renderer`) |
| Loading and reloading a renderer                 | `modules/hosting/pill_development_host/src/renderer_module.rs`, `runtime.rs`                                                     |
| The attach and detach exports                    | each renderer's `src/module_entry.rs`                                                                                            |
| Calling `render` every update                    | `modules/hosting/pill_player/src/rendering.rs`                                                                                   |
| Attaching to an embedded device's display                     | `modules/hosting/pill_player/src/display_rendering.rs`                                                                             |

## Where to read next

- [How each update is drawn](frame_drawing.md): what the `rendering` system writes into the render frame.
- [The software renderer](software_renderer.md): how the render profile's tiers and budgets shape the drawing.
- [Build configurations inside the engine](../configurations/build_configurations.md): build targets, embedded device config folders and the embedded device build.
- [Hot reloading](../levels/hosting/hot_reloading.md): the general reload transaction a renderer's reload builds on.
