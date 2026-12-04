# ProyectoFinalClasificadorCNN

Robot móvil autónomo para detectar, recoger, transportar y clasificar residuos en un laboratorio simulado, desarrollado con ROS Noetic y Gazebo Classic.

## Objetivo

El robot patrulla el entorno, detecta personas y residuos, evita obstáculos y personas, recoge físicamente los residuos con su manipulador y los transporta hasta el contenedor correspondiente.

## Clases de residuos

- Cartón
- Bolsas plásticas
- Botellas plásticas
- Papel

## Arquitectura general

- **Plataforma móvil:** TurtleBot3 Waffle Pi.
- **Manipulación:** OpenManipulator-X.
- **Percepción:** cámara RGB para reconocer personas y residuos; LiDAR 2D para detectar obstáculos y estimar distancias. No se presupone que la cámara RGB proporcione profundidad.
- **Navegación:** ROS Navigation Stack, AMCL y move_base.
- **Simulación:** Gazebo Classic.
- **Comportamiento:** coordinación de patrulla, evasión, clasificación, recogida y depósito.

La seguridad de las personas tiene prioridad: el robot debe detenerse o replantear su trayectoria cuando detecta una persona en su recorrido.

## Entorno de desarrollo

- Ubuntu 20.04
- ROS Noetic
- Gazebo Classic 11
- Catkin
- Python 3
- OpenCV y NumPy

## Estructura del repositorio

Los paquetes desarrollados específicamente para este proyecto son:

- `catkin_ws/src/clasificador_behavior/`
- `catkin_ws/src/clasificador_description/`
- `catkin_ws/src/clasificador_gazebo/`
- `catkin_ws/src/clasificador_manipulation/`
- `catkin_ws/src/clasificador_navigation/`
- `catkin_ws/src/clasificador_perception/`

Los paquetes de terceros y librerías descargadas no se incorporan como código fuente del proyecto. Sus nombres y función se documentan únicamente en el archivo de texto `LIBRERIAS.txt`.

## Preparación del espacio de trabajo

Clona el repositorio y entra en el workspace:

```bash
git clone https://github.com/GerardOlivera/Robot-de-clasificaci-n-CNN-ros-noetic.git
cd Robot-de-clasificaci-n-CNN-ros-noetic
```

Carga ROS Noetic, inicializa Catkin si todavía no existe el archivo `catkin_ws/src/CMakeLists.txt`, y compila:

```bash
source /opt/ros/noetic/setup.bash
cd catkin_ws/src
catkin_init_workspace
cd ..
catkin_make -j1 -l1
source devel/setup.bash
```

Las dependencias externas deben estar instaladas antes de compilar. Consultar `LIBRERIAS.txt`.

## Lanzamientos principales

Desde una terminal con ROS y el workspace cargados:

```bash
roslaunch clasificador_gazebo laboratorio.launch
```

Para iniciar navegación:

```bash
roslaunch clasificador_navigation navigation.launch
```

Para iniciar la autonomía:

```bash
roslaunch clasificador_navigation autonomia.launch
```

El paquete de comportamiento también contiene el lanzamiento del sistema completo:

```bash
roslaunch clasificador_behavior sistema_completo.launch
```

Los lanzamientos pueden requerir parámetros, dependencias y configuración adicional según el estado del entorno de simulación.

## Estado

Proyecto en desarrollo. La presencia de archivos en el repositorio no implica que todas las funciones estén integradas, compiladas o validadas de extremo a extremo.
