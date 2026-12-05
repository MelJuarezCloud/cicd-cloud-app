# Manual de operación del pipeline

Proyecto: CI/CD Cloud Económico para Aplicaciones Web (Grupo SN_#3, ESIT).
Repositorio: https://github.com/MelJuarezCloud/cicd-cloud-app · Producción: https://cicd-cloud-app.vercel.app

Este manual describe cinco procedimientos de uso diario. Todos se pueden hacer desde la interfaz web de GitHub.

## 0. Mapa rápido

| Elemento | Dónde está |
|---|---|
| Pipeline principal | `.github/workflows/main.yml` (jobs `lint`, `test`, `build`, `deploy-dev`, `deploy-prod`) |
| Health Check programado | `.github/workflows/health.yml` |
| Código y página | `src/`, `public/` |
| Pruebas | `tests/` |
| Build | `scripts/build.cjs` |
| Ramas | `main` (producción), `dev` (integración), `feature/*` (trabajo) |

Reglas fijas: no hay push directo a `main` ni a `dev`; todo entra por Pull Request con los checks Lint, Test (Node 22), Test (Node 24) y Build en verde.

## 1. Cómo agregar una nueva función

1. En GitHub, selecciona la rama **`dev`** y crea una rama `feature/<tema>` (siempre desde `dev`).
2. Agrega el código en `src/` y, si cambia la página, en `public/`. La página debe seguir conteniendo el título "CI/CD Cloud", porque el build lo exige.
3. Agrega o actualiza las pruebas en `tests/` (un archivo `*.test.js`).
4. Antes de subir, si trabajas en local: `npm ci`, `npm run lint`, `npm test -- --coverage` y `npm run build`.
5. Haz commit con formato Conventional Commits (`feat:`, `fix:`, `docs:`, `ci:`, `test:`), por ejemplo `feat: agrega ruta de estado`.
6. Abre un **Pull Request hacia `dev`**, completa la plantilla (cambios y lista de verificación) y pide revisión.
7. Espera los cuatro checks obligatorios en verde. Con la revisión aprobada, pulsa **Merge pull request**.
8. El push a `dev` ejecuta el pipeline y `deploy-dev`. En el run, abre el resumen y comprueba "Smoke test correcto" y la URL de Preview.
9. Para publicar, abre un **Pull Request de `dev` hacia `main`**, espera los checks y fusiona.
10. Verifica en producción: abre https://cicd-cloud-app.vercel.app y https://cicd-cloud-app.vercel.app/health.json (debe mostrar `"status": "ok"` y la versión vigente).

Notas:
- Los cambios que solo tocan `docs/` o archivos `.md` no ejecutan el pipeline en el push (`paths-ignore`), pero sí los checks del Pull Request.
- Si cambias la versión que muestra `public/health.json`, la nueva versión sirve de comprobante de que el despliegue y el monitoreo ven la versión vigente.

## 2. Cómo ejecutar las pruebas

**En tu computadora** (Node 22 o superior):

```bash
npm ci
npm run lint
npm test -- --coverage
npm run build
```

- `npm test -- --coverage` ejecuta Jest y muestra el resumen `Tests: N passed, N total` y la cobertura por archivo.
- `npm run build` valida `public/index.html`, genera `dist/` y falla (código 1) si falta el título del proyecto.

**En GitHub Actions**:
1. Abre el Pull Request y revisa la lista de checks al final de la conversación.
2. `Test (Node 22)` y `Test (Node 24)` ejecutan las mismas pruebas en dos versiones de Node.
3. Para ver el detalle: Actions → el run → el job → el paso **Ejecutar pruebas unitarias con cobertura (Jest)**.
4. El reporte de cobertura se descarga desde la sección **Artifacts** del run (`cobertura-node-22` y `cobertura-node-24`, retención 14 días).

**Ejecución manual del pipeline**: Actions → *CI/CD Pipeline - Node.js Web App* → **Run workflow**, rama `dev`. La opción `simular_error` hace fallar el despliegue a propósito; úsala solo para pruebas.

## 3. Cómo activar el rollback

El rollback oficial del proyecto se hace con `git revert` desde GitHub, de modo que la versión anterior vuelve a pasar por lint, pruebas, build y smoke test. Procedimiento probado en el escenario E6 (PR #28 y #29, run #97): unos 10 minutos, dominados por la espera de los checks.

**Rollback de un cambio ya fusionado**
1. Abre el Pull Request que se fusionó y que causó el problema.
2. Pulsa **Revert** (al final de la conversación). GitHub crea un nuevo Pull Request con la reversión.
3. Espera los cuatro checks en verde y fusiona el PR de reversión.
4. El push dispara el pipeline y el despliegue de la versión anterior. En el run, comprueba "Smoke test correcto".
5. Si el problema está en producción: repite el procedimiento sobre el PR `dev → main` que llevó el cambio (el PR de reversión apunta a `main`), y después sincroniza `dev` con otro PR.
6. Verifica la URL de producción y `/health.json`.

**Rollback desde Vercel (alternativa rápida para producción)**

Probado por Carlos Martínez (tarea C4, 3/12/2026) sobre un despliegue de **Producción**. En el plan Hobby, *Instant Rollback* y *Promote to Production* aparecen deshabilitados en despliegues *Preview*, pero sí funcionan en un despliegue de producción anterior.

1. En Vercel, abre el proyecto `cicd-cloud-app` → **Deployments**.
2. Elige un despliegue de **Producción** anterior que funcionaba (por ejemplo, uno cuyo commit conozcas por el PR fusionado a `main`).
3. En el menú **⋯** elige **Instant Rollback**.
4. En el cuadro "Assigning production domains" verás el dominio `cicd-cloud-app.vercel.app` y puedes escribir una nota (por ejemplo, "Prueba controlada C4"). Confirma.
5. Vercel marca ese despliegue como "Current production deployment (rollback)". Comprueba la URL de producción y `/health.json` (la versión debe corresponder al despliegue elegido).
6. Una vez resuelto el problema, devuelve producción al despliegue más reciente de `main` (en **Deployments**, sobre ese despliegue, usa la opción de promoverlo o de hacerle Instant Rollback) y vuelve a comprobar `/health.json`.

Tiempos observados en la prueba C4 (Deploy Logs de Vercel): el despliegue de producción anterior (PR #31, 23/11/2026) tardó 3 s en construirse y el más reciente activo (PR #38, 30/11/2026) tardó 2 s. El cambio de dominio con Instant Rollback no genera un build nuevo y, según lo reportado en la prueba, tarda menos de 1 segundo; Vercel no lo registra en Activity en el plan Hobby, por lo que ese tiempo no fue medido. Tras la prueba, producción quedó en el despliegue del PR #38 y `/health.json` mostraba `"version": "1.4.0"` (verificado el 5/12/2026).

Importante: este rollback solo cambia a qué despliegue apunta el dominio; el código en `main` sigue igual. Para dejar el repositorio consistente, también se debe revertir el cambio con el procedimiento de `git revert` de arriba.

Prevención: mantener los Pull Request pequeños para que cada reversión sea sencilla.

## 4. Cómo agregar secretos

**Secretos actuales** (solo nombres, nunca valores):

| Nombre | Tipo | Uso |
|---|---|---|
| `VERCEL_TOKEN` | Secreto | Autenticación de la CLI de Vercel |
| `VERCEL_ORG_ID` | Secreto | Identifica la cuenta o equipo de Vercel |
| `VERCEL_PROJECT_ID` | Secreto | Identifica el proyecto en Vercel |
| `SITE_URL` | Variable | URL base que usa el Health Check |

**Pasos para agregar un secreto**
1. En GitHub: **Settings → Secrets and variables → Actions → New repository secret**.
2. Escribe el nombre (mayúsculas y guiones bajos) y pega el valor. Guarda con **Add secret**. Después de guardado, GitHub no vuelve a mostrar el valor.
3. Úsalo en el workflow así: `env: MI_SECRETO: ${{ secrets.MI_SECRETO }}`. GitHub enmascara el valor en los logs.
4. Para una variable no sensible (por ejemplo `SITE_URL`): pestaña **Variables → New repository variable** y se lee como `${{ vars.NOMBRE }}`.

**De dónde salen los valores de Vercel**: el token se crea en el panel de Vercel (Account Settings → Tokens); el ID del proyecto aparece en Project → Settings → General; el ID del equipo, en los ajustes del equipo.

**Reglas**
- Nunca escribas un valor secreto en el código, en un commit, en una captura, en el chat ni en un Pull Request. `.env.example` solo lleva valores ficticios.
- Si un valor se expone, revócalo en Vercel, crea uno nuevo y actualiza el secreto en GitHub.
- El workflow declara `permissions: contents: read`; no la amplíes sin necesidad.

## 5. Cómo leer los logs de un workflow

1. En GitHub, abre la pestaña **Actions** y elige el workflow (*CI/CD Pipeline - Node.js Web App* o *Health Check (disponibilidad)*).
2. Entra al run (por ejemplo, `#104`). La vista general muestra el grafo de jobs: verde = correcto, rojo = fallido, gris = omitido.
3. Entra al job y expande el paso en rojo. Las líneas de error aparecen al final del paso.
4. En la parte baja de la vista general están el **resumen** (URL desplegada, "Smoke test correcto", datos del Health Check) y los **Artifacts**.
5. Para repetir una ejecución: **Re-run jobs** (solo los fallidos) o **Re-run all jobs**. Evita re-ejecuciones repetidas si Vercel está lento.

**Dónde mirar según el síntoma**

| Síntoma | Job y paso | Causa probable | Qué hacer |
|---|---|---|---|
| Lint en rojo | Lint → *Ejecutar linter (ESLint)* | Error de sintaxis o falta de punto y coma | Corregir la línea indicada |
| Test en rojo | Test → *Ejecutar pruebas unitarias* | Una prueba falla; Jest muestra esperado y recibido | Corregir el código o la prueba |
| Build en rojo | Build → *Compilar aplicación* | `ERROR: public/index.html no contiene el titulo del proyecto` o falta de archivo | Restaurar el título o el archivo |
| Deploy en rojo | Deploy → pasos *Extraer entorno de Vercel*, *Compilar para Vercel* y el paso de despliegue que sigue | "El deploy falló tras 3 intentos" (Vercel lento o secreto inválido) | Revisar secretos y estado de Vercel; reintentar una sola vez |
| Smoke test falla | Deploy → el paso final de despliegue y verificación (resumen del run: "Smoke test correcto") | La URL o `/health.json` no respondió o no contiene `"status": "ok"` | Revisar `public/health.json` y el despliegue |
| Health Check en rojo | Health Check → *Consultar health.json* | Falta `SITE_URL`, código distinto de 200 o respuesta sin `"status": "ok"` | Abrir `SITE_URL/health.json` en el navegador |
| Workflow no aparece en Actions | — | El archivo no está directamente en `.github/workflows/` | Revisar la ruta (incidente F4) |

Los Pull Request solo ejecutan Lint, Test y Build; los despliegues se omiten (gris), lo cual es normal.
