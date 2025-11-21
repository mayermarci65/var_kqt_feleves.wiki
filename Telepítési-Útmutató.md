# Telepítési Útmutató

Ez az oldal lépésről lépésre bemutatja a fejlesztői környezet beállítását.

## 1. Rendszerkövetelmények
A szoftver az alábbi konfigurációkon lett tesztelve:
* **Ubuntu 22.04 LTS** + ROS 2 Humble Hawksbill
* **Ubuntu 24.04 LTS** + ROS 2 Jazzy Jalisco

## 2. Előkészületek
A forráskód kezeléséhez Git, a fordításhoz pedig a ROS fejlesztői eszköztára szükséges.

```bash
sudo apt update
sudo apt install git python3-colcon-common-extensions
```

## 3. Repository Letöltése
Javasoljuk az SSH alapú hitelesítést a GitHub-bal való kommunikációhoz.

```bash
mkdir -p ~/ros2_ws/src
cd ~/ros2_ws/src
git clone git@github.com:dzoli15/var_kqt_feleves.git
```

## 4. Függőségek Telepítése (rosdep)
A projekt függ a `nav_msgs`, `visualization_msgs` és `geometry_msgs` csomagoktól. Ezek automatikus telepítése:

```bash
cd ~/ros2_ws
# Humble esetén cserélje a 'jazzy'-t 'humble'-re
rosdep install -i --from-path src --rosdistro jazzy -y
```

## 5. Fordítás (Build)
A projekt a `colcon` építőrendzsert használja.
```bash
cd ~/ros2_ws
colcon build --packages-select var_kqt_feleves --symlink-install
```
Megjegyzés: A `--symlink-install` kapcsoló lehetővé teszi a Python launch fájlok módosítását újrafordítás nélkül.

## 6. Környezet Betöltése
Minden új terminálablakban futtatni kell:
```bash
source ~/ros2_ws/install/setup.bash
```
