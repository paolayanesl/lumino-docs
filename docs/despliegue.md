# Despliegue

## Requisitos previos
Para instalar y ejecutar Lumino en un entorno local es necesario contar con las siguientes herramientas instaladas:

* **Python 3.12** o superior.
* **uv** (gestor de paquetes y entornos virtuales de Python).
* **just** (ejecutor de tareas definidas en el `justfile` del proyecto).
* **Git** (para clonar y gestionar el repositorio del código fuente).

## Configuración inicial
1. **Clonar el repositorio** y acceder a la carpeta del proyecto:
   * `git clone <url-del-repositorio>`
   * `cd lumino`
2. **Preparar la base de datos y las traducciones** (en caso de arrancar el proyecto desde cero):
   * `uv run manage.py migrate`
   * `uv run manage.py compilemessages`

## Ejecución en desarrollo
Una vez descargado el proyecto, el servidor local se inicia directamente mediante `just`:

* **Arrancar el servidor:** ejecutar `just` (o el alias `j`) desde la raíz del proyecto para lanzar la tarea por defecto (`runserver`).
* **Acceso desde el navegador:** abrir `http://localhost:8000` para utilizar la plataforma y `http://localhost:8000/admin` para acceder al panel de administración de Django.

## Consideraciones para producción
De cara a publicar la aplicación en un servidor real fuera del entorno local de desarrollo, habría que aplicar los siguientes ajustes básicos:

* Desactivar el modo de depuración (`DEBUG = False`) y configurar una clave secreta segura (`SECRET_KEY`).
* Indicar el dominio o dirección IP del servidor en `ALLOWED_HOSTS`.
* Recopilar los archivos estáticos (`uv run manage.py collectstatic`) y utilizar un servidor web de producción junto con una base de datos como PostgreSQL.
