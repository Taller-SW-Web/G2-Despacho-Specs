# Visión General: Módulo de Despacho y Entrega a Domicilio

Este documento describe el módulo de Despacho y Entrega a Domicilio del Marketplace Multicanal de productos deportivos: su propósito, la trazabilidad con los lineamientos del curso, la relación entre sus funcionalidades, el ciclo de vida del despacho y los requisitos transversales que todas las funcionalidades deben cumplir.

El detalle de cada funcionalidad vive en `funcionalidades/`, los endpoints en `integraciones/api-contract.md` y la persistencia en `arquitectura/modelo-datos.md`. Ante una diferencia entre este documento y una especificación funcional, prevalece la especificación y este documento debe corregirse.

---

## 1. Propósito y contexto

El módulo de Despacho y Entrega es uno de los siete módulos del Marketplace Multicanal. Su actor principal es el **Gestor de Despacho**.

Todos los pedidos de la tienda, sin importar el canal por el que se vendieron, se preparan en un **único centro de despacho**. Cuando un pedido ya fue pagado y su paquete está sellado en ese centro, Ventas y Postventa solicita el despacho. Desde ese momento el módulo se encarga de **enviar el paquete**: asignarlo a un repartidor, llevarlo al domicilio del cliente y, si la entrega no se concreta, traerlo de vuelta al centro de despacho.

El módulo es **dueño de la entidad despacho**. No es dueño del pedido ni del pago (Ventas y Postventa), del producto ni del stock (Productos y Ofertas), ni de los usuarios (Seguridad y Usuarios); esa información se obtiene exclusivamente mediante APIs.

### 1.1. Problemas que resuelve

- **Cobertura y costo de envío inciertos:** los canales necesitan saber, antes de confirmar un pedido, si el destino está cubierto y cuánto cuesta el envío.
- **Asignación sin información de capacidad:** sin saber quién está en turno y cuánta carga lleva, se sobrecarga a los repartidores o se asignan paquetes a furgonetas sin capacidad.
- **Entregas sin respaldo:** toda entrega, exitosa o fallida, queda respaldada por una fotografía trazable al repartidor que la registró.
- **Paquetes no entregados sin control:** todo paquete no entregado regresa al centro de despacho, su recepción se confirma y el Gestor decide si se reintenta o se cierra.
- **Falta de visibilidad del pedido:** Ventas y Postventa, los canales y el Gestor conocen cada avance del despacho a partir de sus cambios de estado.

### 1.2. Principios arquitectónicos

- **Base de datos por microservicio:** cada uno de los dos microservicios usa una base PostgreSQL lógica propia y no accede directamente a bases ajenas.
- **Integración asíncrona entre módulos:** los cambios de estado hacia Ventas se comunican mediante webhook con outbox. Las solicitudes entrantes (cotización, solicitud y cancelación de despacho, seguimiento) se responden de inmediato.
- **Dos microservicios con persistencia aislada:** Gestión de Despachos implementa F-01, F-02 y F-04; Operación de Reparto y Flota implementa F-03, F-05 y F-06. Se comunican mediante APIs internas y no comparten tablas ni modelos JPA.
- **Transporte interno opcional:** RabbitMQ está integrado para proyecciones y liberaciones de Gestión hacia Operación, pero deshabilitado por configuración; su activación está pendiente. Las operaciones que requieren respuesta inmediata siguen por HTTP [cite: 3].
- **Fuentes únicas:** F-01 es la única fuente de cobertura, F-06 la única de disponibilidad y ocupación, Gestión mantiene el catálogo canónico de motivos y la máquina de estados común es la única vía para cambiar el estado de un despacho.
- **Desarrollo guiado por especificaciones (SDD):** las especificaciones son la fuente para el desarrollo asistido con IA y deben mantenerse coherentes entre sí.
- **Autonomía de pruebas:** el módulo genera despachos simulados para probarse sin depender de Ventas y Postventa.

---

## 2. Trazabilidad con los lineamientos del curso

