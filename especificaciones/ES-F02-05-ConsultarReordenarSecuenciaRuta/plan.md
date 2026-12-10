# Plan de ES-F02-05: Consultar y reordenar la secuencia de ruta

**Responsable:** Tarqui.

**Estado:** Implementación existente conciliada con continuidad estricta el 09/12/2026; aceptación integrada pendiente.

**UI:** Aplica; pestaña "Rutas por repartidor" en `/programacion`.

## 1. Entradas y revisiones

| Documento | Referencia y secciones | Revisión utilizada |
|---|---|---|
| Comportamiento | [spec.md](./spec.md), CA-01 a CA-06 | Especificación atómica SDD. |
| UI | [ui.md](./ui.md), UI-01 a UI-04, CUI-01 a CUI-05 | Especificación de interfaz drag & drop. |
| Funcionalidad padre | [F-02](../../funcionalidades/F-02-ProgramacionAsignacionDespachos.md), RF-06 | Especificación funcional vigente. |
| Contrato de API | [api-contract-gestion-despachos.md §3.2](../../integraciones/api-contract-gestion-despachos.md#32-programación-y-asignación) | Endpoints de ruta y secuencia. |
| Componentes React | [componentes-react.md](../../disenio/componentes-react.md), CR-01, CR-09, CR-13, CR-16 | Componentes Mantine compartidos. |

## 2. Estrategia y responsabilidades

El microservicio `servicio-gestion-despachos` es el propietario de la secuencia de ruta de cada jornada (`posicion_secuencia` en la tabla `despachos`). Expone dos operaciones REST: `GET` para consultar la ruta y `PUT` para reordenar en lote las posiciones. La actualización se ejecuta dentro de una transacción atómica `@Transactional` con bloqueo de fila o bloqueo optimista para prevenir inconsistencias si un repartidor inicia un traslado simultáneamente en F-03.

| Capa | Responsabilidad | Elementos previstos |
|---|---|---|
| Frontend | Lista drag & drop, botones accesibles, barra fija de cambios (CR-13). | `RutaRepartidorView.tsx`, `ListaParadasDnd.tsx`, `BarraCambiosRuta.tsx`. |
| API / Web | Endpoints `GET` y `PUT` de jornada con autorización JWT. | `RutaJornadaController`, `SecuenciaRutaRequestDTO`. |
| Aplicación | Validación de secuencia 1..N continua y bloqueo de no ASIGNADO. | `ReordenarSecuenciaUseCase`, `ConsultarRutaJornadaUseCase`. |
| Dominio | Reglas de inmutabilidad de paradas iniciadas y permutación matemática. | `SecuenciaValidador`, `Despacho`. |
| Infraestructura | Actualizaciones por lote en PostgreSQL y registro de auditoría. | `DespachoRepository`, `AuditoriaRepository`. |

## 3. Frontend y componentes React

- Arrastre nativo y botones accesibles de teclado en este incremento, sin instalar una biblioteca DND adicional.
- Estado local: `paradasOriginales` y `paradasModificadas`. Cuando difieren, se despliega `BarraAccionesFija` (CR-13).
- Las tarjetas de despacho en `EN_CAMINO`, `ENTREGADO` o `FALLIDO` se renderizan como ítems fijos sin `Draggable`.

### Incremento seguro del Hito 4

`RutasProgramacion.tsx` habilita consulta de jornadas desde el monitoreo de Operación, incluidas saturadas, y ruta desde Gestión. Reutiliza los lectores cancelables y descarta respuestas al cambiar sesión/jornada; renueva cada 30 segundos y al recuperar foco cuando no hay edición ni comando abierto. La UI usa botones subir/bajar accesibles y arrastre nativo sin añadir dependencias, con barra CR-13 para guardar/descartar.

El consumidor solo envía permutaciones de fotografías continuas `1..N`, preservando las paradas no `ASIGNADO`. La decisión del usuario del 09/12/2026 conserva esa exigencia: `RutasPersistencia` presenta ordinales continuos y traduce cada ordinal al espacio persistido. Los huecos históricos dejan de bloquear el orden operativo. Jornadas cerradas y comandos pendientes siguen protegidos. No se reescriben posiciones históricas de paradas iniciadas/cerradas ni se requiere migración.

El transporte canónico se precisa en [Gestión §3.2.1](../../integraciones/api-contract-gestion-despachos.md#321-consulta-de-ruta-y-transporte-de-secuencia): versión de ruta y UUID de operación conservados durante la recuperación. Un resultado incierto congela el comando; un rechazo definitivo exige consultar y revisar antes de otra decisión. Estas medidas no acreditan persistencia ni nube.

## 4. Backend, persistencia e integraciones

- **Endpoints:**
  - `GET /api/v1/jornadas/{idJornada}/ruta`: devuelve despachos ordenados por `posicion_secuencia ASC`.
  - `PUT /api/v1/jornadas/{idJornada}/secuencia`: recibe `{ "despachos": [ { "idDespacho": "...", "posicion": 1 }, ... ] }`.
- **Validaciones en backend:**
  - Obtener todos los despachos de la jornada desde la base de datos con `SELECT ... FOR UPDATE` o comprobación de `@Version`.
  - Comprobar que ningún despacho que no esté en `ASIGNADO` haya cambiado de posición.
    - Verificar que los ordinales recibidos sean exactamente `1, 2, ..., N` sin duplicados; traducirlos a espacios persistidos antes del UPDATE.
- **Persistencia:**
  - `UPDATE despachos SET posicion_secuencia = :posicion WHERE id = :idDespacho`.
  - Registro de auditoría `REORDENAMIENTO_RUTA` con lista previa y nueva.

## 5. Orden de implementación

| Incremento | Resultado verificable | Dependencias | Criterios |
|---|---|---|---|
| I-01 | Caso de uso de consulta de ruta y controlador GET. | Repositorio JPA `despachos`. | CA-01. |
| I-02 | Validador de permutación continua y caso de uso PUT con transacción atómica. | I-01. | CA-02, CA-03, CA-04, CA-05. |
| I-03 | Componente React con Drag & Drop, botones de flecha y barra de cambios pendientes. | I-02, Mantine CR-13. | CUI-01 a CUI-05. |

## 6. Estrategia de verificación

- Pruebas unitarias con JUnit 5 de `SecuenciaValidador` probando permutaciones válidas, saltos (1, 3), duplicados (2, 2) y paradas bloqueadas.
- Pruebas de integración con MockMvc verificando respuestas 200, 400 y 409.
- Pruebas de concurrencia: simular cambio simultáneo de estado a `EN_CAMINO` antes de guardar el reordenamiento.
- Pruebas de interacción en React verificando que el botón "Descartar" restaura la lista previa.
