# Prueba del motor del elevador

- **Fecha:** 23/10/2026
- **Responsable:** Joaquín Korylkiewicz
- **Tiempo dedicado:** 6 h
- **Proyecto:** DIMENSIA 

## Objetivo
Probar sobre la mesa, sin husillo y sin carga, el motor paso a paso del elevador con su driver y una ESP32 de repuesto, y también los tres finales de carrera. El objetivo completo (que el plato suba y baje) quedó pendiente porque todavía no estaba el husillo T8.

## Hardware identificado
- **Motor:** Wantai 57BYGH633. Según la ficha del fabricante es un NEMA23 (57 x 57 mm, 3 A por fase, 6 cables, unos 1 kg) y no un NEMA17 como figuraba en el código y la documentación. Esto afecta al soporte y al acople.
- **Driver:** dice solo "Microstep Driver". Por la tabla de microllaves es de tipo TB6600 (entradas PUL, DIR y ENA con optoacoplador, 9 a 42 V).
- **ESP32:** ESP32-D0WD-V3, 4 MB de flash, MicroPython v1.28.0.

## Problema: la ESP32 no aparecía en la computadora
Windows no mostraba ningún puerto. El listado de dispositivos USB detectaba un "CP2102 USB to UART Bridge Controller" sin driver. Se instaló desde Windows Update (Silicon Labs - Ports 11.2.0.167) y la placa apareció como COM5.

## Conexión del motor
Se midieron las seis bobinas con el multímetro:

| Par de cables | Resistencia |
|---|---|
| Rojo - Blanco | 1,2 ohm |
| Blanco - Azul | 1,0 ohm |
| Negro - Amarillo | 1,0 ohm |
| Verde - Amarillo | 1,0 ohm |
| Rojo - Azul | entre 2 y 2,5 ohm (la lectura oscilaba) |
| Negro - Verde | 1,9 ohm |

Los centros de bobina son Blanco y Amarillo, que se dejaron aislados y sin conectar. Conexión: Rojo a A+, Azul a A-, Negro a B+ y Verde a B-.

Driver configurado en 1/16 de micropaso y 2,0 A. PUL+ al GPIO 14, DIR+ al GPIO 12, PUL- y DIR- a GND y ENA sin conectar. Las entradas del driver responden a los 3,3 V de la ESP32 sin adaptador.

## Resultados (12 V, sin carga)
- Con ENA sin conectar, el driver sostiene el eje (0,60 a 0,64 A en reposo, eje trabado).
- Con una fuente de 2 A el motor perdía pasos y la tensión caía a poco más de 11 V. Con una de 3 A anduvo parejo, más rápido y con más fuerza, consumiendo entre 1,9 y 2 A.
- El barrido de 200 a 6000 Hz fue constante y progresivo, con la corriente entre 1 y 2,2 A y un sonido más agudo desde unos 3000 Hz.
- En las pruebas de ida y vuelta a 1000, 2000, 3000 y 4000 Hz la marca del eje volvió al punto de partida. La rampa de 200 a 3000 Hz arrancó y frenó suave.
- DIR = 1 gira en sentido horario y DIR = 0 antihorario, mirando el eje de frente. Falta definir cuál sube con el husillo montado.
- El motor y el driver quedaron tibios.

## Revisión de elevador.py
Estaba escrito para un NEMA17 con A4988 y asume 200 pasos por vuelta. Con 1/16 de micropaso, subir() y bajar() dieron 2 vueltas y 1/4 y tardaron 12.211 ms cada una, devolviendo False porque no había finales conectados. El timeout cuenta pasos y no tiempo, y ENABLE (GPIO 13) no hace nada porque ENA no está conectada.

## Finales de carrera
Los tres son microswitches sueltos TBCin V-156-1C25, sin electrónica ni alimentación. Se identificaron COM, NC y NO con el multímetro en continuidad. Los tres COM van a GND y cada NO a su propio pin: ARRIBA a D32, ABAJO a D33 y PUERTA a D18. Con el script de prueba, al apretar cada palanca pasó solo su línea a ACTIVO y volvió a libre al soltar.

## Acople
Se sacó la pieza de aluminio del eje. Con el calibre el eje midió unos 6,2 mm, que no coincide con 6,0 ni con 6,35 mm. Se verificará con mechas antes de comprar el acople.

## Pendiente
Comprar el husillo T8 y el acople flexible, ajustar el soporte (estaba pensado para un NEMA17), probar con carga y con rampa en elevador.py, y definir micropasos, timeout y el pin de la puerta.
