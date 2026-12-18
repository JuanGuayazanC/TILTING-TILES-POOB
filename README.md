# TILTING TILES

> ⚠️ Estado: ***FINALIZADO*** Versión académica

Rompecabezas de fichas de colores que se inclinan en un tablero con pegamento, en Java con BlueJ.

## El problema

El proyecto inicial de Programación Orientada a Objetos pedía construir, por ciclos y sobre el proyecto `shapes`, un rompecabezas de fichas de colores: crearlas y moverlas en un tablero, inclinarlo para que todas se deslicen a la vez y saber cuándo se llegó a la configuración pedida.

## La propuesta

El tablero guarda una matriz de fichas y un mapa de pegamento, y dibuja cada ficha como un rectángulo del proyecto `shapes`. Al inclinarlo, una ficha con pegamento arrastra a sus vecinas como un solo grupo.

- **Tablero:** se crea vacío con su alto y ancho, solo con la configuración final o con la inicial y la final. Las configuraciones son matrices de caracteres (`r`, `g`, `b`, `y` y `.` para la casilla vacía).
- **Fichas:** se agregan, se borran y se mueven de una casilla a otra.
- **Pegamento:** se pone y se quita en una casilla.
- **Inclinación:** `tilt` desliza las fichas en la dirección indicada, respetando los grupos pegados.
- **Estado:** `actualArrangement` imprime y devuelve el tablero actual como matriz, e `isGoald` compara el tablero con la configuración final.

## Tecnologías

![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white) ![BlueJ](https://img.shields.io/badge/BlueJ-2C5B9E?style=flat-square) ![Astah](https://img.shields.io/badge/Astah-1B6AC9?style=flat-square)

## Estructura del proyecto

```
📦 TILTING-TILES-POOB
 ┣ 📂 src/
 ┃ ┣ 📜 Puzzle.java              # Tablero, configuraciones, pegamento e inclinación
 ┃ ┣ 📜 Tile.java                # Ficha de color
 ┃ ┣ 📜 Rectangle.java           # Figura del proyecto shapes
 ┃ ┣ 📜 Canvas.java              # Lienzo del proyecto shapes
 ┃ ┗ ⚙️ package.bluej            # Proyecto de BlueJ
 ┣ 📂 docs/diseno/
 ┃ ┗ 🖼️ tilting-tiles.asta       # Diagrama de clases en Astah
 ┣ ⚙️ .gitignore                 # Archivos que git ignora
 ┣ 📄 LICENSE                    # Licencia MIT
 ┗ 📄 README.md                  # Este archivo
```

El historial muestra la evolución por ciclos: el avance del ciclo 1, que todavía no compila, y la versión entregada, que agrega la inclinación con grupos pegados y el arreglo actual.

## Requisitos

- Java 8 o superior.
- [BlueJ](https://www.bluej.org/) para usarlo de forma interactiva.

Probado con Java 23 en Windows 11, el 2026-12-18.

## Ejecución

```bash
git clone https://github.com/JuanGuayazanC/TILTING-TILES-POOB.git
cd TILTING-TILES-POOB
javac -encoding utf-8 -d bin src/*.java
```

El proyecto no tiene una clase con `main`: se abre la carpeta `src/` en BlueJ y se crea un `Puzzle` desde el banco de objetos. El tablero se dibuja en la ventana del lienzo.

## Cómo se usa

```java
Puzzle puzzle = new Puzzle(3, 3);   // alto y ancho del tablero
puzzle.addTile(2, 0, "red");
puzzle.addTile(2, 1, "green");
puzzle.addGlue(2, 0);               // la ficha roja arrastra a la verde
puzzle.tilt('u');
puzzle.actualArrangement();
```

Salida esperada:

```text
Pegamento aplicado en la posición [2, 0]
1122r g .
. . .
. . .
```

El `1122` es un mensaje de depuración que imprime el cálculo de los grupos pegados.

## Pruebas

Este repositorio no tiene pruebas automatizadas.

## Estado y limitaciones conocidas

- `tilt` solo desliza las fichas hacia arriba (`u`): las direcciones `d`, `r` y `l` recorren el tablero sin mover nada.
- `makeHole`, `tild` y `exchange` quedaron vacíos, así que no hay huecos.
- `isGoald` lanza `NullPointerException` si el tablero se creó solo con alto y ancho, porque no tiene configuración final. Además compara las fichas como objetos y no por color, así que no reconoce un tablero con los mismos colores.
- Imprime mensajes de depuración en la consola.
- No tiene interfaz gráfica propia: se usa desde BlueJ con el lienzo del proyecto `shapes`.

## Autores

SANTIAGO ROCHA DURÁN y MARÍA IRMA DÍAZ ROZO  
* [JUAN SEBASTIÁN GUAYAZÁN CLAVIJO](https://github.com/JuanGuayazanC)
* LINA JANETH SANCHEZ FORERO

Programación Orientada a Objetos (POOB-2 LEC y POOB-201 LAB)  
Decanatura de Ingeniería de Sistemas (ISIS) → Centro de Estudios de Ingeniería de Software  
Ingeniería de Sistemas e Ingeniería Estadística  
Escuela Colombiana de Ingeniería Julio Garavito  
2024-2  

## Estadísticas del repositorio

![Tamaño del código](https://img.shields.io/github/languages/code-size/JuanGuayazanC/TILTING-TILES-POOB?style=flat-square&label=tama%C3%B1o%20del%20c%C3%B3digo)

## Licencia

El código se distribuye bajo la licencia MIT. Ver [LICENSE](LICENSE).
