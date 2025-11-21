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