# ES-F02-01: Recepción de solicitudes de despacho

**Funcionalidad padre:** [F-02 — Programación y asignación de despachos](../../funcionalidades/F-02-ProgramacionAsignacionDespachos.md), RF-01 y RF-05.

**Responsable:** Tarqui.

**Estado:** Backend implementado; verificación local y límites en [registro F-02](../ES-F02-08-RegistrarTrazabilidadOperaciones/evidencia/cierre-20261209.md). Integración externa y aceptación pendientes.

**Actor principal:** Módulo de Ventas y Postventa (token de servicio).

**Servicio propietario:** Gestión de Despachos.

**UI:** No aplica una interfaz web ni un cambio visual directo. La recepción es una integración externa de servicio a servicio mediante API REST invocada por Ventas y Postventa; la ausencia de `ui.md` se justifica también en [plan.md](./plan.md).

Documentos SDD: [plan](./plan.md), [tareas](./tasks.md), [evidencia](./evidence.md). Preparación del 16/10/2026 sobre la especificación funcional de F-02; conservar los criterios no acredita su implementación.

Antecedente del 26/10/2026: ruta física canónica, lote íntegro y preparación de CA-08 a CA-10.

Actualización del 04/11/2026: H-G2-01/02/03 cerrados, D-G2-01 cerrado el 03/11 y D-G2-02 cerrado semánticamente el 04/11. Afectados, orden y precedencia aceptados; se conservan CA-01 a CA-13. Sincronización normativa G6 e implementación/pruebas G2 pendientes [cite: 3].

## 1. Contexto y objetivo

