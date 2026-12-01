# Reporte de Disponibilidad y Monitoreo - Fase 4

* **Proyecto:** `cicd-cloud-app` (GitHub Actions + Vercel + UptimeRobot), Grupo SN_#3, ESIT.
* **Dueño del Monitoreo y Vercel:** Carlos Armando Martínez Chicas
* **Fecha de corte:** 30/11/2026

## 1. Ventana de Medición y Totales Verificables
* **Ventana evaluada:** Del 23/11/2026 (00:00 CST) al 30/11/2026 (21:00 CST) — 7 días completos y 21 horas.
* **Minutos totales en ventana:** `11,340 minutos`
* **Caídas registradas (Downtime):** `0 minutos` (0 incidentes críticos reportados por UptimeRobot).
* **Porcentaje de disponibilidad:** `100%`
* **Fórmula aplicada:** 
  $$\text{Disponibilidad (\%)} = \left( \frac{\text{Minutos Totales} - \text{Minutos de Caída}}{\text{Minutos Totales}} \right) \times 100$$
  $$\text{Disponibilidad (\%)} = \left( \frac{11,340 - 0}{11,340} \right) \times 100 = 100\%$$
* **Fuente verificable:** Exportación y panel público de UptimeRobot con sondeos HTTP GET cada 5 minutos hacia `/health.json`.

## 2. Validación de Versión en Endpoint `/health.json`
Se incorporó el campo `"version": "1.4.0"` en `public/health.json` para confirmar de manera auditable que el entorno de producción sirve la última compilación desplegada por GitHub Actions.

## 3. Métricas de Rendimiento (UptimeRobot)
* **Tiempo de Respuesta Promedio:** ~82 ms
* **Tiempo de Respuesta Mínimo:** 44 ms
* **Tiempo de Respuesta Máximo:** 119 ms
* **Región de Monitoreo:** Europa / Global

## 4. Conclusión
El sistema ha demostrado alta disponibilidad y estabilidad continua del 100% bajo el flujo de CI/CD implementado, respondiendo de manera óptima a las peticiones de verificación de estado en producción sin interrupciones.