# Frontends

## Summary

A frontend is the executable that runs a project on one platform. It owns that platform's events and main loop, and every update it asks the rest of Pill to run the project.

Pill has five frontends: `pill_standalone` for Windows, Linux and macOS, on a desktop or a server; `pill_web` for the web; `pill_web_editor` for the web editor; `pill_editor` for the desktop editor; and `pill_embedded` for a microcontroller board.

## At a glance

| Frontend          | Runs on               | Modes                         | Window                     |
| ----------------- | --------------------- | ----------------------------- | -------------------------- |
| `pill_standalone` | Desktop or server     | Development or shipping       | Headless or windowed       |
| `pill_web`        | Web browser           | Shipping only (no hot reload) | A canvas on the page       |
| `pill_web_editor` | Web browser           | Shipping only (no hot reload) | Two stacked canvases       |
| `pill_editor`     | Desktop               | Development only              | The editor's own windows   |
| `pill_embedded`   | Microcontroller board | Shipping only (no hot reload) | A board display, or headless |

```
        frontend  (window or display, events, main loop)
            │
            │  every update: "run one update", and any input
            ▼
   host (development mode)  or  player (shipping mode)
```

## Why does Pill have frontends?

Frontends keep everything platform-specific out of the engine.

A program under an operating system, a page in a browser and a microcontroller board need completely different main loops. Under an operating system, the program runs its own loop and asks the operating system for events, with a window on a desktop or headless on a server. In a browser, the page owns the loop and the program only gets control back between animation frames. On a board, the program runs its own loop and paces it, because the board has no window system to hand the loop to.

If the engine handled this itself, every part of it would need to know which platform it runs on. Instead, the engine and the player know nothing about windows, browsers or boards. Each frontend handles its own platform and talks to the rest of Pill through one small interface.

## How does a frontend drive Pill?

A frontend talks to Pill only through an interface called `FrameDriver`. Every main loop makes these requests:

| Request                | What it does                                                      |
| ---------------------- | ----------------------------------------------------------------- |
| `run_frame`            | Run one update of the project.                                    |
| `push_input`           | Hand over a keyboard, mouse or gamepad event for the next update. |
| `take_rumble_requests` | Collect the gamepad vibrations the project asked for.             |
| `set_surface_camera`   | Choose the camera a window draws through, or clear that choice.   |

A frontend that draws uses a second interface on top, `WindowedFrameDriver`, which exists only in builds with the `rendering` feature. It adds the requests that need a renderer: `attach_surface` and `detach_surface` to start and stop drawing into another window, `resize_surface` when a window changes size, and `set_surface_viewport` and `set_surface_ready`.

The two interfaces are separate because a headless driver has no renderer, so it does not implement `WindowedFrameDriver`. If these requests were on `FrameDriver`, a headless driver would need versions that do nothing, and a windowed frontend that forgot to forward a resize would get no error.

The frontend doesn't care what is behind the interface. In development mode it is the development host (see [Hosting](../../levels/hosting/hosting.md)). In shipping mode it is the player directly. This is what lets one main loop serve both modes.

> **Example:** you run `pill_standalone` windowed and press the space key.
>
> 1. The operating system sends a key event to the frontend's window.
> 2. The frontend translates it into the engine's own input event and calls `push_input`.
> 3. The window asks for a redraw, so the frontend calls `run_frame`.
> 4. During that update, the project's systems see the key press.
> 5. The renderer draws the result into the window.

## How does `pill_standalone` work?

`pill_standalone` is the executable for Windows, Linux and macOS, and the only frontend that works in both modes. It runs on a desktop with a window, or headless on a machine with no display at all, such as a server. It owns the process: the main loop, the window when there is one, logging and the one final error report. It contains no project code and no graphics code of its own.

It has two main loops: a headless one, and a windowed one built on the `winit` window library. A build compiles exactly one of them, and each is written once, against `FrameDriver`.

Only one file, `posture.rs`, knows which mode the executable was built in. It picks what sits behind `FrameDriver`:

| Loop     | Development mode | Shipping mode      |
| -------- | ---------------- | ------------------ |
| Headless | `DevHost`        | `Runtime`          |
| Windowed | `RenderingHost`  | `RenderingRuntime` |

`DevHost` and `RenderingHost` are the development host's types. `Runtime` and `RenderingRuntime` are the player's: the crate is called `pill_player`, but its types kept their original names.

