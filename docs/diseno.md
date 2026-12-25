# Diseño del sistema

## Arquitectura del sistema
Lumino sigue el patrón arquitectónico **MVT (Model-View-Template)** propio de Django, separando la lógica de negocio, la persistencia de datos y la capa de presentación:

1. **Enrutador (`urls.py`):** recibe la petición HTTP del navegador y resuelve la ruta correspondiente con soporte multilingüe (`i18n_patterns`).
2. **Vistas (`views.py`):** comprueban la autenticación y permisos por rol (`T` o `S`), procesan formularios y consultan los modelos.
3. **Modelos (`models.py`):** gestionan el acceso y las relaciones con la base de datos SQLite mediante el ORM de Django.
4. **Plantillas (`templates/`):** renderizan la respuesta HTML final heredando de una plantilla base común.

## Modelo de datos
El esquema relacional de Lumino gira en torno al usuario autenticado y su perfil asociado, conectándolo con las asignaturas, lecciones y matrículas:

| Entidad | Relación | Campos principales | Descripción |
| :--- | :--- | :--- | :--- |
| **User** | `1:1` con `Profile` | `id`, `username`, `email` | Usuario base de autenticación de Django. |
| **Profile** | `1:1` con `User` | `role` (`T`/`S`), `avatar`, `bio` | Extiende al usuario con su rol (profesor o estudiante). |
| **Subject** | `N:1` con `User` (profesor) | `code`, `name`, `teacher` | Asignatura o módulo impartido por un docente. |
| **Lesson** | `N:1` con `Subject` | `title`, `content`, `subject` | Unidad o tema dentro de una asignatura. |
| **Enrollment** | `N:M` (entre `User` y `Subject`) | `student`, `subject`, `mark`, `enrolled_at` | Tabla intermedia de matrícula del alumno y su calificación. |

## Flujo de acceso por rol
Cuando un usuario accede al detalle de una asignatura (`/subjects/<code>/`), el sistema evalúa su perfil antes de responder:

* **Profesor (`T`) de la asignatura:** accede al listado de lecciones, herramientas de creación/edición de contenido y gestión de calificaciones del alumnado matriculado.
* **Estudiante (`S`) matriculado:** visualiza las lecciones publicadas y consulta su calificación individual en dicha asignatura.
* **Usuario sin permisos o no matriculado:** el sistema bloquea el acceso (error `403`) o redirige al listado general.

## Decisiones de diseño
* **Django 5.2 como framework principal:** ofrece autenticación robusta, protección CSRF integrada, ORM maduro y sistema de internacionalización nativo.
* **Separación en aplicaciones modulares (`accounts`, `subjects`, `users`, `shared`):** facilita el trabajo en paralelo del equipo y mantiene bajo el acoplamiento entre componentes.
* **Uso de `Profile` separado de `User`:** permite ampliar datos del usuario sin alterar el modelo de autenticación interno de Django.
* **Gestión del proyecto con `uv` y `just`:** garantiza entornos reproducibles y comandos estandarizados para todo el equipo de desarrollo.
