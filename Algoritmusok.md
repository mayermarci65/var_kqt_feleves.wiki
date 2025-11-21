---

### 4. Oldal: Algoritmusok (`Algorithms.md`)

```markdown
# Algoritmusok Leírása

## 1. Labirintus Generálás: Recursive Backtracker
A projekt a "Recursive Backtracker" algoritmus iteratív, verem (Stack) alapú implementációját használja.
Ez garantálja, hogy a labirintus "tökéletes" legyen, azaz ne tartalmazzon hurkokat, és minden pontból
minden pontba el lehessen jutni (a falak törlése előtt).

**A folyamat lépései:**
1.  A teljes rácsot falakkal töltjük fel.
2.  Kiválasztunk egy kezdőpontot, és a Verembe helyezzük.
3.  Amíg a Verem nem üres:
    * Kivesszük az aktuális cellát (Current).
    * Megkeressük a *látogatatlan* szomszédait (ahol még fal van).
    * Ha van ilyen szomszéd:
        * Véletlenszerűen választunk egyet.
        * A jelenlegi cellát visszateszjük a Verembe.
        * Lebontjuk a falat a jelenlegi és a szomszéd között.
        * A szomszédot "látogatottnak" jelöljük és a Verembe tesszük.
    * Ha nincs szomszéd:
        * Visszalépünk (a Verem következő elemére - Backtracking).

**Méretkorrekció (Páros vs Páratlan):**
Az algoritmus matematikája (Fal-Út-Fal struktúra) megköveteli, hogy a rács szélessége
és magassága páratlan szám legyen. Ha a bemeneti paraméter páros (pl. 100),
a kód automatikusan 101-re korrigálja a zárt keretek biztosítása érdekében.

## 2. Útvonalkeresés: A* (A-Star)
A legrövidebb út megtalálására az A* algoritmust használjuk.

* **Költségfüggvény:** `f(n) = g(n) + h(n)`
    * `g(n)`: A kezdőponttól az `n` pontig megtett út költsége.
    * `h(n)`: Heurisztika (becslés) az `n` ponttól a célig.
* **Heurisztika:** Manhattan távolság (`|dx| + |dy|`), mivel a rácson csak 4 irányba (átlósan nem) lehet mozogni.