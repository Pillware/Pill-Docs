# Rendering overview

## Summary

Every update, Pill draws the world in two halves. First, the `rendering` system reads the world and writes down **what** to draw: every mesh with its material, the camera of every window, the lights and the list of passes to run. Then the **renderer** turns that description into pixels and shows them.

The description in the middle is called the **render frame**, and it is plain data. That one decision is what lets Pill run without a window, choose between two different renderers, and hot reload the renderer while the project keeps running.

This page is the starting point for the rendering section. It follows one small scene through one update, names the main pieces, and tells you which page to read next. It assumes you know what entities, components, resources and systems are; see [Components](../concepts/components.md) and [Systems](../concepts/systems.md) if not.

## At a glance

```text
   the world                       the render frame                the renderer
   (what the project built)        (plain data, one per update)    (GPU or software)
 ┌────────────────────────┐      ┌──────────────────────────┐    ┌──────────────────────┐
 │ cameras + transforms   │      │ the camera of each       │    │ copies changed       │
 │ mesh renderers         │      │   window                 │    │   assets to its own  │
 │ lights                 │ ───► │ one instance per mesh    │ ─► │   memory             │
 │ RenderingManager       │      │ the lights               │    │ runs the passes      │
 │ the asset store        │      │ the pass chain           │    │ draws debug lines    │
 │ the project's UI       │      │ the clock, the UI        │    │   and the UI on top  │
 └────────────────────────┘      └──────────────────────────┘    │ shows the picture    │
              the `rendering` system                             └──────────────────────┘
              writes it every update
```

## What do I need to put something on screen?

You need **a camera**, **something to draw** and **a light**. Each of them is an entity with a few components, and every one of them also needs a `TransformComponent` to place it in the world.

| Component                   | What it says                                          | Defined in                         |
| --------------------------- | ----------------------------------------------------- | ---------------------------------- |
| `TransformComponent`        | where the entity is, how it is rotated and scaled     | the engine                         |
| `CameraComponent`           | "look at the world from here"                          | the renderer contract              |
| `MeshRendererComponent`     | "draw this mesh with this material"                    | the rendering data crate           |
| `DirectionalLightComponent` | "light the scene from this direction"                  | the rendering data crate           |
| `AmbientLightComponent`     | "add this much light everywhere"                       | the rendering data crate           |

A **mesh** is a shape: vertices and triangles. A **material** says how the shape is shaded: which shader runs, and which colours, numbers and textures that shader reads. Both are assets, so a `MeshRendererComponent` stores only a handle to each, not the data itself.

> **Example:** `examples/cube/cube_rust` builds its whole scene from four entities. This is the rendering part of its `create_scene` function, shortened:
>
> ```rust
> // The camera: the renderer draws the window through it.
> world
>     .create_entity()
>     .with(CameraComponent::default())
>     .with(TransformComponent {
>         translation: CAMERA_TRANSLATION,
>         ..Default::default()
>     })
>     .build()?;
>
> // The cube: a mesh, a material, and a place in the world.
> world
>     .create_entity()
>     .with(TransformComponent::default())
>     .with(
>         MeshRendererComponent::builder()
>             .mesh(mesh_handle)
>             .material(material_handle)
>             .build(),
>     )
>     .build()?;
>
> // The light: it shines along its entity's forward axis, so the rotation aims it.
> world
>     .create_entity()
>     .with(TransformComponent {
>         rotation: rotation.to_array(),
>         ..Default::default()
>     })
>     .with(DirectionalLightComponent {
>         color: [1.0, 0.97, 0.92],
>         intensity: 3.0,
>         casts_shadows: true,
>     })
>     .build()?;
>
> // The fill light: a little light from every direction.
> world
>     .create_entity()
>     .with(AmbientLightComponent { color: [1.0; 3], intensity: AMBIENT_INTENSITY })
>     .build()?;
> ```
>
> A system in the same project rotates the cube's `TransformComponent` every update, and the cube turns on screen. No code in the project ever calls the renderer.

The project never draws anything itself. It only describes the scene with components, and the renderer reads that description.

A scene is lit only by the lights it declares. A scene with no light component draws every lit surface black, so a black object usually means a missing light, not a broken mesh.

## What happens every update?

Rendering happens at the end of every update, in two halves.

