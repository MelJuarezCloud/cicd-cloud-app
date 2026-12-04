# Registro de tareas y trazabilidad – Fase 4

"Autor" es quien produjo el contenido; "Integró" es quien revisó y fusionó. Las tareas no entregadas se marcan como **No entregada**. Las evidencias están en `docs/evidencias/fase4/` y en el espacio de Google Chat del equipo.

| Tarea | Autor | Recibida | Entregada | Cambio | Archivo | PR / commit | Resultado | Evidencia | Revisó |
|---|---|---|---|---|---|---|---|---|---|
| M1 | Melvin | 30/11 | 30/11 | Se mueven `optimizaciones.md` y `reporte_disponibilidad.md` a `docs/` y se eliminan los duplicados de la raíz | `docs/` | PR #34 | Fusionado; 4 checks en verde (run #104) | Captura del PR | Carlos |
| M2 | Melvin | 30/11 | 30/11 | Google Chat en `comunicacion.md`; `roles.md` con cuatro integrantes | `docs/comunicacion.md`, `docs/roles.md` | PR #34 | Fusionado | Captura del PR | Carlos |
| M4 | Melvin | 30/11 | 30/11 | Estructura `docs/final/` y `docs/evidencias/fase4/` | `docs/final/` | PR #35 | Fusionado; run #105 en verde | Captura del PR | Carlos |
| C1 | Carlos | 30/11 | 30/11 | Dominio de producción confirmado en Vercel (único dominio `cicd-cloud-app.vercel.app`, Production) | Vercel → Domains | — | Cumplido | Captura de Domains y de la página en línea (Google Chat, 30/11 22:06) | Melvin |
| C2 | Carlos | 30/11 | 30/11 | `health.json` con `version` 1.4.0; comprobado en producción | `public/health.json` | PR "feat(fase4): agrega version 1.4.0" (número por confirmar) | Cumplido | Captura de `/health.json` con `"version": "1.4.0"` | Melvin |
| C3 | Carlos | 30/11 | Pendiente | Reporte de disponibilidad con ventana, minutos y fuente | `docs/reporte_disponibilidad.md` | — | En curso | Captura del dashboard (30/11 22:15) | — |
| T-01 | Tamara | 30/11 | 1/12 | Comentario de cierre en el PR #20 (ya estaba cerrado) | PR #20 | PR #20 | Cumplido | Captura del PR #20 | Melvin |
| T-02 | Tamara | 30/11 | 1/12 | Registro de pruebas del commit `c6c7ce9` (16/16, cobertura 100 %) | `docs/final/anexos/log_pruebas_c6c7ce9.md` | Commit `6d5a973` (número de PR por confirmar) | Fusionado en `dev`; falta incluir la línea `Tests: 16 passed, 16 total` | Captura del archivo en `dev` | Melvin |
| Z-01 | Zuleima | 30/11 | 1/12 | Acuse de recibo en Google Chat | — | — | Cumplido | Mensaje "Confirmo de recibido" (1/12, 5:21 p. m.) | Melvin |
| Z-02 | Zuleima | 1/12 | 2/12 | Glosario técnico | `docs/final/glosario.md` | PR #41 (según su mensaje; verificar el enlace) | Entregada; en revisión | Mensaje "Entregada Z-02" (2/12, 7:23 p. m.) | Melvin |

## Reasignaciones
| Fecha | Tarea | De | A | Motivo | Acuerdo en Google Chat |
|---|---|---|---|---|---|
| 28/11 | Tareas del integrante retirado a solicitud del tutor | — | Melvin, Carlos, Tamara | Redistribución | Hilo del 28/11 |
