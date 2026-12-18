# TILTING TILES

> ⚠️ Estado: ***FINALIZADO*** Versión académica

Rompecabezas en Java con BlueJ: un tablero de fichas de colores que se inclina en cuatro direcciones hasta llegar a una configuración final.

## El problema

El proyecto inicial de Programación Orientada a Objetos pedía construir, por ciclos, un rompecabezas sobre el proyecto `shapes`: crear y manipular fichas sobre un tablero, moverlas todas a la vez al inclinarlo y saber cuándo se alcanzó la configuración pedida.

## La propuesta

- **Tablero:** se crea vacío con su alto y ancho, solo con la configuración final o con la inicial y la final. Las configuraciones son matrices de caracteres (`r`, `g`, `b`, `y` y `.` para la casilla vacía).
- **Fichas:** se agregan, se borran y se mueven de una casilla a otra.
- **Pegamento y huecos:** una ficha con pegamento arrastra a sus vecinas como un solo grupo, y un hueco bloquea la casilla.
- **Inclinación:** `tilt` mueve todas las fichas hacia arriba, abajo, izquierda o derecha, respetando los grupos pegados.
- **Estado:** `isGoald` dice si se llegó a la configuración final y `actualArrangement` devuelve el tablero actual como matriz.

## Tecnologías

![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white) ![BlueJ](https://img.shields.io/badge/BlueJ-2C5B9E?style=flat-square)

## Estructura del proyecto

```
TILTING-TILES-POOB/
├── src/
│   ├── Puzzle.java      ← tablero, configuraciones, pegamento, huecos e inclinación
│   ├── Tile.java        ← ficha de color
│   ├── Rectangle.java   ← figura del proyecto shapes
│   ├── Canvas.java      ← lienzo del proyecto shapes
│   └── package.bluej    ← proyecto de BlueJ
└── LICENSE
```

## Requisitos

- Java 8 o superior.
- [BlueJ](https://www.bluej.org/) para usarlo de forma interactiva.

## Ejecución

```bash
git clone https://github.com/JuanGuayazanC/TILTING-TILES-POOB.git
cd TILTING-TILES-POOB
javac -encoding utf-8 -d bin src/*.java
```

El proyecto no tiene una clase con `main`: se abre la carpeta `src/` en BlueJ y se crea un `Puzzle` desde el banco de objetos.

## Cómo se usa

```java
Puzzle puzzle = new Puzzle(4, 4);   // alto y ancho del tablero
puzzle.addTile(1, 1, "red");
puzzle.addGlue(1, 1);
puzzle.tilt('d');                   // u, d, l o r
puzzle.isGoald();
```

## Pruebas

El repositorio no incluye pruebas unitarias.

## Estado y limitaciones conocidas

- `tild` y `exchange` quedaron sin implementar.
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
