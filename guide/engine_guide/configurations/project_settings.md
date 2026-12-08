# Project settings inside the engine

## Summary

Pill has one settings model and one resolver, and every reader of a project's settings uses them: the development host, the editor, the shipping tools and the shipped program. Modules declare their settings in code. A project writes only the values it changes, in `project_settings.yaml` and an optional local file. `resolve_layers` in `pill_engine_core` combines the declared defaults, those files, the build target, the embedded device config and the `PILL__` environment into one `ResolvedSettings`. Every value in it remembers which settings layer set it.

A development run resolves while it runs and hands each module's manager its values. A shipped build has no settings file: the build resolves once, and the result travels inside the program as JSON.

This page is for people who work on the engine. For how a project uses its settings, see [Project settings](../../user_guide/advanced/project_settings.md) in the user guide.

## At a glance

```text
 declarations (Rust)                           documents (YAML) and the environment
 ───────────────────                           ────────────────────────────────────
 HOST_ / ENGINE_ / EDITOR_SETTINGS             embedded device config folder: pill_software_renderer.yaml
 #[derive(PillSettings)] in each module        project_settings.yaml (+ build_target_overrides)
 [package.metadata.pill.settings.build]        project_settings.local.yaml
                                               PILL__<ENTRY>__<GROUP>__<KEY>
                │                                              │
                └───────────────► resolve_layers ◄─────────────┘
                                        │
                  ResolvedSettings: one value and its source per setting, plus diagnostics
                                        │
        ┌───────────────────────────────┼─────────────────────────────────┐
  development host                editor's Project                  pill_settings tool (at build time)
  applies the values to           Settings tab: shows               → baked JSON in the shipping bundle
  managers while it runs          and writes them                   → pill_player applies it at startup
```

| Question                                              | Answer                                                                                                |
| ----------------------------------------------------- | ----------------------------------------------------------------------------------------------------- |
| Where are the model and the resolver?                 | `modules/engine/pill_engine_core/src/settings/`                                                       |
| Who declares the `host`, `engine` and `editor` entries? | The development host, in `pill_development_host/src/project_settings.rs`                            |
| How does a module declare runtime settings?           | `#[derive(PillSettings)]`, `ModuleSettings` on its manager, and `register_settings` in `register`     |
| How does a module declare a build option?             | A row under `[package.metadata.pill.settings.build]` in its `Cargo.toml`                              |
| How often does a development run resolve?             | Twice at startup, then again after every settings edit and every reload                               |
| How does a shipped build get its values?              | `pill_settings baked` at build time, JSON in the bundle, `pill_player::settings::apply` at startup    |
| What does a shipped program read while it runs?       | Nothing: no settings file and no `PILL__` variables                                                   |
| What reads the settings without compiling anything?   | The `pill_settings` tool, through an index it scans from the source                                  |

## Why does it work this way?

### Why is there only one resolver?

Every reader of a project's settings has to reach the same answer. If the host, the editor and a shipping script each read the YAML their own way, each would carry its own copy of the layer order and the checks. When one copy drifts, a project ships with values it was never developed with.

