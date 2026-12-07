# Routes Graph

Adds a routes graphs editor to the IDE.

A plugin for the **GameMaker LTS 2026 IDE** by gmclan.org.

Made by @gnysek from [gmclan.org](https://gmclan.org).

> [!CAUTION]
> **Not affiliated with, endorsed by, or maintained by YoYo Games.** This
> is a third-party, unofficial plugin built against internal, undocumented
> IDE assemblies - it can break with any future GameMaker release, and
> YoYo Games has stated they will not make any accommodations for plugins
> in their release schedule. **Please report bugs and issues about this
> plugin [here](#bug-reports), never to YYG.**

> [!WARNING]
> **Do not report bugs about this plugin to YoYo Games.** See the "Bug reports" and "Disclaimer" sections at the bottom of this page.

> [!IMPORTANT]
> Transparency notice: this plugin was made with the help of AI, but QA is always done by a human.

![A room with a graph and trigger areas, drawn in the Room Editor](img/graph-example.png)

## What it does

A generic graph editor inside the Room Editor: nodes and edges per room, drawn over the room, plus **trigger areas**
(circle, ellipse, rectangle, triangle, polygon). The plugin does not interpret anything about your game - costs,
movement rules, what a zone does and the like are yours to define.

**Start here:**

- [Using the exported graph](graph-usage.md) - get a node, list its neighbours, follow connections, find a route with
  or without Dijkstra ([po polsku](graph-usage.pl.md)).
- [Trigger areas](trigger-areas.md) - draw zones and test points against them with one call
  ([po polsku](trigger-areas.pl.md)).
- Open **Plugins → Routes Graph Settings...** in a project and press **Setup Graphs for this project** to begin.

- The graph lives in the Room Editor's **Layers** panel as a **Routes Graph** row. It is not a room layer: nothing is
  added to the room file.
  - **+** (Create Layer) → **Graph** adds a graph to the room.
  - Click the row to edit; click any layer or the UI Folder to stop. Each open room remembers its own choice.
  - The eye shows or hides the graph, the gear opens the settings.
  - The trash button, the Delete key, or **Delete Graph** in the row's right click menu, removes the room's graph (after a question).
- While editing, the panel next to the layers lists the room's nodes and areas: click to select, Delete to remove, double click for
  properties.
- Tool palette: move, add, connect (two-way; with one-way edges allowed, its dropdown also offers one-way),
  change edge direction, draw area, properties, delete, disconnect (right click
  deletes in add/move mode, double click opens properties). Undo/redo uses the IDE's own stack.
- Nodes have a name, a colour, optional links to room instances, tags and properties; edges can be directed and have
  properties. Node ids are unique across the project and never reused.
- **Trigger areas**: draw a circle, ellipse, rectangle, triangle or any simple polygon (no rotation, up to 32 points).
  They are exported as GML objects with `contains(x, y)`, `rectangle_in(...)` and `instance_in(inst)`, built once
  and mostly backed by GameMaker's own `point_in_*` and `rectangle_in_*` functions. See [Trigger areas](trigger-areas.md).
- Optional links between rooms (a table in the plugin settings tab).
- Export: choose a script in the settings tab and the plugin writes an enum of the nodes plus a function with the
  graph data into it (same name as the script), plus `<script>_get_room(room)` with one room's nodes, edges, areas
  and connected groups, automatically when you save the project (running or building the game saves it first). Validation problems are
  reported in the Output console.
- Finding routes: the plugin only describes the graph. [graph-usage.md](graph-usage.md) shows how to list neighbours,
  find the route with the fewest steps in about twenty lines of GML, or find the shortest one with
  [gmclan-org/dijkstra-graph](https://github.com/gmclan-org/dijkstra-graph) ([po polsku](graph-usage.pl.md)).
- Renaming or duplicating a room carries its graph along.
- An installed but unused plugin leaves no files in your project: nothing is written until you press **Setup Graphs for
  this project** in **Plugins → Routes Graph Settings...**.
- Settings are in one tab with sections (output, graph features, naming, validation and export) and a second tab for
  links between rooms. A **Delete all graphs** button (asks twice) clears every room's graph.
- Safety copies (`*.graph.bak`, `*.graph.external.bak`) are added to the project's `.gitignore` when it has one.

## Install

### Option A: manual (no GMPM needed)

1. Download the latest release and unzip/clone this repo - the `build\` folder has `RoutesGraph.dll` + `RoutesGraph.gmplugin` next to the installer.
2. Run `build\manual-install.ps1` (PowerShell): `powershell -ExecutionPolicy Bypass -File build\manual-install.ps1`
3. Launch GameMaker LTS 2026.

### Option B: GMPM (GameMaker Project Manager)

TODO once this plugin is registered with a package source - see the release's `build\package\` folder / `.tgz` asset.

## Uninstall

Run `build\manual-uninstall.ps1`: `powershell -ExecutionPolicy Bypass -File build\manual-uninstall.ps1`

## Your data, and reloading from disk

Where the data lives (all plain text, in the project folder):

- `rooms/<Room>/<Room>.graph` - the nodes and edges of one room.
- `RoutesGraph.graph` (next to the `.yyp`) - the plugin settings, the links between rooms and the node id counter.
- The generated script you chose in the plugin settings (the plugin overwrites the whole script on every export,
  so use a script of its own). Nothing else in your project is edited.

What happens when files change outside the IDE (another tool, a script, git):

- The files are read when a room or the project is opened. The export always reads the files from disk.
- While a room is open the plugin checks its `.graph` file about twice a second. If the file was changed
  outside the plugin and the plugin has no unsaved edits for that room, it **reloads the file**. The
  settings file `RoutesGraph.graph` is re-read in the same way.
- If the plugin does have unsaved edits for that room, it keeps them, saves the other version next to the file as
  `<Room>.graph.external.bak` and prints a message in the Output console. Your edits then win on the next save.
- A file the plugin cannot read (broken JSON, a half-written file) is never overwritten: it is reported in the
  Output console and read again as soon as it changes.
- Node ids found in any graph file on disk are never handed out again, so files generated by another tool and the
  plugin do not collide.
- Closing a project writes pending changes first and then drops everything the plugin held about it.

This behaviour is new: keep the project under version control (or make a copy) before you generate graph
files automatically, and check the Output console for `[RoutesGraph]` messages the first time.

> [!TIP]
> If you like this plugin, please consider donating - the money goes into supporting the non-commercial website gmclan.org.
>
> [![Ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/gnysek)
> [![Buy me a coffee](https://img.shields.io/badge/%E2%98%95%20Buy%20me%20a%20coffee%20-%20buycoffe.to-FFDD00?style=for-the-badge)](https://buycoffee.to/gnysek)

## Changelog

See [CHANGELOG.md](CHANGELOG.md).

## Bug reports

Found a problem or have an idea? Open an issue in this repository:
https://github.com/gmclan-org/gm-plugin-graph-editor/issues

Please include your GameMaker version (LTS or Beta, with the build number), what you did, what you expected, and any
`[RoutesGraph]` lines from the Output console. **Never report problems with this plugin to YoYo Games.**

## Disclaimer

This is an unofficial, third-party plugin. It is not affiliated with, endorsed by, or supported by YoYo Games. It uses
internal, undocumented parts of the GameMaker IDE, so any GameMaker update may break it. It is provided as is, without
warranty - keep your project under version control or make a backup before using it.
