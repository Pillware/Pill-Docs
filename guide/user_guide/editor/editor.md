# Editor

## Summary

The editor shows your project while it runs: the scene in one or more viewports, the entities and their components, the assets, and the systems. It runs in development mode, so code and asset changes reload while it is open. You start it like the standalone frontend: point `PROJECT_PATH` at your project and run `pill_editor`.

## How do I run the editor?

One command builds it and starts it, from the repository root:

```powershell
python devops/tools/pill.py run examples/my_project --editor
```
```cmd
python devops/tools/pill.py run examples/my_project --editor
```
```bash
python devops/tools/pill.py run examples/my_project --editor
```

`pill.py` resolves the project, builds `pill_editor` from `modules/` and starts it with `PROJECT_PATH` pointing at your project, so the editor is always built right before it starts. `--print-command` prints the line it runs, without running it.

To build the editor without starting it, build it on its own and start it with `PROJECT_PATH` set, from the `modules/` folder:

```powershell
cd modules
cargo build --package pill_editor
$env:PROJECT_PATH = "../examples/my_project"
./target/debug/pill_editor
```
```cmd
cd modules
cargo build --package pill_editor
set PROJECT_PATH=../examples/my_project
target\debug\pill_editor.exe
```
```bash
cd modules
cargo build --package pill_editor
export PROJECT_PATH="../examples/my_project"
./target/debug/pill_editor
```

`PROJECT_PATH` names the folder that holds `project_settings.yaml`, or the `.csproj` for a C# project. The editor then builds your project and its extensions, loads them, and opens its window.

**Build the editor right before you start it.** The editor shares the engine's DLLs with the other programs in `modules/`. If you build something else in between, such as `pill_standalone` or a test, the DLLs may no longer match the editor, and it fails to start. Running `cargo build --package pill_editor` again fixes that.

## How do I run the editor in the browser?

Build the web version with `pill.py run --web --editor`, which writes it to your project's `build/web` folder. Then serve that folder over HTTP.

```powershell
python devops/tools/pill.py run examples/my_project --web --editor
python -m http.server 8000 -d examples/my_project/build/web
```
```cmd
python devops/tools/pill.py run examples/my_project --web --editor
python -m http.server 8000 -d examples/my_project/build/web
```
```bash
python devops/tools/pill.py run examples/my_project --web --editor
python -m http.server 8000 -d examples/my_project/build/web
```

Open `http://localhost:8000` in a browser that supports WebGPU. The web version supports Rust projects only, and it has no hot reload.

## How do I edit my project's settings in the editor?

Open the **Project Settings** tab. It lists every setting your project, the engine, the host, the editor and the loaded modules declare, with the value in effect and where that value came from: the default, `project_settings.yaml`, `project_settings.local.yaml`, an environment variable, an embedded device config, or one of your build targets.

An edit does not change what the run uses until the file it writes is re-read, but the tab always shows the resolved value, so a write to a build target shows the value a shipped build would use.

### Where does an edit land?

Pick a **layer** at the top of the tab. A layer is one of:

| Layer                        | What it edits                                                          |
| ---------------------------- | ---------------------------------------------------------------------- |
| `project_settings.yaml`      | the file's own settings, which a development run reads                 |
| `<frontend>.general`         | the settings every build of that frontend shares                       |
| `<frontend>.<name>`          | one named build target                                                 |

Each layer is offered twice: once for `project_settings.yaml` and once for the local override, which is marked `(local)` and never commits. `Set` writes the row's value into the picked layer, and `Reset` removes the key from that layer's file. Both keep every other byte of the file: comments, blank lines and key order.

A capability row - what an embedded device's processor can draw - is read-only, and its source reads `embedded_device <name>`.

### How do I manage build targets?

The **Build targets** section lists the targets the picked file holds, grouped by frontend. Each row has:

- an **embedded device config** picker, on an embedded device target, listing the folders under `modules/frontends/pill_embedded/res/embedded_device_configs/`
- a **rename** control, which keeps everything inside the target
- a **delete** control, which takes the comment above the target with it

A name field under each frontend adds a target with nothing in it: it uses the frontend's shared settings until a row writes into it.

Every settings edit is one undo step, so `Ctrl+Z` puts the file back byte for byte.

The web version of the editor shows the same rows read-only: it has no project file to write, so every settings write verb is refused there.

## Where does the editor keep its settings?

The editor saves its layout, preferences and keybindings in a `RustHybridEcs` folder:

| System           | Folder                                                                                              |
| ---------------- | --------------------------------------------------------------------------------------------------- |
| Windows          | `%LOCALAPPDATA%\RustHybridEcs`                                                                      |
| Linux and others | `$XDG_STATE_HOME/RustHybridEcs`, or `~/.local/state/RustHybridEcs` when `XDG_STATE_HOME` is not set |

Delete that folder to return the editor to its default layout.

---

<p style="color: #f5c518; font-size: 2.5em; font-weight: bold; text-align: center;">🚧 UNDER CONSTRUCTION 🚧</p>

The editor is still being built, so this guide does not describe its panels, tools and workflows yet. They change too often for a description to stay correct.

What you can rely on today:

- The commands above start the editor.
- The editor only runs in development mode. It is never part of a shipped project.
- Pill is developed and tested on Windows. The editor has not been tested on other systems.

This guide will cover the editor's features once they settle.
