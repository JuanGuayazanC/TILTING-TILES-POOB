# 📌 TILTING TILES

> ⚠️ Estado: ***EN DESARROLLO*** Versión académica

Simulador de tablero dinámico en el que las fichas se inclinan en distintas direcciones. El jugador debe reorganizar fichas sobre un tablero inclinándolas en distintas direcciones hasta alcanzar una configuración objetivo. El sistema combina la lógica de movimientos colectivos con la estrategia de planificación, ya que cada inclinación afecta a todas las fichas simultáneamente. Su diseño busca fortalecer habilidades de resolución de problemas, pensamiento lógico y toma de decisiones en un entorno lúdico y dinámico.

---

## 👥 Autores

SANTIAGO ROCHA DURAN y MARIA IRMA DIAZ ROZO  
- [JUAN SEBASTIÁN GUAYAZÁN CLAVIJO](https://github.com/JuanGuayazanC) → [juan.guayazan-c@mail.escuelaing.edu.co](mailto:juan.guayazan-c@mail.escuelaing.edu.co)  
- LINA JANETH SANCHEZ FORERO → [lina.sanchez@mail.escuelaing.edu.co](mailto:lina.sanchez@mail.escuelaing.edu.co)  

Programación Orientada a Objetos (ISIS POOB - 2 LEC y POOB-201 LAB)  
Decanatura Ingeniería de Sistemas → Centro de Estudios de Ingeniería de Software  
Ingeniería de Sistemas e Ingeniería Estadística  
Escuela Colombiana de Ingeniería Julio Garavito  
2024-2  

---

## 🧠 Índice

* 📌 [Nombre del Proyecto](#-tilting-tiles)
* 🚀 [Características](#-características)
* ⚙️ [Tecnologías](#️-tecnologías)
* 📦 [Instalación](#-instalación-y-requisitos)
* ▶️ [Uso](#️-uso)
* 🧪 [Pruebas](#-pruebas)
* 📁 [Estructura del Proyecto](#-estructura-del-proyecto)
* 📌 [TODOs / Funcionalidades Futuras](#-todos--funcionalidades-futuras)
* 👥 [Autores](#-autores)
* 📄 [Licencia](#-licencia)

---

## 🚀 Características

* ✅ Simulación visual de inclinación de fichas en cuatro direcciones
* ✅ Soporte para fichas pegadas y restricciones de movimiento
* ✅ Estados dinámicos del tablero y evolución paso a paso
* ✅ Proyecto educativo con propósito práctico y modular
* ✅ Compatible con BlueJ, Eclipse o cualquier IDE Java

---

## ⚙️ Tecnologías

![Java](https://img.shields.io/badge/Java-007396?style=flat-square&logo=openjdk&logoColor=white)

* Lenguaje(s): `Java`
* Herramientas: `BlueJ`, `Java AWT`, `Swing`
* Dependencias: solo la biblioteca estándar de Java

---

## 📦 Instalación y Requisitos

### Clonar el repositorio

```bash
git clone https://github.com/JuanGuayazanC/TILTING-TILES-POOB.git
```

### Requisitos

* Java 8 o superior
* BlueJ (recomendado)

---

## ▶️ Uso

Abre la carpeta `src/` como proyecto en BlueJ, compila y crea un objeto `Puzzle` desde el banco de objetos:

```java
Puzzle puzzle = new Puzzle(4, 4);   // alto y ancho del tablero
puzzle.addTile(1, 1, "red");
puzzle.tilt('d');                   // inclina el tablero
```

Para compilar desde la consola:

```bash
javac -encoding utf-8 -d bin src/*.java
```

> [!NOTE]
> El proyecto no tiene una clase con `main`: se usa de forma interactiva desde BlueJ.

---

## ▶️ Uso


```bash
# Desde la carpeta del proyecto
javac src/presentation/PuzzleGUI.java
java src/presentation/PuzzleGUI
```

> \[!NOTE]
> El proyecto implementa un rompecabezas interactivo donde el jugador debe **mover las fichas inclinando el tablero** hasta alcanzar la configuración objetivo.

> \[!TIP]
> Puedes correr el programa desde **IntelliJ IDEA**, **BlueJ** o cualquier IDE compatible con Java sin necesidad de compilar manualmente.

> \[!IMPORTANT]
> La clase principal para iniciar el juego es `PuzzleGUI`, ubicada en el paquete `presentation`.

> \[!WARNING]
> Si se eliminan o mueven las clases del paquete `domain`, la lógica de movimiento del tablero podría dejar de funcionar.

> \[!CAUTION]
> El programa admite tableros de distintos tamaños; asegúrate de no exceder los límites configurados para evitar errores de ejecución.

---

## 🧪 Pruebas

El repositorio no incluye pruebas unitarias.

---

## 📁 Estructura del Proyecto

```
TILTING-TILES-POOB/
├── src/
│   ├── Canvas.java
│   ├── Puzzle.java
│   ├── Rectangle.java
│   ├── Tile.java
│   └── package.bluej
├── README.md
└── LICENSE
```

---

## 📌 TODOs / Funcionalidades Futuras

* [ ] Implementar GUI con JavaFX o Swing
* [ ] Añadir diferentes tipos de fichas (bloques, obstáculos, bonos)
* [ ] Cargar tableros desde archivos externos
* [ ] Modo competitivo y modo sandbox

---

## 📊 Estadísticas del Repositorio

![Lenguaje principal](https://img.shields.io/github/languages/top/JuanGuayazanC/TILTING-TILES-POOB?style=flat-square)
![Tamaño del repositorio](https://img.shields.io/github/repo-size/JuanGuayazanC/TILTING-TILES-POOB?style=flat-square)
![Stars](https://img.shields.io/github/stars/JuanGuayazanC/TILTING-TILES-POOB?style=flat-square)
![Forks](https://img.shields.io/github/forks/JuanGuayazanC/TILTING-TILES-POOB?style=flat-square)
![Issues abiertas](https://img.shields.io/github/issues/JuanGuayazanC/TILTING-TILES-POOB?style=flat-square)

---

## 📄 Licencia

Este proyecto está licenciado bajo propósitos académicos y educativos. Puedes consultar el archivo [LICENSE](./LICENSE) para más información.

---
