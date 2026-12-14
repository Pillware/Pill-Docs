# Optional rendering providers

## Summary

Advanced rendering features arrive faster than a renderer can absorb them: ray tracing, DLSS, neural rendering, and whatever comes next. The GPU renderer therefore keeps a **core** that draws the update on every target, and treats each advanced feature as an optional **rendering provider** that plugs into that core.

A provider never edits the core. It supplies or reads **roles**: named pieces of shading information, such as how much of a light reaches a pixel. When no provider supplies a role, the core reads a stand-in value and draws correctly without the feature. A build can also leave a provider out entirely, so its code, its vendor libraries and its shaders never enter the executable.

Only ray tracing exists today as an optional feature. This page describes the design the renderer is moving to and uses the present tense for it; [What exists today?](#what-exists-today) separates the parts already in the code from the parts still to build.

## At a glance

```text
          the core renderer                          optional providers
 ┌────────────────────────────────┐        ┌───────────────────────────────┐
 │ the chain and its passes       │        │ ray tracing  ·  DLSS  ·  …    │
 │ the overlay, the UI, picking   │        │                               │
 └───────────────┬────────────────┘        └───────────────┬───────────────┘
                 │             both sides meet at the       │
                 └──────────────►   role table   ◄──────────┘
                    one provider, or a stand-in, per role
```

| Part                     | What it is                                                                                                                 | Status                                                                             |
| ------------------------ | -------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| **role**                 | A named piece of shading information with a stand-in value, such as how much light reaches a pixel.                        | two exist: the shadow mask and the reflection colour                               |
| **provider declaration** | What a provider needs and provides, known before the graphics device is created.                                           | built: a provider states its name, backend, device features, roles and granularity |
| **provider**             | The part that lives as long as the device: structures, pipelines, per-mesh state.                                          | ray tracing has this shape                                                         |
| **per-view part**        | The provider's part for one view: a camera, an editor viewport or a shadow map. It holds that view's screen-sized results. | ray tracing has this shape, for the camera views                                   |
| **provider host**        | Registers the providers, orders them, gates them and reports them.                                                         | built: the four gates, one report and one log line per provider                    |
| **toggle**               | Whether a provider runs this update, carried as plain data in the render frame.                                            | built: one toggle set in the render frame, keyed by role                           |

## What exists today?

One provider, ray tracing, and most of the framework around it. Ray tracing has not been moved into that framework yet.

| Piece                           | Today                                                                                                                                                                                                                              |
| ------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| the `ray_tracing` cargo feature | **built**: it adds the `ash` crate and embeds six SPIR-V ray tracing stages. With the build option off, none of that code is compiled                                                                                              |
| the role vocabulary             | **built**: all eight roles below are named in the contract's `Role`, each with its stand-in                                                                                                                                        |
| roles a shader reads            | **built for two**: the camera bind group holds `shadow_mask` (one value per pixel) and `reflection_colour` (four values per pixel), each beside a constant block with an `enabled` flag, and a stand-in when the pass does not run |
| the device decision             | **built**: `decide` answers `On` or `Off(reason)` every time a device is created, so a device that comes back as another GPU is judged again, and logs one line                                                                    |
| declarations and the host       | **built**: the host asks the four gates in order (compile, project, device, update) and logs one line per provider naming the gate that said no                                                                                    |
| toggles in the render frame     | **built**: one set, `provider_toggles`, keyed by role name instead of a boolean per feature                                                                                                                                        |
| the software renderer's gate    | **built**: the **capability check** compares what a project draws with a **software renderer config**, then degrades or refuses each requirement                                                                                   |
| ray tracing as a provider crate | **not yet**: it still lives inside `pill_renderer`, its shadow and reflection fields still sit on the surface, and its passes still record through the raw Vulkan path                                                             |
| the other six roles             | **not yet**: named, but no binding and no provider                                                                                                                                                                                 |

## Why not let each feature edit the renderer?

Because every feature that edits the core makes the next feature harder.

Each optional feature needs the same six things: a cargo feature, a device decision, device features, a place in the update, per-view buffers, and a way for shaders to read the result. Written by hand, each one adds its own fields to the core's surface, its own bindings to the camera layout, and its own flag to the render frame. After a few features the core is a list of special cases, and every new feature has to fit around all the earlier ones.

The design keeps one meeting point for all of them. A feature describes itself, the host resolves it, and the core only ever asks the role table for a value.

## What is a role?

A role is one piece of information a shading step needs, named after the **value** and not after the technology that produces it.

That naming rule is what makes a role swappable. `ShadowVisibility` can be filled by ray tracing, by shadow maps, or by nothing. `UpscaledColour` can be filled by TAA, by DLSS, or by drawing at full size. A role named `RayTracedShadows` could only ever have one provider.

Three rules decide whether something is a role or a core contract:

- **Nothing must be a valid answer.** The core has to draw correctly when no provider supplies the role.
- **At least two plausible providers must exist.** Otherwise the information belongs to the core.
- **It carries shading information, not policy.** Ray counts, quality levels and vendor settings belong to a provider's own settings.

Depth, normals, motion vectors, instance transforms, the light block and the camera are core contracts. Providers read them; they never provide them.

The contract names eight roles. Only the first two have a provider today.

| Role                 | What the core does with it                                  | Value when no provider supplies it          | Example providers                                                             |
| -------------------- | ----------------------------------------------------------- | ------------------------------------------- | ----------------------------------------------------------------------------- |
| `ShadowVisibility`   | multiplies each shadowed light                              | 1.0, fully lit                              | ray-traced shadows, shadow maps, contact shadows                              |
| `ReflectionColour`   | adds colour to smooth, metallic pixels                      | black, so the surface keeps its own shading | ray-traced reflections, screen-space reflections, reflection probes           |
| `AmbientOcclusion`   | darkens indirect light in creases                           | 1.0                                         | screen-space ambient occlusion, ray-traced occlusion                          |
| `IndirectDiffuse`    | adds bounce light                                           | black                                       | ray-traced global illumination, probes, lightmaps, neural global illumination |
| `IndirectSpecular`   | adds glossy bounce light                                    | black                                       | ray-traced specular, reflection probes                                        |
| `UpscaledColour`     | the picture the post-processing passes read at display size | the chain's own TAA, at native size         | DLSS, FSR, a plain upscale                                                    |
| `LightSelection`     | which lights reach a drawable or a pixel                    | every light in the light block              | CPU clustering, GPU clustering, stochastic many-lights                        |
| `VisibleInstanceSet` | which slots each view draws                                 | everything the queue holds                  | CPU culling, GPU culling, occlusion queries                                   |

The last two are **planning roles**. They answer before the chain is planned instead of writing a value per pixel. They use the same vocabulary because the same question applies to them: can something else answer this, and what happens when nothing does?

::: details How should a role encode its value?
Two encodings matter in practice. A role that can have two providers at once should carry a confidence channel: `reflection_colour` already writes hit confidence in its alpha channel, which lets screen-space reflections fill what they can and a traced pass fill the rest. And a role that a resolution-changing provider produces has to state which resolution it is at.
:::

## What are the parts of a provider?

A provider is three parts, split by lifetime, and a host runs them all. One object cannot hold everything, because structures live as long as the device while the screen-sized buffers belong to one view.

| Part              | Lives                                      | What it does                                                                                                                                     |
| ----------------- | ------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| the declaration   | from before the graphics device is created | states the provider's name, its backend, the device features it needs, the roles it provides and reads, and the granularity it can reach         |
| the provider      | as long as the device                      | builds structures from the update's geometry, hears when a mesh changes or the asset store is replaced, and hands out one view provider per view |
| the view provider | as long as one view                        | holds that view's screen-sized results, records its work, and reports which roles it filled                                                      |
| the host          | as long as the renderer                    | the only thing the core iterates: resolves the gates, orders the providers, calls them at each stage, and reports what each one decided          |

The declaration comes first because the device must be created with the features the providers need.

A **view** is anything that renders the scene from one viewpoint: a camera, an editor viewport, or a shadow map. A camera view's role values describe screen pixels. A shadow map's describe the light's own depth image. Providers are created per view, so a provider that draws the scene from a light uses the same part as one that works from the camera.

## What happens in one update?

The stages are fixed, and every provider uses the same ones. That is what keeps the core free of feature names.

| Stage                | When it runs                                                | What a provider may do                                                          |
| -------------------- | ----------------------------------------------------------- | ------------------------------------------------------------------------------- |
| **decide**           | every time a device is created                              | answer `On` or `Off(reason)` for that device                                    |
| **build**            | after the instances are uploaded, before planning           | build structures over this update's geometry                                    |
| **plan**             | before the chain is planned                                 | choose a render scale, declare extra outputs, publish roles as chain targets    |
| **before the chain** | before the chain records                                    | fill the roles the chain's earlier passes read, such as shadows and reflections |
| **inside the chain** | between the transparent bins and the post-processing passes | denoise or upscale, and publish the result as a target the later passes read    |
| **end of update**    | after the submission                                        | update history, report what it drew                                             |

The chain keeps the last word on the picture. Its final post pass writes the surface, as it does today. A provider that runs inside the chain hands its result forward as a target; it never takes the picture over.

One camera view records in this order:

```text
acquire image → build → plan → before the chain
   → chain passes ( … → a provider's pass → … ) → appended passes → overlay and UI
```

> **Example:** an update with ray tracing off and a project chain that draws the scene.
>
> 1. The host resolves `ShadowVisibility` to its stand-in, one value of 1.0, and `ReflectionColour` to one black pixel.
> 2. The chain records its geometry pass. The PBR shader reads both roles and finds `enabled` at 0.
> 3. The shadow term becomes 1.0 and the reflection adds nothing, so the light is unshadowed and the surface keeps its own colour.
>
> The same update with ray tracing on binds two screen-sized buffers instead. The shader does not change.

## How does a provider get turned on, and off?

Four gates answer four different questions, and the first gate that answers "no" is the reason given in the log.

| Gate        | Question                              | Where it is set                                                                                  |
| ----------- | ------------------------------------- | ------------------------------------------------------------------------------------------------ |
| **compile** | Is the provider's code in this build? | the provider's cargo feature, turned on by a **build option**                                    |
| **project** | Did this project ask for it?          | `modules.pill_renderer.build.<option>: true` in `project_settings.yaml`                          |
| **device**  | Can this machine run it?              | the backend and the adapter's features; for an embedded device, its **software renderer config** |
| **update**  | Does the project want it now?         | a resource the project sets, carried into the render frame as plain data                         |

Keeping the four apart is what makes "explicitly disabled" mean something. A build with the cargo feature off contains none of the provider's code, so it cannot fail in a way the provider caused.

> **Example:** a project turns ray tracing on, and the program then runs on a machine whose adapter does not offer the extensions. The log says `ray tracing | state="off" reason="adapter without the ray tracing extensions"`, and the update draws exactly as it did before. Nothing else changes.

The device gate is answered again after a lost device. The replacement device may come from another GPU, so a provider that ran before the loss can be refused after it, and one that was refused can start running. [What does hot reload do to providers?](#what-does-hot-reload-do-to-providers) covers that path.

The update-level gate is separate on purpose. A project may want to switch shadows off for speed without rebuilding anything, so the switch travels in the render frame instead of being read from the world by the renderer.

## How do providers and the pass chain share the update?

They answer different questions, and keeping them apart stops the two from fighting.

|                     | **Chain targets**                                               | **Roles**                                |
| ------------------- | --------------------------------------------------------------- | ---------------------------------------- |
| Written by          | the project, as pass assets                                     | the renderer's providers                 |
| Named in            | `target`, `extra_targets`, `inputs` of a pass                   | fixed names in the renderer contract     |
| Reached by a shader | through the pass's own bind group                               | through the camera bind group            |
| Rebuilt with        | the chain: its generation, the resource epoch, the surface size | the view it belongs to                   |
| Who changes it      | the project, in the editor                                      | a provider, by being enabled or left out |

Three rules keep the order safe:

- A role filled **before the chain** can be read by any chain pass. Both existing roles work this way: the PBR shader reads them inside the chain's opaque pass.
- A role filled **inside the chain** is read only by the passes that come after it. If an earlier pass reads one, the renderer reports it once instead of letting the pass sample a stale picture.
- Everything that changes the picture runs **before the appended passes**: the chain with any provider pass inside it, then the appended passes, then the overlay and the UI. Editor drawing and the UI therefore stay at native size, on top of whatever produced the picture.

A provider also influences planning in three limited ways. It may ask for a **render scale**, it may declare **extra outputs**, and it may **publish a role as a chain target**.

The third one is how an upscaler works without rewriting anyone's chain. The provider's pass takes the chain's own upscaling step, between the transparent bins and post-processing. Its result becomes an offscreen target, and the passes after it list that target in `inputs`. The chain still owns writing the surface, through its last post pass. The core never learns which implementation filled the role.

::: details What does a render scale need from the engine?
Two things, both easy to miss:

- The chain rebuilds only when the tuple of chain generation, resource epoch, surface width and height changes. A provider's plan contribution has to join that comparison, or a change of render scale would be silently ignored. See `chain.rs`, `GpuChain::ensure`.
- A render scale needs a depth buffer at that scale. Today the depth buffer matches the surface, which is also why a geometry pass cannot scale above 1. Until the surface owns a render-scale depth target, an upscaling provider can only work at native size.
:::

## Can the software renderer use the same providers?

Partly: it shares the **vocabulary and the gate**, not the GPU machinery.

The role names, the requirement names and the report are plain data, so they live where both renderers already meet. The device-feature side is not shared. The GPU renderer translates a provider's needs into wgpu features, while the software renderer compares the same needs with its software renderer config.

| Provider need        | GPU renderer                                                  | Software renderer                                                            |
| -------------------- | ------------------------------------------------------------- | ---------------------------------------------------------------------------- |
| `ray_tracing`        | the `EXPERIMENTAL_RAY_*` device features and a Vulkan adapter | never available                                                              |
| `storage_buffers`    | a device feature                                              | `shader_features.storage_buffers` in the config                              |
| `derivatives`        | always available                                              | `shader_features.derivatives`, false on a chip without a floating-point unit |
| screen-sized buffers | a storage buffer per surface                                  | a slice of RAM, checked against the budget                                   |

Granularity decides which roles an embedded device can take at all. The ESP32-C6's config has no storage buffers and gives the renderer a RAM budget of about 16 KB, so its shaders cannot read a per-pixel role. It can take the per-drawable ones:

| Role                 | On the GPU                     | On an embedded device                                           |
| -------------------- | ------------------------------ | --------------------------------------------------------------- |
| `LightSelection`     | clustered forward              | the per-drawable light list the device design already calls for |
| `VisibleInstanceSet` | CPU or GPU culling             | a bounds test per drawable                                      |
| `ShadowVisibility`   | per pixel, traced or mapped    | per drawable, broadcast across the triangle: coarse, but real   |
| `IndirectDiffuse`    | ray-traced or probes           | a lightmap sampled from flash, or vertex colour                 |
| `UpscaledColour`     | DLSS, FSR; TAA is the fallback | not available                                                   |

A coarse provider filling a fine role is a **degradation**, not a failure. That is the same answer the capability check already gives for a capped shading method, and it should be reported the same way: `ok`, `degraded` or `refused`, with the reason.

## What stops one broken provider from stopping the update?

The same rule the ray tracing path already follows: a provider that fails reports once, and the update draws without it.

A structure that will not build, a device feature that is missing, an adapter that is not the right backend: each one turns the role back into its stand-in. Nothing waits, and no pass is skipped because a role is missing, because a missing role has a neutral value.

Reporting follows the same rule. Each device creation logs its decision once. A failed record is named once per run, not once per update, so a broken provider cannot flood the log.

## What does hot reload do to providers?

Nothing special: a provider keeps only throwaway GPU state, so a reload rebuilds it like everything else.

Providers are created after the device and destroyed before it. The host stores them early in the renderer's state for that reason, and raw objects a provider owns must be destroyed while the device still exists.

A lost device takes the same path without a module swap. The host drops the renderer and builds a new one, the providers are created again, and the gates answer again for the new device.

::: warning A provider must not register components or asset types
Components belong to the **rendering data crate**, whose reload touches the world. A provider's reload must not, so a provider keeps only state it can rebuild from the world and the asset store.
:::

## What does adding a provider take?

1. Add the role names to the renderer contract, if the provider provides a new one. Roles are fixed names, so this is the one step that reaches the contract.
2. Write the provider's crate: the declaration, the provider and its view provider.
3. Register it in the provider host, one line per provider, behind a cargo feature.
4. Declare the build option in the crate's `[package.metadata.pill.settings.build]`, so a project can turn it on.
5. Ask for the device features at startup and refuse cleanly when the adapter lacks them.
6. Keep the stand-in bound when the provider is off, so no shader branches on whether it runs.
7. Check that a build with the feature off still draws, and that the provider's own suite passes.

```powershell
cargo test -p pill_renderer
python devops/tools/pill.py run examples/cube/cube_rust
```
```cmd
cargo test -p pill_renderer
python devops/tools/pill.py run examples/cube/cube_rust
```
```bash
cargo test -p pill_renderer
python devops/tools/pill.py run examples/cube/cube_rust
```

The development run prints one `ray tracing` line at startup. It says whether the path runs, and when it does not, which gate stopped it.

For performance, measure both sides with Pill Lab instead of trusting the theory. A provider that costs more than the feature it adds is not worth its complexity.

## What are the limitations?

- **Only ray tracing exists today.** The role table binds the two roles it fills and the host is built, but a provider still lives inside `pill_renderer` rather than in a crate of its own.
- **Roles live in the renderer contract.** Adding one changes a crate the host links, so a running host picks it up only after a restart.
- **`ShadowVisibility` covers one light.** The PBR shader multiplies the first directional light by the mask. More lights mean more channels, which the role has to state.
- **Upscaling needs data the renderer does not produce yet.** An upscaler reads motion vectors and surface data that a prepass writes. The GPU renderer shades each pixel in one pass today and produces neither, so the role arrives with the prepass, not before it.
- **Raw providers are invisible to wgpu's validation.** When a provider records native commands into a wgpu encoder, wgpu cannot see what it did. The provider must leave barriers and resource states as wgpu expects, and the Vulkan validation provider is the tool that catches a mistake.
- **A provider cannot rearrange the chain.** It can ask for a render scale, extra outputs and one place in the chain's order, and nothing else. Writing its own passes stays the project's job, through its own pass assets.

## Where does each part live?

| What                                                                                                                                        | Where                                                                                                                           |
| ------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| The renderer contract: the render frame, the pass vocabulary, the capabilities                                                              | `modules/rendering/pill_renderer_api/src/`                                                                                      |
| The role names and the provider vocabulary: declarations, gates, decisions, toggles, report                                                 | `modules/rendering/pill_renderer_api/src/providers.rs`                                                                          |
| The role-to-binding table and the filled-or-stand-in rule                                                                                   | `modules/extensions/rendering/pill_rendering_core/modules/runtime/core/src/roles.rs`                                            |
| The scene's sky block and the panorama's texels, as two more camera bindings (`5` and `6`); the sky is not a role, because no game fills it | `modules/extensions/rendering/pill_rendering_core/modules/runtime/core/src/roles.rs`, `.../shaders/src/layouts.rs` (`SkyBlock`) |
| The provider host, its gates and its report                                                                                                 | `modules/extensions/rendering/pill_renderer/modules/runtime/src/providers.rs`                                                   |
| The two existing roles, as camera bindings and stand-ins, and `bind_sky`                                                                    | `modules/extensions/rendering/pill_renderer/modules/runtime/src/resources/renderer_camera.rs`                                   |
| The shaders that read them                                                                                                                  | `modules/extensions/rendering/pill_rendering_core/modules/runtime/shaders/res/shaders/pbr_pipeline/include/pbr_surface.hlsl`    |
| The device decision and the device features it adds                                                                                         | `modules/extensions/rendering/pill_renderer/modules/runtime/src/ray_tracing/mod.rs`, `src/surface.rs`                           |
| The ray tracing provider as it exists today                                                                                                 | `modules/extensions/rendering/pill_renderer/modules/runtime/src/ray_tracing/`                                                   |
| The chain's rebuild comparison and its plan                                                                                                 | `modules/extensions/rendering/pill_renderer/modules/runtime/src/chain.rs`                                                       |
| The order one surface records in                                                                                                            | `modules/extensions/rendering/pill_renderer/modules/runtime/src/renderer.rs` (`State::render`)                                  |
| The build option that turns a provider's cargo feature on                                                                                   | `modules/extensions/rendering/pill_renderer/modules/runtime/Cargo.toml`, `[package.metadata.pill.settings.build]`               |
| The capability check that gates what an embedded device may draw                                                                            | `modules/extensions/rendering/pill_software_renderer/modules/runtime/config/src/lib.rs`, `.../shader_translator/src/check.rs`   |
| The software renderer config a device declares                                                                                              | `modules/frontends/pill_embedded/res/embedded_device_configs/`                                                                  |

## Where to read next

- [The GPU renderer](renderer.md#can-the-gpu-renderer-trace-rays): how ray tracing runs today, and how the chain becomes GPU objects.
- [The software renderer](software_renderer.md#what-does-the-capability-check-do): how a device config and the check agree on what a build may draw.
- [How each update is drawn](frame_drawing.md): what the render frame holds, and the rules every renderer follows when it runs the chain.
- [Why rendering is split into crates and renderers](renderers_split.md): which crate may link a graphics library, and what a reload rebuilds.