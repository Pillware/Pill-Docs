# Embedded device builds

## Summary

An **embedded device build** turns a project into an image for an embedded device, such as an ESP32-C6, which you then flash onto the embedded device. On the embedded device, the image runs the project through the embedded device frontend, `pill_embedded`, on top of Espressif's ESP-IDF SDK, and the software renderer draws each update on the small display the project wired to the embedded device.

`pill.py build <project> --build-target embedded_device.<name>` makes one. The build target names the embedded device config, and the embedded device config folder in the engine supplies everything that differs between embedded device configs: the target triple, the chip, the SDK settings, the flash layout and the software renderer config.

This page starts with what a project needs and how to build, flash and watch it, then explains each part of the build and of the run. How the software renderer draws, and how a software renderer config and the capability check decide what an embedded device may draw, are both in [The software renderer](../../rendering/software_renderer.md#what-is-a-software-renderer-config).

## At a glance

```text
 pill.py build <project> --build-target embedded_device.esp32_c6 --features rendering
   │
   ├─ settings resolver ──── embedded_device.esp32_c6 names the embedded device config esp32_c6_devkitc_1_n8:
   │                         its triple, its chip and its software renderer config
   ├─ capability check ───── can this embedded device draw the project? degrade with a warning, or stop
   ├─ shipping bundle ────── the project, its extensions, the software renderer,
   │                         the baked settings and the asset pack
   ├─ ESP-IDF settings ───── the shared settings, then the embedded device's own, and its flash layout
   ├─ cargo +esp build ───── pill_embedded, for riscv32imac-esp-espidf
   └─ size check, copy ───── build/<date>/: the .elf image, bootloader.bin, partition-table.bin
                                        │
                                        │ espflash, by hand
                                        ▼
 on the embedded device:  ESP-IDF ─► pill_embedded ─► the player ─► the software renderer ─► the project's display
```

| Property                | Embedded device build                                                                        |
| ----------------------- | ------------------------------------------------------------------------------------- |
| Command                 | `pill.py build <project> --build-target embedded_device.<name>`                              |
| Frontend                | `pill_embedded`, its own Cargo workspace, with the `espidf` feature                   |
| Embedded device configs        | ESP32-C6 and ESP32-S3 embedded devices, one folder each                                         |
| Cargo config           | `release-embedded-device`: `release` plus `panic = "abort"`                                  |
| Toolchain               | the espup `esp` toolchain, with the standard library built from source                |
| Output                  | `<build_binary_name>.elf`, `bootloader.bin`, `partition-table.bin` and the layout CSV |
| Assets                  | one asset pack inside the image                                                       |
| Renderer                | the software renderer, linked only with `--features rendering`                        |
| Input                   | none                                                                                  |
| C# projects, hot reload | no                                                                                    |

## Why is an embedded device different from a desktop or a server?

Because almost everything a standalone build takes for granted is missing on an embedded device:

| A desktop or a server has                      | An ESP32 embedded device has                                                           | So an embedded device build                                                   |
| ---------------------------------------------- | ---------------------------------------------------------------------------- | ---------------------------------------------------------------------- |
| an operating system, with windows on a desktop | FreeRTOS inside ESP-IDF, and a display the project wires up                  | draws through a display output the project registers, with no window   |
| a GPU, on most desktops                        | no graphics hardware                                                         | links the software renderer, which draws on the processor              |
| gigabytes of memory                            | a few hundred kilobytes of RAM, plus PSRAM on some embedded devices                    | follows a software renderer config that caps what the renderer may allocate      |
| a floating point unit                          | none on the ESP32-C6: each float operation is a call into a software routine | shades cheaply by default, and logs what one float operation costs     |
| an installed Rust standard library             | no prebuilt standard library for its target triples                          | builds the standard library from source with the espup `esp` toolchain |
| a disk the program reads from                  | flash, written once by a flashing tool                                       | packs the assets into the image                                        |

The build is still a shipping-mode build: it uses the same settings resolver, the same bundle generator and the same player as a standalone build. Only the frontend, the toolchain, the SDK settings and the output change.

## What does a project need to run on an embedded device?

Four things. The first two are settings; the last two are code only the project can write, because only the project knows which display it uses and how it is wired.

1. **The software renderer.** The project enables `pill_rendering` and `pill_software_renderer` under `modules:`. An embedded device build that links a renderer not written for the embedded device stops before cargo runs; see [Which renderer may an embedded device use?](../../rendering/renderers_split.md#which-renderer-may-an-embedded-device-use).
2. **A build target that names the embedded device config**, under `build_target_overrides.embedded_device`, either in the target itself or in the frontend's `general` overlay. The target can also change the renderer's choices for that embedded device config, such as `default_shading_method` or `max_resolution`.
3. **A display driver.** A type that implements `DisplayOutput` from the renderer contract and sends each finished picture, a **display frame**, to the display. The project inserts it into the world as a `DisplayOutputSlot` resource from its `init`. Without one, the image runs headless.
4. **The display's wiring per embedded device config**, when the project supports several embedded device configs. The build writes the target's embedded device config into `PILL_EMBEDDED_DEVICE_CONFIG`, which `build.rs` reads.

> **Example:** `examples/cube_esp32/cube_esp32_rust` draws a spinning cube on an ST7789 display over SPI.
>
> - `project_settings.yaml` enables the two rendering modules and declares one build target per embedded device config: `esp32_c6`, `esp32_c6_xiao`, `esp32_s3`, `esp32_s3_psram` and a few variants. Each target names its embedded device config with `device.embedded_device` and raises `max_resolution` to the display's 240x280.
> - `src/st7789_display_driver.rs` implements `DisplayOutput` for the display. It is compiled only when the project's `rendering` feature is on and the target is ESP-IDF.
> - `src/lib.rs` builds the scene in its `init`, then starts the display and inserts `DisplayOutputSlot::new(display)`.
> - `build.rs` turns `PILL_EMBEDDED_DEVICE_CONFIG` into a `cfg` value such as `esp32_c6_xiao`, which selects that embedded device's pins and SPI clock in the driver. An embedded device config the project has no wiring for stops the build.

```yaml
build_target_overrides:
  embedded_device:
    targets:
      esp32_c6:
        device:
          embedded_device: esp32_c6_devkitc_1_n8
        modules:
          pill_software_renderer:
            max_resolution: [240, 280]
```

## How do I build an image and run it on an embedded device?

In three steps: build the image with `pill.py`, flash the copied files with `espflash`, and watch the embedded device's console. The build does not flash the embedded device itself.

::: warning Before the first build
- **Install ESP-IDF 5.1.3 and the espup `esp` toolchain.** `examples/cube_esp32/README.md` lists the setup steps. A newer ESP-IDF is not supported; see [Exceptions and limitations](#exceptions-and-limitations).
- **Export ESP-IDF's environment in the shell you build from.** Without `IDF_PATH`, the build stops before it builds anything and names the export.
- **From Git Bash, clear `MSYSTEM` before ESP-IDF's `export.bat`.** Git Bash sets `MSYSTEM` for every `cmd` it starts, and `export.bat` then exits without setting `IDF_PATH`.
:::

**1. Build the image.** `<esp-idf>` below is the folder ESP-IDF 5.1.3 is installed in. Without `--features rendering`, the image runs the project's systems and logs, but draws nothing; see [Why does `--features rendering` matter?](#why-does-features-rendering-matter).

```powershell
. "<esp-idf>/export.ps1"
python devops/tools/pill.py build examples/cube_esp32/cube_esp32_rust --build-target embedded_device.esp32_c6                      # logs only
python devops/tools/pill.py build examples/cube_esp32/cube_esp32_rust --build-target embedded_device.esp32_c6 --features rendering # draws on the display
```
```cmd
call "<esp-idf>/export.bat"
REM logs only
python devops/tools/pill.py build examples/cube_esp32/cube_esp32_rust --build-target embedded_device.esp32_c6
REM draws on the display
python devops/tools/pill.py build examples/cube_esp32/cube_esp32_rust --build-target embedded_device.esp32_c6 --features rendering
```
```bash
. "<esp-idf>/export.sh"
python devops/tools/pill.py build examples/cube_esp32/cube_esp32_rust --build-target embedded_device.esp32_c6                      # logs only
python devops/tools/pill.py build examples/cube_esp32/cube_esp32_rust --build-target embedded_device.esp32_c6 --features rendering # draws on the display
```

The build copies the image, `bootloader.bin`, `partition-table.bin` and the layout CSV to `<project>/build/<date>/`.

**2. Flash the image.** Flash the copied files with `espflash`, together with the bootloader and the partition table, so the embedded device runs the layout the build declared. Set `--chip`, `--flash-size` and `--port` for your embedded device. Erase an embedded device that has never run a Pill image once first, with `espflash erase-flash`.

```powershell
$env:BUNDLE = "examples/cube_esp32/cube_esp32_rust/build/<date>"
espflash flash --before default-reset --chip esp32c6 --port COM4 --flash-size 8mb --bootloader "$env:BUNDLE/bootloader.bin" --partition-table "$env:BUNDLE/memory_partitions_config.csv" --monitor --monitor-baud 921600 "$env:BUNDLE/CubeEsp32Rust.elf"
```
```cmd
set BUNDLE=examples/cube_esp32/cube_esp32_rust/build/<date>
espflash flash --before default-reset --chip esp32c6 --port COM4 --flash-size 8mb --bootloader "%BUNDLE%/bootloader.bin" --partition-table "%BUNDLE%/memory_partitions_config.csv" --monitor --monitor-baud 921600 "%BUNDLE%/CubeEsp32Rust.elf"
```
```bash
export BUNDLE="examples/cube_esp32/cube_esp32_rust/build/<date>"
espflash flash --before default-reset --chip esp32c6 --port /dev/ttyUSB0 --flash-size 8mb --bootloader "$BUNDLE/bootloader.bin" --partition-table "$BUNDLE/memory_partitions_config.csv" --monitor --monitor-baud 921600 "$BUNDLE/CubeEsp32Rust.elf"
```

**3. Watch it run.** `--monitor` keeps `espflash` on the embedded device's console after flashing. `--monitor-baud 921600` matches the DevKitC-1's console UART; the chip's boot ROM still prints its first lines at 115200, so they show as garbage. On the XIAO embedded devices the console is USB-Serial-JTAG, where the baud rate does not matter.

After ESP-IDF's boot log, these lines show that the image runs and draws:

| Line                                                                    | What it says                                                                   |
| ----------------------------------------------------------------------- | ------------------------------------------------------------------------------ |
| `[embedded_device] float arithmetic`                                           | the cost of one float multiply-add on this chip                                |
| `[display] renderer attached`                                           | the renderer exists, at the display's size and byte order                      |
| `[display] first frame presented`                                       | the first display frame that drew something, with its draw and hand-over times |
| `embedded device free heap low-water mark`                                     | the smallest free heap since start-up, every 300 updates                       |
| `[embedded_device] the project registered no display output; running headless` | the build has `rendering`, but the project inserted no `DisplayOutputSlot`     |

With `engine.frame_breakdown: true`, the console also gets a block every few seconds with each section's and each system's share of the frame, and `[display] draw stats` with the pixels the rasterizer visited, covered and wrote. [What if there is no Tracy at all?](../../other/profiling.md#what-if-there-is-no-tracy-at-all) describes the block.

## How is an embedded device build made?

`pill.py build` turns into an embedded device build when `--build-target` names the `embedded_device` frontend, usually as `embedded_device.<name>`. `devops/core/build.py` then runs these steps:

1. **Ask the settings resolver what the build is.** It answers with the embedded device config the target names, the triple and chip from that embedded device config's `embedded_device.yaml`, and the target's `device.flash_use_limit_percent`. The build writes the embedded device config's name into `PILL_EMBEDDED_DEVICE_CONFIG`. A target that names no embedded device config, neither itself nor in `embedded_device.general`, is refused here: without an embedded device config there is no triple to build for.
2. **Check the environment.** The build stops at once when no ESP-IDF environment is exported (`IDF_PATH`, or `ESP_IDF_PATH`). Without it, `esp-idf-sys` would download an ESP-IDF of its own and fail minutes later on its compiler version.
3. **Run the capability check.** It compares what the project draws with the embedded device config's software renderer config, takes the allowed fallbacks with a warning, and stops the build at anything else. See [What does the capability check do?](../../rendering/software_renderer.md#what-does-the-capability-check-do).
4. **Bake the settings and generate the shipping bundle**, as a standalone build does. The bundle also carries the build's whole software renderer config and the resolved plan; the renderer follows both on the embedded device, so each material draws at the shading method the check agreed to.
5. **Write the embedded device config's ESP-IDF settings** into one file, `pill-sdkconfig.defaults`; see [How are an embedded device config's settings chosen?](#how-are-an-embedded-device-config-s-settings-chosen).
6. **Build the image** with `cargo +esp build` of `pill_embedded`, from that crate's own folder.
7. **Check the image's size, then copy the output.** The build fails when the image does not fit, before anything is copied; see [How does the size check work?](#how-does-the-size-check-work). Otherwise the image, the bootloader, the partition table and the layout CSV go to `<project>/build/<date>/`.

[An embedded device build](../build_configurations.md#an-embedded-device-build) in the build configurations page shows the exact commands and environment variables.

::: details How does the cargo step differ from a standalone build?
In several ways, each one forced by the embedded device:

| What                  | Standalone build                             | Embedded device build                                                            | Why                                                                          |
| --------------------- | -------------------------------------------- | ------------------------------------------------------------------------- | ---------------------------------------------------------------------------- |
| Where cargo runs      | `modules/`                                   | `modules/frontends/pill_embedded/`                                        | the SDK crates must stay out of every host build                             |
| Toolchain             | the installed one                            | `cargo +esp`, with `-Zbuild-std=std,panic_abort`                          | no installed toolchain has a standard library for these triples              |
| Cargo config         | `release`                                    | `release-embedded-device`: `release` plus `panic = "abort"`                      | ESP-IDF has no unwinder                                                      |
| Chip                  | the build machine                            | `MCU` from the embedded device config's `embedded_device.yaml`, such as `esp32c6`                    | `riscv32imac-esp-espidf` fits several chips, so `esp-idf-sys` will not guess |
| Linker                | the host's                                   | `ldproxy`                                                                 | it rewrites the linker arguments ESP-IDF needs                               |
| Cargo's output folder | `<project>/build/build_meta/pill_build_data` | a short top-level folder, `<drive>:\p` by default                         | `esp-idf-sys` refuses an output path longer than 88 characters on Windows    |
| Copied files          | the executable                               | the `.elf` image, `bootloader.bin`, `partition-table.bin`, the layout CSV | a bare embedded device needs its bootloader and its flash layout to start              |
:::

::: details Why is `pill_embedded` its own workspace?
Because its only code needs the ESP-IDF SDK, and no host build may try to resolve it. `pill_embedded` depends on `esp-idf-sys`, whose build script runs ESP-IDF's own CMake build. A host build that reached it would fail inside that script, before anything could explain why. So `modules/` excludes the crate, and the crate declares a `[workspace]` of its own.

Cargo reads configs and patches only from a workspace's root, so the crate's manifest repeats two things the engine workspace also has: the `release-embedded-device` config, and the patched copy of `inventory` (see [Exceptions and limitations](#exceptions-and-limitations)).
:::

### Why does `--features rendering` matter?

Because without it the image draws nothing. On an embedded device build the flag turns on two features with the same name:

- **`pill_embedded`'s `rendering` feature**, which attaches the linked renderer to the display the project registered and hands it every display frame.
- **The project's own `rendering` feature**, when it declares one. In `cube_esp32_rust` it builds the scene and the display driver.

The flag also makes the bundle link the renderer. Without it, the image runs the project's systems and logs, but links no renderer and opens no display.

## How are an embedded device config's settings chosen?

Each embedded device config is a folder under `modules/frontends/pill_embedded/res/embedded_device_configs/`, and a build target's `device.embedded_device` names it. The folder holds four files:

| File                           | What it holds                                                                                      | Who reads it                                    |
| ------------------------------ | -------------------------------------------------------------------------------------------------- | ----------------------------------------------- |
| `embedded_device.yaml`                   | the target triple and the chip                                                                     | the settings resolver, then the build           |
| `sdk_config`                   | the embedded device config's ESP-IDF settings: flash size, console port, PSRAM                                      | the build, through `esp-idf-sys`                |
| `memory_partitions_config.csv` | the flash layout: one factory app partition, no over-the-air update slots                          | ESP-IDF, the size check, and the flashing tool  |
| `pill_software_renderer.yaml`  | the software renderer config: what the embedded device can draw (its capabilities) and the defaults a build can change | the settings resolver, as the embedded device config layer       |

The embedded device configs that exist today:

| Embedded device config folder | Embedded device | Chip and triple                             | Flash, app partition | Console                   | PSRAM | Shading methods         |
| ----------------------- | ---------------------------------- | ------------------------------------------- | -------------------- | ------------------------- | ----- | ------------------------ |
| `esp32_c6_devkitc_1_n8` | ESP32-C6-DevKitC-1-N8, the default | `esp32c6`, `riscv32imac-esp-espidf`         | 8 MB, 4 MB           | UART0 at 921600 baud      | no    | flat, Gouraud            |
| `xiao_esp32c6`          | Seeed XIAO ESP32C6                 | `esp32c6`, `riscv32imac-esp-espidf`         | 4 MB, 3 MB           | USB-Serial-JTAG           | no    | flat, Gouraud            |
| `xiao_esp32s3`          | Seeed XIAO ESP32S3                 | `esp32s3`, `xtensa-esp32s3-espidf`          | 8 MB, 4 MB           | USB-Serial-JTAG           | off   | flat, Gouraud, per pixel |
| `xiao_esp32s3_psram`    | Seeed XIAO ESP32S3                 | `esp32s3`, `xtensa-esp32s3-espidf`          | 8 MB, 4 MB           | USB-Serial-JTAG           | on    | flat, Gouraud, per pixel |

The two S3 folders describe the same embedded device. They exist because PSRAM changes both the SDK settings and what the renderer may do: with PSRAM on, the renderer can keep a second framebuffer there and run fullscreen passes. Both build for the same triple, which is why a build target is chosen by name and not by triple.

Two of the files are not read alone:

- **`sdk_config` is added to the default embedded device config's `sdk_config`.** The default embedded device config's `sdk_config` holds the settings every build starts from. For any other embedded device config, the build appends that embedded device config's `sdk_config` after it, so a setting both files name takes the embedded device config's value. The embedded device config's partition CSV replaces the default embedded device config's partition CSV.
- **`pill_software_renderer.yaml` is the lowest settings layer.** The settings resolver reads it as the lowest layer of the `pill_software_renderer` entry, under the project's own values. Only an embedded device config's file may set a **capability**, such as `shading_methods` or `filtering`; a project or a build target may change only the choices, such as `default_shading_method` or `double_buffering`. [Which layers does a build read?](../project_settings.md#which-layers-does-a-build-read) lists every layer.

::: details Why does every embedded device config start from the same ESP-IDF settings?
The shared settings exist for reasons that apply to every embedded device config:

- **A 32 KB main task stack**, because the whole start-up runs on it and ESP-IDF's default 3.5 KB overflows before the first update.
- **A 1 ms FreeRTOS tick** instead of 10 ms, so the frame pacing's sleeps are accurate to a millisecond rather than to ten.
- **The console UART at 921600 baud** on the DevKitC-1, because a console write waits for its bytes to leave the UART, and at 115200 a frame breakdown block stalled the main loop for about 100 ms.

The XIAO embedded devices move the console to USB-Serial-JTAG, because the cube example wires their displays to UART0's pins, and every log byte would otherwise reach the display.
:::

::: details How do the combined settings reach ESP-IDF?
The build writes the combined settings to `pill-sdkconfig.defaults` in cargo's output folder, adds the absolute path of the embedded device config's partition CSV, and passes the file to `esp-idf-sys` as `ESP_IDF_SDKCONFIG_DEFAULTS`. When the file changes, the build also deletes the `sdkconfig` an earlier build generated. `esp-idf-sys` would otherwise read that old `sdkconfig` last, on purpose so that a `menuconfig` edit survives, and the previous embedded device's flash size and layout would keep winning.

> **Example:** you build `embedded_device.esp32_c6` for the DevKitC-1, then `embedded_device.esp32_c6_xiao` for the XIAO ESP32C6. Both embedded device configs build for `riscv32imac-esp-espidf`, so both builds use the same ESP-IDF output folder. The second build writes a `pill-sdkconfig.defaults` that ends with the XIAO's 4 MB flash and its console setting, which differs from the first build's file. So the build deletes the `sdkconfig` the DevKitC-1 build left behind, and ESP-IDF configures the XIAO image for 4 MB of flash instead of 8.
:::

::: details What if `PILL_EMBEDDED_DEVICE_CONFIG` or `MCU` is set by hand?
Nothing: the build ignores it. The embedded device config comes from the target's `device.embedded_device` alone, and the build writes that
config into `PILL_EMBEDDED_DEVICE_CONFIG` and its chip into `MCU` before the project's `build.rs` and the ESP-IDF tools read
them. A different value in the environment is reported with a printed notice and replaced, so the SDK settings, the
flash layout, the pins and the chip can never describe two different embedded device configs.
:::

### How do I add an embedded device config?

Add a folder under `embedded_device_configs/` with the four files, then name it in a build target:

1. **`embedded_device.yaml`** with the embedded device config's `triple` and `chip`.
2. **`sdk_config`** with only what differs from the default embedded device config's settings, such as the flash size or the console port.
3. **`memory_partitions_config.csv`** sized for the embedded device's flash, with one factory app partition large enough for the image.
4. **`pill_software_renderer.yaml`** with what the embedded device's processor can draw and the budgets it allows. A budget nobody has measured stays empty (`null`), which is not the same as a budget of zero.
5. **A build target** in the project with `device.embedded_device` naming the folder, and, for a project that drives a display, an entry in its `build.rs` for the new embedded device's wiring.

## What runs on the embedded device?

The image boots like any ESP-IDF application. ESP-IDF calls `app_main`, which `esp-idf-sys` supplies, and that calls the `main` of `pill_embedded`'s `espidf` program (`src/bin/espidf_target.rs`). That `main` hands over to `pill_embedded::run`, which runs these steps:

1. **Set up error reports and logging.** A logging failure is printed and ignored, because the project should still run.
2. **Build the worker pool.** Rayon would otherwise size its pool from a CPU count the target reports as zero, with a 2 MB thread stack the embedded device cannot spare. The pool gets one worker with a 64 KB stack.
3. **Measure one float operation.** It times 20,000 multiply-adds and logs `[embedded_device] float arithmetic` with the cost of one. On the ESP32-C6, which has no floating point unit, one takes about 680 ns. That number turns a draw time from the frame breakdown into a rough count of float operations.
4. **Check that the image declared anything.** Components and systems register through constructors that run before `main`. If none ran, the run stops with a message instead of failing later with no hint of why.
5. **Set the project up** from the bundle: the asset pack, every extension, the project, and the baked settings, exactly as a standalone build does.
6. **Attach the renderer to the display**, with `--features rendering`. The player reads the size and byte order from the project's `DisplayOutputSlot` and builds the renderer with no window at that size. A project that registered no display runs headless, and the log says so.
7. **Run updates forever.** After each update the loop sleeps for whatever is left of a 60 frames per second budget, and every 300 updates it logs `embedded device free heap low-water mark`, the smallest free heap seen so far.

An error never sends the embedded device into a restart loop:

- **A failed update** is logged, and the loop goes on: on an embedded device there is nobody to return the error to, and the next update may succeed.
- **A failed start** goes back to `main`, which prints `pill_embedded stopped: <report>` on the console once and then sleeps forever. Returning from `main` would end the ESP-IDF task and restart the embedded device, and the report would scroll away in a restart loop.

::: details Why does the loop sleep even after an update that ran over its budget?
The frame pacing always sleeps at least one FreeRTOS tick. That sleep is what lets FreeRTOS's idle task run, and the idle task is what resets the task watchdog. Without the sleep, the watchdog would restart the embedded device after five seconds.
:::

## How does a display frame reach the display?

Through the display output the project registered. Each update, the player's display runtime does three things and times each one as a section of the frame breakdown:

| Section                 | What happens                                                                                                     |
| ----------------------- | ---------------------------------------------------------------------------------------------------------------- |
| `display transfer wait` | wait until the display has finished reading the previous display frame, if the renderer is about to draw over it |
| `display draw`          | the software renderer draws the render frame into its framebuffer, which then holds the new display frame        |
| `display hand-over`     | the display frame goes to the project's `DisplayOutput`                                                          |

The display output decides how the hand-over behaves. A driver that queues the transfer with DMA returns at once, and the next update runs while the display still receives the display frame; the wait at the start of the next draw covers whatever is left. With a second framebuffer, or a display that takes the display frame in bands, the wait is skipped. [How do the pixels reach a screen?](../../rendering/software_renderer.md#how-do-the-pixels-reach-a-screen) describes the byte order, the bands and the second framebuffer.

The renderer's own sections, such as clearing and drawing the scene, are logged under `display draw`. The loop adds a fourth section of its own, `pacing sleep`, because on an embedded device the sleep is part of the frame time too.

## How does the size check work?

Before copying, the build measures the image in cargo's output folder with the chip's `size` tool, and fails when either of two budgets is exceeded. A failed check copies nothing, so no image over its budget lands in the output folder.

| Budget        | What is measured                                                        | Limit                                                                                                                                    |
| ------------- | ----------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| flash image   | the image's loaded flash sections (`.flash.*`)                          | `device.flash_use_limit_percent` of the factory app partition (90% when the target sets none), read from the built `partition-table.bin` |
| internal RAM  | code and static data placed in internal RAM (`.iram0.*` and `.dram0.*`) | 100,000 bytes                                                                                                                            |

The flash limit follows the partition table, so an embedded device with a smaller app partition gets a smaller limit automatically. The share left over is slack the partition needs when the image is flashed, and room to grow. The asset pack is inside the image, so a project's assets count against the flash limit. When the partition table cannot be read, the flash limit falls back to 1,800,000 bytes.

The `size` tool is `riscv32-esp-elf-size` or `xtensa-esp-elf-size`, found on `PATH` or under the ESP-IDF tools folder. When it is missing, the build prints that it skipped the check and succeeds.

## Exceptions and limitations

### What does an embedded device build not support?

- **Rust projects only.** An embedded device has no CLR and no NativeAOT, so `pill.py` refuses a C# project and `--csharp-aot` for `embedded_device`.
- **No development mode.** `pill_embedded` has no development build: no hot reload, no hot patch, no editor.
- **No input.** The embedded device frontend hands the player no input events. A project that needs buttons reads them itself.
- **One worker thread.** The Rayon pool has one worker on every embedded device, the dual-core ESP32-S3 included.
- **The frame budget is fixed at 60 frames per second.** It is a constant in `pill_embedded`'s `src/bin/espidf_target.rs`, not a setting.
- **The `data` partition is unused.** Each embedded device config's layout reserves a data partition for project content, but nothing in Pill reads it yet.

### What does the build require?

- **ESP-IDF 5.1.3.** The embedded device config settings and the embedded device test suite are written for that release. A newer ESP-IDF needs a newer compiler than the one these settings were tested with.
- **The ESP32-S3 needs a pinned toolchain.** The espup toolchains 1.94.0.0 to 1.95.0.0 cannot compile Xtensa code (`esp-rs/rust#275`), so S3 builds use 1.93.0.0. On that toolchain the `image` crate's JPEG code trips a second compiler bug, so `release-embedded-device` builds that one crate with `opt-level = 0`.
- **The engine needs a patched `inventory`.** `inventory` registers components and systems through start-up constructors, and it marks them only for a fixed list of operating systems that does not include `espidf`. The repository's fork in `modules/forks/inventory` adds it, and a `.ctors` section for the Xtensa chips. Without the fork an image registers nothing.
- **One embedded device build at a time.** Cargo's output folder (`<drive>:\p`), the bundle and the baked settings are shared by every project.

## Configuration

**Environment variables.**

| Variable                     | Effect                                                                                                            |
| ---------------------------- | ----------------------------------------------------------------------------------------------------------------- |
| `IDF_PATH`                   | the ESP-IDF checkout to build against; set by ESP-IDF's export script, and required                              |
| `PILL_EMBEDDED_DEVICE_CONFIG`        | the embedded device config folder, written by the build from `device.embedded_device`; a hand-set value is ignored                           |
| `PILL_EMBEDDED_DEVICE_TARGET_DIR`   | cargo's output folder, instead of `<drive>:\p`                                                                    |
| `PILL_ARTIFACTS_DIR`         | the folder the files are copied to, instead of a dated one                                                        |
| `MCU`                        | the chip, written by the build from `embedded_device.yaml`; a different hand-set value is replaced with a notice           |
| `ESP_IDF_SDKCONFIG_DEFAULTS` | the ESP-IDF settings file; when it is already set, the build uses it as is and writes none                        |

**Code.**

| What                                                              | Where                                                       |
| ----------------------------------------------------------------- | ----------------------------------------------------------- |
| The embedded device build: embedded device config, ESP-IDF settings, cargo, size check    | `devops/core/build.py`                                      |
| The frontend's workspace, features and `release-embedded-device`         | `modules/frontends/pill_embedded/Cargo.toml`                |
| The check that the `espidf` feature and the triple agree          | `modules/frontends/pill_embedded/build.rs`                  |
| The shared run: start-up, display attach, update loop             | `modules/frontends/pill_embedded/src/lib.rs`                |
| The ESP-IDF entry point, worker pool, pacing and heap probe       | `modules/frontends/pill_embedded/src/bin/espidf_target.rs`  |
| The embedded device config folders                                                 | `modules/frontends/pill_embedded/res/embedded_device_configs/`        |
| The display attach and each update's three sections               | `modules/hosting/pill_player/src/display_rendering.rs`      |
| The `DisplayOutput` trait and `DisplayOutputSlot`                 | `modules/rendering/pill_renderer_api/src/display_output.rs` |
| The embedded device config's identity and the embedded device config layer in the resolver          | `modules/hosting/pill_settings/src/resolve.rs`              |
| The patched `inventory`                                           | `modules/forks/inventory/`                                  |
| The embedded device test suite                                           | `devops/tests/test_embedded_device_build.py`                       |
| A project with one build target per embedded device config, and its display driver | `examples/cube_esp32/cube_esp32_rust/`                      |

`devops/tests/test_embedded_device_build.py` builds `examples/headless/headless_rust` for the default embedded device config, runs the frontend's clippy in its own workspace, and checks that the factory partition holds the image. It skips itself on a machine without the `esp` toolchain and `IDF_PATH`.

## Where to read next

- [The software renderer](../../rendering/software_renderer.md): how a frame is drawn on the processor, and how its pixels reach the display.
- [What is a software renderer config?](../../rendering/software_renderer.md#what-is-a-software-renderer-config): what an embedded device may draw, the capability check, and the resolved plan.
- [Project settings inside the engine](../project_settings.md#how-are-build-targets-written): how build targets and the embedded device config layer are read.
- [Standalone builds](standalone_target.md) and [Web builds](web_target.md): the other two places a project ships to.
