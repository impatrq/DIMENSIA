# Medición del husillo T8 y prueba del servo del plato

- **Fecha:** 28/10/2026
- **Responsable:** Joaquín Korylkiewicz
- **Tiempo dedicado:** 6 h
- **Proyecto:** DIMENSIA

## Husillo T8
Se giró la tuerca 10 vueltas completas a mano y subió 80 mm, así que el avance es de **8 mm por vuelta** (T8 de cuatro entradas, no el de paso 2 mm que figuraba en la compra).

Con 1/16 de micropaso (3200 pulsos por vuelta) la velocidad es f/400 mm/s. A 1500 Hz son unos 3,75 mm/s y 80 mm llevan unos 22 s. Con eso quedó definido `F_MAX = 1500 Hz` y un timeout de 45 s para un recorrido de 80 mm, a ajustar cuando se defina el recorrido útil real.

El husillo no se autobloquea: con la fuente apagada el carro cargado podría bajar solo.

## Acople
El acople disponible es rígido, de aluminio, y el agujero es chico para el eje del motor (unos 6,2 mm). Se agrandará el agujero con una mecha más grande.

## Servo del plato
- Se conectó a un stepdown de 5 a 6 V alimentado desde la fuente de 12 V, con la masa unida a la de la ESP32 y la señal en D15. Se midió la tensión de salida antes de conectarlo.
- Se confirmó que es de rotación continua. Una parada giró unos 45°.
- En 8 paradas seguidas con 1 s de pausa, con el plato vacío, se pasó unos 20° de la marca inicial.
- Con la velocidad medida (unos 20,65 °/s) el tiempo por parada debería bajar de 2300 ms a unos 2180 ms.
- El plato y el adaptador todavía no estaban bien fijados, así que parte del error puede ser deslizamiento.

## Estado
Hecho. Los puntos que quedaban abiertos en esta etapa se resolvieron en las pruebas y el montaje siguientes.
