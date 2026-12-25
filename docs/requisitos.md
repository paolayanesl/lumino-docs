# Requisitos del proyecto

## Requisitos funcionales
* **Gestión de usuarios y roles:** registro, inicio y cierre de sesión, y edición de perfil con diferenciación de permisos entre profesorado (`T`) y alumnado (`S`).
* **Gestión de asignaturas (módulos):** visualización del listado de asignaturas y acceso al detalle de cada módulo.
* **Gestión de lecciones:** creación, consulta, edición y borrado de lecciones dentro de una asignatura por parte del profesorado.
* **Matrículas y calificaciones:** matriculación y desmatriculación de estudiantes en asignaturas, así como asignación y consulta de notas.
* **Internacionalización:** soporte multilingüe para alternar la interfaz entre español e inglés.

## Requisitos no funcionales
* **Usabilidad:** interfaz web clara, intuitiva y responsiva adaptada a cada rol de usuario.
* **Seguridad:** protección contra CSRF, contraseñas cifradas y control de acceso por decoradores en las vistas según el rol y pertenencia a la asignatura.
* **Mantenibilidad:** arquitectura modular basada en aplicaciones independientes de Django (`accounts`, `subjects`, `users`, `shared`).
* **Rendimiento:** consultas optimizadas a la base de datos mediante relaciones directas del ORM de Django.

## Restricciones
* Desarrollo basado en **Python 3** y **Django 5.2**.
* Gestión de dependencias y entornos virtuales mediante **uv** y automatización de tareas con **just**.
* Persistencia inicial sobre **SQLite** para facilitar el desarrollo y las pruebas locales.

## Casos de uso
* **Profesor (`T`):** inicia sesión, consulta las asignaturas que imparte, crea o edita lecciones, visualiza el listado de alumnos matriculados y califica sus matrículas.
* **Estudiante (`S`):** inicia sesión, se matricula o desmatricula en asignaturas disponibles, consulta el contenido de las lecciones y revisa sus calificaciones.
