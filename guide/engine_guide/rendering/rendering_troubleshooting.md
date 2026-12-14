# Troubleshooting rendering

## Summary

Most rendering problems are explained by one log line. This page starts from what you see on screen, names the most likely cause, shows the line that confirms it, and gives the fix.

The renderer logs under `engine::rendering`. For per-shader and per-material detail, set `engine::rendering: debug` under `host.logging.targets` in `project_settings.yaml`.

## At a glance

| What you see                                                                                      | Most likely cause                                                     |
| ------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------- |
| [an object is black](#why-is-my-object-black)                                                     | the scene has no light                                                |
| [a mesh is missing](#why-is-my-mesh-not-drawn)                                                    | its material does not use the PBR shader, under the default PBR chain |
| [no shadows](#why-does-nothing-cast-a-shadow)                                                     | the build has no ray tracing, or the run is not on Vulkan             |
| [no sky](#why-is-there-no-sky)                                                                    | the sky material's shader is not the one the chain's sky pass names   |
| [a shader edit does not show](#why-did-my-shader-edit-not-show-up)                                | the cook failed, and the previous shader keeps drawing                |
| [a pass has no effect](#why-does-a-pass-not-run)                                                  | the renderer refused it, and the rest of the chain ran without it     |
| [post-processing values change nothing](#why-do-my-post-processing-values-change-nothing)         | the profile's material does not match a running pass                  |
| [some lights do nothing](#why-do-some-lights-do-nothing)                                          | only four directional lights reach the shaders                        |
| [the UI is missing](#why-is-my-ui-missing)                                                        | the project never installed the UI, or installed it only once         |
| [the frame rate is capped](#why-is-the-frame-rate-capped)                                         | surfaces present with vsync by default                                |
| [a second window stays empty](#why-does-a-second-window-stay-empty)                               | it has no camera binding of its own                                   |
| [the picture froze after an edit](#why-did-the-picture-freeze-after-an-edit)                      | the renderer could not be rebuilt against new data                    |
| [an embedded device build stops](#why-does-an-embedded-device-build-stop-at-the-capability-check) | the capability check refused something                                |

## Why is my object black?

**Most likely, the scene has no light.** A surface is lit only by the scene's `DirectionalLightComponent`s and `AmbientLightComponent`s, plus its sky. With none of them, every lit surface draws black.

- **How to tell:** no entity carries a light component, and the scene has no `SkyComponent`, or the log says `the scene's sky is not drawn: ...`.
- **Fix:** add an ambient light for a base level of light and a directional light for shape.

If only one side of the object is black, check the light's direction. A directional light shines along its entity's forward axis, `-Z` turned by the entity's rotation, so a light rotated the wrong way lights the side you cannot see.

## Why is my mesh not drawn?

**Most likely, its material does not use the PBR shader, and the project runs the default PBR chain.** That chain's geometry pass draws only the PBR shader's instances. It writes the `hdr` target rather than the window, so no pass picks up instances with any other shader, and they draw nothing.

- **How to tell:** the material names another shader, such as the `lambert` built-in or a project shader. A material whose shader is not loaded logs `material ... names a shader that is not loaded; drawing with the default shader`, and the default shader is not the PBR shader either.
- **Fix:** give the mesh a PBR material, or add a geometry pass for your shader that also writes `hdr`. The user guide shows how in [Which pass draws my shader?](../../user_guide/rendering/rendering.md#which-pass-draws-my-shader).

Two other causes are rarer. The mesh never uploaded, so the instance is left out. Or no camera draws the window, and the first-frame line says `camera=false`.

## Why does nothing cast a shadow?

**Shadows exist only with ray tracing.** There are no shadow maps.

- **How to tell:** the startup line `ray tracing` carries `state="off"` and a `reason`: `feature not compiled`, `not the Vulkan backend`, or `adapter without the ray tracing extensions`.
- **Fix:** set `modules.pill_renderer.build.ray_tracing: true`, and keep the `RayTracedShadows` resource on (it is on by default). If the reason is the backend, unset `WGPU_BACKEND` or set it to `vulkan`. wgpu tries Vulkan first when the driver offers it, so this mostly happens when the variable names another backend, or on macOS. `examples/cube/cube_rt_rust` has ray tracing switched on, and its `1` and `2` keys toggle the traced shadows and reflections.

Only the first directional light casts a traced shadow. Setting `casts_shadows: false` on that light does not remove it, because the traced mask always follows the first light.

## Why is there no sky?

The log says why, once, in a line that starts `the scene's sky is not drawn:`.

| The line ends with                       | Fix                                                                  |
| ---------------------------------------- | -------------------------------------------------------------------- |
| `the pipeline holds no sky pass`         | add a sky pass to the selected pipeline, or go back to the PBR chain |
| `its sky pass is switched off`           | switch the sky pass on in the pipeline                               |
| `its shader differs from the sky pass's` | use a sky material on the shader the sky pass names                  |
| `the sky material does not resolve`      | point the `SkyComponent` at a material that is loaded                |
| `the sky material binds no panorama`     | set the material's `sky` texture                                     |

A sky that is not drawn also gives no light, no fog colour and nothing for traced reflections. The software renderer never draws a sky: it shows the background colour instead.

## Why did my shader edit not show up?

**Most likely, the cook failed, and the previous shader keeps drawing.** Look at the log right after you save.

| What the log shows                                                    | Why                                                                 | Fix                                      |
| --------------------------------------------------------------------- | ------------------------------------------------------------------- | ---------------------------------------- |
| `shader cook failed; keeping the previous shaders: ...`               | `slangc` rejected the source                                        | fix the error it names, and save again   |
| nothing, and startup never logged `watching shader sources for edits` | asset hot reloading is off (`PILL__HOST__ASSETS_HOT_RELOADING=0`)   | turn it back on and restart the host     |
| the renderer reloads instead of the shader                            | the file is a ray tracing stage, embedded in the renderer as SPIR-V | nothing: that is how those stages update |

On the software renderer, the built-in shaders run as Rust generated from their WGSL, so an edited built-in keeps drawing the old code. Turn on the `interpreter` build option to see edits live (see [What does the interpreter add?](software_renderer.md#what-does-the-interpreter-add)).

## Why does a pass not run?

**The renderer refused it, and the rest of the chain ran without it.** The log line `pass not drawn; the chain runs without it` names the pass and the reason, once.

The usual reasons are a pass that reads a target no earlier pass declared, a shader that is not loaded or did not build, a fullscreen pass with no shader, and a geometry or sky pass with a `target_scale` above 1. [How is the pass chain turned into GPU objects?](renderer.md#how-is-the-pass-chain-turned-into-gpu-objects) lists every case.

On the software renderer, a fullscreen pass whose shader has no generated code logs `pass runs no shader the processor has generated; skipped`. That is why post-processing does not run there.

## Why do my post-processing values change nothing?

**Most likely, the profile's material does not match a running pass.** A post-processing material reaches the pass whose shader is its own, and no other.

- **How to tell:** the chain log names the material each pass draws with, for example `pill.pbr.pass.tonemap(1)/pill.pbr.material.tonemap`. A material whose shader is not loaded logs `post-processing material ... names a shader that is not loaded; nothing draws with it`.
- **Fix:** start from the shipped material for that pass (`materials/pill.pbr.material.*`) and change its values.

When several entities carry a `PostProcessingComponent`, the one with the lowest entity id wins, and the log says `the scene declares more than one post-processing profile`. The software renderer runs no post-processing at all.

## Why do some lights do nothing?

**Only the first four directional lights reach the shaders.** The log says `the scene declares more directional lights than the light block holds; the extra lights are ignored`. Ambient lights have no such limit: they are added into one colour. There are no point or spot lights yet.

## Why is my UI missing?

**Most likely, the project never installed the UI, or installed it from an entry point that runs only once.** The log line `producer=none` means no UI reached the render frame; `producer=game` means it did.

- **Fix:** call `pill_project_ui::install` from the entry point that runs on every load, and draw from a system that calls `GameUi::run`. If the UI disappears only after a hot reload, the install is in `init` while the project also declares a `register` function. [How do I draw UI in my project?](user_interface.md#how-do-i-draw-ui-in-my-project) shows both cases.

## Why is the frame rate capped?

**Surfaces present with vsync by default.** Set `engine.present_mode: immediate` (or `low_latency`) in `project_settings.yaml`, or `PILL__ENGINE__PRESENT_MODE=immediate` for one run. The log line `present mode chosen` shows the mode each surface got. A mode the driver does not offer falls back to vsync, with a warning.

## Why does a second window stay empty?

**It has no camera binding of its own.** Only the primary surface falls back to the world's cameras. Any other surface draws only through its binding in `SurfaceCameras`, and one with no binding, or bound to a camera that is not enabled, is left out. See [How is a camera bound to a surface?](surfaces_and_overlays.md#how-is-a-camera-bound-to-a-surface).

## Why did the picture freeze after an edit?

**A component's layout changed, and the renderer could not be rebuilt against it.** The log says `rendering paused: the renderer is not built against the current data layout; ...`. The window keeps its last picture rather than reading components as the wrong type. Fix the renderer build error the log shows, and the next build that loads logs `rendering resumed`.

A window that stays blank from the start means the renderer's first load failed. The scene itself is fine, and the next renderer build that loads draws it.

## Why does an embedded device build stop at the capability check?

**The project uses something the device's software renderer config cannot draw, and no allowed fallback covers it.** The check's report names each refused material, pass and texture.

- **Fix:** change the asset, or let the build target accept the fallback in `accept_fallbacks`. A build target with `on_unsupported: refuse` stops at anything that does not draw exactly as written, so switch it to `degrade` when an approximation is acceptable.

[What does the capability check do?](software_renderer.md#what-does-the-capability-check-do) lists every fallback and which ones are allowed by default.