The renderer is attached by the host or the player and lives in its own module. What a shipping-mode build of `pill_standalone` produces is in [Standalone builds](standalone_target.md).

### What happens before the main loop starts?

Five steps, in this order. Each step is there so that the steps after it can fail safely.

1. **Install the report handler**, so anything that fails afterwards can be reported.
2. **Set up logging.** Logs go to the console, and also to a file when `ECS_LOG_DIR` names a folder. A logging failure only prints a warning, because it must never stop the project from running.
3. **In shipping mode, log what the executable declared.** Its components and systems registered before `main` started, so the counts are already known.
4. **Find the project.** Development mode reads `PROJECT_PATH` and the project's `project_settings.yaml`. Shipping mode asks the generated bundle, which already names the project and its extensions.
5. **Run the main loop**, then turn the failure it ended with, if any, into one formatted report.

### How does a headless run work?

It runs one update after another until the process is stopped.

There is no window, so there is no input, no resize and no redraw request: the loop simply calls `run_frame` again. The player logs the update statistics itself every few seconds. A headless update cannot fail, because both headless drivers use `Infallible` as their error type. So only the setup can end a headless run with an error, and once it is running, it never exits on its own.

### How does a windowed run start?

In four steps, ordered so that nobody ever sees an empty or white window:

1. **Set the project up before any window exists.** The first development launch compiles the project, which takes tens of seconds. A window created first would show an empty surface for that whole time.
2. **Create the window hidden.** `winit` offers no way to set a window's background color, so a window shown too early shows the operating system's white default.
3. **Attach the renderer** to that window. The project is already running, so the renderer draws a live world from its first update.
4. **Draw one update while the window is still hidden, then show it.** The window opens with a real picture in it.

After that, the frontend translates every window event into the engine's own input events and hands them over: keys and mouse buttons, raw mouse motion and resizes. Gamepads are polled before every update. A redraw request runs one update, plays the gamepad vibrations the project asked for, and asks for the next redraw.

> **Example:** you run `pill.py run examples/cube/cube_rust` in development mode. For the first tens of seconds the host compiles the project, and no window is on screen. Then the window appears, already showing the cube, and the log says `First frame presented; window shown`.

### What happens when a run fails?

The failure is reported where it happens, and returned only after the main loop has stopped.

A run can end with one of three failures: a host failure, a renderer failure, or a window failure (the event loop or the window could not be created). Each one passes the original error through unchanged, so the final report shows the original cause and not a summary of it.

The windowed teardown is placed between two log lines, `Shutting down` and `Shutdown complete`. A crash during the teardown leaves the first line without the second.

::: details Why is the failure reported before the teardown?
Because of development mode. Ending the run drops the world, and dropping it runs code that lives in the project's DLLs. If that code crashes, the process ends before a report printed afterwards could reach the console. So the loop logs the whole chain of causes first, keeps the error, and only then tears down.
:::

## How does `pill_web` work?

`pill_web` runs a project in a browser, on WebGPU. It works like shipping mode: the project is compiled in, and there is no hot reload and no C#.

Three things differ from `pill_standalone`, all because a browser only makes progress once control returns to it:

| What            | `pill_standalone`           | `pill_web`                                                                |
| --------------- | --------------------------- | ------------------------------------------------------------------------- |
| Main loop       | the program runs it         | handed to the browser (`spawn_app`); one update per browser animation frame |
| Renderer attach | done before the loop starts | runs in the background; updates start once it has finished                |
| Assets          | packed into the executable  | downloaded beside the page before the project starts                      |

Nothing else changes: the same `FrameDriver` runs the project, and the same player sits behind it.

> **Example:** you open the project's page.
>
> 1. The page loads the WebAssembly module and calls its start function.
> 2. Logging starts, and from then on a panic prints a readable message in the browser's console.
> 3. The asset pack is downloaded and mounted, when the build has one.
> 4. The project is set up from the bundle, with no development host.
> 5. A `winit` window is put on the canvas, and the canvas is focused.
> 6. The renderer attaches, and updates begin.

The web editor is its own frontend crate, `pill_web_editor`, the counterpart of `pill_editor` the way `pill_web` is the counterpart of `pill_standalone`. How a web build is made, and what its output folder holds, is in [Web builds](web_target.md).

