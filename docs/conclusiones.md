# Conclusiones y futuro

## Valoración del proyecto
El desarrollo de **Lumino** ha permitido construir una plataforma web educativa funcional, modular y segura utilizando **Django 5.2**, aplicando buenas prácticas de arquitectura MVT, control de permisos por rol (`T` y `S`), internacionalización (`es` / `en`) y validación automatizada con `pypas test`.

La separación en aplicaciones independientes (`accounts`, `subjects`, `users`, `shared`) y el uso de herramientas como `uv` y `just` han facilitado una organización limpia del código y un flujo de trabajo ordenado.

## Aprendizajes clave
* **Diseño relacional y ORM de Django:** modelado de relaciones `1:1`, `1:N` y `N:M` mediante la entidad intermedia `Enrollment`.
* **Gestión de permisos y seguridad:** diferenciación clara entre profesorado y alumnado para proteger las vistas y acciones de edición o calificación.
* **Internacionalización (`i18n`):** adaptación completa de rutas, plantillas y mensajes a varios idiomas.
* **Documentación técnica:** estructuración de la memoria técnica del proyecto en formato web con **Zensical**.

## Líneas de mejora futura
De cara a futuras ampliaciones de la plataforma, se plantean las siguientes mejoras:

* **Entrega de tareas y archivos:** permitir que el alumnado suba entregas dentro de cada lección y el profesorado las corrija directamente desde la web.
* **Notificaciones y mensajería:** avisos automáticos ante nuevas lecciones publicadas o calificaciones asignadas.
* **Generación de certificados en PDF:** descarga directa del certificado de notas desde el perfil del estudiante al superar una asignatura.

