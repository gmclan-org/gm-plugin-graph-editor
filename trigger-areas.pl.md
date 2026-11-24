# Obszary wyzwalaczy (trigger areas)

[English version](trigger-areas.md) · [Używanie wyeksportowanego grafu](graph-usage.pl.md) · [Powrót do README](README.md)

![Obszary wyzwalaczy narysowane w pokoju: wielokąty, koło, elipsa, trójkąt i prostokąt obok grafu](img/graph-example.png)

Obszary wyzwalaczy to kształty rysowane w edytorze pokoju: **koło, elipsa, prostokąt, trójkąt albo dowolny prosty
wielokąt**. Są oddzielone od grafu (bez krawędzi i węzłów) i eksportowane jako gotowe obiekty GML z testem
`contains(x, y)`, więc pytanie „czy gracz jest w tej strefie?” to jedna linijka. Plugin nie decyduje, co strefa
*znaczy*: robisz to w swoim kodzie.

Typowe zastosowania: wyzwalacz drzwi lub scenki, strefa bezpieczna, pole obrażeń, strefa kamery, miejsce pojawiania się
czegoś.

1. [Rysowanie obszarów](#1-rysowanie-obszarów)
2. [Nazwy i edycja](#2-nazwy-i-edycja)
3. [Co jest eksportowane](#3-co-jest-eksportowane)
4. [Używanie w grze](#4-używanie-w-grze)
5. [Jak działa test](#5-jak-działa-test)
6. [Ograniczenia](#6-ograniczenia)

---

## 1. Rysowanie obszarów

Potrzebny jest tryb edycji (przycisk na pasku edytora pokoju, a jeśli projekt nie jest jeszcze skonfigurowany, najpierw
**Plugins → Routes Graph Settings...**).

**Przycisk kształtu** w palecie narzędzi pluginu ma przyklejoną małą strzałkę: kliknij strzałkę i wybierz kształt z
rzędu ikon. Przycisk pokazuje wybrany kształt, więc kolejny obszar to jedno kliknięcie.

| Kształt | Jak go narysować |
|---|---|
| **Prostokąt** | przeciągnij od jednego rogu do przeciwległego |
| **Elipsa** | przeciągnij od jednego rogu do przeciwległego rogu jej prostokąta |
| **Koło** | przeciągnij od jednego rogu do przeciwległego; koło mieści się w kwadracie wzdłuż dłuższego boku |
| **Trójkąt** | kliknij trzy rogi |
| **Wielokąt** | klikaj kolejne rogi; zamknij go kliknięciem pierwszego punktu albo dwukrotnym kliknięciem |

Podczas rysowania trójkąta lub wielokąta **prawy przycisk cofa ostatni punkt**. Linie, które przecięłyby istniejący
bok, są odrzucane: wielokąt nie może przecinać samego siebie.

Wszystko przyciąga się do siatki pokoju tak jak węzły, a **nic się nie obraca**: prostokąty i elipsy są równoległe do
osi (funkcje `point_in_*` GameMakera też nie mają obrotu). Jeśli potrzebujesz ukośnego kształtu, narysuj trójkąt albo
wielokąt.

**Zmiana obszaru po narysowaniu**

- **Narzędzie Move**: przeciągnij obszar, aby go przesunąć. Kliknij obszar raz, aby go zaznaczyć, a potem przeciągaj jego
  **uchwyty**, aby zmienić rozmiar (koło: jeden uchwyt na promieniu; elipsa: dwa; prostokąt: cztery rogi; trójkąt i
  wielokąt: każdy róg).
- **Narzędzie Properties**: kliknij obszar, aby zmienić jego nazwę i kolor.
- **Narzędzie Delete** albo **prawy przycisk** w trybie Add/Move: usuwa obszar.
- Cofnij i ponów działają dla wszystkiego (to kroki na stosie undo samego IDE).
- **Prawy przycisk w narzędziu kształtu**, gdy nic nie jest rysowane, wyłącza narzędzie, więc żadne nie jest wybrane.

---

## 2. Nazwy i edycja

Każdy obszar ma nazwę unikalną w pokoju. Nowe nazywają się `area_0`, `area_1`, ... Domyślną nazwę zmienisz w ustawieniach
(**New area name prefix**; inny prefiks nie zmienia nazw starych obszarów). Nazwy muszą być poprawnymi identyfikatorami GML.

Nazwa widoczna w edytorze to nazwa **lokalna**. W kodzie używasz nazwy **globalnej**, budowanej tak samo jak nazwy
węzłów ze *wzorca nazwy węzła* w ustawieniach (domyślnie `{prefix}_{local}`), więc obszar `area_1` w `room_hub`
nazywa się `hub_area_1`.

Kolor wpływa tylko na wygląd obszaru w edytorze.

---

## 3. Co jest eksportowane

Obszary trafiają do **tego samego skryptu** co graf. Niczego nie trzeba włączać: funkcja pojawia się, gdy projekt ma
przynajmniej jeden obszar. Jeśli skrypt nazywa się `graph_data`, dostajesz:

```gml
graph_data_areas()   // buduje wszystko raz i za każdym razem zwraca TĘ SAMĄ strukturę: nie modyfikuj jej i nie niszcz
```

Zwraca `{ list, by_name }`:

```gml
var _areas = graph_data_areas();
_areas.list      // tablica wszystkich obszarów projektu, w stałej kolejności
_areas.by_name   // struktura: _areas.by_name.hub_area_1  (nazwa globalna)
```

Każdy obszar to struktura z polami:

| Pole | Znaczenie |
|---|---|
| `room` | zasób pokoju, w którym jest obszar (porównuj z wbudowaną zmienną `room`) |
| `name` | nazwa lokalna, np. `"area_1"` |
| `kind` | `"circle"`, `"ellipse"`, `"rectangle"`, `"triangle"` albo `"polygon"` |
| `x1`, `y1`, `x2`, `y2` | prostokąt otaczający obszar |
| `contains(x, y)` | `true`, gdy punkt jest w środku (brzeg liczy się jako środek) |

oraz zależnie od kształtu:

| Kształt | Dodatkowe pola |
|---|---|
| koło | `cx`, `cy`, `r` |
| elipsa | `cx`, `cy`, `rx`, `ry` |
| trójkąt, wielokąt | `tris`: płaska tablica, 6 liczb (3 punkty) na trójkąt |

Wszystkie obszary dziedziczą po jednym konstruktorze, więc można sprawdzić, co się trzyma:

```gml
is_instanceof(_a, RoutesArea)           // dowolny obszar
is_instanceof(_a, RoutesAreaPolygon)    // wielokąty ORAZ trójkąty (RoutesAreaTriangle dziedziczy po RoutesAreaPolygon)
is_instanceof(_a, RoutesAreaCircle)     // podobnie RoutesAreaEllipse, RoutesAreaRectangle
```

---

## 4. Używanie w grze

**Czy gracz jest w nazwanej strefie?**

```gml
var _door = graph_data_areas().by_name.hub_area_1;
if (_door.contains(obj_player.x, obj_player.y)) {
    room_goto(room_b);
}
```

**Wszystkie strefy w punkcie, w bieżącym pokoju** - lista zawiera obszary **wszystkich** pokoi, więc filtruj po `room`:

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

**Reakcja na wejście do strefy i wyjście z niej** (wyzwalacz, a nie efekt „dopóki jesteś w środku”):

```gml
// obj_player, Create
inside = {};            // nazwy obszarów, w których gracz był w poprzednim kroku

// obj_player, Step
var _now = {};
var _list = graph_data_areas().list;
for (var i = 0; i < array_length(_list); i++) {
    var _a = _list[i];
    if (_a.room != room || !_a.contains(x, y)) continue;
    _now[$ _a.name] = true;
    if (!variable_struct_exists(inside, _a.name)) show_debug_message($"wejście: {_a.name}");
}
var _names = variable_struct_get_names(inside);
for (var i = 0; i < array_length(_names); i++) {
    if (!variable_struct_exists(_now, _names[i])) show_debug_message($"wyjście: {_names[i]}");
}
inside = _now;
```

**Wybierz działanie po tym, czym jest obszar** - o tym, co robi obszar, decyduje nazwa, rodzaj albo twoja własna
konwencja nazw (`danger_`, `cutscene_`...). Zmień nazwy w oknie Properties, aby było to czytelne:

```gml
if (string_starts_with(_a.name, "danger_")) hp -= 1;
```

**Rysowanie lub debugowanie** - prostokąt otaczający i pola kształtu to zwykłe liczby:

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

## 5. Jak działa test

`contains` woła natywne funkcje GameMakera, więc jest szybki:

- **koło** - `point_in_circle`; **prostokąt** - `point_in_rectangle`; **elipsa** - jeden wzór (skalowanie punktu do koła).
- **trójkąt** - prostokąt otaczający, potem `point_in_triangle`.
- **wielokąt** - edytor tnie wielokąt na trójkąty przy eksporcie (ear clipping), więc gra nie musi tego robić. Punkt jest
  najpierw sprawdzany względem prostokąta otaczającego (większość punktów odpada tutaj), potem względem trójkątów przez
  `point_in_triangle`. Działa także dla kształtów **wklęsłych**, takich jak strzałka albo litera L.

Cały kod siedzi w kilku konstruktorach (metody `static`), wspólnych dla wszystkich obszarów, a dane są budowane raz, przy
pierwszym wywołaniu funkcji. Cztery czy pięć obszarów na pokój nic zauważalnie nie kosztuje. W naszym teście 200 000
punktów względem wielokąta w kształcie strzałki (GameMaker VM) prostokąt otaczający plus trójkąty zajęły około 0,16 s,
wobec 0,28 s dla ray castingu z tym samym skrótem przez prostokąt otaczający i 0,90 s dla samego ray castingu.

---

## 6. Ograniczenia

- **Wielokąt ma najwyżej 32 punkty** i **nie może przecinać samego siebie** (edytor odrzuca przecinające się linie).
  Walidacja w ustawieniach zgłasza wszystko, czego nie da się wyeksportować.
- **Bez obrotu.** Narysuj kształt w potrzebnej orientacji.
- **Koło i elipsa wymagają promienia większego od 0.**
- Test jest **2D, dla punktu**: dla instancji sprawdzasz pozycję (`x, y` albo rogi jej prostokąta), a nie cały sprite.
- Obszary są **przechowywane w pokoju**, w jego pliku `.graph`, i podążają za pokojem przy zmianie nazwy lub
  duplikowaniu. Usunięcie wszystkich grafów w ustawieniach usuwa także je.