So the order, the checks and the diagnostics live in one place, `pill_engine_core::settings`. The host links it. The editor links it. The Python tools do not read settings themselves: they run the `pill_settings` tool, which links the same crate. Some keys are still read outside the resolver; [Exceptions and limitations](#exceptions-and-limitations) lists them.

### Why does each module declare its own settings?

The host does not know which extensions exist or what they configure. Each extension declares its settings in its own crate, and the engine collects those declarations when the extension's code loads. Adding an extension adds its settings, with no change to the host.

### Why are resolved values plain data?

Hot reload replaces a module's DLL while the project keeps running. If the resolution held values of a module's own types, a reload would leave the engine holding data whose type belongs to an image that is about to be unloaded.

`ResolvedSettings` therefore maps dotted paths to `SettingsValue`: a bool, an integer, a float, text, a list or a table. Each generation of a module reads its own typed struct out of that map through `DeclaredSettings::from_resolved`. No value of a module's type crosses a reload.

> **Example:** the project sets `gravity_y: -4.0`, and the host reloads `pill_physics` after an edit.
>
> 1. The new DLL's `register` calls `register_settings::<PhysicsManager>` again. That replaces the old registration with one whose function pointers point into the new DLL.
> 2. The host resolves again. It gets `pill_physics.physics.gravity_y` as `SettingsValue::Float(-4.0)`, a value no DLL owns.
> 3. The new registration's apply reads that value into the new DLL's `PhysicsSettings` with `from_resolved`, and hands it to the manager.
>
> No `PhysicsSettings` built by the old DLL is left anywhere, so unloading that DLL leaves nothing dangling.

### Why does every value remember its source?

A value can come from up to nine places, counting the declared default and the environment. When a number is wrong, the first question is which of them set it. Every `ResolvedValue` carries a `SettingSource`, so the host's log, the editor's tooltip and a shipped program's log can all answer that question.

### Why do the declarations drive the resolution?

The resolver walks the declared settings, not the document. A declared default always exists, and a document can only override it.

Anything a document writes that no declaration matches is therefore a mistake: usually a typo, sometimes a renamed setting. The resolver reports each one by path, with the closest declared name as a suggestion.

### Why does a shipped build carry JSON?

A shipped program has no host to read a file, and an embedded device has no file system to read it from. So the build resolves the settings and puts the result inside the program.

JSON keeps each value's exact kind: `{"integer": 3}` stays an integer, and a list stays a list. Generated Rust would have to name engine types for every value. The JSON is the resolver's own output, sources included, so a shipped program can still say where each value came from.

## How is a setting declared?

### What does a declaration hold?

One setting is a `SettingSpec`. One settings entry's schema is a `ModuleSettingsSchema`: the entry's name and a static slice of specs, `enabled` first. A static slice means declaring settings allocates nothing, and a host can read a schema before it applies anything.

| Field         | What it holds                                                                                          |
| ------------- | ------------------------------------------------------------------------------------------------------ |
| `group`       | The group the setting sits in, such as `physics`; empty for a key directly under the entry            |
| `key`         | The setting's name                                                                                     |
| `default`     | A `SettingDefault`, which also fixes the setting's kind: bool, integer, float, text, list or table     |
| `description` | One line, shown by `pill_settings list` and the editor                                                 |
| `minimum`, `maximum` | The accepted range of a number                                                                  |
| `timing`      | `ApplyTiming`: `Build`, `Startup` (the default) or `Live`; see [What does `timing` mean?](#what-does-timing-mean) |
| `embedded_device_only`  | Whether only an embedded device config may set this value; see [What is a capability?](#what-is-a-capability)           |

A table kind is for a setting whose children are data rather than declared settings. `host.logging.targets` is one: its keys are log targets, and none of them is declared.

A setting's path inside its entry is `group.key`, or `key` alone. Its full path puts the entry first: `pill_physics.physics.gravity_y`.

### Which entries does the host declare?

Three: `host`, `engine` and `editor`. They are `HOST_SETTINGS`, `ENGINE_SETTINGS` and `EDITOR_SETTINGS` in `pill_development_host/src/project_settings.rs`, and they sit at the top level of the file. `pill_engine_core` names them in `HOST_ENTRIES`, and `is_host_entry` tells them apart from modules.

The engine values no module owns are declared there, because a frontend applies them itself:

| Setting | Default | What it does |
| --- | --- | --- |
| `host.watch_debounce_ms` | `60` | How long the file watchers collect a burst of events before it counts as one change |
| `engine.present_mode` | `vsync` | How the window presents: `vsync`, `low_latency` or `immediate`; a refused mode presents with vsync |
| `engine.display_size` | `[]` | The size a processor renderer draws at in a window, as `[width, height]`; empty keeps its own size |
| `engine.gpu_profiling` | `false` | Whether the renderer times its passes on the graphics device |
| `engine.parallel_slice_size` | `0` | How many entities one parallel slice holds; `0` sizes each slice from the query's components |

Every one is read at startup. A shipped build bakes them into the program, so a program reads no environment
variable for them at runtime. [Which settings replaced an environment variable?](environment_variables.md#which-settings-replaced-an-environment-variable)
shows the variables they replace and the `PILL__` override form.

Every other entry is a module's, and sits under `modules:` in the file.

### How does a module declare its runtime settings?

It needs three pieces: a values struct, a manager that applies the values, and one registration call.

```rust
// The values struct: each field is one setting under `modules.pill_physics.physics`.
#[derive(Debug, Clone, Copy, PartialEq, PillSettings)]
#[pill(module = "pill_physics", group = "physics")]
pub struct PhysicsSettings {
    #[pill(default = -9.81, description = "World gravity along y, in world units per second squared.")]
    pub gravity_y: f32,
    #[pill(default = 0.016666668, min = 0.0001, description = "The length of one simulation step in seconds.")]
    pub fixed_timestep: f32,
}

// The manager decides whether it can use the values.
impl pill_engine::ModuleSettings for PhysicsManager {
    type Values = PhysicsSettings;

    fn apply_settings(&mut self, settings: &PhysicsSettings) -> SettingsOutcome {
        if !settings.fixed_timestep.is_finite() || settings.fixed_timestep <= 0.0 {
            // Log the reason, and leave the manager exactly as it was.
            return SettingsOutcome::Refused;
        }
        // Apply the values.
        SettingsOutcome::Applied
    }
}

// In the module's `register`, which runs on every generation:
pill_engine::register_settings::<PhysicsManager>(engine);
```

`#[derive(PillSettings)]` implements `DeclaredSettings` for the struct: the entry's name (`MODULE`), its `schema()`, and `from_resolved()`, which reads each field back out of a `ResolvedSettings`. The derive adds `enabled` as the first setting, so every module can be switched off.

| Argument                        | Where      | What it does                                                    |
| ------------------------------- | ---------- | --------------------------------------------------------------- |
| `module = "..."`                | the struct | The entry's name: the module's crate name. Required.            |
| `group = "..."`                 | the struct or a field | The group the fields sit in                          |
| `default = <value>`             | a field    | The declared default; `false`, `0` or `""` when absent          |
| `description = "..."`           | a field    | The one-line description                                        |
| `min = <number>`, `max = <number>` | a field | The accepted range                                              |
| `timing = "build" \| "startup" \| "live"` | a field | The timing label; `startup` when absent                  |

A field can be a `bool`, an integer type, `f32`, `f64` or `String`. A struct, an enum or a vector is refused at compile time: one setting is one plain value, so world gravity is three settings.

`register_settings::<T>` stores a `ModuleSettingsRegistration` on the engine. It holds the entry's name and two function pointers into the module's DLL: one returns the schema, and one applies resolved values to the live manager. The registrations are keyed by entry name, so the next generation's `register` replaces them and the pointers always point into the newest image. [Manager resource](../concepts/resources.md#manager-resource) covers the manager's side in more detail.

### How does a module declare a build option?

In its `Cargo.toml`. Each row is one cargo feature that a project can turn on:

```toml
[package.metadata.pill.settings.build]
ray_tracing = { default = false, description = "Hardware ray tracing shadows" }
```

A project writes the option as `modules.pill_renderer.build.ray_tracing: true`. The option's timing is always `build`, because a cargo feature is fixed when the code is compiled.

During development, `declared_build_options` collects the options both files set. A `PILL__` variable can override an option only when a file names that option, because the environment is captured as a list of variables, not searched for every declared option. The host writes the chosen options into each module's generated wrapper crate as cargo features. A shipped build turns on the renderer's options in the shipping bundle.

> **Example:** you start a development run with `PILL__PILL_RENDERER__BUILD__RAY_TRACING=1`.
>
> - If `project_settings.yaml` writes `ray_tracing: false` under `modules.pill_renderer.build`, the variable wins, and the renderer's wrapper crate gets the `ray_tracing` feature.
> - If neither file mentions `ray_tracing`, `declared_build_options` never looks for the variable. The renderer builds without the feature.

### What does `timing` mean?

`ApplyTiming` says when a change is *meant* to take effect: `Build` (the code must be rebuilt), `Startup` (read once when the program starts) or `Live` (applied again with no restart). `pill_settings list` prints it in brackets, and the editor's tooltip turns it into "needs a rebuild", "needs a restart" or "applies live".

Nothing in the engine schedules work by this value. What actually happens to a change depends on the code that reads the setting; [When does a change reach a running project?](#when-does-a-change-reach-a-running-project) describes that, and [Exceptions and limitations](#exceptions-and-limitations) lists where the label and the behaviour disagree.

### What is a capability?

A capability is a setting that states what an embedded device's hardware can do, such as the software renderer's `shading_methods` or `filtering`. Its declaration calls `with_embedded_device_only()`.

Only an embedded device config layer may set a capability. If a project file, the local file, a build target or a `PILL__` variable sets one, the resolver reports it, names the layer, and ignores the value. Without this rule, a project could claim hardware its embedded device does not have, and the capability check would approve shaders the embedded device cannot run.

> **Example:** the `embedded_device.esp32_c6` target of `examples/cube_esp32/cube_esp32_rust` adds `shading_methods: [flat, gouraud, textured]` under `pill_software_renderer`. `pill_settings resolve --build-target embedded_device.esp32_c6` keeps the embedded device's `["flat", "gouraud"]` and warns:
>
> ```text
> warning: pill_software_renderer.shading_methods: target embedded_device.esp32_c6 sets a capability; only an embedded device config folder that the build names in `device.embedded_device` may set it
> ```
>
> `pill_settings baked` prints the same line as an error, and the shipping build stops, because a shipped build refuses every diagnostic.

## What does a settings file hold?

A parsed file is a `ProjectSettingsDocument`: a **base** `SettingsDocument`, which is everything outside `build_target_overrides:`, and a `BuildTargetOverrides` for that section. Both files, `project_settings.yaml` and `project_settings.local.yaml`, have this same shape.

### How is the base document read?

`SettingsDocument::from_yaml_value` sorts the top-level keys:

| Top-level key                                                    | What the reader does with it                                                                                 |
| ---------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------ |
| `name`, `build_binary_name`, `version`, `author`, `description`  | Skips it: these are `PROJECT_METADATA_KEYS`, the project's identity, not settings                            |
| `modules:`                                                       | Makes one entry per child, in file order. That order is the module load order. An empty list counts as an empty mapping. |
| any other key that holds a mapping                               | Makes it an entry: `host`, `engine`, `editor`, or a misspelt name the resolver reports later                 |
| any other key that holds a single value                          | Records it as a misplaced key, which the resolver reports                                                    |

A key written with nothing after it, such as `theme:`, is dropped: it means "not set", not "an empty value".

The host reads `name` and `build_binary_name` separately. Both are required: a development run stops with `MissingProjectName` or `InvalidBuildBinaryName` without them, and so does a shipping build.

A module's entry sits under `modules:` in the file, but its full path leaves that prefix out: the file's `modules.pill_physics.physics.gravity_y` is the setting `pill_physics.physics.gravity_y`. The editor adds the prefix back when it writes a module's value (`base_write_path`).

### How are build targets written?

`build_targets.rs` reads `build_target_overrides:`:

```yaml
build_target_overrides:
  embedded_device:                 # a Frontend: standalone, web or embedded device
    general:                # an Overlay every embedded device build shares
      device:               # DeviceSettings, embedded device only
        embedded_device: esp32_c6_devkitc_1_n8
        flash_use_limit_percent: 90
    targets:
      esp32_c6:             # an Overlay for the build target `embedded_device.esp32_c6`
        modules:
          pill_software_renderer:
            max_resolution: [240, 280]
```

An **overlay** is a settings document that sets only some keys, so `host:`, `engine:`, `editor:` and `modules:` mean inside it what they mean in the base document. A build is named by a `BuildTargetId`, spelled `<frontend>` for the frontend's shared settings or `<frontend>.<name>` for one build target.

| Key                              | What it does                                                                                                                              |
| -------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------- |
| `device.embedded_device`                   | the embedded device config folder the build takes its ESP-IDF settings, flash layout and renderer values from; an embedded device build names one                 |
| `device.flash_use_limit_percent` | the share of the factory app partition the image may use; 90 when unset. The build's size check reads it, and the bundle carries it in the software renderer config |
| `modules.<entry>.<key>`          | any setting the build changes, exactly as `project_settings.yaml` writes it - a runtime value included, which the bundle bakes            |

The triple is not written in the project: it comes from the embedded device config, and the embedded device config folder's `embedded_device.yaml` states it beside the chip. `--build-target` takes the build's spelling, never a target triple; the build asks the resolver what the build is and passes the embedded device config's triple to cargo.

The reader refuses shapes that would give one thing two spellings, or that make no sense for a build. Each refusal is a parse error, so the file does not load at all:

- a top-level `targets:`, which `build_target_overrides:` replaced
- a top-level `device:`, or `device:` under `standalone` or `web`
- `name` or `build_binary_name` inside an overlay: the project's identity is not changed per build
- `build_target_overrides:` or `targets:` nested inside an overlay
- a frontend key other than `general:` and `targets:`, an unknown or repeated frontend, a target named `general`, an empty target name, or a target declared twice
- a `device:` key other than `embedded_device` and `flash_use_limit_percent`, or a percentage outside 1 to 100

`BuildTargetOverrides::embedded_device` takes the target's own `device.embedded_device`, or the frontend's `general` one when the target names none. The flash limit works the same way and defaults to 90.

## How is a value resolved?

### Which layers does a build read?

`build_layers` turns the documents into a list of `SettingsLayer`s, lowest priority first. The environment and the declared default are not in that list: `resolve_layers` handles both itself.

| Priority      | Layer                                              | `SettingSource` it reports          |
| ------------- | -------------------------------------------------- | ----------------------------------- |
| 1 (lowest)    | The declared default                               | `Default`                           |
| 2             | The embedded device config folder's `pill_software_renderer.yaml`   | `EmbeddedDevice(<name>)`              |
| 3             | `project_settings.yaml`, base                      | `Project`                           |
| 4             | `project_settings.yaml`, `<frontend>.general`      | `Project`                           |
| 5             | `project_settings.yaml`, `<frontend>.<name>`       | `Target("<frontend>.<name>")`       |
| 6             | `project_settings.local.yaml`, base                | `Local`                             |
| 7             | `project_settings.local.yaml`, `<frontend>.general`| `Local`                             |
| 8             | `project_settings.local.yaml`, `<frontend>.<name>` | `Target("<frontend>.<name>")`       |
| 9 (highest)   | `PILL__<ENTRY>__<GROUP>__<KEY>`                    | `Environment`                       |

The embedded device config layer is the embedded device config's file read as the body of the `pill_software_renderer` entry (`SettingsDocument::module_body`). A `general` overlay reports its file as the source; its `origin` field, `<frontend>.general`, only labels its diagnostics.

The whole local file ranks above the whole project file, overlays included.

> **Example:** `project_settings.yaml` sets `max_resolution: [240, 280]` in the build target `embedded_device.esp32_c6`, and a person's `project_settings.local.yaml` sets `max_resolution: [240, 240]` in its base document. A build of `embedded_device.esp32_c6` that reads the local file uses `[240, 240]`, from the local file's base layer, because layer 6 ranks above layer 5.

A development run uses only layers 1, 3, 6 and 9. It passes no build target and no embedded device config, so the host calls the simpler `resolve`, which builds those layers itself.

### What does `resolve_layers` do?

Besides the layers and the environment, it takes the declared schemas and three lists of entry names:

- `loaded_entries` - the entries whose code is present, and whose settings are resolved
- `disabled_entries` - the entries the project lists with `enabled: false`
- `deferred_entries` - entries whose schema this resolution cannot know yet, such as a module before it has loaded

A schema is a `DeclaredSchema`: `Compiled` for one a module compiled, or `Scanned` for one the `pill_settings` index read from source. The resolver treats both the same way.

It then works in three steps:

1. **Every declared setting of every loaded entry.** A disabled entry gets one diagnostic, `the entry is disabled; its settings are not checked`, and is skipped. An entry that is neither loaded nor disabled is skipped without a report. Each remaining setting goes through `resolve_setting`.
2. **Everything the documents write that nothing declares.** An unknown entry is reported as `no such entry`, unless it is deferred or disabled. An unknown key is reported as `no such setting`. A module with no schema that writes any key besides `enabled` is reported as `this entry declares no runtime settings`. Misplaced top-level keys are reported too. A diagnostic from an overlay starts with the overlay's name, such as `embedded_device.esp32_c6.pill_software_renderer.max_resolutoin`.
3. **Every `PILL__` variable that no declaration accepts.** A name that is not `PILL__<ENTRY>__<KEY>` or `PILL__<ENTRY>__<GROUP>__<KEY>` is reported. So is a name that matches no declared setting, unless its entry is disabled.

With `strict`, any diagnostic turns the result into `Err(SettingsErrors)`. Without it, the diagnostics stay on `ResolvedSettings::diagnostics()` and the caller decides what to do with them.

A suggestion is the declared name closest to the written one, when the edit distance is at most a third of the written name's length, or 2 for short names.

### How is one setting resolved?

`resolve_setting` checks the places in this order and stops at the first one that has a value:

1. **A capability** looks only at embedded device config layers, and reports any other layer or variable that tried to set it.
2. **The environment.** The variable's text is parsed as the setting's kind.
3. **The highest layer that holds the path.** The value must have the setting's kind, and a number must be in range. An integer is accepted for a float setting.
4. **The declared default.**

A value that fails its check does not fall through to the next layer down. The setting gets its **declared default**, and a diagnostic names the layer that held the bad value.

> **Example:** `project_settings.yaml` sets `gravity_y: -4.0`, and the local file sets `gravity_y: "low"`. The run uses `-9.81`, the declared default, not `-4.0`. It reports `pill_physics.physics.gravity_y: project_settings.local.yaml is not usable: the file holds a text, the setting is a float`. A `PILL__` variable that does not parse behaves the same way.

A variable's text is read by the setting's kind:

| Kind    | Accepted text                                                                  |
| ------- | ------------------------------------------------------------------------------ |
| bool    | `1`, `true`, `yes`, `on` and `0`, `false`, `no`, `off`, in any case            |
| integer | a whole number                                                                 |
| float   | any number                                                                     |
| text    | anything, with surrounding spaces trimmed                                      |
| list    | items separated by commas; each item becomes text, and empty items are dropped |
| table   | refused: a table cannot be set from one variable                               |

The variable's name is `PILL__`, the entry, then the group if there is one, then the key, in capitals with `__` between the parts: `PILL__PILL_PHYSICS__PHYSICS__GRAVITY_Y`. The double underscore is the separator because crate names are full of single ones.

## How does a development run use the settings?

### What happens at startup?

The host resolves twice, because a module's schema exists only after its DLL has loaded and run `register`.

1. **The host reads the files.** `HostConfig` reads `PROJECT_PATH` and calls `ProjectSettings::read`. That reads both files once (`read_documents`); a missing `project_settings.yaml` stops the run with `ProjectSettingsFileMissing`, and a file that does not parse stops it too.
2. **It works out the module list.** `declared_modules` lists the modules in the project file's order, then adds any the local file adds. Each one is on or off by `declared_boolean`, a small reader that checks the environment, then the local file, then the project file. It needs no schema, which matters because no module schema exists yet. `host.strict_settings` is read the same way.
3. **The first resolution checks the host's own entries.** Its schemas are the host's three. The enabled modules are deferred and the disabled ones are disabled, so their settings are not checked yet. With strict settings, any diagnostic stops the run here with `ConfigError::InvalidSettings`.
4. **The host logs what it found:**
   - `a setting overrides its default`, once per `host`, `engine` or `editor` value that is not its default, with `setting`, `value` and `source` fields. The modules' values are not logged here or later.
   - `the project disables this module; its runtime settings are not checked`, once per disabled module
   - `a project setting is not used`, once per diagnostic
   - `the project declares this build overlay; a development run uses the base settings`, once per overlay
5. **It checks the values it uses itself.** `host.logging` goes through `LoggingSettings::from_text`, the same conversion a shipped build uses, and `engine.startup_scene` must be a path below `res`.
6. **It reads its switches once.** `HostSwitches::from_settings` copies `host.hot_reloading`, `host.function_hot_patching`, `host.assets_hot_reloading` and `host.renderer`, and logs `the hot reload switches`.
7. **It builds and loads the modules.** The chosen build options become features of the generated wrapper crates.
8. **The second resolution applies the modules' values.** When the modules have loaded and the project's `init` has run, `apply_declared_module_settings` resolves again with every schema the modules registered (`resolve_with_modules`). It logs the diagnostics, then calls every registration's `apply`. Each call logs `[settings] applied a module's declared settings`, `[settings] refused a module's declared settings; the module keeps the values it has`, or `[settings] the module registered settings but its manager is not in the world`.

Strict settings cannot stop the run at step 8, because the modules are already loaded. Instead, if the second resolution fails, the host logs `[settings] the project's module settings do not resolve; every module keeps the values it has` and applies nothing.

> **Example:** a project enables `pill_rendering`, `pill_renderer` and `pill_physics`, writes `enabled: false` under `pill_audio`, and sets `gravity_y: -4.0` and `engine.frame_breakdown: true`.
>
> 1. The first resolution loads `engine`, `host` and `editor`, defers the three enabled modules, and disables `pill_audio`. The host logs `a setting overrides its default` for `engine.frame_breakdown`, and `the project disables this module; its runtime settings are not checked` for `pill_audio`. Nothing looks at `gravity_y` yet, because no physics schema exists.
> 2. The host builds and loads the three modules. `pill_physics` registers its schema in `register`.
> 3. The second resolution loads the three host entries and the three modules, with every schema the modules registered. It still disables `pill_audio`, so a typo under `pill_audio` goes unreported. It reads `gravity_y` as `-4.0`, the physics manager accepts it, and the host logs `[settings] applied a module's declared settings` with `module=pill_physics`.

### When does a change reach a running project?

`apply_settings_edits` runs every update. It does work in two cases:

- **A settings file changed.** `SettingsStamp` holds each file's length and modification time. When either one moves, the host reads both files again; if they no longer parse, it keeps the values it has. `rewrite_wrappers_for_settings` compares the old and new build options. Each module whose cargo features changed is asked to rebuild and hot reload. Then every module's settings are resolved and applied again.
- **A module reloaded, rolled back or was patched.** A reload may replace a manager with one that starts at its defaults, so the host applies every module's settings again. It notices because the editor revision, a counter of reload, rollback and patch events, has moved since the last apply. Some modules, such as `pill_physics` and `pill_audio`, keep their manager across a reload; applying the same values again leaves them as they were.

The editor watches the same two files on its own. When either changes, it reads the `editor` entry again with `read_editor_settings`, so a new theme or `focus_game_on_play` value takes effect in the open editor.

| Change saved to a file                   | What the running development host does                                         |
| ---------------------------------------- | ------------------------------------------------------------------------------ |
| `modules.<module>.<group>.<key>`         | Applies the new values to the live manager at the next update; it may refuse   |
| `modules.<module>.build.<option>`        | Rewrites the wrapper crate, then rebuilds and reloads that module              |
| `modules.<module>.enabled`               | Nothing until the next start: the module list is fixed at startup              |
| anything under `host:`                   | Nothing until the next start: the switches and logging are read once           |
| anything under `engine:`                 | Nothing until the next start                                                   |
| anything under `editor:`                 | The editor reads its entry again                                               |

> **Example:** `pill_audio` is running, and you change `ear_separation` from `1.0` to `2.0` and save.
>
> 1. At the next update the stamp has moved. The build options did not change, so nothing rebuilds.
> 2. The host resolves again and calls every registration's apply.
> 3. The audio manager moves the ears and logs `[settings] audio settings applied`. The host logs `[settings] applied a module's declared settings` for `pill_audio`.
>
> If the same save also sets `ambient_sinks: 32`, the manager refuses the whole set, because a voice pool cannot change while the device is open. It logs `[settings] audio sink counts are fixed when the device opens; restart the host to change them`, and the host logs `[settings] refused a module's declared settings; the module keeps the values it has`. The ears stay at `1.0` too: a refusal covers every value of the module, not only the one that caused it. A restart does not help either; see [Exceptions and limitations](#exceptions-and-limitations).

## How does a shipped build get its values?

### How does the build resolve without compiling the modules?

The shipping tools need settings before anything is built. The renderer choice, the embedded device config, the target triple and the capability check all depend on them. So the `pill_settings` crate builds an index of every declaration by scanning the source:

- the `ModuleSettingsSchema::new(` constants, which are the host's three entries
- every `#[derive(PillSettings)]` struct and its `#[pill(...)]` arguments
- every module manifest's `[package.metadata.pill.settings.build]` table, and its `renderer_data` tag
- the shared facts: the timing names, `enabled`, `PROJECT_METADATA_KEYS` and the file names

The index holds each schema as an `OwnedSettingsSchema` and hands it to the resolver as `DeclaredSchema::Scanned`. The derive compiles the same declarations the scanner reads, so a setting has one description, not two.

The `pill_settings` tool has four commands:

| Command   | What it prints                                                                                     |
| --------- | -------------------------------------------------------------------------------------------------- |
| `list`    | every key a settings file accepts, with its default, timing and range, as a YAML file              |
| `resolve` | one project's values and their sources, as text or `--json`; the embedded device config, triple, chip and renderer |
| `baked`   | that resolution as the JSON a shipping bundle carries; fails on any diagnostic                     |
| `config` | the software renderer config one build draws with, as JSON                                                   |

`--build-target <frontend>[.<name>]` picks the build. Without it, `resolve` reads only the base documents, which is what a development run sees. `--local` adds the local file.

Python reaches the tool through `devops/core/settings_tool.py`, which runs it with `cargo run` from `modules/`. `pill.py settings` is the command-line front end: without a project it runs `list`, and with one it runs `resolve` for the build target, `standalone` by default.

```powershell
cd modules
cargo run --offline --quiet --manifest-path hosting/pill_settings/Cargo.toml --bin pill_settings -- resolve --project ../examples/cube/cube_rust --local
```
```cmd
cd modules
cargo run --offline --quiet --manifest-path hosting/pill_settings/Cargo.toml --bin pill_settings -- resolve --project ../examples/cube/cube_rust --local
```
```bash
cd modules
cargo run --offline --quiet --manifest-path hosting/pill_settings/Cargo.toml --bin pill_settings -- resolve --project ../examples/cube/cube_rust --local
```

`resolve_project` does the work for `resolve`, `baked` and `config`:

1. It reads `project_settings.yaml`, and the local file only when asked.
2. It checks that a named build target exists in one of the two files. A name the project does not declare is an error, not a quiet fall back to the frontend's shared settings.
3. It finds the embedded device config in the project file's overrides. It then reads the embedded device config folder's `pill_software_renderer.yaml` as the embedded device config layer, and its `embedded_device.yaml` for the triple and the chip.
4. It builds the layers with `build_layers`.
5. It resolves against the index, without strict mode:
   - **loaded:** every entry the index knows, listed or not, so an entry the project does not list resolves to its defaults with `enabled` off
   - **disabled:** an entry whose `enabled` some layer sets to false
   - **deferred:** a listed module the index does not know
   - **environment:** the build process's own, captured when the build runs
6. It picks the renderer: `host.renderer`, or else the first enabled module whose manifest names a `renderer_data` crate.

### How are the values baked?

`pill.py build` runs `devops/core/build.py`. After the capability check, the build calls `settings_tool.baked_settings`, which runs `pill_settings baked`:

1. **The resolution must be clean.** Any diagnostic fails the command, and the build stops with `the resolution reported N setting(s) a shipped build cannot carry`. A development run only warns about the same problems. A shipped artifact must not silently ignore something its project wrote.
2. **`BakedSettings::from_resolved` keeps what the build runs.** It always keeps `host`, `engine` and `editor`, because the engine and the frontends read them before any module registers. It keeps a module's entry only when the module is enabled.
3. **The build writes the JSON** to `build/build_meta/resolved_settings.json`, and passes it to `generate_shipping_bundle.py` with `--resolved-settings`.
4. **The generator narrows it to what the bundle links.** `settings_for_linked_entries` keeps the bundle's modules, its renderer and the three host entries.
5. **The generator writes it into the bundle's `lib.rs`** as `pub mod resolved_settings { pub const JSON: &str = r#"…"#; }`.

The web build in `devops/core/web.py` bakes its settings the same way.

```json
{
  "build_target": "standalone",
  "entries": {
    "host": { "strict_settings": { "value": { "bool": false }, "source": "default" } },
    "pill_physics": { "physics.gravity_y": { "value": { "float": -4.0 }, "source": "project" } },
    "pill_software_renderer": { "max_resolution": { "value": { "list": [ { "integer": 240 }, { "integer": 280 } ] },
                                                    "source": { "target": "embedded_device.esp32_c6" } } }
  }
}
```

### What happens when a shipped program starts?

The bundle hands the JSON to the player as `StaticProject::settings`. Once the statically linked modules have registered, `pill_player::settings::apply` runs:

1. **A build with no payload** logs `[settings] this build carries no resolved settings; every module starts at its declared defaults`.
2. **The payload is parsed** with `BakedSettings::from_json` and copied into a `ResolvedSettings` with `to_resolved`. This is not a second resolution: no layers are merged, and no default fills a gap.
3. **Values that nothing in this build declares are checked.** `unknown_paths` compares every module value with the schemas the linked modules registered; the host entries are exempt. When `host.strict_settings` is on in the payload, any such value stops the program with `ConfigError::InvalidSettings`. Otherwise each one logs `a baked setting belongs to no module this build links`.
4. **The values are applied.** The player logs every value that is not its default with its source, then calls `Engine::apply_resolved_settings`. That is the same apply call the development host uses.

A shipped program reads no settings file and no `PILL__` variable while it runs. A `PILL__` variable that was set when the build ran is already inside the payload, with `environment` as its source.

### Which values does a shipped build take from somewhere else?

Some values reach a shipped build outside the baked resolution:

| Value                                                                        | Where a shipped build gets it                                                          |
| ---------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| every module's runtime settings, and `host.strict_settings`                  | the baked resolution: every layer, including the embedded device config, the target and the build-time environment |
| the renderer the bundle links                                                | the resolution of the selected build target; the base file when the build names none   |
| the software renderer config, the embedded device config, the triple, the chip and the flash limit      | the resolution, through `pill_settings resolve` and `config`                          |
| the module list (`enabled`) and the renderer's build options                 | the base document, read by `generate_shipping_bundle.py` itself                        |
| `host.logging`, `engine.debug_draw`, `engine.frame_breakdown`, `engine.startup_scene` | the base document, written into `StaticProject` as constants                  |
| `name` and `build_binary_name`                                               | the base document                                                                      |

"The base document" means `project_settings.yaml` without `build_target_overrides:`. The local file is laid over it, key by key, when the build passes `--local_project_settings`.

> **Example:** you build `examples/cube/cube_rust` with `PILL__ENGINE__FRAME_BREAKDOWN=1` set.
>
> - The payload carries `"frame_breakdown": {"value": {"bool": true}, "source": "environment"}`.
> - When the program starts, the player logs `a setting overrides its default` for `engine.frame_breakdown`, with source `environment`.
> - The program still prints no timing report. The player turns that report on from `StaticProject::frame_breakdown`, and the bundle generator read that from `project_settings.yaml`, which does not set it.

## How does the editor read and write the settings?

The Project Settings tab shows one `ProjectSettingRow` per declared setting. `capture_project_settings` in `pill_editor/src/runner/mod.rs` builds the rows from the host's three schemas (`declared_settings_schemas`) and every schema the loaded modules registered. A row holds the value each file sets, any environment variable, the value in effect, and a `SettingProvenance` for the row's icon and tooltip.

The value in effect and its provenance come from `ProjectSettings::resolved()`. That is the host's first resolution, which holds only `host`, `engine` and `editor`. A module's row therefore shows its declared default and `Default` provenance; see [Exceptions and limitations](#exceptions-and-limitations).

An edit goes into a `SettingsLayerChoice`. `offered_layers` lists every choice: each file's base document, each frontend's `general` overlay, and each build target, first for `project_settings.yaml` and then for the local file. `write_path` turns a row's full path into the dotted path inside that layer.

`project_settings_file.rs` writes the value without parsing the file into a YAML value and writing it back. It finds the one line that holds the value and replaces only the text after `key:`. Comments, blank lines, indentation and key order stay byte for byte. Each write is one undo step, and a capability row is read-only.

[Editor](../../user_guide/editor/editor.md) in the user guide describes the tab itself.

## Exceptions and limitations

- **An explicit `enabled: false` stops a shipping build.** It does so for every module the index holds a schema for: `pill_physics`, `pill_audio`, `pill_renderer`, `pill_software_renderer` and `pill_test`. Step 1 of the resolution reports a disabled entry, a development run only logs that, and `pill_settings baked` refuses every diagnostic. Removing the entry from the file avoids it.
- **At startup, a `PILL__` variable for a module's setting is reported as naming nothing.** The first resolution defers the module's entry but still checks every variable against the schemas it has, which are only the host's three. The host logs ``a project setting is not used | settings=pill_test.fixture.gain: no setting is named by `PILL__PILL_TEST__FIXTURE__GAIN` ``. With `host.strict_settings: true`, that warning stops the run before anything loads.
- **The timing label and the real behaviour disagree in three places:**
  - `host.hot_reloading`, `host.function_hot_patching` and `host.assets_hot_reloading` are declared `Live`, but `HostSwitches` reads them once at startup.
  - The `editor` entry's settings are declared `Startup`, but the editor reads them again whenever a file changes.
  - Module settings default to `Startup`, but the development host applies every module setting again on each save.
- **Some keys skip the resolution in a shipped build.** The table in [Which values does a shipped build take from somewhere else?](#which-values-does-a-shipped-build-take-from-somewhere-else) lists them. An overlay or a `PILL__` variable that sets one of them is resolved and baked, but the build does not use it. `pill_settings list` describes overlays as changing "the entries it loads and the build options it turns on", which the bundle generator does not do yet.
- **The editor shows module settings at their defaults.** Its rows read the value in effect from `ProjectSettings::resolved()`, which only the first resolution fills. The second resolution, the one that knows the modules' schemas, is applied to the managers and then dropped. So a module's row shows its declared default with `Default` provenance, even when a file sets the value. For the same reason, no row in a development run shows an `EmbeddedDevice` or `Target` source.
- **`pill_audio` refuses any voice count other than 16, even at startup.** `register` opens the device with `AudioManager::with_defaults()`, 16 voices of each kind, and `apply_settings` refuses values that differ from the open pools. A file that sets `ambient_sinks` or `spatial_sinks` to anything else makes the manager refuse every audio setting, `ear_separation` included, on every start and in a shipped build. The restart its log message suggests does not help.
- **Only `project_settings.yaml` chooses the embedded device config.** `resolve_project` reads `device.embedded_device` and the flash limit from the project file's overrides. A `device:` block in the local file is parsed, and then ignored.
- **A table cannot be set from the environment.** A path deeper than `group.key` has no variable either, because a variable's name has at most three parts.
- **Only Rust code declares settings.** A C# project uses the same file and the extensions' settings, but it cannot declare an entry of its own.

## Where is this in the code?

| What                                                                                   | Where                                                              |
| -------------------------------------------------------------------------------------- | ------------------------------------------------------------------ |
| `SettingSpec`, `ModuleSettingsSchema`, `SettingsDocument`, `resolve`, `resolve_layers`, `build_layers`, `ModuleSettings`, `register_settings` | `modules/engine/pill_engine_core/src/settings/project.rs` |
| `build_target_overrides:`, `Frontend`, `BuildTargetId`, `Overlay`, `DeviceSettings`    | `modules/engine/pill_engine_core/src/settings/build_targets.rs`    |
| `BakedSettings`, `unknown_paths`                                                       | `modules/engine/pill_engine_core/src/settings/baked.rs`            |
| `#[derive(PillSettings)]`                                                              | `modules/engine/pill_engine_macros/src/lib.rs`                     |
| `register_module_settings`, `module_settings_schemas`, `apply_resolved_settings`       | `modules/engine/pill_engine_core/src/engine.rs`                    |
| The `host`, `engine` and `editor` entries, reading the files, the first resolution     | `modules/hosting/pill_development_host/src/project_settings.rs`    |
| The second resolution, `apply_settings_edits`                                          | `modules/hosting/pill_development_host/src/runtime.rs`             |
| The host's switches                                                                    | `modules/hosting/pill_development_host/src/switches.rs`            |
| Build options in the generated wrapper crates                                          | `modules/hosting/pill_development_host/src/generated_members.rs`   |
| The source index and the `pill_settings` tool                                          | `modules/hosting/pill_settings/`                                   |
| The Python bridge and `pill.py settings`                                               | `devops/core/settings_tool.py`, `devops/core/cli.py`               |
| Baking, and the bundle generator                                                       | `devops/core/build.py`, `devops/core/web.py`, `devops/tools/generate_shipping_bundle.py` |
| Applying baked values at startup                                                       | `modules/hosting/pill_player/src/settings.rs`, `static_project.rs` |
| The editor's rows, layers and comment-keeping writer                                   | `modules/editor/pill_editor_core/src/project_settings.rs`, `project_settings_file.rs` |
| An embedded device config's renderer values and identity                                                 | `modules/frontends/pill_embedded/res/embedded_device_configs/<name>/`       |

Related pages:

- [Hosting](../levels/hosting/hosting.md#configuration) - the host's own configuration.
- [Resources](../concepts/resources.md#manager-resource) - the manager side of a module's settings.
- [Build configurations](build_configurations.md) - the two modes, the shipping pipeline every target shares, and build targets.
- [Embedded device builds](targets/embedded_device_target.md#how-are-an-embedded-device-config-s-settings-chosen) - the embedded device config folders and how an embedded device config's settings are chosen.
- [Environment variables](environment_variables.md) - every variable Pill reads, including `PILL__`.
