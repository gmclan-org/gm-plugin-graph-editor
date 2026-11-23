# Changelog

## v0.1.1 - 2026-11-23

- Exported `inst` is now a reference to the room instance (`noone` when the node has none) instead of a string with its name. Code that read `inst` as a string needs updating; use `instance_exists(node.inst)`.
- The export no longer rewrites the script, graph files or settings when only line endings differ; `.gitignore` additions keep the file's own line endings.

## v0.1.0

First release.

- Graph editor in the Room Editor: nodes, edges (optionally directed), colours, tags, properties, optional instance links.
- Optional links between rooms.
- Settings tab and automatic export of an enum and graph data function into a chosen script.
- Rooms keep their graph when renamed or duplicated; external changes to graph files are reloaded.
- No files are created in a project until the plugin is used.
