# Rendering

## Summary

Rendering turns your world into a picture. You never draw anything yourself. You describe the scene with components, and after your systems have run each update, the renderer reads those components and draws them.

An entity is drawn when it has a `TransformComponent` and a `MeshRendererComponent`. The world also needs one entity with a `CameraComponent` to look through, and lights to see by: a scene is lit only by the light components it declares. Pill's GPU renderer, `pill_renderer`, is on in every windowed project and starts with a ready-made **PBR pipeline**: lit meshes, an optional sky, bloom, tone mapping and a final colour grade. The last four are post-processing passes, and a scene that carries a `PostProcessingComponent` supplies the values each of them draws with.

## At a glance

| You want...                            | Add or change                                                                                           |
| -------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| an object on screen                    | an entity with `TransformComponent` and `MeshRendererComponent`                                         |
| a point of view                        | an entity with `TransformComponent` and `CameraComponent`                                               |
| light                                  | an entity with `DirectionalLightComponent`, aimed by its rotation, and one with `AmbientLightComponent` |
| a shape                                | a `Mesh` asset, from an `.obj` file                                                                     |
| a surface look                         | a `Material` asset, usually a `.material` file                                                          |
| an image on a surface                  | a `Texture` asset, from a `.png`, `.jpg` or `.hdr` file                                                 |
| a sky                                  | a sky material on a SkyComponent                                                                        |
| a different look for the whole picture | another pipeline, set on the `RenderingManager` resource                                                |
| your own shading                       | an HLSL shader under `res`, named by a material                                                         |
| lines and labels while debugging       | the `DebugDraw` resource                                                                                |

The renderer's types come from the crate `pill_rendering`. Your project depends on it in its `Cargo.toml`, with `default-features = false`, the same way every example project does.

## What do I need to put something on screen?

You need a camera, at least one drawable entity, and a light. Each needs a `TransformComponent`, which says where it is, how it is rotated and how it is scaled.

| Component                   | What it says                          |
| --------------------------- | ------------------------------------- |
| `TransformComponent`        | where the entity is                   |
| `CameraComponent`           | "look at the world from here"         |
| `MeshRendererComponent`     | "draw this mesh with this material"   |
| `DirectionalLightComponent` | "light the scene from this direction" |
| `AmbientLightComponent`     | "add this much light everywhere"      |

Without a light, the cube in the example below is drawn, but black: the shipped shaders add no light of their own.

A **mesh** is a shape: its vertices and triangles. A **material** says how the shape looks: which shader colours it, and which colours, numbers and textures that shader reads. Both are [assets](../concepts/assets.md), so the component holds only a handle to each.

> **Example:** this function loads a cube's mesh and material from `res`, then adds a camera, the cube and two lights. Call it from your project's `init`.
>
> ```rust
> use std::path::Path;
>
> use pill_engine::*;
> use pill_rendering::{
>     AmbientLightComponent, CameraComponent, DirectionalLightComponent, Material, Mesh,
>     MeshRendererComponent, TransformComponent,
> };
>
> // Loads the cube's mesh and material, then adds a camera, the cube and its lights.
> fn build_scene(world: &mut World) -> Result<(), Box<dyn std::error::Error>> {
>     // The shape and the look, both files under `res`.
>     let cube_mesh = world.load_asset::<Mesh>("models/cube.obj")?;
>     let cube_material = world
>         .get_resource_mut::<AssetManager>()
>         .ok_or("the AssetManager is missing")?
>         .import_standalone::<Material>(Path::new("materials/cube.material"))?
>         .handle;
>
>     // The camera, 5 units along +Z. With no rotation it looks along -Z,
>     // so it sees the origin.
>     world
>         .create_entity()
>         .with(CameraComponent::default())
>         .with(TransformComponent {
>             translation: [0.0, 0.0, 5.0],
>             ..Default::default()
>         })
>         .build()?;
>
>     // The cube, at the origin.
>     world
>         .create_entity()
>         .with(TransformComponent::default())
>         .with(
>             MeshRendererComponent::builder()
>                 .mesh(&cube_mesh)
>                 .material(&cube_material)
>                 .build(),
>         )
>         .build()?;
>
>     // The light, shining down and away from the camera. A directional light
>     // shines along its entity's forward axis (-Z), so the rotation aims it.
>     let travel_direction = glam::Vec3::new(-0.5, -0.6, -1.0).normalize();
>     let rotation = glam::Quat::from_rotation_arc(glam::Vec3::NEG_Z, travel_direction);
>     world
>         .create_entity()
>         .with(TransformComponent {
>             rotation: rotation.to_array(),
>             ..Default::default()
>         })
>         .with(DirectionalLightComponent {
>             color: [1.0, 0.97, 0.92],
>             intensity: 3.0,
>             casts_shadows: true,
>         })
>         .build()?;
>
>     // A little light from every direction, so the faces turned away from
>     // the light are dark, not black.
>     world
>         .create_entity()
>         .with(AmbientLightComponent { color: [1.0; 3], intensity: 0.05 })
>         .build()?;
>     Ok(())
> }
> ```
>
> The `cube` example (`examples/cube/cube_rust`) is this project, complete, with the mesh and material files. It depends on `glam` for the light's rotation.

