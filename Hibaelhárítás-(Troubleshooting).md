# Hibaelhárítás

Ez az oldal a fejlesztés során felmerült gyakori problémákat és megoldásaikat gyűjti össze.

## 1. ROS 2 Verzió Inkompatibilitás
**Probléma:** A csomag nem található (`Package not found`) a `ros2 run` parancs kiadásakor.
* **Ok:** Nem lett betöltve a környezeti változó az új terminálban.
* **Megoldás:** Futtassa a source parancsot:
    ```bash
    source ~/ros2_ws/install/setup.bash
    ```
    Érdemes ezt hozzáadni a `~/.bashrc` fájlhoz az automatikus betöltéshez.