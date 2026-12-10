# Comandos para inicializar y crear un repositorio en Github

Inicializar el repositorio de manera local.
1. `git init`

Preparar los archivos para el próximo punto de guardado

2. `git add .` `git add nombre_archiv.ext`

Crear el punto de guardado/commit

3. `git commit -m "Mensaje descriptivo al commit"`

Ir a nuestra cuenta de Github y crear el espacio para el repositorio. 

Crear la rama principal con la que estaremos trabajando en el proyecto.

4. `git branch -M main`

Enlazar nuestro repositorio local con el repositorio en la nube.

5. `git remote add origin https://github.com/Alfredo08/Demo-Github.git`

Enviar el último punto de guardado/commit hacia nuestro repositorio en la nube.

6. `git push -u origin main`

## Comandos para actualizar nuestro proyecto
Repetir pasos 2, 3 y 6.

Preparar los archivos para el próximo punto de guardado

1. `git add .` `git add nombre_archiv.ext`

Crear el punto de guardado/commit

2. `git commit -m "Mensaje descriptivo al commit"`

Enviar el último punto de guardado/commit hacia nuestro repositorio en la nube.

3. `git push -u origin main`