1. **Your systems and scripts change the world.** They move entities, swap materials, spawn and despawn things.
2. **The `rendering` system collects.** It runs after every project system and every script, so it always sees the final state of this update. It reads the world and writes the render frame, a world resource of type `RenderFrame`.
3. **The renderer draws.** After the update, the frontend hands the render frame and the asset store to the renderer's `render` method. The renderer draws every window and shows the picture.

> **Example:** the cube from the previous section turns a little every update.
>
> 1. The project's `spin_cube` system writes a new rotation into the cube's `TransformComponent`.
> 2. The `rendering` system clears the render frame's instance list and adds one entry for the cube, carrying the new rotation, its mesh and its material.
> 3. The renderer reads that entry, builds the cube's model matrix from the rotation, and draws the cube in its new position.
>
> On the next update the same three steps run again. The render frame is rebuilt every update, so it never holds a stale position.

The render frame holds only values: asset keys instead of pointers, copies of the cameras instead of references to them. The renderer reads it for the length of one call and keeps nothing that points back into the world. [How each update is drawn](frame_drawing.md) lists every field and explains how each one is filled.

## Which pieces is rendering made of?

Rendering is split into a few crates so that **only the renderer draws**. Everything else is plain data or plain functions, and none of it links a graphics library.

```text
                        pill_renderer_api
                        the renderer contract: the PillRenderer trait,
                        the render frame, the camera, surfaces
                                   ▲
            ┌──────────────────────┼──────────────────────┐
            │                      │                      │
     pill_rendering         pill_rendering_core     pill_rendering_shaders
     the data crate:        the shared logic:       the shared shader sources
     components, assets,    filling the render      (HLSL), cooked for the
     RenderingManager       frame, camera maths     GPU renderer
            ▲                      ▲                      ▲
            └──────────┬───────────┴──────────────────────┘
                       │
        ┌──────────────┴──────────────┐
  pill_renderer               pill_software_renderer
  the GPU renderer            the software renderer
  (links wgpu)                (links no graphics library)
```

| Crate                    | What it holds                                                                     |
| ------------------------ | --------------------------------------------------------------------------------- |
| `pill_renderer_api`      | the renderer contract: what the host hands any renderer, and what it gets back    |
| `pill_rendering`         | the rendering data crate: the components and assets a project draws with          |
| `pill_rendering_core`    | the logic both renderers share: filling the render frame, camera and picking maths |
| `pill_rendering_shaders` | the HLSL sources of the built-in shaders, and their WGSL for the GPU renderer      |
| `pill_renderer`          | the GPU renderer                                                                  |
| `pill_software_renderer` | the software renderer                                                             |
| `pill_ui_frame`          | the plain draw lists a UI hands to a renderer                                     |

The project depends only on the data crate. It names `MeshRendererComponent` and `Material`, never a renderer. The host loads the renderer for it.

[Why rendering is split into crates and renderers](renderers_split.md) explains why each crate exists, who links what, and how Pill picks the renderer.

## Why are there two renderers?

Because some targets have a graphics card and some do not. A program on Windows, Linux or macOS, or a web page, draws with the GPU. An embedded device has no GPU at all, so it draws on the processor into a small display.

Both renderers implement the same renderer contract and read the same render frame, so the same project draws on both. A project enables exactly one of them.

| Question                    | GPU renderer (`pill_renderer`)                  | Software renderer (`pill_software_renderer`)                   |
| --------------------------- | ----------------------------------------------- | -------------------------------------------------------------- |
| Draws with                  | the graphics card, through wgpu                 | the processor, one triangle at a time                          |
| Runs on                     | Windows, Linux, macOS and the web               | an ESP32 embedded device, and a window as a preview of the embedded device         |
| Draws into                  | a window or a browser canvas                    | an RGB565 framebuffer at the display's resolution                |
| Runs a material's shader as | WGSL on the GPU                                 | Rust code generated from the shader, on the processor          |
| What limits it              | what the GPU offers                             | the embedded device config's software renderer config: shading methods, memory, kinds of pass       |
| Extras                      | post-processing, sky, hardware ray tracing, several windows | flat, Gouraud or per-pixel shading, chosen per material and embedded device config |

[The GPU renderer](renderer.md) and [The software renderer](software_renderer.md) describe each one from the inside.

## What does a renderer draw besides the scene?

Three things go on top of the scene, after the pass chain has drawn it:

- **The overlay**: debug lines and labels, and in the editor the selection outlines, the scene grid, the transform gizmo and the scene icons.
- **The project's UI**: menus, scores and debug panels.
- **Other windows**: the editor draws its Scene and Game views as separate **surfaces** of the same renderer.

