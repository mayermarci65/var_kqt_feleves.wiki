

# Üdvözöljük a var_kqt_feleves Wiki oldalán

Ez a hivatalos dokumentáció a ROS 2 alapú labirintus-generáló és útvonaltervező projekthez. A projekt célja a robotikai navigációs algoritmusok demonstrálása és teljesítménytesztelése különböző méretű rácsokon.

## A Projekt Célja
A szoftver képes procedurális módon, véletlenszerű labirintusokat generálni, és azokon optimális (A*) vagy alternatív (DFS) útvonalakat keresni. A rendszer két fő felhasználási módot támogat:
1.  **Oktatási demonstráció:** Kis méretű (15x15) térképeken vizualizálja az algoritmusok működését.
2.  **Teljesítményteszt:** Nagy méretű (100x100+) térképeken vizsgálja a generálás sebességét.

## Dokumentáció Tartalma

A bal oldali menüben (vagy az alábbi linkeken) érheti el a részletes leírásokat:

1.  **[Telepítési Útmutató] (#Telepítési-Útmutató)** - Környezet beállítása, függőségek és fordítás.
2.  **[Rendszer Architektúra] (#Rendszer-Architektúra)** - A szoftver belső felépítése, osztályok és ROS node-ok kapcsolata.
3.  **[Algoritmusok] (#Algoritmusok)** - A labirintus-generálás és útvonalkeresés matematikai háttere.
4.  **[Használat és Paraméterek](#Használat-és-Paraméterek)** - Részletes útmutató a futtatáshoz, Launch fájlok és konfiguráció.
5.  **[Hibaelhárítás] (#Hibaelhárítás)** - Gyakori hibák (SSH, Build, ROS verziók) és megoldásaik.

## Licenc
Ez a projekt nyílt forráskódú, oktatási célokra szabadon felhasználható.

