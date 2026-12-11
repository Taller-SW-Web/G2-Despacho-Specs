# Ejecución local de documentación OpenAPI y Scalar — 11/12/2026

## 1. Alcance y revisiones

- Backend: rama local `chore/documentacion-scalar-contratos`, creada desde `develop` en `42a02ad`.
- Specs: rama local `docs/documentacion-scalar-contratos`, creada desde `main` en `7038b67`.
- El cambio previo de Swagger UI a Scalar está en `0f9ad26`, del 05/12/2026. Este incremento organiza y precisa el OpenAPI que consume Scalar.
- La ejecución conserva el Gateway: código, configuración, rutas, seguridad y CORS. No se despliega ni se integra la rama.
- Entorno: Linux, Java Temurin 21.0.9 y Docker 29.10.1. PostgreSQL 17.11 y PostGIS `postgis/postgis:17-3.6` desechables mediante Testcontainers. Los destinos de proveedores de las pruebas documentales son locales inactivos; el decodificador JWT es un doble identificado.

## 2. Estado por frente

| Frente | Resultado local | Trabajo pendiente |
|---|---|---|
| Scalar/OpenAPI | Selector por consumidor, etiquetas, servidores, esquemas explícitos y pruebas de habilitación | Navegador y publicación en el entorno efectivo |
| Separación de API interna | Excluida de documentos públicos, incluidos sus modelos exclusivos; grupo interno optativo | Comprobar restricción de red en la instancia que vaya a habilitar el perfil |
| Contratos | Documentos generados y diferencias registradas en sus contratos propietarios | Contraste exhaustivo de todas las propiedades, ejemplos, errores y respuestas por operación |
| Datos | Migraciones reconstruidas; 26 tablas de Gestión y 11 de Operación; exportación de columnas e índices | Catálogo físico, historial y permisos del entorno desplegado; Lucidchart |
| Contexto y contenedores | Referencias documentales actualizadas para Scalar | Acceso y actualización real de IcePanel; comparación con despliegue |
| RabbitMQ | Preparación técnica y escenarios de cierre en §6 | Implementación y pruebas de garantías antes de activar |

## 3. Documentos generados y comprobaciones

| Servicio / documento | Operaciones | Comprobación |
|---|---:|---|
| Gestión general | 36 | Solo operaciones públicas; servidor Gateway |
| Gestión administración | 32 | Incluye simulación y operaciones administrativas; excluye creación de Ventas |
| Gestión integraciones | 4 | Cotización, seguimiento, creación y cancelación de Ventas |
| Gestión interna | 2 | Servidor de Gestión; solo perfil interno |
| Operación general | 27 | Solo operaciones públicas; servidor Gateway |
| Operación administración | 16 | Flota, jornadas, capacidad y lectura de evidencia |
| Operación repartidor | 12 | Campo, contexto de jornada y evidencias |
| Operación interna | 5 | Servidor de Operación; solo perfil interno |

La autorización de lectura de evidencia aparece para ambos consumidores; se cuenta una sola vez en el documento general. En total se generan 70 operaciones distintas entre los dos servicios, incluidas las siete internas.

`DocumentacionOpenApiTests` usa controladores reales, no el perfil reducido `integracion-local`. Comprueba:

- Separación por consumidor y ausencia de rutas internas en documentos públicos.
- Exclusión de modelos exclusivamente internos del documento general.
- Clasificación por operación: creación frente a simulación; contexto F-06 frente a cierre F-03.
- Servidor público del Gateway y servidor interno del proveedor.
- Cuerpos explícitos de recepción, programación y geografía; filtros que se validan mediante `MultiValueMap`.
- Geografía distingue la colección de entrada (1–100 entidades) de las consultas e informes, que admiten colecciones vacías y geometría nula. Los campos anulables programáticos se expresan mediante tipos de OpenAPI 3.1.
- `201`/`Location`, `202` de recepción, `204` sin cuerpo y errores de autenticación Problem Details.
- Referencias locales `$ref` resolubles en todos los documentos generados.
- Scalar con selector, JSON/YAML accesibles al habilitarlos y acceso bloqueado al deshabilitarlos.
- Las APIs de negocio siguen rechazando solicitudes sin token.
- Aplicación local de Flyway V1–V13 y V1–V8 y cantidad documentada de tablas, sin contar `flyway_schema_history`.

### 3.1. Artefactos reproducibles

