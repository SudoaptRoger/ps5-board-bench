# PS5 board bench

Simulador de la placa EDM-020 de la PS5 (CFI-1100) para practicar la búsqueda de averías. Rompe una pieza y mira cómo cambian los voltajes.

**[Probar en el navegador](https://sudoaptroger.github.io/ps5-board-bench/)** (mejor en un ordenador)

![La placa encendida](img/real-board.png)

- Enciende la placa y mira el voltaje de cada pista.
- Pulsa **Hide a fault** y encuentra la avería escondida.
- Cambia entre 2D, 3D, piezas separadas y cobre real.

![Una avería escondida](img/averia.png)

![La placa en 3D](img/placa-3d.png)

## En números

- 1.754 piezas y 808 pistas simuladas.
- 4.079 averías probadas una a una.
- 85 de 89 lecturas reales coinciden con la simulación.
- 185 voltajes que nadie ha publicado: salen como desconocidos, no inventados.

Hecho con Unity 6, C#, Python y OpenCV. La idea y las decisiones son mías; el código está escrito con ayuda de Claude Code. Aquí está la demo, no el código fuente.

## Créditos

El cobre de *Real board* está adaptado de las fotos de la wiki de RECESSIM ([cara A](https://wiki.recessim.com/view/File:PS5_PCB_EDM-020_Side_A.jpg), [cara B](https://wiki.recessim.com/view/File:PS5_PCB_EDM-020_Side_B.jpg)), [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). Esa parte y sus capturas llevan la misma licencia. Fuente Roboto, Apache 2.0.

Proyecto no oficial, sin relación con Sony.