| Lineamiento del curso | Dónde se cubre |
|---|---|
| Generación de solicitud de despacho a partir de un pedido | F-02 (RF-01, RF-05) |
| Asignación de despacho a operador/repartidor | F-02 (RF-03, RF-06, RF-07), apoyado por F-06 |
| Gestión de estados del despacho | Requisitos transversales RT-01 a RT-03 (sección 6) |
| Gestión de zonas y tarifas de entrega | F-01 |
| Seguimiento del pedido en ruta | Requisito transversal RT-04 (sección 6) |
| Registro de entrega y evidencia de recepción | F-03 (RF-05, RF-09) |
| Gestión de entregas fallidas/reprogramaciones | F-03 (RF-06, RF-07) y F-04 |

F-05 y F-06 no figuran como lineamientos propios: existen para que la asignación se haga sobre información confiable de disponibilidad y capacidad. F-05 administra el catálogo de repartidores y vehículos; F-06 gobierna jornadas, ocupación y reservas.

---

## 3. Funcionalidades y responsables

| ID | Funcionalidad | Responsable | Actor principal | Rol en el módulo |
|---|---|---|---|---|
| **F-01** | [Gestor de zonas geográficas y cotizador de envíos](funcionalidades/F-01-Gestor_ZonasGeograficas.md) | Valqui | Gestor de Despacho / Administrador | Zonas, tarifas, cotización para canales y resolución de zona para el módulo. |
| **F-02** | [Programación y asignación de despachos](funcionalidades/F-02-ProgramacionAsignacionDespachos.md) | Tarqui | Gestor de Despacho | Recepción, simulación, cola, asignación, secuencia, reasignación, cancelación y vista de ruta por repartidor. |
| **F-03** | [Web responsive del repartidor y evidencia de entrega](funcionalidades/F-03-AppMovilRepartidor.md) | Max Rojas | Repartidor | Ruta de la jornada, transiciones en campo, evidencia, cierre de jornada y catálogo de motivos. |
| **F-04** | [Entregas fallidas y reprogramaciones](funcionalidades/F-04-GestionEntregasFallidas.md) | Gerardo | Gestor de Despacho | Recepción de paquetes no entregados en el centro, reprogramación y cierre como devuelto a origen. |
| **F-05** | [Gestión de repartidores y vehículos](funcionalidades/F-05-GestionRepartidoresVehiculos.md) | Kevin Rhamses | Gestor de Despacho | CRUD de repartidores con baja lógica y vinculación con Seguridad, y gestión de furgonetas con capacidades de carga. |
| **F-06** | [Disponibilidad y capacidad diaria de la flota](funcionalidades/F-06-DisponibilidadCapacidadDiaria.md) | Kevin Rhamses Bohorquez (antes Luis Alfonso) | Gestor de Despacho | Apertura y cierre de jornadas, asignación diaria repartidor – furgoneta – zona, cálculo de ocupación, disponibilidad, reservas y saturación para F-02. |

Los requisitos transversales de la sección 6 no constituyen una funcionalidad aparte: son un componente común del backend que F-02, F-03 y F-04 utilizan, y cada una verifica en sus pruebas las transiciones que ejecuta.

### 3.1. Flujo entre funcionalidades

```mermaid
graph TD
    subgraph Externos [Otros módulos del Marketplace]
        MKT[Canal Marketplace]
        CHT[Canal Chatbot]
        VEN[Ventas y Postventa]
        SEG[Seguridad y Usuarios]
    end

    subgraph Despacho [Módulo de Despacho y Entrega]
        F01["F-01 Zonas y cotizador"]
        F02["F-02 Programación y asignación"]
        F03["F-03 Web del repartidor"]
        F04["F-04 Entregas fallidas"]
        F05["F-05 Repartidores y vehículos"]
        F06["F-06 Disponibilidad y capacidad"]
        RT["Requisitos transversales:<br>estados, historial, eventos y seguimiento"]
    end

    MKT -->|Cotizar envío| F01
    CHT -->|Cotizar envío| F01
    VEN -->|Solicitud de paquete sellado y cancelación| F02
    F02 -->|Resolver zona| F01
    F06 -->|Disponibilidad y capacidad remanente| F02
    F02 -->|Despacho ASIGNADO con jornada y secuencia| F03
    F05 -->|Repartidor vinculado y habilitado| F03
    F06 -->|Jornada activa| F03
    F05 -->|Datos básicos del repartidor| F04
    F03 -->|Cierre de jornada| F06
    F03 -->|FALLIDO: paquete regresa al centro| F04
    F04 -->|Recepción confirmada: solicita liberación| F06
    F04 -->|Reprogramado| F02
    F02 -->|Transiciones| RT
    F03 -->|Transiciones| RT
    F04 -->|Transiciones| RT
    RT -->|Eventos de estado| VEN
    MKT -->|Consultar seguimiento| RT
    CHT -->|Consultar seguimiento| RT
    SEG -.->|JWT, tokens de servicio y usuarios repartidor| Despacho
    F05 -->|Alta de usuario repartidor| SEG
```

