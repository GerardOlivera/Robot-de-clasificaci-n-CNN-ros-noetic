# ProyectoFinalClasificadorCNN

Robot móvil autónomo para detectar, recoger y clasificar residuos en un laboratorio simulado, desarrollado con ROS Noetic y Gazebo Classic.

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
- OpenCV

## Estructura del repositorio

```text
ProyectoFinalClasificadorCNN/
├── catkin_ws/
│   └── src/
│       ├── clasificador_behavior/
│       ├── clasificador_description/
│       ├── clasificador_gazebo/
│       ├── clasificador_manipulation/
│       ├── clasificador_navigation/
│       ├── clasificador_perception/
│       ├── gazebo_sfm_plugin/
│       ├── turtlebot3/
│       ├── turtlebot3_simulations/
│       ├── open_manipulator/
│       └── ...
├── documentacion/
├── recursos/
├── resultados/
└── README.md
```

## Preparación del espacio de trabajo

Clona el repositorio y entra en el workspace:

```bash
git clone https://github.com/GerardOlivera/Robot-de-clasificaci-n-CNN-ros-noetic.git
cd Robot-de-clasificaci-n-CNN-ros-noetic/ProyectoFinalClasificadorCNN/catkin_ws
```

Carga ROS Noetic y compila:

```bash
source /opt/ros/noetic/setup.bash
catkin_make -j1 -l1
source devel/setup.bash
```

> La compilación y ejecución deben verificarse en el equipo de desarrollo con las dependencias ROS instaladas. Este README no afirma que todos los paquetes hayan superado todavía una prueba integral.

## Lanzamientos principales

Desde una terminal con el entorno ROS y el workspace cargados:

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

## Documentación y recursos

La carpeta `documentacion/` reúne notas de arquitectura, distribución del laboratorio y configuración. Las carpetas `recursos/` y `resultados/` contienen material auxiliar del proyecto.

## Estado

Proyecto en desarrollo. La presencia de archivos en el repositorio no implica que todas las funciones estén integradas, compiladas o validadas de extremo a extremo.
