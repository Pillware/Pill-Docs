# Why rendering is split into crates and renderers

## Summary

Rendering is split so that **only the renderer links a graphics library**. The host talks to the renderer through a small contract crate, a project talks only to the rendering data crate, and both renderers share the code that builds the render frame. Everything outside the renderer is plain data or plain functions.

That split is what lets the same project run headless, draw with the GPU in a window or a web page, or on the processor on an embedded device, and hot reload its renderer while it keeps running. This page explains each crate, how Pill picks the one renderer a run uses, and how that renderer is attached and reloaded. [The software renderer](software_renderer.md#what-is-a-software-renderer-config) explains what an embedded device's software renderer may draw.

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

| Crate                    | Holds                                                                              | Links a graphics library | Registers                                | In a run                                                 |
| ------------------------ | ---------------------------------------------------------------------------------- | ------------------------ | ---------------------------------------- | -------------------------------------------------------- |
| `pill_renderer_api`      | the contract: `PillRenderer`, `RenderFrame`, the camera, surfaces, the light block | no                       | nothing                                  | always: the host links it                                |
| `pill_rendering`         | the components, the seven asset types, `RenderingManager`                          | no                       | every rendering component and asset type | always; first of all modules when a renderer is selected |
| `pill_rendering_core`    | filling the render frame, camera and projection maths, draw order, picking maths   | no                       | nothing                                  | compiled into whichever renderer runs                    |
| `pill_rendering_shaders` | the built-in HLSL shaders and, for the GPU renderer, their cooked WGSL             | no                       | nothing                                  | compiled into the GPU renderer                           |
| `pill_renderer`          | the GPU renderer                                                                   | **wgpu**                 | the `rendering` system only              | only when there is a window to draw into                 |
| `pill_software_renderer` | the software renderer and its rasterizer                                           | no                       | the `rendering` system only              | only when there is a window or a display                 |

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

| Method                                                  | What it does                                                                                         |
| ------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| `render(frame, assets)`                                 | draws one render frame from the asset store and presents it; returns `Presented` or `Skipped`        |
| `resize_surface`, `set_surface_viewport`                | tells the renderer a surface's new size, or a rectangle inside it to draw into                       |
| `attach_surface`, `detach_surface`, `set_surface_ready` | adds or removes another window, or says whether one may present now                                  |
| `invalidate_assets`                                     | forgets what was uploaded, so the next `render` rebuilds everything                                  |
| `take_snapshot_results`                                 | hands over the editor's picks and previews the GPU has finished                                      |
| `display_frame`, `set_frame_byte_order`                 | for a renderer that draws on the processor: the finished pixels, and the byte order to store them in |
| `capabilities`, `metrics`, `frame_handover`             | what the renderer can do, what the last update cost, and how it hands frames to a display            |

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

::: warning A change to `pill_renderer_api` needs a host restart
Hot reload never picks it up, because the host itself links the contract. Every other rendering crate reloads while the project runs.
:::

`MeshRendererComponent`, the material asset and the pass and pipeline assets are rendering data, not part of the contract, so they live in the data crate, which hot reloads. Only what every renderer must understand stays in the contract. A renderer says which data crate it draws with through `renderer_data` in its own manifest, so two renderers can share one data crate, as `pill_renderer` and `pill_software_renderer` share `pill_rendering`.

## Why are the data and the drawing separate crates?

Because they are needed in different places and change at different speeds.

- **A project depends on the data, never on a renderer.** A project names `MeshRendererComponent`, `Material` and `RenderingManager`, so its DLL links the crate that defines them. If that crate linked wgpu, every project build, and every project hot reload, would carry it.
- **A headless run needs the data but cannot draw.** Test suites and servers spawn cameras, load materials and save scenes. The host therefore loads the data crate in every run, headless too, and loads a renderer only when there is something to draw into. When a renderer is selected, the data crate loads before every other module, because extensions and the project may use its components. Without the data crate, a scene loader would not know `MeshRendererComponent` and would drop it.
- **Reloading the drawing code must not touch the world.** When a module registers a component or asset type, the world keeps pointers into that module's DLL. The data crate registers every rendering type. A renderer registers only its `rendering` system, so reloading it touches no component column and no asset table.
- **The editor and C# need the data, not the drawing.** The Inspector shows a mesh renderer's fields, and C# projects reach the same types through the data crate's `managed/` folder. None of that draws anything.

> **Example:** you change how the GPU renderer batches draws. The host rebuilds only `pill_renderer`, detaches the old renderer, attaches the new one and logs `renderer reattached to the window`. The 10,000 `MeshRendererComponent`s in the world are not touched, migrated or checked.
>
> Now you add a field to `MeshRendererComponent`. That is a real data change: the host reloads the data crate, migrates every stored `MeshRendererComponent` to the new layout, and then rebuilds the renderer against the new data, all at the same update boundary.

| Question                              | `pill_rendering` (data)         | a renderer                  |
| ------------------------------------- | ------------------------------- | --------------------------- |
| Does the project depend on it?        | yes                             | no                          |
| Loaded in a headless run?             | yes                             | no                          |
| Links a graphics library?             | no                              | the GPU renderer links wgpu |
| Registers components and asset types? | all of them                     | none                        |
| Registers systems?                    | none                            | the `rendering` system      |
| Does reloading it touch the world?    | yes: it migrates its components | no                          |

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

`pill_rendering_shaders` holds the built-in shaders' HLSL sources: the shared headers, the lit, fullscreen and sky stages, and the unlit, lambert and toon built-ins. It is a crate of its own so that neither renderer has to depend on the other to find its shaders, and the data crate stays free of them.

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

| Mode                  | Where the renderer comes from               | How it is attached                                                                    |
| --------------------- | ------------------------------------------- | ------------------------------------------------------------------------------------- |
| development, windowed | a DLL the development host builds and loads | the `pill_renderer_attach` export, which blocks until the renderer exists             |
| shipping, windowed    | linked statically into the executable       | the crate's `attach` function, which returns an `AttachFuture` the frontend blocks on |
| browser               | linked statically, compiled to WebAssembly  | the same future, awaited, because a browser cannot block                              |
| embedded device       | linked statically into the image            | attached with no window, at the size of the display the project registered            |
| headless, any mode    | not loaded                                  | `HeadlessRenderer`                                                                    |

`attach` returns a future because creating a GPU device takes time, and a browser only finishes that work once control returns to its event loop. The software renderer returns a future too, so both renderers are attached the same way, even though it only allocates its framebuffer.

::: details How does the renderer cross the DLL boundary in development?
As a boxed `PillRenderer` behind a raw pointer. The host wraps it in a module renderer, calls the trait through it, and hands it back to the module's `pill_renderer_detach` export to be dropped. The module allocated the renderer, so the module frees it, while its DLL is still loaded. Attach and detach are two separate named exports, so a missing one fails at load time with its name.
:::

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

The resources, components and assets that cross the DLL boundary each have a **pinned shared name**: the host and every generation of a renderer find the same type by it. Tests assert the exact strings.

::: warning Never "correct" a pinned shared name
A shared name is an identity, not a path. Changing one registers a second type beside the first, and the values stored under the old name go stale. Some names still say `pill_rendering` although the type lives in the contract crate. That is on purpose.
:::

| Resource, component or asset                                                                                                   | Pinned shared name                 |
| ------------------------------------------------------------------------------------------------------------------------------ | ---------------------------------- |
| `RenderFrame`                                                                                                                  | `pill_rendering::RenderFrame`      |
| `RenderingManager`                                                                                                             | `pill_rendering::RenderingManager` |
| `CameraComponent`                                                                                                              | `pill_rendering::CameraComponent`  |
| `MeshRendererComponent`, `DirectionalLightComponent`, `AmbientLightComponent`                                                  | `pill_rendering::<type name>`      |
| `SkyComponent`, `FogComponent`, `PostProcessingComponent`                                                                      | `pill_rendering::<type name>`      |
| the assets: `Mesh`, `Texture`, `Shader`, `Material`, `RenderPass`, `RenderingPipeline`, `PostProcessProfile`                   | `pill_rendering::<type name>`      |
| `TransformComponent`                                                                                                           | `pill_engine::TransformComponent`  |
| `SurfaceCameras`, `DebugDraw`, `GizmoRegistry`, `DisplayOutputSlot`                                                            | `pill_renderer_api::<type name>`   |
| `SelectionOutlines`, `PickRequests`, `PickResults`, `PreviewRequests`, `PreviewResults`, `SnapshotRequests`, `SnapshotResults` | `pill_renderer_api::<type name>`   |

A type can also list the names it was stored under before. `RenderFrame`, the camera, the sky component and every asset type except `PostProcessProfile`, which came later, still answer to the names they had before the rendering crates were renamed. A snapshot, a `.meta` file or a scene saved then still finds its value.

### What does each kind of edit rebuild?

| Edit                             | What is rebuilt                                                   | What is kept                        |
| -------------------------------- | ----------------------------------------------------------------- | ----------------------------------- |
| a material, texture or mesh file | that asset's copy in the renderer, plus the materials that use it | everything else                     |
| an `.hlsl` source                | that shader, its materials and the passes that use it             | every module                        |
| a renderer's code                | the whole renderer and its caches                                 | the world, the assets, the pipeline |
| `pill_rendering_core`            | the renderer that links it                                        | the world, the assets, the pipeline |
| `pill_rendering` code            | the data crate, then the renderer                                 | the world's values, migrated        |
| `pill_renderer_api`              | nothing: it needs a host restart                                  | n/a                                 |
| the project's code               | nothing in rendering                                              | everything                          |

[Rendering resources](rendering_resources.md#what-happens-when-a-shader-is-edited-while-the-project-runs) follows a shader edit in detail.

## What does Play do to rendering state?

Each rendering resource declares what an editor Play session does with it.

- `RenderingManager` is copied when Play starts and put back at Stop, so a pipeline the project selects while playing is undone.
- `SurfaceCameras`, `SelectionOutlines` and the pick, preview and snapshot resources are left alone. They are the editor's own infrastructure, not project state.
- Assets are not world state, so a material changed during Play stays changed after Stop.

## What warns about components the renderer ignores?

The host does. A renderer lists the components it reads in `RenderCapabilities::consumed_components`. The host compares that list with the rendering components the project's entities carry, and logs `entities carry a render component the active renderer does not draw; it has no effect on the picture` when it finds one the renderer ignores.

This catches a component that only another renderer's data crate draws. The list is built from the component types themselves, so it cannot drift from them.

Both renderers report the same list, from `pill_rendering_core`:

| Component                                                  | GPU renderer | Software renderer              |
| ---------------------------------------------------------- | ------------ | ------------------------------ |
| transform, camera, mesh renderer, the two light components | reads        | reads                          |
| `FogComponent`                                             | reads        | reads, using its fixed `color` |
| `SkyComponent`, `PostProcessingComponent`                  | reads        | **ignores, without a warning** |

So a sky or a post-processing profile in a project the software renderer draws changes nothing, and the log does not say so.

## Where is this configured?

| Setting or tag               | Where                                                | What it does                                                            |
| ---------------------------- | ---------------------------------------------------- | ----------------------------------------------------------------------- |
| `host.renderer`              | `project_settings.yaml`                              | names the renderer, or `none` for headless; empty picks the enabled one |
| `modules.<renderer>.enabled` | `project_settings.yaml`                              | enables a renderer module                                               |
| `renderer_data`              | a renderer's `Cargo.toml`, `[package.metadata.pill]` | makes a module a renderer, and names its data crate                     |
| `renderer_target`            | a renderer's `Cargo.toml`, `[package.metadata.pill]` | the targets a renderer serves; only checked, never used to choose       |

## Where does each part live?

| What                                               | Where                                                                                                                            |
| -------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| `PillRenderer`, `HeadlessRenderer`, `DisplayFrame` | `modules/rendering/pill_renderer_api/src/api.rs`                                                                                 |
| The render frame and the pass vocabulary           | `modules/rendering/pill_renderer_api/src/frame.rs`                                                                               |
| The light block                                    | `modules/rendering/pill_renderer_api/src/lights.rs`                                                                              |
| The display output an embedded device registers    | `modules/rendering/pill_renderer_api/src/display_output.rs`                                                                      |
| The data crate                                     | `modules/extensions/rendering/pill_rendering_core/modules/runtime/data/`                                                         |
| The shared logic                                   | `modules/extensions/rendering/pill_rendering_core/modules/runtime/core/`                                                         |
| The shared shader sources                          | `modules/extensions/rendering/pill_rendering_core/modules/runtime/shaders/`                                                      |
| The GPU renderer                                   | `modules/extensions/rendering/pill_renderer/modules/runtime/`                                                                    |
| The software renderer and its crates               | `modules/extensions/rendering/pill_software_renderer/modules/runtime/`                                                           |
| Picking a renderer in a development run            | `modules/hosting/pill_development_host/src/config.rs` (`resolve_renderer`)                                                       |
| Picking a renderer in a shipping build             | `devops/tools/generate_shipping_bundle.py` (`load_renderer`), `modules/hosting/pill_settings/src/resolve.rs` (`chosen_renderer`) |
| Loading and reloading a renderer                   | `modules/hosting/pill_development_host/src/renderer_module.rs`, `runtime.rs`                                                     |
| The attach and detach exports                      | each renderer's `src/module_entry.rs`                                                                                            |
| Calling `render` every update                      | `modules/hosting/pill_player/src/rendering.rs`                                                                                   |
| Attaching to an embedded device's display          | `modules/hosting/pill_player/src/display_rendering.rs`                                                                           |

## Where to read next

- [How each update is drawn](frame_drawing.md): what the `rendering` system writes into the render frame.
- [The software renderer](software_renderer.md): how it draws on the processor, what an embedded device's software renderer config lets it draw, and the check that agrees it with the build.
- [Build configurations inside the engine](../configurations/build_configurations.md): build targets, embedded device config folders and the embedded device build.
- [Hot reloading](../levels/hosting/hot_reloading.md): the general reload transaction a renderer's reload builds on.
