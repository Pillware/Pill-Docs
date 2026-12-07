# Build configurations inside the engine

## Summary

A build configuration is four independent choices: the mode, the Rust compiler profile, the window and the .NET configuration. The mode is the one that changes how Pill is put together. Development mode loads every module as a separate DLL so hot reload works. Shipping mode links everything into one program, which runs on the desktop, in a browser or on a microcontroller board.

A shipping build for a board is called an embedded build. It also reads a build target from `project_settings.yaml`, which names the board. The board's folder holds the render profile the renderer follows on that board.

## At a glance

| Build axis            | Where it is decided                                   | What it changes                                                                    |
| --------------------- | ----------------------------------------------------- | ---------------------------------------------------------------------------------- |
| Mode                  | `pill_standalone` features `development` / `shipping` | whether the development host or the generated shipping bundle provides the project |
| Rust compiler profile | `cargo --profile`                                     | optimization; the `release` profiles also mean static linking and fat LTO          |
| Window                | the `rendering` feature                               | whether a renderer draws: on a window on the desktop, on the panel on a board      |
| .NET configuration    | `PILL_CSHARP_CONFIGURATION` (development only)        | whether the C# project and runtime are built optimized                             |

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

A shipping build runs in one of three places. All three use the same bundle generator and the same player; they differ in the frontend and in what comes out.

|                                       | Desktop                      | Browser                                  | Board (embedded build)                                      |
| ------------------------------------- | ---------------------------- | ---------------------------------------- | ----------------------------------------------------------- |
| Command                               | `pill.py build`              | `pill.py build --build-target web`       | `pill.py build --build-target embedded.<name>`              |
| Frontend                              | `pill_standalone`            | `pill_web`, inside `build/pill_web_app`  | `pill_embedded`                                             |
| Cargo workspace                       | `modules/`                   | its own, in `build/pill_web_app`         | its own, in `modules/frontends/pill_embedded`               |
| Default Rust compiler profile         | `release`                    | optimized; `pill.py run --web` builds unoptimized | `release-embedded`                                 |
| Output                                | an executable                | a `.wasm` module and its page            | an `.elf` image, its bootloader and its partition table    |
| Asset pack                            | inside the executable        | beside the page, downloaded separately   | inside the image                                            |
| C# projects                           | yes                          | no                                       | no                                                          |

## Why are there two modes?

Hot reload and a fast, self-contained shipped program need opposite linking, so Pill builds them in two different ways.

Hot reload replaces a module while the project keeps running. The world, the asset store, the logger and the Rayon pool must survive that replacement, so they cannot live inside the module that is replaced. Development mode keeps them in the engine core, `pill_core` and `pill_engine_core`, which are built as shared Rust `dylib`s. Every module links the same copy, and the host can unload and load modules around it.

A shipped program has the opposite needs. It should be fast, small and need no build tools. That means compiling everything together and letting the optimizer work across crate boundaries (`lto = "fat"`), which only works when everything is linked into one image.

The two cannot be mixed in one build. `modules/.cargo/config.toml` adds `-C prefer-dynamic` to every build in the workspace so modules link the shared engine core, and on Windows `rustc` refuses `-C prefer-dynamic` together with the `release` profile's `lto = "fat"`. That is why a plain `cargo build --release` fails, and why shipping has its own script.

## How does development mode build a project?

The development host builds the project and its extensions itself, with the same settings it was built with, and loads the results as DLLs.

The frontend comes first. `cargo run --package pill_standalone` uses the default feature `development`, which links `pill_development_host`. The `-C prefer-dynamic` flag makes the executable import the engine core as shared libraries.

At startup the host writes a small wrapper crate for each module it has to build. The project gets `projects_generated/host_project_<name>`, and each extension crate gets one under `extensions/<extension>/generated/`. Each wrapper is a `cdylib` that contains the module and exports its entry points. The wrappers are members of the engine workspace, so they share its `Cargo.lock`.

The host then runs one `cargo build` for them (`host_cargo_command`). Every argument in that command keeps the module compatible with the running host:

| Argument or variable                 | Why it is there                                                                                                                              |
| ------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------- |
| `--profile <host's profile>`         | the host's profile is recorded at compile time (`PILL_HOST_PROFILE_DIRECTORY`); a module built in another profile has different symbol names |
| `--features pill_engine/development` | turns on the engine's development-only code, such as the hot patch slots                                                                     |
| the host's engine features           | added by `apply_cargo_host_overrides`, so `profiling` and the rest match the host                                                            |
| `CARGO_TARGET_DIR=target/hot/build`  | builds into a private folder, so cargo never deletes a DLL the host has loaded                                                               |
| `--offline`                          | avoids waiting on the package cache lock that rust-analyzer can hold                                                                         |

The features matter because of how Rust names symbols. Every exported function name in `pill_core` and `pill_engine_core` contains a hash of the crate's build inputs, including its features and Rust compiler profile. A module built with different features asks for names the loaded engine core does not export, and the load fails: "procedure could not be found" on Windows, `undefined symbol: …` on Linux.

> **Example:** you start the host with `--features rendering,profiling`. The engine core it loads was built with `profiling`. When the host builds your project, it passes the same engine features, so your project's DLL asks for the same symbol names. Built by hand without `profiling`, the same project would fail to load.

Some hosts cannot list their engine features one by one. The editor, a windowed `pill_standalone` and a host started by the dioxus CLI have extra dependencies, such as the renderer, that also change the engine core's symbol names. These hosts add their own package to the module build (`--package <host package>`), with the features they were built with, so cargo resolves exactly the same dependency graph.

After the build, the host copies each DLL into a private hot-load folder under a unique name and loads the copy. The build output stays free for the next build, which matters on Windows, where a loaded DLL is locked.

