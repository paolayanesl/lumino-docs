# Mantenimiento y actualización

## Mantenimiento preventivo y copias de seguridad
* **Respaldo de la base de datos:** en entorno local, toda la información se almacena en el fichero `db.sqlite3`, por lo que basta con realizar copias periódicas de este archivo antes de aplicar cambios importantes.
* **Control de versiones:** mantener el código sincronizado en GitHub mediante ramas y *commits* descriptivos permite revertir cambios ante cualquier fallo.
* **Revisión de pruebas:** ejecutar `pypas test` tras cada modificación asegura que las funcionalidades existentes siguen funcionando correctamente.

## Actualización de dependencias y del proyecto
* **Gestión de paquetes con `uv`:** las dependencias del proyecto quedan registradas en `pyproject.toml` y `uv.lock`, garantizando que todo el equipo trabaje con las mismas versiones de Python y Django.
* **Cambios en el modelo de datos:** cualquier modificación en los archivos `models.py` requiere generar y aplicar las migraciones correspondientes:
  * `uv run manage.py makemigrations`
  * `uv run manage.py migrate`
* **Actualización de traducciones:** si se añaden o modifican textos visibles en las plantillas o vistas, se deben actualizar y compilar los ficheros de idioma:
  * `uv run manage.py makemessages -l es -l en`
  * `uv run manage.py compilemessages`

## Resolución de problemas frecuentes
* **Error de tablas inexistentes tras descargar cambios:** ocurre cuando otro miembro del equipo ha añadido modelos nuevos; se soluciona ejecutando `uv run manage.py migrate`.
* **Cambios de idioma que no se reflejan en pantalla:** verificar que las cadenas estén marcadas para traducción (`{% translate %}`) y volver a ejecutar `uv run manage.py compilemessages`.
* **Acceso denegado (`403`) al entrar en una asignatura:** comprobar que el usuario haya iniciado sesión y tenga asignado el rol correcto (`T` o `S`) o esté matriculado en dicho módulo.
