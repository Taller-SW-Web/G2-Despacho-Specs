# Arquitectura C4: Diagrama de Contexto

> **Revisión documental: 06/12/2026.** Contexto alineado con F-01 a F-06 y los tres contratos de `integraciones/`. Se distinguen los intercambios acordados de las verificaciones operativas pendientes (§5). La sincronización con IcePanel se describe en §7.

Este documento presenta el nivel 1 del modelo C4 del Sistema de Despacho y Entrega a Domicilio. Su objetivo es mostrar, sin detalles técnicos de implementación, quiénes utilizan el sistema, con qué sistemas externos se integra y qué información intercambia con cada uno. Los mecanismos de comunicación se alinean con `integraciones/api-contract.md`.

## 1. Diagrama de contexto

```mermaid
flowchart LR
    classDef persona fill:#0F4C5C,color:#FFFFFF,stroke:#08313B,stroke-width:2px
    classDef sistema fill:#2563EB,color:#FFFFFF,stroke:#1E3A8A,stroke-width:3px
    classDef externo fill:#F8FAFC,color:#0F172A,stroke:#64748B,stroke-width:2px

    GD["Gestor de Despacho<br/>Administra configuración, flota, jornadas, programación e incidencias"]:::persona
    REP["Repartidor<br/>Ejecuta entregas desde el celular"]:::persona

    DESP["Sistema de Despacho y Entrega<br/>Organiza, ejecuta y da seguimiento a la entrega domiciliaria"]:::sistema

    MKT["Canal Marketplace<br/>Canal de venta"]:::externo
    CHT["Canal Chatbot<br/>Canal conversacional"]:::externo
    VEN["Ventas y Postventa<br/>Dueño del pedido y del pago"]:::externo
    PRO["Productos y Ofertas<br/>Dueño del catálogo y datos físicos"]:::externo
    SEG["Seguridad y Usuarios<br/>Dueño de identidades, credenciales y roles"]:::externo

    GD -->|"Configura zonas y mapas administrativos; gestiona flota, jornadas y despachos"| DESP
    REP -->|"Consulta su ruta y registra entregas, fallos y evidencias"| DESP

    MKT -->|"Solicita cobertura, cotización y seguimiento"| DESP
    CHT -->|"Solicita cobertura, cotización y seguimiento"| DESP
    VEN -->|"Solicita creación, cancelación y seguimiento de despachos"| DESP
    DESP -->|"Notifica estados confirmados mediante webhook HTTPS"| VEN
    DESP -->|"Consulta peso y dimensiones vigentes por SKU"| PRO
    DESP -->|"Consume autenticación, tokens de servicio y claves públicas"| SEG
```

## 2. Personas y responsabilidades

| Persona | Qué entrega al sistema | Qué recibe del sistema |
|---|---|---|
| Gestor de Despacho | Decisiones de asignación, reasignación, recepción, reprogramación y cierre | Cola de despachos, capacidad disponible, estado, historial y alertas de incidencias |
| Gestor de Despacho | Datos de zonas, tarifas, repartidores, furgonetas y jornadas | Ocupación de flota, disponibilidad, conflictos y auditoría de configuración |
| Repartidor | Inicio del traslado, resultado de la entrega, fotografía, motivo de fallo y cierre de jornada | Ruta ordenada, detalle del destinatario mientras corresponde, confirmaciones y resumen diario |

Las dos filas del Gestor representan capacidades de un mismo actor con rol `GESTOR_DESPACHO`, no roles globales distintos. El repartidor se autoriza por su perfil local activo y vinculado al `sub`, sin exigir un rol global `REPARTIDOR`. Las flechas hacia un proveedor representan el consumo de su capacidad, incluidas sus respuestas; la notificación a Ventas es otra relación porque es una llamada saliente independiente.

## 3. Sistemas externos e intercambios

| Sistema externo | Información recibida por Despacho | Información enviada por Despacho | Mecanismo | Funcionalidad relacionada |
|---|---|---|---|---|
| Canal Marketplace | Destino y líneas (`sku`, `cantidad`) para cotizar; `idPedido` para seguimiento | Cobertura, costo, plazo y estado resumido sin coordenadas ni datos personales | API REST síncrona directa con `cotizaciones:calcular` o `seguimientos:leer` y `aud=api-despacho` | F-01, seguimiento transversal |
| Canal Chatbot | Destino y líneas (`sku`, `cantidad`) para cotizar; `idPedido` para seguimiento | Cobertura, costo, plazo y estado resumido sin coordenadas ni datos personales | API REST síncrona directa con `cotizaciones:calcular` o `seguimientos:leer` y `aud=api-despacho` | F-01, seguimiento transversal |
| Ventas y Postventa | Pedido pagado con paquete preparado y sellado, destinatario, destino y líneas (`sku`, `cantidad`); solicitudes de cancelación | Identificador del despacho y siete tipos de evento logístico mediante el webhook confirmado | REST síncrono con `despachos:crear`, `despachos:cancelar` o `seguimientos:leer`; webhook HTTPS hacia `/api/v1/integraciones/despachos/eventos` con `ventas:pedidos:estado` | F-02, F-04, eventos transversales |
| Productos y Ofertas | Peso en kilogramos y dimensiones en centímetros vigentes por SKU | Consulta en lote de los SKU incluidos en la cotización o el pedido | `POST /api/v1/productos/datos-fisicos/consulta` con `aud=api-productos` y `productos:fisicos:leer` | F-01, F-02 |
| Seguridad y Usuarios | JWT, tokens de servicio, JWKS e identificadores de usuario | No recibe una solicitud automática de alta desde Despacho; una persona con `ADMIN_SISTEMA` crea la cuenta y Despacho vincula localmente su `usuario_id` | OAuth 2.0 `client_credentials`, descubrimiento/JWKS y vinculación administrativa local | Todas, especialmente F-03 y F-05 |

