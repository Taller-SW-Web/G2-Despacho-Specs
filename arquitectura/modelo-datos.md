# Modelo de Datos: Módulo de Despacho y Entrega a Domicilio

> **Revisión documental: 06/12/2026.** Esquema contrastado estáticamente con las migraciones de Gestión V1–V13 y Operación V1–V8 del backend local `859c5c3`. No se ejecutaron migraciones ni se consultó una base compartida. El estado desplegado y la sincronización con Lucidchart permanecen pendientes (§§1.4 y 11).

Este documento describe el modelo relacional de los dos microservicios del módulo de Despacho y Entrega, derivado de F-01 a F-06, de los requisitos transversales RT-01 a RT-04 del [overview](../overview.md), de los [tres contratos de API](../integraciones/api-contract.md) y del [C4 de contenedores](./c4-contenedores.md). Las restricciones SQL se distinguen de las validaciones de aplicación.

- **Gestión de Despachos:** F-01, F-02 y F-04; es dueño de zonas, cobertura postal, tarifas, cotizaciones exactas, despacho canónico, intentos, recepción en centro, historial y eventos.
- **Operación de Reparto y Flota:** F-03, F-05 y F-06; es dueño de repartidores, furgonetas, jornadas, reservas de capacidad, proyección móvil y evidencias.

Cada microservicio debe usar una credencial de base de datos distinta en el entorno compartido. Compose usa dos bases con una credencial común; el aislamiento por credenciales no está acreditado por esa configuración. Para el curso pueden emplearse dos esquemas aislados en un proyecto Supabase, con roles y `search_path` verificados: las migraciones actuales usan objetos `public` y no se trasladan a otros esquemas solo por cambiar el diagrama. Un servicio no consulta tablas del otro y no existen FK ni relaciones JPA entre persistencias.

---

## 1. Decisiones de diseño

| Tema | Decisión | Motivo |
|---|---|---|
| Motor | PostgreSQL; Gestión requiere PostGIS en el esquema `extensions` | El proveedor y la versión efectiva se verifican por entorno; Supabase es el proveedor compartido previsto. |
| Persistencia | Dos esquemas o bases lógicas aisladas | Evita compartir tablas y modelos JPA entre microservicios. |
| Claves primarias | UUID propios con generación en SQL o aplicación según tabla; existen PK textuales y compuestas | No todas las tablas tienen `DEFAULT gen_random_uuid()`; los catálogos y resultados durables conservan sus claves específicas. |
| Código operativo | Columna única `codigo_rastreo_interno` | Facilita la operación interna; los canales consultan por `idPedido`. |
| Enumeraciones | `TEXT`/`VARCHAR`; `CHECK` solo donde lo declara la migración | Los valores de negocio no implican automáticamente una restricción física ni un mapeo JPA. |
| Borrado | Lógico, mediante columnas de estado (`estado_registro`, `activo`) | Repartidores, furgonetas y zonas con historial no pueden eliminarse. |
| Fechas | `TIMESTAMPTZ` para instantes; `DATE` para fechas civiles | Gestión usa `America/Lima` para programación; Operación usa actualmente `America/Bogota` para el día operativo. Comparten UTC−05 en el alcance actual, pero son configuraciones diferentes. |
| Concurrencia | Columna `version` en `despachos` y comprobación de versión al escribir | Requerido por RT-01 y F-02; los adaptadores JDBC aplican el control explícitamente, sin atribuirlo a una anotación JPA. |
| Referencias entre servicios | Identificadores externos sin FK | Se validan mediante las APIs internas. |
| Datos derivados | La ocupación se calcula desde reservas de capacidad almacenadas por Operación | F-05 no consulta la tabla de despachos de Gestión. |
| Evidencias | Se guarda la ruta del objeto en el bucket privado, nunca el binario ni una URL | Las URL firmadas se emiten bajo demanda (F-03 RF-09). |
| Nomenclatura | `snake_case`; se conserva `distrito` singular heredado y la auditoría específica de cada tabla | No se agregan ficticiamente columnas comunes a tablas que no las tienen. |

### 1.1. Cantidad de paquetes

Ventas y Postventa no informa `cantidadPaquetes`. Para el alcance inicial, cada pedido genera un despacho y un único paquete lógico, por lo que Gestión registra internamente `cantidad_paquetes=1`. Las líneas recibidas (`sku`, `cantidad`) representan productos y unidades, no bultos físicos.

Gestión conserva este valor para que Operación lo utilice, junto con el peso y el volumen calculados a partir de los datos físicos de Productos, al reservar capacidad en la furgoneta. Admitir más de un bulto por pedido requerirá una ampliación explícita del contrato; no debe inferirse desde la cantidad de productos.

### 1.2. Persistencia exacta y estado comunicado del esquema

El 26/10/2026 se acordó guardar en F-01 únicamente cálculos `EXACTA` exitosos, antes de responder al canal y aunque no exista un pedido. La comunicación inicial describía `cotizaciones` creada sin escritor y cobertura postal con datos. Es un antecedente histórico: la revisión actual incorpora el escritor documentado el 05/11 y las migraciones V2/V8; no acredita filas ni despliegue. La evidencia funcional se conserva en [ES-F01-06](../especificaciones/ES-F01-06-CotizarEnvioConProductos/evidence.md) [cite: 1, 9].