That is all the rendering code a project needs. To move the cube, change its `TransformComponent` in a system. The renderer draws the new position in the same update.

## What happens every update?

Every update has two halves: your code changes the world, then the renderer draws it.

```text
 your systems             the `rendering` system            the renderer
 and scripts        ──►   reads cameras, transforms   ──►   draws every view
 change components        and mesh renderers                and shows the picture
```

- The `rendering` system runs in the `post_project` phase, after your systems and script components. So it always sees the final positions of the update.
- Your project never calls the renderer. Adding, changing and removing components is the whole interface.
- In the editor, rendering also runs while you edit, so the Scene views show your scene before you press Play.

## How does the camera work?

The camera entity's `TransformComponent` places it, and its `CameraComponent` says how it sees. A camera with no rotation looks along -Z. The renderer only draws perspective views.

| Field          | Default  | What it does                                                |
| -------------- | -------- | ----------------------------------------------------------- |
| `enabled`      | `true`   | a disabled camera is never used                             |
| `priority`     | `0`      | when several cameras are enabled, the highest priority wins |
| `vertical_fov` | `60.0`   | vertical field of view, in degrees                          |
| `near`         | `0.1`    | the closest distance that is drawn, in world units          |
| `far`          | `1000.0` | the furthest distance that is drawn, in world units         |

- **Several cameras:** the window shows the enabled camera with the highest `priority`. When two have the same priority, the one with the lower entity id wins, so the choice does not change from one update to the next.
- **No enabled camera:** nothing is drawn. This is not an error, and the log does not report it as one.
- **A value the renderer cannot use**, such as a field of view of 0 or a far plane in front of the near plane, is replaced with a working default instead of breaking the picture.
- **In the editor**, the Scene views use the editor's own cameras, which are not entities in your world. The Game tab shows your project through your camera, chosen by the rules above.

## What are meshes, textures and materials?

They are the three kinds of asset a drawn entity uses. Each comes from a file in `res`, or from your code.

| Asset      | Files                           | Import settings in its `.meta`                                       |
| ---------- | ------------------------------- | -------------------------------------------------------------------- |
| `Mesh`     | `.obj`                          | `flip_v` and `calculate_tangents`, both `true` by default            |
| `Texture`  | `.png`, `.jpg`, `.jpeg`, `.hdr` | `texture_type`: `Color` (default), `Normal`, `Equirect` or `Cubemap` |
| `Material` | `.material`, written by Pill    | none: the file itself is the asset                                   |

### Which texture type should I use?

The texture type tells the renderer how to read the image. The bytes alone do not say whether they are colours or directions.

