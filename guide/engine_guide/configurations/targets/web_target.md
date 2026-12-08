# Web builds

## Summary

A **web build** compiles a Rust project to WebAssembly and puts it on a web page, where it draws into a canvas with WebGPU. It is built like a shipping-mode build: the project, its extensions and the renderer are linked into one module, with the settings inside it and the assets in a pack beside it.

There are two commands. `pill.py build <project> --build-target web` makes the optimized page you hand over. `pill.py run <project> --web` makes an unoptimized page that builds faster, for working on the project. Both write a folder you serve over HTTP.

This page covers how to build and open the page, how it is built, and what it contains. What the module does once the browser runs it is in [How does `pill_web` work?](frontends.md#how-does-pill-web-work).

## At a glance

|                               | `pill.py build --build-target web`                    | `pill.py run --web`                           |
| ----------------------------- | ----------------------------------------------------- | --------------------------------------------- |
| What it is for                | the page you publish                                  | trying the project in a browser while working |
| Output folder                 | `<project>/build/<date>/`, or `PILL_ARTIFACTS_DIR`    | `<project>/build/web/`                        |
| Optimized                     | yes, for size, then `wasm-opt` unless `--no-wasm-opt` | no, with debug information                    |
| Settings it carries           | the `web` overlay, or the named `web.<name>` one      | the base settings only                        |
| `project_settings.local.yaml` | only with `--local_project_settings`                  | never                                         |
| The web editor                | refused                                               | with `--editor`                               |

```text
 <output folder>/
 ├── index.html            the page: a canvas, and a script that starts the module
 ├── pkg/
 │   ├── pill_web_app.js        the JavaScript that loads the module
 │   └── pill_web_app_bg.wasm   the project, its extensions, the renderer and the engine
 ├── assets.pillpack       the project's and every module's res/, fetched at startup
 └── licenses/             the third-party license notices of the module
```

## How do I build and open the page?

Build the page, serve its folder over HTTP, and open it in a browser that has WebGPU. Opening `index.html` straight from the disk does not work: a browser does not load module scripts from `file://`.

::: tip Before the first web build on a machine
Install the `wasm32-unknown-unknown` target (`rustup target add wasm32-unknown-unknown`) and `wasm-pack` (`cargo install wasm-pack`). On its first run, `wasm-pack` downloads the `wasm-bindgen` tool that matches the crate's version, and `wasm-opt` for an optimized build.
:::

```powershell
python devops/tools/pill.py run examples/cube/cube_rust --web
python -m http.server 8000 -d examples/cube/cube_rust/build/web   # then open http://localhost:8000/
```
```cmd
python devops/tools/pill.py run examples/cube/cube_rust --web
REM then open http://localhost:8000/
python -m http.server 8000 -d examples/cube/cube_rust/build/web
```
```bash
python devops/tools/pill.py run examples/cube/cube_rust --web
python -m http.server 8000 -d examples/cube/cube_rust/build/web   # then open http://localhost:8000/
```

For the page you publish, `pill.py build <project> --build-target web` writes a dated folder instead, and prints the command that serves it.

The page checks for WebGPU before it loads the module. Without it, the page says that the browser does not provide WebGPU, instead of failing inside the module. WebGPU is available in Chrome and Edge 113 and later, Safari 18 and later, and Firefox 141 and later. When the module fails to start, the page says so and the browser's console has the details.

## Why is a web build made outside the engine workspace?

Because the engine workspace is set up for development builds, and a web build cannot use those settings.

Every build inside `modules/` gets `-C prefer-dynamic` from `modules/.cargo/config.toml`, so modules share the engine core as DLLs. A browser loads one WebAssembly module and has no DLLs to share. So the web build compiles a generated crate, `build/pill_web_app`, which declares a `[workspace]` of its own and is built from its own folder. Cargo then never reads the engine workspace's configuration.

::: details How does the generated crate start the module, and keep the same dependency versions?
The generated crate is also the module's entry point. `pill_web` is a library, and a browser needs a `cdylib` with a function it calls once the module is loaded. The generated crate is that `cdylib`: its `#[wasm_bindgen(start)]` function hands the bundle's project to `pill_web::run`, with the id of the page's canvas, `pill-canvas`.

A separate workspace would normally pick its own dependency versions. To prevent that, the build copies the engine workspace's `Cargo.lock` into the generated crate before every build, so the web build compiles the same versions as the native one.
:::

## Which steps does a web build run?

`devops/core/web.py` runs these steps, for both commands:

1. **Bake the settings.** The settings resolver resolves the project's settings and writes them to `build/build_meta/resolved_settings.json`. `build` resolves them for its build target; `run --web` resolves only the base settings, as a development run would.
2. **Generate the bundle and the app crate.** `generate_shipping_bundle.py --web` writes `build/pill_shipping_bundle/` and `build/pill_web_app/`. `--web` always links the project's renderer, as if the build had asked for `--features rendering`, and it tells the bundle to pack the assets beside the crate instead of inside it.
3. **Copy `modules/Cargo.lock`** into the app crate.
4. **Build the module** with `wasm-pack`, from `build/pill_web_app/`. `wasm-pack` runs `cargo build` for `wasm32-unknown-unknown`, then `wasm-bindgen`, which writes the JavaScript that loads the module, then `wasm-opt` for an optimized build. `RUSTFLAGS` and `RUSTC_WRAPPER` are cleared, and cargo's output goes to `build/build_meta/web_target/`.
5. **Copy the page.** `devops/tools/web/index.html`, or `editor.html` renamed to `index.html` for the web editor.
6. **Copy the asset pack** beside the page, when the project or one of its modules has assets.
7. **Write the license notices** of every crate compiled into the module.
8. **Print the module's size, the pack's size, and the command that serves the folder.**

[A web build](../build_configurations.md#a-web-build) in the build configurations page shows the exact `wasm-pack` command and its environment.

## Why are the assets beside the page instead of inside the module?

Because a browser downloads the whole module before it runs any of it. A standalone build packs the assets into the executable, and the operating system reads only the parts it needs. A browser has no such option: every byte inside the module delays the first update.

So a web build packs the project's `res/` and every module's `res/` into `assets.pillpack`, which the page fetches separately. The bundle names the file in `StaticProject::asset_pack_url`, and `pill_web` downloads and mounts it before the project starts. A project and modules with no assets get no pack, and the page fetches nothing.

::: details How is the pack downloaded, and how is that tested?
The pack is one file with its index at the front, so `pill_web` downloads it whole before it reads anything from it. The download runs on the browser's event loop, so the page keeps painting while it waits. When the bundle names no pack, `pill_web` starts the project at once.

`devops/tests/test_web_smoke.py` builds a project that has a `res/` folder, and fails unless the page downloaded and mounted the pack. That is how the suite shows that a web build keeps the assets out of the module.
:::

## How is the module kept small?

In three ways, all because the download size decides how long someone waits before the project starts:

- **The release profile is set for size.** The generated crate's own `[profile.release]` sets `opt-level = "z"`, `lto = "fat"` and `codegen-units = 1`. The engine workspace's profiles do not reach a separate workspace, so the crate states its own.
- **`wasm-opt` shrinks the result again**, with `-Oz`, and removes the debug information and the producer section. `--no-wasm-opt` skips it, which makes the build faster and the module larger.
- **A size gate in CI.** The `web-size` job builds `examples/headless/headless_rust` for the web and fails when its module is larger than 941 KB (855.3 KB measured on 2 December 2026, plus 10%). That project enables no modules and no renderer, so the gate measures the engine, the player and `pill_web` around a very small project.

To see what a module is made of, run `devops/tools/wasm_size_report.py`. It prints the module's size and its gzip size, its sections, the code each crate contributes, the asset pack and the largest functions. The per-crate breakdown needs `twiggy` (`cargo install twiggy`).

```powershell
python devops/tools/wasm_size_report.py --build examples/cube/cube_rust                  # build, then report
python devops/tools/wasm_size_report.py --max-size-kb 2500 examples/cube/cube_rust       # fail above 2500 KB
```
```cmd
REM build, then report
python devops/tools/wasm_size_report.py --build examples/cube/cube_rust
REM fail above 2500 KB
python devops/tools/wasm_size_report.py --max-size-kb 2500 examples/cube/cube_rust
```
```bash
python devops/tools/wasm_size_report.py --build examples/cube/cube_rust                  # build, then report
python devops/tools/wasm_size_report.py --max-size-kb 2500 examples/cube/cube_rust       # fail above 2500 KB
```

`--build` runs `pill.py build --build-target web` with `PILL_ARTIFACTS_DIR` set to the project's `build/web/`, because the report reads the module from there.

## Which renderer does a page draw with?

The project's renderer, picked by the same rules as everywhere else. In practice it is the **GPU renderer**, which draws through the browser's WebGPU.

A project that enables the **software renderer** draws with it in the page too. The renderer draws each update into its own pixel buffer, and `pill_web` puts the finished picture, the **display frame**, on the canvas through a 2D context, stretched without smoothing, the way the player does in a `pill_standalone` window on Windows. The log says `[web] showing the renderer's frames on the canvas` once, when the first display frame is shown. The page still checks for WebGPU before it loads the module, so it needs a browser with WebGPU even though this renderer does not use it.

A project that enables **no renderer** builds without an error but shows nothing. The page stops when it attaches the renderer, with "this build links no renderer", and no update ever runs: `pill_web` only starts the project's updates once a renderer is attached.

## How does the web editor build differ?

`pill.py run <project> --web --editor` builds the web editor instead of the project's page. The generated app crate then links `pill_web_editor` instead of `pill_web`, together with the editor modules tagged for the egui editor. The page is `editor.html`, which stacks two canvases: the scene on `pill-canvas`, and the editor's interface on a transparent `pill-editor-ui` canvas above it.

The web editor is a development tool, so `pill.py build --editor` is refused for every build target. [How does the web editor differ?](../../editor/editor_ui.md#how-does-the-web-editor-differ) describes what changes inside the editor.

## How do the settings reach the page?

The same way they reach the executable of a standalone build: the build resolves them, and the bundle carries the result inside the module. The page reads no settings file. [How does a shipped build get its values?](../project_settings.md#how-does-a-shipped-build-get-its-values) describes the baking.

What differs between the two commands is which settings are resolved:

- `pill.py build --build-target web` reads the `web` part of `build_target_overrides:`: the `general` overlay, and the named target when the command names one, such as `web.mobile`.
- `pill.py run --web` reads only the base settings, the same ones a development run uses. It never reads `project_settings.local.yaml`, and it refuses `--local_project_settings`, as it refuses `--headless`.

A `device:` block under `web` is refused when the file is read, because a web build has no board.

## Exceptions and limitations

### What does a web build not support?

- **Rust projects only.** The C# side of Pill is a native .NET runtime, and a web build links Rust only. `pill.py` refuses a C# project for `web`.
- **No hot reload.** To see a code change, build again and reload the page.
- **WebGPU is required.** There is no WebGL fallback: the GPU renderer compiles wgpu's `webgpu` backend and not its `webgl` one, and the page refuses to start without WebGPU, even for the software renderer, which does not use it.
- **No gamepads.** `pill_web` forwards the page's keyboard and mouse input only, and plays no gamepad vibration; see [How is input shared between frontends?](frontends.md#how-is-input-shared-between-frontends).

### What should I watch for when building?

- **One web build at a time.** The bundle, the app crate and cargo's output folder (`build/build_meta/web_target/`) are shared by every project in the repository. Two builds running at once overwrite each other's files.
- **The size report reads `build/web/`.** A module built into a dated folder has to be passed with `--wasm <path>`.

## Where is this in the code?

| What                                                              | Where                                                         |
| ----------------------------------------------------------------- | ------------------------------------------------------------- |
| The `run --web` and `build --build-target web` commands           | `devops/core/cli.py`                                          |
| The web build: its steps and its output                           | `devops/core/web.py`                                          |
| The bundle, the app crate, its Cargo profile and `wasm-opt` flags | `devops/tools/generate_shipping_bundle.py`                    |
| The page and the web editor's page                                | `devops/tools/web/index.html`, `devops/tools/web/editor.html` |
| The web frontend and the asset pack download                      | `modules/frontends/pill_web/src/lib.rs`                       |
| How the software renderer's display frames reach the canvas       | `modules/frontends/pill_web/src/canvas_presenter.rs`          |
| The web editor frontend                                           | `modules/editor/pill_web_editor/`                             |
| The size report                                                   | `devops/tools/wasm_size_report.py`                            |
| The CI size gate                                                  | `.github/workflows/ci.yml`, job `web-size`                    |
| The web test suite                                                | `devops/tests/test_web_smoke.py`                              |

## Where to read next

- [Frontends](frontends.md#how-does-pill-web-work): how the module starts in the page, and how each update reaches the project.
- [Build configurations inside the engine](../build_configurations.md#a-web-build): the exact commands a web build runs.
- [Standalone builds](standalone_target.md) and [Embedded builds](embedded_target.md): the other two places a project ships to.
