# Evidencia de ES-F05-05: Vincular repartidor con Seguridad y Usuarios

**Estado:** Consulta de cuenta al vincular implementada y verificada localmente; CI del incremento, grant/recorrido con G7 real y aceptación humana pendientes. La evidencia anterior de CI conserva su alcance histórico.

**Responsable de verificación:** Rhamses; revisión humana pendiente.

**Identificación de la verificación:** commits de Git y registros EV.

## 1. Versión y entorno verificados

### Incremento: consultar G7 al vincular

- Autorizado por el usuario para una vinculación nueva, no para apertura de jornada ni entregas.
- Backend: base `65102d8`, rama `feature/f05-validar-usuario-seguridad`, cambios locales sin commit. Docs: base `58938e9`, rama `docs/f05-validar-usuario-seguridad`.
- Fuente G7 consumida: documentación local `4e4a964aa99000eb884b7da3e26cb487006a18f6`, `specs/contrato-api/openapi.yaml`, operación `obtenerUsuario` (SPEC-18), más controlador y DTO de servicio inspeccionados en el backend de G7. No se modifica el proveedor.
- `UsuarioSeguridadHttpTests`: token propio y scope exacto, reutilización del token, ID coincidente, roles vacíos, cuentas no activas, `404`, errores técnicos/de permiso, redirecciones, estructura inválida e identidad ajena. No conserva ni expone campos personales recibidos.
- `GestionFlotaHttpTests`: llamada sin transacción activa, repetición sin llamada adicional, fallo remoto sin escritura/auditoría y baja durante la consulta revalidada antes de confirmar. Las pruebas preexistentes de unicidad y rollback se conservan. Los fixtures de flota, acceso y esquemas heredados identifican la consulta G7 como doble.
- Doble local ampliado: emite `usuarios:leer` solo por petición explícita y token separado; consulta únicamente UUID de sus perfiles sintéticos. Un UUID desconocido no se fabrica como activo. Compilación y suite standalone aprobadas mediante Java 21; primera compilación corrigió dos errores del test (formulario y nombre de variable), sin omitir aserciones.
- Comando de Operación: `JAVA_HOME=/tmp/opencode/f02-jdk21 PATH=/tmp/opencode/f02-jdk21/bin:$PATH SPRING_FLYWAY_ENABLED=true ./mvnw spotless:apply clean verify`, con PostgreSQL/RabbitMQ desechables en Testcontainers. Repetición final aprobada: **162 pruebas, cero fallos, errores y omitidas**, BUILD SUCCESS el 09/12/2026 a las 22:57:49 Lima. Log temporal `/tmp/opencode/f05-seguridad-verify-final.log`. No se ejecutaron nuevamente Gestión/Gateway porque no se modifica su código.
- Emisor: `javac -d /tmp/opencode/f05-seguridad-local seguridad-local/src/EmisorSeguridadLocal.java seguridad-local/pruebas/EmisorSeguridadLocalPruebas.java` y `java -cp /tmp/opencode/f05-seguridad-local EmisorSeguridadLocalPruebas`, utilizando el mismo JDK 21: salida cero, «Pruebas del emisor local completadas».
- No se prueban cuentas reales, grant real, despliegues ni navegador. Sin migraciones nuevas, sin consulta a bases de G7, sin contraseñas transportadas. Los registros inferiores describen el alcance previo de vinculación exclusivamente local.
- Configuración Compose validada con `docker compose --env-file .env.example config --quiet`; `git diff --check` aprobado en ambos repositorios. Comprobados 327 enlaces locales existentes antes del último ajuste de UI, sin enlaces rotos.

- Fuente documental: `ES-F05-05-VincularRepartidorConSeguridad.md` en `f3849d9`; IDs conservados; cambios funcionales posteriores en EV-04 y [spec.md](./spec.md).
- Plan y UI: borradores de [plan.md](./plan.md) y [ui.md](./ui.md) preparados en esta migración.
- Código de referencia: frontend `9c7a99d`; backend `8f8282a`, referenciados en EV-02.
- Entorno de esta comprobación: archivos Markdown del repositorio de especificaciones; no se conectan bases ni despliegues.
- Datos: documentos y metadatos del código, sin credenciales ni datos reales de personas.
- Alcance efectivo: estructura SDD, conservación de CA, cobertura documental y enlaces. El resultado de esa revisión no acredita la ejecución de los criterios de negocio.

## 2. Cobertura de criterios

