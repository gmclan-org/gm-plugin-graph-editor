# Trigger areas

[Wersja polska](trigger-areas.pl.md) · [Using the exported graph](graph-usage.md) · [Back to README](README.md)

![Trigger areas drawn in a room: polygons, a circle, an ellipse, a triangle and a rectangle, next to a graph](img/graph-example.png)

Trigger areas are shapes you draw in the room editor - **circle, ellipse, rectangle, triangle or any simple polygon**.
They are separate from the graph (no edges, no nodes) and are exported as ready-to-use GML objects with a
`contains(x, y)` test, so "is the player inside this zone?" is one line of code. The plugin does not decide what a
zone *means*: you do, in your own code.

Typical uses: a door or cutscene trigger, a safe zone, a damage field, a camera zone, a place where something spawns.

1. [Drawing areas](#1-drawing-areas)
2. [Naming and editing them](#2-naming-and-editing-them)
3. [What is exported](#3-what-is-exported)
4. [Using them in the game](#4-using-them-in-the-game)
5. [How the test works](#5-how-the-test-works)
6. [Limits](#6-limits)

---

## 1. Drawing areas

You need edit mode (the room editor toolbar button, or **Plugins → Routes Graph Settings...** first if the project is
not set up yet).

The **shape button** in the plugin's tool palette has a small arrow attached to it: click the arrow, then pick a shape
from the strip of icons. The button shows the shape you picked, so the next area is one click away.

| Shape | How to draw it |
|---|---|
| **Rectangle** | drag from one corner to the opposite corner |
| **Ellipse** | drag from one corner to the opposite corner of its bounding box |
| **Circle** | drag from one corner to the opposite one; the circle fits in the square along the longer side |
| **Triangle** | click three corners |
| **Polygon** | click the corners one by one; close it by clicking the first point again or by double-clicking |

While drawing a triangle or polygon, **right click takes back the last point**. Lines that would cross an existing side
are refused: a polygon must not cross itself.

Everything snaps to the room's grid like nodes do, and **nothing rotates**: rectangles and ellipses are axis-aligned
(GameMaker's own `point_in_*` functions have no rotation either). Draw a triangle or polygon if you need a slanted shape.

**Changing an area afterwards**

- **Move tool**: drag an area to move it. Click an area once to select it, then drag its **handles** to resize
  (circle: one handle on the radius; ellipse: two; rectangle: its four corners; triangle and polygon: every corner).
- **Properties tool**: click an area to rename it and change its colour.
- **Delete tool**, or **right click** in Add/Move mode: removes the area.
- Undo and redo work for all of this (they are steps on the IDE's own undo stack).
- **Right click in the shape tool with nothing pending** turns the tool off, leaving no tool selected.

---

## 2. Naming and editing them

Every area has a name that is unique in its room. New areas are called `area_0`, `area_1`, ... You can change this
default in the settings (**New area name prefix**; a different prefix does not rename old areas). Names must be valid
GML identifiers.

The name you see in the editor is the **local** name. In code you use the **global** name, built the same way as node
names from the *Node name pattern* in the settings (default `{prefix}_{local}`), so an area `area_1` in `room_hub`
becomes `hub_area_1`.

The colour only affects how the area looks in the editor.

---

## 3. What is exported

Areas go into the **same script** as the graph. Nothing extra to switch on: the function appears as soon as the project
has at least one area. If your target script is called `graph_data`, you get:

```gml
graph_data_areas()   // builds everything once and returns the SAME struct every time: do not modify or destroy it
```

It returns `{ list, by_name }`:

```gml
var _areas = graph_data_areas();
_areas.list      // array of every area of the project, in a fixed order
_areas.by_name   // struct: _areas.by_name.hub_area_1  (the global name)
```

Every area is a struct with these fields:

| Field | Meaning |
|---|---|
| `room` | the room asset the area is in (compare it with the built-in `room`) |
| `name` | the local name, e.g. `"area_1"` |
| `kind` | `"circle"`, `"ellipse"`, `"rectangle"`, `"triangle"` or `"polygon"` |
| `x1`, `y1`, `x2`, `y2` | the bounding box of the area |
| `contains(x, y)` | `true` when the point is inside (the border counts as inside) |

and, depending on the shape:

| Shape | Extra fields |
|---|---|
| circle | `cx`, `cy`, `r` |
| ellipse | `cx`, `cy`, `rx`, `ry` |
| triangle, polygon | `tris`: a flat array with 6 numbers (3 points) per triangle |

All areas inherit from one constructor, so you can check what you hold:

```gml
is_instanceof(_a, RoutesArea)           // any area
is_instanceof(_a, RoutesAreaPolygon)    // polygons AND triangles (RoutesAreaTriangle inherits RoutesAreaPolygon)
is_instanceof(_a, RoutesAreaCircle)     // RoutesAreaEllipse, RoutesAreaRectangle likewise
```

---

## 4. Using them in the game

**Is the player inside a named zone?**

```gml
var _door = graph_data_areas().by_name.hub_area_1;
if (_door.contains(obj_player.x, obj_player.y)) {
    room_goto(room_b);
}
```

**Every zone at a point, in the current room** - the list holds the areas of **all** rooms, so filter by `room`:

```gml
function routes_areas_at(_x, _y) {
    var _list = graph_data_areas().list, _hits = [];
    for (var i = 0; i < array_length(_list); i++) {
        var _a = _list[i];
        if (_a.room == room && _a.contains(_x, _y)) array_push(_hits, _a);
    }
    return _hits;
}
```

**React to a zone being entered and left** (a trigger, not a "while inside" effect):

```gml
// obj_player, Create
inside = {};            // names of the areas the player was in last step

// obj_player, Step
var _now = {};
var _list = graph_data_areas().list;
for (var i = 0; i < array_length(_list); i++) {
    var _a = _list[i];
    if (_a.room != room || !_a.contains(x, y)) continue;
    _now[$ _a.name] = true;
    if (!variable_struct_exists(inside, _a.name)) show_debug_message($"entered {_a.name}");
}
var _names = variable_struct_get_names(inside);
for (var i = 0; i < array_length(_names); i++) {
    if (!variable_struct_exists(_now, _names[i])) show_debug_message($"left {_names[i]}");
}
inside = _now;
```

**Pick something by what the area is** - use the name, the kind or a naming convention of your own (`danger_`,
`cutscene_`...) to decide what an area does. Rename areas in the Properties window to make that readable:

```gml
if (string_starts_with(_a.name, "danger_")) hp -= 1;
```

**Drawing or debugging** - the bounding box and the shape fields are plain numbers:

```gml
draw_set_alpha(0.3);
switch (_a.kind) {
    case "circle":    draw_circle(_a.cx, _a.cy, _a.r, false); break;
    case "ellipse":   draw_ellipse(_a.x1, _a.y1, _a.x2, _a.y2, false); break;
    case "rectangle": draw_rectangle(_a.x1, _a.y1, _a.x2, _a.y2, false); break;
}
draw_set_alpha(1);
```

---

## 5. How the test works

`contains` calls GameMaker's own native functions, so it is fast:

- **circle** - `point_in_circle`; **rectangle** - `point_in_rectangle`; **ellipse** - one formula (scale the point to a circle).
- **triangle** - the bounding box, then `point_in_triangle`.
- **polygon** - the editor cuts the polygon into triangles when it exports (ear clipping), so the game never has to.
  A point is first checked against the bounding box (most points fail here), then against the triangles with
  `point_in_triangle`. It works for **concave** shapes too, such as an arrow or an L.

All the code lives in a handful of constructors (`static` methods), shared by every area, and the data is built once
the first time you call the function. Four or five areas per room cost nothing noticeable. In our test of 200 000 points
against an arrow-shaped polygon (GameMaker VM), bounding box plus triangles took about 0.16 s, against 0.28 s for ray
casting with the same bounding-box shortcut and 0.90 s for ray casting alone.

---

## 6. Limits

- A **polygon has at most 32 points** and **must not cross itself** (the editor refuses crossing lines). The validation
  in the settings reports anything it cannot export.
- **No rotation.** Draw the shape in the orientation you need.
- A **circle or ellipse needs a radius above 0**.
- The test is **2D, by point**: for an instance you test a position (`x, y`, or its bounding-box corners), not the whole
  sprite.
- Areas are **stored per room** in the room's `.graph` file and travel with the room when it is renamed or duplicated.
  Deleting all graphs from the settings removes them too.
