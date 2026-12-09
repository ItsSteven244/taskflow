# Presentación escrita de TaskFlow

## 1. Proyecto
- Repositorio: https://github.com/ItsSteven244/taskflow
- APK: Compilado con `flutter build apk --release` en `build/app/outputs/flutter-apk/app-release.apk` (51.6 MB) e instalado en SM A546E.
- Problema que resuelve: Centraliza las actividades académicas (clases, proyectos de desarrollo y auditorías) en una sola aplicación móvil y permite ubicar rápido qué entregas siguen pendientes mediante búsqueda por título y filtros.
- Usuario objetivo: Estudiante de Ingeniería en Tecnologías de la Información que planifica entregas universitarias y prácticas semanales.
- Historial: El repositorio muestra al menos 16 commits del curso.

## 2. Resultado de la aplicación
![Listado remoto de tareas](capturas/01-lista.png)
![Detalle de una tarea](capturas/02-detalle.png)
![Formulario y validación](capturas/03-formulario.png)
![Error recuperable y Reintentar](capturas/04-error.png)

- **01-lista.png:** Muestra el listado remoto de tareas junto con los controles de búsqueda por título, filtro de pendientes y limpieza de filtros.
- **02-detalle.png:** Muestra el detalle de una tarea seleccionada y las acciones disponibles para gestionar su estado y contenido.
- **03-formulario.png:** Muestra el formulario de creación de tareas con validación de campos obligatorios.
- **04-error.png:** Muestra el estado de error de red y cómo el botón **Reintentar** recarga las tareas sin reiniciar la aplicación.

## 3. Cómo funciona
- Arquitectura: View → ViewModel → Repository → TaskApiService → API.
- API y endpoint utilizado: `https://jsonplaceholder.typicode.com/todos?userId=2` mediante `Dio`, con `GET` para consultar y `POST`, `PATCH` y `DELETE` para crear, actualizar y eliminar tareas.
- Flujo comprobado: Consulta del listado remoto, apertura del detalle, operaciones CRUD, búsqueda/filtrado y manejo de error recuperable con reintento.
- Pruebas: `flutter analyze` terminó sin incidencias (`No issues found!`) y `flutter test` pasó todas las pruebas unitarias.
- Limitación conocida: JSONPlaceholder simula las operaciones de escritura (`POST`, `PATCH`, `DELETE`) devolviendo respuestas exitosas, pero no guarda cambios permanentes en el servidor; al recargar o reiniciar la aplicación se vuelve a los datos originales del `userId = 2`.