### 3.2. Relaciones internas

| Origen | Destino | Qué se transfiere | Fuente |
|---|---|---|---|
| F-01 | F-02 | Zona del destino al registrar un despacho; rechazo si no hay cobertura. | F-01 RF-04, F-02 RF-05 |
| F-01 | F-06 | Zonas activas para la asignación diaria del repartidor. | F-06 RF-03 |
| F-06 | F-02 | Jornadas con repartidores habilitados y capacidad remanente en kg, m³ y paquetes. | F-06 RF-05 |
| F-02 | F-03 | Despachos `ASIGNADO` con jornada, secuencia, destinatario, dirección y teléfono. | F-02 RF-06 |
| F-05 | F-03 | Repartidor vinculado al usuario del token y su estado operativo. | F-05 RF-06, RF-07 |
| F-05 | F-04 | Datos básicos del perfil local del repartidor asociado a un intento fallido. | F-04 RF-01, RF-02 |
| F-03 | F-06 | Cierre de jornada y resolución de pendientes de jornadas anteriores. | F-03 RF-07 |
| Gestión | F-03 y F-04 | Catálogo canónico de motivos; F-03 selecciona el motivo y Gestión lo valida al cambiar a `FALLIDO`. | F-03 RF-06 y RF-10 |
| F-04 | F-06 | Recepción del paquete en el centro y solicitud durable de liberación. La reserva deja de contar solo cuando Operación confirma la liberación; hasta entonces sigue ocupando. | F-04 RF-07, F-06 sección 4.5 |
| F-04 | F-02 | Despachos reprogramados con nueva fecha programada. | F-04 RF-03 |
| F-02 | F-04 | Anulación del pedido sobre un despacho fallido. | F-02 CA-20, F-04 CA-15 |
| F-02, F-03, F-04 | Requisitos transversales | Solicitudes de transición de estado. | Sección 6 |

---

## 4. Actores y roles

| Identidad o credencial | Actor | Uso |
|---|---|---|
| `GESTOR_DESPACHO` | Gestor de Despacho (actor principal) | Toda la administración de F-01, F-02, F-04, F-05 y F-06 |
| Perfil local de repartidor vinculado al `sub` | Repartidor en campo | F-03; exige vínculo local activo, jornada habilitada y propiedad del recurso |
| Token de servicio con scopes | Ventas y Postventa, Marketplace y Chatbot | Cotización, creación, cancelación y seguimiento según el scope concedido |

Seguridad y Usuarios emite los roles humanos y los tokens de servicio. `REPARTIDOR` no forma parte de su catálogo global de roles: la cuenta del repartidor se crea sin rol y su token lleva `roles: []`. Operación utiliza el `sub` del JWT para resolver el perfil local que mantiene F-05 y autoriza según su estado, jornada y recursos asignados; no espera un claim `idRepartidor`.

El alta global la realiza una persona con rol `ADMIN_SISTEMA` mediante `POST /usuarios`, omitiendo el campo `rol`. La cuenta nace `PENDIENTE_VERIFICACION`; Seguridad envía un enlace de activación de un solo uso, válido durante 72 horas, para que el repartidor defina su contraseña y acepte los términos. Despacho conserva únicamente el `usuario_id` y nunca administra credenciales. Este flujo pertenece a la revisión local 1.1.0 de Seguridad y queda sujeto a su publicación formal.

---

## 5. Ciclo de vida del despacho

