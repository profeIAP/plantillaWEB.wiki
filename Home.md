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

De utilidad (entre otros) cuando 
* tengas código en tu equipo que no has clonado del repositorio "oficial" de tu grupo o 
* quieras comparar vuestro trabajo con los ejemplos del profesor.

> git remote add repoProfe https://github.com/USUARIO_GIT/NOMBRE_REPOSITORIO.git

Donde:

* **repoProfe** puede ser cualquier nombre que te ayude a identificar el repositorio u **origin** si se trata del repositorio de tu grupo de trabajo
* debes cambiar **https://github.com/USUARIO_GIT/NOMBRE_REPOSITORIO.git** por la url del repositorio que quieras referenciar

## Comparar código local contra un repositorio

Imagina que quieres saber qué diferencias hay entre lo que está en tu equipo y algún repositorio (el de tu grupo de trabajo y/o el del profesor)

> git diff master origin/master

Compara tu rama master (local) contra la rama master del repositorio de tu grupo de trabajo.