| Criterio | Tareas | Prueba o comprobación prevista | Registro | Resultado |
|---|---|---|---|---|
| CA-01 | T-01 a T-04 | Vinculación manual exitosa; contrastar el escenario de spec.md y sus efectos persistidos. | EV-03 | No ejecutado |
| CA-02 | T-01 a T-04 | Identificador de usuario inválido; contrastar el escenario de spec.md y sus efectos persistidos. | EV-03 | No ejecutado |
| CA-03 | T-01 a T-04 | Cuenta asociada a otro repartidor; contrastar el escenario de spec.md y sus efectos persistidos. | EV-03 | No ejecutado |
| CA-04 | T-01 a T-04 | Perfil inactivo; contrastar el escenario de spec.md y sus efectos persistidos. | EV-03 | No ejecutado |
| CA-05 | T-01 a T-04 | Repetición idempotente; contrastar el escenario de spec.md y sus efectos persistidos. | EV-03 | No ejecutado |
| CA-06 | T-01 a T-04 | Cambio de cuenta no permitido; contrastar el escenario de spec.md y sus efectos persistidos. | EV-03 | No ejecutado |
| CA-07 | T-01 a T-04 | Acceso sin permisos; contrastar el escenario de spec.md y sus efectos persistidos. | EV-03 | No ejecutado |
| CUI-01 | T-01, T-03, T-04 | Escenario de ui.md §7 | EV-03 | No ejecutado |
| CUI-02 | T-01, T-03, T-04 | Escenario de ui.md §7 | EV-03 | No ejecutado |
| CUI-03 | T-01, T-03, T-04 | Escenario de ui.md §7 | EV-03 | No ejecutado |
| CUI-04 | T-01, T-03, T-04 | Escenario de ui.md §7 | EV-03 | No ejecutado |
| CUI-05 | T-01, T-03, T-04 | Escenario de ui.md §7 | EV-03 | No ejecutado |
| CUI-06 | T-01, T-03, T-04 | Escenario de ui.md §7 | EV-03 | No ejecutado |

Los resultados de la matriz corresponden a esta migración. La implementación previa tiene pruebas referenciadas, pero no se asigna aprobación individual a un criterio sin contrastar su escenario y sus dependencias [cite: 1, 2].

## 3. Registros de verificación

### EV-01. Migración documental a SDD

