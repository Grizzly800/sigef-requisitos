# sigef-requisitos

Repositorio de control de versiones de los requisitos del Sistema Integrado de Gestión Farmacéutica (SIGEF) de FarmaSalud.
Curso: Ingeniería de Requisitos (RA4), Universidad Señor de Sipán.

## Contenido
- `requisitos.csv`: catálogo de los 63 requisitos con prioridad, fuente y criterio de aceptación.
- `hallazgos.csv`: hallazgos H-01 a H-22 de la inspección del ERS v2.0.
- `trazabilidad.csv` y `trazabilidad_backward.csv`: matrices forward y backward.
- `casos_prueba.csv`: 69 casos de prueba derivados de los requisitos.
- `SIGEF.reqif`: modelo de intercambio ReqIF 1.2.
- `cambios/SC-01.md` a `SC-06.md`: solicitudes de cambio con su evaluación de impacto.

## Versiones (etiquetas)
- `v2.0`: línea base del ERS/SRS entregado en el RA3.
- `v2.1`: correcciones de la inspección (H-01 a H-17).
- `v3.0`: línea base final del RA4 (SC-01 a SC-05 aprobadas; SC-06 rechazada).

Para ver los cambios entre versiones: `git diff v2.0 v3.0` o `git diff v2.1 v3.0 -- requisitos.csv`.
