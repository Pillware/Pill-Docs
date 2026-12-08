# Surfaces and overlays

## Summary

One renderer can draw into several windows at once. Each window or canvas it draws into is a **surface**, and each surface draws through its own camera. The editor uses this to show its Scene views and the Game view from one renderer, one render frame and one upload of the scene.

After a surface's pass chain has drawn the scene, more is drawn on top: passes other owners **appended**, then the **overlay** (debug lines and labels, selection outlines, the scene grid, gizmos and scene icons), then the UI. None of that goes through the pass chain, so it looks the same whatever chain a project runs.

The editor also asks the renderer two questions: "what is under this pixel?" (**picking**) and "what does this asset look like?" (**previews**). Both are answered by small off-screen renders called **snapshots**, read back a few updates later without ever making an update wait for the GPU.

Most of this page is about the GPU renderer. [Which of this does the software renderer draw?](#which-of-this-does-the-software-renderer-draw) lists what the software renderer covers.

## At a glance

```text
 for each surface that has a camera this update
 ──────────────────────────────────────────────────────────────────────────
   1. the pass chain ───────────── the project's picture
   2. appended passes ──────────── passes other owners added, without clearing
   3. the overlay
        selection outlines ──────── editor views only
        scene grid ─────────────── editor views only, when the grid is on
        debug lines ────────────── every surface (editor-only items: editor views)
        gizmo lines, triangles,
          points ───────────────── editor views only
        scene icons ────────────── editor views only
   4. the UI ───────────────────── debug labels, then the project's UI
   5. present
 after every surface: this update's snapshots (picks and at most one preview)
```

## What is a surface?

A **surface** is one window or canvas a renderer draws into, named by a `SurfaceId`. The window the renderer was attached to is `SurfaceId::PRIMARY`. A frontend adds more with `attach_surface` and removes them with `detach_surface`.

All surfaces share what does not depend on their size. Each surface owns what does.

| Shared by all surfaces                                         | Owned by each surface                                              |
| -------------------------------------------------------------- | ------------------------------------------------------------------ |
| the GPU device and queue                                       | its swapchain and present mode                                     |
| the GPU copies of the assets, and the default shader and material | its depth buffer and offscreen targets                         |
| the draw queue and the instance buffer, built once per update  | its own copy of the chain's GPU objects, its camera buffer, the overlay's targets |

So an update that draws three surfaces syncs the assets, sorts the queue and uploads the instances once. Each surface plans its own chain from the same render frame, because its size, and so its targets, can differ.

> **Example:** the editor shows `Scene`, `Scene 2` and `Game`. `Game` is the primary surface. It has no camera binding, so it draws through the project's own camera. `Scene` and `Scene 2` are extra surfaces, each bound to one of the editor's orbit cameras given as plain data, so they are the render frame's editor views and draw the grid, the outlines and the gizmo. One render frame and one instance upload feed all three.

### Who decides when a surface presents?

The frontend, because only it knows the window system. `set_surface_ready(id, false)` makes the renderer skip that surface instead of waiting for it, so one blocked surface never stalls another surface or the event loop. Every surface starts ready.

A surface can be restricted to a rectangle with `set_surface_viewport`. When the rectangle does not cover the whole surface and the surface can carry alpha, the GPU renderer clears it to transparent rather than to an opaque colour, so the picture does not paint over whatever else shares the window.

Each surface asks for a present mode through `SurfaceOptions.present`: `Vsync` (the default), `LowLatency` or `Immediate`. A mode the driver does not offer falls back to vsync, with a warning. See [The GPU renderer](renderer.md#how-is-a-present-mode-chosen).

## How is a camera bound to a surface?

Through the `SurfaceCameras` resource, which holds one `CameraBinding` per surface. A binding is one of two kinds:

| Binding                  | What it names                                   | Draws when                                     | Used by                          |
| ------------------------ | ----------------------------------------------- | ---------------------------------------------- | -------------------------------- |
| `CameraBinding::Entity`  | a camera entity in the world                    | that entity has an enabled `CameraComponent`   | a project that drives a second window |
| `CameraBinding::View`    | a camera and a transform, as plain data         | always                                         | the editor's Scene views         |

The rules for each surface:

- **The primary surface** uses its binding when it has one. Without a binding, it uses the enabled camera with the highest `priority` in the world (see [How each update is drawn](frame_drawing.md#how-is-each-surface-s-camera-chosen)).
- **Every other surface** draws only through its own binding. A surface with no binding, or whose binding names a camera that is not enabled, draws nothing this update.

**Why are the editor's cameras plain data?** Because the editor's camera is not part of the project. A camera entity would be saved with the scene, show up in the project's queries, and could win the project's own camera choice. A `View` binding keeps the editor's camera out of the world entirely.

**The surfaces bound to a `View` camera are the editor views.** The render frame lists them as `editor_views`, and only they get the editor's own drawing: the grid, the gizmo, the selection outlines, the scene icons and every debug item marked `editor_only`. A surface drawn through a world camera is the project's own window and never shows them. That is what keeps the gizmo out of the Game view.

`SurfaceCameras` also holds the scene grid's switch and spacing. The grid stays off until a frontend turns it on, and turning it off does not change which surfaces are editor views.

## How does an owner add a pass without replacing the chain?

With an **appended pass**. A project, an extension or the editor can add passes after the chain a surface runs, without copying or replacing that chain. The `RenderingManager` resource holds them:

- **`set_append_pipeline(owner, pipeline, surfaces, order)`** adds one. `owner` is the package asking, so a second call from the same owner replaces its own entry instead of adding another. `order` places it among other owners' passes: a higher number runs later, and two owners with the same number run in name order.
- **`clear_append_pipeline(owner)`** removes it. A module that stops appending calls this on every reload, so a reload never leaves a pass pointing at an asset the new build no longer has.

Each appended pass says where it runs, with a `PassSurfaces`:

| `PassSurfaces` | Runs on                                                         |
| -------------- | --------------------------------------------------------------- |
| `Every`        | every surface the render frame draws, the project's window included |
| `EditorViews`  | only the editor views                                           |

Appended passes run **after the surface's chain, without clearing**, so they draw over the picture the chain left. A pass that reads the surface's depth buffer names the input `depth` (`DEPTH_INPUT`).

> **Example:** a project adds a fullscreen pass that draws a vignette over the finished picture. It keeps the selected chain, appends one pipeline holding that pass with `PassSurfaces::Every`, and the vignette appears in the Game view and the Scene views alike. An editor extension that outlines something only for the person editing would append with `PassSurfaces::EditorViews` instead, and the Game view would never show it.

The GPU renderer logs the set it ran on each surface when it changes, as `append passes` with the surface and the pass names, so a test can read where an appended pass drew instead of guessing from pixels.

## What does the overlay draw?

Everything drawn on top of the scene that must not depend on the pass chain. A debug line has to look the same whether the project runs the PBR chain, the simple chain or its own.

For each drawn surface, into the same picture and reading the depth buffer the geometry passes left, in this order:

1. **Selection outlines**, on editor views only. The outlined entities are drawn into a mask, straight from the instance buffer, and the mask's edge becomes an outline in the `SelectionOutlines` colour.
2. **The scene grid**, on editor views when the grid is on. One triangle covers the screen at the far plane, and its shader finds where each pixel's ray meets the ground plane. It is depth-tested, so meshes cover it.
3. **Debug lines**, in three depth looks (below). An item marked `editor_only` is drawn on editor views only.
4. **Gizmo lines, triangles and points**, on editor views only.
5. **Scene icons**: the editor's badges for lights, cameras and other entities without a mesh, depth-tested so geometry in front hides them.

**Labels** are not drawn by the overlay itself. The overlay lays them out as a `pill_ui_frame` draw list in the shared 5 by 7 bitmap font, and the UI painter draws that list, because a label is a screen-space textured quad like any UI element.

**Anti-aliasing without multisampling.** Lines, gizmo triangles and outlines are smoothed without multisampling. Each shape's corners are projected on the processor, the shape is widened in screen space by about a pixel, and its fragment shader fades that band back down to the shape's true edge. Multisampling would cost every surface of every frontend; this costs only the overlay's own shapes.

## How does project code draw debug lines?

Through the `DebugDraw` resource, from any system. The renderer contract defines it, so the same calls work with either renderer.

| Method                                     | Draws                                                    |
| ------------------------------------------ | -------------------------------------------------------- |
| `line`, `arrow`                            | a segment, or a segment with a head                      |
| `aabb`, `circle`, `sphere`                 | outlines of common shapes                                |
| `label_world`, `label_screen`, `label`     | text at a world position or a screen position            |
| `gizmo_line`, `gizmo_triangle`, `gizmo_point`, `gizmo_mark` | editor gizmo shapes, drawn on editor views only |

Each call takes a `DebugStyle`: its colour, its depth look, whether it is `editor_only`, how long it lasts, and for labels a scale, an alignment and an optional background.

| `DebugDepth` | What happens where scene geometry is in front                           |
| ------------ | ----------------------------------------------------------------------- |
| `Hidden`     | the geometry hides it. The default, for marking a position in the world |
| `OnTop`      | it is drawn over everything                                             |
| `Dimmed`     | it is drawn over everything, but the hidden part takes a muted look, so it is still readable and still looks hidden |

**How long does an item last?** One update, unless its `DebugLifetime` says otherwise. `DebugDraw::collect_frame` ages timed items by the update's duration and moves this update's items into the render frame. A world whose debug drawing is turned off draws nothing and keeps nothing.

**Component gizmos** are declared by components rather than drawn by a system: a component says what it draws, and the editor's gizmo pass calls it for the selected or visible entities. [How gizmos are drawn](../other/gizmos_rendering.md) explains the registry and the pass.

## How does picking work?

Picking answers "what is drawn at this pixel of this surface?" without ever making an update wait for the GPU. The renderer draws ids and reads one back. Everything that decides what can be picked lives on the editor side.

1. **The editor asks.** It adds a request to `PickRequests`: a surface, its size, and the pixel.
2. **The editor side turns it into a snapshot.** `pill_rendering_core_editor` builds an instance-id **snapshot request**: the scene's drawables, the surface's camera, and a projection **cropped to the pixel's neighbourhood**, so a one-texel target shows exactly the pixel that was asked about. It remembers which entities the request listed. This runs in the `project` phase, before the `rendering` system, so a pick asked for this update is drawn this update.
3. **The renderer draws ids.** It draws the listed instances into a small instance-id target, each pixel holding `0` for nothing or `1 + index` into the request's own instance list, and copies the result into a buffer it maps without waiting.
4. **The answer arrives a few updates later**, once the GPU has finished. The player moves it into `SnapshotResults`, and the editor side maps the index back to the entity it sent and writes a `PickResult` into `PickResults`, where the editor matches it to its request by id.

**Why is so much on the editor side?** So the renderer knows nothing about entities, gizmos or editor handles. It only draws "these instances through this camera into this target". The same drawing then serves picks and previews, and any renderer that can draw a snapshot can serve both.

**Gizmo handles are not picked through the renderer.** The transform gizmo publishes its handles' positions on screen, and the editor tests the pointer against them on the processor. A press on a handle is answered before a pick is ever asked.

## How do asset previews work?

The same way, through a colour snapshot. The editor asks through `PreviewRequests` for a thumbnail of a texture, material or mesh. The editor side decides what each kind of asset shows (a material on a sphere, a mesh framed by its bounds, a texture fitted to the tile) and sends it as a colour snapshot. The renderer draws it into its own 128x128 target, after the surfaces, and reads the colours back over the next updates.

The renderer draws every pick snapshot in the update it arrives, but **at most one colour snapshot per update**, so a pick never waits behind a preview, and a burst of thumbnails never slows a presented picture.

Every request is answered. A request the renderer cannot draw is answered at once with a refused image, so the editor never waits for an answer that will not come. If no surface draws in an update, every snapshot request of that update is refused.

## Which of this does the software renderer draw?

Part of it. The software renderer draws one surface, the display, so the editor views and their chrome do not apply to it.

| Feature                              | GPU renderer | Software renderer |
| ------------------------------------ | ------------ | ----------------- |
| several surfaces                     | yes          | no: one display     |
| appended passes                      | yes          | yes, as passes of the chain |
| debug lines and labels               | yes          | yes, in the same three depth looks |
| selection outlines, grid, gizmo shapes, scene icons | yes | no            |
| the project's UI                     | yes          | yes               |
| picks and previews (snapshots)       | yes          | no                |

The software renderer draws the UI first and the debug lines and labels over it, so a debug label stays readable over a UI panel on a small screen.

## Where does each part live?

| What                                                             | Where                                                                                                           |
| ---------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------- |
| `SurfaceId`, `SurfaceCameras`, `CameraBinding`, `SurfaceOptions` | `modules/rendering/pill_renderer_api/src/surface.rs`                                                            |
| Editor views and the grid switch                                 | `modules/rendering/pill_renderer_api/src/editor/views.rs`, `grid.rs`                                            |
| `DebugDraw`, `DebugStyle`, `DebugDepth`                          | `modules/rendering/pill_renderer_api/src/debug_draw.rs`                                                         |
| Component gizmos                                                 | `modules/rendering/pill_renderer_api/src/gizmos.rs`                                                             |
| Picks, previews and snapshots (contract)                         | `modules/rendering/pill_renderer_api/src/editor/picking.rs`, `preview.rs`, `snapshot.rs`                        |
| Building pick and preview snapshots                              | `modules/extensions/rendering/pill_rendering_core/modules/editor/src/picking.rs`, `previews.rs`, `snapshots.rs` |
| Appended pipelines                                               | `modules/extensions/rendering/pill_rendering_core/modules/runtime/data/src/rendering_manager.rs`                |
| Swapchains and present modes                                     | `modules/extensions/rendering/pill_renderer/modules/runtime/src/surface.rs`                                     |
| The overlay                                                      | `modules/extensions/rendering/pill_renderer/modules/runtime/src/overlay/`                                       |
| Drawing and reading back snapshots                               | `modules/extensions/rendering/pill_renderer/modules/runtime/src/snapshot.rs`, `readback.rs`                     |
| The software renderer's debug lines                              | `modules/extensions/rendering/pill_software_renderer/modules/runtime/core/src/debug_draw.rs`                    |
| The transform gizmo's handles                                    | `modules/editor/pill_editor/src/runner/transform_gizmo.rs`                                                      |

## Where to read next

- [How gizmos are drawn](../other/gizmos_rendering.md): component gizmos and the overlay's debug lines in detail.
- [How the editor works](../editor/editor_implementation.md): the editor's surfaces, picking and the transform gizmo from the editor's side.
- [User interface](user_interface.md): how the UI that is drawn after the overlay is produced.
