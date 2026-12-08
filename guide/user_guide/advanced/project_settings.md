# Project settings

## Summary

Every project has a settings file, `project_settings.yaml`, in its folder. It names the project, turns extensions on, and changes how the engine, the development host, the editor and each extension behave.

Every setting already has a default, so the file only holds the values you want to change. You can also change a value only on your own machine, only for one run, or only for one shipped build, without touching the values everyone else uses.

## At a glance

| Question                                        | Answer                                                                                                      |
| ----------------------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| Where is the file?                              | In the project folder, next to `Cargo.toml` or the `.csproj`. A project without one does not start.         |
| What must it contain?                           | `name` and `build_binary_name`. Everything else is optional.                                                |
| How do I turn an extension on?                  | Add it under `modules:` with `enabled: true`.                                                               |
| How do I see every setting there is?            | Run `python devops/tools/pill.py settings`.                                                                 |
| How do I change a value only on my machine?     | Write it in `project_settings.local.yaml`, next to the project file. Git ignores that file.                 |
| How do I change a value for one run?            | Set a `PILL__…` environment variable.                                                                       |
| How do I give a shipped build its own values?   | Write them under `build_target_overrides:`.                                                                 |
| What happens when I mistype a key?              | A development run warns and ignores the key. A shipping build stops. Both suggest the key you meant.       |
| Can I edit settings in the editor?              | Yes, in the **Project Settings** tab.                                                                       |

## What does the file look like?

The file is YAML. A small project that draws with the GPU renderer and uses physics looks like this:

```yaml
# The project's identity.
name: "Cube"
build_binary_name: "CubeRust"
version: "0.1.0"
description: "A spinning cube."

# The extensions the project uses, in the order they load.
modules:
  pill_rendering:
    enabled: true
  pill_renderer:
    enabled: true
  pill_physics:
    enabled: true
    physics:
      gravity_y: -4.0

# How the development host runs the project.
host:
  logging:
    level: info

# The engine's own settings.
engine:
  startup_scene: "scenes/main.scene"

# The editor's settings for this project.
editor:
  theme: "editor/editor.theme"
```

These are the top-level keys the file accepts:

