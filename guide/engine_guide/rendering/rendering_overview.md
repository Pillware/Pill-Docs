# Rendering overview

## Summary

Project code never calls a renderer. It describes the scene with components, and at the end of every update the `rendering` system copies that description into the **render frame**: plain data, rebuilt every update. A renderer reads the render frame and draws it.

That seam is what lets one project run on a graphics card or on a small processor with no GPU, run with no window at all, and keep running while the renderer itself is rebuilt and reloaded.

This page is the tour. It shows what each renderer can draw today, and its last two sections point to the page that answers each question. It assumes you know what entities, components, resources and systems are; see [Components](../concepts/components.md) and [Systems](../concepts/systems.md) if not.

## At a glance

Each update, the world flows one way, through the render frame, into the one renderer the run loaded:

```mermaid
flowchart LR
  world["The world<br/>cameras, meshes, lights,<br/>sky, fog, the project's UI"]
  system["The rendering system<br/>runs after every project system"]
  frame[("The render frame<br/>plain data, rebuilt every update")]
  subgraph one["Exactly one renderer per run"]
    gpu["GPU renderer<br/>pill_renderer"]
    software["Software renderer<br/>pill_software_renderer"]
  end
  window["A window or a browser canvas"]
  display["A small display"]
  world --> system --> frame
  frame --> gpu --> window
  frame --> software --> display
```

A headless run, such as a test or a server, loads no renderer: a stub, `HeadlessRenderer`, stands in for it.

## What does it take to put something on screen?

**A camera, something to draw and a light.** Each is an entity with a `TransformComponent` that places it, plus one of these:

| Component                   | What it says                         |
| --------------------------- | ------------------------------------ |
| `CameraComponent`           | look at the world from here          |
| `MeshRendererComponent`     | draw this mesh with this material    |
| `DirectionalLightComponent` | light the scene along this direction |
| `AmbientLightComponent`     | add this much light everywhere       |

A **mesh** is a shape. A **material** names the shader that shades it and the values that shader reads. Both are assets, so the component holds a handle to each. Three optional components change the whole scene: `SkyComponent` (a panorama behind the scene that also lights it), `FogComponent` and `PostProcessingComponent` (the values for bloom, tonemapping and the lens effects). [Rendering resources](rendering_resources.md) describes every component and asset type.

`examples/cube/cube_rust` builds its scene from four such entities, and one of its systems turns the cube every update.

::: details What does the cube's scene look like in code?
This is the rendering part of the example's `create_scene` function, shortened:

```rust
// The camera: the renderer draws the window through it.
world
    .create_entity()
    .with(CameraComponent::default())
    .with(TransformComponent {
        translation: CAMERA_TRANSLATION,
        ..Default::default()
    })
    .build()?;

// The cube: a mesh, a material, and a place in the world.
world
    .create_entity()
    .with(TransformComponent::default())
    .with(
        MeshRendererComponent::builder()
            .mesh(mesh_handle)
            .material(material_handle)
            .build(),
    )
    .build()?;

// The light: it shines along its entity's forward axis, so the rotation aims it.
world
    .create_entity()
    .with(TransformComponent {
        rotation: rotation.to_array(),
        ..Default::default()
    })
    .with(DirectionalLightComponent {
        color: [1.0, 0.97, 0.92],
        intensity: 3.0,
        casts_shadows: true,
    })
    .build()?;

// The fill light: a little light from every direction.
world
    .create_entity()
    .with(AmbientLightComponent { color: [1.0; 3], intensity: AMBIENT_INTENSITY })
    .build()?;
```
:::

::: warning A black object usually means a missing light
A scene is lit only by the lights it declares, plus its sky. With neither, every lit surface draws black. [Troubleshooting rendering](rendering_troubleshooting.md) starts from symptoms like this one.
:::

## What happens in one update?

1. **Your systems and scripts change the world.** The cube's system writes a new rotation into its `TransformComponent`.
2. **The `rendering` system writes the render frame.** It runs after every project system and script, so it sees the final state of the update. It clears the frame and adds one instance for the cube, with its new rotation, its mesh and its material.
3. **The renderer draws.** The frontend hands it the render frame and the asset store. It draws every window and shows the picture.

