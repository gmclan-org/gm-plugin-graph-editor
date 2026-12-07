# Using the exported graph

[Wersja polska](graph-usage.pl.md) · [Trigger areas](trigger-areas.md) · [Back to README](README.md)

![A room with a graph (cyan edges between orange nodes) and trigger areas](img/graph-example.png)

Routes Graph **describes** your graph; it does not walk it. Everything you draw is exported into one script as plain
GML data, and this page shows how to use that data:

1. [Set it up and export](#1-set-it-up-and-export)
2. [What is in the exported script](#2-what-is-in-the-exported-script)
3. [Getting a node](#3-getting-a-node)
4. [Following the connections (no library needed)](#4-following-the-connections-no-library-needed)
5. [Finding a route without Dijkstra: fewest steps](#5-finding-a-route-without-dijkstra-fewest-steps)
6. [Finding the shortest route with Dijkstra (optional)](#6-finding-the-shortest-route-with-dijkstra-optional)
7. [Tips](#7-tips)

The examples use the script name `graph_data` and the enum name `Node`. Yours are whatever you picked in the settings.

---

## 1. Set it up and export

1. Open a project and choose **Plugins → Routes Graph Settings...**
2. Press **Setup Graphs for this project**. Until you do, the plugin writes nothing into your project.
3. Pick the **script that receives the generated code** (use a script of its own: it is overwritten on every export).
4. Add a graph to a room (**+** in the Layers panel → **Graph**), then draw nodes and edges. The script is regenerated when you save the project
   (running or building the game saves it first). **Export now** in the settings does it on demand.

That is all: from now on `graph_data()` and the `Node` enum exist in your game.

---

## 2. What is in the exported script

```gml
enum Node { room_a_door, room_a_hall, room_b_door, ... }   // one entry per node

var _g = graph_data();   // builds the data once, returns the SAME struct every time. Do not modify or destroy it.

_g.nodes   // array indexed by the enum value: { room, inst, x, y, group, tags, props }
_g.edges   // array of { a, b, directed, length, props }  - connections inside ONE room
_g.links   // array of { a, b, directed, props }          - connections between nodes of DIFFERENT rooms
```

| Field | Meaning |
|---|---|
| `a`, `b` | the two ends, as enum values (`Node.room_a_door`) |
| `directed` | `false`: you can go both ways. `true`: only `a` → `b` (needs *One-way edges allowed* in the settings) |
| `length` | distance between the two nodes in pixels (edges only; links have none) |
| `room` | the room asset the node is in (`room_a`, not a string) |
| `group` | number of the node's connected group within its room (see [Getting a room](#getting-a-room)) |
| `inst` | a reference to the linked room instance, or `noone` (only with *Instance linking* on) |
| `tags`, `props` | what you typed in the Properties window (only with *Tags* / *Properties* on) |

> [!IMPORTANT]
> A **two-way edge is stored once** (`a` → `b`). If you want to walk it from `b` to `a`, you add the reverse yourself.
> Section 4 shows a helper that does it for you.

Node ids are never reused, so after you delete nodes the enum can have gaps. Skip entries that are not structs:
`if (!is_struct(_n)) continue;`.

---

## 3. Getting a node

**By name** - the enum entry is the node:

```gml
var _door = graph_data().nodes[Node.room_a_door];
show_debug_message($"door is at {_door.x}, {_door.y} in room {room_get_name(_door.room)}");
```

**Its properties and tags** (what you defined in the editor, e.g. `cost=2; locked=true`):

```gml
var _node = graph_data().nodes[Node.room_a_door];
if (_node.props[$ "locked"] ?? false) show_debug_message("closed");
if (array_contains(_node.tags, "spawn")) show_debug_message("a spawn point");
```

<a id="getting-a-room"></a>
**Everything in one room** - prepared at export, so nothing is searched at run time:

```gml
var _r = graph_data_get_room(room);   // undefined when the room has no nodes and no areas
if (_r != undefined) {
    _r.nodes    // enum values of the room's nodes
    _r.edges    // the same structs as in graph_data().edges
    _r.areas    // the same structs as in graph_data_areas.list
    _r.groups   // arrays of enum values, one per separate graph in the room
    show_debug_message($"{array_length(_r.groups)} separate graph(s)");
}
```

A **group** is a set of nodes connected by edges inside the room. It need not be a tree (loops are fine), and a node
without edges is a group of its own. `nodes[n].group` is the index into `groups`, so two nodes of the same room are
connected when their `group` is equal. Edge direction and links between rooms are not taken into account: with one-way
edges, being in one group does not mean you can get from `a` to `b`.

**The node nearest to a point** (for example the player):

```gml
function routes_nearest_node(_x, _y, _room) {
    var _nodes = graph_data().nodes, _best = -1, _best_d = infinity;
    for (var i = 0; i < array_length(_nodes); i++) {
        var _n = _nodes[i];
        if (!is_struct(_n) || _n.room != _room) continue;
        var _d = point_distance(_x, _y, _n.x, _n.y);
        if (_d < _best_d) { _best_d = _d; _best = i; }
    }
    return _best;   // an enum value, or -1 when the room has no nodes
}

var _start = routes_nearest_node(obj_player.x, obj_player.y, room);
```

**The linked instance** (a node you attached to an instance with the padlock):

```gml
var _inst = graph_data().nodes[Node.room_a_door].inst;
if (instance_exists(_inst)) _inst.image_blend = c_yellow;   // the instance exists only while its room is loaded
```

---

## 4. Following the connections (no library needed)

The export lists connections once. For walking the graph you want "which nodes can I reach from here?". Build that list
once and keep it - it is a static structure:

```gml
/// @returns {Array<Array<Struct>>} for each node id: the list of { to, length, props } you can go to from it
function routes_adjacency() {
    static _adj = undefined;
    if (_adj != undefined) return _adj;

    var _g = graph_data();
    _adj = [];
    for (var i = 0; i < array_length(_g.nodes); i++) _adj[i] = [];

    // edges (inside rooms) and links (between rooms) work the same way
    var _all = array_concat(_g.edges, _g.links);
    for (var i = 0; i < array_length(_all); i++) {
        var _e = _all[i];
        var _len = _e[$ "length"] ?? 1;                       // links have no length
        array_push(_adj[_e.a], { to: _e.b, length: _len, props: _e[$ "props"] });
        if (!_e.directed) array_push(_adj[_e.b], { to: _e.a, length: _len, props: _e[$ "props"] });
    }
    return _adj;
}
```

Now the neighbours of a node are one line:

```gml
var _next = routes_adjacency()[Node.room_a_hall];   // [ { to, length, props }, ... ]
for (var i = 0; i < array_length(_next); i++) {
    show_debug_message($"can go to node {_next[i].to}, {_next[i].length} px away");
}
```

A **link** (door between rooms) is just a connection whose two nodes have a different `room`. When you walk over one you
change rooms:

```gml
var _from = graph_data().nodes[_a];
var _to = graph_data().nodes[_b];
if (_from.room != _to.room) room_goto(_to.room);   // you went through a link
```

Two ready uses:

```gml
// a patrol: a random neighbour each time
function routes_random_neighbour(_node) {
    var _list = routes_adjacency()[_node];
    return array_length(_list) == 0 ? -1 : _list[irandom(array_length(_list) - 1)].to;
}

// "can I get directly from a to b?"
function routes_connected(_a, _b) {
    var _list = routes_adjacency()[_a];
    for (var i = 0; i < array_length(_list); i++) if (_list[i].to == _b) return true;
    return false;
}
```

---

## 5. Finding a route without Dijkstra: fewest steps

If every step costs the same (grid-like routes, "go through the fewest rooms/doors"), a breadth-first search is all you
need - about twenty lines and no extra scripts:

```gml
/// @returns {Array<Real>|Undefined} node ids from start to end (both included), or undefined when there is no route
function routes_path_hops(_from, _to) {
    var _adj = routes_adjacency();
    var _n = array_length(_adj);
    var _prev = array_create(_n, -1);
    var _seen = array_create(_n, false);
    var _queue = [_from], _head = 0;
    _seen[_from] = true;

    while (_head < array_length(_queue)) {
        var _cur = _queue[_head++];
        if (_cur == _to) break;
        var _list = _adj[_cur];
        for (var i = 0; i < array_length(_list); i++) {
            var _next = _list[i].to;
            if (_seen[_next]) continue;
            _seen[_next] = true;
            _prev[_next] = _cur;
            array_push(_queue, _next);
        }
    }
    if (!_seen[_to]) return undefined;

    var _path = [_to];
    while (_path[0] != _from) array_insert(_path, 0, _prev[_path[0]]);
    return _path;
}

var _path = routes_path_hops(Node.room_a_door, Node.room_c_exit);
if (_path != undefined) {
    for (var i = 0; i < array_length(_path); i++) {
        var _n = graph_data().nodes[_path[i]];
        show_debug_message($"step {i}: {_n.x}, {_n.y}");
    }
}
```

It respects one-way edges (the adjacency list from section 4 only has the allowed directions) and works across rooms.
It finds the route with the **fewest steps**, not the shortest in pixels. For that, use the next section.

---

## 6. Finding the shortest route with Dijkstra (optional)

When the **length** (or a cost you defined) matters, use a real shortest-path search. The small
[gmclan-org/dijkstra-graph](https://github.com/gmclan-org/dijkstra-graph) library does it and takes the data above as is.

### 6.1 Add the pathfinding scripts

Copy the scripts from [dijkstra-graph](https://github.com/gmclan-org/dijkstra-graph) into your project (import them
from the repo's `.yyp`, or copy the `.gml` files): `graphs`, `graph_vertexes` and `graph_search`.

You need `sd_graph`, `sd_graph_vertex` and `sd_graph_search`. The rest of that repo (`graph_load`, `create_named_node`,
`obj_node`, ...) is only a demo editor and is **not** needed, because this plugin replaces it.

Dijkstra-graph identifies vertices by **string** names, while the export uses enum values. The simplest bridge is
`string(<enum value>)` as the vertex name.

### 6.2 Build the search graph from the export

```gml
/// @returns {Struct.sd_graph}
function routes_build_search_graph() {
    var _data = graph_data();
    var _graph = new sd_graph();

    // vertices
    for (var i = 0, n = array_length(_data.nodes); i < n; i++) {
        if (!is_struct(_data.nodes[i])) continue; // unused id
        _graph.add(new sd_graph_vertex(string(i)));
    }

    // edges inside rooms, then links between rooms
    var _all = array_concat(_data.edges, _data.links);
    for (var i = 0, n = array_length(_all); i < n; i++) {
        var _e = _all[i];
        var _a = _graph.get_vertex(string(_e.a));
        var _b = _graph.get_vertex(string(_e.b));

        // edges have a length, links do not: use a property you defined (here "cost"), or a fallback
        var _cost = _e[$ "length"] ?? (_e[$ "props"] ?? {})[$ "cost"] ?? 1;

        _a.connect(_b, _cost);                   // a -> b
        if (!_e.directed) _b.connect(_a, _cost); // b -> a only for undirected ones
    }
    return _graph;
}
```

How the directions map:

- `graph.connect(a, b, dist)` creates a connection **both ways**: an *undirected* edge.
- `vertex_a.connect(vertex_b, dist)` creates **only one way** (a → b): a *directed* edge.

The plugin has both kinds, so the example calls `vertex.connect` directly: always `a → b`, and `b → a` only when the
edge is not directed. Shortcut when you never use one-way edges: `_graph.connect(string(_e.a), string(_e.b), _cost)`.

Want costs other than pixel distance (terrain, locked doors)? Give edges a numeric property in the plugin (say `cost`)
and use `_e.props.cost` instead of `_e.length`.

The graph is static, so build it once (for example in a controller's Create event) and reuse it.

### 6.3 Find a route

```gml
// once
global.routes = routes_build_search_graph();

// whenever you need a route
var _search = new sd_graph_search(global.routes, string(Node.room_a_door), string(Node.room_c_exit));
_search.pass(); // searches everything in one go
var _r = _search.result();

if (_r.found) {
    show_debug_message($"distance: {_r.distance}");
    for (var i = 0; i < array_length(_r.path); i++) {
        var _id = real(_r.path[i]);              // back from string to the enum value
        var _node = graph_data().nodes[_id];
        show_debug_message($"go to {_node.x}, {_node.y} in {room_get_name(_node.room)}");
    }
}
```

`result()` returns `{ finished, found, time_taken, path, distance }`. `path` holds your node ids (as strings) from start
to end, so `real()` gives you the enum value back. When a step crosses a link (the two nodes' `room` values differ),
that is where you change rooms.

For big graphs you can spread the search over several frames:

```gml
global.search = new sd_graph_search(global.routes, string(Node.room_a_door), string(Node.room_c_exit), infinity, 500); // ~500 us per pass

// Step event
if (global.search != undefined and global.search.pass()) {
    var _r = global.search.result();
    global.search = undefined;
    // use _r
}
```

---

## 7. Tips

- **Rebuild after editing.** The script is regenerated when you save; restart the game (or recreate your cached
  structures) to see new nodes.
- **Never modify** the struct returned by `graph_data()`; copy what you need.
- **Which room is "now"?** A node's `room` is a room asset: compare it with the built-in `room`.
- Set `OPTION_SHOW_GRAPH_DEBUG` to `false` in dijkstra-graph's `graphs` script once everything works, or the search
  prints every visited node to the console.
- `sd_graph_search` keeps a list of every vertex, so create a fresh one for each query.
- Instance links are optional. `inst` is `noone` for nodes without one; check `instance_exists()` before use.
- Settings can switch off *Instance linking*, *Tags* and *Properties*: the matching fields are then missing from the
  exported records (read them with `node[$ "props"]` if you want code that survives either setting).
