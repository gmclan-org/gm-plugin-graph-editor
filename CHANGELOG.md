# Changelog

## v0.2.2 - 2026-11-30

- Fixed: installing from the GMPM registry failed ("Could not find a part of the path ...gm-plugin-graph-editor"). The package's package.json name/destination now match the registry id (@gmclan-org/gm-plugin-graph-editor). v0.2.1 cannot be installed via GMPM - use v0.2.2 or newer.

## v0.2.1 - 2026-11-29

- Fixed: nodes, edges and trigger areas were not drawn (and could not be created) in a room with a visible Filter or Effects layer. The overlay now lives inside the room container, so it is drawn together with the layers.

## v0.2.0 - 2026-11-24

- **Trigger areas**: circle, ellipse, rectangle, triangle and polygon, drawn in the room editor with a shape button
  (dropdown with icons) and exported as `<script>_areas()` with `contains(x, y)`; see [trigger-areas.md](trigger-areas.md).
  Areas live in the room's `.graph` file, follow room rename/duplicate and support undo/redo.
- **Setup step**: a project has to be set up first (**Plugins › Routes Graph Settings...** › *Setup Graphs for this
  project*). Until then the plugin writes no files, so renaming a room in a project that does not use it no longer
  creates `RoutesGraph.graph`.
- New **Plugins › Routes Graph Settings...** menu entry (joins an existing "Plugins" menu).
- Settings redesigned: sections, two tabs (Settings / Links between rooms), prefixes for new nodes and areas,
  **Unlink missing instances**, **Delete all graphs** (asks twice).
- Links between rooms: the same link cannot be added twice; trash icon instead of "X".
- Export no longer writes a link to a room instance that does not exist any more (it is exported as `noone`).
- Pending changes are saved after 5 seconds without edits, not only on project save.
- Docs: new guides for using the graph (neighbours, routes with and without Dijkstra) and for trigger areas.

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