- **`Color`** for anything you see as colour: base colour, emissive. Pill converts it from sRGB to linear light before a shader reads it.
- **`Normal`** for normal maps. The values are read exactly as stored. A normal map imported as `Color` is converted like a colour, and its lighting comes out wrong.
- **`Equirect`** and **`Cubemap`** for skies, usually from an `.hdr` file. See [How do I add a sky?](#how-do-i-add-a-sky).

Set the type in the texture's `.meta` file, or choose it when you import the texture for the first time:

```rust
assets.import(
    AssetImport::<Texture>::new("textures/brick_normal.png", MetadataPolicy::CreateIfMissing)
        .with_initial_settings(TextureImportSettings {
            texture_type: TextureType::Normal,
        }),
)?;
```

## How do I make a material for the default pipeline?

Use the PBR shader, and set its four numbers and up to four textures. The default pipeline only draws materials that use this shader.

A material holds:

- the **shader** that colours the surface,
- **parameters**: named numbers and colours the shader reads,
- **textures**: named images the shader reads,
- a **rendering order** (see [Can I control which material draws first?](#can-i-control-which-material-draws-first)).

The PBR shader reads these slots:

| Slot                 | Kind               | What it does                                                                  |
| -------------------- | ------------------ | ----------------------------------------------------------------------------- |
| `pbr_base`           | colour parameter   | the base colour, multiplied with the `base_color` texture                     |
| `pbr_roughness`      | number parameter   | 0 is mirror-smooth, 1 is fully matte; multiplied with the map's green channel |
| `pbr_metallic`       | number parameter   | 0 is non-metal, 1 is metal; multiplied with the map's blue channel            |
| `pbr_emissive`       | colour parameter   | light the surface gives off, multiplied with the `emissive` texture           |
| `base_color`         | texture (`Color`)  | the surface's colour                                                          |
| `normal`             | texture (`Normal`) | small surface detail for the lighting                                         |
| `metallic_roughness` | texture            | glTF layout: roughness in green, metallic in blue                             |
| `emissive`           | texture (`Color`)  | where and in which colour the surface glows                                   |

A texture slot you leave empty reads a plain white texture (a flat normal for `normal`). So with no textures, each parameter is used as it is.

**A new material glows white.** A `.material` you create in the editor starts with every factor at `1.0` and no textures. With white textures behind them, that is fully metallic, fully rough and emitting white light. For an ordinary surface, set `pbr_metallic` to `0.0` and `pbr_emissive` to black.

An emissive colour brighter than `1.0` makes the surface glow: the bloom pass spreads light around it.

### As a file

A `.material` file is YAML. This is the `cube` example's material:

```yaml
format_version: 1
asset_type: pill_rendering::assets::Material
guid: 0000000000000000000000000000c002
asset:
  shader: 8cedb4197c9f26a86708b1cd14399eab   # the PBR shader
  textures: {}
  parameters:
    pbr_base:
      Color: [0.8, 0.8, 0.82]
    pbr_emissive:
      Color: [0.0, 0.0, 0.0]
    pbr_metallic:
      Scalar: 0.0
    pbr_roughness:
      Scalar: 0.35
  rendering_order: 255
```

- `guid` identifies this material. Any 32-digit hex value works if no other asset in the project uses it. The editor writes one for you when it creates the file.
- `shader` and the values under `textures` are guids too: the shader's, and each texture's from its own `.meta` file.

> **Example:** a material with a texture names it by slot and guid:
>
> ```yaml
> textures:
>   base_color: e5563cb06bb16148943b2da7de466e1d   # the guid in grid.png.meta
> ```

**Load textures before the materials that use them.** A material file finds its textures (and its shader) by guid when it loads. A guid whose asset is not loaded yet resolves to nothing: the texture slot falls back to white, and the shader falls back to the renderer's built-in one, which the default pipeline does not draw. The log then says `asset reference resolves to no loaded asset; using the invalid handle`.

### In code

Build the material with `Material::builder` and add it to the `AssetManager`. Always name a shader: a builder that names none uses the built-in shader, which the default pipeline does not draw.

```rust
use pill_rendering::{Material, Shader};

let assets = world
    .get_resource_mut::<AssetManager>()
    .ok_or("the AssetManager is missing")?;
let pbr_shader = assets
    .handle_by_name::<Shader>("shaders/pbr_pipeline/pbr_fragment.hlsl")
    .ok_or("the PBR shader is not installed")?;
let red = assets.add(
    Material::builder("red")
        .shader(&pbr_shader)
        .color_parameter("pbr_base", [0.8, 0.1, 0.1])
        .scalar_parameter("pbr_roughness", 0.4)
        .scalar_parameter("pbr_metallic", 0.0)
        .color_parameter("pbr_emissive", [0.0, 0.0, 0.0])
        .build(),
);
```

A shader is an imported asset, named by the path it came from, so the PBR shader's name is `shaders/pbr_pipeline/pbr_fragment.hlsl` - the path inside the renderer's `res`, which it mounts as a read-only module root.

A material created in code has no file and no guid, so a scene cannot save a reference to it. See [Assets](../concepts/assets.md).

To change a material while the project runs, change it through its handle (`assets.get_mut(red)`). Every entity that uses it changes in the same update.

## How do I light a scene?

Add entities with light components. A scene is lit only by the lights it declares: with none, every lit surface is drawn black.

| Component                   | What it adds                                                      | Its fields                            |
| --------------------------- | ----------------------------------------------------------------- | ------------------------------------- |
| `DirectionalLightComponent` | light from one direction, like the sun, on the faces turned to it | `color`, `intensity`, `casts_shadows` |
| `AmbientLightComponent`     | a flat fill light every surface gets, whichever way it faces      | `color`, `intensity`                  |

**How do I aim a directional light?** By rotating its entity. A directional light has no position: it shines along its entity's forward axis, `-Z` turned by the rotation, the same axis a camera looks down. Its translation changes nothing. [What do I need to put something on screen?](#what-do-i-need-to-put-something-on-screen) shows a light aimed with `glam::Quat::from_rotation_arc`.

The rules:

- **Up to four directional lights count**, in entity order. A fifth and more are ignored, and the log says so once: `the scene declares more directional lights than the light block holds; the extra lights are ignored`.
- **Ambient lights add up** into one fill light. `AmbientLightComponent::default()` has an `intensity` of `0.0`, so it adds nothing until you set one.
- **Changes show in the same update.** Change a light's components from a system, or its fields in the Inspector, and the next picture uses the new values.

> **Example:** a day-night cycle. A system turns the sun entity's rotation a little every update, and lowers its `intensity` as it sinks below the horizon. Raising the ambient light's `intensity` at night keeps the scene from going fully black.

**Which shaders use the lights?** The PBR shader, the simple pipeline's default lit shader and the built-in lit materials. An unlit shader, such as the one in [How do I write my own shader?](#how-do-i-write-my-own-shader), ignores them. Your own shader can read them too: `#include "common.hlsl"`, which declares them as `lights`, at group 0, binding 1, and keep `engine_parameters` on in its `.meta`. The software renderer reads the same lights.

**What is not there yet:**

- **No point or spot lights.** Directional and ambient lights are the only kinds.
- **No shadow maps.** Shadows come only from hardware ray tracing: with the GPU renderer's `ray_tracing` [build option](../advanced/project_settings.md#what-are-build-options) on a GPU that supports it, the PBR shader draws traced shadows from the first directional light, whatever its `casts_shadows` says.
- **No image-based lighting on the meshes' own shaders, apart from the sky.** A sky lights the scene: the panorama's average radiance, scaled by the material's `sky_exposure` and `sky_tint`, joins the ambient term, and the ray-traced path lights per pixel from the panorama. There is no per-pixel image-based lighting outside that path.

## How do I add a sky?

Put a **`SkyComponent`** on an entity, naming a **sky material**: a material whose shader is one of the two sky shaders, with a panorama in its `sky` slot. The default chain already holds an enabled sky pass that names the equirect shader, so nothing has to be switched on first, and the sky is drawn only where no mesh was drawn.

1. Import a panorama, usually an `.hdr` file, with the texture type `Equirect`.
2. Write a material that names the equirect sky shader and the texture, or copy the shipped `materials/pill.pbr.material.sky` and add your panorama to it:

    ```yaml
    format_version: 1
    asset_type: pill_rendering::assets::Material
    guid: 7d3e1f0a9b8c4d2e6f1a3b5c7d9e0f12
    asset:
      shader: 79ad2e2929813e8532c45794157f79d4   # the equirect sky shader
      textures:
        sky: <the guid in your .hdr file's .meta>
      parameters:
        sky_tint:
          Color: [1.0, 1.0, 1.0]
        sky_exposure:
          Scalar: 1.0
        sky_rotation:
          Scalar: 0.0   # degrees
      rendering_order: 255
    ```

3. Load the texture, then the material, and give the material to an entity's component:

    ```rust
    use pill_rendering::SkyComponent;

    assets.import(
        AssetImport::<Texture>::new("textures/sky.hdr", MetadataPolicy::CreateIfMissing)
            .with_initial_settings(TextureImportSettings {
                texture_type: TextureType::Equirect,
            }),
    )?;
    let sky = assets
        .import_standalone::<Material>(Path::new("materials/sky.material"))?
        .handle;

    world.create_entity().with(SkyComponent::new(sky)).build()?;
    ```

The component is the sky's whole value: its panorama, its exposure, its tint and its rotation. Nothing writes the chain at runtime, so the sky a scene declares is the sky the frame runs.

**The shaders have to agree.** The chain's sky pass names a shader, and it draws the scene's material only when the material names the same one. A material with a different shader is refused: the pass is skipped, the scene keeps the colour the frame starts from, and the log says so once. A sky material that binds no panorama, a scene with no sky pass in its chain, and a sky pass that is switched off are each reported the same way.

**A cubemap sky is one edit away.** A texture imported as `Cubemap` needs the chain's sky pass repointed at the cubemap shader, `65967282c05bbcdc38ada97e62daddaf`: open the pass `pill.pbr.pass.sky` and change its `shader` guid. Until then its material is refused with the message above.

**Chains written before this version.** The sky pass used to be switched on by the scene, so an older chain file may hold no sky pass. Nothing adds one for you: add the `pill.pbr.pass.sky` pass to the chain yourself, directly after the opaque pass, or the scene's `SkyComponent` reports that the chain has no sky pass and draws no sky.

## How do I change how the post-processing looks?

Put a **`PostProcessingComponent`** on an entity, naming a **post-process profile**: a `.post_profile` asset that lists materials. The chain still declares which post-processing passes run; the profile supplies the values each pass draws with.

The rule is the same one the sky follows: a material is matched to the running pass whose **shader** equals the material's own. A pass with no matching material draws with the values the chain gives it. The pass keeps reading the pictures earlier passes wrote; only the material's numbers change.

The shaders crate ships a complete material for each built-in pass, plus a profile that lists them:

| Material                                  | Pass      | What its values do                             |
| ----------------------------------------- | --------- | ---------------------------------------------- |
| `pill.pbr.material.bloom.prefilter`       | bloom     | the brightness cut-off and how softly it ramps |
| `pill.pbr.material.bloom.composite`       | composite | how much of the bloom is added back            |
| `pill.pbr.material.tonemap`               | tonemap   | the curve's contrast and its mid-grey points   |
| `pill.pbr.material.lens`                  | lens      | distortion, vignette, split colour and grain   |

```rust
use pill_rendering::{PostProcessProfile, PostProcessingComponent};
use std::path::Path;

let assets = world
    .get_resource_mut::<AssetManager>()
    .ok_or("the AssetManager is missing")?;
let profile = assets
    .import_standalone::<PostProcessProfile>(Path::new("profiles/pill.pbr.post_profile.default"))?
    .handle;
world
    .create_entity()
    .with(PostProcessingComponent::new(profile))
    .build()?;
```

To make the look your own, copy the profile and the material files you want to change into your project's `res`, edit the numbers, and point the copied profile at the copied material guids.

**The profile is a renderer asset, so mind the module order.** The shipped profile and its materials live in the renderer's module. A game build registers every module before the project starts, so the code above finds them. The development host loads the project module before the renderer module, so a project that adds the component during its first `init` sees the profile only after the project's next reload; until then the frame reports that the profile does not resolve and every pass draws the chain's own values. A project that makes its own profile in its own `res` has the same rule, because its materials name the renderer's shaders.

**The component changes values, never structure.** It cannot add or remove a pass, and a profile entry has no on/off switch; turning an effect off is a value (a bloom strength of zero). Which passes run is the pipeline's business, shown in [How do I change how the whole picture looks?](#how-do-i-change-how-the-whole-picture-looks).

**A scene declares one look.** With more than one `PostProcessingComponent`, the entity with the lowest id wins and the others are reported once. A material whose shader no running pass uses, two materials for one shader, and a material that leaves a declared value unset are each reported once too.

## How do I change how the whole picture looks?

Choose another **pipeline**. A pipeline is an ordered list of **passes**, and each pass is one drawing step. The `RenderingManager` resource holds the pipeline the renderer runs.

The default PBR pipeline has these passes:

| Pass      | What it does                                                          |
| --------- | --------------------------------------------------------------------- |
| opaque    | draws every mesh whose material uses the PBR shader                   |
| sky       | draws the scene's sky material behind the meshes                      |
| bloom     | finds the brightest parts of the picture                              |
| composite | adds their glow back over the picture                                 |
| tonemap   | brings very bright values into the range a screen can show            |
| lens      | adds film grain, a colour grade and a vignette, and writes the window |

You can pick one of these pipelines:

| Pipeline          | How to choose it                                                 | What you get                                                                           |
| ----------------- | ---------------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| PBR (the default) | nothing to do                                                    | lit meshes, bloom, tone mapping, colour grade                                          |
| simple            | build a one-pass chain on the simple shader, then `set_pipeline` | one lit pass straight to the window, no post-processing                                |
| built-in          | `RenderingManager::clear()`                                      | one pass that draws every material through its own shader                              |
| your own          | build `RenderPass` and `RenderingPipeline` assets                | anything; see [Rendering overview](../../engine_guide/rendering/rendering_overview.md) |

> **Example:** the simple pipeline is one geometry pass that writes the window. The renderer ships its shader; the project builds the pass and the chain around it, then hands the chain to the resource.
>
> ```rust
> use pill_rendering::{
>     Material, PassKind, PassTarget, RenderPass, RenderingManager, RenderingPipeline, Shader,
> };
>
> let assets = world
>     .get_resource_mut::<AssetManager>()
>     .ok_or("the AssetManager is missing")?;
> let shader = assets
>     .handle_by_name::<Shader>("shaders/simple_pipeline/default_lit_fragment.hlsl")
>     .ok_or("the simple shader is not installed")?;
> let pass = assets.add(
>     RenderPass::new("my_project.simple")
>         .with_kind(PassKind::Geometry)
>         .with_shader(shader)
>         .with_target(PassTarget::Surface),
> );
> let pipeline = assets.add(RenderingPipeline::new().with_pass(pass));
>
> world
>     .get_resource_mut::<RenderingManager>()
>     .ok_or("the RenderingManager is missing")?
>     .set_pipeline(pipeline);
> ```

The renderer starts using a new pipeline in the next update. In the editor, a pipeline your project sets during Play is put back when you press Stop.

## How do I build a chain of my own passes?

When one pass is not enough, chain two. The first writes a picture into a named **offscreen target**, and the second reads that picture by name. That is all the default PBR chain does: opaque writes `hdr`, and the four passes after it read it in turn.

A two-step look of your own, then: a pass that draws your meshes into `lit`, and a fullscreen pass that samples `lit` and writes the window.

```rust
use pill_rendering::{PassKind, PassTarget, RenderPass, RenderingPipeline, RenderingManager};

// Step 1: the geometry pass. It names its shader, so it draws only the instances
// whose material uses that shader, and it writes a picture later passes can read.
let scene_pass = assets.add(
    RenderPass::new("my_project.scene")
        .with_shader(scene_shader)
        .with_target(PassTarget::Offscreen("lit".to_owned())),
);

// Step 2: the fullscreen pass. `source` is the texture slot its shader declares,
// and the value is the name the first pass wrote - not an asset.
let finish_pass = assets.add(
    RenderPass::new("my_project.finish")
        .with_kind(PassKind::Fullscreen)
        .with_shader(finish_shader)
        .with_input("source", "lit")
        .with_target(PassTarget::Surface),
);

// Step 3: the chain. Entries run in this order, and the window is written last.
let pipeline = assets.add(
    RenderingPipeline::new()
        .with_pass(scene_pass)
        .with_pass(finish_pass),
);

world
    .get_resource_mut::<RenderingManager>()
    .ok_or("the RenderingManager is missing")?
    .set_pipeline(pipeline);
```

- **Name a target with a word you expect to read in the log.** A pass that reads a name no earlier pass wrote is skipped, and the message names both the pass and the target.
- **A fullscreen pass can draw at a smaller size.** `.with_target_scale(2)` makes its targets half the window on each axis, a quarter of the pixels. Only a fullscreen pass can: a geometry pass shares the window's depth buffer, so it must be full size.
- **`order` moves a pass without moving the list.** Passes sort by `order` (`0` by default) before they run, so a pass with `order: 5` runs after one with `order: 1`.
- **The last pass writes the window.** Anything written there earlier is overwritten.
- **A chain can also be a file.** A `.render_pass` file holds one pass and a `.pipeline` file holds the chain; [Render passes](../../engine_guide/rendering/render_passes.md#how-is-a-pass-written-as-a-file) shows both.

## Can I control which material draws first?

Yes, with the material's `rendering_order`. Inside a pass, materials with a **higher** value draw **earlier**. The default is `255`, the highest, so a material you give a lower value draws after the others.

This is what lets a see-through material draw after the solid ones. Blending itself is a setting of the pass, not of the material.

## How do I write my own shader?

Write the fragment stage in HLSL under `res`, describe its inputs in a `.meta` file beside it, and load it like any other asset. Pill compiles it to the format the GPU runs.

1. **Name the file after its stage.** A fragment stage is `<name>_fragment.hlsl`, and its entry point is `fs_main`. A file named any other way is refused.
2. **Write `<name>_fragment.hlsl.meta` by hand.** It names the vertex stage to pair with, and every parameter and texture the shader reads.
3. **Load it** with `world.load_asset::<Shader>("shaders/<name>_fragment.hlsl")`.
4. **Name it in a material**, and make sure a pass draws it (see below).

> **Example:** an unlit shader, `res/shaders/unlit_fragment.hlsl`, that shows a texture times a tint with no lighting:
>
> ```hlsl
> // What the default vertex stage hands every pixel, in this order.
> struct PixelInput
> {
>     [[vk::location(0)]] float3 tangent_space_position : TEXCOORD0;
>     [[vk::location(1)]] float2 texture_coordinates    : TEXCOORD1;
>     [[vk::location(2)]] float3 tangent                : TEXCOORD2;
>     [[vk::location(3)]] float3 bitangent              : TEXCOORD3;
>     [[vk::location(4)]] float3 normal                 : TEXCOORD4;
>     [[vk::location(5)]] float3 world_position         : TEXCOORD5;
> };
>
> // One float4 per parameter, in the order the .meta lists them.
> struct MaterialParams
> {
>     float4 tint;
> };
>
> [[vk::binding(0, 2)]] ConstantBuffer<MaterialParams> material;
> [[vk::binding(0, 3)]] Texture2D color_texture;
> [[vk::binding(1, 3)]] SamplerState color_sampler;
>
> struct PixelOutput
> {
>     [[vk::location(0)]] float4 color : SV_TARGET0;
> };
>
> [shader("fragment")]
> PixelOutput fs_main(PixelInput input)
> {
>     PixelOutput output;
>     float4 sampled = color_texture.Sample(color_sampler, input.texture_coordinates);
>     output.color = float4(sampled.rgb * material.tint.rgb, 1.0);
>     return output;
> }
> ```
>
> And its `unlit_fragment.hlsl.meta`:
>
> ```yaml
> format_version: 1
> asset_type: pill_rendering::assets::Shader
> guid: 3f1c0d9e8b7a46e5a2c4d6e8f0a1b2c3
> settings:
>   vertex: shaders/common_shaders/default_vertex.wgsl
>   parameters:
>   - name: tint
>     type: Color
>   textures:
>   - name: color
>     type: Color
>     texture_binding: 0
>     sampler_binding: 1
>   engine_parameters: true
>   camera_parameters: true
> ```

### What are the rules a shader has to follow?

- **Every parameter takes one `float4`**, in the order the `.meta` lists them. A `Color` is in `.xyz`, a `Scalar` in `.x`, and a `Bool` is the integer 0 or 1 in `.x` (declare that slot as `uint4`). Declaring two parameters in one `float4` reads the wrong values.
- **Parameters are matched by name.** A material value whose name the shader does not list is ignored. A listed parameter the material does not set reads as zero.
- **Resources sit in four fixed groups:** group 0 holds engine values, group 1 the camera, group 2 the parameters (at binding 0), and group 3 the textures, at the bindings the `.meta` gives.
- **Keep `engine_parameters` and `camera_parameters` on** when you pair with the default vertex stage `shaders/common_shaders/default_vertex.wgsl`, as every shipped lit shader does.
- **Texture types:** `Color`, `Normal`, `Equirect`, `Cubemap`, or `Depth` for a depth buffer, which only a pass can supply.

### Which pass draws my shader?

That depends on the pipeline, because a pass chooses which materials it draws.

- **Simple or built-in pipeline:** your material just draws. These pipelines draw a material whose shader no pass names through that material's own shader.
- **PBR pipeline (the default):** the opaque pass draws only materials that use the PBR shader. Add a pass for your shader that writes the same picture, `hdr`, so your meshes still get bloom and tone mapping:

    ```rust
    use pill_rendering::{PassTarget, PipelinePass, RenderPass, RenderingPipeline};

    // `unlit_shader` is the handle `world.load_asset::<Shader>` returned in step 3.
    let unlit_pass = assets.add(
        RenderPass::new("my_project.unlit")
            .with_shader(unlit_shader)
            .with_target(PassTarget::Offscreen("hdr".to_owned())),
    );
    let pipeline = assets
        .handle_by_name::<RenderingPipeline>("pill.pbr.pipeline")
        .ok_or("the PBR pipeline is not installed")?;
    // Right after the opaque pass, which is the pipeline's first entry.
    assets
        .get_mut(pipeline)
        .ok_or("the PBR pipeline is gone")?
        .passes
        .insert(1, PipelinePass::new(unlit_pass));
    ```

### How are shaders compiled?

Pill compiles HLSL to WGSL, the shader language the GPU library runs, with a tool called `slangc`. Install it and put it on your `PATH`, or point `PILL_SLANGC` at it:

```powershell
$env:PILL_SLANGC = "C:/tools/slang/bin/slangc.exe"
```
```cmd
set PILL_SLANGC=C:/tools/slang/bin/slangc.exe
```
```bash
export PILL_SLANGC="C:/tools/slang/bin/slangc.exe"
```

- The development host compiles your project's shaders when it starts. The result, `<name>_fragment.wgsl`, sits beside the source.
- While the host runs, saving a `.hlsl` file compiles it again, and the new version draws a moment later without rebuilding any module. `PILL__HOST__ASSETS_HOT_RELOADING=0` turns this off.
- A shader that does not compile is reported in the log, and the previous version keeps drawing.
- A shipping bundle compiles your shaders before it packs `res`.
- Put shared code in a folder named `include` anywhere under `res`. Every `include` folder is on every shader's include path.

**Can my shader use the engine's own shader code?** Yes. The loaded modules' `include` folders are on your shader's include path too, after your own, so `#include "pbr_surface.hlsl"` reaches the PBR surface functions the renderer ships - `PbrSurface`, `shade_pbr_surface` - and you can shade the same surface the default shader does.

> **Example:** your fragment stage includes `pbr_surface.hlsl`, fills a `PbrSurface` and returns `shade_pbr_surface(surface)`. Editing that header in your own tree changes what your shader compiles to; the module's copy is only reached when your tree has no file of that name, because a project header wins a shared name.

## How do I draw debug lines and labels?

Use the `DebugDraw` resource from any system. A line or label you add is drawn on top of the picture for one update, unless you give it a lifetime.

```rust
// Draws a red line from each entity straight up, one unit long.
#[system]
fn show_up_vectors(
    mut debug_draw: ResMut<DebugDraw>,
    mut query: Query<&TransformComponent>,
) {
    let Some(mut debug_draw) = debug_draw.get_mut() else {
        return;
    };
    for transform in query.iter_mut() {
        let [x, y, z] = transform.translation;
        debug_draw.line([x, y, z], [x, y + 1.0, z], DebugStyle::colored([1.0, 0.0, 0.0, 1.0]));
    }
}
```

- `DebugDraw` also draws boxes (`aabb`), circles, spheres, arrows and text labels (`label_world`, `label_screen`).
- `DebugStyle` sets the colour, whether meshes in front hide the line (`depth_test`, on by default) and how long it stays (`lifetime`).
- Debug drawing is always on in the development host. In a shipping or web build it starts as `engine.debug_draw` in `project_settings.yaml` says (off when absent), and `set_enabled` switches it while the project runs.

## Why can't I see my object?

Check these, in order:

| What you see                                 | Likely cause                                                                                           |
| -------------------------------------------- | ------------------------------------------------------------------------------------------------------ |
| nothing at all                               | no entity has an enabled `CameraComponent`                                                             |
| the object is missing                        | its mesh or material handle no longer points at a loaded asset, so the entity is skipped               |
| the object is missing                        | its material does not use the PBR shader, and the pipeline has no pass for that shader                 |
| the object is missing                        | the material loaded before its shader, so it fell back to the built-in shader                          |
| the object is missing                        | it is behind the camera, closer than `near` or further than `far`                                      |
| you see through parts of it                  | you are looking at the back of its triangles, which are not drawn                                      |
| it is black                                  | the scene has no light, or its lights have no `intensity` (an `AmbientLightComponent` starts at `0.0`) |
| the side facing away from the light is black | the scene has a directional light but no ambient light                                                 |
| it glows white                               | it is a new material: set `pbr_emissive` to black                                                      |
| its texture is white                         | the material loaded before the texture                                                                 |

The log helps too. Rendering writes under the `engine::rendering` target, and `[render] frame draws` reports how many passes drew something each time that number changes. For more detail, raise the level in `project_settings.yaml`:

```yaml
host:
  logging:
    targets:
      engine::rendering: debug
```

## Where is this in the code?

| What                                                                          | Where                                                                     |
| ----------------------------------------------------------------------------- | ------------------------------------------------------------------------- |
| `CameraComponent`                                                             | `pill_renderer_api`, `components/camera.rs`                               |
| `MeshRendererComponent`, `DirectionalLightComponent`, `AmbientLightComponent` | `pill_rendering`, `components/`                                           |
| `Mesh`, `Texture`, `Shader`, `Material`                                       | `pill_rendering`, `assets/`                                               |
| `RenderPass`, `RenderingPipeline`                                             | `pill_rendering`, `assets/render_pass.rs`, `assets/rendering_pipeline.rs` |
| `RenderingManager`                                                            | `pill_rendering`, `rendering_manager.rs`                                  |
| The PBR, simple and sky pipelines                                             | `pill_rendering_shaders`, `pipelines/`                                    |
| The default material file                                                     | `pill_rendering`, `res/materials/pill.pbr.material`                       |
| The shipped shaders                                                           | `pill_rendering_shaders`, `res/shaders/`                                  |
| The `rendering` system                                                        | `pill_renderer` (the GPU module), `frame.rs`                              |
| `DebugDraw`, `DebugFrame`, the styles                                         | `pill_renderer_api`, `debug_draw.rs`                                      |
| The component gizmos                                                          | `pill_renderer_api`, `gizmos.rs`                                          |
| A project with mesh and material files                                        | `examples/cube/cube_rust`                                                 |
| A project that builds its material in code                                    | `examples/cube_no_editor/cube_no_editor_rust`                             |
| A project with textures and emissive glow                                     | `examples/pills/pills_rust`                                               |

## Where to read next

- [Assets](../concepts/assets.md): handles, guids and `.meta` files.
- [Systems](../concepts/systems.md): the phases, and where `rendering` runs among them.
- [Profiling](../advanced/profiling.md): measuring how long rendering takes.
- [Rendering overview](../../engine_guide/rendering/rendering_overview.md): the renderers from the inside, for engine developers.
- [Render passes](../../engine_guide/rendering/render_passes.md): the reference for passes, chains and their files.
