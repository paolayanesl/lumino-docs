# Implementación

## Tecnologías utilizadas
* **Lenguaje y Framework:** Python 3 y Django 5.2.
* **Base de datos:** SQLite (`db.sqlite3`) gestionada a través del ORM de Django.
* **Frontend:** HTML5, Tailwind y sistema de plantillas Django Templates.
* **Gestión de entorno y tareas:** `uv` para dependencias y entorno virtual, junto con `just` (`justfile`) para automatizar comandos habituales.
* **Control de versiones:** Git y GitHub.

## Estructura del proyecto
El proyecto sigue una organización modular dividida en aplicaciones independientes según su responsabilidad:

* **`main/`:** configuración global del proyecto Django (`settings.py`, `urls.py`, `wsgi.py`).
* **`accounts/`:** gestión de autenticación (inicio de sesión, registro y cierre de sesión).
* **`subjects/`:** lógica principal de asignaturas (`Subject`), lecciones (`Lesson`) y matrículas/calificaciones (`Enrollment`).
* **`users/`:** gestión de perfiles de usuario (`Profile`), edición de datos personales y consulta de notas/certificados.
* **`shared/`:** plantillas base compartidas (`base.html`), archivos estáticos globales y recursos comunes.
* **`locale/`:** ficheros de traducción (`.po` y `.mo`) para el soporte multilingüe en español e inglés.

## Explicación de componentes clave
* **Control de acceso mediante decoradores:** las vistas restringidas comprueban mediante `@login_required` y decoradores personalizados que el usuario tenga el rol adecuado (`T` para profesorado o `S` para alumnado) y pertenezca a la asignatura antes de permitir acciones de lectura o escritura.
* **Internacionalización (`i18n`):** las rutas principales están envueltas en `i18n_patterns`, permitiendo prefijos de idioma (`/es/`, `/en/`) y cambio dinámico de idioma desde la barra de navegación.
* **Formularios y validación:** uso de `ModelForm` y formularios personalizados (`LoginForm`, `SignupForm`, `LessonForm`, `EditProfileForm`) con validación tanto en el servidor como en el cliente.
* **Comandos de automatización (`justfile`):** recetas predefinidas para preparar el entorno (`just setup`), levantar el servidor (`just runserver`), ejecutar migraciones y pasar los tests.
