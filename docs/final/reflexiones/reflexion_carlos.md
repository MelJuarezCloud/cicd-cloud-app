# Reflexión Individual – Fase 4 (C7)

* **Integrante:** Carlos Armando Martínez Chicas (`@cam2023`)
* **Rol asignado:** Gestión de Despliegues en Vercel, Configuración de Secretos en GitHub Actions y Monitoreo de Disponibilidad.

## Aprendizajes y experiencia en el rol

Durante el desarrollo y cierre de este proyecto asumí la administración de los entornos de despliegue en Vercel (`cicd-cloud-app.vercel.app`), la gestión de variables y secretos del pipeline en GitHub Actions (`VERCEL_TOKEN`, `VERCEL_ORG_ID`, `VERCEL_PROJECT_ID`, `SITE_URL`) y el monitoreo continuo de disponibilidad externa en UptimeRobot sobre el endpoint `/health.json`.

El principal reto técnico consistió en validar los límites operativos del plan Hobby de Vercel frente a las reversiones directas en producción, comprobando que la estrategia más segura y trazable para nuestro flujo es ejecutar `git revert` mediante Pull Request para que cada cambio vuelva a pasar por las etapas de lint, pruebas unitarias, build y smoke test. Asimismo, la conciliación de las métricas de disponibilidad en UptimeRobot reforzó la importancia de auditar ventanas exactas de tiempo e incidentes iniciales antes de reportar indicadores de nivel de servicio.

A nivel colaborativo, trabajar bajo reglas estrictas de protección de ramas (`dev` y `main`), Conventional Commits y revisiones cruzadas en Pull Requests me permitió consolidar buenas prácticas reales de integración y entrega continua en equipo.