- Fecha y herramienta: revisión documental de F-05, Codex; revisión humana de Rhamses pendiente.
- Tareas y criterios: soporte documental de T-01 a T-04; no es una prueba de los CA ni de los CUI.
- Revisión de origen: `f3849d9`; la revisión final se identifica en el historial de esta carpeta.
- Preparación: contrastar la plantilla histórica, las plantillas SDD y los ejemplos del repositorio.
- Comprobación: verificar los cinco archivos, sus títulos/secciones, enlaces, IDs y conservación literal del bloque de criterios original; verificar cobertura de CA/CUI en tareas y evidencia.
- Resultado esperado: ninguna especificación duplicada ni referencia activa a la ruta anterior; todos los criterios conservados y trazables.
- Resultado observado: revisión documental aprobada para las nueve carpetas: 45 archivos SDD, 47 criterios CA originales conservados literalmente, 54 criterios CUI con trazabilidad y 871 enlaces locales revisados, sin errores.
- Resultado de la comprobación: Aprobado, exclusivamente para la migración documental.
- Artefacto: [commit de migración 0cd3a78](https://github.com/Taller-SW-Web/G2-Despacho-Specs/commit/0cd3a78) y diff frente a `f3849d9`. La revisión comparó bloques CA, secciones de plantilla, tablas de cobertura y destinos/anclas de enlaces locales.
- Límite: no se ejecutan pruebas HTTP, UI, rendimiento ni integración desplegada.

### EV-02. Código y pruebas existentes como referencia

- Fuente frontend: [VinculacionRepartidor.tsx](https://github.com/Taller-SW-Web/G2-Despacho-Frontend/blob/9c7a99d/apps/despacho-administrativo/src/features/flota/VinculacionRepartidor.tsx), [adaptador API](https://github.com/Taller-SW-Web/G2-Despacho-Frontend/blob/9c7a99d/apps/despacho-administrativo/src/features/flota/api.ts) y [pruebas de páginas](https://github.com/Taller-SW-Web/G2-Despacho-Frontend/blob/9c7a99d/apps/despacho-administrativo/src/features/flota/PaginasFlota.test.tsx).
- Fuente backend: [GestorFlota](https://github.com/Taller-SW-Web/G2-Despacho-Backend/blob/8f8282a/servicio-operacion-reparto/src/main/java/com/modulodespacho/operacionreparto/servicio_operacion_reparto/flota/application/GestorFlota.java) y [GestionFlotaHttpTests](https://github.com/Taller-SW-Web/G2-Despacho-Backend/blob/8f8282a/servicio-operacion-reparto/src/test/java/com/modulodespacho/operacionreparto/servicio_operacion_reparto/GestionFlotaHttpTests.java).
- Registros previos del equipo: [evidencia frontend F-05](https://github.com/Taller-SW-Web/G2-Despacho-Frontend/blob/9c7a99d/docs/F-05-GestionRepartidoresFurgonetas.md) y [guía backend F-05](https://github.com/Taller-SW-Web/G2-Despacho-Backend/blob/8f8282a/docs/gestion-flota.md).
- Resultado observado: existen implementaciones y pruebas de referencia para `vincular`; no se repiten sus ejecuciones ni se trasladan sus totales a una aceptación automática de esta especificación.
- Dependencias: las pruebas de backend identifican el doble JWT; las de frontend pueden usar transporte simulado. No demuestran cuentas reales ni el recorrido publicado completo.
- Resultado por criterio: pendiente de contraste en EV-03.

### EV-03. Aceptación por criterio pendiente

- Responsable: Rhamses con Calidad; participación de los propietarios de dependencias según el plan.
- Tareas y criterios: T-01 a T-04; CA-01, CA-02, CA-03, CA-04, CA-05, CA-06, CA-07; CUI-01 a CUI-06.
- Preparación: revisar DT-01/02, identificar commit y entorno, usar datos sintéticos y comprobar permisos.
- Pasos: ejecutar la matriz del plan §6 y los escenarios UI §7; registrar cada caso, salida, efecto persistido y dependencia real o simulada.
- Resultado esperado: el definido por cada CA/CUI, después de revisar las divergencias en sus documentos propietarios.
- Resultado observado: no ejecutado durante la migración documental.
- Resultado de la comprobación: No ejecutado.
- Artefactos funcionales de esta revisión: pendientes.

### EV-04. Alineación con frontend y backend

- Alcance: revisión de las nueve ES-F05 y Operación §4.1 frente al código de flota. La revisión final queda identificada por los commits de esta entrega.
- Versiones de esta entrega: [frontend `1d688a5`](https://github.com/Taller-SW-Web/G2-Despacho-Frontend/commit/1d688a5) y [backend `cecda68`](https://github.com/Taller-SW-Web/G2-Despacho-Backend/commit/cecda68).
- Comprobación documental: 45 archivos SDD, 47 IDs CA, 54 CUI y 896 enlaces locales revisados sin errores. Se conservan los IDs; la redacción modificada se documenta a continuación.
- Cambio de requisitos: se mantienen los 47 IDs CA; ES-F05-01/05 sustituyen la provisión automática heredada por registro local y asociación manual acordada con Seguridad §8.4. ES-F05-02 usa los estados locales vigentes y ES-F05-09 aclara la rehabilitación. EV-01 describe exclusivamente la migración histórica anterior.
- Contrato: DTO, límites, errores, idempotencia, carga pendiente, cierre de jornadas vacías y traducción de estados centralizados en Operación §4.1 [cite: 3].
- Frontend: validación de precisión y rangos, filtros/página y acción de vinculación; pruebas de interacción con transporte simulado. Resultado: 51 pruebas F-05 aprobadas, verificación de tipos y construcción de ambas aplicaciones aprobadas. La guía frontend de EV-02 conserva el historial previo y registra esta revisión en su versión posterior.
- Backend: filtro de perfil activo/vinculado y respuesta de indisponibilidad; pruebas adicionales de flota y de acceso. Resultado: compilación de producción y pruebas aprobada; siete pruebas unitarias de seguridad y 23 del Gateway aprobadas sin Docker. Los dobles JDBC/JWT no acreditan la consulta real de perfiles; el filtro completo se comprueba en la suite PostgreSQL pendiente.
- Límite: las nuevas pruebas PostgreSQL, concurrencia, exportación de respuestas y medición local no se acreditan como ejecutadas en esta revisión. Docker quedó apagado por indicación del usuario. No se usa Supabase como sustituto para pruebas que limpian datos.
- Aceptación: la evidencia local no completa EV-03 ni certifica los 200 ms en Render, la revisión visual humana, cuentas reales de Seguridad o el recorrido F-03/F-06. Seguridad continúa sin despliegue disponible.

## 4. Uso de IA

| Trabajo | Herramienta y fecha | Entradas | Instrucción | Revisión humana |
|---|---|---|---|---|
| Migración y trazabilidad documental | Codex, revisión documental de F-05 | Fuente `f3849d9`, AGENTS.md, plantilla histórica, plantillas SDD, contratos, diseño y código de EV-02 | Migrar las nueve ES-F05 a carpetas SDD, conservando criterios y actualizando enlaces, con commits del usuario | Pendiente de Rhamses y del equipo |

La herramienta organiza y contrasta documentos; no se atribuye a una persona una revisión o prueba que no realizó.

## 5. Diferencias, fallos y pendientes

| Hallazgo | Criterios afectados | Impacto | Acción y responsable |
|---|---|---|---|
| Alineado con Operación §4.1: registro local, asociación manual de UUID y estados `PENDIENTE`/`VINCULADO`; sin creación automática de cuentas ni rol global de repartidor. Los efectos integrados en F-03/F-06 siguen pendientes. | Criterios de spec.md; integración pendiente | Aceptación completa pendiente | Rhamses coordina DT-01 con los propietarios |
| Contrato ampliado; aceptación integrada pendiente | CA-01, CA-02, CA-03, CA-04, CA-05, CA-06, CA-07 según la operación | El código no reemplaza el contrato | Rhamses y Arquitectura, DT-02 |
| Recorrido con dependencias reales pendiente de comprobar | CA-01, CA-02, CA-03, CA-04, CA-05, CA-06, CA-07; CUI-01 a CUI-06 | Un resultado con dobles no demuestra integración real | Calidad y propietarios externos, DT-03/04 |

## 6. Entrega y revisión

- Código de referencia: EV-02 conserva el historial previo; EV-04 registra la revisión que también ajusta frontend y backend en sus repositorios.
- Commit de migración documental: [0cd3a78](https://github.com/Taller-SW-Web/G2-Despacho-Specs/commit/0cd3a78); la verificación documental posterior se identifica en el historial de esta carpeta.
- Revisor humano y fecha: pendientes.
- Estado del alcance: parcial documental; aceptación funcional pendiente.
- Integraciones pendientes: las que exige cada criterio, con Seguridad y F-03/F-06 cuando corresponda; validar configuración y disponibilidad antes del recorrido completo.

## 7. Referencias

1. [Especificación](./spec.md) y [UI](./ui.md), criterios esperados [cite: 1].
2. [Plan](./plan.md) y [tareas](./tasks.md), incrementos y comprobaciones [cite: 2].
3. [Operación §4.1](../../integraciones/api-contract-operacion-reparto.md#41-repartidores-y-furgonetas) y [Seguridad §8.4](../../integraciones/api-contract.md#84-creación-y-vinculación-de-un-usuario-repartidor) [cite: 3].


<a id="ev-05-revision-f05-f06"></a>

## EV-05. Revisión de F-05 y F-06 (26/10/2026)

- Responsable actual: Kevin Rhamses Bohorquez. Base documental `03343ce`; frontend `39a361b`; cambio funcional backend `4163b80`, con conservación adicional de mediciones en `b81fc39`.
- Criterios contrastados: CA-01, CA-02, CA-03, CA-04, CA-05, CA-06, CA-07. Casos de `GestionFlotaHttpTests`: impideDuplicadosYVinculosCruzadosSinCrearCuentasGlobales; validaVinculacionManualSinAceptarCredencialesYConservaEstadoPendiente; exigeGestorEnTodasLasOperacionesDeCatalogo. Frontend: `PaginasFlota.test.tsx`, `SesionFlota.test.tsx` y los recorridos de repartidores/furgonetas en `pruebas/flota/flota.spec.ts`.
- Resultado: [CI backend](https://github.com/Taller-SW-Web/G2-Despacho-Backend/actions/runs/40419989916) aprobado, incluidas 119 pruebas de Operación con PostgreSQL temporal; [CI frontend](https://github.com/Taller-SW-Web/G2-Despacho-Frontend/actions/runs/40419367650) aprobado: 165 pruebas administrativas (Zonas excluida), 208 compartidas, 13 de repartidor, cuatro E2E F-02 y seis E2E F-05/F-06, además de tipos y compilación.
- Correcciones: invalidación de datos y formularios de F-05/F-06 al cambiar sesión; descarte de respuestas tardías. Los cierres de jornadas vacías por baja o retiro conservan auditoría propia, actor y estados anterior/nuevo, con reversión conjunta ante error y sin duplicación al repetir.
- Entorno y límites: PostgreSQL desechable en GitHub Actions; JWT identificados como dobles o emisor temporal. El navegador usa APIs simuladas. Docker Desktop local falló al iniciar; la ejecución completa local no se presenta como aprobada. No se modificaron Supabase, Render, Vercel ni migraciones aplicadas. Seguridad real, permisos de cuentas reales, SLA desplegado y aceptación humana siguen pendientes.
- Entrega: [PR frontend](https://github.com/Taller-SW-Web/G2-Despacho-Frontend/pull/17) y [PR backend](https://github.com/Taller-SW-Web/G2-Despacho-Backend/pull/19); [reporte común y trazabilidad](../ES-F06-01-AbrirJornada/evidencia/validacion.md#revision-f05-f06-2026-10-26). No se ha realizado el merge.
