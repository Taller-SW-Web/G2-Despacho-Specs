# Plan de ES-F06-07: Liberar una reserva confirmada

**Responsable:** Kevin Rhamses Bohorquez. **Estado:** Ejecutado localmente; revisión humana pendiente.

**UI:** No aplica: operación interna sin controles de usuario.

## 1. Entradas y revisiones

- [spec.md](./spec.md), criterios CA-01, CA-02, CA-03, CA-04; F-06 y contrato de Operación sobre Specs `2b92674` como base.
- [Modelo de datos](../../arquitectura/modelo-datos.md), flota F-05 y plantillas SDD.
- Frontend `9151d1a`; backend `841470a`. La evidencia identificará las revisiones finales.

## 2. Estrategia y responsabilidades

Operación concentra reglas de jornada/capacidad, persistencia JDBC y transacciones. Gestión consume reservas, liberaciones y proyecciones mediante sus clientes existentes. Gateway publica únicamente las rutas administrativas y de campo permitidas.

## 3. Frontend y componentes React

No aplica. Las pruebas de contrato usan el cliente consumidor de Gestión; no se agrega una pantalla para credenciales de servicio.

## 4. Backend, persistencia e integraciones

Liberar exclusivamente la reserva y despacho indicados, conservando motivo e instante de la primera liberación. Compensación, recepción, cancelación, entrega y reasignación comparten la misma regla idempotente. No reabrir jornada ni liberar otra referencia.

Implementar paquete `jornadas` con controladores, servicio, modelos y repositorio JDBC. Reutilizar el bloqueo `bloquear_operacion_flota()` para mantener el orden de F-05. No invocar HTTP manteniendo bloqueos de tablas. Auditoría en la misma transacción. Migración aditiva para índices, compatibilidad de proyecciones y respuestas idempotentes; script separado revisable para Supabase heredado con Flyway desactivado. No ejecutar automáticamente sobre producción.

### 4.1. Transporte alternativo RabbitMQ (pendiente de activación)

La liberación se entrega por HTTP en el estado actual. RabbitMQ está integrado en backend `859c5c3`, pero deshabilitado por configuración. Al activarse, el mensaje `LIBERACION_CAPACIDAD` en `despacho.capacidad` es una alternativa al endpoint de §5.2 de Operación; el sobre, la topología y las garantías se definen en [Contrato externo §3.6](../../integraciones/api-contract.md#36-mensajería-interna-con-rabbitmq). `idReserva` viaja dentro de `datos` y la respuesta REST `200` con `estado=LIBERADA` sigue siendo la prueba de liberación efectiva para ES-F04-03.

La verificación de esta vía requiere:

- Productor real, broker desechable, consumidor real y PostgreSQL real, con el mismo `eventId` reenviado para comprobar deduplicación.
- Operación detenida durante la publicación, para confirmar que la liberación no se considera aplicada hasta su consumo.
- Mensaje rechazado a la DLQ y procedimiento de recuperación documentado.
- Regresión con el flag deshabilitado: HTTP, Ventas y Gateway sin cambios.

No se marcan estas comprobaciones como ejecutadas: las pruebas actuales del consumidor usan `GestorJornadas` como doble.

## 5. Orden de implementación

| Incremento | Resultado | Dependencia |
|---|---|---|
| I-01 | Contrato, UI, tareas y componentes revisados | Fuentes de §1 |
| I-02 | Frontend y pruebas aisladas | I-01 y componentes disponibles |
| I-03 | Backend y clientes conectados | I-01; contrato canónico |
| I-04 | Pruebas cruzadas y evidencia | I-02/I-03; PostgreSQL aislado y Seguridad real para aceptación publicada |

## 6. Estrategia de verificación

| Criterio | Comprobación | Entorno |
|---|---|---|
| CA-01 | Liberación válida; comprobar efectos y ausencia de mutaciones ante rechazo | Unitario, HTTP y PostgreSQL aislado según el caso |
| CA-02 | Repetición; comprobar efectos y ausencia de mutaciones ante rechazo | Unitario, HTTP y PostgreSQL aislado según el caso |
| CA-03 | Referencia incorrecta; comprobar efectos y ausencia de mutaciones ante rechazo | Unitario, HTTP y PostgreSQL aislado según el caso |
| CA-04 | Autorización e indisponibilidad; comprobar efectos y ausencia de mutaciones ante rechazo | Unitario, HTTP y PostgreSQL aislado según el caso |

Frontend: tipos, pruebas de interacción y construcción. Backend: unitarias, HTTP con JWT identificado como doble, pruebas PostgreSQL para atomicidad, idempotencia y concurrencia. Nunca usar Supabase para suites que limpian datos. El usuario confirmó Docker disponible para las pruebas PostgreSQL aisladas.

## 7. Decisiones y pendientes

- DT-01: Verificación desplegada de Seguridad y de la identidad técnica `modulo-despacho` pendiente; bloquea aceptación desplegada. La API interna no exige scopes, según Operación §5; alineación documental del 11/12/2026.
- DT-02: comprobar script sobre copia del esquema Supabase antes de aplicar; responsable Kevin, bloquea despliegue de nuevas estructuras.
- DT-03: rendimiento menor de 200 ms y revisión visual humana pendientes; no inferirlos de pruebas con dobles.
- DT-04: RabbitMQ integrado y deshabilitado. Antes de activarlo faltan la transacción común entre marcador `eventos_procesados` y efecto de dominio, la detección de mensajes no enrutables, la política de DLQ y la distinción entre publicación aceptada y reserva liberada. Responsables: Kevin con Arquitectura y Gerardo; bloquea la activación, no el flujo HTTP vigente.

## 8. Condiciones para iniciar y cerrar

- [x] Entradas y contrato definidos para comenzar implementación.
- [ ] Pruebas por criterio ejecutadas y trazadas.
- [ ] Revisión humana y dependencias reales verificadas.

## 9. Referencias

1. [Funcionalidad padre](../../funcionalidades/F-06-DisponibilidadCapacidadDiaria.md), Soporte a CA-15; F-02/F-04 [cite: 1].
2. [Contrato de Operación](../../integraciones/api-contract-operacion-reparto.md#52-gestión-libera-una-reserva-en-operación) [cite: 2].
3. [Modelo de datos](../../arquitectura/modelo-datos.md) y [componentes](../../disenio/componentes-react.md) [cite: 3].
4. [Tareas](./tasks.md) y [evidencia](./evidence.md).