El despacho tiene siete estados: `PENDIENTE_ASIGNACION`, `ASIGNADO`, `EN_CAMINO`, `ENTREGADO`, `FALLIDO`, `DEVUELTO_A_ORIGEN` y `CANCELADO`. La definición canónica de cada estado, sus precondiciones, efectos y transiciones no permitidas se encuentra en [Diagrama de estados del despacho](arquitectura/diagrama-estados-despacho.md).

La vista funcional completa desde la solicitud de Ventas hasta la entrega, cancelación o devolución se encuentra en [Macroproceso de despacho y entrega](arquitectura/macroproceso-despacho.md).

---

## 6. Requisitos transversales

Estos requisitos aplican a todo el módulo. Se implementan como un componente común del backend y no pertenecen a una sola funcionalidad.

### RT-01. Máquina de estados común

El sistema DEBE validar toda transición contra la tabla de la sección 5 y rechazar cualquier otra.

#### RT-CA-01. Transición válida

- **DADO** un despacho en `ASIGNADO`.
- **CUANDO** F-03 solicita la transición a `EN_CAMINO`.
- **ENTONCES** el estado cambia y se registra en el historial (RT-02).

#### RT-CA-02. Transición inválida

- **DADO** un despacho en `ENTREGADO`.
- **CUANDO** cualquier funcionalidad solicita una transición no prevista.
- **ENTONCES** se responde `409 Conflict`, el estado se conserva y no se registran historial ni evento.

#### RT-CA-03. Transiciones concurrentes

- **DADO** dos solicitudes simultáneas sobre el mismo despacho (por ejemplo, una cancelación de F-02 y un inicio de traslado de F-03).
- **CUANDO** ambas se procesan.
- **ENTONCES** solo una se aplica y la otra recibe `409 Conflict`.

### RT-02. Historial del despacho

El sistema DEBE conservar un historial único de cada despacho.

#### RT-CA-04. Registro del historial

- **DADO** una transición aceptada, una reasignación o una recepción en el centro.
- **CUANDO** se persiste.
- **ENTONCES** el historial guarda estado anterior, estado nuevo, funcionalidad origen, ejecutor, origen manual o automático, marca temporal del servidor en UTC, motivo y observaciones, en la misma transacción que el cambio.

### RT-03. Eventos hacia Ventas y Postventa

El sistema DEBE comunicar de forma asíncrona cada cambio de estado a Ventas y Postventa, dueño del ciclo de vida del pedido.

#### RT-CA-05. Evento por transición

- **DADO** una transición aceptada de un despacho no simulado.
- **CUANDO** se confirma la transacción.
- **ENTONCES** se registra un evento con identificador único, pedido, código operativo interno, estado nuevo y marca temporal, y se envía sin bloquear la operación que lo originó.

#### RT-CA-06. Ventas y Postventa no disponible

- **DADO** un evento pendiente.
- **CUANDO** Ventas y Postventa no responde o responde con error.
- **ENTONCES** se reintenta con espera creciente hasta cinco veces; si todos fallan, queda como `ENVIO_FALLIDO`, visible para el Gestor con opción de reenvío manual.

#### RT-CA-07. Duplicados y simulaciones

- **DADO** un reenvío o un despacho simulado.
- **CUANDO** se procesa el evento.
- **ENTONCES** el reenvío conserva el mismo identificador para que Ventas y Postventa descarte duplicados, y los despachos simulados no emiten eventos.

| Estado nuevo | Evento | Datos propios | Efecto en el pedido de Ventas |
|---|---|---|---|
| `ASIGNADO` | `DESPACHO_ASIGNADO` | Fecha programada | Conserva `EN_PREPARACION` y registra el hito. |
| `EN_CAMINO` | `DESPACHO_EN_CAMINO` | — | Cambia a `DESPACHADO`. |
| `ENTREGADO` | `DESPACHO_ENTREGADO` | Fecha y nombre de quien recibe, si se registró | Cambia a `ENTREGADO`. |
| `FALLIDO` | `DESPACHO_FALLIDO` | Motivo y número de intento | Conserva `DESPACHADO`; todavía puede reprogramarse. |
| `PENDIENTE_ASIGNACION` (reprogramado) | `DESPACHO_REPROGRAMADO` | Nueva fecha programada | Conserva el estado comercial y actualiza la fecha estimada. |
| `DEVUELTO_A_ORIGEN` | `DESPACHO_DEVUELTO_A_ORIGEN` | Motivo del cierre | Cambia de `DESPACHADO` a `ANULADO`. |
| `CANCELADO` | `DESPACHO_CANCELADO` | — | Confirma la cancelación ya solicitada sin modificarla nuevamente. |

