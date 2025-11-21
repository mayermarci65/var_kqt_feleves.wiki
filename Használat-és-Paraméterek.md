# Használati Útmutató

A csomag futtatása `launch` fájlok segítségével a legegyszerűbb, amelyek automatikusan elindítják a szükséges node-okat és az RViz2 vizualizációt.

## Futtatási Módok

### 1. Alap Mód (15x15)
Demonstrációs célokra, útvonaltervezéssel.
```bash
ros2 launch var_kqt_feleves pathfinder_basic.launch.py
```

### 2. Nagy mód (100x100)
Csak generálás, nagy térképeken.

```bash
ros2 launch var_kqt_feleves map_100.launch.py
```
### Paraméterek Konfigurációja
A paraméterek módosíthatók a launch fájlokban, vagy parancssorból felülbírálhatók.
| Paraméter	| Típus	| Alapérték	| Leírás |
| :---: | :---: | :---: | :--- |
| map_size	| int	| 15 / 100	| A labirintus oldalhossza cellákban. (Lásd: Technikai Részletek) |
| automatic_mode	| bool	| true	| **true:** Időzítővel folyamatosan újragenerál. |
|  |  |  | **false:** Várakozik a service hívásra. |

#### Példa parancssori felülbírálásra:
```bash
ros2 run var_kqt_feleves pathfinder_node_100 --ros-args -p map_size:=200 -p automatic_mode:=false
```

### Manuális Vezérlés (Service Calls)
Ha az `automatic_mode` hamis, a generálást manuálisan kell indítani egy új terminálablakból:
```bash
# 100-as generátor indítása
ros2 service call /trigger_generation_100 std_srvs/srv/Trigger {}

# Alap pathfinder indítása
ros2 service call /trigger_pathfinding std_srvs/srv/Trigger {}
```

### RViz2 Beállítása
Ha manuálisan indítja az RViz-t, az alábbi beállítások szükségesek a helyes megjelenítéshez:
   * Fixed Frame: map
   * Add Topic:
      * /map_grid vagy /map_grid_100 (OccupancyGrid)
      * /visualization_markers (MarkerArray)