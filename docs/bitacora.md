## 2026-11-03 - Conseguir componentes para el armado pre-final del proyecto
- Estado: terminado
- Tiempo: 2 horas
- Conseguí los componentes necesarios para el armado pre-finals

## 2026-11-05 - Montaje de electrónica en la placa
- Estado: terminado
- Tiempo: 8.5 horas
- Soldadura de todos los componentes en la placa

## Fotos de la tarjeta del 2026-11-03 (componentes para el armado pre-final)
- Microinterruptores con palanca y rodillo, modelo V-156-1C25 (3 unidades)

![Componente en su bolsa](fotos/componentes-bolsa.jpeg)
![Tres microinterruptores V-156-1C25](fotos/microswitches.jpeg)

## 2026-10-27 - Mecanizado de acople de motor a husillo
- Estado: terminado
- Tiempo: 1 hora
- Agrandé el agujero del acople para poder adaptarlo al eje de nuestro motor, ya que venía acoplado a otro más chico

![Acople flexible de aluminio (imagen de referencia, no es foto propia)](fotos/acople-referencia.jpg)

## 2026-10-27 - Búsqueda de acople de 6mm a 8mm
- Estado: terminado
- Tiempo: 1.5 horas
- Estuve buscando esta pieza para poder presentar un prototipo el viernes, ya que la que pedimos llega la semana que viene

## 2026-10-16 - Actualización de lista de materiales
- Estado: terminado
- Tiempo: 1 hora
- Actualicé la lista de materiales del proyecto: categoría, componente, modelo buscado, cantidad, estado de compra y links de cada ítem

![Planilla de lista de materiales actualizada](fotos/lista-materiales.png)

## 2026-09-30 - Análisis de alimentación de sistemas para ver qué compramos y diseñamos
- Estado: terminado
- Tiempo: 1 hora
- Investigué alternativas para alimentar a Dimensia: baterías de 12 V, powerbanks, fuentes switching, etc. Analizando también los pull downs y pull ups necesarios para alimentar todo el circuito
- Baterías analizadas: Melex GC2-8/170 (170 Ah) y Vision HP12-116W (12 V, 20 Ah)

![Batería Melex GC2-8/170, 170 Ah](fotos/bateria-melex.jpeg)
![Batería Vision HP12-116W, 12 V 20 Ah](fotos/bateria-vision.jpeg)

## 2026-09-22 - Corte de planchuelas para la base
- Estado: terminado
- Tiempo: 2 horas
- Medí los caños y los corté formando unas planchuelas. Esto va a ir soldado con los caños cortados la semana pasada

## 2026-10-21 - Viendo de la parte mecánica de la estructura que hace falta imprimir
- Estado: terminado
- Tiempo: 2 horas
- Simplifiqué lo que teníamos pensado para la parte mecánica del proyecto, revisando qué piezas de la estructura hace falta imprimir

![Modelo 3D de la estructura simplificada](fotos/estructura-simplificada.png)

## 2026-09-15 - Contacto con sponsors de electrónica
- Estado: terminado
- Tiempo: 0.5 horas
- Me comuniqué con sponsors de electrónica para el proyecto

## 2026-09-08 - Actualización de lista de materiales (tornillo y tuerca del husillo)
- Estado: terminado
- Tiempo: 1 hora
- Averigüé si en aeronáutica había un tornillo del largo y diámetro que necesitamos, y no hay
- Charlando con un profe del fondo concluimos que lo mejor es comprar el tornillo + tuerca de Mercado Libre, porque viene con todo lo necesario: el tornillo del largo, diámetro y paso de rosca que necesitamos, con una tuerca de bronce antifricción, más un resorte necesario
- Fabricándolo me iba a gastar mucha plata y tiempo, y encontrar esa pieza es imposible acá, así que lo ideal es comprarla

## 2026-08-19 - Diseño de elevador de piezas
- Estado: terminado
- Tiempo: 1.5 horas
- Diseñé el elevador de piezas del proyecto

![Modelo 3D del elevador de piezas](fotos/elevador-piezas.png)

## 2026-09-04 - Ver qué programa se usa y toda la data para imprimir en 3D
- Estado: terminado
- Tiempo: 1 hora
- Estuve averiguando cómo diseñar piezas en 3D
- Kory ya está diseñando las piezas en el programa