A development executable also needs the Rust standard library as a shared library, `std-<hash>`, at load time. The shared build-script code in `modules/frontends/build_support/stage_std_dylib.rs` copies `std-*.dll` beside the executable on every host. Windows finds it because the loader searches the executable's folder; on Linux the `$ORIGIN` run path set in `modules/.cargo/config.toml` finds the same copy.

## How does shipping mode build a project?

The shipping build turns the project's settings into a crate, then builds one statically linked program from it.

`python devops/tools/pill.py build` runs these steps (`devops/core/build.py`):

1. **Clear `RUSTFLAGS`.** This removes `-C prefer-dynamic`. Cargo has no way to make `build.rustflags` depend on the Rust compiler profile, and `--config build.rustflags=[]` does not help, because Cargo merges config arrays instead of replacing them. An empty `RUSTFLAGS` in the environment is the only switch that works, which is why this is a script and not a Cargo alias.
2. **Run the capability check,** when the build has a board. It compares the project with the board's render profile and stops the build if the board cannot draw something the project uses. See [What does the capability check do?](#what-does-the-capability-check-do).
3. **Bake the settings.** `pill_settings baked` resolves the project's settings for the build target and writes them to `build/build_meta/resolved_settings.json`. Any problem in the resolution stops the build. See [How are the values baked?](project_settings.md#how-are-the-values-baked) in the project settings page.
4. **Generate the shipping bundle.** `devops/tools/generate_shipping_bundle.py` reads `project_settings.yaml` and writes `build/pill_shipping_bundle/`. That crate lists the project and every extension under `modules:` as normal dependencies and exposes them through the static registration contract (`StaticProject`, `StaticModule`). Cargo resolves dependencies before any build script runs, so a `build.rs` could not add dependencies from a YAML file; the generator has to run before Cargo.
5. **Pack the assets.** The bundle's `build.rs` packs the project's `res`, plus every linked module's `res`, with `pill_assets::write_asset_pack_with_roots`. The project's file wins when two have the same name. The project's `res/editor/` folder is left out, so the editor's own files never ship; a module's `res` is packed whole. The bundle embeds the pack as `StaticProject::asset_pack`, and the player mounts it in the asset store.
6. **Build.** `cargo build --package pill_standalone --no-default-features --features shipping` in the `release` profile, or the profile given with `--profile`, plus any `--features` the command line passes. The `shipping` feature links `pill_shipping_bundle` and leaves `pill_development_host` out entirely. The build adds no `rendering` feature by itself, so a windowed program needs `--features rendering`.
7. **Copy the output.** Cargo's target folder is redirected to `<project>/build/build_meta/pill_build_data`, and the finished files are copied to `<project>/build/<timestamp>/` with a report of sizes and checksums. `PILL_ARTIFACTS_DIR` names a fixed folder instead.

A shipped program has no host that reads `project_settings.yaml`, so the build resolves the project's settings and the bundle carries the result. `pill_settings baked` prints it: every value the build runs with, and the layer that set it. The generator embeds it as the bundle's `resolved_settings` module. The player applies those values once the static modules have registered, through the same registration a development run uses, so a module's runtime settings are the project's values rather than its declared defaults. A value the linked build does not declare is a warning at startup, or a stop when the project turned `host.strict_settings` on.

Some values skip that resolution. The generator reads the module list, the renderer's build options, `host.logging` and the `engine:` settings `debug_draw`, `frame_breakdown` and `startup_scene` from the base part of `project_settings.yaml` itself. It writes `host.logging` and the three `engine:` values into the bundle as fields of the static project, and the program uses those fields, not the baked values. A build target or a `PILL__` variable that changes one of them is baked but has no effect. [Which values does a shipped build take from somewhere else?](project_settings.md#which-values-does-a-shipped-build-take-from-somewhere-else) lists them.

**C# projects** take extra steps. The generator writes a bundle whose `project_backend()` returns the C# bridge's backend instead of a Rust dependency, and the script builds the managed code before Cargo runs:

| Option         | Managed build                       | Backend                     | Shipped files                                                                   |
| -------------- | ----------------------------------- | --------------------------- | ------------------------------------------------------------------------------- |
| default        | `dotnet build -c Release`           | `CSharpBackend::coreclr`    | the executable plus the project and runtime assemblies; needs an installed .NET |
| `--csharp-aot` | `dotnet publish -p:EnablePillAot=true`, which turns on `PublishAot` | `CSharpBackend::native_aot` | the executable plus one self-contained native library; no .NET install, no JIT  |

The default ships framework-dependent: at startup the C# bridge finds an installed .NET in the standard places (`Program Files\dotnet`, `~/.dotnet` and so on), starts CoreCLR, and loads the two assemblies, which run compiled as they go (JIT). Both backends look for each file beside the executable first, and fall back to the build output in the source tree that the bundle names (`shipped_or_baked` in `pill_csharp_bridge/src/backend.rs`). So a shipped folder runs on another machine, and a program started straight from cargo's output still finds its assemblies. [Which cargo commands run underneath?](#which-cargo-commands-run-underneath) shows the full `dotnet` commands.

The generated bundle is one project's build output, not part of the repository. The committed `build/pill_shipping_bundle` is a stub that refuses to compile. `generate_shipping_bundle.py --restore-stub` writes the stub back, and `devops/tests/test_shipping_smoke.py` fails when a generated bundle is committed.

## How does the browser build differ?

The browser build is shipping mode for `wasm32-unknown-unknown`, built outside the engine workspace.