The render frame holds values only: asset keys instead of pointers, copies of the cameras instead of references. The renderer keeps nothing that points back into the world. [How each update is drawn](frame_drawing.md) lists every field.

## Which crates is rendering made of?

Only the two renderers draw. Every other crate is plain data or plain functions and links no graphics library. An arrow means "depends on"; a dependency that follows from another arrow is left out.

```mermaid
flowchart BT
  api["pill_renderer_api<br/>the renderer contract"]
  data["pill_rendering<br/>components and assets"]
  core["pill_rendering_core<br/>fills the render frame"]
  shaders["pill_rendering_shaders<br/>built-in shader sources"]
  ui["pill_ui_frame<br/>UI draw lists"]
  gpu["pill_renderer<br/>the GPU renderer"]
  software["pill_software_renderer<br/>the software renderer"]
  project["your project"]
  data --> api
  core --> data
  core --> ui
  shaders --> data
  gpu --> core
  gpu --> shaders
  software --> core
  project --> data
```

| Crate                    | What it holds                                                                                                           |
| ------------------------ | ----------------------------------------------------------------------------------------------------------------------- |
| `pill_renderer_api`      | the renderer contract: the `PillRenderer` trait, the render frame, cameras and surfaces                                 |
| `pill_rendering`         | the rendering data crate: the components and assets a project draws with, and `RenderingManager`                        |
| `pill_rendering_core`    | the logic both renderers share: filling the render frame, camera and picking maths                                      |
| `pill_rendering_shaders` | the built-in shaders' HLSL sources and cooked WGSL, and the code that installs the built-in materials and the PBR chain |
| `pill_ui_frame`          | the plain draw lists a UI hands to a renderer                                                                           |
| `pill_renderer`          | the GPU renderer, which links wgpu                                                                                      |
| `pill_software_renderer` | the software renderer, which links no graphics library                                                                  |

A project depends on the data crate and never names a renderer: the host loads one for it. [Why rendering is split into crates and renderers](renderers_split.md) explains why each crate exists and how Pill picks the renderer.

## Which renderer runs where?

**The GPU renderer runs wherever there is a graphics card; the software renderer runs where there is none.** Both implement the same contract and read the same render frame, so the same project draws on both, and a project enables exactly one of them.

| Question                    | GPU renderer (`pill_renderer`)    | Software renderer (`pill_software_renderer`)                               |
| --------------------------- | --------------------------------- | -------------------------------------------------------------------------- |
| Runs on                     | Windows, Linux, macOS and the web | an ESP32 embedded device, or a window as a preview of one                  |
| Draws into                  | a window or a browser canvas      | an RGB565 framebuffer at the display's resolution                          |
| Runs a material's shader as | WGSL on the GPU, through wgpu     | Rust generated from the shader's WGSL, on the processor                    |
| What limits it              | what the GPU offers               | the device's software renderer config: shading methods, memory, pass kinds |

## What can each renderer draw today?

| Feature                                      | GPU renderer                                                 | Software renderer                                         |
| -------------------------------------------- | ------------------------------------------------------------ | --------------------------------------------------------- |
| directional lights                           | the first four                                               | the first four                                            |
| ambient lights                               | all of them, summed                                          | all of them, summed                                       |
| point and spot lights                        | not built yet                                                | not built yet                                             |
| shadows                                      | ray traced, from the first directional light, on Vulkan only | no                                                        |
| reflections                                  | ray traced, on Vulkan only                                   | no                                                        |
| sky                                          | a panorama or a cubemap, which also lights the scene         | no: the background colour                                 |
| fog                                          | yes, and its colour can follow the sky                       | yes, with its fixed colour                                |
| post-processing (bloom, tonemapping, lens)   | yes, under the PBR chain                                     | no                                                        |
| a project's own shaders                      | yes, hot reloaded                                            | only with the `interpreter` build option; not on a device |
| surfaces                                     | as many as the frontend attaches                             | one: the display                                          |
| appended passes                              | yes                                                          | no                                                        |
| debug lines, labels and the project's UI     | yes                                                          | yes                                                       |
| editor views, outlines, grid, gizmo, picking | yes                                                          | no                                                        |

