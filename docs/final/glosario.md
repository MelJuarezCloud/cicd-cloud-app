# Glosario técnico – CI/CD Cloud

## CI (Integración Continua)

Práctica de integrar los cambios de código con frecuencia y verificarlos automáticamente (lint, pruebas, build) cada vez que alguien sube un cambio.

**En nuestro proyecto:** se aplica cuando hacemos push a dev: GitHub Actions ejecuta el workflow `.github/workflows/main.yml`, que hace lint con ESLint, corre las pruebas con Jest y hace build con `npm run build` para verificar que nada se rompió.

## CD (Entrega/Despliegue Continuo)

Práctica de publicar automáticamente, o dejar listo para publicar, el código que ya pasó las verificaciones de CI.

**En nuestro proyecto:** lo tenemos como despliegue continuo, porque al pasar las verificaciones de CI, GitHub Actions despliega automáticamente en Vercel (push a dev = Preview; push a main = producción). No es manual.

## Pipeline

Secuencia automática de etapas por las que pasa un cambio, desde que se sube al repositorio hasta que se despliega.

**En nuestro proyecto:** nuestro pipeline se ejecuta al hacer push a dev y es lint (ESLint) → test (Jest) → build (`npm run build`) → deploy automático en Vercel.

## Workflow

Archivo YAML en `.github/workflows/` que define cuándo se ejecuta una automatización de GitHub Actions y qué pasos realiza.

**En nuestro proyecto:** nuestro workflow es el archivo `.github/workflows/main.yml`, que se ejecuta cuando alguien hace push a la rama dev. ¿Cuándo se ejecuta? Cuando alguien hace push a la rama dev. ¿Dónde se ejecuta? En una máquina de GitHub (el runner, ubuntu-latest).

## Job

Conjunto de pasos de un workflow que se ejecutan juntos en una misma máquina. Algunos jobs esperan a otros (por ejemplo, el build espera a lint y test).

**En nuestro proyecto:** un job instala las dependencias (`npm ci`), corre ESLint para revisar el código y Jest para correr las pruebas.

## Runner

Máquina virtual donde GitHub Actions ejecuta los jobs.

**En nuestro proyecto:** el runner es el que nos da GitHub Actions para correr los jobs de Node.js, como el lint con ESLint y los tests con Jest.

## Secret

Valor sensible (token, clave) guardado de forma cifrada en GitHub para que el workflow lo use sin mostrarlo en el código ni en los logs.

**En nuestro proyecto:** usamos secrets para guardar el token de Vercel y no dejarlo escrito en el código.

## Artefacto

Archivo generado por un workflow y guardado para descargarlo o usarlo después, como la carpeta `dist` o los reportes de cobertura.

**En nuestro proyecto:** el artefacto es el reporte que genera Jest o el build de Node.js que queda guardado después de que corre el workflow.

## Rollback

Volver a una versión anterior que funcionaba cuando un cambio desplegado causa problemas. En el proyecto se hace con el botón Revert de GitHub.

**En nuestro proyecto:** si algo falla en Vercel después del despliegue automático, hacemos rollback volviendo al despliegue anterior que sí funcionaba.

## Smoke test

Verificación rápida después de un despliegue para comprobar que el sitio responde y que lo esencial funciona.

**En nuestro proyecto:** lo aplicamos como una verificación rápida después de que Vercel despliega automáticamente, para comprobar que el sitio responde y que lo esencial funciona; si falla, sabemos que lo básico está roto.