`python devops/tools/pill.py build <project> --build-target web` and `pill.py run <project> --web` (both in `devops/core/web.py`) run the bundle generator with `--web`. That also writes `build/pill_web_app`, a `cdylib` whose start function runs the bundle's project through `pill_web` on the page's canvas, or through `pill_web_editor` for an `--editor` build.

The web app crate has a `[workspace]` of its own and is built from its own folder. The engine workspace's `.cargo/config.toml`, with its `-C prefer-dynamic`, therefore does not apply. The script copies the engine's `Cargo.lock` in first, so the browser build resolves the same dependency versions as the native one.

A page carries its project's settings the same way a native build does: the build resolves them
(`pill_settings baked`) and the generator embeds the result, so the page's project starts with the
project's values. `pill.py run --web` carries the base settings - a page run is a development run -
and `pill.py build --build-target web` carries that build's overlay.

The asset pack cannot be embedded, because the browser downloads the module as one file. `--web` writes the pack beside the crate instead, the bundle names it in `StaticProject::asset_pack_url`, and `pill_web` fetches and mounts it before the project initializes.

| Command                            | Optimized           | `wasm-opt`                  | Output                       |
| ---------------------------------- | ------------------- | --------------------------- | ---------------------------- |
| `pill.py build --build-target web` | yes                 | yes, unless `--no-wasm-opt` | the build's dated folder     |
| `pill.py run --web`                | no, with debug info | no                          | the project's `build/web`    |

## How does an embedded build differ?

An embedded build is the shipping pipeline aimed at a microcontroller board. It uses the same bundle generator and the same player, but it builds a different frontend, `pill_embedded`, on top of the ESP-IDF SDK, and it produces an image to flash instead of an executable.

`pill_embedded` is a Cargo workspace of its own, and `modules/` excludes it. Its only code links the ESP-IDF SDK through `esp-idf-sys`, whose build script runs ESP-IDF's own build. A host build that tried to resolve it would fail inside that script, with no hint of why.

`pill.py build` turns into an embedded build when `--build-target` names the `embedded` frontend, usually as `embedded.<name>`:

```powershell
python devops/tools/pill.py build examples/cube_esp32/cube_esp32_rust --build-target embedded.c6                      # headless: logs only
python devops/tools/pill.py build examples/cube_esp32/cube_esp32_rust --build-target embedded.c6 --features rendering # draws on the panel
```
```cmd
REM headless: logs only
python devops/tools/pill.py build examples/cube_esp32/cube_esp32_rust --build-target embedded.c6
REM draws on the panel
python devops/tools/pill.py build examples/cube_esp32/cube_esp32_rust --build-target embedded.c6 --features rendering
```
```bash
python devops/tools/pill.py build examples/cube_esp32/cube_esp32_rust --build-target embedded.c6                      # headless: logs only
python devops/tools/pill.py build examples/cube_esp32/cube_esp32_rust --build-target embedded.c6 --features rendering # draws on the panel
```

The build needs ESP-IDF 5.1.3 with its environment exported, and the espup `esp` Rust toolchain. The script does not flash the board. `examples/cube_esp32/README.md` lists the setup steps and the `espflash` command that flashes the copied files.

> **Example:** you run `pill.py build examples/cube_esp32/cube_esp32_rust --build-target embedded.c6 --features rendering`. The build:
>
> 1. asks the settings resolver (`pill_settings`) what `embedded.c6` is: its board, its triple and its renderer's values
> 2. picks the board folder `esp32_c6_devkitc_1_n8` and writes the ESP-IDF settings for it
> 3. runs the capability check, which resolves the same build and compares the project with its renderer's capabilities
> 4. bakes the resolved settings, and generates the bundle with them and the whole resolved profile inside
> 5. builds `pill_embedded` with its `espidf` and `rendering` features
> 6. checks that the image fits the board's flash and copies it to `build/<date>/`

Most steps match a desktop shipping build. These are the ones that change:

| What                  | Desktop shipping build                        | Embedded build                                                                       | Why                                                                                |
| --------------------- | --------------------------------------------- | ------------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------- |
| Where cargo runs      | `modules/`                                    | `modules/frontends/pill_embedded`                                                    | the SDK must stay out of host builds                                               |
| Toolchain             | the installed toolchain                       | `cargo +esp`, with `-Zbuild-std=std,panic_abort`                                     | no installed toolchain ships a standard library for these targets                  |
| Rust compiler profile | `release`                                     | `release-embedded`: `release` plus `panic = "abort"`                                 | ESP-IDF ships no unwinder                                                          |
| Chip                  | the machine you build on                      | `MCU` set from the board's `board.yaml`: `esp32c6` or `esp32s3`                        | `riscv32imac-esp-espidf` fits several chips, so `esp-idf-sys` will not guess       |
| Linker                | the host's linker                             | `ldproxy`                                                                            | it rewrites the linker arguments ESP-IDF needs                                     |
| Cargo target folder   | `<project>/build/build_meta/pill_build_data` | a short top-level folder, `<drive>:\p` by default (`PILL_EMBEDDED_TARGET_DIR`)       | `esp-idf-sys` refuses an output path longer than 88 characters on Windows          |
| Size check            | none                                          | the image may use 90% of the factory app partition and 100 KB of internal RAM        | an image that does not fit cannot be flashed, and the board needs room to run      |
| Copied files          | the executable                                | `<build_binary_name>.elf`, `bootloader.bin`, `partition-table.bin`, the board's CSV  | a bare board needs its bootloader and the flash layout to start                    |
| C# projects           | supported                                     | refused                                                                              | the board has no CLR and no NativeAOT                                              |

On a board, `--features rendering` turns on two features with that name. The project's own feature builds its drawing code and registers the panel. `pill_embedded`'s feature attaches the renderer to that panel and hands it every finished picture. Without the flag, the image runs headless and only logs.

