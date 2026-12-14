# Rendering resources

## Summary

A scene is drawn from two kinds of data. **Components** place things in the world: a mesh renderer says "draw this mesh with this material here", a camera says "look from here", a light says "light the scene from this direction". **Assets** hold the things themselves: meshes, textures, shaders, materials, passes and pipelines.

All of them are defined in the rendering data crate, `pill_rendering`, and none of them holds anything a renderer created. A renderer reads them every update, keeps its own copy of each asset in the form it draws with, and rebuilds a copy only when its asset's content version changes. That is what lets a material, a texture or a shader change while the project runs.

This page explains each resource from the engine's side, and follows a shader from its HLSL source to both renderers. How to write materials and shaders as a project author is in the [user guide](../../user_guide/rendering/rendering.md).

## At a glance

```text
  components (in the world)                    assets (in the asset store)
  ─────────────────────────                    ───────────────────────────
  TransformComponent                           Mesh ◄──────────┐
  CameraComponent                              Texture ◄──┐    │
  MeshRendererComponent ── handles ─────────────────────────────┤
  DirectionalLightComponent                    Shader ◄──┐│    │
  AmbientLightComponent                        Material ─┘┘ ◄──┘
  SkyComponent ── handles ─────────────────────────────────────┘
  FogComponent (plain values, no asset)
  PostProcessingComponent ── handles ──────►   PostProcessProfile ── lists Materials
                                               RenderPass ── names a Shader and its own parameters
  RenderingManager (resource) ── selects ───►  RenderingPipeline ── lists RenderPasses
```

## Which components draw a scene?

Seven components, plus the engine's transform.

| Component                   | Fields                                                                                      | Defined in            | What reads it                         |
| --------------------------- | ------------------------------------------------------------------------------------------- | --------------------- | ------------------------------------- |
| `TransformComponent`        | `translation`, `rotation`, `scale`                                                          | the engine            | every other row: it places the entity |
| `CameraComponent`           | `enabled`, `priority`, `vertical_fov`, `near`, `far`, `orthographic`, `orthographic_height` | the renderer contract | the camera choice for each surface    |
| `MeshRendererComponent`     | `mesh`, `material` (asset handles)                                                          | the data crate        | instance collection                   |
| `DirectionalLightComponent` | `color`, `intensity`, `casts_shadows`                                                       | the data crate        | the light block                       |
| `AmbientLightComponent`     | `color`, `intensity`                                                                        | the data crate        | the light block                       |
| `SkyComponent`              | `material` (an asset handle)                                                                | the data crate        | the chain's sky pass, the sky's light |
| `FogComponent`              | `density`, `color`, `color_source`                                                          | the data crate        | the frame's fog                       |
| `PostProcessingComponent`   | `profile` (an asset handle)                                                                 | the data crate        | the frame's post-processing match     |

