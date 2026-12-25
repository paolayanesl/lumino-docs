# Pruebas

## Estrategia de pruebas
Para garantizar el correcto funcionamiento de Lumino y evitar regresiones al incorporar nuevas funcionalidades, se combina una doble estrategia de validación:

* **Pruebas automatizadas:** tests unitarios y de integración desarrollados con el framework de pruebas de Django (`django.test.TestCase`), orientados a validar modelos, vistas, formularios y permisos de acceso.
* **Pruebas manuales exploratorias:** verificación directa sobre el navegador con distintos perfiles de usuario (`T` y `S`) para comprobar flujos completos, interfaz responsiva y cambio de idioma (`es` / `en`).

## Casos de prueba principales
| Prueba | Módulo | Escenario probado | Resultado esperado |
| :--- | :--- | :--- | :--- |
| **Test 1** | `accounts` | Registro e inicio de sesión con credenciales válidas | Crea la sesión, asocia el `Profile` y redirige al panel principal. |
| **Test 2** | `accounts` | Intento de acceso con contraseña incorrecta | Muestra mensaje de error sin iniciar sesión. |
| **Test 3** | `subjects` | Acceso a gestión de lecciones como estudiante (`S`) | Deniega el acceso (`403`) impidiendo crear, editar o borrar lecciones. |
| **Test 4** | `subjects` | Creación y edición de lecciones por el profesor (`T`) titular | Guarda los cambios en la base de datos y los muestra en el detalle de la asignatura. |
| **Test 5** | `subjects` | Matriculación y desmatriculación de un alumno en una asignatura | Crea o elimina el registro en `Enrollment` y actualiza el listado del alumno. |
| **Test 6** | `subjects` | Calificación de alumnos matriculados por parte del profesor | Actualiza el campo `mark` en `Enrollment` y lo hace visible para el estudiante. |
| **Test 7** | `users` | Edición de perfil (biografía y avatar) | Actualiza los datos en `Profile` manteniendo intacta la cuenta base. |

## Ejecución de pruebas
Los tests automatizados del proyecto se ejecutan desde la raíz del repositorio de la aplicación mediante el gestor de tareas `just` (o directamente con `uv`):

* **Evaluación automática del proyecto:** `pypas test`
* **Ejecución directa de tests:** `uv run pytest`

## Resultados y cobertura
* **Estado actual:** todas las pruebas automatizadas definidas sobre autenticación, control de roles, gestión de lecciones y matrículas se ejecutan sin problemas.
* **Puntos críticos cubiertos:**
  * Restricción de acceso a usuarios no autenticados en las vistas internas de la plataforma.
  * Separación estricta de permisos entre profesorado (`T`) y alumnado (`S`) en la gestión de asignaturas, lecciones y calificaciones.
  * Validación de formularios e integridad referencial entre `User`, `Profile`, `Subject`, `Lesson` y `Enrollment`.