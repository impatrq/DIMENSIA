# Montaje del motor al husillo T8 y prueba del elevador

- **Fecha:** 29/10/2026
- **Responsable:** Joaquín Korylkiewicz
- **Tiempo dedicado:** 4 h
- **Proyecto:** DIMENSIA

## Montaje y sentido de giro
Se acopló el motor al husillo con el acople mecanizado y se verificó el sentido de giro a mano y con el motor. Con `SENTIDO_SUBIR = 1` el acople gira en sentido horario y la tuerca sube; en sentido antihorario baja.

En 10 s a 800 Hz el acople da unas 2,3 vueltas y la tuerca sube unos 18 mm, lo que coincide con los 8 mm por vuelta medidos. Todavía no hay guía antigiro: durante las pruebas se sostuvo la tuerca con un dedo apoyado en el costado de la brida.

## Problema: driver y fuente
Al principio el motor hacía ruido pero no giraba. La tensión en el driver caía de 11 a 9 V cuando se mandaba el giro, mientras que la fuente se mantenía en 12 V. El problema eran los cables del empalme que compartían la fuente con el servo y el stepdown. Al conectar el driver directo a la fuente se mantuvo en 12 V y el motor giró.

Además, las vueltas daban la mitad de lo esperado: los DIP del driver estaban en 1/32 de micropaso (6400 pulsos por vuelta) y 3,5 A. Se dejaron en 1/16 (3200 pulsos) y 2,0 A, como estaba planeado.

## Velocidad
Con 1/16, la velocidad es f/400 mm/s. En una prueba de ida y vuelta de 10 s a 1500 Hz (unos 3,75 mm/s) subió unos 35 mm y volvió a la marca inicial, sin perder pasos y con el sonido parejo. Quedó `F_MAX = 1500 Hz` y un timeout de 45 s para 80 mm de recorrido, a ajustar cuando se defina el recorrido útil real.

## Finales de carrera
Todavía no estaban montados, así que se accionaron a mano. Se leyeron con el motor parado y cada uno cambia en el pin correcto (ARRIBA en D32, ABAJO en D33). `subir` frenó y devolvió `True` al apretar ARRIBA, y `bajar` hizo lo mismo con ABAJO. Se marcaron para no confundirlos.

## Estado
Finalizado.