## 4. Límites del contexto

- El sistema es dueño de los despachos, las zonas y tarifas, la operación de reparto, la flota y las evidencias.
- Ventas y Postventa conserva la propiedad del pedido, el pago, las anulaciones comerciales, los reembolsos y los reclamos.
- Productos y Ofertas conserva la propiedad del catálogo, el stock y los datos físicos de los productos.
- Seguridad y Usuarios conserva la propiedad de las identidades, credenciales y roles.
- Marketplace y Chatbot son canales consumidores; no crean directamente la entidad despacho.
- No existe integración con Retail dentro del alcance vigente.
- F-01 incluye mapas administrativos de distritos y composición de zonas, validación e importación GeoJSON. Estos mapas no resuelven cobertura por coordenadas ni implican integración con un proveedor externo de navegación [cite: 2].
- Navegación, GPS del repartidor, notificaciones al cliente y optimización automática de rutas permanecen fuera del alcance vigente.

## 5. Acuerdos externos y aspectos operativos pendientes

Están confirmados el consumo directo de Marketplace y Chatbot, la integración bidireccional con Ventas y Postventa, la consulta física a Productos y la estructura de los tokens de servicio. H-G2-01/02/03 quedaron cerrados el 02/11/2026; D-G2-01, el 03/11, y la semántica D-G2-02, el 04/11. Campo de afectados, orden y precedencia están aceptados, con implementación G6 fusionada. La sincronización normativa del OpenAPI y la verificación del consumidor G2 siguen pendientes. Las fuentes y estados se definen en [contrato externo §11.1](../integraciones/api-contract.md#111-homologación-física-g2g6-y-precisiones-de-seguimiento) [cite: 1].

Permanecen como actividades operativas:

1. Registrar o verificar en Seguridad las concesiones de scopes para cada `client_id`, incluida `despachos:cancelar` para `modulo-ventas`, `ventas:pedidos:estado` para `modulo-despacho` y `productos:fisicos:leer` para `modulo-despacho`.
2. Configurar por ambiente las URL, credenciales y secretos, sin incorporarlos al repositorio.
3. Ejecutar pruebas de contrato entre los módulos consumidores y proveedores.
4. Publicar el procedimiento administrativo definitivo para comunicar a Despacho el `usuario_id` creado por `ADMIN_SISTEMA`, así como el contrato RabbitMQ de eventos de usuario. Este pendiente de Seguridad es distinto del broker interno de Despacho: el transporte entre Gestión y Operación ya está integrado y su activación es competencia del equipo [cite: 3].

## 6. Regla de lectura

Este diagrama responde únicamente a las preguntas **quién usa el sistema** y **con qué otros sistemas se comunica**. Vercel, Render, Supabase, las aplicaciones frontend, el API Gateway, los microservicios y el broker RabbitMQ interno pertenecen al nivel de contenedores y se muestran en `c4-contenedores.md` [cite: 3].

[cite: 3] [Contrato externo §3.6](../integraciones/api-contract.md#36-mensajería-interna-con-rabbitmq) y [C4 de contenedores](./c4-contenedores.md#42-transporte-interno-rabbitmq).

[cite: 1] [Contrato externo: homologación y precisiones físicas](../integraciones/api-contract.md#111-homologación-física-g2g6-y-precisiones-de-seguimiento). Los acuerdos, su implementación, autorización y E2E tienen estados independientes.

## 7. Correspondencia con IcePanel

La representación de contexto debe contener un sistema Despacho, dos actores (Gestor y Repartidor) y cinco sistemas externos (Marketplace, Chatbot, Ventas y Postventa, Productos y Ofertas, Seguridad y Usuarios), con las responsabilidades e intercambios de §§2–4. Las relaciones con Ventas distinguen solicitudes entrantes y webhook saliente. Los mapas administrativos son una capacidad interna, no otro sistema externo.

La comunicación futura de eventos de usuario de Seguridad conserva el estado pendiente de su contrato; no se presenta como una integración RabbitMQ activa. El broker entre Gestión y Operación se representa únicamente en contenedores.

**Estado de sincronización:** el repositorio no contiene un enlace o exportación de IcePanel. Esta revisión actualiza Mermaid y su descripción; la correspondencia con el modelo externo queda pendiente de contrastar y registrar con URL, revisión y fecha. No se acredita una edición en IcePanel.

[cite: 2] [Gestión §3.1.2: geometrías y mapas administrativos](../integraciones/api-contract-gestion-despachos.md#312-geometrías-y-mapas-administrativos--14112026).
