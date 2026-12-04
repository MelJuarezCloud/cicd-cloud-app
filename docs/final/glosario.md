CI (Integración Continua)
Práctica de integrar los cambios de código con frecuencia y verificarlos automáticamente (lint, pruebas, build) cada vez que alguien sube un cambio.
En nuestro proyecto: se aplica cuando hacemos push a dev, GitHub Actions ejecuta el workflow en. github/workflow/main.yml que hace lint con ESlint, corre las pruebas con jest y hace build con npm run build para verificar que nada se rompio.  
Práctica de publicar automáticamente, o dejar listo para publicar, el código que ya pasó las verificaciones de CI.
En nuestro proyecto: lo tenemos como despliegue continuo, porque al pasar las verificaciones de CI Vercel despliega automaticamente a produccion. No es manual.
Secuencia automática de etapas por las que pasa un cambio, desde que se sube al repositorio hasta que se despliega.
En nuestro proyecto: nuestro pipeline se ejecuta al hacer push a dev y es lint (ESlint)-> test (jest) ->build (npm run build) -> deploy automatico en Vercel.
Workflow
Archivo YAML en .github/workflows/ que define cuándo se ejecuta una automatización de GitHub Actions y qué pasos realiza.
En nuestro proyecto: nuestro worflow es el archivo. github/worflows/main.yml, que se ejecuta cuando alguien hace push a la rama dev. ¿cuando se ejecuta? cuando alguien hace push a la rama de dev. ¿donde se ejecuta? en una maquina dde GitHub (el runner, ubuntu-latest).
Job
 Conjunto de pasos de un workflow que se ejecutan juntos en una misma máquina. Algunos jobs esperan a otros (por ejemplo, el build espera a lint y test).
 En nuestro proyecto: Un job instala las dependencias con npm install, corre ESlint para revisar el código y jest para correr las pruebas. 
 Runner
Máquina virtual donde GitHub Actions ejecuta los jobs.
En nuestro proyecto: el runner es el que nos da GitHub Actions para correr los jobs de Node.js como el lint con ESlint y los test con jest.
Secret
Valor sensible (token, clave) guardado de forma cifrada en GitHub para que el workflow lo use sin mostrarlo en el código ni en los logs.
En nuestro proyecto: usamos secret para guardar el token de vercel y no dejarlo escrito en el codigo.
Archivo generado por un workflow y guardado para descargarlo o usarlo después, como la carpeta dist o los reportes de cobertura.
En nuestro proyecto: el artefacto es el reporte que genera jest o el build de Node.js que queda guardado después de que corre el workflow. 
Rollback
Volver a una versión anterior que funcionaba cuando un cambio desplegado causa problemas. En el proyecto se hace con el botón Revert de GitHub.
En nuestro proyecto: si algo falla en vercel despues del despliegue automatico, hacemos rollback volviendo al despliegue anterior que si funcionaba.
Smoke test
Verificación rápida después de un despliegue para comprobar que el sitio responde y que lo esencial funciona.
En nuestro proyecto: Lo aplicamos como una verificación rápida después de que vercel despliega automáticamente, para comprobar que el sitio responde y que lo esencial funciona, sabemos que lo básico está roto. 
