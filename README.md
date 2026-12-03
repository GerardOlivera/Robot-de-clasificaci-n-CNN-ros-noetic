# Robot de clasificación de residuos con ROS Noetic

Proyecto de robótica móvil para desarrollar y simular un robot autónomo que patrulla un laboratorio, detecta personas y residuos, recoge los residuos físicamente y los transporta a contenedores según su categoría.

## Objetivos del proyecto

- Patrullar el entorno de laboratorio mediante navegación autónoma.
- Detectar personas y residuos usando la cámara RGB.
- Utilizar LiDAR 2D para detectar obstáculos y apoyar la evitación de colisiones.
- Clasificar residuos en cuatro categorías: cartón, bolsas plásticas, botellas plásticas y papel.
- Acercarse a los residuos, recogerlos con el manipulador y depositarlos en el contenedor correspondiente.
- Priorizar la seguridad de las personas durante la navegación.

## Plataforma

- Ubuntu 20.04
- ROS Noetic
- Gazebo Classic 11
- Catkin
- TurtleBot3 Waffle Pi
- OpenManipulator-X
- Cámara RGB y LiDAR 2D
- Simulación desarrollada en WSL2/WSLg

> La cámara del proyecto es RGB; no se debe asumir que proporciona información de profundidad.

## Estructura

El repositorio contiene el workspace Catkin en `catkin_ws/`. Los paquetes propios del proyecto se encuentran en `catkin_ws/src/`:

- `clasificador_behavior`: coordinación del comportamiento general y la clasificación.
- `clasificador_description`: descripción del robot y sus componentes.
- `clasificador_gazebo`: mundo y elementos de simulación.
- `clasificador_manipulation`: integración del mecanismo de manipulación.
- `clasificador_navigation`: configuración y lógica de navegación.
- `clasificador_perception`: percepción y recursos de clasificación.
- `gazebo_sfm_plugin`: plugin de simulación de personas.

También se incluyen dependencias y paquetes de soporte del ecosistema TurtleBot3 y OpenManipulator.

## Preparación del entorno

Instalar ROS Noetic y las dependencias requeridas por los paquetes del workspace. Después, ejecutar:

```bash
cd ~/ProyectoFinalClasificadorCNN/catkin_ws
source /opt/ros/noetic/setup.bash
rosdep install --from-paths src --ignore-src -r -y
catkin_make -j1 -l1
source devel/setup.bash
```

## Ejecución

Con el entorno ROS y el workspace cargados:

```bash
roslaunch clasificador_gazebo laboratorio.launch
```

Para iniciar la navegación:

```bash
roslaunch clasificador_navigation navigation.launch
```

Para iniciar la patrulla autónoma:

```bash
roslaunch clasificador_navigation autonomia.launch
```

Los nodos y lanzadores pueden evolucionar durante el desarrollo. Consultar los archivos `launch/` de cada paquete para conocer sus argumentos y dependencias.

## Datos y modelos

Los datasets, modelos entrenados y recursos de simulación deben conservarse junto a sus archivos de configuración cuando sean necesarios para reproducir las pruebas. Revisar las licencias de los recursos de terceros antes de redistribuirlos.

## Estado

Proyecto en desarrollo. La publicación del código no implica que todos los módulos estén terminados ni que el sistema completo haya sido validado de extremo a extremo.

## Consideraciones para contribuciones

- No subir carpetas generadas como `build/`, `devel/` o `install/`.
- No subir credenciales, tokens, claves privadas ni archivos locales sensibles.
- No incorporar archivos de respaldo temporales (`.bak`, `.old`).
- Mantener las dependencias de terceros y sus licencias correspondientes.
