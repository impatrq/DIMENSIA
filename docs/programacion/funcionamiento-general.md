# Funcionamiento general de DIMENSIA para programación

- **Fecha:** 11/11/2026
- **Responsable:** Joaquín Korylkiewicz
- **Tiempo dedicado:** —
- **Proyecto:** DIMENSIA

Documento pensado para quien programa el sistema (Vains). Explica qué hace cada parte de DIMENSIA y cómo se comunican.

## Resumen
DIMENSIA mide piezas de tornería de 5 a 15 cm con dos cámaras y decide si cumplen su tolerancia. La ESP32 mueve los actuadores, la Raspberry Pi mide y decide, y el backend Flask guarda todo y alimenta el dashboard.

## Arquitectura: cuatro capas
La cadena es ESP32 → Raspberry Pi → backend → dashboard.

| Capa | Responsabilidad |
|---|---|
| ESP32-S3, firmware MicroPython | Lee el botón y los finales de carrera, mueve el motor y los servos, obedece los comandos de la Raspberry |
| Raspberry Pi 4, Python | Pide los giros, captura con las cámaras, mide, decide y envía al backend |
| Backend, Flask y SQLite | API, historial, motivo de rechazo y estado compartido |
| Dashboard, HTML, CSS y JS | Selección de pieza y operario, historial, estado en vivo y exportación a CSV |

Reglas de diseño que conviene mantener:
1. La Raspberry nunca mueve un actuador directamente: pide por serie y la ESP32 ejecuta.
2. Todos los tiempos de movimiento (giro de 45°, asentamiento) viven en la ESP32. La Raspberry no manda duraciones.
3. Si el backend no responde, la inspección no se puede perder.

## Ciclo de una inspección
1. **Preparación del turno.** El operario inicia sesión en el dashboard y elige el tipo de pieza, que trae las referencias y tolerancias contra las que se mide. Las cámaras tienen que estar calibradas.
2. **Carga.** El plato espera abajo, con el carro apoyado en el final de carrera inferior. El operario apoya la pieza cerca del centro del plato y cierra la puerta.
3. **Inicio.** El operario aprieta el botón físico (GPIO 14, antirrebote de 50 ms). Estado: `SUBIENDO`.
4. **Subida.** La ESP32 mueve el motor del elevador hasta que se active el final de carrera superior y manda `listo_para_medir`. Si no llega antes del timeout, manda `error_elevador` y el ciclo se aborta.
5. **Medición, 8 veces.** Estado `MIDIENDO`. En cada vuelta la Raspberry manda `girar`, la ESP32 gira el plato 45°, espera 1 s a que se asiente y responde `giro_completado`, y la Raspberry captura las dos cámaras (1920 × 1080) y acumula las medidas.
6. **Procesamiento.** Estado `PROCESANDO`. Con las 8 medidas se promedian diámetro exterior, largo y alto, y se descartan las capturas donde no se detectó la pieza.
7. **Decisión.** Estado `DECISION`. Cada promedio se compara con la referencia más o menos la tolerancia de la pieza activa: si todo está dentro, el resultado es APROBADA; si no, RECHAZADA.
8. **Resultado.** La Raspberry le manda el resultado a la ESP32 y hace `POST /inspeccion` al backend con las medidas. El backend calcula el motivo de rechazo.
9. **Bajada.** Estado `BAJANDO`. El plato baja hasta el final de carrera inferior y el ciclo vuelve a `IDLE`.

## La máquina por dentro
- **Elevador:** motor paso a paso NEMA23 (Wantai 57BYGH633) con acople que gira un husillo T8 (8 mm por vuelta). Dos varillas guía de Ø8 mm mantienen el carro derecho. No se cuentan pasos: el carro se mueve hasta que el final de carrera cierra. Driver TB6600 a 2,0 A y 12 V, con micropaso 1/16.
- **Plato:** disco de Ø200 mm girado por un servo MG996R de rotación continua. No tiene realimentación de ángulo, se lo comanda por tiempo.
- **Cámaras:** dos Logitech C920e conectadas a la Raspberry. La superior mide el diámetro exterior; la lateral, con un panel retroiluminado enfrente, mide largo y alto por silueta.
- **Electrónica:** fuente de 12 V para el driver y la retroiluminación, fuente de 5 V para los servos y cargador dedicado para la Raspberry. Los GND son comunes.
