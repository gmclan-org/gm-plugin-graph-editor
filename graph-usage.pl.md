# Używanie wyeksportowanego grafu

[English version](graph-usage.md) · [Obszary wyzwalaczy](trigger-areas.pl.md) · [Powrót do README](README.md)

![Pokój z grafem (turkusowe krawędzie między pomarańczowymi węzłami) i obszarami wyzwalaczy](img/graph-example.png)

Routes Graph **opisuje** twój graf, ale go nie przechodzi. Wszystko, co narysujesz, trafia do jednego skryptu jako
zwykłe dane GML. Ta strona pokazuje, jak z nich korzystać:

1. [Konfiguracja i eksport](#1-konfiguracja-i-eksport)
2. [Co jest w wyeksportowanym skrypcie](#2-co-jest-w-wyeksportowanym-skrypcie)
3. [Pobieranie węzła](#3-pobieranie-węzła)
4. [Chodzenie po połączeniach (bez żadnej biblioteki)](#4-chodzenie-po-połączeniach-bez-żadnej-biblioteki)
5. [Szukanie drogi bez Dijkstry: najmniej kroków](#5-szukanie-drogi-bez-dijkstry-najmniej-kroków)
6. [Szukanie najkrótszej drogi Dijkstrą (opcjonalnie)](#6-szukanie-najkrótszej-drogi-dijkstrą-opcjonalnie)
7. [Wskazówki](#7-wskazówki)

Przykłady używają skryptu `graph_data` i enuma `Node`. U ciebie będą to nazwy wybrane w ustawieniach.

---

## 1. Konfiguracja i eksport

1. Otwórz projekt i wybierz **Plugins → Routes Graph Settings...**
2. Kliknij **Setup Graphs for this project**. Dopóki tego nie zrobisz, plugin nie zapisuje nic w projekcie.
3. Wybierz **skrypt, który przyjmie wygenerowany kod** (użyj osobnego skryptu: jest nadpisywany przy każdym eksporcie).
4. Dodaj graf do pokoju (**+** w panelu Layers → **Graph**), potem rysuj węzły i krawędzie. Skrypt jest generowany ponownie przy
   zapisie projektu (uruchomienie i budowanie gry najpierw go zapisują). **Export now** w ustawieniach robi to na żądanie.

I tyle: od teraz w grze istnieją `graph_data()` i enum `Node`.

---

## 2. Co jest w wyeksportowanym skrypcie

```gml
enum Node { room_a_door, room_a_hall, room_b_door, ... }   // jeden wpis na węzeł

var _g = graph_data();   // buduje dane raz i za każdym razem zwraca TĘ SAMĄ strukturę. Nie modyfikuj jej i nie niszcz.

_g.nodes   // tablica indeksowana wartością enuma: { room, inst, x, y, group, tags, props }
_g.edges   // tablica { a, b, directed, length, props }  - połączenia wewnątrz JEDNEGO pokoju
_g.links   // tablica { a, b, directed, props }          - połączenia między węzłami RÓŻNYCH pokoi
```

| Pole | Znaczenie |
|---|---|
| `a`, `b` | dwa końce jako wartości enuma (`Node.room_a_door`) |
| `directed` | `false`: da się iść w obie strony. `true`: tylko `a` → `b` (wymaga *One-way edges allowed* w ustawieniach) |
| `length` | odległość między węzłami w pikselach (tylko krawędzie; linki jej nie mają) |
| `room` | zasób pokoju, w którym jest węzeł (`room_a`, nie string) |
| `group` | numer grupy połączonych węzłów w obrębie pokoju (zob. [Pobieranie pokoju](#pobieranie-pokoju)) |
| `inst` | referencja do powiązanej instancji pokoju albo `noone` (tylko przy włączonym *Instance linking*) |
| `tags`, `props` | to, co wpisałeś w oknie Properties (tylko przy włączonych *Tags* / *Properties*) |

> [!IMPORTANT]
> **Krawędź dwukierunkowa jest zapisana raz** (`a` → `b`). Jeśli chcesz iść nią od `b` do `a`, kierunek odwrotny
> dodajesz sam. Sekcja 4 pokazuje pomocniczą funkcję, która robi to za ciebie.

Id węzłów nie są używane ponownie, więc po usunięciu węzłów enum może mieć luki. Pomijaj wpisy, które nie są
strukturami: `if (!is_struct(_n)) continue;`.

---

## 3. Pobieranie węzła

**Po nazwie** - wpis enuma to węzeł:

```gml
var _door = graph_data().nodes[Node.room_a_door];
show_debug_message($"drzwi są w {_door.x}, {_door.y} w pokoju {room_get_name(_door.room)}");
```

**Jego właściwości i tagi** (to, co zdefiniowałeś w edytorze, np. `cost=2; locked=true`):

```gml
var _node = graph_data().nodes[Node.room_a_door];
if (_node.props[$ "locked"] ?? false) show_debug_message("zamknięte");
if (array_contains(_node.tags, "spawn")) show_debug_message("punkt startowy");
```

<a id="pobieranie-pokoju"></a>
**Wszystko z jednego pokoju** - przygotowane przy eksporcie, więc w trakcie gry nic nie jest przeszukiwane:

```gml
var _r = graph_data_get_room(room);   // undefined, gdy pokój nie ma węzłów ani obszarów
if (_r != undefined) {
    _r.nodes    // wartości enuma węzłów pokoju
    _r.edges    // te same struktury co w graph_data().edges
    _r.areas    // te same struktury co w graph_data_areas.list
    _r.groups   // tablice wartości enuma, po jednej na każdy osobny graf w pokoju
    show_debug_message($"osobnych grafów: {array_length(_r.groups)}");
}
```

**Grupa** to zbiór węzłów połączonych krawędziami wewnątrz pokoju. Nie musi być drzewem (pętle są dozwolone), a węzeł
bez krawędzi tworzy własną grupę. `nodes[n].group` to indeks w `groups`, więc dwa węzły z tego samego pokoju są
połączone, gdy mają takie samo `group`. Kierunek krawędzi i linki między pokojami nie są brane pod uwagę: przy
krawędziach jednokierunkowych ta sama grupa nie oznacza, że da się dojść z `a` do `b`.

**Węzeł najbliższy punktowi** (na przykład graczowi):

```gml
function routes_nearest_node(_x, _y, _room) {
    var _nodes = graph_data().nodes, _best = -1, _best_d = infinity;
    for (var i = 0; i < array_length(_nodes); i++) {
        var _n = _nodes[i];
        if (!is_struct(_n) || _n.room != _room) continue;
        var _d = point_distance(_x, _y, _n.x, _n.y);
        if (_d < _best_d) { _best_d = _d; _best = i; }
    }
    return _best;   // wartość enuma albo -1, gdy w pokoju nie ma węzłów
}

var _start = routes_nearest_node(obj_player.x, obj_player.y, room);
```

**Powiązana instancja** (węzeł przypięty do instancji kłódką):

```gml
var _inst = graph_data().nodes[Node.room_a_door].inst;
if (instance_exists(_inst)) _inst.image_blend = c_yellow;   // instancja istnieje tylko, gdy jej pokój jest załadowany
```

---

## 4. Chodzenie po połączeniach (bez żadnej biblioteki)

Eksport wymienia każde połączenie raz. Do chodzenia po grafie potrzebujesz odpowiedzi na pytanie „dokąd mogę stąd
pójść?”. Zbuduj tę listę raz i trzymaj ją - to struktura statyczna:

```gml
/// @returns {Array<Array<Struct>>} dla każdego id węzła: lista { to, length, props }, do których można z niego pójść
function routes_adjacency() {
    static _adj = undefined;
    if (_adj != undefined) return _adj;

    var _g = graph_data();
    _adj = [];
    for (var i = 0; i < array_length(_g.nodes); i++) _adj[i] = [];

    // krawędzie (w pokojach) i linki (między pokojami) działają tak samo
    var _all = array_concat(_g.edges, _g.links);
    for (var i = 0; i < array_length(_all); i++) {
        var _e = _all[i];
        var _len = _e[$ "length"] ?? 1;                       // linki nie mają length
        array_push(_adj[_e.a], { to: _e.b, length: _len, props: _e[$ "props"] });
        if (!_e.directed) array_push(_adj[_e.b], { to: _e.a, length: _len, props: _e[$ "props"] });
    }
    return _adj;
}
```

Teraz sąsiedzi węzła to jedna linijka:

```gml
var _next = routes_adjacency()[Node.room_a_hall];   // [ { to, length, props }, ... ]
for (var i = 0; i < array_length(_next); i++) {
    show_debug_message($"można iść do węzła {_next[i].to}, {_next[i].length} px dalej");
}
```

**Link** (przejście między pokojami) to po prostu połączenie, którego dwa węzły mają różne `room`. Idąc po nim,
zmieniasz pokój:

```gml
var _from = graph_data().nodes[_a];
var _to = graph_data().nodes[_b];
if (_from.room != _to.room) room_goto(_to.room);   // przeszedłeś przez link
```

Dwa gotowe zastosowania:

```gml
// patrol: za każdym razem losowy sąsiad
function routes_random_neighbour(_node) {
    var _list = routes_adjacency()[_node];
    return array_length(_list) == 0 ? -1 : _list[irandom(array_length(_list) - 1)].to;
}

// „czy da się przejść bezpośrednio z a do b?”
function routes_connected(_a, _b) {
    var _list = routes_adjacency()[_a];
    for (var i = 0; i < array_length(_list); i++) if (_list[i].to == _b) return true;
    return false;
}
```

---

## 5. Szukanie drogi bez Dijkstry: najmniej kroków

Jeśli każdy krok kosztuje tyle samo (trasy jak na siatce, „przejdź przez jak najmniej pokoi/drzwi”), wystarczy
przeszukiwanie wszerz (BFS) - około dwudziestu linijek i żadnych dodatkowych skryptów:

```gml
/// @returns {Array<Real>|Undefined} id węzłów od startu do celu (oba włącznie) albo undefined, gdy drogi nie ma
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
        show_debug_message($"krok {i}: {_n.x}, {_n.y}");
    }
}
```

Szanuje krawędzie jednokierunkowe (lista sąsiedztwa z sekcji 4 ma tylko dozwolone kierunki) i działa między pokojami.
Znajduje drogę o **najmniejszej liczbie kroków**, a nie najkrótszą w pikselach. Do tego służy następna sekcja.

---

## 6. Szukanie najkrótszej drogi Dijkstrą (opcjonalnie)

Gdy liczy się **długość** (albo koszt, który sam zdefiniowałeś), użyj prawdziwego algorytmu najkrótszej drogi. Mała
biblioteka [gmclan-org/dijkstra-graph](https://github.com/gmclan-org/dijkstra-graph) robi to i przyjmuje powyższe
dane bez zmian.

### 6.1 Dodaj skrypty wyszukiwania

Skopiuj skrypty z [dijkstra-graph](https://github.com/gmclan-org/dijkstra-graph) do swojego projektu (zaimportuj z
`.yyp` repo albo skopiuj pliki `.gml`): `graphs`, `graph_vertexes` i `graph_search`.

Potrzebujesz `sd_graph`, `sd_graph_vertex` i `sd_graph_search`. Reszta tamtego repo (`graph_load`, `create_named_node`,
`obj_node`, ...) to tylko demonstracyjny edytor i **nie jest** potrzebna, bo zastępuje go ten plugin.

Dijkstra-graph identyfikuje wierzchołki **stringami**, a eksport używa wartości enuma. Najprościej użyć
`string(<wartość enuma>)` jako nazwy wierzchołka.

### 6.2 Zbuduj graf wyszukiwania z eksportu

```gml
/// @returns {Struct.sd_graph}
function routes_build_search_graph() {
    var _data = graph_data();
    var _graph = new sd_graph();

    // wierzchołki
    for (var i = 0, n = array_length(_data.nodes); i < n; i++) {
        if (!is_struct(_data.nodes[i])) continue; // nieużywane id
        _graph.add(new sd_graph_vertex(string(i)));
    }

    // krawędzie w pokojach, potem linki między pokojami
    var _all = array_concat(_data.edges, _data.links);
    for (var i = 0, n = array_length(_all); i < n; i++) {
        var _e = _all[i];
        var _a = _graph.get_vertex(string(_e.a));
        var _b = _graph.get_vertex(string(_e.b));

        // krawędzie mają length, linki nie: użyj własnej właściwości (tu "cost") albo wartości zapasowej
        var _cost = _e[$ "length"] ?? (_e[$ "props"] ?? {})[$ "cost"] ?? 1;

        _a.connect(_b, _cost);                   // a -> b
        if (!_e.directed) _b.connect(_a, _cost); // b -> a tylko dla dwukierunkowych
    }
    return _graph;
}
```

Jak mapują się kierunki:

- `graph.connect(a, b, dist)` tworzy połączenie **w obie strony**: krawędź *dwukierunkową*.
- `vertex_a.connect(vertex_b, dist)` tworzy **tylko jeden kierunek** (a → b): krawędź *jednokierunkową*.

Plugin ma oba rodzaje, więc przykład woła `vertex.connect` bezpośrednio: zawsze `a → b`, a `b → a` tylko wtedy, gdy
krawędź nie jest jednokierunkowa. Skrót, gdy nigdy nie używasz krawędzi jednokierunkowych:
`_graph.connect(string(_e.a), string(_e.b), _cost)`.

Chcesz kosztów innych niż odległość w pikselach (teren, zamknięte drzwi)? Dodaj krawędziom w pluginie liczbową
właściwość (np. `cost`) i użyj `_e.props.cost` zamiast `_e.length`.

Graf jest statyczny, więc zbuduj go raz (na przykład w Create kontrolera) i używaj ponownie.

### 6.3 Znajdź drogę

```gml
// raz
global.routes = routes_build_search_graph();

// za każdym razem, gdy potrzebujesz drogi
var _search = new sd_graph_search(global.routes, string(Node.room_a_door), string(Node.room_c_exit));
_search.pass(); // przeszukuje wszystko za jednym razem
var _r = _search.result();

if (_r.found) {
    show_debug_message($"odległość: {_r.distance}");
    for (var i = 0; i < array_length(_r.path); i++) {
        var _id = real(_r.path[i]);              // ze stringa z powrotem na wartość enuma
        var _node = graph_data().nodes[_id];
        show_debug_message($"idź do {_node.x}, {_node.y} w {room_get_name(_node.room)}");
    }
}
```

`result()` zwraca `{ finished, found, time_taken, path, distance }`. `path` zawiera id twoich węzłów (jako stringi)
od startu do celu, więc `real()` zwraca wartość enuma. Gdy krok przechodzi przez link (wartości `room` obu węzłów się
różnią), tam zmieniasz pokój.

Przy dużych grafach można rozłożyć wyszukiwanie na kilka klatek:

```gml
global.search = new sd_graph_search(global.routes, string(Node.room_a_door), string(Node.room_c_exit), infinity, 500); // ~500 us na przebieg

// zdarzenie Step
if (global.search != undefined and global.search.pass()) {
    var _r = global.search.result();
    global.search = undefined;
    // użyj _r
}
```

---

## 7. Wskazówki

- **Odbuduj po edycji.** Skrypt jest generowany ponownie przy zapisie; uruchom grę od nowa (albo utwórz ponownie
  swoje zbuforowane struktury), aby zobaczyć nowe węzły.
- **Nigdy nie modyfikuj** struktury zwracanej przez `graph_data()`; kopiuj to, czego potrzebujesz.
- **Który pokój jest „teraz”?** `room` węzła to zasób pokoju: porównuj go z wbudowaną zmienną `room`.
- Ustaw `OPTION_SHOW_GRAPH_DEBUG` na `false` w skrypcie `graphs` z dijkstra-graph, gdy wszystko działa, bo inaczej
  wyszukiwanie wypisuje w konsoli każdy odwiedzony węzeł.
- `sd_graph_search` trzyma listę wszystkich wierzchołków, więc dla każdego zapytania twórz nowy obiekt.
- Powiązania z instancjami są opcjonalne. `inst` to `noone` dla węzłów bez instancji; przed użyciem sprawdź
  `instance_exists()`.
- W ustawieniach można wyłączyć *Instance linking*, *Tags* i *Properties*: odpowiadające pola znikają wtedy z
  wyeksportowanych rekordów (czytaj je przez `node[$ "props"]`, jeśli chcesz kod odporny na oba ustawienia).
