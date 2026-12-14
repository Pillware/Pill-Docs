# Render passes

## Summary

A renderer draws an update by running a **pass chain**: an ordered list of **passes**, where each pass is one drawing step. The project picks the chain by selecting a **`RenderingPipeline`** asset, and each entry in that pipeline names a **`RenderPass`** asset: what to draw, where to write, and how the draw is set up.

This page is the reference for those two assets. It explains the three kinds of pass, how a pass names the picture an earlier pass wrote, how a pass gets its values, and which passes a renderer refuses. Two pages continue from here: [How each update is drawn](frame_drawing.md#how-is-the-pass-chain-resolved) follows the chain through the render frame, and [The GPU renderer](renderer.md#how-is-the-pass-chain-turned-into-gpu-objects) turns it into GPU objects.

## At a glance

```text
 RenderingManager (a resource)
        │ set_pipeline selects one
        ▼
 RenderingPipeline ── a .pipeline file: one entry per pass, each with a switch
        │ each entry names one
        ▼
 RenderPass ── a .render_pass file: kind, target, inputs, shader, parameters, textures
        │
        ▼
 ResolvedPass ── plain data in the render frame, in the order the chain runs
```

The three kinds of pass:

| Kind         | What it draws                                                                                                                          |
| ------------ | -------------------------------------------------------------------------------------------------------------------------------------- |
| `Geometry`   | the scene's meshes, one instanced batch for each shader, material and mesh                                                             |
| `Fullscreen` | one fullscreen triangle, which is the shape a post-processing step takes                                                               |
| `Sky`        | one fullscreen triangle at the far plane, tested against the depth the geometry passes wrote, so it shows only where no mesh was drawn |

## Why is the chain an asset?

Because everything else in the frame is one. A pass has a shader, a target and settings; a chain has an order. Both are data a project can author, switch off and reload, and neither needs the renderer to be rebuilt.

It also keeps the renderer and the project apart. The renderer owns how a pass is drawn - pipeline state, target formats, depth, culling of a geometry pass - and the project owns which passes run and in what order. A project that ships a `.render_pass` file never names a GPU type, and a renderer that swaps its internals still runs the same chain.

## How is a chain put together?

A `RenderingPipeline` holds a list of entries, each one a pass plus a switch (`PipelinePass`). Entries run in the order the pipeline lists them, then sort by each pass's `order`, which a stable sort applies without disturbing the passes that share a value.

- **The `RenderingManager` resource selects the pipeline.** `set_pipeline` selects one, `clear` goes back to the built-in chain, and `set_append_pipeline` adds passes after the selected chain without replacing it.
- **An entry's switch is per pipeline.** Two pipelines can name one pass and switch it off in only one of them.
- **A pass has a switch of its own** (`RenderPass.enabled`), which hides it from every pipeline that names it.
- **A chain built in code runs every pass it adds.** Only a `.pipeline` file writes the per-entry switch.

When the project selects nothing, the chain is the **built-in chain**: one geometry pass that names no shader and writes the surface. The GPU renderer installs the PBR pipeline when it registers, so a project that selects nothing runs the PBR chain there instead - [The GPU renderer](renderer.md#what-is-the-default-pbr-chain) prints it pass by pass.

## Where does a pass draw?

Two fields say it: `settings.target` is where the pass writes, and `settings.extra_targets` holds any further pictures the same draw writes.

| Target             | Means                                                                                            |
| ------------------ | ------------------------------------------------------------------------------------------------ |
| `Surface`          | the window, canvas or display's image. No pass can sample it, so only the last pass may write it |
| `Offscreen("hdr")` | a named colour target that later passes of the same chain can read                               |

**Offscreen targets belong to the chain, not to one pass.** A pass names one by writing to it; the first pass that names it decides its size, and any later pass reads it by name.

- **They are half-float** (`Rgba16Float`), because a lit picture holds values above 1.0 and an 8-bit target would clip them before the tonemap pass could bring them back.
- **`target_scale` divides their size.** A `target_scale` of `2` draws at half the surface on each axis, which is a quarter of the pixels: the cheap way to run an expensive, blurry step.
- **Only a `Fullscreen` pass may be scaled.** Every attachment of a draw must have one size, and a geometry or sky pass pairs its colour target with the surface's depth buffer, so a scaled pass of either kind is refused instead of drawn at the wrong size.
- **A geometry pass can write several pictures at once** through `extra_targets`, in the order the shader's `SV_TARGET1`, `SV_TARGET2` and so on name them. That is how a pass leaves a normal buffer for a later pass to read.

**The surface belongs to the last pass.** A chain whose surface pass is not the single last pass is reported once, because everything written to the surface earlier is overwritten.

::: details What happens to a chain file written before the sky pass existed?
It is migrated once, at project load. A project's chain that already draws the PBR opaque pass but holds no sky pass gets one added, so a scene that showed a sky keeps showing one. The added pass is itself the marker, so the migration never runs twice on the same file.
:::

## How does a pass name a picture an earlier pass wrote?

Through `inputs`: a map from the shader's texture slot to the name of a target an earlier pass wrote. The reserved name `depth` means the surface's depth buffer instead of a colour target.

```rust
let composite = assets.add(
    RenderPass::new("my_project.composite")
        .with_kind(PassKind::Fullscreen)
        .with_shader(composite_shader)
        .with_input("hdr", "hdr")
        .with_input("bloom", "bloom")
        .with_target(PassTarget::Surface),
);
```

- **A target name no earlier pass writes stops the pass from being drawn.** The log names both the pass and the target, rather than drawing a flat picture.
- **`inputs` beats `textures`.** A slot named in both takes the input, because the picture an earlier pass produced is usually what the pass wants; `textures` is for a picture from the asset store that no pass wrote.
- **Every texture slot the shader declares needs a source.** A colour slot that neither map fills gets the renderer's default texture for its type; a depth slot has no default, so the pass has to name one.

## How does a pass get its shader and values?

A pass carries the same three things a material does: a shader, its parameters, and its textures.

- **The shader decides the layout.** Parameters pack into 16-byte slots in the order the shader declares them, and textures bind at the slots their `.hlsl.meta` names. A pass that names no shader is legal only for `Geometry`, where each instance draws through its own material's pipeline.
- **An unset slot packs as zero.** The pass is still drawn and the report says which slot was left unset, so a forgotten value shows up as a wrong picture rather than a silent default.
- **A geometry pass that names a shader draws only that shader's instances.** Each run still binds its own material's parameters and textures, and the pass's pipeline decides the target formats, depth writing and culling. Instances whose shader no pass names can end up drawn by nothing: [Which instances does a geometry pass draw?](renderer.md#which-instances-does-a-geometry-pass-draw) explains when.
- **A matched post-processing material replaces the parameters.** A fullscreen pass whose shader matches a material in the scene's profile binds that material's parameters instead of its own, and keeps its own texture group.

`MaterialParameter` is the value type for one slot: `Scalar(f32)`, `Bool(bool)` or `Color([f32; 3])`.

## What does each setting change?

| Setting         | Default    | What it controls                                                                         |
| --------------- | ---------- | ---------------------------------------------------------------------------------------- |
| `kind`          | `Geometry` | what the pass draws: meshes, one fullscreen triangle, or the sky                         |
| `target`        | `Surface`  | the picture the pass writes                                                              |
| `extra_targets` | empty      | further pictures the same draw writes, in `SV_TARGET1` order                             |
| `target_scale`  | `1`        | how much smaller than the surface the pass's targets are; fullscreen passes only         |
| `blend`         | `false`    | whether the output blends over what the target already holds instead of replacing it     |
| `depth_write`   | `true`     | whether the pass writes depth; a translucent pass reads depth without writing it         |
| `cull`          | `Back`     | which faces are dropped: `Back`, `Front`, or `None`                                      |
| `order`         | `0`        | where the pass sorts inside the chain; a stable sort keeps the pipeline's order on a tie |
| `enabled`       | `true`     | whether the pass runs at all                                                             |

## How is a pass written as a file?

A `.render_pass` file is a standalone asset: the shared header (`format_version`, `asset_type`, `guid`) and the body under `asset`. The settings block is flat, so its fields sit beside `shader`, `parameters`, `textures` and `inputs`. This is the whole file Pill writes for a fullscreen pass that samples the depth buffer:

```yaml
asset:
  blend: true
  cull: Back
  depth_write: false
  enabled: true
  extra_targets: []
  inputs:
    depth: depth
  kind: Fullscreen
  order: 0
  parameters:
    tint:
      Color: [0.9, 0.2, 0.6]
  shader:
    guid: 4b0f8e2c6d1a4977b3c58a0f92d7e641
  target: Surface
  target_scale: 1
  textures: {}
asset_type: pill_rendering::RenderPass
format_version: 1
guid: 9d47a1c05e2b48f6a03c71b8de5628f4
```

A `.pipeline` file lists entries the same way, each with its own switch:

```yaml
format_version: 1
asset_type: pill_rendering::RenderingPipeline
guid: 0f5e2c7a9b1d34c8a6e40b52d7c19f83
asset:
  passes:
  - guid: 934c3ab57068b9afe5adc2c69beac3c8
    enabled: true
```

- **A reference is a guid.** Both the short form (`guid: 934c3ab5...`) and the map form with a `path` hint load, the same rule scenes follow; [How are asset references saved in scenes?](../concepts/assets.md#how-are-asset-references-saved-in-scenes) explains why a guid is the identity.
- **`enabled` defaults to on.** Leaving it out runs the pass, so a chain writes a switch only to turn one off.
- **The key order is not a rule.** Pill sorts the keys when it writes a file; a person may write them in any order.
- **An older file still loads.** A file whose `asset_type` still names the crate's former name loads as the same type, because the type declares its former names.
- **No chain ships in the engine's own `res`.** The built-in chain, the PBR pipeline and its passes are built in code by `pill_rendering_shaders::pipelines`. Files to copy are in the projects: `examples/cube/cube_rust/res/ht.render_pass`, and `devops/tests/projects/native/res/` holds a pipeline and two passes.

## How is a pass built in code?

`RenderPass::new(name)` builds a geometry pass that writes the surface with no shader of its own, and each builder sets one field:

```rust
let tonemap = assets.add(
    RenderPass::new("my_project.tonemap")
        .with_kind(PassKind::Fullscreen)
        .with_shader(tonemap_shader)
        .with_input("source", "hdr")
        .with_target(PassTarget::Offscreen("ldr".to_owned()))
        .with_parameter("contrast", MaterialParameter::Scalar(1.6))
        .with_cull(CullMode::None)
        .with_order(5),
);
```

The user guide builds a whole chain this way and hands it to the `RenderingManager`; [How do I build a chain of my own passes?](../../user_guide/rendering/rendering.md#how-do-i-build-a-chain-of-my-own-passes) walks through a two-pass chain.

## Why is a pass not drawn?

A pass that cannot work is skipped, and the log names it once with `pass not drawn; the chain runs without it`. Each reason has one author rule behind it:

| The pass is refused because                                | Write instead                                                                  |
| ---------------------------------------------------------- | ------------------------------------------------------------------------------ |
| it is a geometry or sky pass with a `target_scale` above 1 | a fullscreen pass for the scaled step, and a fullsize pass for meshes          |
| it is a geometry pass with no shader that writes offscreen | a shader, or `Surface` as its target                                           |
| it is a fullscreen pass with no shader                     | a shader; only a geometry pass may draw through materials                      |
| it reads a target no earlier pass declared                 | name the target exactly as the writing pass does, and place the writer earlier |
| its shader is not loaded, or did not build                 | fix the `.hlsl` or its `.meta`; the shader log says which                      |

A pass that is switched off is not refused: it is skipped before any of this, and nothing is reported.

## Exceptions and limitations

- **Only one pass writes the surface, and it must be last.** Earlier surface writes are overwritten, so a chain that does otherwise is reported once.
- **The surface cannot be sampled.** A pass cannot read what another pass wrote straight to the window; hand the picture through an offscreen target instead.
- **An empty chain clears the picture and draws nothing.** A pipeline whose every pass is switched off still clears the surface, because a window image that nobody cleared holds whatever the memory did.
- **The software renderer runs the chain too, but can draw less of it.** It skips a fullscreen pass whose shader has no generated code, so the post-processing passes do not run there yet; [The software renderer](software_renderer.md#can-it-run-a-pass-chain) lists what each kind of pass does.

## Where is this in the code?

| What                                                                         | Where                                                                       |
| ---------------------------------------------------------------------------- | --------------------------------------------------------------------------- |
| `RenderPass`, its file document and builder                                  | `pill_rendering_core/modules/runtime/data/src/assets/render_pass.rs`        |
| `RenderingPipeline`, `PipelinePass` and its file document                    | `pill_rendering_core/modules/runtime/data/src/assets/rendering_pipeline.rs` |
| `RenderingManager`: `set_pipeline`, `clear`, the append pipeline             | `pill_rendering_core/modules/runtime/data/src/rendering_manager.rs`         |
| `PassKind`, `PassTarget`, `PassSettings`, `MaterialParameter`, `DEPTH_INPUT` | `pill_renderer_api/src/frame.rs`                                            |
| Resolving a pipeline into `ResolvedPass` values                              | `pill_rendering_core/modules/runtime/core/src/frame.rs` (`update_frame`)    |
| `GpuChain`: building and refusing pass objects                               | `pill_renderer/modules/runtime/src/chain.rs`                                |
| The built-in chain, the PBR pipeline and its passes                          | `pill_rendering_core/modules/runtime/shaders/src/pipelines/`                |

## Where to read next

- [How each update is drawn](frame_drawing.md) - the render frame, and when the chain is resolved again.
- [The GPU renderer](renderer.md#how-is-the-pass-chain-turned-into-gpu-objects) - the pass chain as GPU objects, bind groups, and what each pass receives.
- [Surfaces and overlays](surfaces_and_overlays.md#how-does-an-owner-add-a-pass-without-replacing-the-chain) - adding a pass after a chain someone else selected.
- [Rendering resources](rendering_resources.md) - the components and assets rendering is made of.