Ampliación del 13/11/2026: un distrito inactivo rechaza solicitudes nuevas como destino sin cobertura, incluso con cotización previa o código postal alternativo. Recuperar una creación ya aceptada se reconoce antes de resolver cobertura; no afecta despachos existentes ni sus reprogramaciones. Fuente: [Gestión §3.1.1](../../integraciones/api-contract-gestion-despachos.md#311-administración-de-distritos--13112026), ES-F01-12 CA-03/04.

Todos los pedidos de la tienda se preparan en un único centro de despacho. Cuando un pedido ya fue pagado y su paquete está sellado y listo en ese centro, el módulo de Ventas y Postventa solicita a Despacho su entrega a domicilio. A partir de esa solicitud nace la entidad despacho en estado `PENDIENTE_ASIGNACION` ("En centro de despacho").

El objetivo es recibir, validar e incorporar de forma segura, atómica e idempotente en el Módulo de Despacho las solicitudes de entrega emitidas por Ventas y Postventa. El sistema resuelve la zona de cobertura mediante F-01, consulta en lote a Productos y Ofertas los datos físicos vigentes de las líneas del pedido, calcula el peso y el volumen totales y la fecha programada de entrega, crea el despacho con un paquete lógico (`cantidadPaquetes = 1`), asigna códigos únicos de operación y rastreo y responde de inmediato con la confirmación [cite: 1].

## 2. Alcance

- Incluye: validación sintáctica y de negocio del payload; autenticación con token de servicio y scope `despachos:crear`; validación de clave de idempotencia (`Idempotency-Key`); resolución de zona activa con F-01; consulta en lote de datos físicos a Productos y Ofertas; cálculo de peso total, volumen total y fecha programada; creación de entidad despacho en `PENDIENTE_ASIGNACION`; asignación de código operativo y código de rastreo; registro de auditoría inicial (RT-02).
- Fuera de alcance: asignación de repartidor o jornada (ES-F02-04); creación de turnos o furgonetas (F-05); preparación física o sellado del bulto (operación previa de almacén); cobros o facturación comercial (Ventas y Postventa).

## 3. Actor, precondiciones y resultados

### 3.1. Precondiciones

- El sistema emisor se autentica mediante token de servicio JWT emitido por Seguridad y Usuarios con `sub=modulo-ventas`, `aud=api-despacho` y el scope `despachos:crear`.
- La petición incluye un encabezado obligatorio `Idempotency-Key` con formato UUID v4 de hasta 128 caracteres.
- La llamada declara que el pedido correspondiente está pagado, preparado y listo para entrega; Despacho no consulta el estado interno del pedido en Ventas.
- La solicitud contiene identificador de pedido (`idPedido`), datos del destinatario (`nombre`, `telefono`), destino (`direccion`, `distrito`) y un arreglo `lineas` con al menos un elemento (`sku` no vacío y `cantidad` entera positiva).
- Ventas y Postventa no envía peso, volumen, cantidad de paquetes ni fecha comprometida.
- No se exige cotización previa ni un identificador de cotización. `cotizaciones` es el histórico de F-01 y no sustituye la consulta vigente a G6 ni se escribe desde esta recepción.
- El servicio de Zonas Geográficas (F-01) se encuentra disponible y el destino debe pertenecer a una zona en estado `ACTIVO`.
- Gestión dispone de una credencial con `productos:fisicos:leer` para consultar en lote los datos físicos. Si el respaldo temporal está habilitado, se puede continuar ante los fallos de Productos descritos en CA-14.

### 3.2. Dependencias

- **Ventas y Postventa:** emite la solicitud de entrega según [api-contract.md §7.1](../../integraciones/api-contract.md#71-crear-un-despacho-para-un-pedido-listo-para-entrega).
- **Zonas y Cotizador (F-01):** resuelve la zona de cobertura a partir del distrito o código postal.
- **Productos y Ofertas:** provee peso y dimensiones vigentes por SKU según [api-contract.md §5.2](../../integraciones/api-contract.md#52-integración-de-despacho-con-productos-y-ofertas).
- **Seguridad y Usuarios:** valida firma y claims del token entrante y emite token para consultar Productos.
- **Cola de pendientes (ES-F02-03):** expone el despacho persistido a los gestores de despacho.
- **Trazabilidad (ES-F02-08 / RT-02):** persiste el registro inicial de creación.

### 3.3. Resultados

- Solicitud válida: despacho creado en estado `PENDIENTE_ASIGNACION`, código operativo interno único (ej. `DSP-100234`), código de rastreo (ej. `TRK-78901`), zona resuelta, peso y volumen calculados, `cantidadPaquetes = 1`, fecha programada calculada, auditoría registrada y respuesta `201 Created`.
- Solicitud repetida para el mismo `idPedido`: respuesta `200 OK` con el despacho existente, sin duplicar registros.
- Destino sin zona activa: respuesta `422 Unprocessable Entity` con código `DESP_ERROR_SIN_COBERTURA`.
- SKU desconocido o sin datos físicos válidos: respuesta `422 Unprocessable Entity` según CA-05, con la alternativa CA-14 para SKU desconocidos.
- SKU padre no físico: rechazo íntegro con el error público de no elegibilidad e identificación de todos y únicamente los causantes, literalmente, sin duplicados y en orden de solicitud, conforme al acuerdo D-G2-02 del contrato §5.2.4. La causa es la identidad no física; no se aplica la restricción comercial de F-01.
- Productos y Ofertas no disponible: respuesta `503 Service Unavailable` según CA-06, con la alternativa CA-14 ante fallos técnicos cubiertos por el respaldo.

## 4. Flujo principal y alternativas

1. Ventas y Postventa invoca `POST /api/v1/despachos` enviando el pedido listo para entrega con encabezados de autorización e `Idempotency-Key`.
2. Gestión de Despachos valida el token JWT, el scope `despachos:crear` y la presencia de `Idempotency-Key`.
3. Valida la estructura del payload (datos obligatorios de destinatario, destino y líneas válidas).
4. Resuelve la repetición según el contrato de idempotencia antes de consultar a G6; la escritura posterior conserva las restricciones únicas y el control transaccional para una recepción nueva concurrente.
5. Si no existe, invoca la resolución de cobertura de F-01 a partir del distrito o código postal.
6. Con zona activa confirmada, agrupa los SKU conservando cantidades, verifica el máximo de 100 únicos y consulta los datos físicos por la ruta canónica del contrato.
7. Valida estructura, perfil y clasificación completa del lote o del error contractual. Una unidad física con estado efectivo `INACTIVO` o `BORRADOR` no se rechaza solo por ese estado según H-G2-02 y D-G2-01. Aplica la traducción y precedencia D-G2-02 acordadas según contrato §5.2.4, contrastando la revisión exigible del proveedor.
8. Calcula `pesoTotalKg` como la suma de `pesoUnitario * cantidad` y `volumenTotalM3` como la suma de `volumenUnitario * cantidad`.
9. Registra internamente `cantidadPaquetes = 1` y calcula `fechaProgramada` a partir de la zona, el plazo aplicable y el calendario operativo.
10. Genera el código interno (`DSP-XXXXXX`) y el código de rastreo (`TRK-XXXXX`).
11. Persiste el despacho y su registro de auditoría inicial de forma transaccional, después de las consultas HTTP.
12. Responde `201 Created` con el recurso creado.

| Alternativa | Condición | Comportamiento esperado | Criterio |
|---|---|---|---|
| Reintento idempotente | Ya existe despacho con el mismo `idPedido` | Devuelve `200 OK` con el despacho persistido sin crear duplicado ni mutar estado | CA-04 |
| Sin cobertura | El destino no pertenece a una zona activa de F-01 | Responde `422 Unprocessable Entity` con `DESP_ERROR_SIN_COBERTURA` | CA-02 |
| Datos incompletos | Faltan campos obligatorios o `cantidad <= 0` | Responde `400 Bad Request` detallando errores de validación | CA-03 |
| SKU inexistente o datos incompletos | Inexistencia clasificada en un lote íntegro o error de negocio físico de G6 | Responde `422 Unprocessable Entity` según la traducción contractual, sin despacho | CA-05 |
| Caída de Productos | Productos y Ofertas responde error 5xx o timeout | Responde `503 Service Unavailable` con `DESP_ERROR_PRODUCTOS_NO_DISPONIBLE` | CA-06 |
| Sin autorización | Token ausente, expirado o sin scope | Responde `401 Unauthorized` o `403 Forbidden` | CA-07 |
| Lote inválido | Omisiones, duplicados, inesperados o perfil malformado en `200` | Aplica el error contractual sin despacho parcial | CA-08 |
| Cambio comercial | Unidad física con perfil válido y estado efectivo `INACTIVO` o `BORRADOR` | Continúa otras validaciones según H-G2-02 y D-G2-01 | CA-09 |
| Más de 100 SKU únicos | Límite excedido tras agrupar cantidades | Rechaza antes de llamar a G6 | CA-10 |
| SKU padre no físico | Identificador de padre con variantes bajo D-G2-02 homologado | Rechaza todo e informa los afectados exactos | CA-11 |
| Error no conforme | Detalle obligatorio inválido en esa revisión | Aplica respuesta de Productos inválida, sin inferir afectados | CA-12 |
| Errores mixtos | Diferentes clases de error en el lote | Precedencia bilateral aceptada el 04/11 según contrato §5.2.4, sin resultados parciales | CA-13 |
| Respaldo temporal de Productos | Habilitado y con SKU en `noEncontrados` de un lote íntegro, timeout, fallo de conexión o HTTP `5xx` | Calcula la carga con perfiles reales y provisionales según corresponda y continúa la recepción | CA-14 |

## 5. Reglas, datos e integraciones

| Regla | Descripción comprobable | Origen |
|---|---|---|
| RN-01 | Unicidad absoluta por pedido: no puede existir más de un despacho por `idPedido`. | F-02 RF-05, CA-11 |
| RN-02 | Todo despacho nace estrictamente en estado `PENDIENTE_ASIGNACION`. | F-02 RF-01, RT-01 |
| RN-03 | `cantidadPaquetes` se fija internamente en `1` para el alcance inicial; Ventas no envía este dato. | F-02 RF-01, api-contract §7.1 |
| RN-04 | Peso y volumen no se reciben de Ventas; se calculan en lote consultando Productos y Ofertas. | F-02 RF-05, CA-21 |
| RN-05 | Fecha programada se calcula internamente con base en zona y calendario; no se acepta fecha externa. | F-02 RF-01, api-contract §7.1 |
| RN-06 | Requiere encabezado `Idempotency-Key` (UUID v4 de hasta 128 caracteres). | F-02 RNF Idempotencia, api-contract §7.1 |
| RN-07 | El lote debe estar completo y clasificado una sola vez por SKU; no hay cálculos ni persistencia parciales. | Contrato externo §5.2.1 |
| RN-08 | La elegibilidad de venta de F-01 no se aplica automáticamente al pedido pagado; `INACTIVO`/`BORRADOR` no bastan para rechazar. G6 calcula el estado efectivo y G2 lo consume. | Contrato externo §§5.2.2, 5.2.3 y 11.1 |
| RN-09 | Un SKU padre de producto con variantes no representa unidad física. Su rechazo identificado está acordado en D-G2-02; la revisión exigible se sigue en §11.1. Un producto simple válido conserva su tratamiento normal. | Contrato externo §5.2.4 |
| RN-10 | Se conservan todos y únicamente los afectados del error seleccionado, literalmente, sin duplicados y en orden de solicitud. No se extraen del texto ni se sustituyen por todo el lote. Precedencia aceptada el 04/11. | Contrato externo §§3.5 y 5.2.4 |

| Operación o dependencia | Uso en este comportamiento | Contrato o fuente |
|---|---|---|
| `POST /api/v1/despachos` | Endpoint canónico de recepción externa. | [api-contract.md §7.1](../../integraciones/api-contract.md#71-crear-un-despacho-para-un-pedido-listo-para-entrega) |
| Resolución de zona (F-01) | Obtener zona activa y plazo estimado. | [F-01-Gestor_ZonasGeograficas.md](../../funcionalidades/F-01-Gestor_ZonasGeograficas.md) |
| Consulta física de Productos | Obtener peso y dimensiones en lote por la ruta canónica. | [api-contract.md §5.2](../../integraciones/api-contract.md#52-integración-de-despacho-con-productos-y-ofertas) |
| Auditoría transaccional (RT-02) | Registrar creación con usuario de servicio. | [api-contract-gestion-despachos.md §3.2](../../integraciones/api-contract-gestion-despachos.md#32-programación-y-asignación) |

## 6. Criterios de aceptación

### CA-01. Recepción exitosa con cobertura activa y datos físicos de productos

- **DADO** que Ventas y Postventa envía una solicitud completa con un `idPedido` no registrado previamente, líneas con `sku` y `cantidad` válidos y un destino ubicado en una zona activa de F-01, y Productos y Ofertas devuelve los datos físicos vigentes de cada SKU.
- **CUANDO** se procesa la petición en `POST /api/v1/despachos` con un token de servicio válido con scope `despachos:crear` y un `Idempotency-Key` válido.
- **ENTONCES** el sistema consulta los datos físicos en lote, calcula el peso y el volumen totales, registra la cantidad de paquetes en `1`, calcula la fecha programada a partir de la zona y el calendario operativo, crea el despacho en `PENDIENTE_ASIGNACION`, genera el código operativo y de rastreo, registra la auditoría y retorna `201 Created` con el cuerpo del despacho.

### CA-02. Rechazo por destino sin cobertura activa

- **DADO** una solicitud cuyo destino no coincide con ninguna zona de cobertura activa en F-01.
- **CUANDO** la solicitud es evaluada por el backend.
- **ENTONCES** el sistema responde `422 Unprocessable Entity` con código `DESP_ERROR_SIN_COBERTURA`, no persiste ningún despacho y detalla la causa del rechazo.

### CA-03. Rechazo por solicitud con datos incompletos o inconsistentes

- **DADO** una solicitud sin distrito, sin líneas, con una línea sin `sku` o con una `cantidad` menor o igual a cero.
- **CUANDO** la solicitud es validada en el controlador.
- **ENTONCES** el sistema responde `400 Bad Request`, detalla los campos inválidos en la estructura estándar de error y no persiste registros parciales en base de datos.

### CA-04. Solicitud repetida para el mismo pedido (idempotencia)

- **DADO** que ya existe un despacho registrado para el pedido `PED-2026-00891`.
- **CUANDO** Ventas y Postventa vuelve a enviar una solicitud con el mismo `idPedido`.
- **ENTONCES** el sistema no crea un nuevo despacho, no duplica registros y responde `200 OK` retornando el despacho existente con su estado actual.

### CA-05. Rechazo por SKU inexistente o sin datos físicos válidos

- **DADO** un SKU clasificado como inexistente en una respuesta íntegra con el respaldo temporal desactivado, o un error de negocio de G6 que identifica datos físicos incompletos, incluida su marca de actualización.
- **CUANDO** el backend intenta obtener los datos físicos antes de la persistencia.
- **ENTONCES** el sistema responde `422 Unprocessable Entity` con `DESP_ERROR_PRODUCTO_NO_ENCONTRADO` o `DESP_ERROR_DATOS_FISICOS_INCOMPLETOS` y no crea el despacho.

### CA-06. Rechazo por indisponibilidad de Productos y Ofertas

- **DADO** que el respaldo temporal está desactivado y Productos y Ofertas responde con error `5xx`, agota el tiempo de espera o falla la conexión.
- **CUANDO** se procesa la solicitud de creación de despacho.
- **ENTONCES** el sistema responde `503 Service Unavailable` con `DESP_ERROR_PRODUCTOS_NO_DISPONIBLE` y no persiste el despacho.

### CA-07. Acceso sin autenticación o con scope insuficiente

- **DADO** una petición a `POST /api/v1/despachos` sin token de autorización, con token expirado o sin el scope `despachos:crear`.
- **CUANDO** es evaluada por la capa de seguridad.
- **ENTONCES** el sistema responde `401 Unauthorized` o `403 Forbidden` y no procesa la creación.

### CA-08. Respuesta física inválida

- **DADO** un `200` de G6 con SKU omitidos, duplicados, inesperados o perfil malformado.
- **CUANDO** se valida el lote completo.
- **ENTONCES** se aplica el error contractual de respuesta inválida sin inventar datos, calcular una carga parcial, crear despacho ni escribir cotización.

### CA-09. Estado efectivo después de la compra

- **DADO** una solicitud autenticada de Ventas para un pedido pagado, preparado y listo para entrega, con unidad física existente de estado efectivo `INACTIVO` o `BORRADOR` y perfil válido, incluidas las combinaciones de variante/padre de D-G2-01.
- **CUANDO** F-02 aplica H-G2-02, cerrado el 02/11/2026.
- **ENTONCES** continúa las demás validaciones sin rechazar solo por el estado comercial ni exigir cotización previa. La proyección corresponde a G6; G2 no reconstruye los estados del padre y la variante.

### CA-10. Límite y cantidades del lote

- **DADO** una recepción nueva con líneas repetidas.
- **CUANDO** F-02 agrupa los SKU.
- **ENTONCES** conserva todas las unidades y consulta una sola vez cada SKU hasta 100 únicos; más de 100 se rechazan antes de llamar a G6 o persistir el despacho.

### CA-11. SKU padre no físico con afectados exactos

- **DADO** una recepción nueva con uno o varios SKU padre de productos con variantes, solos o mezclados con unidades válidas, conforme al acuerdo D-G2-02 y la revisión exigible del proveedor.
- **CUANDO** G6 devuelve el rechazo correspondiente y F-02 valida el problema.
- **ENTONCES** rechaza todo con el error público de no elegibilidad como unidad física y conserva todos y únicamente los SKU causantes exactos, sin duplicados y en orden de solicitud. No crea despacho, historial inicial ni cotización. CA-09 no habilita ese SKU; un producto simple válido sí puede continuar.

### CA-12. Detalle obligatorio del error inválido

- **DADO** la revisión D-G2-02 homologada y un rechazo de SKU padre con afectados obligatorios ausentes, vacíos, malformados, duplicados o ajenos al lote.
- **CUANDO** F-02 valida el problema recibido.
- **ENTONCES** aplica el error contractual de respuesta inválida, sin inferir SKU desde texto libre ni atribuir la causa al lote entero, sin persistencia parcial.

### CA-13. Precedencia bilateral de errores mixtos

- **DADO** una recepción nueva con SKU padre no físicos y errores de otras clases, y la precedencia aceptada el 04/11 en contrato §5.2.4.
- **CUANDO** se prueba el mismo conjunto en órdenes diferentes.
- **ENTONCES** F-02 traduce el mismo error prioritario y conserva el mismo conjunto de afectados, ordenado según cada solicitud. Las bases no físicas prevalecen sobre perfiles incompletos y únicamente se identifican los causantes de la condición seleccionada. Rechaza íntegramente sin escrituras y sin afirmar que las demás líneas sean válidas.

### CA-14. Recepción con datos físicos provisionales

- **DADO** que el respaldo temporal está habilitado, el destino tiene cobertura y Productos reporta SKU en `noEncontrados` o presenta una caída técnica cubierta por [el contrato externo §5.2.2](../../integraciones/api-contract.md#522-traducción-de-errores-y-estado-comercial).
- **CUANDO** Gestión recibe una solicitud nueva y válida de Ventas.
- **ENTONCES** calcula el peso y el volumen por cantidad a partir de los perfiles reales y provisionales según corresponda, registra el uso del respaldo y crea el despacho en `PENDIENTE_ASIGNACION`.

## 7. Referencias

1. [cite: 1] [F-02-ProgramacionAsignacionDespachos.md](../../funcionalidades/F-02-ProgramacionAsignacionDespachos.md): especificación funcional padre.
2. [cite: 2] [api-contract.md §7.1](../../integraciones/api-contract.md#71-crear-un-despacho-para-un-pedido-listo-para-entrega): contrato canónico de recepción externa.
3. [cite: 3] [api-contract.md §5.2](../../integraciones/api-contract.md#52-integración-de-despacho-con-productos-y-ofertas) y [§11.1](../../integraciones/api-contract.md#111-homologación-física-g2g6-y-precisiones-de-seguimiento): operación física, H cerrados y precisiones D con estado y fuentes independientes.