## Which cargo commands run underneath?

`devops/tools/pill.py` is only the command line. `devops/core/cli.py` reads the line, refuses the combinations it does not run, and hands the rest to `devops/core/run.py`, `build.py` or `web.py`. Each of those ends in one cargo command, or one `wasm-pack` command for the browser, after a few steps of its own.

`--print-command` prints that final command and stops. It leaves out the folder the command runs in, the environment variables the script sets and every step before it, so a printed `cargo build` line does not make a shipping program by itself. The full sequences are below.

### A development run

`run.py` reads the project's module list to decide one thing: whether the project enables a renderer. With `--local_project_settings`, the local file counts too. Then it runs, from `modules/`:

```text
PROJECT_PATH=<project>  cargo run -p pill_standalone --features rendering
```

`--headless`, or a project that enables no renderer, drops `--features rendering`. `--editor` names `pill_editor` instead of `pill_standalone`. The rest is the host's own work: it writes the module wrappers and builds them with its own `cargo build`, as [How does development mode build a project?](#how-does-development-mode-build-a-project) describes.

### A desktop shipping build

`build.py` runs these commands in order:

```text
# 1. Bake the settings (from modules/).
cargo run --offline --quiet --manifest-path hosting/pill_settings/Cargo.toml --bin pill_settings -- baked --project <project> --build-target standalone

# 2. Generate the shipping bundle (from the repository root).
python devops/tools/generate_shipping_bundle.py <project> --resolved-settings build/build_meta/resolved_settings.json

# 3. A C# project only: build the managed code (from the repository root).
dotnet build <project>.csproj -c Release -p:PillEngineRoot=<repository>/modules/ --nologo

# 4. Build the program (from modules/).
RUSTFLAGS=""  CARGO_TARGET_DIR=<project>/build/build_meta/pill_build_data
cargo build --offline --release --package pill_standalone --no-default-features --features shipping
```

The empty `RUSTFLAGS` is what makes step 4 work at all: it removes `-C prefer-dynamic`, which `.cargo/config.toml` adds to every build in the workspace. After cargo, the build copies the output, writes the license notices with `cargo-about` when it is installed, and with `--analyze-size` runs `cargo bloat`.

With `--csharp-aot`, step 3 becomes:

```text
dotnet publish <project>.csproj -c Release -r <runtime id> -p:EnablePillAot=true -p:PillEngineRoot=<repository>/modules/ --nologo
```

The runtime id is the build machine's, such as `win-x64` or `linux-x64`. `EnablePillAot` is a Pill property, set in `modules/csharp/Pill.CSharp.props`. It turns on `PublishAot`, unsafe code, the `PILL_AOT` define and the generator of the NativeAOT export table.

### An embedded build

An embedded build first asks `pill_settings resolve --json` what the build is: its board, triple and chip. Then it runs the capability check (only a build with a board runs it), bakes the settings and generates the bundle, as a desktop build does. Right before cargo, it writes the board's combined ESP-IDF settings. The capability check is:

```text
cargo run --quiet --manifest-path modules/extensions/rendering/pill_rendering_core/modules/runtime/shader_translator/Cargo.toml --package pill_shader_translator --bin pill_shader_check -- check --project <project> --target embedded.c6 --plan build/build_meta/resolved_plan.json
```

The final command runs from `modules/frontends/pill_embedded/`:

```text
RUSTFLAGS=""  CARGO_TARGET_DIR=<drive>:\p  MCU=esp32c6  PILL_EMBEDDED_BOARD=esp32_c6_devkitc_1_n8
ESP_IDF_SDKCONFIG_DEFAULTS=<target folder>/pill-sdkconfig.defaults
cargo +esp build --offline --profile release-embedded --package pill_embedded --no-default-features --features espidf --target riscv32imac-esp-espidf -Zbuild-std=std,panic_abort
```

The board's `board.yaml` supplies `MCU` and the `--target` triple. `--features rendering` on the `pill.py` line adds `--features rendering` here.

### A browser build

`web.py` bakes the settings and generates the bundle with `--web`, which also writes the web app crate. Then it runs `wasm-pack` from `build/pill_web_app/`:

