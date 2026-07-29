# GetKey Free - Frontend

Este repositorio contiene el frontend estático para el proyecto **GetKey Free** de Krazy Hub.

## Descripción

Es una página web donde los usuarios deben completar 4 tareas (seguir perfiles en Roblox, TikTok e Instagram) para poder generar una llave única que luego pueden validar.

## Cómo usar

- El frontend está diseñado para ser desplegado en GitHub Pages o cualquier hosting estático.
- El backend debe estar corriendo en `http://localhost:5279` (o la URL configurada) para generar y validar las llaves.
- Al completar las tareas, el usuario puede generar una llave y copiarla.
- Luego es redirigido a la página de verificación para validar la llave.

## Archivos principales

- `index.html`: Página principal con las tareas y generación de llave.
- `verify.html`: Página para validar la llave generada.
- Archivos CSS y JS incluidos inline en los HTML.

## Notas

- Asegúrate de tener el backend activo y accesible para que el frontend funcione correctamente.
- Puedes modificar las URLs del backend en el código JavaScript si cambias la ubicación del servidor.
