# ES-F03-09: Regularización manual de jornadas anteriores

**Funcionalidad padre:** [F-03 — Web Responsive del Repartidor y Evidencia de Entrega](../../funcionalidades/F-03-AppMovilRepartidor.md)

**Responsable:** Max Rojas

**Estado:** Implementada localmente; pendiente de verificación en el entorno publicado.

**Actor principal:** Gestor de despacho.

**UI:** Aplica; aviso «Jornadas anteriores sin cerrar» del monitoreo de flota (F-06) en la app administrativa.

## 1. Contexto y objetivo

Una jornada de un día anterior puede quedar `ACTIVA` con despachos en `ASIGNADO` o `EN_CAMINO` cuando el repartidor no la cerró y el corte automático (CA-24) está deshabilitado o falló. El cierre administrativo (Operación §4.2.1) la rechaza con `409` porque F-03 es responsable de resolver esos pendientes, y la app del repartidor solo muestra esa jornada como regularización de solo lectura (CA-08). El repartidor y su vehículo quedan bloqueados para abrir nuevas jornadas.

Esta especificación permite que el gestor aplique, a petición y con confirmación, el mismo tratamiento de CA-23/CA-24: los pendientes pasan a `FALLIDO` con motivo `NO_INTENTADO` sin consumir intentos y la jornada se cierra. Amplía el punto «regularización manual de excepciones» que ES-F03-07 dejó fuera de alcance.

## 2. Alcance

- Incluye: operación `POST /api/v1/jornadas/{idJornada}/regularizacion` en Operación, botón «Regularizar y cerrar» en el aviso de jornadas anteriores y confirmación previa con sus consecuencias.
- Fuera de alcance: regularizar la jornada de hoy (sigue el cierre normal o el corte automático), reabrir jornadas, cambiar el motivo `NO_INTENTADO`, liberar reservas o recibir físicamente los paquetes (F-04), y resolver reservas activas sin proyección.

## 3. Actor, precondiciones y resultados

- Autorización: JWT humano `tipo=acceso`, rol `GESTOR_DESPACHO` y `sub` UUID, que se registra como ejecutor y actor del cierre.
- Precondiciones: jornada `ACTIVA` con fecha anterior a hoy en `America/Bogota`.
- Disparador: el gestor pulsa «Regularizar y cerrar» en una jornada anterior con pendientes y confirma.
- Resultado exitoso: cada despacho `ASIGNADO`/`EN_CAMINO` queda en `FALLIDO`/`NO_INTENTADO` en Gestión y en la proyección de Operación, con origen `MANUAL` y el gestor como ejecutor. La jornada queda `CERRADA` con `tipo_cierre=GESTOR_DESPACHO` y auditoría `CIERRE_JORNADA`.

## 4. Flujo principal y alternativas

1. El monitoreo devuelve la jornada en `jornadasAnterioresActivas` con `pendientes=true`.
2. El aviso muestra «Regularizar y cerrar» en lugar de «Cerrar jornada».
3. El gestor abre la confirmación, que explica que los pendientes pasarán a No intentado, deben volver al centro y que el cierre no se puede deshacer.
4. El frontend envía la solicitud sin cuerpo.
5. Operación resuelve cada pendiente en Gestión con una clave de idempotencia derivada de la jornada y del despacho, actualiza la proyección y cierra la jornada.
6. El frontend confirma la respuesta (`estado=CERRADA`, `cerradaEn`), notifica el resultado y vuelve a consultar el monitoreo.

| Alternativa | Condición | Comportamiento esperado | Criterio |
|---|---|---|---|
| Jornada de hoy | `fecha` no es anterior a hoy | `409 DESP_ERROR_CONFLICTO_JORNADA` sin llamar a Gestión | CA-02 |
| Repetición | Jornada ya cerrada | `200` con su estado; no duplica transiciones ni auditoría | CA-03 |
| Gestión no disponible | Falla alguna transición | `503`; la jornada sigue abierta y se puede repetir | CA-04 |
| Carga sin resultado | Reserva activa sin proyección terminal | `409` del cierre; la jornada sigue abierta | CA-04 |
| Sin permiso | Token sin rol `GESTOR_DESPACHO` | `403` | CA-05 |

## 5. Criterios de aceptación

- **CA-01.** DADO una jornada anterior activa con despachos `ASIGNADO`/`EN_CAMINO`, CUANDO el gestor confirma la regularización, ENTONCES esos despachos pasan a `FALLIDO`/`NO_INTENTADO` sin incrementar intentos, con origen `MANUAL` y el gestor como ejecutor, y la jornada queda `CERRADA` como `GESTOR_DESPACHO`.
- **CA-02.** La jornada de hoy no se regulariza por esta vía (`409`) y no se envían transiciones a Gestión.
- **CA-03.** Repetir la operación usa las mismas claves derivadas y no duplica transiciones, cierre ni auditoría.
- **CA-04.** Si una transición o el cierre fallan, la jornada sigue `ACTIVA` y la UI muestra el error sin anunciar éxito.
- **CA-05.** Solo el rol `GESTOR_DESPACHO` puede ejecutar la operación.
- **CUI-01.** El aviso distingue «Cerrar jornada» (sin pendientes) de «Regularizar y cerrar» (con pendientes) y la confirmación enumera las consecuencias antes de ejecutar.
- **CUI-02.** Tras el éxito, la jornada desaparece del aviso por la nueva consulta del monitoreo; una salida incierta exige consultar el estado antes de repetir.

## 6. Contrato

[Operación §4.2](../../integraciones/api-contract-operacion-reparto.md#42-jornadas-y-monitoreo), apartado «Regularización de jornadas anteriores».
