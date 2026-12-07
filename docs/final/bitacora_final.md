# Bitácora final – Fase 4: Cierre técnico y entrega profesional

Proyecto 11: CI/CD Cloud Económico para Aplicaciones Web · Grupo SN_#3 · ESIT.
Redacta: Melvin Juárez (Líder y Co-DevOps). Estado al 6/12/2026.

Esta bitácora resume el cierre del proyecto en orden cronológico, con el PR o la evidencia de cada hecho. El detalle por tarea está en [registro_tareas.md](registro_tareas.md) y las bitácoras individuales de fases anteriores están en `docs/`.

## 1. Contexto y organización

- Equipo de cuatro integrantes. Un quinto integrante dejó el equipo a solicitud del tutor y sus tareas se redistribuyeron entre Melvin, Carlos y Tamara (acuerdo del 28/11 en Google Chat).
- Comunicación oficial por Google Chat. Cada tarea tiene dueño, fecha, acuse de recibo y entrega con enlace al PR.
- Flujo de trabajo: `feature/*` → `dev` → `main`, con Pull Request y los cuatro checks obligatorios (Lint, Test Node 22, Test Node 24 y Build).
- Fecha de entrega oficial: 6/12/2026. Cierre interno previsto: 4/12/2026 (plazo de entregas individuales: 7:00 p. m. del 5/12).

## 2. Cronología

