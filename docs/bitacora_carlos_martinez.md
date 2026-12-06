
# Bitácora de Trabajo Individual - Fases 1 a 4

- **Estudiante:** Carlos Armando Martínez Chicas
- **Rol:** Cloud Engineer Jr. (Responsable de Infraestructura, Despliegues en Vercel, Automatización en GitHub Actions y Monitoreo de Disponibilidad)
- **Proyecto:** CI/CD Cloud Económico para Aplicaciones Web (Grupo SN #3)
- **Rama de trabajo:** `dev`

---

## ⏳ Línea de Tiempo del Proyecto y Actividades

### **Fase 1: Análisis y Diseño**

- **Actividad 1: Análisis de Dependencias y Justificación de Herramientas**
- *Descripción:* Investigación y documentación comparativa de las herramientas seleccionadas para el pipeline (Git/GitHub, GitHub Actions vs. Jenkins, Vercel vs. AWS EC2).
- *Entregable:* Sección de dependencias e infraestructura en `/docs/analisis_cicd.md`.
- *Estado:* Completado.


- **Actividad 2: Análisis de Cuotas y Riesgos del Free Tier**
- *Descripción:* Evaluación de restricciones técnicas en el plan gratuito. Se precisó que el límite de 2,000 minutos mensuales de GitHub Actions aplica únicamente a repositorios privados; al ser un repositorio público, se dispone de ejecución ilimitada en runners alojados por GitHub.
- *Entregable:* Sección de matriz de riesgos e infraestructura en `/docs/analisis_cicd.md`.
- *Estado:* Completado.


- **Actividad 3: Limpieza y Normalización del Repositorio**
- *Descripción:* Resolución de redundancias en la estructura de carpetas y corrección del archivo de entorno `.env.example`.
- *Entregable:* Repositorio estructurado y sincronizado en la rama `dev`.
- *Estado:* Completado.



### **Fase 2: Construcción, Automatización y Despliegue**

- **Actividad 4: Configuración de la Infraestructura en Vercel**
- *Descripción:* Vinculación inicial del repositorio con Vercel y ejecución del despliegue base.
- *Entregable:* Proyecto registrado y vinculado en Vercel.
- *Estado:* Completado.


- **Actividad 5: Gestión Segura de Credenciales y Secretos de Repositorio**
- *Descripción:* Configuración cifrada de secretos (`VERCEL_TOKEN`, `VERCEL_ORG_ID`, `VERCEL_PROJECT_ID`) en GitHub Actions.
- *Entregable:* Credenciales y variables de entorno configuradas.
- *Estado:* Completado.


- **Actividad 6: Construcción y Optimización del Workflow (`main.yml`)**
- *Descripción:* Reestructuración del pipeline modular de 5 jobs (`lint`, `test`, `build`, `deploy-dev`, `deploy-prod`) con estrategias de caché y reintentos.
- *Entregable:* Workflow funcional en `.github/workflows/main.yml`.
- *Estado:* Completado.


- **Actividad 7: Validación de Despliegue Continuo en Entorno Preview**
- *Descripción:* Ejecución exitosa del pipeline (run #50) validando la previsualización automática.
- *Entregable:* Despliegue a Preview funcional en GitHub Actions.
- *Estado:* Completado.


- **Actividad 8: Diagnóstico y Resolución de Bloqueos de Despliegue (`Deployment Blocked`)**
- *Descripción:* Desacoplamiento de webhooks nativos de Vercel y centralización del despliegue mediante GitHub Actions CLI (`--prebuilt`).
- *Entregable:* Despliegues canalizados 100% por GitHub Actions.
- *Estado:* Completado.


- **Actividad 9: Desactivación de Vercel Authentication (Deployment Protection)**
- *Descripción:* Ajustes de visibilidad para permitir el acceso público a las URLs de previsualización sin autenticación obligatoria.
- *Entregable:* Vistas previas accesibles para revisión.
- *Estado:* Completado.



### **Fase 3: Pruebas Avanzadas, Monitoreo y Verificación**

- **Actividad 10: Validación de Escenarios de CI/CD y Pruebas en Paralelo**
- *Descripción:* Ejecución y validación manual (`workflow_dispatch`) de los escenarios de integración continua sobre la rama `dev`, abarcando validación de reglas de estilo mediante ESLint y ejecución de pruebas unitarias automatizadas con Jest en paralelo (matriz con Node.js 22 y 24).
- *Entregable:* Reportes limpios de linting, ejecución exitosa de la suite de pruebas y corridas en verde en GitHub Actions (`cam2023`).
- *Estado:* Completado.


- **Actividad 11: Auditoría de Reversión (Rollback) y Verificación en Producción**
- *Descripción:* Análisis técnico y prueba operativa de las opciones de reversión en Vercel. Se verificó el 30/11 que el *Instant Rollback* sí funciona directamente en producción en plan Hobby mediante promoción instantánea sin build nuevo, estableciendo formalmente `git revert` a través de Pull Request como el método oficial y auditado dentro del flujo GitOps del proyecto.
- *Entregable:* Documentación de estrategias de mitigación y registro de tiempos de rollback en el reporte de disponibilidad.
- *Estado:* Completado.


- **Actividad 12: Implementación de Monitoreo Sintético y Status Page**
- *Descripción:* Configuración de sondeos automáticos HTTP(s) cada 5 minutos mediante UptimeRobot apuntando al endpoint de salud del servicio (`/health.json`), complementado con la habilitación de la página pública de estado.
- *Entregable:* Monitoreo activo y panel público de disponibilidad accesible en [https://stats.uptimerobot.com/Q1qTSi88fy](https://stats.uptimerobot.com/Q1qTSi88fy).
- *Estado:* Completado.



### **Fase 4: Cierre, Documentación y Despliegue a Producción**

- **Actividad 13: Merge a Producción (`main`) y Activación de CD**
- *Descripción:* Ejecución controlada de la fusión de ramas desde `dev` hacia `main`, activando de manera automatizada el job de despliegue a producción (`deploy-prod`) en Vercel y verificando la estabilidad del entorno final.
- *Entregable:* Aplicación desplegada, sincronizada y accesible en el dominio oficial de producción (`cicd-cloud-app.vercel.app`).
- *Estado:* Completado.


- **Actividad 14: Consolidación Documental y Estandarización de Glosario**
- *Descripción:* Redacción y actualización de las definiciones teóricas y técnicas del glosario del proyecto en los Pull Requests del equipo (conceptos clave como CI, CD, Pipeline, Workflow, Job, Runner, Secret, Artifact, Rollback y Smoke test).
- *Entregable:* Documentación técnica estandarizada y validada en el repositorio.
- *Estado:* Completado.


- **Actividad 15: Reflexión Final y Cierre del Rol Individual**
- *Descripción:* Consolidación de la bitácora de trabajo individual, integración de capturas de evidencias fotográficas de los despliegues exitosos y redacción de la reflexión profesional sobre la gestión de infraestructura y flujos de integración continua.
- *Entregable:* Bitácora individual y reporte de autoría listos para la entrega final del equipo.
- *Estado:* Completado.

---

## 📌 Cronología de Commits y Ejecuciones Clave

- `ec5b622`: Commit inicial de referencia para la infraestructura base del proyecto.
- `d1a8793`: Configuración del pipeline con flags `--prebuilt` para la CLI de Vercel.
- `fddfd23`: Commit de prueba para forzar despliegue limpio tras la regla de `Ignored Build Step`.
- `1aff45c`: Aplicación de ajuste de omisión de compilación nativa en la interfaz de Vercel.
- `107d2f7`: Commit final ejecutado en la rama `dev` que culminó con la ejecución exitosa de **GitHub Actions (Run #50)**.

---

## 📋 Reporte de Autoría y Reflexión del Rol

- **Nombre completo:** Carlos Armando Martínez Chicas
- **Rol / Responsable:** Infraestructura, Despliegues en Vercel, Automatización en GitHub Actions (CI/CD) y Monitoreo de Disponibilidad.

**Reflexión final:**

> Durante el proyecto asumí la administración de los despliegues en Vercel, la configuración de variables y secretos en GitHub Actions, y el monitoreo externo de disponibilidad en UptimeRobot sobre el endpoint `/health.json`. El principal reto técnico fue resolver conflictos de historial entre ramas al sincronizar reportes hacia `dev` y `main`, además de validar las restricciones del plan gratuito de Vercel frente a las reversiones directas en producción. A través de este rol aprendí a auditar despliegues reales mediante pruebas automáticas de salud (smoke tests), a calcular métricas de disponibilidad sustentadas en ventanas efectivas de monitoreo y a mantener limpio el flujo de integración continua en Git.
---

## 🖼️ Referencias de Evidencias Fotográficas y Capturas

<img width="512" height="228" alt="unnamed" src="https://github.com/user-attachments/assets/3833534b-92ac-4fbf-8dc4-514d59f1abfb" />
<img width="512" height="175" alt="unnamed" src="https://github.com/user-attachments/assets/b1b89e18-080b-4ca4-a9f9-75ad136cfd12" />
<img width="512" height="159" alt="unnamed" src="https://github.com/user-attachments/assets/79158566-c8a4-48a2-b56a-66ad9bd94960" />
<img width="512" height="191" alt="unnamed" src="https://github.com/user-attachments/assets/5b1daa94-6468-449b-a715-ee95ff523c4e" />
<img width="512" height="260" alt="unnamed" src="https://github.com/user-attachments/assets/591a4a3f-c03f-4a09-af66-01b3a1f6f46c" />
<img width="1339" height="527" alt="1 5" src="https://github.com/user-attachments/assets/cf5baa3b-d28c-473e-b0c8-a99cb66494ed" />
<img width="1328" height="569" alt="1 4" src="https://github.com/user-attachments/assets/8ed29d96-1b77-492d-89ad-43eff848508a" />
<img width="1325" height="517" alt="1 3" src="https://github.com/user-attachments/assets/e1c0902b-7285-4fce-be53-d63cbc15e3f3" />
<img width="1361" height="712" alt="1 2" src="https://github.com/user-attachments/assets/1f373373-e742-4f8e-9b2c-b1f0141178cd" />
<img width="921" height="353" alt="image (6)" src="https://github.com/user-attachments/assets/acff599a-2848-45b9-8738-fa573be8ef42" />
<img width="921" height="345" alt="image (5)" src="https://github.com/user-attachments/assets/74695169-dfba-45cf-a567-6c4595503bb1" />
<img width="1334" height="557" alt="image (4)" src="https://github.com/user-attachments/assets/7ca8adf4-0cc6-4636-b8d0-468fe0db4aa2" />
<img width="921" height="455" alt="image (3)" src="https://github.com/user-attachments/assets/525e021f-42df-470e-9322-96e8886cafbd" />
<img width="921" height="436" alt="image (2)" src="https://github.com/user-attachments/assets/a4fb9e15-6ecd-48ce-87cd-f3c2f4b3fceb" />




* <img width="1328" height="620" alt="domain" src="https://github.com/user-attachments/assets/7a3a7e95-6d3e-45f8-acf5-75dd2db9bc14" />
<img width="1326" height="718" alt="domain1" src="https://github.com/user-attachments/assets/7e967a26-c53e-4798-ac8f-501272dabd79" />
<img width="1356" height="721" alt="domain2" src="https://github.com/user-attachments/assets/1cfc4c17-af9c-470c-80f1-91651d04612d" />
<img width="1280" height="675" alt="monitor1" src="https://github.com/user-attachments/assets/5053ee08-1bec-4551-b8cd-7923be3d7eba" />
<img width="1312" height="623" alt="healthcheck" src="https://github.com/user-attachments/assets/a68a4535-7e03-4dc9-9302-e91d239254d6" />
<img width="1003" height="234" alt="rollback 1" src="https://github.com/user-attachments/assets/48381890-fd56-4e31-ae5b-a85bcf698f15" />
<img width="1068" height="539" alt="rollback 2" src="https://github.com/user-attachments/assets/f122ef8f-e26d-472c-8003-e0b41bf1756f" />
<img width="757" height="523" alt="rollback" src="https://github.com/user-attachments/assets/4956ace0-6454-4084-a447-6c4d20a05298" />




