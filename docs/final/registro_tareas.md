# Registro de tareas y trazabilidad – Fase 4

"Autor" es quien produjo el contenido; "Integró" es quien revisó y fusionó. Las tareas no entregadas se marcan como **No entregada**. Las evidencias están en `docs/evidencias/fase4/` y en el espacio de Google Chat del equipo. Estado al 5/12/2026.

| Tarea | Autor | Recibida | Entregada | Cambio | Archivo | PR / commit | Resultado | Evidencia | Revisó |
|---|---|---|---|---|---|---|---|---|---|
| M1 | Melvin | 30/11 | 30/11 | Se mueven `optimizaciones.md` y `reporte_disponibilidad.md` a `docs/` y se eliminan los duplicados de la raíz | `docs/` | PR #34 | Fusionado; 4 checks en verde (run #104) | Captura del PR | Carlos |
| M2 | Melvin | 30/11 | 30/11 | Google Chat en `comunicacion.md`; `roles.md` con cuatro integrantes | `docs/comunicacion.md`, `docs/roles.md` | PR #34 | Fusionado | Captura del PR | Carlos |
| M4 | Melvin | 30/11 | 30/11 | Estructura `docs/final/` y `docs/evidencias/fase4/` | `docs/final/` | PR #35 | Fusionado; run #105 en verde | Captura del PR | Carlos |
| M6 a M8, M11 | Melvin | 2/12 | 3/12 | Manual de operación, diagrama de arquitectura final y registro de versiones | `docs/final/manual_operacion.md`, `docs/final/diagrama_arquitectura_cicd.png`, `docs/final/registro_versiones.md` | PR #42 y PR #43 (Vercel CLI 68.6.0); PR de ordenamiento a `docs/final/` (número por confirmar) | Fusionado | Captura de los PR; run #119 | Carlos |
| C1 | Carlos | 30/11 | 30/11 | Dominio de producción confirmado en Vercel (único dominio `cicd-cloud-app.vercel.app`, Production) | Vercel → Domains | — | Cumplido | Captura de Domains y de la página en línea (Google Chat, 30/11 22:06) | Melvin |
| C2 | Carlos | 30/11 | 30/11 | `health.json` con `version` 1.4.0; comprobado en producción (verificado de nuevo el 5/12) | `public/health.json` | PR "feat(fase4): agrega version 1.4.0" (número por confirmar) | Cumplido | Captura de `/health.json` con `"version": "1.4.0"` | Melvin |
| C3 | Carlos | 30/11 | 4/12 | Reporte de disponibilidad con ventanas A y B, incidente del 18/11 (1 min 10 s) y fuente UptimeRobot. Datos y fechas: Carlos; conciliación y redacción final: Melvin | `docs/reporte_disponibilidad.md` | PR #39 | Fusionado | Captura de Incidents y del dashboard | Melvin |
| C4 | Carlos | 30/11 | 3/12 | Prueba controlada de Instant Rollback en producción y restauración al despliegue del PR #38. Tiempos de build: 3 s (PR #31) y 2 s (PR #38); el cambio de dominio no se midió | Vercel → Deployments | PR con capturas `fase4_c4_deploy_pr31.png` y `fase4_c4_deploy_pr38.png` (número por confirmar) | Cumplido | Capturas de Deploy Logs | Melvin |
| C5 | Carlos | 30/11 | 5/12 | Revisión técnica del manual de operación | `docs/final/manual_operacion.md` | Comentario en PR #42 | Cumplido | Comentario en el PR | Melvin |
| C7 | Carlos | 30/11 | 4/12 | Reflexión individual final | `docs/final/reflexiones/reflexion_carlos.md` | Commit `1ad7106` | Fusionado en `dev` | Archivo en `dev` | Melvin |
| T-01 | Tamara | 30/11 | 1/12 | Comentario de cierre en el PR #20 (ya estaba cerrado) | PR #20 | PR #20 | Cumplido | Captura del PR #20 | Melvin |
| T-02 | Tamara | 30/11 | 1/12 | Registro de pruebas del commit `c6c7ce9` (16 pruebas, 6 suites, cobertura 100 %) | `docs/final/anexos/log_pruebas_c6c7ce9.md` | PR #45 | Fusionado el 4/12 | Archivo en `dev` | Melvin |
| T-03 | Tamara | 30/11 | Pendiente | Tabla de dependencias (`npm audit`) | `docs/final/informe_dependencias.md` | Por confirmar | En revisión | — | — |
| T-05 | Tamara | 3/12 | 5/12 | Reflexión individual final | `docs/final/reflexiones/reflexion_tamara.md` | PR #48 | En revisión | Mensaje "Entregada T-05" (5/12) | Melvin |
| Z-01 | Zuleima | 30/11 | 1/12 | Acuse de recibo en Google Chat | — | — | Cumplido | Mensaje "Confirmo de recibido" (1/12, 5:21 p. m.) | Melvin |
| Z-02 | Zuleima | 1/12 | 2/12 | Glosario técnico (contenido de Zuleima; formato y precisiones finales por el líder; revisión de contenido por Carlos) | `docs/final/glosario.md` | PR #41 | Fusionado | Mensaje "Entregada Z-02" (2/12, 7:23 p. m.) | Melvin |
| Z-03 | Zuleima | 3/12 | En curso | Actualización del checklist de entrega (enlace del glosario) | `docs/final/checklist_entrega.md` | Rama `docs/final/checklist_entrega.md`; PR por abrir | En curso | — | — |
| Z-04 | Zuleima | 3/12 | Pendiente | Revisión del manual con comentarios | PR del manual | — | Pendiente | — | — |
| Z-05 | Zuleima | 3/12 | Pendiente | Capturas de la Fase 4 en `docs/evidencias/fase4/` | `docs/evidencias/fase4/` | — | Pendiente | — | — |
| Z-06 | Zuleima | 3/12 | Pendiente | Reflexión individual final | `docs/final/reflexiones/reflexion_zuleima.md` | — | Pendiente | — | — |

## Reasignaciones
| Fecha | Tarea | De | A | Motivo | Acuerdo en Google Chat |
|---|---|---|---|---|---|
| 28/11 | Tareas del integrante retirado a solicitud del tutor | — | Melvin, Carlos, Tamara | Redistribución | Hilo del 28/11 |
