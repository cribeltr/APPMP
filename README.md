# APPMP — Gestor PMP · Mantención Preventiva 2026

Aplicación web (un solo archivo, `index.html`) para gestionar el Programa de Mantención
Preventiva de equipos médicos críticos del Hospital Dr. Hernán Henríquez Aravena.

## Qué hace

- **Cargar y generar**: lee la planilla *Programación MP 2026* (hojas `PMP_2026` y
  `Registro_MP-2026`, encabezado en la fila 7) y genera un Excel con una fila por evento
  (hojas Eventos, Catalogos, Resumen, Correctivos, Pendientes, Tareas, Bitacora y Archivos),
  con desplegables y coloreado por estado.
- **Equipos**: inventario con estado actual calculado (Operativo / No operativo /
  En servicio técnico / Baja), filtros por columna estilo Excel y exportación.
- **Registrar**: búsqueda por N° de serie/inventario, ficha del equipo con historial,
  registro de mantenciones preventivas (valida que el mes esté programado), eventos
  correctivos y pendientes, con adjuntos a Google Drive.
- **Resumen mensual**: programadas, realizadas, reprogramadas, pendientes y otras por mes,
  con desglose clicable y exportación.
- **Pendientes**: gestión con triple foco (matriz de Eisenhower, Ivy Lee y "Cómete el sapo"),
  tareas y bitácora por pendiente.
- **Google Sheets**: sincronización bidireccional vía Apps Script (el script `Code.gs`
  está incluido en la pestaña Google Sheets de la propia app).
- **Utilidades PDF**: unir y separar PDF en el navegador.

## Reglas de negocio (PMP)

| Código | Significado |
|---|---|
| X / R / RA / PM | Programada / Reprogramada / Reprogramada de año anterior / Puesta en marcha |
| Si, Si-RA | MP realizada (del año / de año anterior) |
| C1–C8 | Causales de reprogramación |
| FS / No / NU / Baja | Fuera de servicio / No realizada / No ubicable / Baja |

- **C2 · C3 · C4**: sin nueva fecha; se registra en el mes real de reintegro.
- **C1 · C5 · C6 · C7 · C8**: reprogramar dentro de 30 días (mes origen mantiene X + causal,
  mes destino lleva R).

## Origen de esta versión

Fusión de dos archivos previos:

- `indexappsscript_10.html`: toda la lógica de negocio y la integración con Apps Script.
- `app_pmp.html`: el formato visual de referencia (sidebar tinta, IBM Plex Sans/Mono,
  tarjetas, chips de estado, topbar por sección), que esta versión aplica sobre la lógica
  existente.

### Correcciones aplicadas sobre la versión anterior

1. La fecha de ejecución de una MP ahora exige año **2026** (escribiéndola a mano se podía
   registrar contra un año equivocado).
2. El tipo de programa del mes se resuelve normalizando a mayúsculas (un código `x` en
   minúscula no mostraba su significado).
3. El Resumen mensual en pantalla agrega las columnas **Reprogramadas** y **Otras** (antes
   los totales no cuadraban con el Excel exportado).
4. La columna `#` de las tablas numera las filas visibles (antes mostraba el índice interno,
   con saltos al filtrar).
5. La fecha de la bitácora en "Gestionar pendiente" se inicializa con hoy y los campos se
   limpian al abrir (antes quedaban valores del uso anterior).
6. `esc()` escapa también comillas simples (robustez del HTML generado).
