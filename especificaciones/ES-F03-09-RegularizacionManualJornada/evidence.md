# Evidencia de ES-F03-09: Regularización manual de jornadas anteriores

**Estado:** Verificada localmente; pendiente en el entorno publicado.

**Responsable de verificación:** Max Rojas

**Última verificación:** 12/12/2026

## 1. Versión y entorno

- Backend: rama `feature/regularizacion-jornadas` sobre `main` (`a7d8238`).
- Frontend: rama `feature/regularizacion-jornadas` sobre `main` (`ad015fe`).
- Entorno local: Docker Compose del backend (PostgreSQL, Seguridad local, Gestión, Operación y Gateway) y app administrativa en `localhost:5173`.
- Datos: jornada local de prueba del 10/12/2026 con dos despachos sintéticos `ASIGNADO`.

## 2. Cobertura de criterios

| Criterio | Comprobación | Registro | Resultado |
|---|---|---|---|
| CA-01 | Prueba con PostgreSQL y prueba local integrada | EV-01, EV-03 | Aprobado |
| CA-02 | `409` para la jornada de hoy sin llamadas a Gestión | EV-01 | Aprobado |
| CA-03 | Repetición con claves derivadas iguales | EV-01 | Aprobado |
| CA-04 | Rechazo sin llamada a Gestión ni cierre (unitaria) | EV-01 | Aprobado |
| CA-05 | Token de repartidor recibe `403` | EV-01 | Aprobado |
| CUI-01, CUI-02 | Prueba unitaria, E2E con API simulada y UI real | EV-02, EV-03 | Aprobado |

Una comprobación con dobles o API simulada no acredita por sí sola la integración real; EV-03 la cubre en local.

## 3. Registros

### EV-01. Backend

`.\mvnw.cmd clean verify` en `servicio-operacion-reparto` (JDK 25, Testcontainers): 156 pruebas, 0 fallos. Nuevas: `OperacionCampoTests.laRegularizacionDelGestorUsaOrigenManualYCierraComoGestor`, `laRegularizacionRechazadaNoLlegaAGestionNiCierra` y `OperacionCampoPostgresTests.elGestorRegularizaUnaJornadaAnteriorSinTocarLaDeHoy`.

### EV-02. Frontend

`npm run test:administrativo` (301/301), `npm run typecheck`, `npm run build` y `npm run test:flota:e2e` (8/8, incluye la regularización en 390 px).

### EV-03. Prueba local integrada

Gestor de prueba en la app administrativa: el aviso mostró «Regularizar y cerrar» para la jornada del 10/12/2026; tras confirmar, `POST /api/v1/jornadas/{id}/regularizacion` respondió `200` y el aviso desapareció. En PostgreSQL local: jornada `CERRADA` con `tipo_cierre=GESTOR_DESPACHO`; proyecciones `FALLIDO`; historial de Gestión `ASIGNADO → FALLIDO`, motivo `NO_INTENTADO`, origen `MANUAL`, ejecutor el `sub` del gestor y `consumeIntento=false`.

## 4. Pendientes

- Verificar en el entorno publicado tras el despliegue.
- Al integrar `develop`, incluir el nuevo controlador en la clasificación OpenAPI/Scalar (etiqueta F-06 Administración).
