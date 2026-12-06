# Reporte de disponibilidad y monitoreo – Fase 4

- **Proyecto:** `cicd-cloud-app` (GitHub Actions + Vercel + UptimeRobot), Grupo SN_#3, ESIT.
- **Dueño del monitoreo y de Vercel:** Carlos Armando Martínez Chicas.
- **Fecha de corte:** 30/11/2026 (capturas del panel de UptimeRobot, 22:14 hora de El Salvador).
- **URL monitoreada:** https://cicd-cloud-app.vercel.app/health.json (dominio de producción confirmado en Vercel).

## 1. Resumen

| Ventana | Minutos totales | Minutos de caída | Disponibilidad |
|---|---|---|---|
| A. 23/11/2026 00:00 a 30/11/2026 21:00 | 11,340 | 0 | 100.00 % |
| B. Todo el periodo monitoreado (unos 12 días) | ≈ 17,280 | ≈ 1.17 (un incidente de 1 min 10 s) | 99.993 % |

El monitor de UptimeRobot comprueba la URL cada 5 minutos. Los dos resultados son compatibles: el único incidente ocurrió al inicio del monitoreo, antes de la ventana A.

## 2. Cálculo

Fórmula: disponibilidad = (minutos totales − minutos de caída) ÷ minutos totales × 100.

- Ventana A: 7 días y 21 horas = 7 × 1,440 + 21 × 60 = 11,340 minutos. (11,340 − 0) ÷ 11,340 × 100 = **100.00 %**.
- Ventana B: 12 días × 1,440 = 17,280 minutos. Caída: 70 s ≈ 1.17 min. (17,280 − 1.17) ÷ 17,280 × 100 ≈ **99.993 %**, igual a lo que muestra UptimeRobot.

El panel de UptimeRobot rotula el valor como "últimos 30 días", pero lo calcula sobre el tiempo realmente monitoreado (unos 12 días), no sobre 30 días completos.

## 3. Incidente registrado

- Un incidente de **1 min 10 s**, al inicio del monitoreo. El panel indica "Up desde hace 12 d 0 h 20 min" al 30/11, por lo que el incidente terminó hace más de 12 días.
- Coincide con la etapa de configuración, cuando se probaron URLs que devolvían 404 (ver el informe de fallas, F5).
- Desde entonces: 0 incidentes. En los últimos 7 días y en las últimas 24 horas, 100 %.

## 4. Diferencia con la Fase 3

En la Fase 3 el panel mostraba 84.206 % en 24 horas con un incidente de 54 s, y 91.463 % en la página de estado. Eran porcentajes sobre un monitor activo desde pocas horas, y un solo incidente pesaba mucho. Con 12 días de observación el porcentaje es representativo.

## 5. Tiempos de respuesta (última hora al 30/11, UptimeRobot)

| Promedio | Mínimo | Máximo | Región de monitoreo |
|---|---|---|---|
| 82 ms | 44 ms | 119 ms | Europa |

## 6. Endpoint de salud y versión

`public/health.json` publica `{ "status": "ok", "service": "cicd-cloud-app", "version": "1.4.0" }`. El campo `version` permite comprobar que el entorno de producción sirve la última compilación desplegada por GitHub Actions.

## 7. Health Check programado de GitHub Actions

`health.yml` está configurado cada 30 minutos, pero GitHub ejecuta los workflows programados de mejor esfuerzo. Las ejecuciones programadas observadas fueron pocas (por ejemplo, 29/11 22:22, 30/11 09:54, 1/12 00:19, 1/12 21:14, 2/12 20:49 y 3/12 21:44), todas en verde. Por eso la medición continua de disponibilidad la hace UptimeRobot, y el Health Check se usa como verificación adicional y manual.

## 8. Limitaciones

- La ventana B es una aproximación de 12 días calculada con los datos del panel; el valor exacto depende de la hora de creación del monitor.
- UptimeRobot en plan gratuito no envía alertas por correo configuradas por el equipo.
- No hay datos de periodos de mayor tráfico: el sitio recibe pocas visitas.

## 9. Conclusión

En el periodo monitoreado el sitio respondió de forma estable: un único incidente breve durante la configuración inicial y ninguno desde entonces (100 % en la ventana A y 99.993 % en todo el periodo). El resultado respalda el despliegue automático en Vercel y el endpoint de salud, aunque con pocos días de observación no es una medición de largo plazo.

**Fuente:** panel y página de estado de UptimeRobot (https://stats.uptimerobot.com/Q1qTSi88fy).