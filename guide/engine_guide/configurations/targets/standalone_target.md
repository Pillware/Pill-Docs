# Desktop builds

## Summary

A **desktop build** is a shipping-mode build for the computer you build on. It turns a project into one executable that holds the engine, the project, its extensions, its settings and its assets, so the program runs without the development host, without cargo and without the project's folder.

`pill.py build <project>` makes one. The executable runs headless unless the build passes `--features rendering`.

This page covers what a desktop build produces and what it changes compared to a development run. The executable's main loop is described in [`pill_standalone`](../../levels/frontends/pill_standalone.md), and the steps every shipping-mode build shares are in [Build configurations inside the engine](../build_configurations.md#how-does-shipping-mode-build-a-project).

## At a glance

| Property               | Desktop build                                                                          |
| ---------------------- | -------------------------------------------------------------------------------------- |
| Command                | `pill.py build <project>`, the same as `--build-target standalone`                     |
| Frontend               | `pill_standalone`, with the `shipping` feature, plus `rendering` for a window          |
| Runs on                | the operating system and processor of the machine that built it                        |
| Cargo profile  | `release`; `--rust-profile` picks `release-fast` or `release-with-debug`               |
| Output                 | `<project>/build/<date>/`: the executable, `licenses/`, and a C# project's files       |
| Assets                 | one asset pack inside the executable                                                   |
| Settings               | resolved when the build runs, and carried inside the executable                        |
| Renderer               | the one the project enables, linked only with `--features rendering`                   |
| C# projects            | supported, with or without NativeAOT                                                   |
| Hot reload             | no                                                                                     |

```text
 the project folder                      pill.py build
 ──────────────────                      ─────────────
 project_settings.yaml ─► baked settings ──┐
 the project's code ─────────────────────┼─► build/pill_shipping_bundle ─► pill_standalone (shipping)
 the modules it enables ─────────────────┤                                         │
 res/ and each module's res/ ─► asset pack ┘                                         ▼
                                               <project>/build/<date>/MyProject.exe, licenses/
```

## Why is a shipped program built differently from a development run?

Because a shipped program has none of the things a development run relies on. There is no source tree on the player's machine, no cargo to build modules, and nothing to reload.

A development run builds each module as a DLL, loads it into the development host, and reads the project's folder while it runs. A desktop build does all of that work ahead of time and links the result into one executable:

| What the program needs   | In a development run                                      | In a desktop build                                  |
| ------------------------ | --------------------------------------------------------- | --------------------------------------------------- |
| the project's code       | a DLL the host builds and loads                           | linked into the executable                          |
| the extensions           | one DLL per module                                        | linked into the executable                          |
| the engine core          | two shared DLLs, `pill_core` and `pill_engine_core`       | linked into the executable                          |
| the settings             | read from `project_settings.yaml` at startup and on save  | resolved by the build and carried as JSON           |
| the assets               | read from `res/` and watched for changes                  | one asset pack inside the executable                |
| the renderer             | chosen and loaded by the host                             | linked by the build, or left out                    |