`cotizaciones` conserva una instantánea histórica del cálculo, no un catálogo maestro, una caché de Productos ni una tarifa comprometida para un pedido. F-02 consulta el perfil vigente por su API y no exige una cotización previa. Las reglas públicas se definen una sola vez en el [contrato externo §§5.1 y 7.1](../integraciones/api-contract.md#51-solicitar-cotización) [cite: 2].

---

### 1.3. Geometrías administrativas — 14/11/2026

Gestión conserva `distrito.geom` (SRID 4326) como límite vigente opcional. `geometrias_distrito` mantiene una fila por distrito con versión geográfica, fuente/revisión, ejecutor, fecha, huella e importación. Su versión es independiente de `distrito.version`: importar no modifica identidad, estado ni asociaciones del CRUD.

`validaciones_geograficas` guarda propuestas revisadas, ejecutor, vencimiento y versiones observadas; no modifica límites. `importaciones_geograficas` identifica cada lote confirmado, su validación única y el nombre de archivo declarado, opcional para cargas directas por API. `historico_geometrias` conserva cada geometría sustituida y sus metadatos, incluida la referencia a su importación/archivo, incluso una geometría heredada sin procedencia. No expone operaciones de edición o borrado. La importación confirma geometría, metadatos, histórico, auditoría y resultado idempotente en una transacción mediante `comandos_configuracion`.

La composición de zonas se deriva de asociaciones distritales y postales; no escribe `zonas.geom` ni incorpora resolución por coordenadas. Contrato canónico en [Gestión §3.1.2](../integraciones/api-contract-gestion-despachos.md#312-geometrías-y-mapas-administrativos--14112026).

### 1.4. Línea base física y alcance de la comprobación

| Servicio | Migraciones inspeccionadas | Cambios que determinan el esquema resultante |
|---|---|---|
| Gestión | V1–V2 | Esquema inicial, referencias externas de despacho como texto, cotizaciones, cobertura postal, asignaciones durables, liberaciones e idempotencia |
| Gestión | V3–V7 | Reprogramaciones, unicidad de cierre final, secuencia diferible, reasignaciones y cancelaciones durables |
| Gestión | V8–V13 | Precisión de cotizaciones, versión de zona, comandos de configuración, distritos, geometrías e historial de anulación |
| Operación | V1–V4 | Perfiles, vehículos, jornadas, reservas, proyecciones, vistas de flota, evidencias y respuestas durables |
| Operación | V5–V8 | Máximo de intentos proyectado, comandos del repartidor, transferencias durables y deduplicación RabbitMQ |

Estas migraciones describen una base nueva tras aplicar la secuencia completa [cite: 9]. La presencia del archivo no acredita su aplicación en Supabase. Antes de declarar equivalencia física se contrasta el historial Flyway, catálogo de columnas, restricciones, índices, funciones, triggers, vistas y permisos del entorno. Las diferencias se resuelven con migraciones incrementales; no se recrean tablas ni se editan migraciones ya aplicadas.

**Comprobación local del 11/12/2026:** las pruebas documentales aplicaron Gestión V1–V13 y Operación V1–V8 sobre PostgreSQL/PostGIS desechables y comprobaron 26 y 11 tablas de negocio respectivamente, excluyendo `flyway_schema_history`. Exportan tablas, columnas con nulabilidad e índices a `target/openapi/*-esquema-local.json` en cada servicio. Esta evidencia añade reconstrucción ejecutada a la revisión estática; el contraste del catálogo desplegado, permisos y Lucidchart sigue pendiente. Véase el [registro local](../entregas/documentacion-scalar-2026-12-11.md).

## 2. Diagramas entidad-relación

Los diagramas incluyen las 26 tablas de Gestión y las 11 de Operación definidas por la línea base, con atributos resumidos; el catálogo de §3 detalla las columnas. Las líneas representan únicamente FK dentro de cada persistencia. Los identificadores que cruzan de un servicio a otro no son claves foráneas.

### 2.1. Gestión de Despachos

```mermaid
erDiagram
    zonas ||--o{ zonas_distritos : comprende
    distrito ||--o{ zonas_distritos : pertenece
    zonas ||--o{ zonas_codigos_postales : delimita
    distrito ||--o{ zonas_codigos_postales : identifica
    zonas ||--o{ tarifas_zona : tarifica
    zonas |o--o{ cotizaciones : cubre
    tarifas_zona |o--o{ cotizaciones : referencia
    distrito |o--o{ cotizaciones : ubica
    despachos |o--o{ cotizaciones : vinculo_opcional
    zonas |o--o{ despachos : cubre
    despachos ||--o{ intentos_entrega : registra
    motivos_fallo |o--o{ intentos_entrega : tipifica
    intentos_entrega |o--o| despachos : ultima_incidencia
    despachos ||--o{ historial_estados_despacho : historial
    despachos ||--o{ eventos_salientes : publica
    despachos ||--o{ liberaciones_capacidad : solicita
    intentos_entrega ||--o| liberaciones_capacidad : origina
    despachos ||--o{ reprogramaciones_despacho : reprograma
    intentos_entrega ||--o{ reprogramaciones_despacho : resuelve
    despachos ||--o{ asignaciones_despacho : asigna
    despachos ||--o{ reasignaciones_despacho : transfiere
    despachos ||--o{ cancelaciones_despacho : cancela
    historial_estados_despacho ||--o| reprogramaciones_despacho : respalda
    eventos_salientes |o--o| reprogramaciones_despacho : notifica
    distrito ||--o| geometrias_distrito : describe
    distrito ||--o{ historico_geometrias : conserva
    validaciones_geograficas ||--o| importaciones_geograficas : confirma
    importaciones_geograficas ||--o{ geometrias_distrito : identifica
    importaciones_geograficas ||--o{ historico_geometrias : sustituye
    zonas |o--o{ zona_conflictos_log : registra

    liberaciones_capacidad {
        uuid id PK
        uuid despacho_id FK
        uuid incidencia_id FK, UK
        text reserva_id_externa UK
        text estado
        timestamptz proximo_intento_en
    }

    despachos {
        uuid id PK
        text pedido_id UK
        text codigo_rastreo_interno UK
        numeric peso_kg
        numeric volumen_m3
        integer cantidad_paquetes
        uuid zona_id FK
        text asignacion_diaria_id_externa
        text reserva_capacidad_id_externa
        text estado
        integer version
    }
    claves_idempotencia {
        uuid id PK
        text clave
        text operacion
    }
    comandos_configuracion {
        text ejecutor_id PK
        uuid clave PK
    }
    resultados_secuencia_ruta {
        text ejecutor_id PK
        uuid clave PK
    }
    parametros_configuracion {
        varchar clave PK
    }
    auditoria_configuracion {
        uuid id PK
    }
```

### 2.2. Operación de Reparto y Flota

```mermaid
erDiagram
    repartidores ||--o{ asignaciones_diarias : trabaja
    furgonetas ||--o{ asignaciones_diarias : utiliza
    asignaciones_diarias ||--o{ reservas_capacidad : contiene
    asignaciones_diarias ||--o{ proyecciones_despacho : muestra
    reservas_capacidad |o--o| proyecciones_despacho : respalda

    furgonetas {
        uuid id PK
        varchar placa UK
        varchar estado
        numeric capacidad_max_kg
        numeric capacidad_max_m3
        smallint max_paquetes
    }
    asignaciones_diarias {
        uuid id PK
        uuid repartidor_id FK
        uuid furgoneta_id FK
        uuid zona_id_externa
        date fecha_jornada
        varchar estado
    }
    reservas_capacidad {
        uuid id PK
        uuid clave_asignacion UK
        uuid asignacion_diaria_id FK
        uuid despacho_id_externo
        numeric peso_kg
        numeric volumen_m3
        smallint cantidad_paquetes
        varchar estado
    }
    proyecciones_despacho {
        uuid despacho_id_externo PK
        uuid asignacion_diaria_id FK
        uuid reserva_capacidad_id FK
        smallint secuencia_ruta
        varchar estado
        bigint version
    }
    evidencias {
        uuid id PK
        uuid despacho_id_externo
        varchar ruta_objeto UK
        varchar estado
    }
    comandos_repartidor {
        uuid id PK
        uuid usuario_id
        uuid clave
    }
    transferencias_capacidad {
        uuid clave PK
    }
    eventos_procesados {
        uuid event_id PK
    }
    parametros_configuracion {
        varchar clave PK
    }
    auditoria_configuracion {
        uuid id PK
    }
```

Las evidencias usan `despacho_id_externo` sin FK, incluso frente a la proyección local: su asociación se valida en aplicación. La proyección puede no tener reserva y una reserva puede no tener proyección; su relación es opcional y única. Las tablas de soporte de §§3.5–3.7 también son locales; no hay tabla compartida de configuración, auditoría ni idempotencia. `resultados_secuencia_ruta`, `comandos_configuracion`, `comandos_repartidor`, `transferencias_capacidad` y `eventos_procesados` no declaran FK de negocio; no se inventan relaciones para dibujarlas.

---

## 3. Catálogo de tablas

Cada tabla indica qué microservicio y funcionalidad la escriben. Una funcionalidad del otro servicio accede mediante API o mediante una proyección, nunca con SQL directo. `NOT NULL`, `CHECK`, FK y valores por defecto describen SQL solo cuando se indican expresamente; las reglas de aplicación no se presentan como restricciones físicas.

La existencia física comunicada de `cotizaciones` y `zonas_codigos_postales`, el código de sus lectores/escritores y su funcionamiento desplegado son comprobaciones distintas. La línea base actual incluye migraciones y código; la comunicación histórica no acredita su ejecución en el entorno compartido. No se deben recrear ni vaciar tablas existentes para alinear este documento; cualquier diferencia confirmada se resuelve mediante migraciones incrementales trazables.

### 3.1. Zonas y tarifas (Gestión de Despachos; escribe F-01)

#### `zonas`

| Columna | Tipo | Restricciones | Descripción |
|---|---|---|---|
| `id` | `UUID` | PK | Identificador. |
| `nombre` | `TEXT` | NOT NULL; índice único `lower(nombre)` | Nombre de la zona ("Lima Centro"). |
| `estado` | `TEXT` | NOT NULL; sin CHECK en V1–V13 | La aplicación admite `ACTIVO`/`INACTIVO`; solo activas ofrecen cobertura. |
| `version` | `BIGINT` | NOT NULL, DEFAULT 0 (V9) | Control optimista; se expone como `versionZona`. |
| `origen_delimitacion` | `TEXT` | NULL | Origen de la delimitación. |
| `geom` | `extensions.geometry(Geometry, 4326)` | NULL | Geometría de la zona. |
| `creado_en` | `TIMESTAMPTZ` | NOT NULL, DEFAULT now() | Auditoría. |
| `actualizado_en` | `TIMESTAMPTZ` | NOT NULL, DEFAULT now() | Auditoría (actualizado por trigger). |
| `creado_por` | `UUID` | NULL | Identificador de usuario de Seguridad. |
| `actualizado_por` | `UUID` | NULL | Identificador de usuario de Seguridad. |

Índices: `idx_zonas_geom` (GiST sobre `geom`) y `uq_zonas_nombre` sobre `lower(nombre)`.

#### `distrito`

| Columna | Tipo | Restricciones | Descripción |
|---|---|---|---|
| `id` | `UUID` | PK | Identificador. |
| `nombre` | `TEXT` | NOT NULL | Nombre del distrito. |
| `provincia` | `TEXT` | NULL | Provincia. |
| `departamento` | `TEXT` | NULL | Departamento. |
| `ubigeo` | `TEXT` | UNIQUE | Código UBIGEO. |
| `geom` | `extensions.geometry(Geometry, 4326)` | NULL | Geometría del distrito. |
| `creado_en` | `TIMESTAMPTZ` | NOT NULL, DEFAULT now() | Auditoría. |
| `actualizado_en` | `TIMESTAMPTZ` | NOT NULL, DEFAULT now() | Auditoría (actualizado por trigger). |

Ampliación V11 de administración (13/11/2026): `estado TEXT NOT NULL DEFAULT 'ACTIVO'` limitado a ACTIVO/INACTIVO, `version BIGINT NOT NULL DEFAULT 0` no negativa y `catalogo_base BOOLEAN NOT NULL DEFAULT false`. Se marcan como base exclusivamente los 50 ubigeos precargados; UUID, nombres y relaciones se conservan. Índice único `uq_distrito_nombre_normalizado` sobre `lower(btrim(nombre))`; ubigeo conserva su unicidad. Las nuevas escrituras validan ámbito, prefijo y formato conforme a [Gestión §3.1.1](../integraciones/api-contract-gestion-despachos.md#311-administración-de-distritos--13112026). Identidad editable se deriva de catálogo base y existencia de asociaciones, no es una columna. Auditoría con entidad `distrito` en la misma transacción. La baja no borra relaciones ni históricos.

Índice: `idx_distrito_geom` (GiST sobre `geom`).

#### `zonas_distritos`

| Columna | Tipo | Restricciones | Descripción |
|---|---|---|---|
| `id` | `UUID` | PK | Identificador. |
| `zona_id` | `UUID` | FK → `zonas.id`, NOT NULL | Zona a la que pertenece. |
| `distrito_id` | `UUID` | FK → `distrito.id`, NOT NULL | Distrito al que pertenece. |
| `codigo_postal` | `TEXT` | NULL, si la columna histórica existe | Columna heredada; no es la fuente canónica de delimitación postal. |
| `creado_en` | `TIMESTAMPTZ` | NOT NULL, DEFAULT now() | Auditoría. |
| `actualizado_en` | `TIMESTAMPTZ` | NOT NULL, DEFAULT now() | Auditoría (actualizado por trigger). |
| | | UNIQUE (`zona_id`, `distrito_id`) | Evita duplicar la misma asociación. |

Índice: `idx_zonas_distritos_distrito` sobre (`distrito_id`).

El nombre documental canónico es `zonas_distritos`. Las menciones previas a `zona_distritos` deben contrastarse con el esquema del entorno antes de modificar consultas. Esta relación representa cobertura por distrito; la cobertura postal se lee y escribe exclusivamente en la tabla siguiente. No se mantienen dos fuentes activas del código postal.

#### `zonas_codigos_postales`

| Columna | Tipo | Restricciones comunicadas | Descripción |
|---|---|---|---|
| `id` | `UUID` | PK, DEFAULT `gen_random_uuid()` | Identificador local. |
| `zona_id` | `UUID` | NOT NULL, FK → `zonas.id`, ON DELETE CASCADE | Zona a la que pertenece el código postal. |
| `distrito_id` | `UUID` | NOT NULL, FK → `distrito.id` | Distrito del código postal. |
| `codigo_postal` | `TEXT` | NOT NULL | Código opaco; conserva sus ceros iniciales. |
| `creado_en` | `TIMESTAMPTZ` | NOT NULL, DEFAULT now() | Creación. |
| `actualizado_en` | `TIMESTAMPTZ` | NOT NULL, DEFAULT now() | Actualización por trigger. |

Restricción `uq_zcp`: UNIQUE (`zona_id`, `distrito_id`, `codigo_postal`). Índices comunicados: `idx_zcp_zona` (`zona_id`) e `idx_zcp_cp` (`codigo_postal`). Trigger `trg_zcp_actualizado_en`, con `public.set_actualizado_en()`.

La unicidad de la terna no impide por sí sola que un distrito o código postal solape zonas activas. La administración de F-01 comprueba esa regla también al activar o editar zonas. Los lectores comparten la resolución y precedencia del [contrato de Gestión §§3.1 y 3.1.1](../integraciones/api-contract-gestion-despachos.md#31-zonas-y-tarifas). La baja de un distrito conserva sus asociaciones y no libera la exclusividad entre zonas activas; las asociaciones postales solo ofrecen cobertura si su distrito está activo. La [evidencia de ES-F01-12](../especificaciones/ES-F01-12-ActivarDesactivarDistrito/evidence.md) registra la verificación local de los lectores, sin acreditar proveedores publicados [cite: 1, 2].

#### `zona_conflictos_log`

| Columna | Tipo | Restricciones | Descripción |
|---|---|---|---|
| `id` | `UUID` | PK | Identificador. |
| `nombre_intentado` | `TEXT` | NULL | Nombre intentado. |
| `zona_conflicto_id` | `UUID` | FK → `zonas.id` | Zona en conflicto. |
| `motivo` | `TEXT` | NULL | Motivo del conflicto. |
| `detalle` | `TEXT` | NULL | Detalle. |
| `intentado_en` | `TIMESTAMPTZ` | NOT NULL, DEFAULT now() | Momento del intento. |
| `intentado_por` | `UUID` | NULL | Usuario que lo intentó. |
| `creado_en` | `TIMESTAMPTZ` | NOT NULL, DEFAULT now() | Auditoría. |
| `actualizado_en` | `TIMESTAMPTZ` | NOT NULL, DEFAULT now() | Auditoría (actualizado por trigger). |

Índice: `idx_zona_conflictos_log_zona` (`zona_conflicto_id`).

#### `tarifas_zona`

| Columna | Tipo | Restricciones | Descripción |
|---|---|---|---|
| `id` | `UUID` | PK | Identificador. |
| `zona_id` | `UUID` | FK → `zonas.id`, NOT NULL | Zona tarificada. |
| `tarifa_base` | `NUMERIC(12,2)` | NOT NULL, sin CHECK SQL | La aplicación exige una tarifa no negativa. |
| `peso_base_kg` | `NUMERIC(10,2)` | NULL, sin CHECK SQL | Peso incluido validado por aplicación. |
| `recargo_kg_adicional` | `NUMERIC(12,2)` | NULL, sin CHECK SQL | Recargo validado por aplicación. |
| `factor_volumetrico` | `NUMERIC(10,2)` | NULL, sin CHECK SQL | Factor volumétrico (kg/m³) para cálculo. |
| `moneda` | `TEXT` | NULL | Moneda (ej. `PEN`, `USD`). |
| `plazo_min_dias` | `INTEGER` | NULL | Plazo mínimo en días hábiles. |
| `plazo_max_dias` | `INTEGER` | NULL | Plazo máximo en días hábiles. |
| `activa` | `BOOLEAN` | NOT NULL, DEFAULT true | Tarifa vigente. |
| `creado_en` | `TIMESTAMPTZ` | NOT NULL, DEFAULT now() | Auditoría. |
| `creado_por` | `UUID` | NULL | Usuario que creó la tarifa. |
| `actualizado_en` | `TIMESTAMPTZ` | NOT NULL, DEFAULT now() | Auditoría (actualizado por trigger). |

Índices: `idx_tarifas_zona_zona` sobre (`zona_id`) y `uq_tarifas_zona_activa`, único por zona cuando `activa=true` desde V2.

#### `cotizaciones`

Escribe F-01 al completar un cálculo exacto exitoso. El catálogo refleja V2 y la ampliación V8; las validaciones del escritor no deben confundirse con restricciones SQL ausentes [cite: 1, 9].

Implementación del 05/11/2026: V8 de Gestión amplía `peso_kg`, `peso_volumetrico_kg` y `peso_cobrable_kg` a `NUMERIC` sin escala fija para conservar las medidas exactas. `volumen_m3` conserva tres decimales y recibe el volumen total elevado; `total` recibe el costo elevado al siguiente múltiplo de `0.50 PEN`. `recargo_total = total − tarifa_base`, incluyendo el ajuste final. `detalle` diferencia `recargoPorPeso`, `costoExacto`, `ajusteRedondeo`, `totalesExactos`, líneas/perfiles, tarifa capturada, consumidor y resultado. El componente volumétrico es `volumenExacto × factor`; el cobrable es la suma con peso físico. No hay redondeos intermedios. El escritor confirma antes de responder, con nulos de pedido/despacho/vencimiento y estado inicial `vigente`.

V9 añade `zonas.version BIGINT NOT NULL DEFAULT 0` para control optimista. V10 crea `comandos_configuracion`, con clave primaria `(ejecutor_id TEXT, clave UUID)`, `operacion`, `huella`, `respuesta JSONB` y `creado_en TIMESTAMPTZ`. Reconoce reintentos de configuración y se confirma atómicamente con negocio y auditoría; no deduplica cotizaciones. Las migraciones se verifican exclusivamente con bases desechables antes de preparar un despliegue.

| Columna | Tipo | Restricciones comunicadas | Uso previsto en F-01 |
|---|---|---|---|
| `id` | `UUID` | PK, DEFAULT `gen_random_uuid()` | Identificador interno; no agrega un campo obligatorio al contrato público. |
| `zona_id` | `UUID` | NULL, FK → `zonas.id` | El escritor exacto informa la zona resuelta. |
| `tarifa_zona_id` | `UUID` | NULL, FK → `tarifas_zona.id` | Identidad de la tarifa aplicada, además de su copia histórica. |
| `distrito_id` | `UUID` | NULL, FK → `distrito.id` | Distrito resuelto localmente. |
| `direccion`, `distrito`, `codigo_postal` | `TEXT` | NULL | Destino utilizado en el cálculo. |
| `latitud`, `longitud` | `NUMERIC(9,6)` | NULL | Coordenadas cuando correspondan; no determinan cobertura por geometría. |
| `peso_kg` | `NUMERIC` | NULL; sin escala fija desde V8 | Peso físico total calculado desde los SKU y cantidades. |
| `volumen_m3` | `NUMERIC(10,3)` | NULL | Volumen total calculado. |
| `cantidad_paquetes` | `INTEGER` | NULL | Un paquete lógico en el alcance inicial. |
| `tarifa_base` | `NUMERIC(12,2)` | NOT NULL | Copia de la tarifa base aplicada. |
| `peso_base_kg` | `NUMERIC(10,2)` | NULL | Peso incluido de esa tarifa. |
| `recargo_kg_adicional` | `NUMERIC(12,2)` | NULL | Recargo aplicado por kg adicional. |
| `factor_volumetrico` | `NUMERIC(10,2)` | NULL | Factor aplicado en la fórmula vigente de F-01. |
| `peso_volumetrico_kg`, `peso_cobrable_kg` | `NUMERIC` | NULL; sin escala fija desde V8 | Volumen exacto por factor y suma con peso físico, respectivamente; sin redondeo intermedio. |
| `recargo_total` | `NUMERIC(12,2)` | NOT NULL, DEFAULT 0 | Recargo calculado. |
| `total` | `NUMERIC(12,2)` | NOT NULL | Costo logístico devuelto; puede ser cero si resulta de una tarifa válida, no como sustituto de un error. |
| `moneda` | `TEXT` | NULL | Moneda de la tarifa aplicada. |
| `plazo_min_dias`, `plazo_max_dias` | `INTEGER` | NULL | Copia de los plazos de la tarifa. |
| `estado` | `TEXT` | NOT NULL, DEFAULT `'vigente'` | Valor físico del DDL existente, en minúsculas. |
| `vence_en` | `TIMESTAMPTZ` | NULL | Nulo mientras no exista política de vencimiento aprobada. |
| `es_simulado` | `BOOLEAN` | NOT NULL, DEFAULT false | Cotización del flujo normal: `false`. |
| `pedido_id` | `UUID` | NULL, sin FK | Nulo al cotizar; no convertir el `idPedido` opaco de Ventas a UUID. |
| `despacho_id` | `UUID` | NULL, FK → `despachos.id` | Nulo al cotizar; F-01 no crea despachos. |
| `detalle` | `JSONB` | NULL en DDL | El escritor conserva líneas/cantidades, perfil físico usado con `actualizadoEn`, desglose, precisión de cálculo y fecha estimada respondida, para contrastar el resultado histórico. |
| `creado_en`, `actualizado_en` | `TIMESTAMPTZ` | NOT NULL, DEFAULT now() | Instantes UTC; el escritor captura `creado_en` coherente con `cotizadoEn` de la respuesta. |
| `creado_por`, `actualizado_por` | `UUID` | NULL | Para actores humanos si aplican; el `sub` técnico no se fuerza a UUID y puede registrarse en `detalle`. |

Índices comunicados: `idx_cotizaciones_zona`, `idx_cotizaciones_tarifa`, `idx_cotizaciones_despacho`, `idx_cotizaciones_pedido` y `idx_cotizaciones_estado` (`estado`, `vence_en`). Trigger `trg_cotizaciones_actualizado_en`, con `public.set_actualizado_en()`.

Reglas del escritor y conservación histórica:

- Insertar la instantánea completa después de validar y calcular, y confirmar la transacción antes de responder con costo. No mantener una transacción de escritura abierta durante la llamada HTTP a G6. Respuesta y fila se construyen desde el mismo cálculo y la misma tarifa capturada; una sustitución posterior no altera el histórico.
- Solo las cotizaciones exactas exitosas generan fila: cobertura sin productos, destino sin cobertura, zona sin tarifa y todos los rechazos dejan la tabla sin nuevas cotizaciones. Un fallo de escritura revierte la inserción y se traduce conforme al contrato externo.
- Una repetición de la solicitud puede generar otra instantánea. No hay unicidad por contenido ni garantía de reutilización del precio anterior; no se crea un pedido, cobro o despacho.
- Usar aritmética decimal sin redondear antes de calcular. La decisión del 05/11 y V8 concretan las escalas y términos derivados descritos arriba; `detalle` conserva exactos y ajuste final. La creación de columnas no cambia la fórmula funcional.
- Mantener `pedido_id` y `despacho_id` nulos. La futura vinculación con un pedido textual requerirá una decisión de contrato y, si procede, migración incremental del campo UUID; no bloquea el registro inicial sin pedido.
- El comentario del DDL menciona `aceptada`, `vencida` y `cancelada`, pero no define transiciones ni aporta un CHECK. Este alcance solo usa el valor físico inicial `vigente`; no habilita comandos de ciclo de vida ni una fecha de expiración inventada.


### 3.2. Flota y capacidad (Operación de Reparto y Flota; escriben F-05 y F-06)

#### `repartidores`

| Columna | Tipo | Restricciones | Descripción |
|---|---|---|---|
| `id` | `UUID` | PK | Identificador (`idRepartidor`). |
| `nombres`, `apellidos` | `VARCHAR(80)` | NOT NULL | Datos personales. |
| `dni` | `VARCHAR(12)` | NOT NULL, UNIQUE | Documento de identidad (F-05 CA-02). |
| `telefono` | `VARCHAR(20)` | NOT NULL | Contacto. |
| `correo` | `VARCHAR(120)` | NOT NULL, UNIQUE | Identifica al repartidor y permite coordinar administrativamente su cuenta global. |
| `numero_brevete` | `VARCHAR(20)` | NOT NULL | Licencia de conducir. |
| `turno_habitual` | `VARCHAR(10)` | NOT NULL, CHECK (`MANANA`, `TARDE`, `COMPLETO`) | Turno de referencia. |
| `estado_registro` | `VARCHAR(10)` | NOT NULL, CHECK (`ACTIVO`, `INACTIVO`) | Baja lógica. |
| `id_usuario_seguridad` | `UUID` | NULL, UNIQUE | Usuario propiedad de Seguridad y Usuarios. |
| `estado_vinculacion` | `VARCHAR(15)` | NOT NULL, CHECK (`PENDIENTE`, `VINCULADO`) | Solo `VINCULADO` permite abrir una jornada. No replica el estado global de la cuenta. |
| `vinculado_en` | `TIMESTAMPTZ` | NULL | Momento en que se asoció el `usuario_id` de Seguridad. |
| Auditoría | — | NOT NULL | `creado_en`, `actualizado_en`, `creado_por`, `actualizado_por`. |

Flujo acordado:

1. Operación crea el perfil local del repartidor con `estado_vinculacion=PENDIENTE` y sin credenciales.
2. Una persona con rol `ADMIN_SISTEMA` crea la cuenta en Seguridad mediante su procedimiento administrativo, omitiendo un rol global de repartidor. La activación de credenciales pertenece por completo a Seguridad.
3. El canal administrativo acordado comunica a Despacho el `usuario_id` creado.
4. Operación guarda el valor en `id_usuario_seguridad`, registra `vinculado_en` y cambia el vínculo local a `VINCULADO`.
5. Cuando llega un JWT humano, el claim `sub` se resuelve contra `id_usuario_seguridad`; el estado local, la jornada y la propiedad de los recursos determinan la autorización.

Despacho no solicita automáticamente la creación de la cuenta, no utiliza un scope para crear repartidores y nunca almacena ni recibe la contraseña. El estado de activación, bloqueo o desactivación global pertenece a Seguridad y no se replica en `estado_vinculacion`; cuando se publique el contrato RabbitMQ, sus eventos permitirán reaccionar a esos cambios sin convertirlos en estados locales de vinculación.

La baja local mediante `estado_registro=INACTIVO` impide jornadas y asignaciones. Bloquear el acceso de la cuenta es una operación distinta que pertenece a Seguridad.

#### `furgonetas`

| Columna | Tipo | Restricciones | Descripción |
|---|---|---|---|
| `id` | `UUID` | PK | Identificador. |
| `placa` | `VARCHAR(10)` | NOT NULL, UNIQUE | Placa (F-05 CA-06). |
| `estado` | `VARCHAR(20)` | NOT NULL, CHECK (`DISPONIBLE`, `EN_MANTENIMIENTO`, `INACTIVA`) | `INACTIVA` es la baja lógica. |
| `capacidad_max_kg` | `NUMERIC(10,3)` | NOT NULL, CHECK (> 0) | Límite de peso. |
| `capacidad_max_m3` | `NUMERIC(10,4)` | NOT NULL, CHECK (> 0) | Límite de volumen. |
| `max_paquetes` | `SMALLINT` | NOT NULL, CHECK (> 0) | Máximo de paquetes en poder del repartidor. |
| Auditoría | — | NOT NULL | Igual que `repartidores`. |

#### `asignaciones_diarias`

Representa la jornada de un repartidor: con qué furgoneta y en qué zona trabaja ese día. Reemplaza a la tabla `turnos_operador` de la versión anterior.

| Columna | Tipo | Restricciones | Descripción |
|---|---|---|---|
| `id` | `UUID` | PK | Identificador de la jornada. |
| `repartidor_id` | `UUID` | FK → `repartidores`, NOT NULL | Repartidor. |
| `furgoneta_id` | `UUID` | FK → `furgonetas`, NOT NULL | Furgoneta. |
| `zona_id_externa` | `UUID` | NOT NULL, sin FK | Zona propiedad de Gestión de Despachos. |
| `fecha_jornada` | `DATE` | NOT NULL | Día de la jornada. |
| `capacidad_max_kg`, `capacidad_max_m3`, `max_paquetes` | Igual que `furgonetas` | NOT NULL | Copia de los límites al abrir la jornada. |
| `estado` | `VARCHAR(10)` | NOT NULL, CHECK (`ACTIVA`, `CERRADA`) | Una jornada cerrada deja al repartidor `FUERA_DE_TURNO`. |
| `abierta_en`, `abierta_por` | — | NOT NULL | Apertura por `GESTOR_DESPACHO`. |
| `cerrada_en` | `TIMESTAMPTZ` | NULL | Momento del cierre. |
| `tipo_cierre` | `VARCHAR(25)` | NULL, CHECK (`REPARTIDOR`, `CORTE_AUTOMATICO`, `GESTOR_DESPACHO`, `MANTENIMIENTO`) | Quién o qué cerró la jornada. |

V1 crea índices únicos parciales por recurso y fecha. V4 añade `uq_f06_repartidor_activo` y `uq_f06_furgoneta_activa`: como máximo una jornada `ACTIVA` por repartidor y por furgoneta, incluso entre fechas diferentes. `ck_jornada_cierre` exige cierre nulo para `ACTIVA` y no nulo para `CERRADA`. Las capacidades son positivas y conservan la instantánea de apertura.

### 3.3. Despachos (Gestión de Despachos; escribe F-02 y transiciona RT-01)

#### `despachos`

| Columna | Tipo | Restricciones | Descripción |
|---|---|---|---|
| `id` | `UUID` | PK | Identificador (`idDespacho`). |
| `pedido_id` | `TEXT` | NOT NULL; índice único desde V2 | Identificador opaco de Ventas; no se convierte a UUID. |
| `zona_id` | `UUID` | FK → `zonas.id` | Zona resuelta. |
| `codigo_rastreo_interno` | `TEXT` | UNIQUE | Referencia operativa. |
| `codigo_operativo` | `TEXT` | NULL en DDL; índice único V2 | Código de operación; V2 completa registros previos. |
| `es_simulado` | `BOOLEAN` | NOT NULL, DEFAULT false | Despacho de prueba; no emite eventos. |
| `estado` | `TEXT` | NOT NULL; sin CHECK en las migraciones inspeccionadas | La aplicación valida los estados y transiciones de §4. |
| `destinatario_nombre` | `TEXT` | NULL | Nombre del destinatario. |
| `destinatario_telefono` | `TEXT` | NULL | Teléfono de contacto. |
| `direccion` | `TEXT` | NULL | Dirección de entrega. |
| `referencia` | `TEXT` | NULL | Referencia de la dirección. |
| `distrito` | `TEXT` | NULL | Distrito. |
| `provincia`, `departamento` | `TEXT` | NULL; V2 | Componentes administrativos del destino. |
| `observacion_asignacion` | `TEXT` | NULL; V2 | Observación de la asignación. |
| `codigo_postal` | `TEXT` | NULL | Código postal. |
| `latitud` | `NUMERIC(9,6)` | NULL | Coordenada latitud. |
| `longitud` | `NUMERIC(9,6)` | NULL | Coordenada longitud. |
| `peso_kg`, `volumen_m3` | `NUMERIC` | NULL; sin escala ni CHECK desde V2 | La aplicación exige carga positiva; no se restringe aquí a centésimos o milésimos. |
| `cantidad_paquetes` | `INTEGER` | NULL; sin CHECK en DDL | La aplicación registra un paquete lógico en el alcance inicial. |
| `fecha_comprometida` | `DATE` | NULL | Fecha comprometida (si se conserva como referencia). |
| `fecha_programada` | `DATE` | NULL | Fecha inicial calculada por Despacho o nueva fecha civil aceptada por F-04; no es un instante UTC. |
| `en_cola_desde` | `TIMESTAMPTZ` | NULL | Última entrada a `PENDIENTE_ASIGNACION`. |
| `repartidor_id_externo` | `TEXT` | NULL, sin FK | Repartidor de Operación. |
| `asignacion_diaria_id_externa` | `TEXT` | NULL, sin FK | Jornada de Operación. |
| `reserva_capacidad_id_externa` | `TEXT` | NULL, sin FK | Reserva de Operación. |
| `secuencia_ruta` | `INTEGER` | NULL; sin CHECK en DDL | Posición validada por aplicación; unicidad por jornada diferible en V5. |
| `numero_intentos` | `INTEGER` | NOT NULL, DEFAULT 0 | Contador de intentos. |
| `ultima_incidencia_id` | `UUID` | NULL; FK compuesta `(ultima_incidencia_id,id)` → `intentos_entrega(id,despacho_id)`, diferible | Garantiza que la incidencia referenciada pertenece al mismo despacho; incluye `NO_INTENTADO`. |
| `pedido_anulado_en` | `TIMESTAMPTZ` | NULL | Momento de anulación registrada. |
| `version` | `INTEGER` | NOT NULL, DEFAULT 1 | Bloqueo optimista. |
| `creado_en` | `TIMESTAMPTZ` | NOT NULL, DEFAULT now() | Auditoría. |
| `actualizado_en` | `TIMESTAMPTZ` | NOT NULL, DEFAULT now() | Auditoría (actualizado por trigger). |

Índices: `idx_despachos_pedido` (`pedido_id`), `idx_despachos_zona` (`zona_id`), `idx_despachos_estado` (`estado`).

Al aceptar ES-F04-04, Gestión fija `en_cola_desde` al instante de la reprogramación e incrementa `version`; deja `repartidor_id_externo`, `asignacion_diaria_id_externa`, `reserva_capacidad_id_externa` y `secuencia_ruta` en `null`, porque no hay una asignación vigente. Sus referencias anteriores permanecen en incidencia, historial y solicitud de liberación. Conserva `ultima_incidencia_id`, recepción, identidad, zona, destino, carga y contador; la asignación siguiente crea otra reserva. Registrar anulación sobre `FALLIDO` también incrementa `version` para competir con reprogramación/cierre, aunque conserve el estado.

### 3.4. Intentos y trazabilidad (Gestión de Despachos)

#### `motivos_fallo` (catálogo canónico consumido por F-03)

| Columna | Tipo | Restricciones | Descripción |
|---|---|---|---|
| `codigo` | `TEXT` | PK | Código del motivo. |
| `etiqueta` | `TEXT` | NOT NULL | Texto mostrado. |
| `seleccionable_en_campo` | `BOOLEAN` | NOT NULL, DEFAULT true | `false` para `NO_INTENTADO`. |
| `consume_intento` | `BOOLEAN` | NOT NULL, DEFAULT true | `false` para `NO_INTENTADO`. |
| `activo` | `BOOLEAN` | NOT NULL, DEFAULT true | Permite retirar motivos sin borrarlos. |
| `creado_en` | `TIMESTAMPTZ` | NOT NULL, DEFAULT now() | Auditoría (agregada). |
| `actualizado_en` | `TIMESTAMPTZ` | NOT NULL, DEFAULT now() | Auditoría (agregada, actualizado por trigger). |

Datos iniciales: los siete motivos del Anexo B de F-03.

#### `intentos_entrega` (Gestión persiste los resultados de F-03; F-04 completa la recepción)

| Columna | Tipo | Restricciones | Descripción |
|---|---|---|---|
| `id` | `UUID` | PK | Identificador. |
| `despacho_id` | `UUID` | FK → `despachos.id`, NOT NULL | Despacho. |
| `asignacion_diaria_id_externa` | `TEXT` | NULL; V2 | Jornada de Operación. |
| `repartidor_id_externo` | `TEXT` | NULL; V2 | Repartidor ejecutor. |
| `reserva_capacidad_id_externa` | `TEXT` | NULL en DDL; V2 | Instantánea exigida por aplicación para nuevos fallos, incluido `NO_INTENTADO`, sin FK entre servicios. |
| `resultado` | `TEXT` | NOT NULL | Resultado (`ENTREGADO`, `FALLIDO`). |
| `motivo_codigo` | `TEXT` | FK → `motivos_fallo.codigo`, NULL | Motivo cuando aplica. |
| `consume_intento` | `BOOLEAN` | NOT NULL, DEFAULT true | Indica si consume intento. |
| `comentario` | `TEXT` | NULL | Comentario del repartidor. |
| `nombre_receptor` | `TEXT` | NULL | Nombre de quien recibió. |
| `evidencia_id_externa` | `UUID` | NULL | Evidencia (BD 1). |
| `origen` | `TEXT` | NULL | Origen. |
| `registrado_en` | `TIMESTAMPTZ` | NOT NULL, DEFAULT now() | Momento de registro. |
| `recibido_en_centro_en` | `TIMESTAMPTZ` | NULL | Confirmación de retorno al centro. |
| `recibido_por` | `UUID` | NULL | Usuario que recibió en centro. |
| `sello_intacto` | `BOOLEAN` | NULL | Estado del sello. |
| `observacion_recepcion` | `TEXT` | NULL | Observación de recepción. |
| `creado_en` | `TIMESTAMPTZ` | NOT NULL, DEFAULT now() | Auditoría. |
| `actualizado_en` | `TIMESTAMPTZ` | NOT NULL, DEFAULT now() | Auditoría (actualizado por trigger). |

Índices: `idx_intentos_entrega_despacho` (`despacho_id`), `idx_intentos_entrega_motivo` (`motivo_codigo`).

Para ES-F04-01/02, `despachos.ultima_incidencia_id` se actualiza en la misma transacción que acepta cada transición a `FALLIDO`, apuntando a un registro de ese mismo despacho. Todo despacho vigente en `FALLIDO` debe tener esa referencia. La reprogramación y el cierre conservan el registro y su referencia para consultar el detalle histórico; un fallo posterior crea otro registro y sustituye la referencia, por lo que no hereda la recepción anterior. La lectura usa el identificador del registro como `idIncidencia`, independientemente de si consume un intento. No se usa `numero_intentos` ni un desempate de fechas para identificar la última incidencia.

El listado selecciona una fila por despacho a partir de esa referencia. Los datos de recepción y evidencia pertenecen al mismo registro; los campos `consume_intento` y `numero_intentos` representan, respectivamente, la condición de esa salida y el acumulado del despacho. La FK se incorpora una vez creadas ambas tablas; no introduce relaciones entre microservicios.

Operación provee nombres y cierre de jornadas mediante su lectura por lotes, §5.4. Gestión expone `DESCONOCIDA` ante una caída. Al aceptar cada fallo copia también la reserva de la asignación en la incidencia; una reasignación/reprogramación posterior no modifica esa referencia. ES-F04-03 utiliza esa instantánea y la solicitud durable de abajo; nunca obtiene la reserva de una salida posterior. Referencia: [Operación](../integraciones/api-contract-operacion-reparto.md#54-gestión-consulta-repartidores-y-jornadas-de-incidencias), [recepción de Gestión](../integraciones/api-contract-gestion-despachos.md#521-confirmar-recepción-en-centro--es-f04-03).

#### `liberaciones_capacidad` (Gestión de Despachos; solicitud durable de ES-F04-03)

| Columna | Tipo | Restricciones | Descripción |
|---|---|---|---|
| `id` | `UUID` | PK | Identificador de solicitud. |
| `despacho_id` | `UUID` | FK → `despachos.id`, NOT NULL | Despacho recibido. |
| `incidencia_id` | `UUID` | FK → `intentos_entrega.id`, NOT NULL, UNIQUE | Una solicitud por incidencia recibida. |
| `reserva_id_externa` | `TEXT` | NOT NULL, UNIQUE | Reserva original de Operación; nunca se sustituye durante reintentos. |
| `jornada_id_externa` | `TEXT` | NOT NULL | Jornada original de la incidencia. |
| `solicitada_por` | `TEXT` | NOT NULL | `sub` del Gestor que confirmó. |
| `version_solicitada` | `INTEGER` | NOT NULL, CHECK (> 0) | Versión presentada al confirmar. |
| `hash_contenido` | `TEXT` | NOT NULL | Identidad del cuerpo normalizado para reconocer reintentos y rechazar contenido diferente. |
| `respuesta_original` | `JSONB` | NOT NULL | Cuerpo original del `202`; se conserva después de completar para reconocer una repetición del ejecutor original. |
| `estado` | `TEXT` | NOT NULL, CHECK (`PENDIENTE`, `CONFIRMADA`) | Estado de sincronización; no es un estado nuevo del despacho. |
| `requiere_revision` | `BOOLEAN` | NOT NULL, DEFAULT false | Error de credenciales, referencia o respuesta que necesita revisión operativa; la solicitud no se descarta. |
| `intentos_envio` | `INTEGER` | NOT NULL, DEFAULT 0, CHECK (>= 0) | Intentos iniciados por el procesador. |
| `proximo_intento_en` | `TIMESTAMPTZ` | NOT NULL mientras está pendiente; NULL al confirmar | Calendario durable de reintentos. |
| `ultimo_intento_en`, `confirmada_en` | `TIMESTAMPTZ` | NULL hasta que corresponda | Último envío y confirmación local de liberación. |
| `ultimo_codigo_error` | `TEXT` | NULL | Clasificación técnica sin tokens ni cuerpos de error externos. |
| `bloqueada_hasta`, `token_procesamiento` | `TIMESTAMPTZ`, `UUID` | NULL sin procesamiento | Exclusión temporal y propietario del intento; no se conserva una transacción abierta durante HTTP. |
| `creado_en`, `actualizado_en` | `TIMESTAMPTZ` | NOT NULL | Auditoría técnica del envío. |

Recepción, historial, incremento de `despachos.version` y solicitud se guardan en una sola transacción local. La incidencia debe tener reserva/jornada/repartidor coherentes antes de aceptar; datos históricos incompletos se regularizan desde información verificable, sin seleccionar la reserva actual por conjetura. La recepción y su solicitud no se eliminan al reprogramar o cerrar.

La FK física de incidencia es compuesta `(incidencia_id, despacho_id)` hacia `intentos_entrega(id, despacho_id)`. Un CHECK vincula estado y marcas: `PENDIENTE` exige `confirmada_en` nulo y próximo intento no nulo; `CONFIRMADA` exige fecha de confirmación, sin revisión y sin próximo intento.

El procesador reclama pendientes vencidas con exclusión de 60 segundos y confirma esa reclamación antes de entregar el trabajo fuera de la transacción. Completa el intento solo si conserva el token; tras caída, otra instancia puede retomarlo cuando vence la exclusión. La idempotencia de Operación por reserva, e `eventId` en el transporte Rabbit, hacen segura una entrega repetida. Al confirmar no se crea otro historial de recepción ni cambia la versión del despacho; solo se actualiza esta solicitud. Calendario y estados de consulta: [Gestión §5.2.1](../integraciones/api-contract-gestion-despachos.md#521-confirmar-recepción-en-centro--es-f04-03).

**Transporte de la solicitud.** En el estado actual la entrega es HTTP con límite total de cinco segundos y `CONFIRMADA` exige la respuesta `200` de Operación con `estado=LIBERADA`. RabbitMQ está integrado pero deshabilitado; al activarlo, el adaptador correspondiente publica el mensaje `LIBERACION_CAPACIDAD` con `idReserva` en `datos` y marca la solicitud `CONFIRMADA` al recibir la confirmación del broker. Esa confirmación acredita la publicación, no la liberación efectiva: la reserva puede seguir activa si Operación rechaza el mensaje hacia la DLQ. Esta diferencia es un pendiente de activación, no una ampliación del significado de `CONFIRMADA` [cite: 8].

Índices: unicidad de incidencia/reserva y `(estado, proximo_intento_en, bloqueada_hasta)` para el procesador. Esta bandeja interna es independiente de `eventos_salientes` hacia Ventas; no comparte su máximo de cinco reintentos.

#### `reprogramaciones_despacho` (Gestión; resultados durables de ES-F04-04)

| Columna | Tipo | Restricciones | Descripción |
|---|---|---|---|
| `id` | `UUID` | PK | Identificador interno de la decisión aceptada. |
| `despacho_id` | `UUID` | FK → `despachos.id`, NOT NULL | Despacho reprogramado. |
| `incidencia_id` | `UUID` | FK → `intentos_entrega.id`, NOT NULL | Incidencia resuelta; debe pertenecer al despacho. |
| `version_solicitada` | `INTEGER` | NOT NULL, CHECK (> 0) | Versión presentada, anterior al incremento. |
| `ejecutor_id` | `UUID` | NOT NULL | `sub` del Gestor que confirmó. |
| `hash_contenido` | `TEXT` | NOT NULL | Huella del cuerpo normalizado, incluida fecha y observación. |
| `fecha_programada` | `DATE` | NOT NULL | Nueva fecha civil aceptada, inmutable en este registro. |
| `observacion` | `VARCHAR(500)` | NULL | Observación normalizada de la decisión. |
| `historial_id` | `UUID` | FK → `historial_estados_despacho.id`, NOT NULL, UNIQUE | Única transición de esta decisión. |
| `evento_id` | `UUID` | FK → `eventos_salientes.id`, NULL solo si simulado, UNIQUE | Evento externo registrado en la misma transacción cuando corresponde. |
| `codigo_respuesta` | `INTEGER` | NOT NULL, CHECK (= 200) | HTTP original. |
| `respuesta_original` | `JSONB` | NOT NULL | Cuerpo original completo, sin reconstruirlo desde el estado actual. |
| `creado_en` | `TIMESTAMPTZ` | NOT NULL | Aceptación UTC; coincide con historial y nueva entrada a cola. |

Unicidad de `(despacho_id, incidencia_id, version_solicitada)`; el tipo de comando queda implícito en esta tabla. No incluir el ejecutor en la clave única: reutilizar la identidad desde otro ejecutor debe detectarse como conflicto, no como otra decisión. Relación de incidencia, versión y referencias se valida dentro de la transacción local que confirma despacho, historial, evento y resultado; no se conservan resultados aceptados de transacciones revertidas.

El registro aceptado es inmutable y no expira con `claves_idempotencia`. Permite reconocer la misma operación después de reinicios, medianoche o ciclos posteriores; mismo ejecutor/contenido normalizado devuelve el resultado original y otro contenido/ejecutor responde `409`, según [Gestión §5.2.2](../integraciones/api-contract-gestion-despachos.md#522-reprogramar-un-despacho-fallido--es-f04-04). Las FK al historial/evento se incorporan después de crear esas tablas.

La existencia de una reprogramación aceptada para el despacho identifica `REINTENTOS` en la cola de F-02; no se calcula con `numero_intentos > 1`. La lectura no crea otra salida ni incrementa el contador. Índice de consulta por `despacho_id` cubierto por la unicidad anterior.

#### `evidencias` (Operación de Reparto y Flota; escribe F-03)

| Columna | Tipo | Restricciones | Descripción |
|---|---|---|---|
| `id` | `UUID` | PK | Identificador. |
| `despacho_id_externo` | `UUID` | NOT NULL, sin FK | Despacho canónico de Gestión. |
| `ruta_objeto` | `VARCHAR(300)` | NOT NULL, UNIQUE | Ruta en el bucket privado. |
| `tipo` | `VARCHAR(10)` | NOT NULL, CHECK (`ENTREGA`, `FALLO`) | Propósito autorizado. |
| `tipo_mime` | `VARCHAR(30)` | NOT NULL, CHECK (`image/jpeg`, `image/png`, `image/webp`) | Tipo de archivo. |
| `tamano_bytes` | `INTEGER` | NOT NULL, CHECK (> 0 y ≤ 2 097 152) | Máximo 2 MB (F-03 CA-18). |
| `estado` | `VARCHAR(12)` | NOT NULL, CHECK (`AUTORIZADA`, `CARGADA`, `ASOCIADA`, `EXPIRADA`) | Ciclo de la evidencia. |
| `cargado_por` | `VARCHAR(64)` | NOT NULL | Usuario repartidor. |
| `autorizada_en` | `TIMESTAMPTZ` | NOT NULL | Inicio de autorización. |
| `cargado_en`, `asociada_en` | `TIMESTAMPTZ` | NULL | Marcas posteriores del ciclo. |
| `expira_en` | `TIMESTAMPTZ` | NOT NULL | Limpieza de cargas no asociadas. |

Si Gestión acepta la transición, Operación cambia la evidencia a `ASOCIADA`. Una tarea elimina objetos vencidos que nunca se asociaron.

#### `reservas_capacidad` (Operación de Reparto y Flota)

| Columna | Tipo | Restricciones | Descripción |
|---|---|---|---|
| `id` | `UUID` | PK | Identificador de reserva. |
| `clave_asignacion` | `UUID` | NOT NULL, UNIQUE | `Idempotency-Key` de la operación de asignación; se conserva con la reserva, incluso liberada, para no depender solo de una caché temporal. |
| `despacho_id_externo` | `UUID` | NOT NULL | Despacho de Gestión. |
| `asignacion_diaria_id` | `UUID` | FK → `asignaciones_diarias`, NOT NULL | Jornada que transportará el paquete. |
| `peso_kg` | `NUMERIC(10,3)` | NOT NULL, CHECK (> 0) | Peso reservado. |
| `volumen_m3` | `NUMERIC(10,4)` | NOT NULL, CHECK (> 0) | Volumen reservado. |
| `cantidad_paquetes` | `SMALLINT` | NOT NULL, CHECK (> 0) | Bultos reservados. |
| `estado` | `VARCHAR(10)` | NOT NULL, CHECK (`ACTIVA`, `LIBERADA`) | Ocupación vigente. |
| `motivo_liberacion` | `TEXT` | NULL | Entrega, cancelación, recepción, reasignación o compensación. |
| `creado_en` | `TIMESTAMPTZ` | NOT NULL, DEFAULT now() | Creación de la reserva. |
| `liberado_en` | `TIMESTAMPTZ` | NULL | Instante de liberación. |
| `version` | `INTEGER` | NOT NULL, DEFAULT 0 | Control de concurrencia. |
| `respuesta_confirmacion` | `JSONB` | NULL; V4 | Resultado durable original de la reserva. |
| `registrada_por`, `liberada_por` | `TEXT` | NULL; V4 | Identidad técnica de creación/liberación. |

Un índice único parcial sobre `despacho_id_externo WHERE estado = 'ACTIVA'` garantiza una sola reserva vigente y permite conservar las reservas históricas. La reserva de la salida fallida sigue activa hasta que Operación confirme su liberación solicitada por la recepción; puede seguir pendiente después de reprogramar. Reprogramar no libera ni crea reservas: F-02 crea otra al volver a asignar, una vez liberada la anterior.

#### `proyecciones_despacho` (Operación de Reparto y Flota)

| Columna | Tipo | Restricciones | Descripción |
|---|---|---|---|
| `despacho_id_externo` | `UUID` | PK | Despacho canónico de Gestión. |
| `id_pedido` | `VARCHAR(50)` | NULL | Referencia del pedido; límite físico diferente del `TEXT` canónico de Gestión. |
| `codigo_rastreo_interno` | `VARCHAR(20)` | NULL | Referencia operativa. |
| `asignacion_diaria_id` | `UUID` | FK → `asignaciones_diarias`, NOT NULL | Jornada actual. |
| `reserva_capacidad_id` | `UUID` | FK → `reservas_capacidad`, NULL, UNIQUE | Reserva que sustenta la ruta cuando está informada. |
| `secuencia_ruta` | `SMALLINT` | NULL; sin CHECK SQL | Orden validado por aplicación. |
| `estado` | `VARCHAR(25)` | NOT NULL | Copia del estado confirmado por Gestión. |
| `destinatario_nombre`, `destinatario_telefono` | `TEXT` | NULL | Datos necesarios para entregar. |
| `direccion`, `referencia`, `distrito` | `TEXT` | NULL | Destino operativo. |
| `fecha_programada` | `DATE` | NULL | Fecha de ruta. |
| `numero_intentos` | `INTEGER` | NOT NULL, DEFAULT 0 | Contador confirmado. |
| `version` | `BIGINT` | NOT NULL, DEFAULT 0; ampliado en V4 | Versión canónica aplicada. |
| `maximo_intentos` | `INTEGER` | NULL o positivo por CHECK; V5 | Política informada por Gestión; admite proyecciones históricas sin ese dato. |
| `payload_proyeccion` | `JSONB` | NULL; V4 | Cuerpo confirmado, incluidos hitos y motivo de fallo; no se crean columnas SQL ficticias para cada campo JSON. |
| `actualizado_por` | `TEXT` | NULL; V4 | Actor técnico. |
| `actualizado_en` | `TIMESTAMPTZ` | NOT NULL, DEFAULT now() | Última sincronización. |

La proyección permite que F-03 lea la ruta sin consultar la base de Gestión. Operación solicita cada transición a Gestión y solo actualiza esta copia con la respuesta o evento confirmado. Una versión repetida o anterior se ignora. Con RabbitMQ deshabilitado la actualización llega por HTTP; al activarse, el consumidor aplica el mismo efecto con consistencia eventual a partir del mensaje `PROYECCION_DESPACHO`.

#### `eventos_procesados` (Operación de Reparto y Flota; deduplicación del consumidor RabbitMQ)

Definida por la migración V8 de Operación. Su existencia y permisos en el entorno publicado no se comprobaron; aplicar/verificar esa migración es condición previa para activar el transporte interno [cite: 8, 9].

| Columna | Tipo | Restricciones | Descripción |
|---|---|---|---|
| `event_id` | `UUID` | PK | `eventId` del sobre; una reentrega con el mismo valor se descarta. |
| `procesado_en` | `TIMESTAMPTZ` | NOT NULL, DEFAULT now() | Instante local en que se registró el marcador. |

La tabla revoca permisos a `PUBLIC` y, cuando existen, a `anon` y `authenticated`. No registra estado de procesamiento, huella del contenido, origen ni política de caducidad: la retención y depuración quedan como decisión pendiente.

**Limitación registrada:** el marcador se inserta antes de invocar la operación de dominio y esta última ejecuta su propia transacción. No hay una transacción local compartida entre ambos pasos; una caída intermedia puede dejar el `event_id` marcado sin efecto aplicado. No se describe esta tabla como un inbox transaccional fiable ni se atribuye procesamiento exactamente una vez hasta que la escritura del marcador y el efecto sean atómicos y el ACK ocurra después del commit.

#### `historial_estados_despacho` (Gestión; RT-02)

La aplicación conserva el historial de negocio sin edición ni borrado. El DDL no impone inmutabilidad con un trigger: V13 normaliza el nombre histórico `CANCELACION_POR_ANULACION` a `ANULACION_REGISTRADA` sin cambiar los estados ni el contenido de negocio.

| Columna | Tipo | Restricciones | Descripción |
|---|---|---|---|
| `id` | `UUID` | PK | Identificador. |
| `despacho_id` | `UUID` | FK → `despachos`, NOT NULL | Despacho. |
| `tipo_operacion` | `TEXT` | NOT NULL, sin CHECK | Incluye transición, reasignación, reordenamiento, recepción y anulación registrada, según aplicación. |
| `estado_anterior` | `TEXT` | NULL | Nulo en la creación. |
| `estado_nuevo` | `TEXT` | NOT NULL | Igual al anterior si no cambia el estado. |
| `funcionalidad_origen`, `ejecutor_tipo`, `ejecutor_id`, `origen` | `TEXT` | NULL en DDL | Funcionalidad, tipo/identidad del actor y origen; validación en aplicación. |
| `motivo_codigo` | `TEXT` | NULL, sin FK en esta tabla | Código histórico; a diferencia de `intentos_entrega`, no declara FK al catálogo. |
| `observaciones` | `TEXT` | NULL | Límites de longitud establecidos por cada comando, no por este tipo SQL. |
| `datos` | `JSONB` | NULL, DEFAULT `{}` desde V2 | Detalle propio de la operación y resultados durables de cierre. |
| `registrado_en`, `creado_en`, `actualizado_en` | `TIMESTAMPTZ` | NOT NULL, DEFAULT now() | Marcas del servidor; trigger heredado sobre `actualizado_en`. |

En fallos, recepciones, reprogramaciones y cierres, `datos` conserva el `idIncidencia` afectado y los datos propios de la operación definidos por [Gestión §5.3](../integraciones/api-contract-gestion-despachos.md#53-consultar-el-detalle-de-una-incidencia--es-f04-02). La consulta histórica no rellena eventos anteriores usando la incidencia actual ni expone el JSON interno completo. El detalle lee también el estado local de `eventos_salientes` sin reenviarlos ni consultar Ventas.

Para ES-F04-05 se reutiliza esta tabla, sin otra tabla de cierres. `datos.motivoCierre` conserva el motivo de cierre normalizado; `motivo_codigo` queda `null` porque no es un motivo del catálogo de fallos. `observaciones` conserva la observación opcional de la decisión. Despacho, incremento de versión, historial y evento si es real se guardan en la misma transacción local.

El mismo registro incluye `datos.controlCierre` con `versionSolicitada` entera positiva, `hashContenido` del cuerpo normalizado, `codigoRespuesta=200` y `respuestaOriginal` completa de Gestión §5.2.3. La identidad se obtiene de despacho, `datos.idIncidencia`, tipo de comando y versión presentada; el ejecutor permanece en `ejecutor_id`. Son metadatos internos inmutables: la consulta del detalle solo proyecta `idIncidencia` y `motivoCierre`, nunca `controlCierre`. Su retención acompaña al historial y no expira con la caché de `claves_idempotencia`.

Un índice único parcial por `despacho_id` para `tipo_operacion=TRANSICION` y `estado_nuevo=DEVUELTO_A_ORIGEN` garantiza un solo cierre final y permite localizar el resultado original. Si coincide identidad, ejecutor y contenido normalizado, se devuelve esa respuesta; si se reutiliza la identidad con otro ejecutor/contenido, se rechaza con `409`. Una identidad nueva sigue validando estado/versión y nunca edita el registro existente. No se depende solo del estado final para afirmar que una solicitud específica fue aceptada. Referencia: [Gestión §5.2.3](../integraciones/api-contract-gestion-despachos.md#523-cerrar-como-devuelto-a-origen--es-f04-05).

#### `eventos_salientes` (Gestión; RT-03 y comunicaciones internas)

| Columna | Tipo | Restricciones | Descripción |
|---|---|---|---|
| `id` | `UUID` | PK | Identificador del evento. |
| `despacho_id` | `UUID` | FK → `despachos.id`, NOT NULL | Despacho. |
| `destino` | `TEXT` | NOT NULL | Consumidor del evento: `VENTAS`, `OPERACION` (proyecciones) u `OPERACION_LIBERACION` (liberaciones por entrega). |
| `tipo_evento` | `TEXT` | NOT NULL | Tipo de evento. |
| `payload` | `JSONB` | NOT NULL | Cuerpo canónico del destino. En el envío interno, el publicador lo envuelve en el sobre de [Contrato externo §3.6](../integraciones/api-contract.md#36-mensajería-interna-con-rabbitmq) usando `eventos_salientes.id` como `eventId`; no se guarda ya envuelto. |
| `estado_envio` | `TEXT` | NOT NULL, DEFAULT `PENDIENTE`; sin CHECK | Estados usados por aplicación: `PENDIENTE`, `ENVIADO`, `ENVIO_FALLIDO`. |
| `intentos_envio` | `INTEGER` | NOT NULL, DEFAULT 0 | Reintentos realizados. |
| `proximo_intento_en` | `TIMESTAMPTZ` | NULL, DEFAULT now() desde V2 | Siguiente reintento. |
| `ultimo_error` | `TEXT` | NULL | Último error. |
| `bloqueada_hasta`, `bloqueo_id` | `TIMESTAMPTZ`, `UUID` | NULL; V2 | Reclamación temporal y propietario del intento del emisor; aquí no se llama `token_procesamiento`. |
| `creado_en` | `TIMESTAMPTZ` | NOT NULL, DEFAULT now() | Auditoría. |
| `enviado_en` | `TIMESTAMPTZ` | NULL | Momento de envío aceptado por el transporte. |
| `actualizado_en` | `TIMESTAMPTZ` | NOT NULL, DEFAULT now() | Auditoría (actualizado por trigger). |

Índices: `idx_eventos_salientes_despacho` (`despacho_id`), `idx_eventos_salientes_pendientes` (`estado_envio`, `proximo_intento_en`).

El emisor reclama hasta 20 pendientes con exclusión de 60 segundos y marca `ENVIADO` tras la confirmación del transporte. Ante fallo incrementa intentos con esperas de 30 s, 60 s, 120 s… hasta una hora. Solo `VENTAS` agota los intentos después de seis envíos contando el inicial; los destinos internos se recuperan mientras permanezcan pendientes, con un ciclo de recuperación de 30 segundos. La confirmación de un destino interno mediante RabbitMQ acredita la aceptación del mensaje por el broker, no la aplicación del efecto en Operación [cite: 8].

### 3.5. Tablas de soporte por microservicio

#### `parametros_configuracion`

Cada microservicio mantiene solamente sus parámetros.

| Columna | Tipo | Restricciones | Descripción |
|---|---|---|---|
| `clave` | `VARCHAR(50)` | PK | Nombre del parámetro. |
| `valor` | `VARCHAR(100)` | NOT NULL | Valor. |
| `descripcion` | `VARCHAR(200)` | NOT NULL | Uso. |
| `actualizado_en` | `TIMESTAMPTZ` | NOT NULL, DEFAULT now() | Auditoría. |
| `actualizado_por` | Gestión: `VARCHAR(64)`; Operación: `TEXT` | NOT NULL | Identidad de quien cambia la configuración. |

Valores de configuración y ubicación efectiva:

| Servicio | Clave | Valor inicial | Usado por |
|---|---|---|---|
| Gestión | `MAXIMO_INTENTOS` | `2` | F-04 |
| Gestión | `RECEPCION_ESPERAS` (entorno) | `PT30S,PT2M,PT10M,PT30M,PT1H` | ES-F04-03; tras el primer envío inmediato se aplican esas esperas y se repite la última hasta confirmar. |
| Operación | `CORTE_JORNADA_HORA` / `CORTE_JORNADA_HABILITADO` (entorno) | `23:59` / `false`, en `America/Bogota`; no son filas iniciales de la tabla | F-03 CA-24, corte de jornadas anteriores |
| Operación | `VIGENCIA_URL_FIRMADA_SEGUNDOS` | `300` | F-03 CA-27 |
| Gestión | `LIMITE_COTIZACIONES_POR_MINUTO` | `60` | F-01 CA-14 |
| Gestión | Reintentos del emisor (aplicación) | Cinco reintentos para Ventas tras el envío inicial; no es una fila inicial SQL | RT-03 |

Solo se observaron como filas iniciales `MAXIMO_INTENTOS` y `LIMITE_COTIZACIONES_POR_MINUTO` en Gestión V2, y `VIGENCIA_URL_FIRMADA_SEGUNDOS` en Operación V3. El calendario de recepción se configura mediante `RECEPCION_ESPERAS` en `application.yaml`; el límite de cotización también tiene propiedad de entorno. No se atribuyen a SQL los valores del emisor de eventos ni una precedencia tabla/entorno no comprobada.

#### `auditoria_configuracion`

Cada servicio mantiene su propia auditoría: Gestión para distritos, zonas, tarifas, geometrías y decisiones administrativas; Operación para repartidores, furgonetas y jornadas. Las estructuras no son idénticas: la tabla siguiente describe Gestión V2; Operación V2 usa `TEXT` para entidad/identidad/acción, `usuario_id UUID`, sin CHECK de acción, y añade `creado_en`/`actualizado_en TIMESTAMPTZ NOT NULL DEFAULT now()`. En Operación, `id` no tiene valor por defecto.

| Columna | Tipo | Restricciones | Descripción |
|---|---|---|---|
| `id` | `UUID` | PK | Identificador. |
| `entidad` | `VARCHAR(30)` | NOT NULL | Tabla afectada. |
| `entidad_id` | `VARCHAR(64)` | NOT NULL | Identificador del registro. |
| `accion` | `VARCHAR(20)` | NOT NULL, CHECK (`CREAR`, `MODIFICAR`, `CAMBIAR_ESTADO`) | Acción realizada. |
| `datos_anteriores`, `datos_nuevos` | `JSONB` | NULL | Valores antes y después. |
| `usuario_id` | `VARCHAR(64)` | NOT NULL | Usuario que ejecutó el cambio. |
| `registrado_en` | `TIMESTAMPTZ` | NOT NULL | Marca temporal en UTC. |

#### `claves_idempotencia`

Tabla de **Gestión**, definida en V2. Operación utiliza reservas, transferencias y `comandos_repartidor`; no contiene una copia de esta tabla en V1–V8.

| Columna | Tipo | Restricciones | Descripción |
|---|---|---|---|
| `id` | `UUID` | PK | Identificador. |
| `clave` | `TEXT` | NOT NULL | Clave enviada por el cliente. |
| `actor_tipo` | `TEXT` | NOT NULL | Persona o módulo (`USUARIO`, `SERVICIO`). |
| `actor_id` | `TEXT` | NOT NULL | Claim `sub` del token. |
| `operacion` | `TEXT` | NOT NULL | Operación protegida. |
| `huella_solicitud` | `TEXT` | NOT NULL | Hash del cuerpo. |
| `estado` | `TEXT` | NOT NULL | Estado (`EN_PROCESO`, `COMPLETADA`, `FALLIDA`). |
| `codigo_respuesta` | `INTEGER` | NULL | Código HTTP original. |
| `respuesta` | `JSONB` | NULL | Respuesta original. |
| `creado_en` | `TIMESTAMPTZ` | NOT NULL, DEFAULT now() | Creación. |
| `expira_en` | `TIMESTAMPTZ` | NOT NULL | Vigencia de 24 horas. |
| `actualizado_en` | `TIMESTAMPTZ` | NOT NULL, DEFAULT now() | Auditoría escrita por aplicación; sin trigger propio. |

Restricción única: `(actor_tipo, actor_id, operacion, clave)`. Índice: `idx_claves_idempotencia_expira` (`expira_en`). `expira_en` tiene valor por defecto `now() + interval '24 hours'`; la columna `actualizado_en` no tiene trigger propio en las migraciones inspeccionadas.

Idempotencia significa que repetir una solicitud porque se perdió la respuesta no duplica el efecto. Por ejemplo, dos peticiones iguales de “Entregado” producen un solo intento y una sola transición. `Idempotency-Key` es obligatorio para la creación y la cancelación solicitadas por Ventas; los demás comandos solo exigen el encabezado cuando su contrato lo declara. En todos los casos se mantienen además las protecciones de negocio: `despachos.pedido_id` único, una reserva vigente por despacho y versiones de proyección crecientes.

### 3.6. Intenciones y resultados durables

Estas tablas completan la persistencia de comandos. No son nuevas funcionalidades ni duplicados de la caché de idempotencia: conservan intención, cerco o resultado para recuperar operaciones con respuesta perdida [cite: 9]. Salvo indicación contraria, los campos listados son obligatorios y `creado_en` es `TIMESTAMPTZ NOT NULL DEFAULT now()`.

| Servicio / tabla | Clave y columnas | Restricciones y recuperación |
|---|---|---|
| Gestión: `asignaciones_despacho` (V2) | `id UUID PK`, `despacho_id UUID FK`, `version_origen INTEGER`, `ejecutor_id`, `id_repartidor`, `id_jornada` como `TEXT`; `observacion TEXT` opcional; `peso_requerido`, `volumen_requerido NUMERIC`, `paquetes_requeridos INTEGER`; `estado TEXT`; `id_reserva TEXT`, `respuesta JSONB`, `procesando_hasta TIMESTAMPTZ` opcionales; `proximo_intento_en TIMESTAMPTZ DEFAULT now()`, `creado_en` | Cargas positivas; CHECK de estados `PENDIENTE`, `CONFIRMADA`, `RECHAZADA`, `COMPENSACION_PENDIENTE`, `COMPENSADA`. Índice único `(despacho_id,version_origen)` mientras no esté rechazada/compensada; índice por estado/próximo intento. No se borra una intención incierta para intentar otra reserva. |
| Gestión: `resultados_secuencia_ruta` (V5) | PK `(ejecutor_id TEXT, clave UUID)`; `solicitud TEXT`, `respuesta JSONB`, `creado_en` | Resultado original durable del reordenamiento. No tiene FK a una tabla local de jornadas: la jornada pertenece a Operación. |
| Gestión: `reasignaciones_despacho` (V6) | `id UUID PK`, `despacho_id UUID FK`, `ejecutor_id TEXT`, `clave UUID`, `solicitud TEXT`, `intencion JSONB`, `estado TEXT`; `respuesta`, `rechazo JSONB` y `procesando_hasta TIMESTAMPTZ` opcionales; `proximo_intento_en TIMESTAMPTZ DEFAULT now()`, `creado_en` | UNIQUE `(ejecutor_id,clave)`; CHECK `PENDIENTE`/`CONFIRMADA`/`RECHAZADA`; una pendiente por despacho. Índice de recuperación sobre próximo intento para pendientes. Conserva intención para recuperar la transferencia hacia adelante. |
| Gestión: `cancelaciones_despacho` (V7) | `id UUID PK`, `despacho_id UUID FK`, `ejecutor_id TEXT`, `clave UUID`, `solicitud TEXT`, `intencion JSONB`, `estado TEXT`; `resultado JSONB`, `procesando_hasta TIMESTAMPTZ` opcionales; `proximo_intento_en TIMESTAMPTZ DEFAULT now()`, `creado_en` | UNIQUE `(ejecutor_id,clave)`; CHECK `PENDIENTE`/`CONFIRMADA` y resultado no nulo exactamente cuando está confirmada. Una pendiente por despacho e índice de recuperación. El vencimiento del arrendamiento permite recuperar trabajo, no retirar el cerco. |
| Gestión: `comandos_configuracion` (V10) | PK `(ejecutor_id TEXT, clave UUID)`; `operacion TEXT`, `huella TEXT`, `respuesta JSONB`, `creado_en` | Identidad durable para configuración e importación geográfica; respuesta y negocio se confirman juntos. No deduplica cotizaciones. |
| Operación: `comandos_repartidor` (V6) | `id UUID PK`, `usuario_id UUID`, `clave UUID`, `operacion VARCHAR(30)`, `huella VARCHAR(64)`, `estado VARCHAR(12)`; `respuesta JSONB` y `completado_en TIMESTAMPTZ` opcionales; `creado_en` | UNIQUE `(usuario_id,clave)`. Operación limitada a `INICIO_TRASLADO`, `ENTREGA`, `FALLO`, `CIERRE_JORNADA`. CHECK: `EN_PROCESO` sin respuesta/fecha; `COMPLETADO` con ambas. Sin FK a usuarios de Seguridad. |
| Operación: `transferencias_capacidad` (V7) | `clave UUID PK`, `solicitud TEXT`, `respuesta JSONB`, `ejecutor_id TEXT`, `creado_en` | Guarda la transferencia aceptada junto con liberación de origen y reserva destino en una sola transacción local; no depende de la vigencia de una caché. |

El adelanto de programación de ES-F02-09 no tiene una tabla propia en esta línea base; su resultado idempotente y auditoría se resuelven con los mecanismos existentes. El cierre final de F-04 sigue conservando el resultado en `historial_estados_despacho.datos.controlCierre`, protegido por el índice único de V4.

### 3.7. Persistencia geográfica de Gestión

Todas las tablas siguientes están definidas en V12. Los identificadores de distrito e importación tienen FK **locales a Gestión**. La geometría vigente se mantiene en `distrito.geom`, no en una segunda columna de `geometrias_distrito`.

| Tabla | Columnas y nulabilidad | Integridad e índices |
|---|---|---|
| `validaciones_geograficas` | `id UUID PK`, `ejecutor_id TEXT NOT NULL`, `expira_en TIMESTAMPTZ NOT NULL`, `propuesta JSONB NOT NULL`, `creado_en TIMESTAMPTZ NOT NULL DEFAULT now()` | Índice `(ejecutor_id,expira_en)`. `propuesta` conserva contenido y versiones observadas; no aplica geometrías. |
| `importaciones_geograficas` | `id UUID PK`, `validacion_id UUID NOT NULL`, `fuente TEXT NOT NULL`, `version_fuente TEXT NOT NULL`, `nombre_archivo TEXT NULL`, `ejecutor_id TEXT NOT NULL`, `importado_en TIMESTAMPTZ NOT NULL` | FK a validación y UNIQUE `validacion_id`; CHECK del nombre de archivo nulo o longitud 1–255. Una validación solo se confirma una vez. |
| `geometrias_distrito` | `distrito_id UUID PK/FK`, `version BIGINT NOT NULL`, `fuente TEXT NOT NULL`, `version_fuente TEXT NOT NULL`, `importado_por TEXT NOT NULL`, `importado_en TIMESTAMPTZ NOT NULL`, `huella TEXT NOT NULL`, `importacion_id UUID NOT NULL FK` | Versión positiva; huella de longitud 64. Una fila de metadatos por distrito; versión independiente de `distrito.version`. |
| `historico_geometrias` | `id UUID PK DEFAULT gen_random_uuid()`, `distrito_id UUID NOT NULL FK`, `version BIGINT NOT NULL`, `geom extensions.geometry(Geometry,4326) NOT NULL`, `metadatos JSONB NULL`, `sustituido_en TIMESTAMPTZ NOT NULL`, `sustituido_por TEXT NOT NULL`, `importacion_id UUID NOT NULL FK` | UNIQUE `(distrito_id,version)`, versión no negativa; índice `(distrito_id,sustituido_en)`. La versión cero permite conservar una geometría heredada sin procedencia. |

La FK del histórico identifica el lote que realizó la sustitución; `metadatos` conserva la procedencia anterior cuando existe. El resultado idempotente de confirmación se guarda en `comandos_configuracion`. El lote, los metadatos, la geometría vigente, el histórico y la auditoría se confirman o revierten juntos. Las validaciones topológicas y de envolvente se rigen por [Gestión §3.1.2](../integraciones/api-contract-gestion-despachos.md#312-geometrías-y-mapas-administrativos--14112026), sin atribuir al tipo `Geometry` un CHECK de `Polygon`/`MultiPolygon` que V12 no declara.

---

## 4. Estados y valores permitidos

| Columna | Valores |
|---|---|
| `despachos.estado` | `PENDIENTE_ASIGNACION`, `ASIGNADO`, `EN_CAMINO`, `ENTREGADO`, `FALLIDO`, `DEVUELTO_A_ORIGEN`, `CANCELADO` |
| `zonas.estado` | `ACTIVO`, `INACTIVO` |
| `cotizaciones.estado` | `vigente` como valor físico inicial del DDL comunicado; los demás valores y transiciones no están habilitados por este alcance |
| `repartidores.estado_registro` | `ACTIVO`, `INACTIVO` |
| `repartidores.estado_vinculacion` | `PENDIENTE`, `VINCULADO` |
| `furgonetas.estado` | `DISPONIBLE`, `EN_MANTENIMIENTO`, `INACTIVA` |
| `asignaciones_diarias.estado` | `ACTIVA`, `CERRADA` |
| `reservas_capacidad.estado` | `ACTIVA`, `LIBERADA` |
| `liberaciones_capacidad.estado` | `PENDIENTE`, `CONFIRMADA` |
| `proyecciones_despacho.estado` | Mismos valores del despacho canónico |
| `intentos_entrega.resultado` | `ENTREGADO`, `FALLIDO` |
| `evidencias.estado` | `AUTORIZADA`, `CARGADA`, `ASOCIADA`, `EXPIRADA` |
| `eventos_salientes.estado_envio` | `PENDIENTE`, `ENVIADO`, `ENVIO_FALLIDO` |

Las transiciones válidas de `despachos.estado` están definidas en la sección 5 del overview; el backend valida estados y transiciones (RT-01).

La tabla anterior enumera valores de negocio, no certifica que todas las columnas tengan CHECK. `despachos.estado`, `zonas.estado`, `historial_estados_despacho` y `eventos_salientes.estado_envio` no tienen ese control en las migraciones inspeccionadas. Operación sí restringe mediante CHECK los estados de perfiles, vehículos, jornadas, reservas, evidencias y comandos de campo. `distrito.estado` admite `ACTIVO`/`INACTIVO` por CHECK V11. En la API de flota, `FUERA_DE_SERVICIO` se traduce al valor físico `INACTIVA`; no se cambia la enumeración SQL por la etiqueta pública.

---

## 5. Vista de ocupación en Operación

La ocupación se calcula exclusivamente con las reservas activas de Operación. No consulta `despachos` ni `intentos_entrega` de Gestión. **`vista_ocupacion_repartidor` es una propuesta SQL ilustrativa, no una vista creada por V1–V8.** La implementación calcula la ocupación en su acceso a datos; los nombres de la API y su prioridad de estados se definen en [Operación §4.2](../integraciones/api-contract-operacion-reparto.md#42-jornadas-y-monitoreo).

```sql
CREATE VIEW vista_ocupacion_repartidor AS
SELECT rep.id AS repartidor_id,
       a.id AS asignacion_diaria_id,
       a.zona_id_externa,
       a.capacidad_max_kg,
       a.capacidad_max_m3,
       a.max_paquetes,
       COALESCE(SUM(r.peso_kg) FILTER (WHERE r.estado = 'ACTIVA'), 0) AS ocupado_kg,
       COALESCE(SUM(r.volumen_m3) FILTER (WHERE r.estado = 'ACTIVA'), 0) AS ocupado_m3,
       COALESCE(SUM(r.cantidad_paquetes) FILTER (WHERE r.estado = 'ACTIVA'), 0) AS paquetes,
       CASE
           WHEN a.id IS NULL THEN 'FUERA_DE_TURNO'
           WHEN COALESCE(SUM(r.peso_kg) FILTER (WHERE r.estado = 'ACTIVA'), 0) >= a.capacidad_max_kg
             OR COALESCE(SUM(r.volumen_m3) FILTER (WHERE r.estado = 'ACTIVA'), 0) >= a.capacidad_max_m3
             OR COALESCE(SUM(r.cantidad_paquetes) FILTER (WHERE r.estado = 'ACTIVA'), 0) >= a.max_paquetes
             THEN 'SATURADO'
           WHEN EXISTS (
               SELECT 1
               FROM proyecciones_despacho p
               WHERE p.asignacion_diaria_id = a.id
                 AND p.estado = 'EN_CAMINO'
           ) THEN 'EN_RUTA'
           ELSE 'DISPONIBLE'
       END AS estado_operativo
FROM repartidores rep
LEFT JOIN asignaciones_diarias a
       ON a.repartidor_id = rep.id
      AND a.estado = 'ACTIVA'
       AND a.fecha_jornada = (now() AT TIME ZONE 'America/Bogota')::date
LEFT JOIN reservas_capacidad r ON r.asignacion_diaria_id = a.id
WHERE rep.estado_registro = 'ACTIVO'
GROUP BY rep.id, a.id;
```

La operación que crea una reserva debe bloquear la jornada o utilizar control optimista para impedir que dos asignaciones concurrentes excedan sus límites. Gestión consulta esta capacidad por API; nunca mediante SQL.

### 5.1. Vistas y funciones efectivamente versionadas

- `perfiles_flota` (Operación V2): vista sobre `repartidores`, con `security_invoker=true`.
- `despachos_flota` (Operación V2): vista de `asignacion_diaria_id` y `estado` desde `proyecciones_despacho`, también con `security_invoker=true`.
- `public.bloquear_operacion_flota()` (Operación V2): fija `lock_timeout=10s` y bloquea jornadas, reservas y proyecciones en modo `SHARE ROW EXCLUSIVE` dentro de la transacción.
- `public.validar_jornada_flota()` y `public.validar_carga_flota()` (Operación V2): funciones de triggers que comprueban habilitación del recurso y que la jornada admita nueva carga. No sustituyen los controles de capacidad del dominio.
- `public.secuencia_codigos_despacho` (Gestión V2): secuencia para códigos operativos/rastreo; la migración conserva el avance derivado de códigos previos.
- `public.set_actualizado_en()` existe en cada persistencia; sus triggers se detallan en §9.

Los permisos revocados en V2/V6/V8 de Operación son parte del aislamiento versionado; no acreditan por sí solos la configuración completa de roles del despliegue. Storage conserva binarios fuera del esquema de negocio; aquí solo se modelan sus metadatos y referencias.

---

## 6. Índices

| Servicio | Tabla | Índice | Consulta que atiende |
|---|---|---|---|
| Gestión | `zonas_distritos` | `idx_zonas_distritos_distrito (distrito_id)` | Cobertura por distrito |
| Gestión | `zonas_codigos_postales` | `uq_zcp (zona_id, distrito_id, codigo_postal)`, `idx_zcp_zona`, `idx_zcp_cp` | Cobertura postal |
| Gestión | `cotizaciones` | Índices por zona, tarifa, despacho, pedido y `(estado, vence_en)` de §3.1 | Conservación de instantáneas exactas; sin nueva API de consulta en este alcance |
| Gestión | `despachos` | `idx_despachos_estado (estado)`; `idx_despachos_pendientes (fecha_programada,creado_en,id)` parcial | Cola y fallidos |
| Gestión | `despachos` | `uq_despachos_pedido (pedido_id)` UNIQUE | Seguimiento e idempotencia |
| Gestión | `despachos` | `(asignacion_diaria_id_externa, secuencia_ruta)` | Asignación y reordenamiento |
| Gestión | `intentos_entrega` | `idx_intentos_entrega_despacho (despacho_id)`; `uq_intentos_entrega_propietario (id,despacho_id)` | Historial e integridad de incidencia |
| Gestión | `historial_estados_despacho` | `idx_historial_despacho (despacho_id,registrado_en,id)`; unicidad parcial del cierre V4 | Hitos públicos, auditoría y cierre único |
| Gestión | `eventos_salientes` | `(estado_envio, proximo_intento_en)` | Reintentos |
| Gestión | `liberaciones_capacidad` | `(estado, proximo_intento_en, bloqueada_hasta)` | Recuperación durable de liberaciones de ES-F04-03 |
| Operación | `asignaciones_diarias` | `idx_f06_jornadas_fecha (fecha_jornada,repartidor_id,abierta_en DESC)`; únicos por recurso activo de V4 | Jornada actual e historial |
| Operación | `reservas_capacidad` | `idx_f06_reservas_ocupacion (asignacion_diaria_id) WHERE estado='ACTIVA'`; único por despacho activo | Ocupación |
| Operación | `proyecciones_despacho` | `idx_f06_proyecciones_jornada (asignacion_diaria_id,estado)` | Ruta móvil y monitoreo |
| Operación | `eventos_procesados` | PK `event_id` | Deduplicación del consumidor RabbitMQ |
| Operación | `evidencias` | `idx_evidencias_despacho (despacho_id_externo)` | Consulta por despacho |
| Gestión | `claves_idempotencia` | `idx_claves_idempotencia_expira (expira_en)` | Búsqueda por vencimiento |

La unicidad de posición/jornada es una restricción `DEFERRABLE INITIALLY DEFERRED` desde V5, no el índice parcial inicial V2. El acceso por `(estado,fecha_programada)` y por `(estado,expira_en)` de evidencias son candidatos de optimización, no índices existentes en la línea base. Para cola, Gestión sí define `idx_despachos_pendientes (fecha_programada,creado_en,id) WHERE estado='PENDIENTE_ASIGNACION'`; para historial define `idx_historial_despacho (despacho_id,registrado_en,id)`. Los índices de comandos y geometrías se detallan en §§3.6–3.7. No se crean índices adicionales como parte de esta actualización documental.

---

## 7. Trazabilidad con las especificaciones

| Datos | Propietario | Origen o consumidores | Requisitos que soporta |
|---|---|---|---|
| `zonas`, `zonas_distritos`, `zonas_codigos_postales`, `tarifas_zona` | Gestión | F-01; F-02 y F-05 consumen por API | F-01 RF-01 a RF-04 |
| `distrito`, `geometrias_distrito`, `validaciones_geograficas`, `importaciones_geograficas`, `historico_geometrias` | Gestión | F-01 administra catálogo y mapas; los demás consumidores usan API | ES-F01-09 a ES-F01-16 |
| `cotizaciones` | Gestión | F-01 escribe antes de responder al canal; F-02 no depende del histórico | F-01 RF-03; ES-F01-06 |
| `despachos`, `intentos_entrega` | Gestión | F-02 y F-04; F-03 origina comandos | F-02, F-03 y F-04 |
| `historial_estados_despacho`, `eventos_salientes` | Gestión | RT-01 a RT-04 | Estados, seguimiento y eventos |
| `repartidores`, `furgonetas` | Operación | F-05 y F-03 | F-05 RF-01 a RF-09 |
| `asignaciones_diarias` | Operación | F-06 abre y cierra; F-03 consulta jornada activa | F-06 RF-01 a RF-05 |
| `liberaciones_capacidad` | Gestión | F-04 registra; procesador entrega por HTTP o, al activarse, publica en RabbitMQ | Recepción recuperable de ES-F04-03 |
| `reprogramaciones_despacho` | Gestión | F-04 registra; F-02 consulta condición de reprogramado | Resultado durable e idempotencia de ES-F04-04 |
| `reservas_capacidad` | Operación | F-02 consume por API; F-06 calcula ocupación | Asignación y ocupación |
| `proyecciones_despacho`, `evidencias` | Operación | F-03 | Ruta, transición y evidencia |
| `eventos_procesados` | Operación | Consumidor RabbitMQ de proyecciones y liberaciones | Deduplicación de mensajes internos |
| `asignaciones_despacho`, `reasignaciones_despacho`, `cancelaciones_despacho`, `resultados_secuencia_ruta` | Gestión | F-02 | Intenciones, cercos y recuperación durable |
| `comandos_configuracion` | Gestión | F-01 | Reintentos de configuración/importación |
| `claves_idempotencia` | Gestión | Usuarios y clientes técnicos | Reintentos seguros de operaciones canónicas |
| `comandos_repartidor`, `transferencias_capacidad` | Operación | F-03 y F-06; F-02 consume transferencia | Reintentos y resultados durables |
| `perfiles_flota`, `despachos_flota` | Operación | Adaptadores locales de flota | Compatibilidad de lectura y controles F-05/F-06 |

---

## 8. Datos que no se guardan

- **Datos comerciales del pedido** (montos, pagos): pertenecen a Ventas y Postventa. Gestión guarda `pedido_id` y la información logística necesaria; las instantáneas de cotización pueden conservar líneas y perfiles en `detalle`.
- **Credenciales, contraseñas y roles:** pertenecen a Seguridad y Usuarios; solo se guarda `id_usuario_seguridad`.
- **Stock y catálogo maestro de productos:** pertenecen a Productos y Ofertas. `cotizaciones.detalle` puede conservar el perfil utilizado como instantánea histórica del cálculo, sin mantener un maestro local ni reemplazar la API de G6.
- **Binarios de las fotografías y URL firmadas:** la foto vive en el bucket y la URL se genera en cada solicitud.
- **Ubicación del repartidor:** no se captura GPS.
- **Tokens, secretos y scopes:** se validan o configuran, pero no se persisten en las tablas de negocio.
- **Ocupación y estado operativo del repartidor:** se calculan en Operación desde reservas activas.
- **Relaciones JPA o claves foráneas entre microservicios:** se sustituyen por identificadores externos y APIs internas.

---

## 9. Triggers de actualización (`actualizado_en`)

`actualizado_en` no implica automáticamente la existencia de un trigger. La línea base inspeccionada declara:

| Persistencia | Tablas con trigger de actualización temporal | Origen |
|---|---|---|
| Gestión | `zonas`, `distrito`, `zonas_distritos`, `zona_conflictos_log`, `tarifas_zona`, `motivos_fallo`, `despachos`, `historial_estados_despacho`, `intentos_entrega`, `eventos_salientes` | V1; el trigger de motivos conserva el nombre histórico `trg_motivo_fallo_actualizado_en` después del cambio de nombre de tabla en V2 |
| Gestión | `cotizaciones`, `zonas_codigos_postales`, `liberaciones_capacidad` | V2 |
| Operación | `repartidores`, `furgonetas` | V1 |

Gestión `claves_idempotencia`/`parametros_configuracion` y Operación `auditoria_configuracion`/`parametros_configuracion` contienen marcas temporales sin un trigger de actualización propio en estas migraciones. Su escritura depende del adaptador correspondiente. Operación añade los triggers de integridad `trg_validar_jornada_flota`, `trg_validar_reserva_flota` y `trg_validar_proyeccion_flota` en V2; no son triggers de auditoría temporal.

## 10. Referencias de la actualización de F-01

- [cite: 1] [ES-F01-06: evidencia y antecedentes comunicados](../especificaciones/ES-F01-06-CotizarEnvioConProductos/evidence.md), actualización del 26/10/2026 basada en el SQL y la aclaración aportados por la persona responsable; comprobación contra base de datos pendiente.
- [cite: 2] [Contrato externo](../integraciones/api-contract.md), §§5.1, 5.2, 7.1 y 11.1; [F-01 RF-03](../funcionalidades/F-01-Gestor_ZonasGeograficas.md#rf-03-cotización-en-tiempo-real-para-canales-de-venta).
- [cite: 8] [Backend `develop`, commit `859c5c3`](https://github.com/Taller-SW-Web/G2-Despacho-Backend/tree/859c5c37abd6f9543c70d6c7f456b3d7d651435a): bandejas durables, emisor y migración V8 de Operación. RabbitMQ está integrado, pero su activación y verificación están pendientes.
- [cite: 9] Migraciones fijas de [Gestión V1–V13](https://github.com/Taller-SW-Web/G2-Despacho-Backend/tree/859c5c37abd6f9543c70d6c7f456b3d7d651435a/servicio-gestion-despachos/src/main/resources/db/migration) y [Operación V1–V8](https://github.com/Taller-SW-Web/G2-Despacho-Backend/tree/859c5c37abd6f9543c70d6c7f456b3d7d651435a/servicio-operacion-reparto/src/main/resources/db/migration), inspeccionadas localmente el 06/12/2026; `application.yaml` de ambos servicios para valores por defecto del entorno.

## 11. Correspondencia con Lucidchart y verificación física

La representación externa debe separar Gestión y Operación, incluir las tablas de negocio, comandos durables y soporte de §§3.1–3.7, y distinguir vistas, secuencias y Storage de tablas. Debe usar los nombres y tipos físicos del catálogo, no nombres JSON de la API: por ejemplo `pedido_id TEXT` en Gestión frente a `id_pedido VARCHAR(50)` en la proyección y `pedido_id UUID` opcional en cotizaciones. Esa diferencia se conserva mientras no exista una migración que la cambie.

Las FK compuestas de incidencia garantizan pertenencia al despacho; las referencias entre servicios y a Seguridad no se dibujan como FK. `evidencias.despacho_id_externo` tampoco tiene FK a la proyección. La tabla `eventos_procesados` es deduplicación con la limitación transaccional descrita, no un inbox fiable ya completado. Las restricciones de aplicación y los índices propuestos se anotan aparte de las restricciones físicas.

**Estado de sincronización:** no se encontró enlace ni exportación de Lucidchart en el repositorio. Esta revisión actualiza el modelo Markdown/Mermaid. La equivalencia con Lucidchart queda pendiente de registrar con URL, revisión y fecha; la equivalencia con una BD desplegada requiere comprobar historial de migraciones y catálogo físico. No se acredita ejecución SQL ni modificación de la herramienta externa.
