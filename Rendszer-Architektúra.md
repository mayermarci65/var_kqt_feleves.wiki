---

### 3. Oldal: Rendszer Architektúra (`Architecture.md`)

```markdown
# Rendszer Architektúra

A szoftver moduláris felépítésű, szétválasztva az algoritmikus logikát (C++ osztályok) és a ROS 2 kommunikációs réteget.



## 1. Core Logika: `MazeSolver` Osztály
Ez a C++ osztály (`src/maze_solver.cpp`) tartalmazza a "tiszta" logikát. Független a ROS-tól, így könnyen tesztelhető vagy átültethető más rendszerekbe.
* **Adatszerkezet:** A térképet egy 2D `std::vector` tárolja (int értékekkel: 0=út, 100=fal).
* **Felelőssége:** Labirintus generálás, A* keresés, DFS keresés.

## 2. ROS 2 Node-ok
A rendszer két különböző futtatható állományt (executable) fordít, amelyek a `MazeSolver` osztályt használják, de eltérő célokra.

### A. `PathfinderNode` (Alap verzió)
* **Cél:** Demonstráció, vizualizáció.
* **Működés:**
    1.  Generál egy térképet.
    2.  Automatikusan kiválaszt egy Start és Cél pontot.
    3.  Lefuttatja az A* keresést (legrövidebb út).
    4.  Lefuttatja a rekurzív DFS-t (összes út).
    5.  Publikálja az eredményeket.
* **Topic-ok:** `/map_grid`, `/visualization_markers`.

### B. `PathfinderNode100` (Nagy teljesítményű verzió)
* **Cél:** Skálázhatóság tesztelése (100x100+ méret).
* **Optimalizáció:** Ebben a node-ban a kereső algoritmusok (A*, DFS) le vannak tiltva. Ennek oka, hogy a rekurzív útvonalkeresés ekkora méretnél verem túlcsordulást (Stack Overflow) okozna.
* **Működés:** Kizárólag generál és térképet publikál.
* **Topic-ok:** `/map_grid_100`, `/visualization_markers_100` (külön névteret használ az ütközések elkerülésére).

## 3. Kommunikációs Diagram
```text
[PathfinderNode]  --pub-->  /map_grid (OccupancyGrid)       --> [RViz2]
                  --pub-->  /visualization_markers (Path)   --> [RViz2]
                  <--srv--  /trigger_pathfinding (Trigger)  <-- [User/Terminal]
```

```mermaid
graph LR
    User[User/Terminal]
    PF[PathfinderNode]
    RViz[RViz2]

    %% Topics
    PF -- "/map_grid<br/>(OccupancyGrid)" --> RViz
    PF -- "/visualization_markers<br/>(Path)" --> RViz

    %% Service
    User -. "/trigger_pathfinding<br/>(Trigger)" .-> PF
```