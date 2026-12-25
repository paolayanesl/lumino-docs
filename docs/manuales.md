# Manuales de usuario

## Guía general de acceso
1. **Registro e inicio de sesión:**
   * Accede a la página principal de Lumino (`http://localhost:8000`).
   * Si aún no tienes cuenta, pulsa en **Registrarse** (`Signup`), completa tus datos básicos y selecciona tu rol (**Estudiante** o **Profesor**).
   * Si ya dispones de cuenta, inicia sesión con tu nombre de usuario y contraseña.
2. **Cambio de idioma y perfil:**
   * Desde la barra superior puedes alternar el idioma de la interfaz entre **Español (`es`)** e **Inglés (`en`)**.
   * En la sección de **Perfil** puedes consultar tus datos y actualizar tu biografía o imagen de avatar.

## Manual para el estudiante (`S`)
* **Consultar asignaturas:** tras iniciar sesión, accede al listado general de módulos disponibles y al panel de tus asignaturas matriculadas.
* **Matricularse y desmatricularse:** dentro del listado o ficha de una asignatura, pulsa el botón correspondiente para formalizar tu matrícula o darte de baja en ella.
* **Acceder a las lecciones:** entra en cualquiera de tus asignaturas matriculadas para leer los contenidos y temas publicados por el profesorado.
* **Revisar calificaciones:** en el detalle de la asignatura o en tu área de usuario podrás ver la nota (`mark`) asignada una vez evaluada tu matrícula.

## Manual para el profesorado (`T`)
* **Gestionar sus asignaturas:** en el panel principal aparecen los módulos que impartes.
* **Crear, editar y eliminar lecciones:** dentro de una de tus asignaturas, utiliza las opciones de gestión para añadir nuevas lecciones, modificar su título o contenido, o eliminar temas existentes.
* **Evaluar al alumnado:** accede al listado de estudiantes matriculados en tu asignatura y asigna o actualiza la calificación numérica de cada alumno.

## Manual de administración
* **Acceso al panel de Django:** entra en `http://localhost:8000/admin` con una cuenta de superusuario (`createsuperuser`).
* **Tareas habituales:** desde esta interfaz se pueden crear o editar cuentas de usuario (`User`), revisar perfiles y roles (`Profile`), dar de alta nuevas asignaturas (`Subject`) asignándoles un profesor responsable, y supervisar las matrículas (`Enrollment`).