A scene has one sky, one fog and one post-processing look. When several entities carry the sky or the post-processing component, the one with the lowest entity id wins, and the GPU renderer logs that the scene declares more than one. The fog takes the first component the query returns, with no message. [How each update is drawn](frame_drawing.md#how-is-the-fog-chosen) explains the fog's fields.

::: details Why is the camera in the contract, not the data crate?
Because every renderer must draw through a camera, whatever data crate it uses. The render frame copies each surface's camera, so the contract has to know its type. The data crate registers it with the rest, through `register_contract_components`, so a project still meets it next to the other rendering components.
:::

::: details Why does a light have no direction field?
Because the entity's transform already has a rotation. A directional light shines along its entity's forward axis, `-Z` turned by the rotation, the same axis a camera looks down. One rotation then aims the light in the editor, in a scene file and in code, and the editor's light gizmo can draw it from the transform alone.
:::

## Which assets does rendering use?

Seven asset types, all defined in the data crate.

| Asset                | What it is                                                                                      | Imported from                                                                |
| -------------------- | ----------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------- |
| `Mesh`               | vertices and triangles                                                                          | `.obj`, with import settings in `.obj.meta` (`flip_v`, `calculate_tangents`) |
| `Texture`            | an image, with a kind: `Color`, `Normal`, `Equirect` or `Cubemap`                               | an image file and its `.meta`                                                |
| `Shader`             | a vertex and fragment stage pair, and the slots it reads                                        | `.hlsl` and its `.hlsl.meta`                                                 |
| `Material`           | a shader, the values for its slots, the textures for its texture slots, and a `rendering_order` | a `.material` file, or code                                                  |
| `RenderPass`         | one drawing step: its kind, target, inputs, shader or material, and settings                    | a `.render_pass` file, or code                                               |
| `RenderingPipeline`  | an ordered list of passes, each switchable on or off                                            | a `.pipeline` file, or code                                                  |
| `PostProcessProfile` | the materials a scene's post-processing passes draw with, one per pass shader                   | a `.post_profile` file, or code                                              |

A `MeshRendererComponent` holds a `Handle<Mesh>` and a `Handle<Material>`, never the data. Many entities can share one mesh and one material, and a renderer batches them together because they share it.

**`RenderPass` and `RenderingPipeline` are how a frame is drawn.** [Render passes](render_passes.md) is their reference: the three kinds of pass, where a pass writes, how it names a picture an earlier pass wrote, and the file each one is written in.

**`RenderingManager`** is the world resource that selects the pipeline. `set_pipeline` selects one, and `clear` goes back to the built-in chain. `set_append_pipeline` and `clear_append_pipeline` let another owner add passes after the chain without replacing it (see [Surfaces and overlays](surfaces_and_overlays.md#how-does-an-owner-add-a-pass-without-replacing-the-chain)).

### Which materials exist before a project adds any?

Five groups, each installed by the crate that owns the files:

- **The default material**, `pill.pbr.material`, and the **fallback textures**, `default_color.png` and `default_normal.png`. They live in the data crate's `res/`, because they are data a project loads by name. The default material sets the PBR shader's slots to neutral values: white for colours, `1.0` for scalars, which leave any bound map unchanged.
- **The built-in materials**: unlit, lambert and toon, with their shaders. They are the cheapest materials the engine ships, and the simplest the software renderer can draw. `pill_rendering_shaders` defines them, and the GPU renderer installs them when it registers. A material file can name one by its fixed guid.
- **The PBR pipeline and its shaders**, installed by the GPU renderer when the project selected no pipeline of its own (see [The GPU renderer](renderer.md#what-is-the-default-pbr-chain)).
- **The sky material**, `pill.pbr.material.sky`, which draws the panorama a `SkyComponent` names. `pill_rendering_shaders` ships it beside the equirect and cubemap sky shaders, so a scene can put a sky up without authoring a material first.
- **The post-processing materials and their profile**: `pill.pbr.material.bloom.prefilter`, `.bloom.composite`, `.tonemap` and `.lens`, plus `pill.pbr.post_profile.default`, which lists all four. `post_processing::install` imports them and builds each pass from its material's values, so a scene that adds only the profile draws the look the shipped files describe.

::: warning Never change a built-in's guid
The guids of the built-ins are literals, not derived from a file path. A guid is an asset's identity, and one derived from a path would follow whatever file took that path later. Changing one breaks every material file that names it.
:::

## How do lights reach a shader?

Through the light block in the render frame. The `rendering` system packs the world's lights once per update: the first four directional lights in entity order, and every ambient light added into one colour, plus the sky's light when the GPU renderer draws a sky. [How each update is drawn](frame_drawing.md#how-are-lights-packed) lists the block's fields and how each renderer reads them.

The block lives in the renderer contract, not in a shader crate, because the render frame carries it and the contract must not depend on a renderer's crates.

## How does a shader get from HLSL to a renderer?

Every shader is written once, in HLSL, and reaches each renderer in a different form.

```text
                      the .hlsl source + .hlsl.meta
                                   │
                        cooked by slangc
                                   │
                                   ▼
                            the .wgsl file
                       ┌───────────┴─────────────────┐
                       ▼                             ▼
             GPU renderer                   software renderer
             builds a wgpu pipeline         runs generated Rust (built-ins),
             from the WGSL                  or interprets the WGSL (development)
```

### What is cooking?

**Cooking** compiles HLSL to WGSL with the `slangc` tool, into a `.wgsl` file beside each source. The `Shader` asset is built from the cooked file, never from the HLSL directly. `pill_assets::cook_shader_tree` applies the rules below, and every place that cooks calls it, so they all produce the same output.

- **The file name decides the stage.** `*_vertex.hlsl` starts at `vs_main`, and `*_fragment.hlsl` at `fs_main`. Any other name is refused rather than guessed.
- **A ray tracing or compute stage cooks to SPIR-V instead**, because WGSL cannot express it: `*_raygen.hlsl`, `*_miss.hlsl`, `*_closesthit.hlsl`, `*_anyhit.hlsl`, `*_intersection.hlsl` and `*_compute.hlsl` each become a `.spv` file.
- **Folders named `include` hold headers.** Every `include` folder in a tree is on every source's include path, in sorted order. Any other folder that directly holds `.hlsl` files is a source folder.
- **Only stale outputs are written.** Editing a header makes every source that includes it stale again.
- **The compiler comes from `PILL_SLANGC`**, or from the first `slangc` on `PATH`. A compiler found inside the working directory is refused, so a project cannot ship a `slangc.exe` that the cook would run. A `slangc` that runs longer than 120 seconds is stopped.

### Which shader trees are there?

Three, owned by different crates and cooked at different times.

| Tree                                  | Where                                       | Cooked when                                                                                                          | Read as                                            |
| ------------------------------------- | ------------------------------------------- | -------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------- |
| the shared tree                       | `pill_rendering_shaders`'s `res/shaders/`   | its build script runs with the `wgsl` feature, and again when the host's watcher sees an edit                        | built-in `Shader` assets, by the path they live at |
| the GPU renderer's ray tracing stages | `pill_renderer`'s `res/shaders/raytracing/` | the GPU renderer is built                                                                                            | SPIR-V embedded in the GPU renderer                |
| the project's own                     | the project's `res`                         | the development host starts, and again when its watcher sees an edit; a shipping build cooks it before packing `res` | `Shader` assets the project imports                |

The shared tree holds the shared headers (`common.hlsl`, `lit_common.hlsl`, `pbr_surface.hlsl`), the default vertex stage, the simple and PBR lit stages, the post-processing and sky stages, and the unlit, lambert and toon built-ins. Its crate declares the tree as a **read-only resource root** of the asset store, and lists every file it promises to ship, so a missing file stops the engine by name instead of surfacing later as a shader that will not import.

### What does a shader's `.hlsl.meta` say?

The meta file gives the shader its identity and lists what it reads. A material is matched to a shader through these names.

> **Example:** the lambert built-in, `builtin_shaders/lambert_fragment.hlsl.meta`:
>
> ```yaml
> format_version: 1
> asset_type: pill_rendering::Shader
> guid: 7b2a3d4e5c6f47b8ad9e1f2031425566
> settings:
>   vertex: shaders/common_shaders/default_vertex.wgsl
>   parameters:
>   - name: base_color
>     type: Color
>   textures:
>   - name: color
>     type: Color
>     texture_binding: 0
>     sampler_binding: 1
>   engine_parameters: true
>   camera_parameters: true
> ```
>
> A material for this shader sets a `base_color` value and binds a texture to `color`. Any other name the material sets is ignored by this shader.

- **`vertex`** names the vertex stage to pair with, by its cooked path in the asset store. A project's shader can pair with `shaders/common_shaders/default_vertex.wgsl`, because the shared tree is mounted as a read-only resource root.
- **`parameters`** lists the value slots, each `Scalar`, `Bool` or `Color`. The GPU renderer packs a material's values by walking this list, so a misspelt name in a material cannot shift the other values (see [How are parameters packed?](renderer.md#how-are-parameters-packed)).
- **`textures`** lists the texture slots, each with its kind and its texture and sampler bindings.
- **`engine_parameters`** and **`camera_parameters`** say whether the shader binds group 0 (the engine values, the light block and the fog) and group 1 (the camera).

### Can a project shader include a module's header?

Yes. A project's tree is searched against its own `include` folders first, then against the loaded modules' `include` folders. That is how a project shader shades the same surface the PBR pipeline draws: it includes `pbr_surface.hlsl` from the shared tree, fills a `PbrSurface` and calls `shade_pbr_surface`.

::: warning A project header hides a module header with the same name
A project file named `pbr_surface.hlsl` replaces the shared one for every project shader that includes it. The module's copy stays reachable under any name the project does not reuse.
:::

::: details Why does the project's header win?
Because the project is what is being developed. Someone editing a shader expects their own file to be the one that compiles, not a copy buried in an extension.
:::

### How do the two renderers run the cooked shader?

- **The GPU renderer** builds a wgpu pipeline from the WGSL, per shader, and rebuilds it when the shader asset's content version moves. A few stages are embedded straight from the shared crate's cooked files: the default vertex and the simple lit fragment, which the GPU renderer's fallback shader is built from before any asset store exists.
- **The software renderer** cannot run WGSL. It runs the four built-ins as Rust code that `pill_shader_translator` generated from their WGSL, and, with the `interpreter` build option on, interprets an edited built-in or a project shader from its WGSL text. A project's own shader does not run on an embedded device yet. [The software renderer](software_renderer.md#how-do-shaders-run-on-the-processor) explains both paths.

## What happens when a shader is edited while the project runs?

It is re-cooked, and only the shader assets built from it change. No module is rebuilt.

> **Example:** you save `pbr_fragment.hlsl`, in the shared tree, with a new lighting term. The host's shader watcher, on its own thread:
>
> 1. waits until the burst of file events settles;
> 2. cooks the shared tree, and queues every `.wgsl` output whose text changed.
>
> At the next update boundary, after any module reloads, the main thread passes each queued file to the GPU renderer's `pill_render_data_shader_changed` export, on whichever renderer generation is loaded at that moment. The export finds the shader assets built from that file, writes the new WGSL into them and raises their content versions. On the next `render`, the asset sync rebuilds that one shader and every material that uses it, and the resource epoch makes each chain rebuild its pass objects.

An edit to a shader in the **project's** tree works the same way up to the queue. Its output is read by the shader asset's import, so the host only reimports that asset.

A few things to know:

- **The watcher thread runs only host code and `slangc`**, never code inside a module DLL, so a renderer reload can replace the module at any moment.
- **A cook that fails is logged and queues nothing.** The shaders already loaded keep drawing.
- **A SPIR-V stage has nothing to hand over.** The GPU renderer embeds its ray tracing stages when it is built, so editing one is a rebuild of the renderer, not a live shader edit.
- **`PILL__HOST__ASSETS_HOT_RELOADING=0`** starts neither shader watcher.

## How does a renderer know an asset changed?

Through two counters every asset store keeps:

- **The store's revision** goes up whenever any asset is added, changed or removed. A renderer that sees the same revision as last update knows nothing changed and skips its asset sync entirely.
- **Each asset's content version** goes up whenever that asset changes. A renderer that sees a new revision walks the assets of each type and rebuilds only those whose content version moved.

An asset's **identity** is its guid, stored in its `.meta` file. Material, pass and pipeline files name other assets by guid, so renaming or moving a file does not break them. Inside a running world, an asset is reached through a handle, and the render frame carries an **asset key** made from the handle's slot index and generation. A key to a deleted asset never matches the asset that later reuses its slot.

The data crate, the shared shader crate and each renderer declare their `res/` folders as **read-only resource roots**. A project reads their assets by path exactly like its own, but the editor never writes into them.

## Where does each part live?

| What                                                          | Where                                                                                                      |
| ------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| `CameraComponent`                                             | `modules/rendering/pill_renderer_api/src/components/camera.rs`                                             |
| The light block                                               | `modules/rendering/pill_renderer_api/src/lights.rs`                                                        |
| The other components                                          | `modules/extensions/rendering/pill_rendering_core/modules/runtime/data/src/components/`                    |
| The seven asset types                                         | `modules/extensions/rendering/pill_rendering_core/modules/runtime/data/src/assets/`                        |
| `RenderingManager`                                            | `modules/extensions/rendering/pill_rendering_core/modules/runtime/data/src/rendering_manager.rs`           |
| The default material and the fallback textures                | `modules/extensions/rendering/pill_rendering_core/modules/runtime/data/res/`                               |
| The shared shader tree and its headers                        | `modules/extensions/rendering/pill_rendering_core/modules/runtime/shaders/res/shaders/`                    |
| The built-in, PBR, simple, post-processing and sky installers | `modules/extensions/rendering/pill_rendering_core/modules/runtime/shaders/src/pipelines/`                  |
| The ray tracing stages                                        | `modules/extensions/rendering/pill_renderer/modules/runtime/res/shaders/raytracing/`                       |
| Cooking HLSL to WGSL and SPIR-V                               | `modules/assets/pill_assets/src/shader_tree.rs`, `src/rules/hlsl_to_wgsl.rs`, `src/rules/hlsl_to_spirv.rs` |
| The shader watcher                                            | `modules/hosting/pill_development_host/src/watchers/shader.rs`                                             |
| The shader reload export                                      | `modules/extensions/rendering/pill_renderer/modules/runtime/src/shader_hot_reload.rs`                      |
| The built-in shaders as Rust                                  | `modules/extensions/rendering/pill_software_renderer/modules/runtime/shader_generated/`                    |

## Where to read next

- [Rendering in the user guide](../../user_guide/rendering/rendering.md): writing materials, passes and shaders from a project.
- [The GPU renderer](renderer.md): how a material's values and textures are bound.
- [The software renderer](software_renderer.md): how a material's shader runs on the processor.
- [Assets](../concepts/assets.md): handles, guids and the asset store.
