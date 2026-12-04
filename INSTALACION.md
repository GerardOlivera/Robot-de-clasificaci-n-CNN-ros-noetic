# Instalación del entorno

Esta guía prepara un equipo para trabajar con **ProyectoFinalClasificadorCNN**.
El proyecto está planteado para Ubuntu 20.04, ROS 1 Noetic y Gazebo Classic 11.

> La documentación del repositorio es inicial. Antes de ejecutar el robot se deben incorporar los paquetes propios y confirmar las dependencias reales. No clones ni copies paquetes de terceros dentro de este repositorio: instálalos en el entorno ROS.

## 1. Instalar ROS Noetic

En Ubuntu 20.04, instala ROS Noetic siguiendo la guía oficial de instalación de ROS:

https://wiki.ros.org/noetic/Installation/Ubuntu

Para una instalación de escritorio con herramientas de simulación, la variante Desktop-Full suele ser la más práctica:

```bash
sudo apt update
sudo apt install ros-noetic-desktop-full
```

Inicializa rosdep (si aún no está inicializado) y actualiza su base de datos:

```bash
sudo apt install python3-rosdep
sudo rosdep init
rosdep update
```

Si `rosdep init` indica que ya está inicializado, no es necesario repetirlo.

## 2. Instalar herramientas de compilación y librerías generales

```bash
sudo apt update
sudo apt install -y \
  python3-catkin-tools \
  python3-pip \
  python3-numpy \
  python3-opencv
```

Carga ROS Noetic en la terminal:

```bash
source /opt/ros/noetic/setup.bash
```

Para cargarlo automáticamente en nuevas terminales, se puede añadir la línea anterior a `~/.bashrc`.

## 3. Obtener el repositorio

```bash
git clone https://github.com/GerardOlivera/Robot-de-clasificaci-n-CNN-ros-noetic.git
cd Robot-de-clasificaci-n-CNN-ros-noetic
```

## 4. Instalar los paquetes externos

Revisa los siguientes documentos:

- [LIBRERIAS.txt](LIBRERIAS.txt)
- [PAQUETES_EXTERNOS.txt](PAQUETES_EXTERNOS.txt)

Instala TurtleBot3, OpenManipulator, MoveIt y los plugins de Gazebo que realmente requiera la versión del proyecto. Utiliza las instrucciones oficiales de sus mantenedores y selecciona versiones compatibles con ROS Noetic y Gazebo Classic 11.

No se deben copiar sus carpetas de código fuente dentro del repositorio del clasificador. Si una dependencia se instala desde código fuente, debe ubicarse en el workspace o entorno de dependencias correspondiente, separada del código propio del proyecto.

## 5. Incorporar los paquetes propios

La carpeta `catkin_ws/src` debe contener los paquetes desarrollados para este proyecto. La estructura prevista es:

- `clasificador_behavior`
- `clasificador_description`
- `clasificador_gazebo`
- `clasificador_manipulation`
- `clasificador_navigation`
- `clasificador_perception`

No crees paquetes vacíos para sustituir código faltante. Incorpora las carpetas reales del proyecto una vez separadas de las dependencias externas.

## 6. Resolver dependencias y compilar

Cuando `catkin_ws/src` contenga los paquetes propios:

```bash
source /opt/ros/noetic/setup.bash
cd catkin_ws
rosdep install --from-paths src --ignore-src -r -y
catkin_make
source devel/setup.bash
```

Para usar el workspace en nuevas terminales:

```bash
source /opt/ros/noetic/setup.bash
source ~/RUTA/AL/REPOSITORIO/catkin_ws/devel/setup.bash
```

Sustituye la ruta de ejemplo por la ubicación real del repositorio.

## 7. Verificación

Comprueba que ROS reconoce los paquetes propios:

```bash
rospack list | grep clasificador
```

Comprueba la versión de ROS:

```bash
rosversion -d
```

El resultado esperado para esta configuración es `noetic`.

## 8. Ejecución

Los comandos `roslaunch` se añadirán cuando se hayan incorporado y comprobado los archivos launch reales. No se deben asumir nombres de launch ni dar por validada la simulación antes de probarla.

## Notas

- La cámara del proyecto es RGB; no se debe asumir que entrega profundidad.
- El LiDAR 2D se utiliza para detectar obstáculos y estimar distancias.
- La cámara debe contribuir tanto a la detección de personas como a la detección de residuos.
- La seguridad de las personas tiene prioridad durante la patrulla.
- La recolección debe ser física mediante el manipulador; la clasificación no debe limitarse a etiquetas visuales en RViz o Gazebo.