| Fecha | Actividad | Evidencia |
|---|---|---|
| 28/11 | Redistribución de tareas del integrante retirado. | Hilo de Google Chat; sección Reasignaciones del registro de tareas |
| 30/11 | Se publica la distribución de responsabilidades de la Fase 4 y las reglas de comunicación y trazabilidad. Se reorganizan `docs/`, se crean `docs/final/` y `docs/evidencias/fase4/` (M1, M2, M4). | PR #34 y #35; runs #104 y #105 en verde |
| 30/11 | Carlos confirma el dominio de producción único y la versión 1.4.0 en `/health.json` (C1, C2). | Capturas en Google Chat (30/11, 22:06) |
| 1/12 | Acuses de recibo del equipo. Tamara entrega T-01 y T-02. | Google Chat; registro de tareas |
| 2/12 | Zuleima entrega el glosario (Z-02); la primera versión describía otro proyecto y se corrige en dos rondas. | PR #41 |
| 3/12 | Manual de operación, diagrama final de arquitectura y registro de versiones (M6 a M8, M11). Se registra la Vercel CLI usada (68.6.0, run #119). | PR #42 y #43 |
| 3/12 | Carlos prueba el Instant Rollback de Vercel en producción (C4). | Capturas de Carlos |
| 4/12 | Reporte de disponibilidad con dos ventanas de cálculo y el incidente de 1 min 10 s (C3). Registro de las 16 pruebas del commit `c6c7ce9` (T-02). Glosario fusionado. Carlos sube su bitácora de las Fases 3 y 4 y su reflexión (C7). | PR #39, #45, #41, #47; commit `1ad7106` |
| 5/12 | Carlos revisa el manual (C5) y entrega los tiempos de despliegue de C4. Tamara entrega su reflexión (T-05) y el informe de dependencias (T-03). Se ordenan en `docs/final/` los archivos que habían quedado en la raíz. Se actualiza el README del repositorio. | PR #48, #49, #50, #52 |
| 5/12 a 6/12 | Zuleima entrega Z-03 y Z-06 después del plazo interno; se corrige la ruta de su reflexión y se fusiona. Los PR #53, #55, #56 y #57 se cierran sin fusionar por tener contenido desactualizado, datos personales o filas duplicadas. El líder deja el checklist y el índice de entregables con los estados reales. | PR #54; PR #53, #55, #56, #57 cerrados; checklist final |
| 6/12 | Se fusiona el informe de dependencias (T-03, PR #52). Se fusiona `dev` en `main` (PR #60); el código queda congelado en el commit `e9bd846`, que lleva el tag `v0.4.0`. Se actualizan el registro de versiones, el registro de tareas, el índice de entregables y el checklist con los estados reales. El video del demo se aloja en una carpeta de Google Drive. | PR #52 y #60; `demo.md` |

## 3. Decisiones del líder

1. **Subir el informe final una sola vez**, cuando estén todos los datos, para no dejar versiones intermedias en el repositorio.
2. **Reemplazar en lugar de acumular**: el reporte de disponibilidad y el checklist se reescribieron limpios en lugar de fusionar versiones con conflictos o filas repetidas.
3. **No fusionar un PR con contenido que reemplace archivos vigentes por versiones antiguas** (#53) ni con datos personales en las imágenes (#55).
4. **Rollback oficial con `git revert`**, que repite lint, pruebas, build y smoke test; Instant Rollback de Vercel como alternativa rápida, documentada en el manual.
5. **Registrar los hechos con fecha y hora** en el registro de tareas; lo no entregado a tiempo se marca como entregado fuera de plazo o no entregado.

## 4. Seguimiento de tareas del equipo

- **Carlos (Ingeniero Cloud):** C1 a C5 y C7 entregadas; los datos del incidente y los tiempos de despliegue de C4 se confirmaron con capturas de UptimeRobot y de Vercel. El PR #47 (bitácora) y el PR #49 (evidencias) quedaron fusionados.
- **Tamara (QA):** T-01, T-02, T-03 y T-05 entregadas. El informe de dependencias requirió correcciones de formato antes de fusionarse (PR #52).
- **Zuleima (Documentación):** Z-01 el 1/12; Z-02 (glosario) el 2/12 a las 7:23 p. m., con dos rondas de corrección y ajuste final de formato por el líder (PR #41). Z-03 se presentó en tres Pull Request (#53, #56 y #57) con versiones antiguas de archivos, filas duplicadas y enlaces incorrectos, por lo que se cerraron sin fusionar y el líder dejó el checklist con los estados reales. Z-05 (PR #55) contenía capturas de otras fases y datos personales de un compañero, y no se fusionó. Z-06 (reflexión) se entregó después del plazo interno (7:00 p. m. del 5/12), con la ruta del archivo duplicada, que corrigió el líder (PR #54). No se encontró evidencia de la revisión del manual con comentarios (Z-04) en el PR correspondiente.
- El tiempo de revisión y corrección recayó en el líder. La entrega oficial se cumple en la fecha prevista, aunque pudo prepararse antes.

## 5. Incidentes y correcciones propias

- Se informó que un PR seguía abierto cuando ya estaba fusionado (#42); se resolvió con un PR nuevo de un cambio (#43) y se avisó al equipo.
- Tres archivos de entrega (manual, registro de versiones y diagrama) quedaron en la raíz del repositorio por cómo se subió la carpeta; se movieron a `docs/final/` (PR #50).
- El PR #50 se fusionó sin checks: GitHub no los ejecuta en los cambios solo de documentación.
- Una captura con el número telefónico de un compañero apareció en un PR (#55); se cerró sin fusionar, se borró la rama y se avisó a la persona afectada.

## 6. Estado de entregables al 6/12/2026

| Entregable | Estado |
|---|---|
| Diagrama final de arquitectura | Listo (`diagrama_arquitectura_cicd.png`) |
| Manual de operación | Listo, revisado por Carlos (C5) |
| README profesional | Listo |
| Registro de versiones | Listo: `main` en `e9bd846` y tag `v0.4.0` |
| Informe de dependencias | Listo (PR #52) |
| Registro de las 16 pruebas | Listo |
| Glosario | Listo |
| Informe Profesional Final | Listo (`Informe_Profesional_Final_SN3.docx`) |
| Demo final | Video en Google Drive; enlace en `demo.md` |
| Tag `v0.4.0` | Listo (sobre `e9bd846`) |

## 7. Reflexiones individuales

- [Melvin](reflexiones/reflexion_melvin.md)
- [Carlos](reflexiones/reflexion_carlos.md)
- [Tamara](reflexiones/reflexion_tamara.md)
- [Zuleima](reflexiones/reflexion_zuleima.md)

La coevaluación y la autoevaluación del equipo se entregan por separado.