The overlay does not go through the pass chain, because a debug line must look the same whatever chain a project runs. [Surfaces and overlays](surfaces_and_overlays.md) explains all three.

## How does a project's UI fit in?

A project draws its UI with [egui](https://github.com/emilk/egui) from one of its own systems. `pill_project_ui` turns egui's output into plain draw lists, the `rendering` system moves them into the render frame, and the renderer paints them last, over the scene.

The renderer never sees egui. It draws a list of triangles and textures, the same way whichever renderer is running. [User interface](user_interface.md) follows a UI from a key press to the pixels on screen.

## Why can rendering change while the project runs?

Because the world never holds anything that belongs to the renderer. Components, assets and the render frame are plain data. The renderer's own objects (GPU buffers, pipelines, cached textures) live only inside the renderer, and a new renderer can build all of them again from the world and the asset store.

> **Example:** you change how the GPU renderer batches draws and save the file. The host rebuilds `pill_renderer`, drops the old renderer, attaches the new one to the same window and logs `renderer reattached to the window`. The new renderer uploads every asset again on its first update. The cube keeps spinning: the world, its entities and its assets were never touched.
>
> Now you edit the cube's material file instead. The asset store reimports it, and on the next update the renderer rebuilds that one material. Nothing is rebuilt as a module at all.

[Why rendering is split into crates and renderers](renderers_split.md#what-happens-when-rendering-code-is-hot-reloaded) lists what each kind of edit rebuilds.

## Which words does this section use?

The rendering pages use these words in one sense only. The [shared vocabulary](../../other/guide_writing_guidelines.md#_18-use-the-shared-vocabulary) defines them.

| Word                     | Meaning                                                                                       |
| ------------------------ | --------------------------------------------------------------------------------------------- |
| **render frame**         | the `RenderFrame` resource: everything a renderer needs to draw one update                    |
| **renderer**             | the module that turns the render frame into a picture                                         |
| **GPU renderer**         | `pill_renderer`, which draws with the graphics card                                           |
| **software renderer**    | `pill_software_renderer`, which draws on the processor                                        |
| **renderer contract**    | `pill_renderer_api`: the trait every renderer implements and the data it is handed            |
| **rendering data crate** | `pill_rendering`: the components and assets a project draws with                              |
| **surface**              | one window or canvas a renderer draws into                                                    |
| **pass**                 | one drawing step: draw the meshes, or run a shader over the whole picture                     |
| **pass chain**           | the ordered passes a renderer runs every update, resolved from the selected pipeline asset    |
| **overlay**              | what is drawn after the pass chain: debug lines, outlines, the grid, the gizmo                |
| **shading method**       | how often the software renderer runs a material's shader: per triangle, per corner, per pixel |
| **software renderer config**       | what one embedded device config's software renderer may draw                                                   |
| **view**                 | anything that renders the scene from one viewpoint: a camera, an editor viewport or a shadow map           |
| **role**                 | one named piece of shading information an optional feature supplies, such as how much light reaches a pixel |
| **rendering layer**      | an optional part of a renderer that supplies or reads roles, such as ray tracing                           |

## Where should I read next?

| If you want to know                                                         | Read                                                         |
| --------------------------------------------------------------------------- | ------------------------------------------------------------ |
| why there are so many crates, and how Pill picks and reloads a renderer     | [Why rendering is split into crates and renderers](renderers_split.md) |
| what the `rendering` system writes, and the rules every renderer follows    | [How each update is drawn](frame_drawing.md)                 |
| what a pass is, where it writes, and how a chain is built and written down | [Render passes](render_passes.md)                            |
| how the GPU renderer batches, binds and draws                               | [The GPU renderer](renderer.md)                              |
| how the software renderer draws without a GPU, what an embedded device lets it draw, and the check that agrees it with the build | [The software renderer](software_renderer.md) |
| how optional features such as ray tracing or an upscaler plug into a renderer, and how a build leaves them out | [Optional rendering providers](rendering_providers.md) |
| what meshes, materials, shaders and lights are, and how they reach a renderer | [Rendering resources](rendering_resources.md)             |
| how the editor's views, debug lines, picking and previews work              | [Surfaces and overlays](surfaces_and_overlays.md)            |
| how a project's egui UI ends up on screen                                   | [User interface](user_interface.md)                          |
| how to use rendering from a project, without the engine's internals         | [Rendering in the user guide](../../user_guide/rendering/rendering.md) |