| Key                                | What it holds                                                                                                  |
| ---------------------------------- | -------------------------------------------------------------------------------------------------------------- |
| `name`                             | The project's display name: the window title and the name in the logs. **Required.**                           |
| `build_binary_name`                | The file name of the built executable or image. Letters, digits and underscores only. **Required.**            |
| `version`, `author`, `description` | Shown in the shipping build's report. Optional.                                                                |
| `modules:`                         | One block per extension the project uses, with that extension's settings.                                      |
| `host:`                            | How the development host runs the project: the renderer, hot reload, logging.                                  |
| `engine:`                          | The startup scene, debug drawing, and the timing report.                                                       |
| `editor:`                          | The editor's theme and behaviour while this project is open.                                                   |
| `build_target_overrides:`          | Values that only shipped builds use. See [How do I give a shipped build its own values?](#how-do-i-give-a-shipped-build-its-own-values) |

`host:`, `engine:`, `editor:` and each block under `modules:` is called a **settings entry**, or just an **entry**: one group of settings with one owner. Inside an entry, settings are often collected in a group, such as `physics` in `pill_physics`.

A setting's full name joins the entry, the group and the key with dots: `host.logging.level`, or `pill_physics.physics.gravity_y`. Logs and tools leave out the `modules.` prefix, so you see `pill_physics.physics.gravity_y` even though the file writes it under `modules:`.

C# projects use the same file, with the same keys.

## Which settings can I change?

Run the `settings` command without a project. It prints every key the file accepts, read from the engine and the extensions in your checkout, with each key's default and a one-line description:

```powershell
python devops/tools/pill.py settings
```
```cmd
python devops/tools/pill.py settings
```
```bash
python devops/tools/pill.py settings
```

The output has the same shape as the settings file, so you can copy the lines you need. An excerpt:

```yaml
modules:
  pill_audio:
    # [startup] Whether this entry is on. An entry nobody lists is off.
    enabled: false
    audio:
      # [startup, 0.1 to 10] Half the distance between the listener's ears, in world units.
      ear_separation: 1.0
  pill_physics:
    # [startup] Whether this entry is on. An entry nobody lists is off.
    enabled: false
    physics:
      # [startup] World gravity along y, in world units per second squared. A negative value points
      # down.
      gravity_y: -9.81
```

The word in brackets says when the setting is meant to take effect, and it also shows a setting's allowed range. See [When does a change take effect?](#when-does-a-change-take-effect) for what that means in practice.

These are the settings of the host, the engine and the editor:

| Setting                      | Default | What it does                                                                                |
| ---------------------------- | ------- | ------------------------------------------------------------------------------------------- |
| `host.renderer`              | `""`    | The renderer the run draws with, or `none`. Empty uses the renderer among the enabled extensions. |
| `host.hot_reloading`         | `true`  | Whether the host notices edits to your code and the extensions' code.                       |
| `host.function_hot_patching` | `true`  | Whether an edit may be patched into the running code instead of rebuilding the whole module. |
| `host.assets_hot_reloading`  | `true`  | Whether the host watches your assets and the shaders.                                       |
| `host.assets.scan_on_start`  | `false` | Whether every source asset is imported right after the project starts.                      |
| `host.strict_settings`       | `false` | Whether a settings problem stops the run instead of printing a warning.                     |
| `host.csharp_profile`        | `debug` | How a development run builds a C# project: `debug`, which a debugger can step through, or `release`, which is optimized. See [Which C# profile should I use?](build_configurations.md#which-c-profile-should-i-use) |
| `host.logging.level`         | `""`    | One log level for everything: `off`, `error`, `warn`, `info`, `debug` or `trace`.           |
| `host.logging.targets`       | `{}`    | A log level per log target, for example `engine::rendering: debug`.                         |
| `host.logging.timestamp`     | `""`    | How each log line writes its time: `date_time` or `time`.                                   |
| `host.logging.source_location` | `false` | Whether each log line ends with its source file and line.                                 |
| `engine.startup_scene`       | `""`    | The `.scene` the project starts with, as a path below `res`.                                |
| `engine.debug_draw`          | `false` | Whether a shipping or web build starts with debug drawing on.                               |
| `engine.frame_breakdown`     | `false` | Whether the console shows, every few seconds, where each update's time went.                |
| `editor.theme`               | `""`    | The project's editor theme, as a path below `res`.                                          |
| `editor.focus_game_on_play`  | `true`  | Whether **Play** brings the Game tab forward.                                               |

Each extension adds its own settings under its entry, for example gravity and the simulation step for `pill_physics`, and the number of voices for `pill_audio`. The `settings` command lists them all.

## How do I turn an extension on or off?

Add the extension under `modules:` with `enabled: true`. An extension the file does not list is off.

```yaml
modules:
  pill_physics:
    enabled: true
```

Extensions load in the order the file lists them.

To turn an extension off, delete its entry or comment it out. Writing `enabled: false` also turns it off during development. But a shipping build currently stops on `enabled: false` when the extension has settings of its own, such as `pill_physics` or `pill_renderer`. It reports `the entry is disabled; its settings are not checked`. Deleting the entry avoids this.

While an extension is off, its settings are not checked, so a typo under its entry goes unnoticed until you turn it on.

The renderer is two extensions: `pill_rendering` holds the components a scene uses, and `pill_renderer` draws them. A project that draws needs both. A project that draws nothing leaves both out, or sets `host.renderer: none`.

### What are build options?

A few extensions offer features you choose when the code is compiled, such as hardware ray tracing in the GPU renderer. These are **build options**, and they sit under `build:` in the extension's entry:

```yaml
modules:
  pill_renderer:
    enabled: true
    build:
      ray_tracing: true
```

When you change a build option, the host rebuilds that extension and reloads it.

## Where else can a value come from?

A value can come from four places. The place with the highest priority wins:

```text
 PILL__… environment variable        highest priority
 project_settings.local.yaml               ▲
 project_settings.yaml                     │
 the default the setting declares    lowest priority
```

Each place only needs the values it changes. Anything it leaves out falls through to the place below it.

> **Example:** physics gravity defaults to `-9.81`. Your `project_settings.yaml` sets `gravity_y: -4.0`, so the project uses `-4.0`. You add `gravity_y: -1.6` to your own `project_settings.local.yaml` to try something out, and your runs use `-1.6`. Everyone else still gets `-4.0`.

Shipped builds add two more places: a build target, and the board an embedded build runs on. See [How do I give a shipped build its own values?](#how-do-i-give-a-shipped-build-its-own-values)

### How do I keep a setting only on my machine?

Create `project_settings.local.yaml` next to `project_settings.yaml`, and write the values in the same shape:

```yaml
# project_settings.local.yaml - my own values; Git ignores this file.
host:
  logging:
    level: debug
modules:
  pill_physics:
    physics:
      gravity_y: -1.6
```

Every development run reads this file. A shipping build ignores it, unless you pass `--local_project_settings` to `pill.py build`.

### How do I change a setting for one run?

Set an environment variable. Its name starts with `PILL__` and spells the setting's full name in capital letters, with two underscores between the parts:

| Setting                          | Environment variable                     |
| -------------------------------- | ---------------------------------------- |
| `host.renderer`                  | `PILL__HOST__RENDERER`                   |
| `host.logging.level`             | `PILL__HOST__LOGGING__LEVEL`             |
| `pill_physics.physics.gravity_y` | `PILL__PILL_PHYSICS__PHYSICS__GRAVITY_Y` |

```powershell
$env:PILL__PILL_PHYSICS__PHYSICS__GRAVITY_Y = "-1.6"
python devops/tools/pill.py run examples/my_project
```
```cmd
set PILL__PILL_PHYSICS__PHYSICS__GRAVITY_Y=-1.6
python devops/tools/pill.py run examples/my_project
```
```bash
export PILL__PILL_PHYSICS__PHYSICS__GRAVITY_Y="-1.6"
python devops/tools/pill.py run examples/my_project
```

The variable stays set in that terminal until you remove it or close the terminal.

- **On/off values** accept `1`, `true`, `yes` or `on`, and `0`, `false`, `no` or `off`.
- **Lists** are written with commas: `a,b,c`.
- **Tables**, such as `host.logging.targets`, cannot be set from a variable.

A variable for an extension's setting currently prints a warning when the run starts, even when its name is right:

```text
a project setting is not used | settings=pill_physics.physics.gravity_y: no setting is named by `PILL__PILL_PHYSICS__PHYSICS__GRAVITY_Y`
```

The host checks variables before the extensions have loaded. Once they have, the extension gets the variable's value. With `host.strict_settings: true`, though, the warning stops the run, so do not combine the two.

A shipped program never reads `PILL__` variables while it runs. A variable set in the terminal where you *build* it does reach the build, though: the build bakes it in like any other value. That works for the extensions' settings. It has no effect on the values a shipping build reads straight from the file, such as `engine.frame_breakdown`; see the last rule in [How do I give a shipped build its own values?](#how-do-i-give-a-shipped-build-its-own-values)

## When does a change take effect?

During development, it depends on which entry the setting is in:

| What you changed                                     | When the running project sees it                                                  |
| ---------------------------------------------------- | --------------------------------------------------------------------------------- |
| An extension's setting, such as `gravity_y`          | As soon as you save. The host gives the extension its new values.                 |
| An extension's build option                          | As soon as you save. The host rebuilds and reloads that extension.                |
| Turning an extension on or off                       | At the next start.                                                                |
| A setting under `host:` or `engine:`                 | At the next start.                                                                |
| A setting under `editor:`                            | As soon as you save. The editor reads its entry again.                            |

An extension can refuse a new value. It does that when the value is invalid, or when the extension cannot change it while it runs. It then keeps all the values it had, not only the refused one, and logs why.

> **Example:** you change the audio extension's `ear_separation` and its `ambient_sinks` in one save. The number of voices is fixed when the audio device opens, so the extension refuses the save, and the ear separation stays as it was too.

Today the audio extension always opens with 16 voices of each kind and refuses any other number, even after a restart. Leave `ambient_sinks` and `spatial_sinks` out of the file, or the extension ignores all of its settings.

The `[startup]`, `[live]` and `[build]` labels in the `settings` list and in the editor describe how a setting is meant to work. They do not always match what happens today. `host.hot_reloading`, `host.function_hot_patching` and `host.assets_hot_reloading` are labelled `[live]`, but the host reads them only when it starts. Restart after changing them.

A shipped build has no settings file: it keeps the values it was built with. To change them, build again.

## How do I give a shipped build its own values?

Write them under `build_target_overrides:`. That section is grouped by **frontend**, the kind of program a build makes:

| Frontend     | What it builds                                    |
| ------------ | ------------------------------------------------- |
| `standalone` | an executable for your computer                   |
| `web`        | a page that runs in a browser                     |
| `embedded`   | an image to flash onto a microcontroller board    |

Each frontend has two optional parts:

- **`general:`** holds values every build of that frontend shares.
- **`targets:`** holds named **build targets**. Each build target is one build you can make, with values of its own.

```yaml
build_target_overrides:
  standalone:
    general:
      modules:
        pill_physics:
          physics:
            max_substeps: 4
  embedded:
    targets:
      c6:
        device:
          board: esp32_c6_devkitc_1_n8
        modules:
          pill_software_renderer:
            max_resolution: [240, 280]
```

You pick the build with `--build-target`, spelled `<frontend>` or `<frontend>.<name>`:

```powershell
python devops/tools/pill.py build examples/my_project                              # standalone
python devops/tools/pill.py build examples/my_project --build-target embedded.c6   # the c6 target
```
```cmd
REM standalone
python devops/tools/pill.py build examples/my_project
REM the c6 target
python devops/tools/pill.py build examples/my_project --build-target embedded.c6
```
```bash
python devops/tools/pill.py build examples/my_project                              # standalone
python devops/tools/pill.py build examples/my_project --build-target embedded.c6   # the c6 target
```

A build target adds its values on top of the rest of the file. A build of `embedded.c6` reads the main part of the file, then `embedded.general`, then `embedded.c6`.

Development runs ignore `build_target_overrides:`. They use the main part of the file, and the host's log lists the targets it skipped.

> **Example:** `examples/cube_esp32/cube_esp32_rust` draws the same cube on several boards. Each of its build targets names a board under `device.board`, and sets the size of the display wired to it. `--build-target embedded.c6` builds for the ESP32-C6 DevKit, and `--build-target embedded.s3_psram` builds for the XIAO ESP32-S3 with PSRAM.

Some rules apply to build targets:

- **An embedded target names its board** with `device.board`. The board is a folder under `modules/frontends/pill_embedded/res/board_configs/`, and its own settings sit underneath everything the project writes. `device:` is only allowed under `embedded`.
- **A board's hardware limits cannot be changed.** Settings such as the renderer's `tiers` or `filtering` say what the board's hardware can do, so only the board's folder sets them. If a project writes one, a development run warns and ignores the value, and a shipping build stops.
- **The project's identity stays the same.** A build target cannot change `name` or `build_binary_name`.
- **A target cannot be named `general`**, because that name already means the frontend's shared values.
- **Not every setting works in a build target yet.** A shipping build reads the list of extensions, their build options, `host.logging` and the `engine:` settings from the main part of the file. A build target that changes them has no effect on those values. Extension settings and the renderer's values work.

To see exactly what a build will use, see [How do I check which value is in effect?](#how-do-i-check-which-value-is-in-effect)

## How do I check which value is in effect?

There are three ways, depending on what you want to know:

- **In the editor**, open the **Project Settings** tab. For `host:`, `engine:` and `editor:` settings, each row shows the value a development run uses, and its icon and tooltip say where the value came from. For an extension's settings, the tab currently shows the default even when a file sets another value, so use `pill.py settings` to check those.
- **In a development run's log.** At startup the host prints one line for each `host:`, `engine:` or `editor:` setting that is not at its default, such as `a setting overrides its default | setting="engine.frame_breakdown" value="true" source="environment"`. It does not print the extensions' values.
- **For a shipped build, run `pill.py settings` with the project.** It prints every value that build would use, and where each one came from. Without `--build-target` it shows a `standalone` build. Add `--local_project_settings` to include your local file.

```powershell
python devops/tools/pill.py settings examples/cube_esp32/cube_esp32_rust --build-target embedded.c6
```
```cmd
python devops/tools/pill.py settings examples/cube_esp32/cube_esp32_rust --build-target embedded.c6
```
```bash
python devops/tools/pill.py settings examples/cube_esp32/cube_esp32_rust --build-target embedded.c6
```

Part of the output:

```text
board esp32_c6_devkitc_1_n8
renderer pill_software_renderer
engine.frame_breakdown = true  # project_settings.yaml
pill_software_renderer.default_tier = "flat"  # board esp32_c6_devkitc_1_n8
pill_software_renderer.max_resolution = [240, 280]  # target embedded.c6
pill_software_renderer.tiers = ["flat", "gouraud"]  # board esp32_c6_devkitc_1_n8
```

## What happens when a value is wrong?

Pill checks every value against the setting's declaration and tells you about each problem by name.

| Problem                                     | Development run                                        | Shipping build              |
| ------------------------------------------- | ------------------------------------------------------ | --------------------------- |
| A key or entry that does not exist          | a warning that suggests the closest name; it is ignored | the build stops             |
| A value of the wrong kind, or out of range  | a warning; the setting uses its **default**            | the build stops             |
| An environment variable that names nothing  | a warning                                              | the build stops             |

> **Example:** you write `gravity_yy: -4.0` under `pill_physics.physics`, and `hot_reload: false` under `host`. A shipping build stops with:
>
> ```text
> error: pill_physics.physics.gravity_yy: no such setting (did you mean `pill_physics.physics.gravity_y`?)
> error: host.hot_reload: no such setting (did you mean `host.hot_reloading`?)
> error: the resolution reported 2 setting(s) a shipped build cannot carry
> ```

A wrong value falls back to the setting's default, even when a lower place had a valid one. If the local file holds a typo'd value for gravity, the run uses `-9.81`, not the value from `project_settings.yaml`.

### Should I turn on strict settings?

Turn on `host.strict_settings` when you want mistakes to stop development runs, not only shipping builds:

```yaml
host:
  strict_settings: true
```

With it on, a problem under `host:`, `engine:` or `editor:`, or an entry that does not exist, stops the run before anything loads.

The extensions' settings are checked later, after the extensions have loaded. A problem there does not stop the run. Instead, no extension gets the values from your files until you fix it, and the log says so.

## Can I edit settings in the editor?

Yes. The **Project Settings** tab lists every setting the host, the engine, the editor and the loaded extensions declare. You pick which file, and which part of it, an edit goes into: the main part, a frontend's shared values, or one build target, in either `project_settings.yaml` or your local file. An edit keeps the file's comments and key order.

The value a row shows is reliable for `host:`, `engine:` and `editor:` settings. For an extension's settings, the row currently shows the default; see [How do I check which value is in effect?](#how-do-i-check-which-value-is-in-effect)

See [Editor](../editor/editor.md) for the details.

## Where is this in the code?

- `modules/hosting/pill_development_host/src/project_settings.rs` - the `host`, `engine` and `editor` settings, and how a development run reads the two files.
- `modules/engine/pill_engine_core/src/settings/` - what a setting is, the order of the places a value comes from, and build targets.
- `modules/hosting/pill_settings/` - the `settings` command's tool, which shipping builds use too.
- `devops/tools/pill.py` - the `run`, `build` and `settings` commands.
- [Project settings inside the engine](../../engine_guide/configurations/project_settings.md) - how all of this works inside the engine.
