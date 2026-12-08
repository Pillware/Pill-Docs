# Build configurations inside the engine

## Summary

A build is either **development** or **shipping**. Development keeps the engine and each module as separate DLLs so hot reload can replace them. Shipping links one program for the desktop, a browser or a microcontroller board.

Three further choices sit inside a build: the **Cargo profile** (optimization and linking), whether anything **draws**, and the **C# profile**. This page explains how the engine implements those choices and how each build is made. For the project-side view, see [Build configurations](../../user_guide/advanced/build_configurations.md).

## Start here

`<project>` is the folder that holds `project_settings.yaml`.

| I want to… | Command |
| --- | --- |
| Run while editing | `pill.py run <project>` |
| Run headless | `pill.py run <project> --headless` |
| Ship to the desktop | `pill.py build <project>` |
| Ship to the browser | `pill.py build <project> --build-target web` |
| Ship to a board | `pill.py build <project> --build-target embedded.<name> --features rendering` |
| See the final cargo command | add `--print-command` (read [the caveat](#which-cargo-commands-run-underneath) first) |

## The vocabulary

| Term | Here it means |
| --- | --- |
| **Cargo profile** | the Rust optimization and linking profile: `debug`, `release`, `release-fast`, and so on |
| **C# profile** | `debug` or `release`, mapped to MSBuild `Debug` or `Release` |
| **Render profile** | what one board's software renderer may draw |

## At a glance

| Choice | Where it is decided | What it changes |
| --- | --- | --- |
| Mode | `pill_standalone` features `development` / `shipping` | whether the development host or the generated shipping bundle provides the project |
| Cargo profile | `cargo --profile` (`pill.py build --rust-profile`) | optimization; the `release` profiles also mean static linking and fat LTO |
| Drawing | the `rendering` feature | whether a renderer draws: on a window on the desktop, on the display on a board |
| C# profile | `--csharp-profile`, or `host.csharp_profile` in development | whether the C# project and runtime are built optimized: `debug` (the development default) or `release` (the shipping default) |

## Why are there two modes?

Hot reload and a fast, self-contained shipped program need opposite linking, so Pill builds them in two different ways.

```text
 development mode                                   shipping mode
 ────────────────                                   ─────────────
 pill_standalone (.exe on Windows)                  pill_standalone, pill_web or pill_embedded
   └─ pill_development_host                           └─ pill_player
        │ spawns cargo / dotnet builds                     └─ pill_shipping_bundle (generated)
        ▼                                                       ├─ the project      ┐
   project DLL, extension DLLs ──┐                              ├─ its extensions   ├─ one image
                                 ▼                              └─ engine core      ┘
   pill_core.dll/.so + pill_engine_core.dll/.so      asset pack inside the image (or beside the page)
   (one shared copy)
```

Hot reload replaces a module while the project keeps running. The world, the asset store, the logger and the Rayon pool must survive that replacement, so they cannot live inside the module that is replaced. Development mode keeps them in the engine core, `pill_core` and `pill_engine_core`, which are built as shared Rust `dylib`s. Every module links the same copy, and the host can unload and load modules around it.

A shipped program has the opposite needs. It should be fast, small and need no build tools. That means compiling everything together and letting the optimizer work across crate boundaries (`lto = "fat"`), which only works when everything is linked into one image.

The two cannot be mixed in one build. `modules/.cargo/config.toml` adds `-C prefer-dynamic` to every build in the workspace so modules link the shared engine core, and on Windows `rustc` refuses `-C prefer-dynamic` together with the `release` profile's `lto = "fat"`. That is why a plain `cargo build --release` fails, and why shipping has its own script.

## How does development mode build a project?

The development host builds the project and its extensions itself, with the same settings it was built with, and loads the results as DLLs.

The frontend comes first. `cargo run --package pill_standalone` uses the default feature `development`, which links `pill_development_host`. It is built with `-C prefer-dynamic`, so it imports the shared engine core (see [Why are there two modes?](#why-are-there-two-modes)).

At startup the host writes a small wrapper crate for each module it has to build. The project gets `projects_generated/host_project_<name>`, and each extension crate gets one under `extensions/<extension>/generated/`. Each wrapper is a `cdylib` that contains the module and exports its entry points. The wrappers are members of the engine workspace, so they share its `Cargo.lock`.

The host then runs one `cargo build` for them (`host_cargo_command`). The command keeps every module compatible with the running host: the same Cargo profile, the same engine features and the same package list. Without that match, the module asks for symbols the loaded engine core does not export, and the load fails. [What does shared linking require?](../levels/hosting/modules_linking_in_pill.md#what-does-shared-linking-require) explains the argument-by-argument detail and the symbol-name reason.

After the build, the host copies each DLL into a private hot-load folder under a unique name and loads the copy. The build output stays free for the next build, which matters on Windows, where a loaded DLL is locked.

A development executable also needs the Rust standard library as a shared library, `std-<hash>`, at load time. The shared build-script code in `modules/frontends/build_support/stage_std_dylib.rs` copies `std-*.dll` beside the executable on every host. Windows finds it because the loader searches the executable's folder; on Linux the `$ORIGIN` run path set in `modules/.cargo/config.toml` finds the same copy.

## How does shipping mode build a project?

The shipping build turns the project's settings into a crate, then builds one statically linked program from it.

`python devops/tools/pill.py build` runs these steps (`devops/core/build.py`):

1. **Replace `RUSTFLAGS`.** This removes the workspace's `-C prefer-dynamic` (see [Why are there two modes?](#why-are-there-two-modes)). Cargo merges config arrays, so the environment variable is the only switch that works; that is why this is a script and not a Cargo alias. A desktop build on Windows with the MSVC toolchain sets it to `-C target-feature=+crt-static`, which links the C runtime into the program too. Every other build sets it empty.
2. **Run the capability check,** when the build has a board. It compares the project with the board's render profile and stops the build if the board cannot draw something the project uses. See [What does the capability check do?](../rendering/renderers_split.md#what-does-the-capability-check-do).
3. **Bake the settings.** `pill_settings baked` resolves the project's settings for the build target and writes them to `build/build_meta/resolved_settings.json`. Any problem in the resolution stops the build. See [How are the values baked?](project_settings.md#how-are-the-values-baked) in the project settings page.
4. **Generate the shipping bundle.** `devops/tools/generate_shipping_bundle.py` reads `project_settings.yaml` and writes `build/pill_shipping_bundle/`. That crate lists the project and every extension under `modules:` as normal dependencies and exposes them through the static registration contract (`StaticProject`, `StaticModule`). Cargo resolves dependencies before any build script runs, so a `build.rs` could not add dependencies from a YAML file; the generator has to run before Cargo.
5. **Pack the assets.** The bundle's `build.rs` packs the project's `res`, plus every linked module's `res`, with `pill_assets::write_asset_pack_with_roots`. The project's file wins when two have the same name. The project's `res/editor/` folder is left out, so the editor's own files never ship; a module's `res` is packed whole. The bundle embeds the pack as `StaticProject::asset_pack`, and the player mounts it in the asset store.
6. **Build.** `cargo build --package pill_standalone --no-default-features --features shipping` in the `release` profile, or the profile given with `--rust-profile`, plus any `--features` the command line passes. The `shipping` feature links `pill_shipping_bundle` and leaves `pill_development_host` out entirely. The build adds no `rendering` feature by itself, so a windowed program needs `--features rendering`.
7. **Copy the output.** Cargo's target folder is redirected to `<project>/build/build_meta/pill_build_data`, and the finished files are copied to `<project>/build/<timestamp>/` with a report of sizes and checksums. `PILL_ARTIFACTS_DIR` names a fixed folder instead.

### Where does a shipping build run?

A shipping build runs in one of three places. All three use the same bundle generator and the same player; they differ in the frontend and in what comes out.

|                                       | Desktop                      | Browser                                  | Board (embedded build)                                      |
| ------------------------------------- | ---------------------------- | ---------------------------------------- | ----------------------------------------------------------- |
| Command                               | `pill.py build`              | `pill.py build --build-target web`       | `pill.py build --build-target embedded.<name>`              |
| Frontend                              | `pill_standalone`            | `pill_web`, inside `build/pill_web_app`  | `pill_embedded`                                             |
| Cargo workspace                       | `modules/`                   | its own, in `build/pill_web_app`         | its own, in `modules/frontends/pill_embedded`               |
| Default Cargo profile                 | `release`                    | optimized; `pill.py run --web` builds unoptimized | `release-embedded`                                 |
| Output                                | an executable                | a `.wasm` module and its page            | an `.elf` image, its bootloader and its partition table    |
| Asset pack                            | inside the executable        | beside the page, downloaded separately   | inside the image                                            |
| C# projects                           | yes                          | no                                       | no                                                          |

A shipped program carries the resolved settings inside its bundle; there is no host to read `project_settings.yaml` at runtime. [How does a shipped build get its values?](project_settings.md#how-does-a-shipped-build-get-its-values) shows how the build resolves them, bakes them and applies them at startup. A few values still come from the base document; [Which values does a shipped build take from somewhere else?](project_settings.md#which-values-does-a-shipped-build-take-from-somewhere-else) lists them.

**C# projects** take extra steps. The generator writes a bundle whose `project_backend()` returns the C# bridge's backend instead of a Rust dependency, and the script builds the managed code before Cargo runs. The two forms - framework-dependent CoreCLR and `--csharp-aot` NativeAOT - and the files each ships are in [What does a C# project add?](targets/standalone_target.md#what-does-a-c-project-add). `--csharp-profile debug` builds the managed code in `Debug` instead of `Release`, and the generator's `--csharp-configuration Debug` points the bundle at `bin/Debug/`.

The generated bundle is one project's build output, not part of the repository. The committed `build/pill_shipping_bundle` is a stub that refuses to compile. `generate_shipping_bundle.py --restore-stub` writes the stub back, and `devops/tests/test_shipping_smoke.py` fails when a generated bundle is committed.

## How does the browser build differ?

The browser build is shipping mode for `wasm32-unknown-unknown`, built outside the engine workspace. `generate_shipping_bundle.py --web` writes an app crate, `build/pill_web_app`, with a `[workspace]` of its own, and `wasm-pack` builds it from its own folder, so the workspace's `-C prefer-dynamic` never applies.

Two things differ from a desktop build besides the frontend. The asset pack sits beside the page instead of inside the module, because a browser downloads the whole module before it runs any of it. And there are two commands: `pill.py build --build-target web` makes an optimized page that carries the `web` overlay, and `pill.py run --web` makes an unoptimized one that carries the base settings, as a development run would.

[Browser builds](targets/web_target.md) describes the steps, the output folder, how the module is kept small, and the limits.

## How does an embedded build differ?

An embedded build is the shipping pipeline aimed at a microcontroller board. It uses the same settings resolver, the same bundle generator and the same player as a desktop build. It builds a different frontend, `pill_embedded`, with the espup `esp` toolchain against the ESP-IDF SDK, and it produces an image to flash instead of an executable.

`pill.py build` makes one when `--build-target` names the `embedded` frontend, usually as `embedded.<name>`, and the build target's `device.board` picks the board. `pill_embedded` is a Cargo workspace of its own, which `modules/` excludes, because its SDK crate cannot be resolved by a host build.

On a board, `--features rendering` turns on two features with that name. The project's own feature builds its drawing code and registers the display. `pill_embedded`'s feature attaches the renderer to that display and hands it every finished picture. Without the flag, the image runs headless and only logs.

[Embedded builds](targets/embedded_target.md) describes the steps, how each one differs from a desktop build, the board folders, what runs on the board, flashing and the size check.

## Which cargo commands run underneath?

`devops/tools/pill.py` is only the command line. `devops/core/cli.py` reads the line, refuses the combinations it does not run, and hands the rest to `devops/core/run.py`, `build.py` or `web.py`. Each of those ends in one cargo command, or one `wasm-pack` command for the browser, after a few steps of its own.

**Placeholders.** `<project>` is the project folder, `<repository>` is the repository root, `<output folder>` is the build's output folder, `<runtime id>` is the build machine's .NET runtime id (for example `win-x64`), and `<drive>:\p` is the embedded build's Cargo target folder (set `PILL_EMBEDDED_TARGET_DIR` to change it).

These blocks are pseudocommands, not shell scripts: environment assignments are shown apart from the command so they read the same in PowerShell, cmd and bash.

| `pill.py` command | Script | The final command runs in |
| --- | --- | --- |
| `run` | `devops/core/run.py` | `modules/` |
| `build` | `devops/core/build.py` | `modules/`, or the web/embedded workspace |
| `settings` | `devops/core/settings_tool.py` | n/a |

`--print-command` prints that final command and stops. It leaves out the folder, the environment variables and every step before it, so a printed `cargo build` line does not make a shipping program by itself. A browser build also prints a wrong `wasm-pack` line. The full sequences are below.

### A development run

`run.py` reads the project's module list to decide one thing: whether the project enables a renderer. With `--local_project_settings`, the local file counts too. Then it runs, from `modules/`:

```text
# from modules/
# environment: PROJECT_PATH=<project>
cargo run -p pill_standalone --features rendering
```

`--headless`, or a project that enables no renderer, drops `--features rendering`. `--editor` names `pill_editor` instead of `pill_standalone`. The rest is the host's own work: it writes the module wrappers and builds them with its own `cargo build`, as [How does development mode build a project?](#how-does-development-mode-build-a-project) describes.

### A desktop shipping build

`build.py` runs these commands in order:

```text
# 1. Bake the settings (from modules/).
cargo run --offline --quiet --manifest-path hosting/pill_settings/Cargo.toml --bin pill_settings -- baked --project <project> --build-target standalone

# 2. Generate the shipping bundle (from the repository root).
python devops/tools/generate_shipping_bundle.py <project> --feature shipping --resolved-settings build/build_meta/resolved_settings.json --build-target standalone

# 3. A C# project only: build the managed code (from the repository root).
#    --csharp-profile debug makes it -c Debug.
dotnet build <project>.csproj -c Release -p:PillEngineRoot=<repository>/modules/ --nologo

# 4. Build the program (from modules/).
#    Environment:
#      RUSTFLAGS="" on every host except Windows with the MSVC toolchain,
#      or "-C target-feature=+crt-static" there.
#      CARGO_TARGET_DIR=<project>/build/build_meta/pill_build_data
cargo build --offline --release --package pill_standalone --no-default-features --features shipping
```

Step 4 needs `RUSTFLAGS` replaced; [Why are there two modes?](#why-are-there-two-modes) explains the conflict. A desktop build names no board, so no capability check runs and the generator is given no resolved plan. After cargo, the build copies the output and writes the license notices with `cargo-about` when it is installed. With `--analyze-size` it then prints the executable's size report: its PE sections, and the per-crate and per-function breakdown of `cargo bloat` when `cargo-bloat` is installed.

With `--csharp-aot`, step 3 becomes:

```text
dotnet publish <project>.csproj -c Release -r <runtime id> -p:EnablePillAot=true -p:PillEngineRoot=<repository>/modules/ --nologo
```

The runtime id is the build machine's, such as `win-x64` or `linux-x64`. `EnablePillAot` is a Pill property, set in `modules/csharp/Pill.CSharp.props`. It turns on `PublishAot`, unsafe code, the `PILL_AOT` define and the generator of the NativeAOT export table.

### An embedded build

An embedded build first asks `pill_settings resolve --json` what the build is: its board, triple and chip, and the target's flash use limit. A target that names no board is refused here. Then it runs the capability check (only a build with a board runs it), bakes the settings and generates the bundle, as a desktop build does. Right before cargo, it writes the board's combined ESP-IDF settings. The capability check is:

```text
cargo run --quiet --manifest-path modules/extensions/rendering/pill_software_renderer/modules/runtime/shader_translator/Cargo.toml --package pill_shader_translator --bin pill_shader_check -- check --project <project> --target embedded.c6 --plan build/build_meta/resolved_plan.json
```

The final command runs from `modules/frontends/pill_embedded/`:

```text
# from modules/frontends/pill_embedded/
# Environment:
#   RUSTFLAGS=""
#   CARGO_TARGET_DIR=<drive>:\p
#   MCU=esp32c6
#   PILL_EMBEDDED_BOARD=esp32_c6_devkitc_1_n8
#   ESP_IDF_SDKCONFIG_DEFAULTS=<target folder>/pill-sdkconfig.defaults
cargo +esp build --offline --profile release-embedded --package pill_embedded --no-default-features --features espidf --target riscv32imac-esp-espidf -Zbuild-std=std,panic_abort
```

The board's `board.yaml` supplies `MCU` and the `--target` triple. `--features rendering` on the `pill.py` line adds `--features rendering` here.

### A browser build

`web.py` bakes the settings and generates the bundle with `--web`, which also writes the web app crate. Then it runs `wasm-pack` from `build/pill_web_app/`:

```text
# from build/pill_web_app/
# Environment:
#   RUSTFLAGS=""
#   RUSTC_WRAPPER=""
#   CARGO_TARGET_DIR=build/build_meta/web_target
wasm-pack build --target web --no-typescript --no-pack --out-dir <output folder>/pkg --release
```

`pill.py run --web` passes `--dev` instead of `--release`, and `--no-wasm-opt` adds `--no-opt`. `wasm-pack` runs `cargo build` for `wasm32-unknown-unknown` itself, then `wasm-bindgen`. `RUSTC_WRAPPER` is cleared because sccache cannot start `web-sys`'s very long command line on Windows.

### How does each flag reach cargo?

| `pill.py` flag                    | What it changes                                                                                        |
| --------------------------------- | ------------------------------------------------------------------------------------------------------ |
| `--build-target <build>`          | which module runs; `embedded.<name>` switches the toolchain, the package, the folder, `--target` and the profile; `web` runs `wasm-pack` |
| `--headless`                      | `run`: drops `--features rendering`                                                                    |
| `--editor`                        | `run`: `-p pill_editor`; `run --web`: the generator's `--editor`, for the web editor page              |
| `--web`                           | `run`: runs `web.py` with `--dev` instead of the host                                                  |
| `--rust-profile <name>`           | `build`: `--profile <name>` replaces `--release` (or `--profile release-embedded`)                     |
| `--csharp-profile <profile>`      | no change to cargo; `run`: `PILL__HOST__CSHARP_PROFILE` for the host; `build`: `dotnet -c Debug` or `-c Release`, and the generator's `--csharp-configuration` |
| `--features <list>`               | `build`: appended as `--features <list>`                                                               |
| `--timings`, `-p`, `--release`    | `build`: passed to cargo unchanged                                                                     |
| `--csharp-aot`                    | no change to cargo; `dotnet publish` instead of `dotnet build`, and the bundle's `native_aot` backend  |
| `--no-wasm-opt`                   | `wasm-pack --no-opt`                                                                                   |
| `--analyze-size`                  | no change to the build; afterwards the executable's PE sections, then `cargo bloat` with the build's own `RUSTFLAGS` |
| `--local_project_settings`        | no change to cargo; `--local` for `pill_settings`, and the local file for the generator                |
| `--print-command`                 | prints the final command instead of running anything                                                   |
| `--target`                        | refused before anything runs                                                                           |

## What is a build target?

A build target is one build a project can make: the board, and the values the renderer draws with on it. It sits under `build_target_overrides:`, grouped by frontend, and the build's own values go inside it.

Build targets are keyed by a name the project chooses, not by the target triple. Two boards can share one triple: the ESP32-S3 with and without PSRAM both build for `xtensa-esp32s3-espidf`. The name is the only stable way to choose between them, and a build is spelled `<frontend>[.<name>]` - `embedded.c6`, or `embedded` for the frontend's shared settings.

The file syntax, the key table and the parse rules are in [How are build targets written?](project_settings.md#how-are-build-targets-written). `--build-target` takes that spelling, never a target triple: the build asks the settings resolver what the build is and passes the triple of its board to cargo, so a build cannot name a triple that disagrees with its board.

The diagram shows which part of the build reads which keys:

```text
 project_settings.yaml   build_target_overrides.embedded.targets.c6
   │
   ├─ device.board ──────────────► pill.py build ───────► the cargo build and the board's ESP-IDF settings
   │
   ├─ the board folder ──────────► board.yaml (triple, chip) and pill_software_renderer.yaml
   │
   ├─ the resolved values ───────► capability check ────► a report; resolved_plan.json
   │
   ├─ the resolved settings ─────► shipping bundle ─────► on the board: the player applies them at start
   │
   └─ the resolved profile ──────► shipping bundle ─────► on the board: the player applies it
```

## How are a board's settings chosen?

A build target's `device.board` names a folder under `modules/frontends/pill_embedded/res/board_configs/`. [How are a board's settings chosen?](targets/embedded_target.md#how-are-a-board-s-settings-chosen) in the embedded builds page lists the four files, the boards, and how to add one.

## What do the render profile and the capability check do?

A **render profile** describes what one board's software renderer may draw. Only the board's file may state a **capability**; a project or a build target may change only the **choices**. The **capability check**, `pill_shader_check`, compares what the project draws with that profile before the bundle is generated, takes the allowed fallbacks with a warning, and stops the build at anything else.

[Why rendering is split into crates and renderers](../rendering/renderers_split.md) owns the rules, the fallbacks, the exit codes and the resolved plan:

- [What is a render profile?](../rendering/renderers_split.md#what-is-a-render-profile): the board folders, their profiles, and capabilities against choices.
- [What does the capability check do?](../rendering/renderers_split.md#what-does-the-capability-check-do): the fallbacks, `on_unsupported`, the exit codes, the resolved plan, and how to run the check on its own.
- [How does the software renderer use the render profile?](../rendering/renderers_split.md#how-does-the-software-renderer-use-the-render-profile): the shading tier, the texture budget and `double_buffering` on the board.

## What does Pill refuse?

Each impossible combination is refused at the earliest point that can see it, so it fails at build time instead of at load time.

| Combination                                                         | Refused by                                                        | How                                                                 |
| ------------------------------------------------------------------- | ----------------------------------------------------------------- | ------------------------------------------------------------------- |
| neither `development` nor `shipping`                                | `pill_standalone/src/main.rs`                                     | `compile_error!`                                                    |
| both `development` and `shipping`                                   | `pill_standalone/src/main.rs`                                     | `compile_error!`                                                    |
| `development` in a `release`-lineage profile                        | `pill_standalone/build.rs`                                        | `panic!` when Cargo's `PROFILE` is not `debug`                      |
| `cargo build --release` in the workspace                            | `rustc`                                                           | `-C prefer-dynamic` and `lto = "fat"` cannot be combined on Windows |
| a committed shipping bundle                                         | the stub and `test_shipping_smoke.py`                             | the stub does not compile; the test refuses a generated bundle      |
| the `espidf` feature without an ESP-IDF target triple, or the reverse | `pill_embedded/build.rs`                                        | `panic!` naming both                                                |
| a C# project in a browser or embedded build, or `--csharp-aot` in an embedded build | `pill.py` (`devops/core/cli.py`, `devops/core/build.py`) | refused before cargo runs                                 |
| `pill.py build --editor`                                            | `devops/core/cli.py`                                              | refused: the editor is never shipped                                |
| a flag the command does not read, such as `run --build-target` or `run --web --headless` | `devops/core/cli.py`                   | refused, naming the command that reads it                           |
| an `embedded` build target that names no board                     | `devops/core/build.py`                                            | refused before anything is generated: there is no triple to build for |
| cargo's `--target` on a `pill.py` command                           | `devops/core/cli.py`                                              | an error naming `--build-target`                                    |
| an unknown key, a capability or a wrong value in a build target     | the settings resolver, through `pill_settings baked`              | the shipping build stops with the key's full path; a development run only warns |
| something the render profile cannot draw and no allowed fallback covers | the capability check                                          | exit code 1 stops the build                                         |
| two enabled renderer modules                                        | the bundle generator                                              | an error asking to enable one                                       |

The `build.rs` check reads Cargo's `PROFILE` value, which is the profile name, not the profile it inherits from. Only `debug` may carry `development`; `development-optimized`, `release-fast` and `release-with-debug` are all refused.

A shipping build of `pill_standalone` must name the package (`--package pill_standalone`), never `--workspace`. The workspace also contains the editor, which depends on the development host, and Cargo would union that dependency back in and enable `development` again.

## What draws in a build?

The `rendering` feature adds a renderer that draws; everything else is the same in a headless run.

On `pill_standalone`, `rendering` links `winit` and `pill_input` and turns on rendering in `pill_player` and, in development mode, in `pill_development_host`. The renderer itself is split in two:

- The renderer's **data crate** (`pill_rendering`: components, assets, the pipeline a project selects) is loaded first in every build, headless too. Projects depend on it, so their components exist in both cases.
- The renderer's **module** draws, and it is loaded only when rendering is on. `pill_renderer` draws with the GPU and is the only renderer crate that links wgpu. `pill_software_renderer` draws on the processor, into a framebuffer.

On a board there is no window. There, `rendering` makes the player attach the renderer to the display the project registered, as described in [Why does `--features rendering` matter?](targets/embedded_target.md#why-does-features-rendering-matter) in the embedded builds page.

### Which renderer does a build use?

A build uses the project's renderer, on every platform. A build never swaps one renderer for another.

The project's renderer is the one `host.renderer` names in `project_settings.yaml`. When `host.renderer` is empty, it is the enabled module whose manifest names a data crate (`renderer_data` under `[package.metadata.pill]`); the bundle generator refuses two such modules. `host.renderer: none` turns rendering off.

A renderer says which platforms it serves with a `renderer_target` tag in its manifest. `pill_software_renderer` declares `renderer_target = 'cfg(target_os = "espidf")'`, and `pill_renderer` declares none. The bundle generator refuses an embedded build whose renderer is not tagged for `espidf`.

> **Example:** a project enables `pill_renderer`. A desktop shipping build of it links `pill_renderer`. An embedded build of the same project stops before cargo runs: the generator reports that `pill_renderer` is not written for the device. To build for a board, the project enables `pill_software_renderer` in the main part of its file, as `examples/cube_esp32/cube_esp32_rust` does. A build target cannot switch the renderer, because the generator reads the module list from the main part of the file.

## How is the C# code configured?

The C# profile is `debug` or `release`, and each names an MSBuild configuration: `Debug` or `Release`. The configuration also names the output folder, `bin/<configuration>/net10.0`, so the C# project and the C# runtime it references are always built and loaded from the same one.

The development host reads the profile once at startup, from the host setting `host.csharp_profile`. It defaults to `debug`, so a development run keeps local variables visible to a managed debugger, and `PILL_WAIT_FOR_MANAGED_DEBUGGER=1` pauses the runtime until one attaches. `pill.py run --csharp-profile release` passes `PILL__HOST__CSHARP_PROFILE=release`, the setting's usual environment override. Any value other than `debug` or `release` stops the host at startup with `InvalidCSharpProfile`.

A shipping build does not read the setting. `build.py` builds C# in `Release` unless the command line passes `--csharp-profile debug`, and it hands the same configuration to the bundle generator (`--csharp-configuration`), which writes the matching `bin/` paths into the bundle.

## Limits and known issues

### Limits

- **Optimized development builds need their own Cargo profile.** `release` cannot host hot reload, because its `lto = "fat"` refuses `-C prefer-dynamic`. `development-optimized` inherits from `dev` and only raises `opt-level` to 3. The host builds its modules in its own Cargo profile, so they follow automatically.
- **The editor exists only in development mode.** `pill_editor` and `pill_web_editor` are development frontends. No shipping build compiles them, and only an editor builds an extension's `*_editor` crate.
- **The C# runtime is not available in the browser or on a board.** Both support Rust projects only.
- **A host started by the dioxus CLI passes a target triple.** `dx` always builds with `--target <host triple>`, and Cargo folds the target into each crate's metadata hash. The host records the triple at compile time (`PILL_HOST_TARGET_TRIPLE`) and passes the same `--target` to its module builds, so the symbol names still match.
- **Changing a choice rebuilds the engine.** The Cargo profile and the engine features are part of every crate's metadata hash, so switching between, for example, a `profiling` and a plain host, or between `debug` and `development-optimized`, compiles the engine again.
- **The renderer is the module list's answer.** The renderer a build links is the module the project enables (or the one `host.renderer` names), so a build cannot ask for a renderer its project does not load. The `renderer_target` tag only says which platforms a renderer serves: an embedded build whose renderer is not tagged for `espidf` is refused.
- **A board's file still has to describe the board it sits in.** Each folder holds one board's values, so a board and its numbers cannot be paired wrongly by a project; what a file says is still a claim about the hardware, and only a run on that board settles it.
- **A misspelled build name is refused.** `--build-target embedded.c7` asks the resolver about a build the project does not declare, and the build stops with a message naming it rather than passing the name to cargo.
- **The editor does not run the capability check.** Only a build and the tests run `pill_shader_check`, so a project the board cannot draw is found when the embedded build starts.
- **The development host reads the builds but does not apply their values.** It reads `build_target_overrides:` and logs each build and what it sets at startup. A desktop run uses the base settings.
- **One resolver, with exceptions.** The development host links the settings model in `pill_engine_core` directly, and `pill.py build`, the bundle generator and the capability check reach the same code through the `pill_settings` tool. A shipped build does not resolve anything itself: it applies the resolution its build baked. The exceptions are the keys the bundle generator still reads from the base part of `project_settings.yaml` itself: the module list, the renderer's build options, `host.logging` and `engine.debug_draw`, `engine.frame_breakdown` and `engine.startup_scene`. A build target cannot change them.
- **Each board has its own limits.** The ESP32-S3 needs a pinned toolchain, an image must fit its board's app partition, and an `embedded` build target must name a board. [Exceptions and limitations](targets/embedded_target.md#exceptions-and-limitations) in the embedded builds page lists them.

### Known issues

- **The board follows the render profile, not the resolved plan.** The bundle embeds the plan, but nothing on the board reads it: the software renderer's `set_plan` is called only by tests. The board recomputes each material's shading tier from the render profile alone, and the result can differ from what the check reported. For example, with the C6 board the check plans a material that asks for per-pixel shading at Gouraud, but the board draws it flat, because the renderer's tier is the board's default, flat. Today the plan only decides which project shaders are compiled into the image.
- **`max_resolution` only affects the capability check.** The display's real size comes from the project's display driver, and nothing on the board reads `max_resolution`.
- **`--print-command` shows only the last command, and its browser line is wrong.** It leaves out the folder, the environment and the steps before cargo; [Which cargo commands run underneath?](#which-cargo-commands-run-underneath) has the full sequences. For a browser build it prints the generator's command and a wrong `wasm-pack` line: `wasm-pack build --release <output folder>`, which names the output folder as the crate and leaves out `--target web` and `--out-dir`.

## Where is this in the code?

- `modules/.cargo/config.toml` - `-C prefer-dynamic` for every workspace build, and `rust-lld` on Windows.
- `modules/Cargo.toml` - the profiles: `release`, `release-fast`, `release-with-debug` and `development-optimized`.
- `modules/frontends/pill_standalone/Cargo.toml` - the `development`, `shipping`, `rendering`, `profiling` and `metrics` features.
- `modules/frontends/pill_standalone/src/main.rs` - the mode checks.
- `modules/frontends/pill_standalone/build.rs` - the Cargo profile check and the `std` dylib staging call.
- `modules/frontends/build_support/stage_std_dylib.rs` - the shared `std` dylib copy, used by `pill_standalone` and `pill_editor`.
- `modules/hosting/pill_development_host/src/config.rs` - `host_cargo_command`, the host's recorded Cargo profile and target triple, and the MSBuild configuration each C# profile names.
- `modules/hosting/pill_development_host/src/build_runner.rs` - `apply_cargo_host_overrides` and the private module build folder.
- `modules/hosting/pill_development_host/src/project_settings.rs` - the host's reading of the settings, its build overlays and the log lines for them, and the `host.csharp_profile` setting.
- `modules/hosting/pill_settings/src/resolve.rs` - the one resolution: the project, its build, the board's file and the profile the bundle carries.
- `devops/tools/pill.py` and `devops/core/cli.py` - the `run`, `build` and `settings` commands, every flag, and the combinations the command line refuses.
- `devops/core/run.py` - the `cargo run` behind `pill.py run`.
- `modules/csharp/Pill.CSharp.props` - `EnablePillAot` and what it turns on.
- `modules/csharp/pill_csharp_bridge/src/backend.rs` - the CoreCLR and NativeAOT backends, and `shipped_or_baked`, which finds the C# files beside the executable.
- `devops/core/build.py` - the shipping build behind `pill.py build`: the board settings, the capability check call, the baked settings, the C# profile, the size check and the copied files.
- `devops/tools/generate_shipping_bundle.py` - the shipping bundle, the renderer check for embedded builds, the carried render profile, the C# `bin/` paths and the web app crate.
- `devops/core/web.py` - the browser build behind `pill.py build --build-target web` and `pill.py run --web`.
- `devops/core/settings_tool.py` - the one way a script reaches the resolver: `resolve`, `baked` and `profile`.
- `modules/hosting/pill_player/src/settings.rs` - applying a shipped build's baked settings once its modules have registered.
- `modules/frontends/pill_embedded/Cargo.toml` - the embedded frontend's own workspace, its `espidf` and `rendering` features, and the `release-embedded` profile.
- `modules/frontends/pill_embedded/build.rs` - the check that the `espidf` feature and the target triple agree.
- `modules/frontends/pill_embedded/src/lib.rs` and `src/bin/espidf_target.rs` - the shared embedded run and the ESP-IDF entry point.
- `modules/frontends/pill_embedded/res/board_configs/` - one folder per board: its `sdk_config`, its layout, its `board.yaml` and its `pill_software_renderer.yaml`.
- `modules/extensions/rendering/pill_software_renderer/modules/runtime/profile/src/lib.rs` - `pill_software_renderer_profile`: `RenderProfile`, `Fallback`, `UnsupportedPolicy` and the check's decision.
- `modules/extensions/rendering/pill_software_renderer/modules/runtime/core/src/settings.rs` - the renderer's own settings, which every board file and project writes.
- `modules/extensions/rendering/pill_software_renderer/modules/runtime/shader_translator/src/check.rs` and `src/main.rs` - `pill_shader_check`: the scan of the project and the command.
- `modules/hosting/pill_player/src/static_project.rs` - `StaticRenderProfile`, how the bundle carries the render profile.
- `modules/hosting/pill_player/src/display_rendering.rs` - applying the render profile when the renderer attaches to the display.
- `examples/cube_esp32/` - a project with one build per board, and the steps to set up ESP-IDF and flash a board.
- [Build configurations (user guide)](../../user_guide/advanced/build_configurations.md) - how to pick and run a build configuration.
- [Project settings inside the engine](project_settings.md) - build targets, the settings resolution and the values a shipped build bakes.