### How does one update reach the project?

Each browser animation frame runs exactly one update, and only once the renderer is attached.

The main loop is handed to the browser once, because a browser runs the program only between its own tasks. A program that ran a loop of its own would never give control back to the page. So the loop runs on redraw requests: one update runs, then the frontend asks the browser for the next animation frame.

Input goes through `pill_input` and `push_input`, as in `pill_standalone`. Input that arrives before the renderer is attached has no project to go to, and is dropped. A failed update is reported once, and the page asks for no further update, so the console does not repeat the same error every animation frame.

::: details What changes because a canvas is not a window the program owns?
- **The canvas is focused at start**, through JavaScript's `focus` with `preventScroll`, so keys reach the project without a click. A plain `focus` would scroll the canvas into view and cancel a smooth scroll already in progress.
- **The renderer may attach before `winit` has measured the canvas.** WebGPU refuses a surface of zero size, so the attach uses the canvas's size on the page, and the measured size is applied once the attach has finished.
:::

A project that draws with the software renderer gets one more step: after each update, `pill_web` puts the renderer's display frame on the canvas. [Which renderer does a page draw with?](web_target.md#which-renderer-does-a-page-draw-with) describes it.

## How does `pill_embedded` work?

`pill_embedded` runs a shipping-mode project on a microcontroller board, on top of the board's SDK. ESP-IDF is the only SDK today, and the program built for it is `espidf`. The project, its extensions and its assets, plus the renderer when the `rendering` feature is on, are linked into one image, which is flashed onto the board.

It differs from `pill_standalone` in what a board does not have:

- **No window.** The renderer is attached to the display the project registered, without a window. The software renderer draws each update and hands the finished picture, a **display frame**, to that display. A project that registers no display runs headless.
- **No input.** The frontend hands the player no input events. A project that needs a button reads it itself.
- **No development mode.** There is no hot reload, no hot patch and no editor, so the image only ever runs shipping code.
- **Its own main loop.** After each update, the loop sleeps for what is left of a 60 frames per second budget. It always sleeps at least one FreeRTOS tick, even when an update ran over budget, so the idle task gets to run and reset the watchdog.

A failed update is logged and the loop continues. A failed start prints its report once and then sleeps forever, because returning from `main` would restart the board.

::: details How is the crate organized?
The shared run in `src/lib.rs` does the start-up, the check that the image declared components and systems, the display attach (when the `rendering` feature is on) and the update loop. Each SDK adds one program under `src/bin/` that supplies what only that SDK knows: the entry point, the worker pool, the frame pacing, and the free heap and float cost measurements.

The crate is its own Cargo workspace, outside the host workspace, because its only code needs an embedded SDK and no host build may resolve one.
:::

For the full description, see [Embedded builds](embedded_target.md).

## Where does `pill_editor` fit?

`pill_editor` is a frontend too. It owns a `winit` main loop and drives the development host, so it exists only in development mode.

Unlike `pill_standalone`, it has graphics code of its own: it draws the editor's interface with its own GPU device, and places the project's views in child windows. It is covered in [Editor](../../editor/editor.md).

## How is input shared between frontends?

Every frontend except `pill_embedded` uses `winit`, so the translation from `winit` events to the engine's input events lives in one shared crate, `pill_input`.

The engine defines what an input event is, but it never sees `winit` itself. Each frontend that has input receives its platform's events, translates them through `pill_input` and hands them over with `push_input`.

Gamepads are the exception. Only `pill_standalone` polls gamepads and plays the vibrations a project requests. The web frontends and the editor forward window input only. `pill_embedded` has no input to forward and pushes nothing.

## What can only `pill_standalone` do in development mode?

In development mode, a windowed `pill_standalone` offers one test helper, switched on with an environment variable:

- `PILL_SECOND_VIEW=1` opens a second window, surface 1, that the renderer also draws into through a second camera. `PILL_SECOND_VIEW_SECONDS` closes it after that many seconds.

## Configuration

**Running with `pill.py`**, from the repository root. `pill.py run` reads the project's settings and adds the window itself when the project enables a renderer.