## 2026-09-03 - Análisis de piezas a fabricar
- Estado: terminado
- Tiempo: 2 horas
- En base a la investigación del otro día, estuve viendo lo que tenemos que fabricar, de qué material y cómo llevarlo a cabo, ya sea en impresora 3D o en el torno

## 2026-09-03 - Contacto con sponsors
- Estado: terminado
- Tiempo: 1 hora
- Me comuniqué con sponsors para el proyecto

## 2026-09-02 - Analizando piezas que hay que fabricar (torno, impresora 3D)
- Estado: terminado
- Tiempo: 3 horas
- Dividiendo cada parte de la estructura, me puse a averiguar qué piezas vamos a tener que fabricar. Por ejemplo, un carro que adapta el plato con el husillo y permite que suba o baje

## 2026-09-01 - Charla técnica con todo el equipo
- Estado: terminado
- Tiempo: 0.5 horas
- Debatimos cómo avanzar conectando la estructura con la electrónica
- Fuimos ideando un plan semana a semana para avanzar con el proyecto

## 2026-08-12 - Estructura/diseño final
- Estado: terminado
- Tiempo: 4 horas
- Trabajo en equipo
- Después de hacer muchos planos, ideas y puntos de vista diferentes, quedó cerrada la estructura a construir
- Objetivo de la semana: terminar los planos y conseguir los materiales necesarios para la construcción

![Modelo 3D de la estructura final del proyecto](fotos/estructura-final.png)

## 2026-10-29 - Montar el motor al husillo T8 y probar el elevador de carga
- Estado: terminado
- Tiempo: 4 horas
- Trabajo en equipo

### Montaje y sentido
- Acoplé el motor al husillo con el acople que mecanizamos y verifiqué el sentido de giro a mano y con el motor
- Con `SENTIDO_SUBIR = 1` el acople gira en sentido horario y la tuerca sube; en sentido antihorario baja
- En 10 s a 800 Hz el acople da unas 2,3 vueltas y la tuerca sube unos 18 mm, lo que coincide con los 8 mm por vuelta medidos
- Todavía no tenemos la guía antigiro, así que durante las pruebas sostuve la tuerca con un dedo apoyado en el costado de la brida

### Driver y fuente
- Al principio el motor hacía ruido pero no giraba. Medí la tensión en el driver y caía de 11 a 9 V cuando mandaba el giro, mientras que la fuente se mantenía en 12 V
- El problema eran los cables del empalme que compartían la fuente con el servo y el stepdown. Al conectar el driver directo a la fuente se mantuvo en 12 V y el motor giró
- Al ver que las vueltas daban la mitad de lo esperado, revisé los DIP del driver: estaban en 1/32 de micropaso (6400 pulsos por vuelta) y en 3,5 A. Los dejé en 1/16 (3200 pulsos) y 2,0 A, como estaba planeado

### Velocidad
- Con 1/16, la velocidad es f/400 mm/s
- Probé ida y vuelta de 10 s a 1500 Hz (~3,75 mm/s): subió unos 35 mm y volvió a la marca inicial, sin perder pasos y con el sonido parejo
- Dejé `F_MAX` = 1500 Hz y un timeout de 45 s para 80 mm de recorrido, a ajustar cuando se defina el recorrido útil real

### Finales de carrera
- Los finales todavía no están montados, así que los accioné a mano
- Primero los confundí: apretaba el de ABAJO (D33) creyendo que era el de ARRIBA (D32). Los leí con el motor parado y vi que cada uno cambia en el pin correcto
- Con eso, `subir` frenó y devolvió `True` al apretar ARRIBA, y `bajar` hizo lo mismo con ABAJO. Los marqué para no volver a confundirlos

### Pendiente
- Armar el carro de madera con dos varillas lisas, una a cada lado del husillo, con 4 rodamientos lineales, para que la tuerca no gire y el carro no se incline
- Montar los finales con una leva sobre el carro y los topes mecánicos en los extremos
- Probar con el plato y la pieza (el plato todavía no está bien fijado al servo, y hay que recalibrar `TIEMPO_PASO_45_MS` con la pieza puesta)
- Correr el ciclo completo con el carro real
- Como el husillo no se autobloquea, con la fuente apagada el carro cargado puede bajar solo, así que conviene bajarlo antes de cortar la fuente

![Prueba del motor con el husillo T8, el driver y los finales de carrera](fotos/montaje-husillo.jpeg)