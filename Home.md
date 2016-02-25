# Trabajando con GIT

## Descargar proyecto completo

> git clone https://github.com/profeIAP/plantillaWEB.git` 


**CUIDADO:** cambia la dirección http por la de tu proyecto

## Ver si hay cambios en el servidor

> git fetch

> git status

## Bajarme los cambios

La idea es actualizar nuestro código con lo que otros han subido al servidor

> git fetch

> git merge origin

## Subir cambios

Subimos al servidor lo que hacemos en nuestro ordenador.

> git add .

> git commit -m "Un comentario que explique lo hecho"

> git push origin master

## Añadir un repositorio remoto

> git remote add http://github.com/**USUARIO_GIT**/**REPOSITORIO**