```powershell
python devops/tools/pill.py run examples/cube/cube_rust              # development mode, windowed when the project enables a renderer
python devops/tools/pill.py run examples/cube/cube_rust --headless   # development mode, headless
python devops/tools/pill.py run examples/cube/cube_rust --web        # web page
```
```cmd
REM development mode, windowed when the project enables a renderer
python devops/tools/pill.py run examples/cube/cube_rust
REM development mode, headless
python devops/tools/pill.py run examples/cube/cube_rust --headless
REM web page
python devops/tools/pill.py run examples/cube/cube_rust --web
```
```bash
python devops/tools/pill.py run examples/cube/cube_rust              # development mode, windowed when the project enables a renderer
python devops/tools/pill.py run examples/cube/cube_rust --headless   # development mode, headless
python devops/tools/pill.py run examples/cube/cube_rust --web        # web page
```

**Running with `cargo`**, from `modules/` with `PROJECT_PATH` set. This starts the same frontend directly, and it is headless unless `--features rendering` is added.

```powershell
cd modules
$env:PROJECT_PATH = "../examples/cube/cube_rust"
cargo run --package pill_standalone                        # headless, development mode
cargo run --package pill_standalone --features rendering   # windowed, development mode
```
```cmd
cd modules
set PROJECT_PATH=../examples/cube/cube_rust
REM headless, development mode
cargo run --package pill_standalone
REM windowed, development mode
cargo run --package pill_standalone --features rendering
```
```bash
cd modules
export PROJECT_PATH="../examples/cube/cube_rust"
cargo run --package pill_standalone                        # headless, development mode
cargo run --package pill_standalone --features rendering   # windowed, development mode
```

An embedded build needs ESP-IDF 5.1.3 with its environment exported in the same shell, and the espup `esp` toolchain, so it has no `cargo run` line here. [Embedded builds](embedded_target.md) covers the setup, the build command and the flash step.

Shipping mode is covered in [Build configurations](../build_configurations.md). What a shipping-mode build produces for each place a project runs is in [Standalone builds](standalone_target.md), [Web builds](web_target.md) and [Embedded builds](embedded_target.md).

**Features.** `modules/frontends/pill_standalone/Cargo.toml` has `development` and `shipping`, exactly one per build, plus `rendering`, `profiling`, `profiling-fine`, `metrics` and `dev-logs`. Hot reload, hot patching and asset hot reload are switched in the project's `host:` settings, not by features. The build script refuses `development` in every Cargo profile except `debug`, so a build in any other profile is always a shipping-mode build. A shipping-mode build names the package instead of building the whole workspace; [What does Pill refuse?](../build_configurations.md#what-does-pill-refuse) explains why.

**Environment variables.** `PROJECT_PATH` names the project a development-mode run builds and runs, `ECS_LOG_DIR` also writes the log to a file, and `PILL_SECOND_VIEW` opens the second window described in [What can only `pill_standalone` do in development mode?](#what-can-only-pill-standalone-do-in-development-mode). [Environment variables](../environment_variables.md) describes each one and the values it accepts.

**Code:**

- `modules/frontends/pill_standalone/src/main.rs`: start-up, logging and the final error report.
- `modules/frontends/pill_standalone/src/posture.rs`: a mode's implementation in code (its **posture**), and the one file that picks the driver.
- `modules/frontends/pill_standalone/src/headless_standalone.rs` and `windowed_standalone.rs`: the headless and the windowed main loop; a build compiles one of them.
- `modules/frontends/pill_standalone/src/error.rs`: the three failures a run can end with.
- `modules/frontends/pill_standalone/build.rs`: the refusal of `development` outside `debug`, and the `std` DLL a development build needs beside it.
- `modules/frontends/pill_web/src/lib.rs`: the web frontend: start-up, the asset pack download and the update loop.
- `modules/frontends/pill_web/src/canvas_presenter.rs`: how the software renderer's display frames reach the canvas.
- `modules/frontends/pill_embedded/src/lib.rs`: the shared embedded run: start-up, display attach and the update loop.
- `modules/frontends/pill_embedded/src/bin/espidf_target.rs`: the ESP-IDF entry point, worker pool, frame pacing and heap probe.
- `modules/frontends/pill_embedded/res/board_configs/`: one folder per supported board.
- `modules/frontends/pill_input/`: input translation and gamepads.
- `modules/editor/pill_editor/`: the editor frontend.
- `modules/hosting/pill_player/src/runtime.rs`: the `FrameDriver` and `WindowedFrameDriver` interfaces.