```text
RUSTFLAGS=""  RUSTC_WRAPPER=""  CARGO_TARGET_DIR=build/build_meta/web_target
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
| `--profile <name>`                | `build`: `--profile <name>` replaces `--release` (or `--profile release-embedded`)                     |
| `--features <list>`               | `build`: appended as `--features <list>`                                                               |
| `--timings`, `-p`, `--release`    | `build`: passed to cargo unchanged                                                                     |
| `--csharp-aot`                    | no change to cargo; `dotnet publish` instead of `dotnet build`, and the bundle's `native_aot` backend  |
| `--no-wasm-opt`                   | `wasm-pack --no-opt`                                                                                   |
| `--analyze-size`                  | runs `cargo bloat` after a successful build                                                            |
| `--local_project_settings`        | no change to cargo; `--local` for `pill_settings`, and the local file for the generator                |
| `--print-command`                 | prints the final command instead of running anything                                                   |
| `--target`                        | refused before anything runs                                                                           |

## What is a build target?

A build target is one build a project can make: the board, and the values the renderer draws with on it. It sits under `build_target_overrides:`, grouped by frontend, and the build's own values go inside it.

Build targets are keyed by a name the project chooses, not by the target triple. Two boards can share one triple: the ESP32-S3 with and without PSRAM both build for `xtensa-esp32s3-espidf`. The name is the only stable way to choose between them, and a build is spelled `<frontend>[.<name>]` - `embedded.c6`, or `embedded` for the frontend's shared settings.

> **Example:** `examples/cube_esp32/cube_esp32_rust` declares one build per board it runs on. Two of them:
>
> ```yaml
> build_target_overrides:
>   embedded:
>     targets:
>       c6:
>         device:
>           board: esp32_c6_devkitc_1_n8
>         modules:
>           pill_software_renderer:
>             max_resolution: [240, 280]
>       s3_psram:
>         device:
>           board: xiao_esp32s3_psram
>         modules:
>           pill_software_renderer:
>             max_resolution: [240, 280]
> ```
>
> `--build-target embedded.c6` builds the first one, `--build-target embedded.s3_psram` the second.

| Key                    | What it does                                                                                     |
| ---------------------- | ------------------------------------------------------------------------------------------------ |
| `device.board`         | the board folder the build takes its ESP-IDF settings, flash layout and renderer values from; an embedded build names one |
| `device.flash_use_limit_percent` | how full the board's flash may get before the build fails; 90 when unset                |
| `modules.<entry>.<key>` | any setting the build changes, exactly as `project_settings.yaml` writes it - a runtime value included, which the bundle bakes |

The triple is not written in the project: it is the board's, and the board folder's `board.yaml` states it beside the chip. The renderer, the render profile's values, `accept_fallbacks` and `on_unsupported` are all settings, so a project and a build write the same names and one resolution reads them.

Every key is checked. A project that still writes `targets:` is refused with a message naming `build_target_overrides`, and a capability a board states cannot be set by a project or a build.

`--build-target` takes only a build's spelling, never a target triple. The build asks the settings resolver what the build is and passes the triple of its board to cargo. `pill.py` refuses cargo's own `--target` with a message naming `--build-target`, so a build cannot name a triple that disagrees with its board.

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

Each board has a folder under `modules/frontends/pill_embedded/res/board_configs/`. The folder holds four files: `sdk_config`, the board's ESP-IDF settings; `memory_partitions_config.csv`, its flash layout; `board.yaml`, its triple and chip; and `pill_software_renderer.yaml`, the renderer's values on that board - what its processor can draw, and the numbers the renderer keeps to. A build's `device.board` names the folder.

Boards with the same chip still differ. They have different amounts of flash, they put the console on different ports, and only some of them have PSRAM. A board without PSRAM must not be built with PSRAM turned on.

| Board folder            | Board                                          | What its settings hold                                    |
| ----------------------- | ---------------------------------------------- | --------------------------------------------------------- |
| `esp32_c6_devkitc_1_n8` | ESP32-C6-DevKitC-1-N8, the default board       | the shared settings: 8 MB flash, console on UART at 921600 baud |
| `xiao_esp32c6`          | Seeed XIAO ESP32C6                             | 4 MB flash, console on USB-Serial-JTAG                    |
| `xiao_esp32s3`          | Seeed XIAO ESP32S3, PSRAM off                  | console on USB-Serial-JTAG                                |
| `xiao_esp32s3_psram`    | Seeed XIAO ESP32S3, PSRAM on                   | console on USB-Serial-JTAG, PSRAM on                      |

The default board's `sdk_config` holds the settings every build starts from. For any other board, the build appends that board's `sdk_config` after the shared one, so a setting that both files name takes the board's value. The board's partition CSV replaces the default board's.

The build writes the combined settings to `pill-sdkconfig.defaults` in the cargo target folder and passes it to `esp-idf-sys` as `ESP_IDF_SDKCONFIG_DEFAULTS`. When that file changes, the build also deletes the `sdkconfig` an earlier build generated. `esp-idf-sys` passes an existing `sdkconfig` as its last defaults file, so that a `menuconfig` edit survives. Without the delete, the previous board's flash size and partition table would keep winning.

The board's name also reaches the project. The build sets `PILL_EMBEDDED_BOARD` to the folder name, and the project's own `build.rs` can read it.

> **Example:** `examples/cube_esp32/cube_esp32_rust/build.rs` turns `PILL_EMBEDDED_BOARD` into a `cfg` value. The panel driver uses it to pick the pins the panel is wired to, so switching boards never means editing the driver.

`PILL_EMBEDDED_BOARD` set by hand wins over the build's `device.board` for the ESP-IDF settings, the flash layout and the project's `build.rs`. It does not reach the settings resolver, which reads the board from `device.board` only. The renderer's values, the capability check and the baked settings therefore still follow the build's own board, and the two can disagree. With neither, the build uses `esp32_c6_devkitc_1_n8`.

## What is a render profile?

A render profile describes what one board can draw: which shading tiers, which kinds of pass, which texture
features, and how much memory the renderer may use. The capability check and the renderer on the board read the
same profile, so the build and the board agree on the answer.

A render profile is plain data, and nothing asks the hardware. The numbers live in the board's own file, `pill_software_renderer.yaml`, beside its SDK settings: one file per board, listing every setting the renderer has. A key the renderer does not declare, or a capability a project tries to set, is refused, so a board is never drawn with another board's limits by accident. The build, the development host, the capability check and the shipping bundle all read one resolution of that file.

| Board folder            | Shading tiers | Offscreen targets | Second framebuffer     |
| ----------------------- | ------------- | ----------------- | ---------------------- |
| `esp32_c6_devkitc_1_n8` | flat, Gouraud | none              | none                   |
| `xiao_esp32c6`          | flat, Gouraud | none              | none                   |
| `xiao_esp32s3`          | all three     | none              | strips in internal RAM |
| `xiao_esp32s3_psram`    | all three     | RGBA8, in PSRAM   | a whole one in PSRAM   |

The two ESP32-C6 boards carry the same numbers today, and each owns its copy: once a board is measured with its
own panel, only its file changes. The S3 boards shade per pixel; only the PSRAM one affords an offscreen target,
mipmaps, cubemaps and a whole second frame.

Memory budgets are measured, not guessed. A budget stays unset until a board reports it, because an unmeasured
budget is not the same as a budget of zero: the C6 files carry the heap capture and the contiguous run its board
reported, and both S3 files carry none.

A build changes single values by writing them in its own overlay instead of needing a board file of its own. Any
setting the renderer declares can be set there - `default_tier`, the three budgets, `max_extra_outputs`,
`depth_bits`, `max_resolution`, `double_buffering`, `on_unsupported` and `accept_fallbacks` among them. A
capability, such as `tiers` or `filtering`, is the hardware's answer and only a board's file may set it.

> **Example:** the cube example's panel is 240x280, while the C6 board assumes a 240x240 surface. Each of its
builds sets `max_resolution: [240, 280]`, so the capability check measures the framebuffer and depth buffer
at the panel's real size.

Only the software renderer follows a render profile. The GPU renderer takes its limits from the GPU it opened and
ignores render profiles. A target that builds for the host names no board, so it carries no profile and the
renderer keeps its own defaults; the software renderer's tests build the profiles they need themselves, including
a desktop reference that no board folder holds.

## What does the capability check do?

The capability check runs before the bundle of a build target is generated. It compares what the project draws with the build target's render profile. For each thing the render profile cannot draw, it either takes a fallback with a warning or stops the build.

A board has no build log to read. A material it cannot draw would otherwise show up only as a wrong picture on a small screen. Checking at build time turns that into a report in the console where the build was started.

The check is a command, `pill_shader_check`, which `pill.py build` runs for every build with a board. It reads the project's `*.material` and `*.render_pass` files. It reads each material's shader with naga to find the features the shader needs: derivatives, `discard` and storage buffers. It also checks that the framebuffer and depth buffer at `max_resolution` fit the render profile's surface budget.

A fallback is a fixed substitute for something the render profile cannot draw. Some fallbacks are allowed by default. The others change how the picture looks, not just how precisely it is filtered, so a build target has to accept them in `accept_fallbacks`:

| Fallback                    | What changes                                                    | Allowed by default |
| --------------------------- | --------------------------------------------------------------- | ------------------ |
| `tier_capped`               | a shading tier is lowered to the highest one the render profile allows | yes                |
| `skybox_to_clear_colour`    | a skybox becomes a clear colour                                 | yes                |
| `bilinear_to_nearest`       | bilinear filtering becomes nearest                              | yes                |
| `mipmaps_dropped`           | a texture's mipmaps are dropped                                 | yes                |
| `project_shader_to_default` | a project's own shader draws with the default shader            | yes                |
| `hdr_to_ldr`                | an HDR offscreen target becomes RGBA8                           | no                 |
| `skip_fullscreen_pass`      | a fullscreen pass is skipped                                    | no                 |
| `default_shader`            | a material whose shader needs a missing feature uses the default shader | no         |

`on_unsupported` decides what happens to everything else. `degrade`, the default, takes every allowed fallback and prints each one as a warning. `refuse` stops the build at anything the render profile cannot draw as written, for a build target that must match the editor exactly.

> **Example:** a material asks for per-pixel shading, and the build target uses `esp32c6`, which draws flat and Gouraud only. `tier_capped` is allowed by default, so with `on_unsupported: degrade` the check prints a warning and plans the material at Gouraud. With `on_unsupported: refuse`, the same material stops the build.

The command exits with 0 when everything draws as written or degraded, 1 when the build target refuses something, and 2 when the check could not run, for example because the build target does not exist or a file does not read. The build stops on 1 and on 2, because a check that could not run is not a pass.

The check writes its decisions to `resolved_plan.json`, called the resolved plan. The bundle generator embeds the plan and uses it to choose which of the project's own shaders are compiled into the image as code.

## How does the board use the render profile?

The bundle carries the whole render profile, with the build target's overrides already applied, as a value the generated code builds. When the renderer attaches to the panel, the player hands it that profile and the software renderer follows it from the first frame; nothing is looked up or parsed on the board.

Applying the render profile changes three things:

- The renderer's shading tier becomes `default_tier`, lowered to a tier the render profile allows. A material that asks for no tier draws at the renderer's tier. A material that asks for one draws at that tier, lowered to what the render profile allows and never finer than the renderer's tier.
- The texture budget and the use of mipmaps follow the render profile.
- `double_buffering` decides how each finished picture reaches the panel.

| `double_buffering`  | How each finished picture reaches the panel                                                      |
| ------------------- | ------------------------------------------------------------------------------------------------ |
| `unavailable`       | one framebuffer: drawing and the transfer to the panel take turns                                |
| `internal_strips`   | the picture goes out in strips through a second buffer in internal RAM, while the next strip is drawn; only for a panel that accepts strips |
| `psram_framebuffer` | a second framebuffer in PSRAM: the panel reads one picture while the next one is drawn           |

> **Example:** `esp32c6` draws flat by default, so on a C6 every material draws flat, even one that asks for Gouraud. The cube example's `c6_gouraud` build target sets `default_tier: gouraud`, which raises the renderer's tier: materials that ask for Gouraud, or for no tier at all, then draw at Gouraud. A flat-against-Gouraud comparison is one build apart.

The whole profile travels, so the numbers live in one place: the board's own file. Nothing about it is resolved on the board, and a board whose file is missing or misspelt stops the build instead of drawing with another board's limits.

## How are impossible combinations refused?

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
| cargo's `--target` on a `pill.py` command                           | `devops/core/cli.py`                                              | an error naming `--build-target`                                    |
| an unknown key, a capability or a wrong value in a build target     | the settings resolver, through `pill_settings baked`              | the shipping build stops with the key's full path; a development run only warns |
| something the render profile cannot draw and no allowed fallback covers | the capability check                                          | exit code 1 stops the build                                         |
| two enabled renderer modules                                        | the bundle generator                                              | an error asking to enable one                                       |

The `build.rs` check relies on how Cargo reports custom profiles. `PROFILE` is `release` for any profile that inherits from `release`, and `debug` for any profile that inherits from `dev`. So `development-optimized`, which inherits from `dev`, passes, and `release-fast` and `release-with-debug` are refused.

A shipping build of `pill_standalone` must name the package (`--package pill_standalone`), never `--workspace`. The workspace also contains the editor, which depends on the development host, and Cargo would union that dependency back in and enable `development` again.

## How does the window axis work?

The `rendering` feature adds a renderer that draws; everything else is the same in a headless run.

On `pill_standalone`, `rendering` links `winit` and `pill_input` and turns on rendering in `pill_player` and, in development mode, in `pill_development_host`. The renderer itself is split in two:

- The renderer's **data crate** (`pill_rendering`: components, assets, the pipeline a project selects) is loaded first in every build, headless too. Projects depend on it, so their components exist in both cases.
- The renderer's **module** draws, and it is loaded only when rendering is on. `pill_renderer` draws with the GPU and is the only renderer crate that links wgpu. `pill_software_renderer` draws on the processor, into a framebuffer.

On a board there is no window. There, `rendering` makes the player attach the renderer to the panel the project registered, as described in [How does an embedded build differ?](#how-does-an-embedded-build-differ).

## Which renderer does a build use?

A build uses the project's renderer, on every platform. A build never swaps one renderer for another.

The project's renderer is the one `host.renderer` names in `project_settings.yaml`. When `host.renderer` is empty, it is the enabled module whose manifest names a data crate (`renderer_data` under `[package.metadata.pill]`); the bundle generator refuses two such modules. `host.renderer: none` turns rendering off.

A renderer says which platforms it serves with a `renderer_target` tag in its manifest. `pill_software_renderer` declares `renderer_target = 'cfg(target_os = "espidf")'`, and `pill_renderer` declares none. The bundle generator refuses an embedded build whose renderer is not tagged for `espidf`.

> **Example:** a project enables `pill_renderer`. A desktop shipping build of it links `pill_renderer`. An embedded build of the same project stops before cargo runs: the generator reports that `pill_renderer` is not written for the device. To build for a board, the project enables `pill_software_renderer` in the main part of its file, as `examples/cube_esp32/cube_esp32_rust` does. A build target cannot switch the renderer, because the generator reads the module list from the main part of the file.

## How does the .NET configuration axis work?

The development host reads `PILL_CSHARP_CONFIGURATION` once at startup and builds the C# project and the C# runtime in that MSBuild configuration.

The value must be `Release` or `Debug`; `Release` is used when the variable is unset. `Debug` keeps local variables visible to a managed debugger, and `PILL_WAIT_FOR_MANAGED_DEBUGGER=1` pauses the runtime until one attaches. A shipping build ignores the variable and always builds C# in `Release`.

## Exceptions and limitations

**Optimized development builds need their own Rust compiler profile.** `release` cannot host hot reload, because its `lto = "fat"` refuses `-C prefer-dynamic`. `development-optimized` inherits from `dev` and only raises `opt-level` to 3. The host builds its modules in its own Rust compiler profile, so they follow automatically.

**The editor exists only in development mode.** `pill_editor` and `pill_web_editor` are development frontends. No shipping build compiles them, and only an editor builds an extension's `*_editor` crate.

**The C# runtime is not available in the browser or on a board.** Both support Rust projects only.

**A host started by the dioxus CLI passes a target triple.** `dx` always builds with `--target <host triple>`, and Cargo folds the target into each crate's metadata hash. The host records the triple at compile time (`PILL_HOST_TARGET_TRIPLE`) and passes the same `--target` to its module builds, so the symbol names still match.

**Changing an axis rebuilds the engine.** The Rust compiler profile and the engine features are part of every crate's metadata hash, so switching between, for example, a `profiling` and a plain host, or between `debug` and `development-optimized`, compiles the engine again.

**The renderer is the module list's answer.** The renderer a build links is the module the project enables (or the one `host.renderer` names), so a build cannot ask for a renderer its project does not load. The `renderer_target` tag only says which platforms a renderer serves: an embedded build whose renderer is not tagged for `espidf` is refused.

**The board follows the render profile, not the resolved plan.** The bundle embeds the plan, but nothing on the board reads it: the software renderer's `set_plan` is called only by tests. The board recomputes each material's shading tier from the render profile alone, and the result can differ from what the check reported. For example, with the C6 board the check plans a material that asks for per-pixel shading at Gouraud, but the board draws it flat, because the renderer's tier is the board's default, flat. Today the plan only decides which project shaders are compiled into the image.

**`max_resolution` only affects the capability check.** The panel's real size comes from the project's panel driver, and nothing on the board reads `max_resolution`.

**A board's file still has to describe the board it sits in.** Each folder holds one board's values, so a board and its numbers cannot be paired wrongly by a project; what a file says is still a claim about the hardware, and only a run on that board settles it.

**A misspelled build name is refused.** `--build-target embedded.c7` asks the resolver about a build the project does not declare, and the build stops with a message naming it rather than passing the name to cargo.

**The editor does not run the capability check.** Only a build and the tests run `pill_shader_check`, so a project the board cannot draw is found when the embedded build starts.

**The development host reads the builds but does not apply their values.** It reads `build_target_overrides:` and logs each build and what it sets at startup. A desktop run uses the base settings.

**One resolver, with exceptions.** The development host links the settings model in `pill_engine_core` directly, and `pill.py build`, the bundle generator and the capability check reach the same code through the `pill_settings` tool. So a key or a rule is written once, and every tool answers the same way. A shipped build does not resolve anything itself: it applies the resolution its build baked. The exceptions are the keys the bundle generator still reads from the base part of `project_settings.yaml` itself: the module list, the renderer's build options, `host.logging` and `engine.debug_draw`, `engine.frame_breakdown` and `engine.startup_scene`. A build target cannot change them.

**The ESP32-S3 needs a pinned toolchain.** The espup toolchains 1.94.0.0 through 1.95.0.0 cannot compile Xtensa code (`esp-rs/rust#275`), so S3 builds use 1.93.0.0. On that toolchain the `image` crate's JPEG code trips a second compiler bug, so `release-embedded` builds that one crate with `opt-level = 0`.

