# Índice de Documentación: API REST PROAConecta

[Haga click aqui para ir al PDF](https://drive.google.com/file/d/1a14eqIWyRH1p9kBbrbMBaHRKONM7EF73/view?usp=sharing)


Este documento recopila la especificación interactiva de la API REST del sistema **PROAConecta**, abarcando la totalidad de los endpoints disponibles, sus métodos HTTP admitidos, parámetros de entrada y los esquemas de respuesta esperados.

## 1. Actividades (`/api/actividades/`)
Gestión de tareas, asignaciones y seguimiento académico.
* **`GET /api/actividades/`**: Listado paginado de actividades con opciones de filtrado y búsqueda.
* **`POST /api/actividades/`**: Creación de una nueva actividad (general o asociada a una unidad).
* **`GET /api/actividades/{id}/`**: Detalle de una actividad específica.
* **`PUT /` / `PATCH /api/actividades/{id}/`**: Actualización total o parcial de una actividad.
* **`DELETE /api/actividades/{id}/`**: Baja lógica de una actividad.
* **Acciones especiales**:
  * Calificación de estudiantes (`POST` / `PUT` / `PATCH /api/actividades/{id}/calificar-estudiante/`).
  * Cambio de estado (`PATCH /api/actividades/{id}/cambiar-estado/`).
  * Consulta de entregas asociadas (`GET /api/actividades/{id}/entregas/`).
  * Restauración de actividades dadas de baja (`POST /api/actividades/{id}/restaurar/`).
  * Seguimiento de inscriptos y estados de entrega (`GET /api/actividades/{id}/seguimiento/`).

## 2. Archivos (`/api/archivos/`)
* **`GET /api/archivos/{tipo}/{id}/`**: Descarga o visualización de archivos adjuntos según su tipo e identificador.

## 3. Auditoría (`/api/auditoria/`)
* **`GET /api/auditoria/eventos/`**: Consulta de eventos registrados en la bitácora de auditoría con filtros por actor, entidad, rango de fechas y materia.

## 4. Autenticación y Sesiones (`/api/auth/`)
Control de accesos y seguridad mediante tokens JWT.
* **`POST /api/auth/login/`**: Autenticación de usuarios por DNI y contraseña (con control de tasa / *throttling*).
* **`POST /api/auth/logout/`**: Revocación de token de refresco.
* **`POST /api/auth/refresh/`**: Renovación de token de acceso.
* **`GET /api/auth/me/`**: Información del usuario de la sesión actual.
* **Gestión de credenciales**:
  * Cambio de clave provisoria en primer ingreso (`POST /api/auth/cambiar-password-primer-ingreso/`).
  * Solicitud de recuperación de contraseña (`POST /api/auth/solicitar-recuperacion/`).
  * Confirmación de recuperación mediante token (`POST /api/auth/confirmar-recuperacion/`).

## 5. Entregas (`/api/entregas/`)
Administración de las entregas de actividades realizadas por los estudiantes.
* **`GET /api/entregas/`**: Listado de entregas con filtros por calificación y materia.
* **`POST /api/entregas/`**: Envío o creación de una entrega.
* **`GET /api/entregas/{id}/`**: Detalle de una entrega.
* **`PUT /` / `PATCH /api/entregas/{id}/`**: Modificación de una entrega existente.
* **`DELETE /api/entregas/{id}/`**: Eliminación de una entrega.
* **Acciones especiales**:
  * Calificación de entregas (`POST` / `PUT` / `PATCH /api/entregas/{id}/calificar/`).
  * Restauración de entregas (`POST /api/entregas/{id}/restaurar/`).

## 6. Salud del Sistema (`/api/health/`)
* **`GET /api/health/`**: Monitoreo del estado de los servicios (PostgreSQL, MongoDB y Redis).

## 7. Inscripciones (`/api/inscripciones/`)
Control de matriculación de estudiantes en las materias.
* **`GET /api/inscripciones/`** y **`POST /api/inscripciones/`**: Listado y alta de inscripciones.
* **`GET /api/inscripciones/{id}/`**, **`PUT /`**, **`PATCH /`**, **`DELETE /`**: Gestión individual de inscripciones.
* **Acciones en lote**:
  * Desinscripción individual (`POST /api/inscripciones/desinscribir/`).
  * Inscripción individual o masiva (`POST /api/inscripciones/inscribir/` y `/inscribir-estudiantes/`).

## 8. Materiales (`/api/materiales/`)
Recursos de estudio (documentos, videos y enlaces externos).
* **`GET /api/materiales/`** y **`POST /api/materiales/`**: Consulta y publicación de materiales.
* **`GET /api/materiales/{id}/`**, **`PUT /`**, **`PATCH /`**, **`DELETE /`**: Administración de recursos específicos.
* **Acciones especiales**:
  * Cambio de visibilidad (`PATCH /api/materiales/{id}/cambiar-visibilidad/`).
  * Restauración de materiales (`POST /api/materiales/{id}/restaurar/`).

## 9. Materias (`/api/materias/`)
Gestión central de asignaturas, planteles docentes y rendimientos.
* **`GET /api/materias/`** y **`POST /api/materias/`**: Listado (con filtros avanzados por profesor/estudiante) y creación de materias.
* **`GET /api/materias/{id}/`**, **`PUT /`**, **`PATCH /`**, **`DELETE /`**: CRUD de materias.
* **Módulos y reportes específicos**:
  * Anuncios de la materia (`GET` / `POST /api/materias/{materia_id}/anuncios/`).
  * Destinatarios posibles de mensajes (`GET /api/materias/{materia_id}/destinatarios/`).
  * Listado de alumnos inscriptos (`GET /api/materias/{id}/alumnos/`).
  * Desasignación de profesores (`PATCH /api/materias/{id}/desasignar-profesor/`).
  * Rendimiento académico personal y del curso (`GET /api/materias/{id}/mi-rendimiento/` y `/rendimiento-curso/`).
  * Exportación de rendimiento en formatos CSV o PDF (`GET /api/materias/{id}/rendimiento-curso/exportar/`).
  * Asignación masiva de profesores y boletines (`POST /api/materias/asignar-profesor/`, `GET /api/materias/exportar/`, `GET /api/materias/mi-boletin/exportar/`).
  * Materias por estudiante (`GET /api/materias/por-estudiante/{estudiante_id}/`).

## 10. Mensajes (`/api/mensajes/`)
Sistema de mensajería interna entre usuarios de una materia.
* **`GET /api/mensajes/`**: Bandeja de entrada/salida de mensajes del usuario.
* **`POST /api/mensajes/`**: Envío de mensajes a profesores o compañeros.
* **`DELETE /api/mensajes/{id}/`**: Eliminación de mensajes propios (dentro de los 15 minutos de enviados).
* **Acciones especiales**:
  * Marcar como leído (`POST /api/mensajes/{id}/leer/`).
  * Hilo cronológico de conversación (`GET /api/mensajes/conversacion/`).

## 11. Notificaciones (`/api/notificaciones/`)
Avisos institucionales y generales del sistema.
* Endpoints para listar, crear, modificar, eliminar y marcar avisos como leídos (`GET`, `POST`, `PUT`, `DELETE` sobre `/api/notificaciones/` y subrutas).

## 12. Personas y Roles (`/api/personas/` y `/api/roles/`)
* **Personas**: Gestión completa de usuarios del sistema (alumnos, docentes, administrativos), incluyendo filtrado por roles, datos de contacto, exportación a CSV/PDF y restauración de registros lógicamente eliminados.
* **Roles**: Definición de perfiles y permisos dentro de la plataforma (`/api/roles/`)
## 13. Unidades (`/api/unidades/`)
Organización de contenidos temáticos dentro de las materias.
* CRUD completo de unidades académicas (`/api/unidades/`) con control de orden, visibilidad, cambios de estado y restauración.

## 14. Usuarios y WebSockets (`/api/usuarios/` y `/api/ws/`)
* **`POST /api/usuarios/`**: Registro o vinculación de cuentas de usuario a personas existentes.
* **`POST /api/ws/ticket/`**: Emisión de tickets de un solo uso (30 segundos) para autenticar conexiones WebSocket de forma segura sin exponer tokens JWT.