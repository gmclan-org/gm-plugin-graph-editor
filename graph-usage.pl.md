# Używanie wyeksportowanego grafu: szukanie drogi

[English version](graph-usage.md)

Routes Graph tylko *opisuje* graf, nie przeszukuje go. Ta strona pokazuje, jak podać wyeksportowane dane do
[gmclan-org/dijkstra-graph](https://github.com/gmclan-org/dijkstra-graph) - małej implementacji algorytmu Dijkstry
dla GameMakera - aby znaleźć najkrótszą drogę między dwoma węzłami.

## 1. Co eksportuje plugin

W ustawieniach pluginu wybierasz skrypt (np. `graph_data`). Przy każdym zapisie plugin nadpisuje go:

- enumem wszystkich węzłów (nazwa konfigurowalna, tu `Node`), np. `Node.hub_a`, `Node.hub_b`, ...
- funkcją o nazwie skryptu, zwracającą jedną współdzieloną strukturę:

```gml
var _g = graph_data();
_g.nodes   // tablica indeksowana wartością enuma: { room, inst, x, y, tags, props } (nieużywane id to undefined)
_g.edges   // tablica { a, b, directed, length, props }  - wewnątrz jednego pokoju; a i b to wartości enuma
_g.links   // tablica { a, b, directed, props }          - między węzłami RÓŻNYCH pokoi
```

`length` to odległość w pikselach między węzłami. Krawędź z `directed: false` jest zapisana **raz**; kierunek
przeciwny dodaje odbiorca. Nie modyfikuj i nie niszcz zwróconej struktury.

## 2. Dodaj skrypty wyszukiwania

Skopiuj skrypty z [dijkstra-graph](https://github.com/gmclan-org/dijkstra-graph) do swojego projektu (zaimportuj z
`.yyp` repo albo skopiuj pliki `.gml`): `graphs`, `graph_vertexes` i `graph_search`.

Potrzebujesz `sd_graph`, `sd_graph_vertex` i `sd_graph_search`. Reszta tamtego repo (`graph_load`, `create_named_node`,
`obj_node`, ...) to tylko demonstracyjny edytor i **nie jest** potrzebna, bo zastępuje go ten plugin.

Dijkstra-graph identyfikuje wierzchołki **stringami**, a eksport używa wartości enuma. Najprościej użyć
`string(<wartość enuma>)` jako nazwy wierzchołka.

## 3. Zbuduj graf dijkstry z eksportu

```gml
/// @returns {Struct.sd_graph}
function routes_build_search_graph() {
    var _data = graph_data();
    var _graph = new sd_graph();

    // wierzchołki
    for (var i = 0, n = array_length(_data.nodes); i < n; i++) {
        if (_data.nodes[i] == undefined) continue; // nieużywane id
        _graph.add(new sd_graph_vertex(string(i)));
    }

    // krawędzie w pokojach, potem linki między pokojami
    var _all = array_concat(_data.edges, _data.links);
    for (var i = 0, n = array_length(_all); i < n; i++) {
        var _e = _all[i];
        var _a = _graph.get_vertex(string(_e.a));
        var _b = _graph.get_vertex(string(_e.b));

        // krawędzie mają length, linki nie: użyj własnej właściwości (tu "cost") albo wartości zapasowej
        var _cost = _e[$ "length"] ?? _e.props[$ "cost"] ?? 1;

        _a.connect(_b, _cost);                 // a -> b
        if (!_e.directed) _b.connect(_a, _cost); // b -> a tylko dla nieskierowanych
    }
    return _graph;
}
```

Uwagi:

- Skierowane vs nieskierowane: dijkstra-graph ma dwa sposoby łączenia i różnią się one kierunkiem.
  - `graph.connect(a, b, dist)` tworzy połączenie **w obie strony** (a -> b i b -> a). To krawędź *nieskierowana*.
  - `vertex_a.connect(vertex_b, dist)` tworzy połączenie **tylko w jedną stronę** (a -> b). To krawędź *skierowana*.

  Plugin obsługuje oba rodzaje, więc przykład wywołuje bezpośrednio `vertex.connect`: zawsze `a -> b`, a `b -> a`
  tylko gdy krawędź nie jest skierowana (`directed: false`). Przy krawędzi skierowanej istnieje tylko `a -> b`, więc
  wyszukiwanie może przejść z `a` do `b`, ale nigdy z powrotem. Skrót tylko dla krawędzi nieskierowanych:
  `_graph.connect(string(_e.a), string(_e.b), _cost)`.
- Chcesz kosztów innych niż odległość w pikselach (teren, zamknięte drzwi)? Nadaj krawędziom w pluginie liczbową
  właściwość (np. `cost`) i użyj `_e.props.cost` zamiast `_e.length`.
- Graf jest statyczny, więc zbuduj go raz (np. w Create kontrolera albo w zmiennej globalnej) i używaj ponownie.

## 4. Znajdź drogę

```gml
// raz
global.routes = routes_build_search_graph();

// gdy potrzebujesz drogi
var _search = new sd_graph_search(global.routes, string(Node.hub_a), string(Node.hub_d));
_search.pass(); // przeszuka wszystko naraz
var _r = _search.result();

if (_r.found) {
    show_debug_message($"dystans: {_r.distance}");
    for (var i = 0; i < array_length(_r.path); i++) {
        var _id = real(_r.path[i]);              // ze stringa z powrotem na wartość enuma
        var _node = graph_data().nodes[_id];
        show_debug_message($"idź do {_node.x}, {_node.y} w {_node.room}");
    }
}
```

`result()` zwraca `{ finished, found, time_taken, path, distance }`. `path` zawiera id Twoich węzłów (jako stringi)
od startu do celu, więc `real()` zwraca wartość enuma, a `graph_data().nodes[id]` daje pozycję, pokój, tagi i
właściwości. Gdy krok przechodzi przez link (wartości `room` obu węzłów się różnią), tam zmieniasz pokój.

Przy dużych grafach możesz rozłożyć wyszukiwanie na kilka klatek - służą do tego dodatkowe argumenty konstruktora:

```gml
global.search = new sd_graph_search(global.routes, string(Node.hub_a), string(Node.hub_d), infinity, 500); // ok. 500 us na pass

// zdarzenie Step
if (global.search != undefined and global.search.pass()) {
    var _r = global.search.result();
    global.search = undefined;
    // użyj _r
}
```

## Wskazówki

- Ustaw `OPTION_SHOW_GRAPH_DEBUG` na `false` w `graphs` (makro dijkstra-graph), gdy wszystko działa - inaczej
  wyszukiwanie wypisuje w konsoli każdy odwiedzony węzeł.
- `sd_graph_search` trzyma listę wszystkich wierzchołków, więc twórz nowy obiekt dla każdego zapytania; nie używaj
  ponownie zakończonego wyszukiwania.
- Powiązania z instancjami w eksporcie są opcjonalne. Gdy włączone, `_node.inst` jest referencją do instancji w pokoju,
  do której węzeł jest przypięty, albo `noone`, gdy jej nie ma. Przed użyciem sprawdź `instance_exists(_node.inst)`:
  instancja istnieje tylko wtedy, gdy jej pokój jest załadowany.
- Po dodaniu lub przesunięciu węzłów skrypt jest generowany ponownie przy zapisie; potem przebuduj graf wyszukiwania
  (uruchom grę od nowa).
