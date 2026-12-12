# Plan de ES-F03-09: Regularización manual de jornadas anteriores

**Responsable:** Max Rojas

## 1. Decisiones técnicas

- **DT-01.** La operación vive en el módulo `campo` de Operación (F-03) porque reutiliza la resolución de pendientes del cierre propio y del corte (`OperacionCampo.resolverPendientes`). F-06 sigue sin convertir pendientes por su cuenta (ES-F06-05).
- **DT-02.** `GestorJornadas.pendientesParaRegularizar` valida que la jornada esté activa y sea de un día anterior (`America/Bogota`); una jornada cerrada devuelve una lista vacía para que repetir sea idempotente.
- **DT-03.** Clave por despacho derivada de `regularizacion-gestor:{idJornada}` y del `idDespacho`; origen `MANUAL` y ejecutor igual al `sub` del gestor.
- **DT-04.** El cierre reutiliza `GestorJornadas.cerrar(id, gestor, "GESTOR_DESPACHO")`; el valor ya está permitido en `tipo_cierre`, por lo que no hay migración.
- **DT-05.** El Gateway ya enruta `/api/v1/jornadas/**` a Operación y la seguridad de Operación exige `GESTOR_DESPACHO` en esa familia; no hay cambios de Gateway.
- **DT-06.** El frontend añade `regularizarJornada` en `features/jornadas/api.ts`, el componente `ConfirmarRegularizacionJornada` y el botón del aviso. Verifica `idJornada`, `estado=CERRADA` y `cerradaEn` en la respuesta.

## 2. Incrementos

| ID | Resultado | Área |
|---|---|---|
| I-01 | Endpoint, servicio y pruebas unitarias y con PostgreSQL | Backend |
| I-02 | Botón, confirmación, prueba unitaria y E2E con API simulada | Frontend |
| I-03 | Prueba local con Docker Compose y la UI real | Integración |
