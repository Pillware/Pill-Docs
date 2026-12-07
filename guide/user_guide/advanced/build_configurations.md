# Build configurations

## Summary

Pill builds your project in one of two modes:
- **Development mode** is for working on the project: it rebuilds and reloads your code while the project keeps running.  
- **Shipping mode** is for handing the project over: everything is compiled into one optimized program that never reloads. A shipped program runs on a computer, in a browser, or on a microcontroller board.  

Three more choices, made separately, decide:
- How optimized the code is
- Whether there is a window
- How C# code is compiled (if your project is using C#)

## At a glance

Every build makes one choice on each of four questions, called the **build axes**. The choices one build made together are its **build configuration**.

| Build axis              | Values                                                                            | Picked by                                             |
| ----------------------- | --------------------------------------------------------------------------------- | ----------------------------------------------------- |
| Mode                    | development, shipping                                                             | the command you run: `pill.py run` or `pill.py build` |
| Rust compiler profile   | `debug`, `development-optimized`, `release`, `release-fast`, `release-with-debug` | `--profile`                                           |
| Window                  | headless, windowed                                                                | the `rendering` feature                               |
| .NET configuration (C#) | `Release`, `Debug`                                                                | `PILL_CSHARP_CONFIGURATION`                           |

> **Example:** `python devops/tools/pill.py run examples/my_project`, for a project that enables a renderer, is development mode, the `debug` profile, windowed, and `Release` for C#. That is the configuration you use most of the time.

## What is the difference between development and shipping mode?

Development mode lets you change the project while it runs. Shipping mode gives you a fast, self-contained program to hand to other people.

| Question                                | Development mode                                             | Shipping mode                                   |
| --------------------------------------- | ------------------------------------------------------------ | ----------------------------------------------- |
| What is it for?                         | working on the project                                       | handing the project over                        |
| Hot reload and hot patch                | yes                                                          | no                                              |
| How is the code built?                  | the engine, each extension and the project are separate DLLs | everything in one program                       |
| Where does it run?                      | on your computer                                             | on a computer, in a browser, or on a board      |
| Where do assets come from?              | the files under `res`, read and watched live                 | an asset pack built into the program            |
| Where do settings come from?            | `project_settings.yaml`, read while the project runs         | the values the build baked into the program     |
| Does it need the source and Rust tools? | yes, the host builds your code when it starts                | no                                              |
| Rust profiles                           | `debug`, `development-optimized`                             | `release`, `release-fast`, `release-with-debug` |
| How do I start it?                      | `python devops/tools/pill.py run <project>`                  | `python devops/tools/pill.py build <project>`   |

The two modes run the same project code. You do not change your project to ship it.

## How do I run my project in development mode?

Run `pill.py run` with your project's folder. It starts the development host, which builds your project and its extensions, loads them, and watches them for changes.

```powershell
python devops/tools/pill.py run examples/my_project              # windowed, if the project enables a renderer
python devops/tools/pill.py run examples/my_project --headless   # no window
```
```cmd
REM windowed, if the project enables a renderer
python devops/tools/pill.py run examples/my_project
REM no window
python devops/tools/pill.py run examples/my_project --headless
```
```bash
python devops/tools/pill.py run examples/my_project              # windowed, if the project enables a renderer
python devops/tools/pill.py run examples/my_project --headless   # no window
```

The project path names the folder that holds `project_settings.yaml`, and for a C# project also the `.csproj`. It can be relative to the folder you are in or to the repository root.

`pill.py run` starts the standalone frontend with `cargo run`. Add `--print-command` to see that command without running it. You can also run the frontend yourself from the `modules/` folder, which is how you pick a Rust profile for a development run:

```powershell
cd modules
$env:PROJECT_PATH = "../examples/my_project"
cargo run --package pill_standalone                        # headless
cargo run --package pill_standalone --features rendering   # windowed
```
```cmd
cd modules
set PROJECT_PATH=../examples/my_project
REM headless
cargo run --package pill_standalone
REM windowed
cargo run --package pill_standalone --features rendering
```
```bash
cd modules
export PROJECT_PATH="../examples/my_project"
cargo run --package pill_standalone                        # headless
cargo run --package pill_standalone --features rendering   # windowed
```

`--editor` starts the editor (`pill_editor`) instead of the project alone. The editor also runs in development mode, and it is never part of a shipped project.

## How do I build my project for shipping?

Run `pill.py build` with your project's folder. Do not use `cargo build --release`: it fails, because the development settings in the workspace cannot be combined with a release build.

```powershell
python devops/tools/pill.py build examples/my_project --features rendering                # windowed
python devops/tools/pill.py build examples/my_project                                      # no window
python devops/tools/pill.py build examples/my_project --features rendering --csharp-aot   # C# project as NativeAOT
```
```cmd
REM windowed
python devops/tools/pill.py build examples/my_project --features rendering
REM no window
python devops/tools/pill.py build examples/my_project
REM C# project as NativeAOT
python devops/tools/pill.py build examples/my_project --features rendering --csharp-aot
```
```bash
python devops/tools/pill.py build examples/my_project --features rendering                # windowed
python devops/tools/pill.py build examples/my_project                                      # no window
python devops/tools/pill.py build examples/my_project --features rendering --csharp-aot   # C# project as NativeAOT
```

Unlike `pill.py run`, a shipping build does not add the window for you. Without `--features rendering`, the shipped program runs headless.

> **Example:** you run `pill.py build examples/my_project --features rendering`. The build:
>
> 1. works out the project's settings, and stops if any of them is wrong
> 2. writes a small crate that lists your project and its extensions as ordinary dependencies, with those settings inside
> 3. packs your `res` folder, and every extension's `res`, into one asset pack
> 4. builds `pill_standalone` in shipping mode with the `release` profile
> 5. copies the result into `examples/my_project/build/<date>_<time>/`, with the license notices of the code inside it, and prints a report of what it built

The finished program reads its assets from the pack inside it, so you can copy the output folder anywhere. Files under `res/editor/` are never packed, because they only serve the editor.

The program also carries its settings inside it and never reads `project_settings.yaml`. To change a value, build again. To give one build its own values, see [How do I give a shipped build its own values?](project_settings.md#how-do-i-give-a-shipped-build-its-own-values)

**C# projects** ship in one of two ways:

| Option         | What you get                                                        | What the player needs |
| -------------- | ------------------------------------------------------------------- | --------------------- |
| default        | the executable plus your compiled C# assemblies beside it, which run on the player's own .NET | the .NET 10 runtime installed |
| `--csharp-aot` | one native library with your code and a trimmed .NET runtime inside, compiled ahead of time | nothing extra         |

Both kinds keep the C# files beside the executable, so you can copy the output folder to another computer.

## How do I build for the browser?

A Rust project can run on a page in a browser, using WebGPU. There are two commands, depending on what the page is for:

```powershell
python devops/tools/pill.py build examples/my_project --build-target web   # optimized, to hand over
python devops/tools/pill.py run examples/my_project --web                  # unoptimized, faster to build
```
```cmd
REM optimized, to hand over
python devops/tools/pill.py build examples/my_project --build-target web
REM unoptimized, faster to build
python devops/tools/pill.py run examples/my_project --web
```
```bash
python devops/tools/pill.py build examples/my_project --build-target web   # optimized, to hand over
python devops/tools/pill.py run examples/my_project --web                  # unoptimized, faster to build
```

`build` puts the page in the build's dated folder, `examples/my_project/build/<date>_<time>/`. `run --web` puts it in `examples/my_project/build/web/`. Serve that folder over HTTP and open it in the browser.

The optimized build ends with a size optimization that takes a while. Add `--no-wasm-opt` to `build` to skip it.

A browser build works like shipping mode: no hot reload, and the assets come from a pack. The pack sits next to the page instead of inside the program, because the browser downloads it separately. C# projects cannot run in the browser.

## How do I build for a board?

A board build is a shipping build for a microcontroller board, such as the ESP32-C6. It makes an image to flash onto the board instead of a program for your computer.

Name the build with `--build-target embedded.<name>`. The build target, under `build_target_overrides:` in `project_settings.yaml`, names the board and can change the renderer's values for it. See [How do I give a shipped build its own values?](project_settings.md#how-do-i-give-a-shipped-build-its-own-values)

```powershell
python devops/tools/pill.py build examples/cube_esp32/cube_esp32_rust --build-target embedded.c6                      # logs only
python devops/tools/pill.py build examples/cube_esp32/cube_esp32_rust --build-target embedded.c6 --features rendering # draws on the panel
```
```cmd
REM logs only
python devops/tools/pill.py build examples/cube_esp32/cube_esp32_rust --build-target embedded.c6
REM draws on the panel
python devops/tools/pill.py build examples/cube_esp32/cube_esp32_rust --build-target embedded.c6 --features rendering
```
```bash
python devops/tools/pill.py build examples/cube_esp32/cube_esp32_rust --build-target embedded.c6                      # logs only
python devops/tools/pill.py build examples/cube_esp32/cube_esp32_rust --build-target embedded.c6 --features rendering # draws on the panel
```

The build needs ESP-IDF 5.1.3 with its environment exported, and the espup `esp` Rust toolchain. `examples/cube_esp32/README.md` lists the setup steps.

Before it compiles, the build checks that the board can draw everything your project uses. Where it cannot, the build either draws it a simpler way and warns, or stops and says why. It also stops when the image does not fit the board's flash.

The build does not flash the board. It copies the image, the board's bootloader and its partition table into the build's dated folder, and the README gives the `espflash` command that flashes them. A board build uses the `release-embedded` profile. C# projects cannot run on a board.

## Which Rust profile should I use?

Use `debug` while you work, `development-optimized` when you measure performance during development, and `release` when you ship.

| Profile                 | Mode        | Optimized?     | Use it when                                            |
| ----------------------- | ----------- | -------------- | ------------------------------------------------------ |
| `debug`                 | development | no             | you write and debug code; builds are fastest           |
| `development-optimized` | development | yes            | you profile or measure speed and still want hot reload |
| `release`               | shipping    | yes, for size  | you ship the project (the default of `pill.py build`)  |
| `release-fast`          | shipping    | yes, for speed | you ship and speed matters more than file size         |
| `release-with-debug`    | shipping    | yes            | you need to debug a crash in a shipped build           |

An unoptimized `debug` build can be 10 to 50 times slower than an optimized one. Its timings show which parts are slow compared to each other, but not how fast the shipped project will be.

`pill.py build` takes `--profile`. `pill.py run` accepts it but ignores it, so pick a development profile with `cargo run` from the `modules/` folder, with `PROJECT_PATH` set as shown above:

```powershell
python devops/tools/pill.py build examples/my_project --features rendering --profile release-fast
cargo run --package pill_standalone --profile development-optimized --features rendering
```
```cmd
python devops/tools/pill.py build examples/my_project --features rendering --profile release-fast
cargo run --package pill_standalone --profile development-optimized --features rendering
```
```bash
python devops/tools/pill.py build examples/my_project --features rendering --profile release-fast
cargo run --package pill_standalone --profile development-optimized --features rendering
```

The first build in a new profile compiles everything again, so it takes a while.

## Should I run headless or windowed?

Run windowed to see your project. Run headless to test logic without a window or a GPU.

`pill.py run` runs windowed when your project enables a renderer, and `--headless` turns the window off. `cargo run` and `pill.py build` are windowed only with `--features rendering`.

A headless run still loads your project, its extensions and the renderer's data, such as its components and assets. It only leaves out the window and the GPU renderer. That makes headless runs useful for automated tests and for machines without a graphics card.

## What is the .NET configuration for?

It decides whether your C# code is compiled with optimizations. It only matters for C# projects.

By default C# code is built in `Release`. Set `PILL_CSHARP_CONFIGURATION=Debug` when you want to step through your C# code in a debugger and see its local variables. Add `PILL_WAIT_FOR_MANAGED_DEBUGGER=1` to make the project wait until the debugger is attached.

```powershell
$env:PILL_CSHARP_CONFIGURATION = "Debug"
$env:PILL_WAIT_FOR_MANAGED_DEBUGGER = "1"
```
```cmd
set PILL_CSHARP_CONFIGURATION=Debug
set PILL_WAIT_FOR_MANAGED_DEBUGGER=1
```
```bash
export PILL_CSHARP_CONFIGURATION="Debug"
export PILL_WAIT_FOR_MANAGED_DEBUGGER="1"
```

A shipping build always compiles C# in `Release`.

## Which options can I pass?

`pill.py` has three commands: `run`, `build` and `settings`. Each takes your project's folder, then any of these options:

| Option                                | Used by                    | What it does                                                                                   |
| ------------------------------------- | -------------------------- | ---------------------------------------------------------------------------------------------- |
| `--build-target <frontend>[.<name>]`  | `build`, `settings`        | Which build: `standalone` (the default), `web`, or `embedded.<name>` for a board               |
| `--headless`                          | `run`                      | Runs without a window                                                                          |
| `--editor`                            | `run`                      | Starts the editor instead of the project alone                                                 |
| `--web`                               | `run`                      | Builds the unoptimized browser page into `build/web/`                                          |
| `--features <list>`                   | `build`                    | Turns on cargo features, such as `rendering` for a window                                      |
| `--profile <name>`                    | `build`                    | The Rust profile; see [Which Rust profile should I use?](#which-rust-profile-should-i-use)     |
| `--csharp-aot`                        | `build`                    | Ships a C# project as NativeAOT                                                                |
| `--no-wasm-opt`                       | `build` for the browser    | Skips the final size optimization                                                              |
| `--analyze-size`                      | `build`                    | Prints how much space each part of the program takes; the breakdown by crate needs `cargo-bloat` (`cargo install cargo-bloat`) |
| `--local_project_settings`            | `run`, `build`, `settings` | Also reads your `project_settings.local.yaml`, which `build` and `settings` leave out otherwise |
| `--print-command`                     | `run`, `build`             | Prints the command instead of running it                                                       |
| `--timings`, `-p`, `--release`        | `build`                    | Passed to cargo unchanged                                                                      |

A command accepts the other commands' options without complaint, and ignores them. `pill.py build --web` builds a program for your computer, not a page; the browser build is `--build-target web`.

## What does each command run underneath?

`pill.py` works out what your project needs, then runs cargo for you. Knowing the cargo command helps when you read a build log or want to run one step by hand.

| You run                                              | It runs, simplified                                                                              |
| ---------------------------------------------------- | ------------------------------------------------------------------------------------------------ |
| `pill.py run <project>`                              | `cargo run -p pill_standalone --features rendering`, from `modules/`, with `PROJECT_PATH` set    |
| `pill.py run <project> --headless`                   | the same, without `--features rendering`                                                         |
| `pill.py run <project> --editor`                     | `cargo run -p pill_editor --features rendering`                                                  |
| `pill.py build <project>`                            | `cargo build --release --package pill_standalone --no-default-features --features shipping`      |
| `pill.py build <project> --build-target embedded.c6` | `cargo +esp build` of `pill_embedded` for the board, in the `release-embedded` profile           |
| `pill.py build <project> --build-target web`         | `wasm-pack build --release`, which runs cargo for the browser                                    |
| `pill.py run <project> --web`                        | `wasm-pack build --dev`                                                                          |

`--features` and `--profile` go straight onto the cargo command. `--csharp-aot` changes the `dotnet` command that builds your C# code, not the cargo one.

`pill.py build` does more than its cargo command. First it works out and bakes your settings, writes the shipping crate, and for a C# project builds your C# code with `dotnet`. It also clears `RUSTFLAGS`, which a release build needs. So a `cargo build` line copied from `--print-command` does not make a shipping program by itself: use `pill.py build` to ship.

The `cargo run` line of `pill.py run` does work by hand. To see it, add `--print-command`:

```powershell
python devops/tools/pill.py run examples/cube/cube_rust --print-command
```
```cmd
python devops/tools/pill.py run examples/cube/cube_rust --print-command
```
```bash
python devops/tools/pill.py run examples/cube/cube_rust --print-command
```

It prints:

```text
PROJECT_PATH=D:\Programming\Pill\examples\cube\cube_rust cargo run -p pill_standalone --features rendering
```

Run that line from the `modules/` folder. The `PROJECT_PATH=… cargo run` form works in bash; in PowerShell or cmd, set `PROJECT_PATH` first, as [How do I run my project in development mode?](#how-do-i-run-my-project-in-development-mode) shows.

[Which cargo commands run underneath?](../../engine_guide/other/build_configurations.md#which-cargo-commands-run-underneath) in the engine guide has every command in full, with its folder and environment.

## What can I not combine?

Pill refuses combinations that cannot work, and tells you why when it does.

- **Development mode with a `release` profile.** Development mode needs separate DLLs, and the `release` profiles link everything into one file. Use `development-optimized` for a fast development build.
- **Both modes at once, or neither.** `pill_standalone` refuses to compile with both the `development` and `shipping` features, or with neither of them.
- **The editor in shipping mode.** The editor is a development tool and is never built for shipping, so `pill.py build --editor` is refused.
- **C# in the browser or on a board.** Those builds support Rust projects only.
- **A build named by cargo's `--target`.** `pill.py` refuses it. Name the build with `--build-target` instead; a board build takes its target triple from the board.

## Where is this in the code?

- `devops/tools/pill.py` - the `run`, `build` and `settings` commands.
- `devops/core/run.py` - the development run behind `pill.py run`.
- `devops/core/build.py` - the shipping build behind `pill.py build`, for a computer and for a board.
- `devops/core/web.py` - the browser build.
- `modules/frontends/pill_standalone/Cargo.toml` - the `development`, `shipping` and `rendering` features.
- `modules/Cargo.toml` - the Rust profiles.
- `examples/cube_esp32/` - a project that builds for several boards, and the steps to set up a board.
- [Project settings](project_settings.md) - build targets, and the values a shipped build carries.
- [Build configurations inside the engine](../../engine_guide/other/build_configurations.md) - how the build configurations work inside the engine.
