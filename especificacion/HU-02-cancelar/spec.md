# HU-02 · Cancelar una reserva

**Como** estudiante **quiero** cancelar una reserva de laboratorio **para** liberar el horario reservado cuando ya no necesite utilizarlo para que otro estudiante lo ocupe.

## Criterios de aceptación.

## Criterios de aceptación

- **CA-06 · Cancelación a tiempo.** Dado un estudiante que tiene una reserva registrada a su nombre, cuando solicita cancelarla con al menos 1 hora de anticipación al inicio de la reserva, entonces el sistema permite la cancelación, el laboratorio queda libre en ese horario y la reserva deja de contar para el límite de reservas del estudiante.

- **CA-07 · Cancelación tardía.** Dado un estudiante que tiene una reserva registrada a su nombre, cuando intenta cancelarla con menos de 1 hora de anticipación al inicio de la reserva, entonces el sistema rechaza la cancelación con el mensaje «Solo se puede cancelar con al menos 1 hora de anticipación».

- **CA-08 · Reserva de otra persona.** Dado un estudiante que tiene una reserva registrada a su nombre, cuando otro estudiante intenta cancelarla, entonces el sistema rechaza la cancelación con el mensaje «Solo quien hizo la reserva puede cancelarla».

- **CA-09 · Reserva inexistente.** Dado un número de reserva que no se encuentra registrado en el sistema, cuando un estudiante intenta cancelar dicha reserva, entonces el sistema rechaza la cancelación con el mensaje «La reserva no existe».

## Fuera de alcance

- Modificar la fecha u horario de una reserva existente.
- Cambiar el laboratorio de una reserva.