Estos son eventos logísticos, no estados adicionales del pedido. Ventas conserva su máquina de estados comercial y deduplica los reintentos mediante `idEvento`.

### RT-04. Seguimiento del pedido en ruta

El sistema DEBE permitir que los canales y el Gestor conozcan el avance de cada despacho a partir de sus estados. No incluye rastreo GPS.

#### RT-CA-08. Consulta de un canal

- **DADO** un despacho en `EN_CAMINO`.
- **CUANDO** un canal lo consulta por `idPedido` con un token de servicio que posee `seguimientos:leer`.
- **ENTONCES** recibe la etiqueta del estado ("En camino"), la fecha programada, el distrito de destino y los hitos con fecha, sin coordenadas, teléfono, dirección completa ni datos del repartidor.

#### RT-CA-09. Consulta inválida

- **DADO** un pedido sin despacho, o una consulta sin token de servicio.
- **CUANDO** llega al backend.
- **ENTONCES** se responde `404 Not Found` o `401 Unauthorized` respectivamente.

#### RT-CA-10. Hitos de un despacho no entregado

- **DADO** un despacho que falló y fue reprogramado.
- **CUANDO** se consulta.
- **ENTONCES** los hitos muestran "No entregado, regresando al centro" y "Entrega reprogramada para [fecha]", sin exponer el motivo ni el comentario del repartidor.

#### RT-CA-11. Seguimiento para el Gestor

- **DADO** una jornada en curso.
- **CUANDO** el Gestor abre la vista de ruta por repartidor de F-02 o el detalle de un despacho en F-02 o F-04.
- **ENTONCES** ve el estado actual de cada despacho, la hora de su último cambio y su historial completo, actualizados como máximo cada 30 segundos sin recargar la página.

---

## 7. Integración con otros módulos

Según la matriz cruzada del curso, Despacho y Entrega se integra con Marketplace, Chatbot, Ventas y Postventa, Productos y Ofertas y Seguridad y Usuarios. No se integra con Retail.

| Módulo | Dirección | Propósito | Dónde |
|---|---|---|---|
| Canal Marketplace | Entrante | Cotizar el envío y consultar el seguimiento del pedido. | F-01, RT-04 |
| Canal Chatbot | Entrante | Cotizar el envío y consultar el estado del pedido. | F-01, RT-04 |
| Ventas y Postventa | Entrante | Solicitar el despacho de un pedido pagado con paquete sellado mediante `despachos:crear`, cancelarlo mediante `despachos:cancelar` y consultar sus hitos mediante `seguimientos:leer`. | F-02, RT-04 |
| Ventas y Postventa | Saliente | Recibir en `/api/v1/integraciones/despachos/eventos` los cambios de estado enviados por `modulo-despacho` con `aud=api-ventas` y `ventas:pedidos:estado`. | RT-03 |
| Productos y Ofertas | Saliente | Proveer el perfil físico y estado del SKU para cotizar y recibir un pedido listo para entrega. El catálogo y stock permanecen en G6. | F-01, F-02 |
| Seguridad y Usuarios | Bidireccional | Emitir JWT y tokens de servicio; crear los usuarios de los repartidores. | Todas, F-05 |

Ventas se autentica ante Despacho como `sub=modulo-ventas`, `tipo=servicio` y `aud=api-despacho`. En la solicitud de creación envía destinatario, destino y líneas con `sku` y `cantidad`; no envía peso, volumen ni `cantidadPaquetes`. Despacho obtiene los datos físicos desde Productos y registra internamente un paquete lógico por pedido.

