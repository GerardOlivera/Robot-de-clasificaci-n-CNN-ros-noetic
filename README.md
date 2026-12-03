# Robot de clasificación de residuos con ROS Noetic

Proyecto de robótica móvil para la detección, recogida y clasificación física de residuos mediante un robot simulado en ROS Noetic y Gazebo Classic.

## Objetivo

Desarrollar un robot móvil autónomo capaz de:

- Navegar por un entorno de laboratorio.
- Detectar personas y residuos mediante una cámara RGB.
- Utilizar LiDAR para detectar obstáculos y apoyar la evitación de colisiones.
- Clasificar residuos en cuatro categorías: cartón, bolsas plásticas, botellas plásticas y papel.
- Acercarse a los residuos, recogerlos mediante un mecanismo de manipulación y transportarlos al contenedor correspondiente.

## Plataforma de desarrollo

- Ubuntu 20.04
- ROS Noetic
- Gazebo Classic
- TurtleBot3 Waffle Pi como base móvil
- OpenManipulator-X como mecanismo de manipulación
- Simulación ejecutada en WSL2/WSLg

## Estructura prevista

El proyecto ROS se organiza dentro del espacio de trabajo:

```text
ProyectoFinalClasificadorCNN/
└── catkin_ws/
    └── src/
        ├── clasificador_behavior/
        ├── clasificador_description/
        ├── clasificador_gazebo/
        ├── clasificador_manipulation/
        ├── clasificador_navigation/
        ├── clasificador_perception/
        └── gazebo_sfm_plugin/
```

La estructura puede variar conforme avance el desarrollo.

## Requisitos

- Ubuntu 20.04
- ROS Noetic
- Gazebo Classic compatible con ROS Noetic
- Catkin
- Paquetes y dependencias ROS declarados en los archivos `package.xml` de cada paquete

## Compilación

Desde la raíz del espacio de trabajo:

```bash
cd ~/ProyectoFinalClasificadorCNN/catkin_ws
source /opt/ros/noetic/setup.bash
rosdep install --from-paths src --ignore-src -r -y
catkin_make -j1 -l1
source devel/setup.bash
```

## Estado

Repositorio inicializado. La incorporación del código fuente, modelos, mundos, mapas y configuraciones del proyecto se realizará desde la copia local de desarrollo, después de revisar los archivos generados y las dependencias externas.

## Notas

- No se deben subir las carpetas generadas `build/`, `devel/` e `install/`.
- Revisar los modelos y recursos externos antes de redistribuirlos.
- No incluir credenciales, tokens, datos personales ni archivos locales de configuración.