Cada servicio genera `target/openapi/` durante sus pruebas documentales:

- `gestion-publica.json`, `gestion-administracion.json`, `gestion-integraciones.json`, `gestion-interna.json`.
- `operacion-publica.json`, `operacion-administracion.json`, `operacion-repartidor.json`, `operacion-interna.json`.
- `gestion-esquema-local.json` y `operacion-esquema-local.json`: tablas, columnas, nulabilidad e índices de las bases desechables.

Estos archivos son resultados de pruebas, no nuevas fuentes canónicas ni una copia de datos de producción. `clean` los elimina y la suite los regenera.

### 3.2. Comandos y resultados

| Comprobación | Estado |
|---|---|
| Pruebas documentales de Gestión | 7 pruebas aprobadas, incluidas en la suite completa |
| Pruebas documentales de Operación | 5 pruebas aprobadas, incluidas en la suite completa |
| `SPRING_FLYWAY_ENABLED=true ./mvnw clean verify` en Gestión | `BUILD SUCCESS`: 332 pruebas, 0 fallos, 0 errores y 0 omitidas |
| `SPRING_FLYWAY_ENABLED=true ./mvnw clean verify` en Operación | `BUILD SUCCESS`: 158 pruebas, 0 fallos, 0 errores y 0 omitidas |
| `spotless:check` sobre los archivos Java modificados | Aprobado en ambos servicios |
| Patrones JSON Schema en ECMAScript mediante Node | 8 documentos y 49 patrones válidos |
| Enlaces locales añadidos en Markdown | 22 enlaces comprobados; 0 rotos |
| `git diff --check` en Backend y Specs | Aprobado |
| `git diff --exit-code develop -- api-gateway` | Código de salida 0: sin diferencias |

En esta máquina las suites completas necesitan `SPRING_FLYWAY_ENABLED=true` porque la configuración local de Gestión deshabilita Flyway. Testcontainers sigue siendo el propietario de la conexión; el flag no autoriza probar sobre una base persistente. No se modifica el `.env`.

Los logs finales locales se conservaron en `/tmp/opencode/scalar-gestion-cierre-final.log` y `/tmp/opencode/scalar-operacion-verificacion.log`; los resultados estructurados están en `target/surefire-reports/` de cada servicio. Los 490 casos incluyen las regresiones existentes, incluidas las de mensajería con broker desechable; no acreditan el cierre de las garantías pendientes de RabbitMQ.

## 4. Diferencias contractuales y contratiempos

### 4.1. Detalle general de despacho

