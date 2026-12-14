# How each update is drawn

## Summary

At the end of every update, the `rendering` system reads the world and fills the **render frame**: the instances to draw, the pass chain, the camera of every surface, the lights, the sky and the fog, the clock, debug drawing, the editor's requests and the UI. Then the frontend hands the render frame and the asset store to the renderer, which draws and presents it.

Both renderers fill the render frame with the same shared function, `pill_rendering_core::frame::update_frame`. The render frame therefore means the same thing whichever renderer draws it, and both follow the same rules for running the pass chain. This page follows one update from the world to the presented picture.

This page assumes you have read the [Rendering overview](rendering_overview.md).

## At a glance

```text
 one update
 ─────────────────────────────────────────────────────────────────────────────────────
  your systems ─► scripts ─► `rendering` system (post_project) ───────────► frontend
                               │                                               │
                               │ reads resources and queries                   │
                               │ into plain values                             │
                               ▼                                               ▼
                    update_frame (pill_rendering_core)          AttachedRenderer::present
                      1. resolve the chain, if it changed         │
                      2. clock, debug, outlines,                  ├─ renderer.render(frame, assets)
                         instances, lights                        │    returns Presented or Skipped
                      3. a camera for each surface                │
                      4. the UI                                   └─ take_snapshot_results
                               │                                       into SnapshotResults
                               ▼
                       the RenderFrame resource
```

## When does the `rendering` system run?

At the end of every update, after every project system and every script. It is declared with:

```rust
#[system(name = "rendering", run_phase = "post_project", run_in_edit_mode = true)]
```

- **`post_project`** puts it after the project's own systems and scripts, so it always sees the final positions of this update.
- **`run_in_edit_mode`** keeps it running in the editor while nobody is playing, so the Scene view keeps drawing.

**Each renderer registers its own `rendering` system**, and both do the same thing. The system reads the world's resources and queries into plain values and hands them to `update_frame`. All the decisions live in that shared function, so the two systems cannot drift apart.

::: details Why does the system belong to the renderer, not to the data crate?
Because filling a render frame is only worth doing when something draws it. A headless run loads no renderer, so it has no `rendering` system and spends nothing on a render frame nobody reads. It also means a renderer reload replaces the system together with the renderer, so the system and the renderer always come from the same build.
:::

The system reads:

| From the world                                         | Used for                                                                  |
| ------------------------------------------------------ | ------------------------------------------------------------------------- |
| `AssetManager`                                         | resolving meshes, materials and the pipeline                              |
| `RenderingManager`                                     | the selected pipeline and the appended pipelines                          |
| `Time`                                                 | this update's duration                                                    |
| `SurfaceCameras`                                       | cameras bound to surfaces, and the grid switch                            |
| `DebugDraw`                                            | the debug lines, labels and gizmo handles systems drew                    |
| `SelectionOutlines`, `SnapshotRequests`, `EditorIcons` | the editor's outlines, picks and previews, and scene icons                |
| `UiFrameSlot`                                          | the UI the project published this update                                  |
| `RayTracedShadows`, `RayTracedReflections`             | whether the project wants traced shadows and reflections                  |
| cameras, drawables, directional and ambient lights     | queries over their components                                             |
| the sky, the fog and post-processing                   | queries over `SkyComponent`, `FogComponent` and `PostProcessingComponent` |

A world missing the render frame resource or the asset store is not an error. The system returns, and nothing is drawn.

## What does the render frame hold?

Everything a renderer needs for one update, as plain values.

| Field                                        | What it holds                                                                                            |
| -------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| `instances`                                  | one entry per drawable entity: its entity, transform, mesh key, material key and rendering order         |
| `passes`, `chain_source`, `chain_generation` | the pass chain, what it was resolved from, and a counter that moves each time it is resolved             |
| `append_passes`                              | passes other owners added after the chain, each with the surfaces it runs on                             |
| `surface_views`                              | the camera each surface draws through this update                                                        |
| `lights`                                     | the light block: up to four directional lights and the summed ambient light                              |
| `seconds`, `delta_seconds`, `sequence`       | the frame's own clock and the update's number, for shaders that animate                                  |
| `debug`                                      | debug lines, labels and gizmo shapes                                                                     |
| `outlines`                                   | the entities to outline, and the outline colour                                                          |
| `editor_views`, `grid_cell_size`             | the surfaces the editor looks through, and the scene grid's spacing                                      |
| `snapshot_requests`                          | the picks and previews the editor asked for                                                              |
| `icon_sheet`, `icon_quads`                   | the editor's scene icons                                                                                 |
| `provider_toggles`                           | which roles the project wants this update, keyed by role name (`shadow_visibility`, `reflection_colour`) |
| `sky`                                        | the material the scene's sky draws with, plus the panorama and appearance that material gives            |
| `post_processing`                            | the scene's post-processing materials, each matched to a running pass by the shader both name            |
| `fog`                                        | the fog's density and its colour, already resolved                                                       |
| `background`                                 | the colour the picture starts from: `RenderingManager::set_background`, or the engine's default grey     |
| `ui`                                         | the UI draw lists and the textures they sample                                                           |

