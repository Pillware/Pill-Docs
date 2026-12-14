# Surfaces and overlays

## Summary

One renderer can draw into several windows at once. Each window or canvas it draws into is a **surface**, and each surface draws through its own camera. After a surface's pass chain has drawn the scene, more is drawn on top: passes other owners **appended**, then the **overlay** of lines, shapes and icons, then the UI. None of that goes through the pass chain, so it looks the same whatever chain a project runs.

Part of this serves every project, and part serves only the editor. One rule draws the line: a surface whose camera is kept outside the world is an **editor view**, and the editor's own drawing (selection outlines, the scene grid, gizmos and scene icons) appears on editor views and nowhere else. The editor also asks the renderer two questions no project asks: "what is under this pixel?" (**picking**) and "what does this asset look like?" (**previews**).

This page explains that rule first, then the parts every project uses, then the parts only the editor uses. Most of it is about the GPU renderer. [Which of this does the software renderer draw?](#which-of-this-does-the-software-renderer-draw) lists what the software renderer covers.

## At a glance

| Area                      | For every project                                     | For the editor only                                                                                 |
| ------------------------- | ----------------------------------------------------- | --------------------------------------------------------------------------------------------------- |
| Surfaces and cameras      | several windows, each drawing through a camera entity | Scene views drawing through cameras kept outside the world: the **editor views**                    |
| Passes after the chain    | appended passes that run on every surface             | appended passes that run on editor views only                                                       |
| Drawn over the scene      | debug lines and labels, and the project's UI          | selection outlines, the scene grid, gizmo shapes, scene icons, and debug items marked `editor_only` |
| Questions to the renderer | none                                                  | picking and asset previews, answered by **snapshots**                                               |

```text
 for each surface that has a camera this update          drawn on
 ──────────────────────────────────────────────────────  ─────────────────────────────────
   1. the pass chain                                     every surface
   2. appended passes                                    every surface, or editor views only
   3. the overlay
        selection outlines                               editor views
        scene grid, when it is on                        editor views
        debug lines                                      every surface *
        gizmo lines, triangles and points                editor views
        scene icons                                      editor views
   4. the UI
        debug labels                                     every surface *
        the project's UI                                 the surface it names
   5. present
 after every surface: this update's snapshots            for the editor only
   (every pick, and at most one preview)

 * except items marked `editor_only`, which draw on editor views only
```

## What makes a surface an editor view?

Its camera binding. A surface bound to a `CameraBinding::View`, a camera given as plain data instead of a camera entity, is an **editor view**. The render frame lists those surfaces as `editor_views`, and every editor-only item on this page draws on them and nowhere else. A surface drawn through a camera entity is the project's own window, so it never shows the editor's drawing. That is what keeps the gizmo out of the Game view.

> **Example:** the editor shows `Scene`, `Scene 2` and `Game`. `Game` is the primary surface. It has no binding, so it draws through the project's own camera and shows only what the project draws. `Scene` and `Scene 2` are extra surfaces, each bound to one of the editor's orbit cameras as plain data, so they are editor views and also draw the grid, the outlines and the gizmo. One render frame and one instance upload feed all three.

The rule follows the binding, not the program. A development build of the standalone frontend can open a second window (`PILL_SECOND_VIEW`) bound to a `View` camera in the same way, and that window counts as an editor view too.

## What can every project use?

These parts work in every run that draws: a standalone build, a web build and the editor's Game view. A project uses them directly, and none of them depends on the editor.

### What is a surface?

A **surface** is one window or canvas a renderer draws into, named by a `SurfaceId`. The window the renderer was attached to is `SurfaceId::PRIMARY`. A frontend adds more with `attach_surface` and removes them with `detach_surface`.

All surfaces share what does not depend on their size. Each surface owns what does.

| Shared by all surfaces                                            | Owned by each surface                                                             |
| ----------------------------------------------------------------- | --------------------------------------------------------------------------------- |
| the GPU device and queue                                          | its swapchain and present mode                                                    |
| the GPU copies of the assets, and the default shader and material | its depth buffer and offscreen targets                                            |
| the draw queue and the instance buffer, built once per update     | its own copy of the chain's GPU objects, its camera buffer, the overlay's targets |

So an update that draws three surfaces syncs the assets, sorts the queue and uploads the instances once. Each surface plans its own chain from the same render frame, because its size, and so its targets, can differ.

### Who decides when a surface presents?

The frontend, because only it knows the window system. `set_surface_ready(id, false)` makes the renderer skip that surface instead of waiting for it, so one blocked surface never stalls another surface or the event loop. Every surface starts ready.

A surface can be restricted to a rectangle with `set_surface_viewport`. When the rectangle does not cover the whole surface and the surface can carry alpha, the GPU renderer clears it to transparent rather than to an opaque colour, so the picture does not paint over whatever else shares the window.

Each surface asks for a present mode through `SurfaceOptions.present`: `Vsync` (the default), `LowLatency` or `Immediate`. A mode the driver does not offer falls back to vsync, with a warning. See [The GPU renderer](renderer.md#how-is-a-present-mode-chosen).

### How is a camera bound to a surface?

Through the `SurfaceCameras` resource, which holds one `CameraBinding` per surface. A binding is one of two kinds:

| Binding                 | What it names                           | Draws when                                   | Used by                                                                                         |
| ----------------------- | --------------------------------------- | -------------------------------------------- | ----------------------------------------------------------------------------------------------- |
| `CameraBinding::Entity` | a camera entity in the world            | that entity has an enabled `CameraComponent` | a project that drives a second window                                                           |
| `CameraBinding::View`   | a camera and a transform, as plain data | always                                       | the editor's Scene views, which this makes [editor views](#what-makes-a-surface-an-editor-view) |

The rules for each surface:

- **The primary surface** uses its binding when it has one. Without a binding, it uses the enabled camera with the highest `priority` in the world (see [How each update is drawn](frame_drawing.md#how-is-each-surface-s-camera-chosen)).
- **Every other surface** draws only through its own binding.

::: warning A second surface with no binding draws nothing
Only the primary surface falls back to the world's cameras. Any other surface with no binding, or whose binding names a camera that is not enabled, is left out of the update.
:::

### How does an owner add a pass without replacing the chain?

With an **appended pass**. A project, an extension or the editor can add passes after the chain a surface runs, without copying or replacing that chain. The `RenderingManager` resource holds them:

- **`set_append_pipeline(owner, pipeline, surfaces, order)`** adds one. `owner` is the package asking, so a second call from the same owner replaces its own entry instead of adding another. `order` places it among other owners' passes: a higher number runs later, and two owners with the same number run in name order.
- **`clear_append_pipeline(owner)`** removes it. A module that stops appending calls this on every reload, so a reload never leaves a pass pointing at an asset the new build no longer has.

Each appended pass says where it runs, with a `PassSurfaces`:

| `PassSurfaces` | Runs on                                                             | For               |
| -------------- | ------------------------------------------------------------------- | ----------------- |
| `Every`        | every surface the render frame draws, the project's window included | every project     |
| `EditorViews`  | only the editor views                                               | the editor's side |

Appended passes run **after the surface's chain, without clearing**, so they draw over the picture the chain left. A pass that reads the surface's depth buffer names the input `depth` (`DEPTH_INPUT`).

> **Example:** a project adds a fullscreen pass that draws a vignette over the finished picture. It keeps the selected chain, appends one pipeline holding that pass with `PassSurfaces::Every`, and the vignette appears in the Game view and the Scene views alike. An editor extension that outlines something only for the person editing would append with `PassSurfaces::EditorViews` instead, and the Game view would never show it.

The GPU renderer logs the set it ran on each surface when it changes, as `append passes` with the surface and the pass names, so a test can read where an appended pass drew instead of guessing from pixels.

### How does project code draw debug lines?

Through the `DebugDraw` resource, from any system. The renderer contract defines it, so the same calls work with either renderer.

| Method                                                      | Draws                                         | Drawn on      |
| ----------------------------------------------------------- | --------------------------------------------- | ------------- |
| `line`, `arrow`                                             | a segment, or a segment with a head           | every surface |
| `aabb`, `circle`, `sphere`                                  | outlines of common shapes                     | every surface |
| `label_world`, `label_screen`, `label`                      | text at a world position or a screen position | every surface |
| `gizmo_line`, `gizmo_triangle`, `gizmo_point`, `gizmo_mark` | editor gizmo shapes                           | editor views  |

Each call takes a `DebugStyle`: its colour, its depth look, whether it is `editor_only`, how long it lasts, and for labels a scale, an alignment and an optional background. An item marked `editor_only` is drawn on editor views only, so a project can leave a helper line in its code that the Game view never shows.

| `DebugDepth` | What happens where scene geometry is in front                                                                       |
| ------------ | ------------------------------------------------------------------------------------------------------------------- |
| `Hidden`     | the geometry hides it. The default, for marking a position in the world                                             |
| `OnTop`      | it is drawn over everything                                                                                         |
| `Dimmed`     | it is drawn over everything, but the hidden part takes a muted look, so it is still readable and still looks hidden |

**How long does an item last?** One update, unless its `DebugLifetime` says otherwise. `DebugDraw::collect_frame` ages timed items by the update's duration and moves this update's items into the render frame. A world whose debug drawing is turned off draws nothing and keeps nothing.

## What is only for the editor?

These parts serve the person editing the project. They draw on editor views only, or answer requests only the editor makes, so a shipped build never shows or runs them.

### Why are the editor's cameras plain data?

Because the editor's camera is not part of the project. A camera entity would be saved with the scene, show up in the project's queries, and could win the project's own camera choice. A `View` binding keeps the editor's camera out of the world entirely, and it is also what makes the Scene views [editor views](#what-makes-a-surface-an-editor-view).

### What does the editor draw on its views?

On top of what every surface draws, an editor view gets the editor's own drawing, all of it in the overlay:

- **Selection outlines.** The outlined entities are drawn into a mask, straight from the instance buffer, and the mask's edge becomes an outline in the `SelectionOutlines` colour.
- **The scene grid**, when it is on. One triangle covers the screen at the far plane, and its shader finds where each pixel's ray meets the ground plane. It is depth-tested, so meshes cover it. `SurfaceCameras` holds the grid's switch and spacing. The grid stays off until a frontend turns it on, and turning it off does not change which surfaces are editor views.
- **Gizmo lines, triangles and points**, from the `gizmo_*` calls on `DebugDraw`. **Component gizmos** are declared by components rather than drawn by a system: a component says what it draws, and the editor's gizmo pass calls it for the selected or visible entities. [How gizmos are drawn](../other/gizmos_rendering.md) explains the registry and the pass.
- **Scene icons**: the editor's badges for lights, cameras and other entities without a mesh, depth-tested so geometry in front hides them.

Debug items marked `editor_only` and passes appended with `PassSurfaces::EditorViews` also draw here, and only here.

### How does picking work?

Picking answers "what is drawn at this pixel of this surface?" without ever making an update wait for the GPU. The renderer draws ids and reads one back. Everything that decides what can be picked lives on the editor side.

1. **The editor asks.** It adds a request to `PickRequests`: a surface, its size, and the pixel.
2. **The editor side turns it into a snapshot.** `pill_rendering_core_editor` builds an instance-id **snapshot request**: the scene's drawables, the surface's camera, and a projection **cropped to the pixel's neighbourhood**, so a one-texel target shows exactly the pixel that was asked about. It remembers which entities the request listed. This runs in the `project` phase, before the `rendering` system, so a pick asked for this update is drawn this update.
3. **The renderer draws ids.** It draws the listed instances into a small instance-id target, each pixel holding `0` for nothing or `1 + index` into the request's own instance list, and copies the result into a buffer it maps without waiting.
4. **The answer arrives a few updates later**, once the GPU has finished. The player moves it into `SnapshotResults`, and the editor side maps the index back to the entity it sent and writes a `PickResult` into `PickResults`, where the editor matches it to its request by id.

::: details Why is so much on the editor side?
So the renderer knows nothing about entities, gizmos or editor handles. It only draws "these instances through this camera into this target". The same drawing then serves picks and previews, and any renderer that can draw a snapshot can serve both.
:::

**Gizmo handles are not picked through the renderer.** The transform gizmo publishes its handles' positions on screen, and the editor tests the pointer against them on the processor. A press on a handle is answered before a pick is ever asked.

### How do asset previews work?

The same way, through a colour snapshot. The editor asks through `PreviewRequests` for a thumbnail of a texture, material or mesh. The editor side decides what each kind of asset shows (a material on a sphere, a mesh framed by its bounds, a texture fitted to the tile) and sends it as a colour snapshot. The renderer draws it into its own 128x128 target, after the surfaces, and reads the colours back over the next updates.

The renderer draws every pick snapshot in the update it arrives, but **at most one colour snapshot per update**, so a pick never waits behind a preview, and a burst of thumbnails never slows a presented picture.

Every request is answered. A request the renderer cannot draw is answered at once with a refused image, so the editor never waits for an answer that will not come. If no surface draws in an update, every snapshot request of that update is refused.

## How is the overlay drawn?

The overlay is everything drawn on top of the scene that must not depend on the pass chain. A debug line has to look the same whether the project runs the PBR chain, the simple chain or its own. One overlay holds both the items every project draws and the editor's items, in the order [At a glance](#at-a-glance) shows, and each surface draws only the items meant for it.

The overlay draws into the same picture as the chain and reads the depth buffer the geometry passes left. That is how the grid, the scene icons and `Hidden` debug lines hide behind meshes.

**Labels** are not drawn by the overlay itself. The overlay lays them out as a `pill_ui_frame` draw list in the shared 5 by 7 bitmap font, and the UI painter draws that list, because a label is a screen-space textured quad like any UI element.

Lines, gizmo triangles and outlines are smoothed without multisampling, which would cost every surface of every frontend.

::: details How are the overlay's shapes smoothed?
Each shape's corners are projected on the processor, the shape is widened in screen space by about a pixel, and its fragment shader fades that band back down to the shape's true edge. This costs only the overlay's own shapes.
:::

## Which of this does the software renderer draw?

What every project uses, except a second surface and appended passes, and none of the editor's parts. The software renderer draws one surface, the display, so it has no editor views to draw them on.

| Feature                                             | For           | GPU renderer | Software renderer                               |
| --------------------------------------------------- | ------------- | ------------ | ----------------------------------------------- |
| several surfaces                                    | every project | yes          | no: one display                                 |
| appended passes                                     | every project | yes          | no: its `rendering` system hands the frame none |
| debug lines and labels                              | every project | yes          | yes, in the same three depth looks              |
| the project's UI                                    | every project | yes          | yes                                             |
| selection outlines, grid, gizmo shapes, scene icons | the editor    | yes          | no                                              |
| picks and previews (snapshots)                      | the editor    | yes          | no                                              |

The software renderer draws the UI first and the debug lines and labels over it.

## Where does each part live?

| What                                                             | For           | Where                                                                                                           |
| ---------------------------------------------------------------- | ------------- | --------------------------------------------------------------------------------------------------------------- |
| `SurfaceId`, `SurfaceCameras`, `CameraBinding`, `SurfaceOptions` | every project | `modules/rendering/pill_renderer_api/src/surface.rs`                                                            |
| Swapchains and present modes                                     | every project | `modules/extensions/rendering/pill_renderer/modules/runtime/src/surface.rs`                                     |
| Appended pipelines                                               | every project | `modules/extensions/rendering/pill_rendering_core/modules/runtime/data/src/rendering_manager.rs`                |
| `DebugDraw`, `DebugStyle`, `DebugDepth`                          | every project | `modules/rendering/pill_renderer_api/src/debug_draw.rs`                                                         |
| The software renderer's debug lines                              | every project | `modules/extensions/rendering/pill_software_renderer/modules/runtime/core/src/debug_draw.rs`                    |
| The overlay                                                      | both          | `modules/extensions/rendering/pill_renderer/modules/runtime/src/overlay/`                                       |
| Editor views and the grid switch                                 | the editor    | `modules/rendering/pill_renderer_api/src/editor/views.rs`, `grid.rs`                                            |
| Component gizmos                                                 | the editor    | `modules/rendering/pill_renderer_api/src/gizmos.rs`                                                             |
| Picks, previews and snapshots (contract)                         | the editor    | `modules/rendering/pill_renderer_api/src/editor/picking.rs`, `preview.rs`, `snapshot.rs`                        |
| Building pick and preview snapshots                              | the editor    | `modules/extensions/rendering/pill_rendering_core/modules/editor/src/picking.rs`, `previews.rs`, `snapshots.rs` |
| Drawing and reading back snapshots                               | the editor    | `modules/extensions/rendering/pill_renderer/modules/runtime/src/snapshot.rs`, `readback.rs`                     |
| The transform gizmo's handles                                    | the editor    | `modules/editor/pill_editor/src/runner/transform_gizmo.rs`                                                      |

## Where to read next

- [How gizmos are drawn](../other/gizmos_rendering.md): component gizmos and the overlay's debug lines in detail.
- [How the editor works](../editor/editor_implementation.md): the editor's surfaces, picking and the transform gizmo from the editor's side.
- [User interface](user_interface.md): how the UI that is drawn after the overlay is produced.