[The GPU renderer](renderer.md#what-are-its-current-limitations) and [The software renderer](software_renderer.md#can-it-run-a-pass-chain) give the details behind each "no".

## Why can rendering change while the project runs?

**Because the world holds nothing that belongs to a renderer.** Its GPU buffers, pipelines and cached textures live only inside it, and a new renderer builds them all again from the world and the asset store.

> **Example:** you change how the GPU renderer batches draws and save. The host rebuilds `pill_renderer`, attaches the new renderer to the same window and logs `renderer reattached to the window`. The cube keeps turning, because its entity and assets were never touched. If you edit the cube's material file instead, only that material is rebuilt, on the next update.

[What does each kind of edit rebuild?](renderers_split.md#what-does-each-kind-of-edit-rebuild) covers every case.

## Where do I find the answer?

| Question                                                           | Answer                                                                                       |
| ------------------------------------------------------------------ | -------------------------------------------------------------------------------------------- |
| Something draws wrong, or not at all                               | [Troubleshooting rendering](rendering_troubleshooting.md)                                    |
| What does the `rendering` system write, and when does it run?      | [How each update is drawn](frame_drawing.md)                                                 |
| How is a chain of passes put together and written down?            | [Render passes](render_passes.md)                                                            |
| What does the GPU renderer draw by default?                        | [What is the default PBR chain?](renderer.md#what-is-the-default-pbr-chain)                  |
| How do materials and passes feed a shader?                         | [The GPU renderer](renderer.md#how-do-materials-and-passes-feed-a-shader)                    |
| How does a shader get from HLSL to a renderer?                     | [Rendering resources](rendering_resources.md#how-does-a-shader-get-from-hlsl-to-a-renderer)  |
| How does a shader run without a GPU?                               | [The software renderer](software_renderer.md#how-do-shaders-run-on-the-processor)            |
| What may an embedded device draw, and who checks it?               | [What does the capability check do?](software_renderer.md#what-does-the-capability-check-do) |
| How does ray tracing plug into a renderer, and how is it left out? | [Optional rendering providers](rendering_providers.md)                                       |
| How do the editor's views, debug lines, picking and previews work? | [Surfaces and overlays](surfaces_and_overlays.md)                                            |
| How does a project's egui UI reach the screen?                     | [User interface](user_interface.md)                                                          |
| How do I use rendering from a project, without the internals?      | [Rendering in the user guide](../../user_guide/rendering/rendering.md)                       |

## Which words does this section use?

The rendering pages use these words in one sense only. The [shared vocabulary](../../other/guide_writing_guidelines.md#_18-use-the-shared-vocabulary) defines them.

| Word                         | Meaning                                                                                                     |
| ---------------------------- | ----------------------------------------------------------------------------------------------------------- |
| **render frame**             | the `RenderFrame` resource: everything a renderer needs to draw one update                                  |
| **renderer**                 | the module that turns the render frame into a picture                                                       |
| **GPU renderer**             | `pill_renderer`, which draws with the graphics card                                                         |
| **software renderer**        | `pill_software_renderer`, which draws on the processor                                                      |
| **renderer contract**        | `pill_renderer_api`: the trait every renderer implements and the data it is handed                          |
| **rendering data crate**     | `pill_rendering`: the components and assets a project draws with                                            |
| **surface**                  | one window or canvas a renderer draws into                                                                  |
| **pass**                     | one drawing step: draw the meshes, or run a shader over the whole picture                                   |
| **pass chain**               | the ordered passes a renderer runs every update, resolved from the selected pipeline asset                  |
| **overlay**                  | what is drawn after the pass chain: debug lines, outlines, the grid, the gizmo                              |
| **shading method**           | how often the software renderer runs a material's shader: per triangle, per corner, per pixel               |
| **software renderer config** | what one embedded device config's software renderer may draw                                                |
| **view**                     | anything that renders the scene from one viewpoint: a camera, an editor viewport or a shadow map            |
| **role**                     | one named piece of shading information an optional feature supplies, such as how much light reaches a pixel |
| **rendering provider**       | an optional part of a renderer that supplies or reads roles, such as ray tracing                            |