The render frame is a world resource, so it outlives any one renderer. [Why rendering is split into crates and renderers](renderers_split.md#what-must-the-render-frame-never-hold) explains why it holds keys and `BTreeMap`s rather than handles and `HashMap`s.

## How does `update_frame` fill the render frame?

In four steps. The chain is resolved again only when it could have changed. Everything else is rebuilt every update.

1. **Resolve the pass chain**, if its inputs moved.
2. **Copy this update's values**: the clock, the debug geometry, the outlines, the instances, the lights, the sky, the fog and the background.
3. **Choose a camera for each surface**, and mark the surfaces the editor looks through.
4. **Publish the UI** the project produced.

### How is the pass chain resolved?

The project selects a **pipeline**: a `RenderingPipeline` asset, held by the `RenderingManager` resource, that lists `RenderPass` assets. Resolving turns that pipeline into plain `ResolvedPass` values the renderer can read without the asset store.

**Resolving happens only when it could change the answer.** `update_frame` builds a `ChainSource` from the asset store's revision, the selected pipeline's key and the list of appended pipelines. If that value is the one the render frame already holds, the chain is kept. Otherwise it is resolved again, and `chain_generation` goes up by one. A renderer compares that number with the one its own objects were built from, which costs one comparison per update.

Resolving walks the pipeline's entries:

1. **An entry switched off in the pipeline is skipped.** So is a pass asset switched off itself (`RenderPass.enabled`), which hides it from every pipeline that names it.
2. **A pass handle that no longer resolves is skipped.** One warning names how many were skipped.
3. **A pass keeps its own shader, parameters and textures.** A pass that names no shader leaves the field empty, and the renderer draws each instance through its own material's shader.
4. **The passes are sorted by `settings.order`.** The sort is stable, so passes with the same order keep the pipeline's order.
5. **A chain whose surface pass is not the single last pass is reported once**, because only the last pass's writes reach the window.

Three cases fall back:

| Situation                                  | The chain                                                                     |
| ------------------------------------------ | ----------------------------------------------------------------------------- |
| no pipeline selected                       | the **built-in chain**: one geometry pass with no shader, writing the surface |
| the selected pipeline no longer resolves   | the built-in chain, with a warning                                            |
| every pass of the pipeline is switched off | an empty chain, which asks for a cleared picture and nothing else             |

The built-in chain draws every instance through its own material's shader. That is the chain the software renderer runs when a project selects nothing. The GPU renderer installs the PBR pipeline when it registers, so a project that selects nothing runs the PBR chain there instead (see [The GPU renderer](renderer.md#what-is-the-default-pbr-chain)).

> **Example:** the project switches the bloom pass off in its pipeline while it runs. The asset store's revision moves, so the next `update_frame` resolves the chain again without the bloom pass and raises `chain_generation`. The GPU renderer sees the new number, rebuilds its pass objects for the shorter chain, and the next picture has no bloom. On the update after that, nothing moved, so the chain is kept and nothing is rebuilt.

### How are instances collected?

The system walks every entity that has a `TransformComponent` and a `MeshRendererComponent`, and `collect_instances` adds one `RenderInstance` for each one whose mesh and material are both in the asset store.

- **A dangling handle is skipped.** An entity whose mesh or material was deleted draws nothing, and the rest of the update draws normally. A deleted asset never fails the update.
- **The material is read, not only checked**, because its `rendering_order` travels with the instance. A renderer sorts its draws by it.
- **The last mesh and material pair is remembered.** Entities of one archetype usually share both, so when thousands of instances share one pair, almost every asset lookup is skipped.

The transform is copied as it is. `TransformComponent` holds the entity's world placement.

### How is each surface's camera chosen?

The primary surface and the other surfaces follow different rules.

- **The primary surface** (`SurfaceId::PRIMARY`, the window the renderer was attached to) uses the camera `SurfaceCameras` binds to it, when there is one. Otherwise it uses the enabled `CameraComponent` with the highest `priority`. When two cameras share the highest priority, the one with the lower entity id wins, so the choice does not change with the order a query happens to return them in.
- **Every other surface** draws only through the camera its binding names.
- **A surface with no camera this update is left out** of `surface_views`, and the renderer does not draw it. If no surface has a camera, the renderer skips the whole update and the window keeps its last picture. That is a normal outcome, not an error.

The surfaces bound to a camera given as plain data, rather than to a camera entity, are the editor's own views. They become the frame's `editor_views`, and only they get the editor's drawing: the grid, the gizmo and the selection outlines. [Surfaces and overlays](surfaces_and_overlays.md#what-makes-a-surface-an-editor-view) explains editor views, and [How is a camera bound to a surface?](surfaces_and_overlays.md#how-is-a-camera-bound-to-a-surface) explains bindings in full.

### How are lights packed?

Into the **light block**: a fixed-size value every lit shader reads, filled from the world's light components every update.

- **Directional lights**: the first four, in entity order. Each one gets its colour, its intensity, whether it casts shadows, and the direction from a surface toward the light.
- **Ambient lights**: all of them, added together into one colour.
- **The sky's light**: when the scene has a sky, the panorama's average brightness, scaled by the sky's exposure and tint, joins the ambient colour. A scene lit by a sky therefore needs no ambient light to keep its shadowed sides from going black.

The block's fields:

| Field            | What it holds                                                                 |
| ---------------- | ----------------------------------------------------------------------------- |
| `directional[4]` | per light: the direction toward the light, intensity, colour, `casts_shadows` |
| `ambient`        | the summed ambient colour and intensity                                       |
| `counts`         | how many of the four directional lights are live                              |

A directional light shines along its entity's forward axis, which is `-Z` turned by the entity's rotation. Shading needs the direction toward the light, so the block stores the entity's `+Z` axis. A rotation that is not finite, or has no length, reads as no rotation at all.

::: warning Only four directional lights reach the shaders
A scene with more than four directional lights keeps the first four, in entity order. The rest are ignored, and the log says so once per renderer build, not once per update.
:::

**A scene is lit only by the lights it declares, plus its sky.** With no light component and no sky, every count in the block is zero and every lit surface comes out black. There is no hidden default light: a hidden one would light a scene the project thinks is dark, and would differ between renderers.

The two renderers read the same block in different ways:

- **The GPU renderer** writes the block's bytes into a uniform buffer at group 0, binding 1, where every lit shader reads it as `LightParams` (declared in `common.hlsl`).
- **The software renderer** reads the block's fields directly. Its flat shading method shades with Lambert lighting from every directional light plus the ambient term. Its finer shading methods pass the block to the material's generated shader.

> **Example:** `examples/cube/cube_rust` adds one directional light, rotated so it shines down and to the side, and one ambient light. The light block holds one directional light and the ambient colour. Delete the directional light entity in the editor, and on the next update the block holds only the ambient term, so the cube is dimly and evenly lit, with no shading on its faces.

### How is the fog chosen?

From a `FogComponent` in the world. A scene should have one at most: with several, the system takes the first one its query returns. A scene with none has no fog, and the lit shaders leave every colour exactly as it was.

The component stores a **density** (how quickly the fog thickens with distance; `0` draws none) and **where its colour comes from**:

| `color_source`     | The fog's colour                                                               |
| ------------------ | ------------------------------------------------------------------------------ |
| `Sky`, the default | the horizon of the scene's sky, so the fog and the sky read as one environment |
| `Fixed`            | the component's own `color`, whatever sky the scene has                        |

The frame carries one resolved colour, so a renderer draws fog without looking at the sky. A `Sky` fog in a scene with no sky, or with a sky that does not resolve, falls back to the component's `color`. The software renderer draws no sky, so it always uses that colour. A negative density is clamped to zero.

Every lit shader blends toward the fog colour by an exponential-squared factor of the distance from the camera: `1 - exp(-(density * distance)^2)`.
### What happens to the clock, debug drawing and UI?

- **The clock** grows by the update's own duration, read from `Time`. The render frame keeps its own `seconds` instead of copying the world's, so a shader sees time grow by exactly the step the project's systems saw.
- **Debug drawing** is collected from `DebugDraw`, which also ages the items that last a set time.
- **The UI** is taken out of `UiFrameSlot` when the project installed one. A project that published UI this update gets its lists into the frame even when it drew nothing, so "no UI" and "an empty UI" stay different. The log names the producer once, when it changes: `[ui] producer=game` or `[ui] producer=none`.

## Which rules does every renderer follow when it runs the chain?

These rules are what a pass chain means. Both renderers follow them, so a chain draws the same picture on both, within what the software renderer can afford.

**Three kinds of pass:**

| Kind         | What it draws                                                                    | Typical use                             |
| ------------ | -------------------------------------------------------------------------------- | --------------------------------------- |
| `Geometry`   | the scene's meshes                                                               | the lit scene                           |
| `Fullscreen` | one triangle over the whole target; its shader reads earlier pictures            | bloom, tonemapping, any post-processing |
| `Sky`        | one triangle at the far plane, depth-tested, so it shows only where no mesh drew | the sky                                 |

**Where a pass writes and what it reads:**

- A pass writes either the **surface** (`PassTarget::Surface`) or a named **offscreen target**. A later pass reads an offscreen target through its `inputs`, a map from the shader's texture slot to the target's name.
- The input name `depth` (`DEPTH_INPUT`) means the surface's depth buffer, not a colour target.
- A pass should read only targets an earlier pass wrote. The GPU renderer refuses a pass that reads its own output, or a later pass's, instead of binding whatever that target happens to hold.
- Only a fullscreen pass may draw at a smaller size (`target_scale`). Geometry and sky passes share the surface's depth buffer, so they must match its size.

**Clearing:**

- The first pass clears what it writes and the depth buffer. Every later pass draws over what is already there.
- An empty chain still clears the picture, so a window never shows leftover memory.

**What runs after the chain**, in this order:

1. the **appended passes** owners added through `RenderingManager::set_append_pipeline`, without clearing;
2. the **overlay**: outlines, the grid, debug lines, gizmos, scene icons;
3. the **UI**.

[Surfaces and overlays](surfaces_and_overlays.md) explains the last three.

**Where the two renderers differ:**

| Question                                   | GPU renderer                                                                        | Software renderer                                                            |
| ------------------------------------------ | ----------------------------------------------------------------------------------- | ---------------------------------------------------------------------------- |
| Which instances does a geometry pass draw? | the runs whose shader is the pass's shader; a pass with no shader draws all of them | every instance                                                               |
| Which fullscreen shaders run?              | any shader the asset store holds                                                    | only shaders it has generated code for; any other fullscreen pass is skipped |
| Which pass kinds run?                      | all three                                                                           | those the software renderer config allows                                    |
| Appended passes                            | run on the surfaces each one names                                                  | none: its `rendering` system hands the frame no appended pipelines           |
| Draw order after the chain                 | overlay, then UI                                                                    | UI, then debug lines and labels                                              |
| How many surfaces                          | as many as the frontend attaches                                                    | one: the display                                                             |

[The GPU renderer](renderer.md#which-instances-does-a-geometry-pass-draw) and [The software renderer](software_renderer.md) explain their halves.

## How does the render frame reach the renderer?

Through the player. After the update, `AttachedRenderer::present` in `pill_player` takes the render frame and the asset store out of the world and calls the renderer's `render` once.

1. **`render` draws every surface** that has a camera and may present, and returns a `FrameOutcome`: `Presented` when something was drawn, or `Skipped` when every surface was minimized, not ready or without a camera. `Skipped` is normal; the window keeps its last picture.
2. **`take_snapshot_results` runs after `render`.** It hands over the picks and previews the renderer finished since the last call, and the player writes them into `SnapshotResults`. Collecting them after `render` matters: collecting first would hand the editor the previous update's answers again.
3. **The player reads the renderer's metrics.** It logs `[render] First frame: Presented; camera=true; instances=<n>` for the first update that drew, and `[render] frame draws` whenever the number of passes that drew changes. A pass that stops drawing therefore shows up in the log, not only as a missing effect on screen.

A headless run calls `HeadlessRenderer::render` at the same point. It returns `Skipped` and draws nothing.

## Where does each part live?

| What                                                                                     | Where                                                                                            |
| ---------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------ |
| `RenderFrame`, `ResolvedPass`, `ChainSource`, `DEPTH_INPUT`                              | `modules/rendering/pill_renderer_api/src/frame.rs`                                               |
| The light block                                                                          | `modules/rendering/pill_renderer_api/src/lights.rs`                                              |
| `update_frame`, `resolve_passes`, `collect_instances`, `pick_camera`, `fill_light_block` | `modules/extensions/rendering/pill_rendering_core/modules/runtime/core/src/frame.rs`             |
| The GPU renderer's `rendering` system                                                    | `modules/extensions/rendering/pill_renderer/modules/runtime/src/frame.rs`                        |
| The software renderer's `rendering` system                                               | `modules/extensions/rendering/pill_software_renderer/modules/runtime/core/src/frame.rs`          |
| `RenderingManager` and appended pipelines                                                | `modules/extensions/rendering/pill_rendering_core/modules/runtime/data/src/rendering_manager.rs` |
| Calling `render`, delivering snapshots, the first-frame log                              | `modules/hosting/pill_player/src/rendering.rs` (`AttachedRenderer`)                              |

## Where to read next

- [Render passes](render_passes.md): what one pass is, and where the chain it belongs to is written down.
- [Rendering resources](rendering_resources.md): the components, assets and lights the render frame is built from.
- [The GPU renderer](renderer.md): what `render` does with the render frame on a GPU.
- [The software renderer](software_renderer.md): what `render` does with it on a processor.
