# Registro de versiones y configuración congelada – Fase 4

Proyecto: CI/CD Cloud Económico para Aplicaciones Web (Grupo SN_#3, ESIT).

Responsable: Melvin Juárez. Revisión: Carlos Martínez.

Alcance: configuración del pipeline que se entrega. El código quedó congelado el 6/12/2026 en el commit de fusión `e9bd846` de `main` (PR #60), que lleva el tag `v0.4.0`. Los commits posteriores solo modifican documentación.

## 1. Plataformas y servicios

| Componente | Versión / plan | Fuente |
|---|---|---|
| GitHub (repositorio público) | Plan gratuito; minutos de Actions sin costo en runners estándar | Configuración del repositorio |
| Runner de GitHub Actions | `ubuntu-latest` = imagen **ubuntu-26.04**, versión **20261122.9.1**; runner **2.338.2** | Log del job Lint → paso "Set up job" |
| Vercel | Plan Hobby; dominio de producción único `cicd-cloud-app.vercel.app` | Vercel → Domains (captura del 30/11/2026) |
| Vercel CLI | `vercel@latest` (sin versión fija); versión usada: **68.6.0** (run #119 en `dev`, 3/12/2026) | Log de un run de despliegue, paso "Extraer entorno de Vercel", primera línea ("Vercel CLI x.y.z") |
| UptimeRobot | Plan gratuito; monitor HTTP(s) cada 5 minutos sobre `https://cicd-cloud-app.vercel.app/health.json` | Dashboard (captura del 30/11/2026) |
| Versión de la aplicación | `1.4.0` (campo `version` de `public/health.json`) | `https://cicd-cloud-app.vercel.app/health.json` |

## 2. Acciones de GitHub usadas en `.github/workflows/main.yml`

| Acción | Versión | Commit resuelto en el run |
|---|---|---|
| `actions/checkout` | v4 | `11d5960a326750d5838078e36cf38b85af677262` |
| `actions/setup-node` | v4 (con `cache: npm`) | `49933ea5288caeca8642d1e84afbd3f7d6820020` |
| `actions/upload-artifact` | v4 | No registrado (ver la nota 5 de la sección 7) |

## 3. Runtime y librerías

| Elemento | Versión |
|---|---|
| Node.js en CI | 22 (lint, build y deploy); matriz de pruebas 22 y 24 |
| ESLint | 8.57.1 (declarado `^8.57.0`; instalado según `package-lock.json`) |
| Jest | 29.7.0 (declarado `^29.7.0`) |
| `package-lock.json` | `lockfileVersion` 3 (338 paquetes) |
| Módulos | ESM (`"type": "module"`); `scripts/build.cjs` en CommonJS |

Dependencias directas: solo `devDependencies` (`jest`, `eslint`). La aplicación no tiene dependencias de producción.

## 4. Parámetros del workflow

| Parámetro | Valor |
|---|---|
| Disparadores | `push` a `main` y `dev` (con `paths-ignore` en `docs/**` y `**.md`), `pull_request` a `dev` y `main`, `workflow_dispatch` |
| `concurrency` | `cancel-in-progress` por workflow y rama |
| `timeout-minutes` | 10 (lint, test, build) y 15 (deploy-dev, deploy-prod) |
| `permissions` | `contents: read` |
| Reintentos de despliegue | Hasta 3, con 10 s de espera |
| Smoke test | Consulta la URL y `/health.json`; exige `"status": "ok"` |
| Health Check programado | `*/30 * * * *` y manual; lee la variable `SITE_URL` |
| Artefactos | `dist`, `cobertura-node-22`, `cobertura-node-24` (retención 14 días) |
| Secretos | `VERCEL_TOKEN`, `VERCEL_ORG_ID`, `VERCEL_PROJECT_ID` (solo nombres) |
| Variable | `SITE_URL` (dominio de producción confirmado: `https://cicd-cloud-app.vercel.app`) |

## 5. Protección de ramas

| Rama | Reglas |
|---|---|
| `main` | Pull Request obligatorio; checks Lint, Test (Node 22), Test (Node 24) y Build; sin push directo |
| `dev` | Las mismas reglas |

## 6. Estado de ramas y tags

| Elemento | Commit | Nota |
|---|---|---|
| Tag `v0.2.0` | `db73451` | Fase 2 |
| Tag `v0.3.0` | `c6c7ce9` | Fase 3 |
| `main` al iniciar la Fase 4 | `5f9eb12` | Fusión del PR #33 |
| `main` al congelar | `e9bd846` | Fusión de `dev` en `main` (PR #60), 6/12/2026 |
| `dev` al congelar | Incluido en el PR #60 | Su última fusión previa es la del PR #52 (informe de dependencias) |
| Tag de entrega | `v0.4.0` sobre `e9bd846` | Ver la nota de numeración |
| Ramas remotas tras la limpieza | `main` y `dev` | Las ramas de trabajo se eliminan al fusionarse |

**Nota de numeración.** Los tags de las fases son `v0.2.0` (Fase 2), `v0.3.0` (Fase 3) y el de entrega de la Fase 4 (`v0.4.0`). El campo `version` de `health.json` (`1.4.0`) es la versión de la aplicación desplegada y se maneja por separado; `package.json` conserva `1.0.0`. Esta equivalencia queda registrada aquí para evitar confusiones.

## 7. Observaciones de la revisión

1. **`vercel@latest` sin versión fija.** Un cambio en la CLI podría alterar el despliegue sin tocar el repositorio. Mejora recomendada: fijar la versión usada (se deja como lección aprendida, no se modifica el pipeline congelado).
2. **Ganchos de commit sin dependencias.** `.husky/` y `commitlint.config.cjs` existen, pero `commitlint` y `husky` no están en `devDependencies`, por lo que la validación local de commits no se ejecuta. La convención se aplica por revisión en los Pull Request.
3. **Despliegue desde Actions únicamente.** La integración Git nativa de Vercel está desconectada (ver `docs/deploy.md`).
4. **`ubuntu-latest` ya resuelve a Ubuntu 26.04.** Está registrado arriba; los avisos de GitHub sobre acciones en Node 24 no afectan el resultado actual.
5. **SHA de `actions/upload-artifact`.** Los logs revisados no mostraban el commit resuelto de esta acción; se registra solo su versión mayor (v4).
