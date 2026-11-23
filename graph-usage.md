# Using the exported graph: finding a route

[Wersja polska](graph-usage.pl.md)

Routes Graph only *describes* a graph. It does not search it. This page shows how to feed the exported data into
[gmclan-org/dijkstra-graph](https://github.com/gmclan-org/dijkstra-graph), a small GameMaker Dijkstra implementation,
to find the shortest path between two nodes.

## 1. What the plugin exports

In the plugin settings you choose a script (say `graph_data`). On every save the plugin overwrites it with:

- an enum of all nodes (name configurable, here `Node`), e.g. `Node.hub_a`, `Node.hub_b`, ...
- a function with the same name as the script, returning one shared struct:

```gml
var _g = graph_data();
_g.nodes   // array indexed by the enum value: { room, inst, x, y, tags, props } (unused ids are undefined)
_g.edges   // array of { a, b, directed, length, props }  - inside one room; a and b are enum values
_g.links   // array of { a, b, directed, props }          - between nodes of DIFFERENT rooms
```

`length` is the pixel distance between the two nodes. A `directed: false` edge is stored **once**; the consumer adds
the reverse direction itself. Do not modify or destroy the returned struct.

## 2. Add the pathfinding scripts

Copy the scripts from [dijkstra-graph](https://github.com/gmclan-org/dijkstra-graph) into your project (import them
from the repo's `.yyp`, or copy the `.gml` files): `graphs`, `graph_vertexes` and `graph_search`.

You need `sd_graph`, `sd_graph_vertex` and `sd_graph_search`. The rest of that repo (`graph_load`, `create_named_node`,
`obj_node`, ...) is only a demo editor and is **not** needed, because this plugin replaces it.

Dijkstra-graph identifies vertices by **string** names, while the export uses enum values. The simplest bridge is
`string(<enum value>)` as the vertex name.

## 3. Build the dijkstra graph from the export

```gml
/// @returns {Struct.sd_graph}
function routes_build_search_graph() {
    var _data = graph_data();
    var _graph = new sd_graph();

    // vertices
    for (var i = 0, n = array_length(_data.nodes); i < n; i++) {
        if (_data.nodes[i] == undefined) continue; // unused id
        _graph.add(new sd_graph_vertex(string(i)));
    }

    // edges inside rooms, then links between rooms
    var _all = array_concat(_data.edges, _data.links);
    for (var i = 0, n = array_length(_all); i < n; i++) {
        var _e = _all[i];
        var _a = _graph.get_vertex(string(_e.a));
        var _b = _graph.get_vertex(string(_e.b));

        // edges have a length, links do not: use a property you defined (here "cost"), or a fallback
        var _cost = _e[$ "length"] ?? _e.props[$ "cost"] ?? 1;

        _a.connect(_b, _cost);                 // a -> b
        if (!_e.directed) _b.connect(_a, _cost); // b -> a only for undirected ones
    }
    return _graph;
}
```

Notes:

- Directed vs undirected: dijkstra-graph has two ways of connecting, and they differ in direction.
  - `graph.connect(a, b, dist)` creates a connection **both ways** (a -> b and b -> a). That is an *undirected* edge.
  - `vertex_a.connect(vertex_b, dist)` creates **only one way** (a -> b). That is a *directed* edge.

  The plugin supports both kinds, so the example calls `vertex.connect` directly: always `a -> b`, and `b -> a` only
  when the edge is not directed (`directed: false`). For a directed edge only `a -> b` exists, so the search can go
  from `a` to `b` but never back. Equivalent shortcut for undirected edges only: `_graph.connect(string(_e.a), string(_e.b), _cost)`.
- Want costs other than pixel distance (terrain, locked doors)? Give edges a numeric property in the plugin (say
  `cost`) and use `_e.props.cost` instead of `_e.length`.
- The graph is static, so build it once (for example in a controller's Create event, or keep it in a global) and reuse it.

## 4. Find a route

```gml
// once
global.routes = routes_build_search_graph();

// whenever you need a route
var _search = new sd_graph_search(global.routes, string(Node.hub_a), string(Node.hub_d));
_search.pass(); // searches everything in one go
var _r = _search.result();

if (_r.found) {
    show_debug_message($"distance: {_r.distance}");
    for (var i = 0; i < array_length(_r.path); i++) {
        var _id = real(_r.path[i]);              // back from string to the enum value
        var _node = graph_data().nodes[_id];
        show_debug_message($"go to {_node.x}, {_node.y} in {_node.room}");
    }
}
```

`result()` returns `{ finished, found, time_taken, path, distance }`. `path` holds your node ids (as strings) from
start to end, so `real()` gives you the enum value back and `graph_data().nodes[id]` gives you the position, room,
tags and properties. When a step crosses a link (the two nodes' `room` values differ), that is where you change rooms.

For big graphs you can spread the search over several frames, which is what the constructor's extra arguments are for:

```gml
global.search = new sd_graph_search(global.routes, string(Node.hub_a), string(Node.hub_d), infinity, 500); // ~500 us per pass

// Step event
if (global.search != undefined and global.search.pass()) {
    var _r = global.search.result();
    global.search = undefined;
    // use _r
}
```

## Tips

- Set `OPTION_SHOW_GRAPH_DEBUG` to `false` in `graphs` (dijkstra-graph's macro) once everything works, or the search
  prints every visited node to the console.
- `sd_graph_search` keeps a list of every vertex, so create a fresh one for each query; do not reuse a finished search.
- Instance links in the export are optional. When enabled, `_node.inst` is a reference to the room instance the node is
  attached to, or `noone` when it has none. Check it with `instance_exists(_node.inst)` before use: the instance exists
  only while its room is loaded.
- After you add or move nodes the script is regenerated on save; rebuild your search graph afterwards (restart the game).
