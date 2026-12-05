# CI/CD Cloud Económico para Aplicaciones Web

Proyecto de Estancia Profesional (ESIT, Grupo SN_#3). Pipeline de integración y despliegue continuo con **GitHub Actions** y **Vercel**, usando solo planes gratuitos, para una aplicación web sencilla. Cada cambio pasa por lint, pruebas, build y despliegue automático, con verificación posterior y monitoreo externo.

[![CI/CD Pipeline](https://github.com/MelJuarezCloud/cicd-cloud-app/actions/workflows/main.yml/badge.svg)](https://github.com/MelJuarezCloud/cicd-cloud-app/actions/workflows/main.yml)
[![Health Check](https://github.com/MelJuarezCloud/cicd-cloud-app/actions/workflows/health.yml/badge.svg)](https://github.com/MelJuarezCloud/cicd-cloud-app/actions/workflows/health.yml)

## Enlaces
- Producción: https://cicd-cloud-app.vercel.app
- Estado del servicio (UptimeRobot): https://stats.uptimerobot.com/Q1qTSi88fy
- Endpoint de salud: https://cicd-cloud-app.vercel.app/health.json
- Versión estable: tag `v0.4.0` (entrega final de la Fase 4)

## Arquitectura del pipeline
```
feature/* ──PR──► dev ──PR──► main
                   │            │
      lint + test (Node 22 y 24) + build  (en cada PR y push)
                   │            │
              Deploy Dev    Deploy Producción
              (Preview)        (Vercel --prod)
                   └─ smoke test ─┘
                          │
        Health Check programado + UptimeRobot (cada 5 min)
```

Diagrama de la arquitectura final:

![Arquitectura final CI/CD](docs/final/diagrama_arquitectura_cicd.png)

El workflow principal es `.github/workflows/main.yml`:

| Job | Función | Cuándo corre |
|---|---|---|
| `lint` | ESLint | Push y Pull Request |
| `test` | Jest con cobertura; matrix Node 22 y 24; guarda el artefacto de cobertura | Push y Pull Request |
| `build` | Build real (`scripts/build.cjs`): valida `public/index.html`, genera `dist/` y falla si algo falta | Después de `lint` y `test` |
| `deploy-dev` | Despliegue Preview en Vercel y smoke test | Push a `dev` o ejecución manual |
| `deploy-prod` | Despliegue a producción en Vercel y smoke test | Push a `main` |

Otros elementos del pipeline:
- `paths-ignore` en `push`: los cambios solo de documentación no ejecutan el pipeline.
- `concurrency` con `cancel-in-progress`, `timeout-minutes` en cada job y caché de npm.
- Ejecución manual (`workflow_dispatch`) con la entrada `simular_error` para probar un fallo de despliegue controlado.
- `.github/workflows/health.yml`: verifica `/health.json` de producción (configurado cada 30 minutos y de forma manual; las ejecuciones programadas de GitHub son de mejor esfuerzo).

## Flujo de trabajo
1. Seleccionar `dev` y crear una rama `feature/<tema>`.
2. Hacer commits con [Conventional Commits](docs/convencion-commits.md) (`feat:`, `fix:`, `docs:`, `ci:`, `test:`).
3. Abrir un Pull Request hacia `dev` con la plantilla del repositorio.
4. Esperar los checks obligatorios: Lint, Test (Node 22), Test (Node 24) y Build. Con la revisión aprobada, fusionar.
5. Para publicar, abrir un Pull Request de `dev` hacia `main`.

`main` y `dev` están protegidas: se requiere Pull Request y checks en verde, sin push directo. Ver [políticas de Pull Request](docs/politicas-pull-requests.md).

## Rollback
Se revierte el PR defectuoso con el botón **Revert** de GitHub; se abre un PR de reversión que pasa por los mismos checks y, al fusionarse, el pipeline vuelve a desplegar la versión anterior. Procedimiento probado en la matriz de pruebas (escenario 6).

Como alternativa rápida para producción, Vercel permite un **Instant Rollback** a un despliegue de producción anterior (probado en la prueba C4); solo cambia el dominio, por lo que después se debe revertir también el cambio en el repositorio. Detalle en el [manual de operación](docs/final/manual_operacion.md).

## Secretos y variables
- Secretos de GitHub Actions: `VERCEL_TOKEN`, `VERCEL_ORG_ID`, `VERCEL_PROJECT_ID`. Sus valores nunca se escriben en el repositorio ni en los logs.
- Variable de Actions: `SITE_URL` (usada por el Health Check).
- `.env.example` contiene solo valores ficticios.

## Cómo correr el proyecto localmente
```bash
npm ci
npm run lint
npm test -- --coverage
npm run build
```
Requiere Node 22 o superior.

## Estructura
| Carpeta | Contenido |
|---|---|
| `src/` | Código de la aplicación |
| `public/` | Página inicial y `health.json` |
| `scripts/` | Script de build |
| `tests/` | Pruebas automatizadas (Jest) |
| `ci/` | Documentación del pipeline |
| `infra/` | Configuración del hosting |
| `docs/` | Documentación, bitácoras y evidencias |
| `docs/final/` | Entregables de la Fase 4 |

## Documentación
- [Despliegue en Vercel](docs/deploy.md)
- [Matriz de pruebas CI/CD](docs/matriz_pruebas_cicd.md)
- [Informe de fallas del pipeline](docs/informe_fallas_pipeline.md)
- [Reporte de disponibilidad y monitoreo](docs/reporte_disponibilidad.md)
- [Optimizaciones](docs/optimizaciones.md)
- [Estándar de calidad y linter](docs/estandar-calidad-linter.md)
- [Roles del equipo](docs/roles.md) y [comunicación](docs/comunicacion.md)
- [Entregables finales](docs/final/README.md)
- [Manual de operación](docs/final/manual_operacion.md)
- [Diagrama de arquitectura final](docs/final/diagrama_arquitectura_cicd.png)
- [Registro de versiones y configuración congelada](docs/final/registro_versiones.md)
- [Informe de dependencias](docs/final/informe_dependencias.md)
- [Glosario técnico](docs/final/glosario.md)
- [Registro de tareas y trazabilidad de la Fase 4](docs/final/registro_tareas.md)
- [Informe profesional final](docs/final/Informe_Profesional_Final_SN3.docx)

## Equipo
| Integrante | Rol |
|---|---|
| Melvin Omar Juárez Rodríguez | Líder de Proyecto y Co-DevOps |
| Carlos Armando Martínez Chicas | Ingeniero Cloud y Despliegue |
| Tamara Abigail Martínez Lemus | Especialista en Calidad (QA / Testing & CI) |
| Zuleima Beatriz Medina Morales | Gestora de Riesgos y Documentación Técnica |

Tutor: Ing. Carlos G. Rodríguez. Comunicación del equipo: Google Chat.

## Tecnologías
Git y GitHub, GitHub Actions, Node.js (22 y 24), ESLint, Jest, Vercel (plan Hobby) y UptimeRobot.
