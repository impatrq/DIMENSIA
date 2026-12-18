# Armado del carro con varillas y rodamientos

- **Fecha:** 29/10/2026
- **Responsable:** Joaquín Korylkiewicz
- **Tiempo dedicado:** 4 h
- **Proyecto:** DIMENSIA

## Descripción
Se fijó el plato al servo MG996R de rotación continua y se empezó a calibrar el tiempo por parada (`TIEMPO_PASO_45_MS`) con el plato puesto. El servo se alimentó desde el stepdown, con la masa unida a la de la ESP32 y la señal en D15.

Para reducir el juego se agregó un tornillo central en la cruz y se limaron las puntas de los tornillos largos que sujetan el plato. Con eso el juego bajó bastante.

## Primera prueba
En 8 paradas con 1 s de pausa, el plato vacío dio 3/4 de vuelta (270°) en lugar de una vuelta completa. La primera parada fue de 45° justos y la segunda ya fue más corta, por lo que el error parece de fuerza o roce y no de tiempo.

## Carro y caja de medición
El carro quedó cortado y marcado con los agujeros a realizar. También se avanzó con el montaje de la caja de medición.

## Estado
Finalizado.
