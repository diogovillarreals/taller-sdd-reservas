# Plan técnico · HU-02

## Decisiones

- Clase `ServicioReservas` con el método `public void cancelar(int idReserva, String estudiante, LocalDateTime ahora)`.
- La hora actual se recibe como parámetro `ahora`, sin utilizar `LocalDateTime.now()`.
- Las reservas se buscan mediante el método `buscar(int idReserva)` y se eliminan de la lista en memoria cuando la cancelación es válida (CA-06).
- Datos inválidos (CA-09) lanzan `IllegalArgumentException`; conflictos con el estado del sistema (CA-07, CA-08) lanzan `IllegalStateException`.

## Pruebas

- Archivo `src/test/java/reservas/CancelarTest.java`, una prueba por criterio (CA-06 a CA-09), utilizando fechas y horas fijas.
