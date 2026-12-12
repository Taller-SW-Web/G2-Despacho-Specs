# Módulo de Despacho y Entrega a Domicilio

Este repositorio reúne las especificaciones, contratos y evidencias de Despacho. El módulo organiza pedidos para reparto, asigna capacidad, registra entregas e incidencias y ofrece seguimiento a los canales autorizados. Gestión de Despachos y Operación de Reparto y Flota se comunican mediante APIs y conservan sus propias bases.

El módulo está en implementación y pruebas de integración. El [índice funcional](./funcionalidades/funcionalidad.md) distingue el avance por especificación, las comprobaciones locales y la aceptación pendiente.

F-02: [revisión y verificación local del 09/12/2026](./especificaciones/ES-F02-08-RegistrarTrazabilidadOperaciones/evidencia/cierre-20261209.md), con trazabilidad de las nueve specs, detalle administrativo y continuidad estricta del orden operativo. El cierre externo y la aceptación del consumidor se distinguen del resultado backend.

RabbitMQ está integrado en el backend de referencia `859c5c3`, con documentación de la línea frontend `1bc5458`, y está deshabilitado por defecto. Es un transporte opcional para proyecciones del despacho y liberaciones de capacidad entre Gestión y Operación; HTTP sigue siendo la línea base documentada. Su [justificación arquitectónica](./arquitectura/c4-contenedores.md#43-evaluación-del-uso-actual-de-rabbitmq) explica el beneficio y costo frente a HTTP recuperable. La activación, la verificación del broker y las garantías pendientes se describen en el [contrato externo §3.6](./integraciones/api-contract.md#36-mensajería-interna-con-rabbitmq).

## Backend desplegado: pruebas de integración

El origen publicado del Gateway para coordinar pruebas es [taller-api-gateway.onrender.com](https://taller-api-gateway.onrender.com). Los módulos consumidores usan un token técnico de G7 con audiencia `api-despacho` y los permisos de la operación. Consultar [autenticación, endpoints y ejemplos](./integraciones/api-contract.md) antes de probar; las primeras solicitudes pueden demorar si los servicios estaban en reposo.

Para pruebas locales, seguir las instrucciones de los repositorios de implementación. Seguridad temporal, catálogos simulados y bases de prueba permiten verificar flujos de Despacho por separado. La aceptación conjunta y los resultados de cada entorno se registran en la evidencia correspondiente.

## Mapa de documentación

| Documento | Contenido |
|---|---|
| [Visión general](./overview.md) e [índice funcional](./funcionalidades/funcionalidad.md) | Alcance, responsables, estados y acceso a las especificaciones. |
| [Especificaciones atómicas](./especificaciones/) e [historias de usuario](./historias-usuario/) | Requisitos, planes, tareas y evidencia de cada caso. |
| [Adelantar despacho a hoy — ES-F02-09](./especificaciones/ES-F02-09-AdelantarDespachoHoy/spec.md) | Excepción auditada a la fecha futura, sin asignación automática ni eventos de progreso. |
| [Contrato externo](./integraciones/api-contract.md) | Integraciones con Marketplace, Chatbot, Productos, Ventas y Seguridad; incluye cotización, seguimiento por pedido y la mensajería interna con RabbitMQ (§3.6), integrada y pendiente de activación. |
| [API de Gestión](./integraciones/api-contract-gestion-despachos.md) | Distritos, geometrías y mapas administrativos (ES-F01-09 a ES-F01-16), zonas, tarifas, programación, incidencias y operaciones internas de Gestión. |
| [API de Operación](./integraciones/api-contract-operacion-reparto.md) | Reparto, flota, jornadas, evidencias, capacidad y operaciones internas de Operación. |
| [Contexto](./arquitectura/c4-contexto.md), [contenedores](./arquitectura/c4-contenedores.md) y [modelo de datos](./arquitectura/modelo-datos.md) | Límites del módulo, servicios, broker interno y persistencia. |
| [Evaluación de RabbitMQ](./arquitectura/c4-contenedores.md#43-evaluación-del-uso-actual-de-rabbitmq) | Justificación de los flujos actuales, alternativas HTTP y condiciones de activación; topología canónica en el contrato externo. |
| [Clasificación OpenAPI/Scalar](./integraciones/api-contract.md#37-catálogo-documental-para-swaggeropenapi) | Grupos por consumidor y etiquetas por funcionalidad, servicio y ámbito; generación local y límites del contraste. |
| [Ejecución local de Scalar — 11/12/2026](./entregas/documentacion-scalar-2026-12-11.md) | Ramas aisladas, pruebas documentales, catálogo físico desechable, diferencias y cierres externos pendientes. |
| [API Management del Gateway](./arquitectura/api-management-gateway.md) | Propuesta del próximo hito para autenticación, permisos, límites, red privada, catálogo de rutas y monitoreo. |
| [Estados del despacho](./arquitectura/diagrama-estados-despacho.md), [macroproceso](./arquitectura/macroproceso-despacho.md) y [glosario](./arquitectura/glosario-dominio.md) | Flujo de negocio, transiciones y términos compartidos. |
| [Sistema de diseño](./disenio/SYSTEM-DESIGN.md) y [componentes React](./disenio/componentes-react.md) | Referencias de interfaz de las dos aplicaciones. |
| [Plan del Hito 4](./hitos/Plan_Hito_4_Despacho.md) y [ejecución F-02](./hitos/Plan_Hito_4_F02.md) | Coordinación y evidencia de integración por hito. |
| [Entrega v0.2.0](./entregas/v0.2.0.md) | Alcance, revisiones del corte y validaciones pendientes. |
| [Guía SDD](./plantillas/sdd/README.md), [reglas](./AGENTS.md) y [contribución](./CONTRIBUTING.md) | Plantillas y flujo de revisión y entregas. |

## Revisión documental de arquitectura e integraciones

El 06/12/2026 se actualizaron los C4, el modelo de datos y los tres contratos a partir del backend local `859c5c3`. El modelo distingue el esquema resultante de Gestión V1–V13 y Operación V1–V8 de los antecedentes y propuestas. La organización de Swagger queda especificada documentalmente; la conformidad con un OpenAPI generado y el despliegue sigue pendiente, según el [resultado del contraste](./integraciones/api-contract.md#38-resultado-y-cierre-del-contraste-con-openapi).

El 11/12/2026 se implementó localmente la clasificación OpenAPI presentada con Scalar en una rama del backend basada en `42a02ad`. Se generaron documentos públicos e internos con controladores reales y bases desechables; se verificaron 26 tablas de Gestión y 11 de Operación tras aplicar sus migraciones. El [registro de ejecución](./entregas/documentacion-scalar-2026-12-11.md) identifica el alcance, las comprobaciones y los pendientes. La conformidad integral y la publicación permanecen pendientes; el Gateway se conserva intacto.

Los Markdown incluyen criterios de correspondencia con [IcePanel: contexto](./arquitectura/c4-contexto.md#7-correspondencia-con-icepanel), [IcePanel: contenedores](./arquitectura/c4-contenedores.md#10-correspondencia-con-icepanel) y [Lucidchart](./arquitectura/modelo-datos.md#11-correspondencia-con-lucidchart-y-verificación-física). No hay enlaces ni exportaciones de esas herramientas en el repositorio; su sincronización externa no se acredita en esta revisión.

## Repositorios del módulo

| Repositorio | Propósito |
|---|---|
| [G2-Despacho-Backend](https://github.com/Taller-SW-Web/G2-Despacho-Backend) | Gateway, reglas de negocio, persistencia e integraciones. |
| [G2-Despacho-Frontend](https://github.com/Taller-SW-Web/G2-Despacho-Frontend) | Aplicación administrativa, PWA del repartidor y paquetes compartidos. |
| [G2-Despacho-Specs](https://github.com/Taller-SW-Web/G2-Despacho-Specs) | Especificaciones, contratos y evidencia. |

Specs recibe cambios por PR a `main`. Los repositorios de código integran el desarrollo en `develop` y promueven las entregas a `main` por PR.

## Equipo

| Integrante | Rol transversal o responsabilidad |
|---|---|
| Tarqui | Product Owner |
| Gerardo | Líder del equipo y Calidad |
| Rhamses | DevOps y Cloud |
| Max | Frontend y UI/UX |
| Valqui | Arquitectura y Base de Datos |
| Luis | Disponibilidad y capacidad diaria de flota |