**`pill.py` does not check most flags against the command.** `cli.py` refuses `--features` outside `build`, but accepts every other known flag on every command and ignores the ones the command has no use for. `run --profile release-fast` runs in `debug`, `build --headless` changes nothing, and `build --web` builds a desktop program, not a page.

**`-p` cannot be given a package name.** `-p` is passed to cargo as a bare flag, and the name after it is read as a second project path, so the line stops with "one project path is required".

**`--print-command` shows only the last command.** It leaves out the folder, the environment and the steps before cargo; [Which cargo commands run underneath?](#which-cargo-commands-run-underneath) has the full sequences. For a browser build it also prints the wrong `wasm-pack` line: `wasm-pack build --release <output folder>`, which names the output folder as the crate and leaves out `--target web` and `--out-dir`.

## Where is this in the code?

- `modules/.cargo/config.toml` - `-C prefer-dynamic` for every workspace build, and `rust-lld` on Windows.
- `modules/Cargo.toml` - the profiles: `release`, `release-fast`, `release-with-debug` and `development-optimized`.
- `modules/frontends/pill_standalone/Cargo.toml` - the `development`, `shipping`, `rendering`, `profiling` and `metrics` features.
- `modules/frontends/pill_standalone/src/main.rs` - the mode checks.
- `modules/frontends/pill_standalone/build.rs` - the Rust compiler profile check and the `std` dylib staging call.
- `modules/frontends/build_support/stage_std_dylib.rs` - the shared `std` dylib copy, used by `pill_standalone` and `pill_editor`.
- `modules/hosting/pill_development_host/src/config.rs` - `host_cargo_command`, the host's recorded Rust compiler profile and target triple, and `PILL_CSHARP_CONFIGURATION`.
- `modules/hosting/pill_development_host/src/build_runner.rs` - `apply_cargo_host_overrides` and the private module build folder.
- `modules/hosting/pill_development_host/src/project_settings.rs` - the host's reading of the settings, its build overlays and the log lines for them.
- `modules/hosting/pill_settings/src/resolve.rs` - the one resolution: the project, its build, the board's file and the profile the bundle carries.
- `devops/tools/pill.py` and `devops/core/cli.py` - the `run`, `build` and `settings` commands, every flag, and the combinations the command line refuses.
- `devops/core/run.py` - the `cargo run` behind `pill.py run`.
- `modules/csharp/Pill.CSharp.props` - `EnablePillAot` and what it turns on.
- `modules/csharp/pill_csharp_bridge/src/backend.rs` - the CoreCLR and NativeAOT backends, and `shipped_or_baked`, which finds the C# files beside the executable.
- `devops/core/build.py` - the shipping build behind `pill.py build`: the board settings, the capability check call, the baked settings, the size check and the copied files.
- `devops/tools/generate_shipping_bundle.py` - the shipping bundle, the renderer check for embedded builds, the carried render profile and the web app crate.
- `devops/core/web.py` - the browser build behind `pill.py build --build-target web` and `pill.py run --web`.
- `devops/core/settings_tool.py` - the one way a script reaches the resolver: `resolve`, `baked` and `profile`.
- `modules/hosting/pill_player/src/settings.rs` - applying a shipped build's baked settings once its modules have registered.
- `modules/frontends/pill_embedded/Cargo.toml` - the embedded frontend's own workspace, its `espidf` and `rendering` features, and the `release-embedded` profile.
- `modules/frontends/pill_embedded/build.rs` - the check that the `espidf` feature and the target triple agree.
- `modules/frontends/pill_embedded/src/lib.rs` and `src/bin/espidf_target.rs` - the shared embedded run and the ESP-IDF entry point.
- `modules/frontends/pill_embedded/res/board_configs/` - one folder per board: its `sdk_config`, its layout, its `board.yaml` and its `pill_software_renderer.yaml`.
- `modules/extensions/rendering/pill_software_renderer/modules/profile/src/lib.rs` - `pill_software_renderer_profile`: `RenderProfile`, `Fallback`, `UnsupportedPolicy` and the check's decision.
- `modules/extensions/rendering/pill_software_renderer/modules/runtime/src/settings.rs` - the renderer's own settings, which every board file and project writes.
- `modules/extensions/rendering/pill_rendering_core/modules/runtime/shader_translator/src/check.rs` and `src/main.rs` - `pill_shader_check`: the scan of the project and the command.
- `modules/hosting/pill_player/src/static_project.rs` - `StaticRenderProfile`, how the bundle carries the render profile.
- `modules/hosting/pill_player/src/panel_rendering.rs` - applying the render profile when the renderer attaches to the panel.
- `examples/cube_esp32/` - a project with one build per board, and the steps to set up ESP-IDF and flash a board.
- [Build configurations (user guide)](../../user_guide/advanced/build_configurations.md) - how to pick and run a build configuration.
- [Project settings inside the engine](project_settings.md) - build targets, the settings resolution and the values a shipped build bakes.
