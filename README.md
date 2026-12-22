# Modelos 3D de Fishing Game

![El pescador en el muelle, con el faro y el bosque al fondo](imagenes/portada.png)

Modelos low poly que hice en **Blender** para [Fishing Game](https://github.com/Mixowo/Fishing_Game), un juego de pesca en 3D para Android y Windows que desarrollamos en equipo con Godot. Mi parte fueron todos los modelos 3D del juego. Aquí están los 31 en formato `.glb`.

## Personaje

![El pescador en tres poses: en reposo, caminando y pescando](imagenes/personaje.png)

<img src="imagenes/personaje_caminando.gif" alt="El pescador caminando" width="260">

El pescador trae su caña y tres animaciones: reposo (`IDLE1`), caminar (`CAMINAR`) y pescar (`PESCAR`). Tiene 7,114 triángulos.

Archivo: [`modelos/personaje.glb`](modelos/personaje.glb)

## Escenario

| Faro | Barco | Muelle |
| :---: | :---: | :---: |
| ![Faro](imagenes/faro.png) | ![Barco](imagenes/barco.png) | ![Muelle](imagenes/muelle.png) |
| 917 triángulos | 944 triángulos | 1,406 triángulos |

| Puente | Puente de madera | Isla |
| :---: | :---: | :---: |
| ![Puente](imagenes/puente.png) | ![Puente de madera](imagenes/puente_de_madera.png) | ![Isla](imagenes/isla.png) |
| 548 triángulos | 5,704 triángulos | 943 triángulos |

También hay una versión oscura del barco, un bloque de terreno y una nube.

## Naturaleza

**Árboles:** cinco modelos, de 100 a 338 triángulos cada uno.

![Cinco árboles low poly](imagenes/arboles.png)

**Piedras:** cuatro modelos, de 36 a 60 triángulos cada uno.

![Cuatro piedras low poly](imagenes/piedras.png)

**Césped:** diez matas, de 12 a 24 triángulos cada una, y un tramo de césped completo.

![Diez matas de césped](imagenes/cesped.png)

**Robalo:** 452 triángulos.

<img src="imagenes/robalo.png" alt="Robalo" width="420">

## Todo junto

![Vista aérea de la isla con el faro, el muelle y el bosque](imagenes/vista_de_la_isla.png)

La isla armada con estos modelos, en la posición que tienen en el juego.

## Cómo abrirlos

- **Blender:** Archivo > Importar > glTF 2.0.
- **Godot:** copia el archivo `.glb` a la carpeta de tu proyecto.

Las imágenes son renders de los modelos, no capturas del juego. El robalo usa una fotografía como textura.

## Autor

**Angel Manuel Zamarripa Nieblas** · [github.com/zama739](https://github.com/zama739)