Actualización G2–G6 del 04/11/2026: H-G2-01/02/03 están homologados desde el 02/11 y D-G2-01/02 están cerrados semánticamente desde el 03–04/11. G6 proyecta el estado efectivo; F-01 aplica elegibilidad comercial y F-02 no rechaza solo por `INACTIVO`/`BORRADOR` un pedido pagado/preparado con perfil válido. El rechazo del SKU padre, afectados, orden y precedencia están acordados; el proveedor está fusionado y la sincronización normativa de su OpenAPI sigue pendiente. Definiciones y fuentes en [contrato externo §§5.2 y 11.1](./integraciones/api-contract.md#111-homologación-física-g2g6-y-precisiones-de-seguimiento); implementación/verificación G2, grant G7 y E2E se acreditan independientemente [cite: 1].

---

## 8. Acuerdos transversales

### 8.1. Seguridad

- El módulo no emite credenciales. Toda petición protegida incluye `Authorization: Bearer <token>` emitido por Seguridad y Usuarios.
- El backend valida rol y propiedad de los datos; un repartidor solo accede a sus despachos.
- Las evidencias se guardan en un bucket privado; la base de datos guarda la referencia y el acceso es por URL firmada de corta vigencia.

### 8.2. Convenciones de API

- JSON en `camelCase`, enumeraciones en `UPPER_SNAKE_CASE` e instantes ISO 8601 en UTC. Las fechas civiles se expresan como `YYYY-MM-DD`; el contrato de cada operación fija su día operativo.
- Estructura común de errores definida en `integraciones/api-contract.md`.
- Listados paginados; operaciones de cambio de estado idempotentes y protegidas con bloqueo optimista.
- `Idempotency-Key` es obligatorio como UUID v4 de hasta 128 caracteres en la creación y cancelación solicitadas por Ventas.
- Los eventos hacia Ventas y Postventa se envían por webhook HTTPS mediante una bandeja de salida con reintentos y conservan el mismo `idEvento`.
- Las proyecciones y liberaciones internas usan HTTP en el estado actual. RabbitMQ está integrado y deshabilitado por configuración; el sobre interno emplea `eventId` como identidad de reentrega. La confirmación del broker no equivale a la liberación efectiva de la reserva [cite: 3].

### 8.3. Despliegue

- Backend en Render, frontend en Vercel y base de datos en Supabase. La integración sobre `main` dispara construcción y pruebas automáticas.
- RabbitMQ se aprovisiona en local mediante Compose y su uso por las aplicaciones es opcional. Su activación en el entorno compartido requiere broker disponible, migración V8 de Operación aplicada y política definida para colas, DLQ y credenciales [cite: 3].

---

## 9. Stack tecnológico

| Capa | Tecnología |
|---|---|
| Backend | Java 21, Spring Boot 4.1.3, Maven, Spring Web MVC, acceso JDBC y Spring Data JPA con Hibernate, Spring Security con JWT, Bean Validation, Lombok |
| Frontend | React 19 con Vite y Mantine; dependencias en `arquitectura/stack-frontend.md` |
| Mensajería interna | RabbitMQ integrado y pendiente de activación; detalles en `integraciones/api-contract.md` §3.6 |
| Base de datos | Dos persistencias lógicas PostgreSQL separadas; Gestión requiere PostGIS. Supabase como proveedor previsto; esquema y comprobaciones en el [modelo de datos](./arquitectura/modelo-datos.md#14-línea-base-física-y-alcance-de-la-comprobación) |
| Evidencias | Almacenamiento de objetos privado con URL firmadas; compresión en cliente y eliminación de EXIF |
| Pruebas | JUnit 5, Mockito, Spring Boot Test y Testcontainers |
| Documentación de API | OpenAPI y Swagger UI por servicio, deshabilitados por defecto con `DOCUMENTACION_HABILITADA=false`; clasificación y contraste en [contrato externo §§3.7–3.8](./integraciones/api-contract.md#37-catálogo-documental-para-swaggeropenapi) |
| Diseño | Figma |

---

## 10. Acuerdos pendientes

### 10.1. Con otros módulos

| Módulo | Acuerdo |
|---|---|
| Seguridad y Usuarios | Publicar formalmente la revisión que establece el alta por `ADMIN_SISTEMA` y `roles: []`; registrar y conceder los scopes de `api-despacho`, incluido `despachos:cancelar` para `modulo-ventas` si aún está pendiente; verificar `ventas:pedidos:estado` para `modulo-despacho` con `aud=api-ventas`; definir cómo se solicita el alta o baja global, cómo se comunica el `usuario_id` a Despacho y publicar el contrato RabbitMQ de eventos de usuario. |
| Canal Marketplace y Canal Chatbot | Obtener tokens de servicio con `cotizaciones:calcular` y `seguimientos:leer`. |
| Productos y Ofertas | Sincronizar el OpenAPI con D-G2-01/02 ya cerrados semánticamente y fijar su revisión. H-G2-01/02/03 permanecen cerrados; proveedor fusionado, consumidor G2, grant y E2E con seguimiento propio. |

No quedan decisiones funcionales pendientes con Ventas y Postventa. El acuerdo confirmó el paquete lógico interno con `cantidadPaquetes=1`, la creación y cancelación, el mapeo de eventos, la ruta y autorización del webhook y la convención de idempotencia; quedan únicamente configuración por ambiente y pruebas de contrato.

### 10.2. Dentro del equipo

- El componente común de la sección 6 ya está implementado. Mantener su regresión de estados, historial, outbox y seguimiento; comprobar aceptación integrada sin volver a planearlo como componente inexistente.
- Mantener `integraciones/api-contract.md` sincronizado con las funcionalidades, el modelo de datos y los acuerdos de integración.
- Mantener sincronizados el contrato, el modelo de datos y las proyecciones entre los dos microservicios.
- Revisión documental del 06/12/2026: C4 y catálogo físico contrastados con backend `859c5c3`, Gestión V1–V13 y Operación V1–V8. La clasificación de API por servicio, funcionalidad y ámbito queda documentada; falta corroborarla con un OpenAPI generado. La sincronización con IcePanel/Lucidchart y el estado físico desplegado requieren sus referencias y comprobaciones propias; el [README](./README.md#revisión-documental-de-arquitectura-e-integraciones) enlaza el detalle.
- Actualizar el skill `.agent/skills/despacho-context`, el `README.md` y las historias de usuario afectadas.
- Antes de activar RabbitMQ: cerrar la distinción entre publicación aceptada y liberación efectiva, hacer atómica la deduplicación con el efecto de dominio, detectar mensajes no enrutables y definir reintentos, DLQ y conciliación del retorno a HTTP [cite: 3].
- Conservar RabbitMQ como alternativa para proyecciones y liberaciones diferidas de las funcionalidades existentes; HTTP recuperable sigue siendo suficiente como línea base. La [evaluación arquitectónica](./arquitectura/c4-contenedores.md#43-evaluación-del-uso-actual-de-rabbitmq) justifica ese alcance sin crear funcionalidades adicionales.

---

## 11. Fuera del alcance del módulo

- **Preparación y sellado de paquetes:** ocurren en el centro de despacho antes de la solicitud.
- **Pagos, facturación, reembolsos, cambios, devoluciones comerciales y reclamos:** pertenecen a Ventas y Postventa.
- **Stock, inventario y catálogo de productos:** pertenecen a Productos y Ofertas.
- **Gestión de identidad y credenciales:** pertenece a Seguridad y Usuarios.
- **Notificación al cliente final:** corresponde a los canales y a Ventas y Postventa a partir de los eventos.
- **Ruteo optimizado y navegación:** el orden lo define el Gestor y la navegación usa aplicaciones externas.
- **Rastreo GPS en tiempo real:** el seguimiento se basa en los cambios de estado.
- **Operación sin conexión:** la web del repartidor requiere red activa.
- **Mantenimiento, seguros y costos de la flota:** se gestionan fuera del sistema.

[cite: 1] [Contrato externo: homologación física y precisiones](./integraciones/api-contract.md#111-homologación-física-g2g6-y-precisiones-de-seguimiento), con aceptación H del 02/11, cierre semántico D del 03–04/11/2026, merge G6 #162 y revisión normativa inspeccionada.

[cite: 3] [Contrato externo §3.6: mensajería interna](./integraciones/api-contract.md#36-mensajería-interna-con-rabbitmq) y [C4 de contenedores §4.2](./arquitectura/c4-contenedores.md#42-transporte-interno-rabbitmq). El código integrado no acredita la activación del broker.