La ruta contractual `GET /api/v1/despachos/{idDespacho}` sigue sin mapping. El contrato declara el propósito «detalle e historial», pero no define su respuesta completa ni el tratamiento de todos los estados. No se inventó una respuesta ni se presentó la ruta como implementada. La creación continúa mostrando su `Location` real, con la diferencia señalada en documentación. Cierre pendiente en el [contrato de Gestión §2.2](../integraciones/api-contract-gestion-despachos.md#22-diferencias-identificadas-en-la-revisión) [cite: 1].

### 4.2. Catálogo público de motivos

El requisito vigente admite gestor o perfil local autorizado; Gestión exige gestor y Operación dispone de un adaptador de campo que valida su propio perfil. La diferencia queda visible en OpenAPI y en el contrato. Resolverla requiere definir cómo Gestión acredita ese perfil mediante API, o acordar una precisión contractual; no consultar tablas de Operación ni relajar el acceso a todos los usuarios autenticados [cite: 1].

### 4.3. Preparación de las pruebas

- El primer arranque de la prueba documental de Operación falló porque su cliente técnico exige URL de Seguridad incluso sin ejecutar negocio. Se estableció un destino local inactivo en la configuración de prueba y se conservó el doble del decodificador JWT. La ejecución dirigida posterior pasó.
- Se detectaron posibles colisiones de nombres de esquema: solicitudes/respuestas anidadas llamadas `Solicitud`/`Respuesta` y destinos de cotización frente a despacho. Se asignaron nombres OpenAPI específicos sin alterar los JSON de negocio.
- La generación desde `integracion-local` no representa los controladores de producción; la nueva suite utiliza estos últimos con bases temporales.
- Los orígenes de documentación fuera de los ya admitidos por el Gateway pueden limitar la ejecución desde navegador. Se verificará el entorno usando la configuración vigente; el Gateway queda fuera del cambio.
- Una ejecución intermedia detectó una anotación de tamaño de arreglo utilizada en `@Schema` en vez de `@ArraySchema`; se corrigió y la suite final compiló y pasó.
- La revisión de las respuestas geográficas detectó que los esquemas de entrada no podían reutilizarse para salidas vacías o con geometría nula. Se separaron y una prueba detectó que el serializador OpenAPI 3.1 descartaba `type("null")` en un esquema genérico. Se corrigió con `types(...)`, conservando la aserción de nulabilidad; la ejecución dirigida y la suite completa posterior pasaron.

## 5. Cierre externo de arquitectura y datos

Para IcePanel se necesitan URL y acceso al modelo. El contexto debe conservar un sistema Despacho, dos actores y cinco sistemas externos. Contenedores debe identificar dos frontends, Gateway, dos microservicios, persistencias separadas, Storage y broker con estado efectivo. Registrar revisión y fecha tras editar y comparar [cite: 2].

Para Lucidchart se necesitan URL y acceso al diagrama. El catálogo local exportado permite preparar la comparación, pero no sustituye una lectura del entorno desplegado. Se deben contrastar Flyway, restricciones, índices, vistas, funciones, triggers y permisos, además de verificar credenciales distintas y aislamiento por servicio [cite: 3].

No hay enlaces ni exportaciones de IcePanel/Lucidchart en las fuentes revisadas. No se accedió a bases compartidas ni a paneles de despliegue. Por ello estos cierres permanecen pendientes.

## 6. Preparación de la entrega independiente de RabbitMQ

HTTP recuperable continúa como línea base; el flag del transporte no se activa. Esta preparación no atribuye correcciones de mensajería al incremento documental.

| Incremento técnico | Solución a desarrollar | Evidencia exigible |
|---|---|---|
| Efecto y deduplicación | Una transacción local en Operación para marcador y dominio; rollback conjunto | Fallo después del marcador y después de la escritura de dominio, seguido de reentrega |
| ACK | Listener confirma después del retorno de la transacción ya confirmada | Error de commit no produce ACK; reinicio anterior al ACK no duplica efecto |
| Publicación sin destino | Publicación obligatoria y tratamiento de `basic.return`, además de publisher confirm | Exchange existente sin binding no marca `ENVIADO` |
| Validación | Sobre coherente, UUID v4, tipo/versión, igualdad de identidades y DTO validado | Payload inválido o identidad incoherente no escribe dominio ni deduplicación |
| Reintento | Distinguir errores transitorios de definitivos; intentos limitados y DLQ recuperable | Caída temporal recuperada; mensaje inválido aislado sin bucle infinito |
| Confirmación del efecto | Gestión conserva `PENDIENTE` hasta comprobar `LIBERADA`; definir confirmación durable o conciliación | Confirm del broker por sí solo nunca muestra capacidad liberada |
| Retorno a HTTP | Inventariar pendientes, enviados, colas y DLQ y conciliar por identidad estable | Cambio de transporte con trabajo ya publicado no pierde ni duplica efecto |
| Operación del broker | TLS, permisos mínimos, migración V8, métricas y procedimiento de recuperación | Verificación del entorno identificado y prueba de indisponibilidad/reinicio |

La confirmación durable del efecto requiere concretar su mecanismo en el [contrato externo §3.6](../integraciones/api-contract.md#36-mensajería-interna-con-rabbitmq), sin crear un contrato paralelo. Una nueva topología o una operación de conciliación se definirá allí antes de implementarla. Estas tareas no dependen de cambiar el Gateway [cite: 4].

## 7. Referencias

- [cite: 1] [Contrato de Gestión](../integraciones/api-contract-gestion-despachos.md), clasificación, diferencias y generación local.
- [cite: 2] [C4 de contexto](../arquitectura/c4-contexto.md#7-correspondencia-con-icepanel) y [contenedores](../arquitectura/c4-contenedores.md#10-correspondencia-con-icepanel).
- [cite: 3] [Modelo de datos](../arquitectura/modelo-datos.md#14-línea-base-física-y-alcance-de-la-comprobación).
- [cite: 4] [Garantías de RabbitMQ](../integraciones/api-contract.md#36-mensajería-interna-con-rabbitmq) y [justificación arquitectónica](../arquitectura/c4-contenedores.md#43-evaluación-del-uso-actual-de-rabbitmq).