Linking everything together also lets the optimizer work across crate boundaries (`lto = "fat"`), which a set of separate DLLs cannot do. [Why are there two modes?](../build_configurations.md#why-are-there-two-modes) explains why the two ways of building cannot be mixed in one build.

## What does a desktop build produce?

A folder of files you can copy to another computer. By default the folder is `<project>/build/<dd-mm-yyyy_hh-mm>/`, one per build. `PILL_ARTIFACTS_DIR` names a fixed folder instead.

| File                                        | What it is                                                                                     |
| ------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| `<build_binary_name>.exe`                   | the program: `pill_standalone` renamed to the project's `build_binary_name`; no extension on Linux |
| `licenses/`                                 | the third-party license notices of everything compiled in, and those of Rust's standard library |
| the C# project's assemblies and the runtime | only for a C# project; see [What does a C# project add?](#what-does-a-c-project-add)          |

The executable needs no Rust or C runtime library beside it. The Rust standard library is linked into it, so the `std-<hash>.dll` a development executable needs is not copied; `pill_standalone`'s build script stages that DLL for development builds only. On Windows with the MSVC toolchain the C runtime is linked in as well, so the program starts on a machine without Microsoft's Visual C++ Redistributable.

The build removes the files a program never loads: debug symbols (`.pdb`) and linker side products (`.exp`, `.lib`). The debug symbols are still in cargo's own output folder, `<project>/build/build_meta/pill_build_data/<profile>/`.

When the build succeeds, it prints a report: the project's name, version and author, the platform, the Cargo profile, the features, the toolchain, the Git commit, and every copied file with its size and SHA-256 checksum.

## Which steps does a desktop build run?

Seven steps, all run by `devops/core/build.py`. Each one exists because something a development run does at startup has to happen before cargo runs instead.

1. **Ask the settings resolver what the build is.** `standalone` names no board, so the build has no target triple, and cargo builds for the machine it runs on. No capability check runs, because there is no render profile to check against.
2. **Bake the settings.** The resolver resolves the project's settings for the build target and writes them to `build/build_meta/resolved_settings.json`. Any problem with a value stops the build here.
3. **Generate the shipping bundle.** `generate_shipping_bundle.py` writes `build/pill_shipping_bundle/`, a crate that lists the project and every enabled extension as ordinary dependencies, with the baked settings inside. Its build script packs the project's `res/` and every module's `res/` into one asset pack.
4. **Build the C# side**, only for a C# project, with `dotnet build` or `dotnet publish`.
5. **Build the executable.** `cargo build --package pill_standalone --no-default-features --features shipping`, in the `release` profile, with cargo's output folder moved under the project. `RUSTFLAGS` is replaced, which drops the workspace's `-C prefer-dynamic`: it is empty, or `-C target-feature=+crt-static` on Windows with the MSVC toolchain, which links the C runtime into the executable.
6. **Copy the output.** The executable is renamed and copied, the files no program loads are removed, and `cargo-about` writes the license notices.
7. **Print the report.**

[Which cargo commands run underneath?](../build_configurations.md#a-desktop-shipping-build) lists the exact commands, with the folder each one runs in and its environment.

## Why does a window need `--features rendering`?

Because a desktop build does not work out the window from the module list. `pill.py run` adds the window itself when the project enables a renderer, but `pill.py build` adds it only when the command line asks for it.

The one flag changes three things in a desktop build:

- **`pill_standalone` compiles its windowed loop**, built on `winit`, instead of the headless one.
- **The bundle links the project's renderer.** Without the flag, the bundle links no renderer at all. It still links the rendering data crate the project enables, so the project's rendering components and assets exist in both cases.
- **The project's own `rendering` feature is turned on**, when the project declares one.

> **Example:** `examples/cube/cube_rust` enables `pill_rendering` and `pill_renderer`.
>
> - `pill.py build examples/cube/cube_rust` makes an executable that runs the project's systems and logs, but opens no window. `pill_renderer` is not in it.
> - `pill.py build examples/cube/cube_rust --features rendering` makes an executable that opens a window and draws the cube with the GPU renderer.

```powershell
python devops/tools/pill.py build examples/cube/cube_rust                        # headless
python devops/tools/pill.py build examples/cube/cube_rust --features rendering   # windowed
```
```cmd
REM headless
python devops/tools/pill.py build examples/cube/cube_rust
REM windowed
python devops/tools/pill.py build examples/cube/cube_rust --features rendering
```
```bash
python devops/tools/pill.py build examples/cube/cube_rust                        # headless
python devops/tools/pill.py build examples/cube/cube_rust --features rendering   # windowed
```

## Which renderer does a desktop build draw with?

The project's renderer, picked by the same rules as in a development run: `host.renderer`, or else the one enabled module that names a rendering data crate. [How does Pill pick the renderer?](../../rendering/renderers_split.md#how-does-pill-pick-the-renderer) has the rules.

Most projects draw with the **GPU renderer**. A project that enables the **software renderer** draws with it on the desktop too, as a preview of a board: the renderer draws at the display's size, and the frame is stretched over the window. On the desktop the display is 240x240 unless `PILL_DISPLAY_WIDTH` and `PILL_DISPLAY_HEIGHT` say otherwise (see [How large is the display?](../../rendering/software_renderer.md#how-large-is-the-display)).

The preview only shows on Windows. The stretch calls Windows' GDI directly rather than through a crate, and no other platform has an implementation yet. On Linux and macOS the software renderer still draws every frame, but the window stays blank.

## How does a build target change a desktop build?

A desktop build reads the `standalone` part of `build_target_overrides:`. The `general` overlay applies to every desktop build. A named target, such as `standalone.low_gravity`, applies only when the command line names it.

> **Example:** a project keeps a low-gravity version for a demo.
>
> ```yaml
> build_target_overrides:
>   standalone:
>     targets:
>       low_gravity:
>         modules:
>           pill_physics:
>             physics:
>               gravity_y: -1.6
> ```
>
> `pill.py build <project> --build-target standalone.low_gravity` makes an executable that starts with `gravity_y` at `-1.6`. `pill.py build <project>` makes one with the project's own value.

An overlay changes what the baked settings carry: module settings and the `host`, `engine` and `editor` settings. Some things it cannot change:

- **The board.** A `device:` block under `standalone` is refused when the file is read.
- **The module list, the renderer's build options, `host.logging`, `engine.debug_draw`, `engine.frame_breakdown` and `engine.startup_scene`.** The bundle generator reads these from the main part of `project_settings.yaml`. An overlay that sets one of them is baked, but has no effect. [Which values does a shipped build take from somewhere else?](../project_settings.md#which-values-does-a-shipped-build-take-from-somewhere-else) lists them.

A development run never applies an overlay. The development host reads `build_target_overrides:` and logs each build target, but runs with the base settings. A value that only an overlay sets therefore appears only in the built executable.

## What does a C# project add?

A C# project ships with its compiled C# code beside the executable, in one of two forms:

| Option         | What is copied beside the executable                                           | What the player's machine needs |
| -------------- | ------------------------------------------------------------------------------ | ------------------------------- |
| default        | the project's assembly, `csharp_runtime.dll` and its `runtimeconfig.json`      | .NET 10 installed               |
| `--csharp-aot` | one native library with the project's code and a trimmed .NET runtime inside   | nothing extra                   |

The default form uses the CoreCLR backend (`CSharpBackend::coreclr`), built with `dotnet build -c Release`. `--csharp-aot` uses the NativeAOT backend (`CSharpBackend::native_aot`), built with `dotnet publish -p:EnablePillAot=true`.

The executable looks for each C# file beside itself first (`shipped_or_baked` in `pill_csharp_bridge/src/backend.rs`), and falls back to the build output in the source tree that the bundle names. So the copied folder runs on another machine, and an executable started straight from cargo's output folder still finds its files.

The C# code is built in `Release` unless `--csharp-profile debug` asks for `Debug`. [How does shipping mode build a project?](../build_configurations.md#how-does-shipping-mode-build-a-project) shows the `dotnet` commands for both forms.

## What does the executable do when it starts?

The same as a development run, except that the player drives the project instead of the development host. `pill_standalone` is compiled with exactly one mode, and in shipping mode its `FrameDriver` is the player's `Runtime` (headless) or `RenderingRuntime` (windowed).

At startup the executable:

1. sets up logging, with a file as well as the console when `ECS_LOG_DIR` names a folder
2. asks the bundle for the project: a `StaticProject` value that names the project, its extensions and their entry points
3. mounts the asset pack, before any module starts
4. registers and starts every extension, then the project, whose startup scene loads between its registration and its `init`
5. applies the baked settings, now that every module has declared its settings
6. starts the main loop

[Starting a statically linked project](../../levels/hosting/hosting_advanced.md) describes steps 2 to 5, and [`pill_standalone`](../../levels/frontends/pill_standalone.md) describes the main loop.

## Exceptions and limitations

- **No cross-compiling.** A desktop build targets the machine it runs on. To ship for Linux, build on Linux. `pill.py` refuses cargo's `--target`.
- **Everything is fixed at build time.** The program reads no settings file and no `PILL__` variable, and it reads its assets only from the pack inside it. To change a value or an asset, build again.
- **The program is headless without `--features rendering`**, even when the project enables a renderer.
- **The software renderer's preview is blank outside Windows**, as described in [Which renderer does a desktop build draw with?](#which-renderer-does-a-desktop-build-draw-with).
- **One shipping-mode build at a time.** The bundle is always generated at `build/pill_shipping_bundle/`, and the baked settings are always written to `build/build_meta/`, at the repository root. Two builds running at once overwrite each other's files.
- **The generated bundle stays behind.** After a build, `build/pill_shipping_bundle/` holds that project's generated crate and shows as modified in `git status`. `python devops/tools/generate_shipping_bundle.py --restore-stub` puts the committed stub back.
- **`--analyze-size` reads Windows executables only.** It looks for the `.exe` and reads its PE sections, so on Linux and macOS it reports that there is nothing to analyze. Its per-crate and per-function breakdown needs `cargo-bloat` (`cargo install cargo-bloat`).

## Where is this in the code?

| What                                                              | Where                                                    |
| ----------------------------------------------------------------- | -------------------------------------------------------- |
| The `build` command and the flags it accepts                      | `devops/core/cli.py`                                     |
| The desktop build: its steps, the copied files and the report     | `devops/core/build.py`                                   |
| The shipping bundle and its asset pack                            | `devops/tools/generate_shipping_bundle.py`               |
| The license notices                                               | `devops/tools/generate_third_party_licenses.py`          |
| The frontend's modes and features                                 | `modules/frontends/pill_standalone/Cargo.toml`           |
| The one file that picks what drives the loop                      | `modules/frontends/pill_standalone/src/posture.rs`       |
| The `std` DLL copy a development build stages                     | `modules/frontends/build_support/stage_std_dylib.rs`     |
| The Cargo profiles                                        | `modules/Cargo.toml`                                     |
| The software renderer's desktop preview                           | `modules/hosting/pill_player/src/frame_blit.rs`          |
| How a shipped program starts                                      | `modules/hosting/pill_player/src/static_project.rs`      |

## Where to read next

- [`pill_standalone`](../../levels/frontends/pill_standalone.md): the executable's main loop, headless and windowed.
- [Build configurations inside the engine](../build_configurations.md): the build axes, every command underneath, and the combinations that are refused.
- [Project settings inside the engine](../project_settings.md#how-does-a-shipped-build-get-its-values): how the settings are baked and applied.
- [Browser builds](web_target.md) and [Embedded builds](embedded_target.md): the other two places a project ships to.
