CI (Integración Continua)
Práctica de integrar los cambios de código con frecuencia y verificarlos automáticamente (lint, pruebas, build) cada vez que alguien sube un cambio.
En nuestro proyecto: Se aplica cuando hacemos push a devlope, guthub actions ejecuta el workflow en github/workflows/main. yml que hace build con java 21,corre mvn package para verificar que nada se rompio. 
CD (Entrega/Despliegue Continuo). 
Práctica de publicar automáticamente, o dejar listo para publicar, el código que ya pasó las verificaciones de CI.
En nuestro proyecto: lo tenemos como entrega continua, porque el pipeline genera el artefacto listo para desplegar con mvn package, pero el despligue a produccion no es automatico, es manual.
Pipeline
Secuencia automática de etapas por las que pasa un cambio, desde que se sube al repositorio hasta que se despliega.
En nuestro proyecto: nuestro pipeline se ejecuta al hacer push a develope y es build ( java 21)- > test (mvn test)->package (mvn package).workflow.
Workflow
Archivo YAML en .github/workflows/ que define cuándo se ejecuta una automatización de GitHub Actions y qué pasos realiza.
En nuestro proyecto nuestro workflow es el archivo . github/workflows/main.yml, que se ejecuta cuando hacdmos push a develop. 
¿Cuando se ejecuta? cuando alguien hace push a la rama develope. 
¿donde se ejecuta? en una maquina de git hub (el runner, ubuntu-latest?.
Job
 Conjunto de pasos de un workflow que se ejecutan juntos en una misma máquina. Algunos jobs esperan a otros (por ejemplo, el build espera a lint y test).
 En nuestro proyecto: tenemos un  job principal que hace checkout, configura java 21, corre las pruebas y empaqueta el proyecto, lospasos se ejecutran en orden dentro del mismo job. 
 Runner
Máquina virtual donde GitHub Actions ejecuta los jobs.
En nuestro proyecto: usamos el runner que nos da github por defecto (ubuntu-latest), ahi es donde corre nyestro build y test.
Secret
Valor sensible (token, clave) guardado de forma cifrada en GitHub para que el workflow lo use sin mostrarlo en el código ni en los logs.
En nuestro proyecto: Actualmente no utilizamos secret porque nuestro workflow solo hace build,test y package y no necesita claves ni tokens. Si agregaramos un despliegue automatico, guardariamos ahi el tokens de acces
Artefacto
Archivo generado por un workflow y guardado para descargarlo o usarlo después, como la carpeta dist o los reportes de cobertura.
En nuestro proyecto:Nuestro artefacto es el.jar generado con mvn package. ese archivo queda como resultado del workflow mai.yml y es el que se usaria para desplegar la aplicacion.
Rollback
Volver a una versión anterior que funcionaba cuando un cambio desplegado causa problemas. En el proyecto se hace con el botón Revert de GitHub.
En nuestro proyecto:si el despliegue nuevo falla, hacemos rollback volviendo al artefacto. jar anterior que si paso las pruebas y estaba funcionando. 
Smoke test
Verificación rápida después de un despliegue para comprobar que el sitio responde y que lo esencial funciona.
En nuestro proyecto:Lo aplicamos como una verificacion rapida de que el buil no falla y el artefacto. jar se genera correctamente con mvn package. si el pipeline falla en esa etapa sabemos que lo basico esta rtoto y no seguimos al despliegue.
