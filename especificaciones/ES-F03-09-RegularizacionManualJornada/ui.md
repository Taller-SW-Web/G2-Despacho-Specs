# UI de ES-F03-09: Regularización manual de jornadas anteriores

**Aplicación:** administrativa, vista «Jornadas y monitoreo».

## UI-01. Aviso de jornadas anteriores

- Cada jornada con `pendientes=true` muestra el texto «Tiene despachos pendientes: regularízala para marcarlos como No intentado y cerrarla.», el botón «Ver jornada» y el botón «Regularizar y cerrar» (rojo, variante `light`).
- Etiqueta accesible: «Regularizar y cerrar jornada anterior de {repartidor} del {fecha}».
- Sin pendientes se conserva «Cerrar jornada» (ES-F06).
- Sin conexión o con datos desactualizados, los botones quedan deshabilitados.

## UI-02. Confirmación

- `ModalConfirmacion` (CR del sistema de diseño) con intención destructiva, título «Regularizar jornada» y botón «Regularizar y cerrar».
- Descripción con repartidor, placa y fecha, y una lista: los pendientes pasan a Fallido como No intentado; esos paquetes deben volver al centro; la jornada se cierra a nombre del gestor y no se puede deshacer.
- Estados: procesando, error con Problem Details y salida incierta con «Consultar estado».
- Éxito: notificación «Jornada regularizada y cerrada.» y nueva consulta del monitoreo.
