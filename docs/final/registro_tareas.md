# Registro de tareas y trazabilidad – Fase 4

"Autor" es quien produjo el contenido; "Integró" es quien revisó y fusionó. Las tareas no entregadas se marcan como **No entregada**. Las evidencias están en `docs/evidencias/fase4/` y en el espacio de Google Chat del equipo. Estado al 6/12/2026.

| Tarea | Autor | Recibida | Entregada | Cambio | Archivo | PR / commit | Resultado | Evidencia | Revisó |
|---|---|---|---|---|---|---|---|---|---|
| M1 | Melvin | 30/11 | 30/11 | Se mueven `optimizaciones.md` y `reporte_disponibilidad.md` a `docs/` y se eliminan los duplicados de la raíz | `docs/` | PR #34 | Fusionado; 4 checks en verde (run #104) | Captura del PR | Carlos |
| M2 | Melvin | 30/11 | 30/11 | Google Chat en `comunicacion.md`; `roles.md` con cuatro integrantes | `docs/comunicacion.md`, `docs/roles.md` | PR #34 | Fusionado | Captura del PR | Carlos |
| M4 | Melvin | 30/11 | 30/11 | Estructura `docs/final/` y `docs/evidencias/fase4/` | `docs/final/` | PR #35 | Fusionado; run #105 en verde | Captura del PR | Carlos |
| M6 a M8, M11 | Melvin | 2/12 | 3/12 | Manual de operación, diagrama de arquitectura final y registro de versiones | `docs/final/manual_operacion.md`, `docs/final/diagrama_arquitectura_cicd.png`, `docs/final/registro_versiones.md` | PR #42 y PR #43 (Vercel CLI 68.6.0); PR #50 (ordenamiento a `docs/final/`) | Fusionado | Captura de los PR; run #119 | Carlos |
| C1 | Carlos | 30/11 | 30/11 | Dominio de producción confirmado en Vercel (único dominio `cicd-cloud-app.vercel.app`, Production) | Vercel → Domains | — | Cumplido | Captura de Domains y de la página en línea (Google Chat, 30/11 22:06) | Melvin |
| C2 | Carlos | 30/11 | 30/11 | `health.json` con `version` 1.4.0; comprobado en producción (verificado de nuevo el 5/12) | `public/health.json` | PR "feat(fase4): agrega version 1.4.0" (número por confirmar) | Cumplido | Captura de `/health.json` con `"version": "1.4.0"` | Melvin |
| C3 | Carlos | 30/11 | 4/12 | Reporte de disponibilidad con ventanas A y B, incidente del 18/11 (1 min 10 s) y fuente UptimeRobot. Datos y fechas: Carlos; conciliación y redacción final: Melvin | `docs/reporte_disponibilidad.md` | PR #39 | Fusionado | Captura de Incidents y del dashboard | Melvin |
| C4 | Carlos | 30/11 | 3/12 | Prueba controlada de Instant Rollback en producción y restauración al despliegue del PR #38. Tiempos de build: 3 s (PR #31) y 2 s (PR #38); el cambio de dominio no se midió | Vercel → Deployments | PR #49 (capturas `fase4_c4_deploy_pr31.png` y `fase4_c4_deploy_pr38.png`) | Cumplido; PR fusionado por Carlos el 5/12 | Capturas de Deploy Logs | Melvin |
| C5 | Carlos | 30/11 | 5/12 | Revisión técnica del manual de operación | `docs/final/manual_operacion.md` | Comentario en PR #42 | Cumplido | Comentario en el PR | Melvin |
| C7 | Carlos | 30/11 | 4/12 | Reflexión individual final | `docs/final/reflexiones/reflexion_carlos.md` | Commit `1ad7106` | Fusionado en `dev` | Archivo en `dev` | Melvin |
| T-01 | Tamara | 30/11 | 1/12 | Comentario de cierre en el PR #20 (ya estaba cerrado) | PR #20 | PR #20 | Cumplido | Captura del PR #20 | Melvin |
| T-02 | Tamara | 30/11 | 1/12 | Registro de pruebas del commit `c6c7ce9` (16 pruebas, 6 suites, cobertura 100 %) | `docs/final/anexos/log_pruebas_c6c7ce9.md` | PR #45 | Fusionado el 4/12 | Archivo en `dev` | Melvin |
| T-03 | Tamara | 30/11 | 5/12 | Tabla de dependencias (`npm audit`): 1 crítica transitiva de desarrollo (`cross-spawn`) y 0 en producción (`npm audit --omit=dev`). Correcciones de formato en la rama del PR por el líder | `docs/final/informe_dependencias.md` | PR #52 | Fusionado el 6/12 | Archivo en `dev` | Melvin |
| T-05 | Tamara | 3/12 | 5/12 | Reflexión individual final | `docs/final/reflexiones/reflexion_tamara.md` | PR #48 | Fusionado el 5/12 | Mensaje "Entregada T-05" (5/12) | Melvin |
| Z-01 | Zuleima | 30/11 | 1/12 | Acuse de recibo en Google Chat | — | — | Cumplido | Mensaje "Confirmo de recibido" (1/12, 5:21 p. m.) | Melvin |
| Z-02 | Zuleima | 1/12 | 2/12 | Glosario técnico (contenido de Zuleima; dos rondas de corrección; formato y precisiones finales por el líder; revisión de contenido por Carlos) | `docs/final/glosario.md` | PR #41 | Fusionado | Mensaje "Entregada Z-02" (2/12, 7:23 p. m.) | Melvin |
| Z-03 | Zuleima | 3/12 | Noche del 5/12 y madrugada del 6/12 (fuera del plazo interno) | Actualización del checklist de entrega, presentada en tres PR | `docs/final/checklist_entrega.md` | PR #53, #56 y #57 | No fusionados: versiones antiguas de archivos, filas duplicadas y enlaces incorrectos. El líder dejó el checklist con los estados reales | Los tres PR cerrados | Melvin |
| Z-04 | Zuleima | 3/12 | No entregada | Revisión del manual con comentarios | PR del manual | — | No se encontró evidencia en el PR del manual al cierre | — | — |
| Z-05 | Zuleima | 3/12 | Madrugada del 6/12 (fuera del plazo interno) | Capturas de la Fase 4 en `docs/evidencias/fase4/` | `docs/evidencias/fase4/` | PR #55 | No fusionado: capturas de otras fases, datos personales de un compañero y nombres fuera del formato; cerrado sin fusionar | PR cerrado | Melvin |
| Z-06 | Zuleima | 3/12 | Noche del 5/12 (fuera del plazo interno) | Reflexión individual final; la ruta venía duplicada y la corrigió el líder | `docs/final/reflexiones/reflexion_zuleima.md` | PR #54 | Fusionado el 6/12 | Archivo en `dev` | Melvin |
| M3 | Melvin | 30/11 | 5/12 | README profesional del repositorio con diagrama, rollback y enlaces a `docs/final/` | `README.md` | PR de actualización del README | Fusionado | README en `dev` y `main` | Carlos |
| M9 | Melvin | 5/12 | 6/12 | Limpieza de ramas ya fusionadas y cierre de PR sin fusionar (#53, #55, #56, #57) | Ramas del repositorio | — | Cumplido | Lista de ramas | — |
| M10 | Melvin | 3/12 | 6/12 | Bitácora final y reflexión del líder | `docs/final/bitacora_final.md`, `docs/final/reflexiones/reflexion_melvin.md` | PR de bitácora y reflexión | Fusionado | Archivos en `dev` | — |
| M12 | Melvin y Tamara | 3/12 | 6/12 | Demo final en video, alojado en Google Drive | `docs/final/demo.md` | PR de `demo.md` | Cumplido | Enlace en `demo.md` | — |
| M13 | Melvin | 3/12 | Por separado | Coevaluación y autoevaluación del equipo (no se publican en el repositorio) | — | — | Se entregan por separado al tutor | — | — |
| M14 | Melvin | 6/12 | 6/12 | Congelación: `dev` fusionado en `main` y tag `v0.4.0` | `main` | PR #60; commit `e9bd846` | Cumplido | Página de Releases | Carlos |

## Reasignaciones
| Fecha | Tarea | De | A | Motivo | Acuerdo en Google Chat |
|---|---|---|---|---|---|
| 28/11 | Tareas del integrante retirado a solicitud del tutor | — | Melvin, Carlos, Tamara | Redistribución | Hilo del 28/11 |
