# Matriz de Trazabilidad de Requisitos

| Requisito | Caso de Uso | Historia(s) de Usuario | Funcionalidad Implementada | Caso de Prueba |
|---|---|---|---|---|
| RF01 | Iniciar sesión | US01 | Autenticación OAuth | Autenticación OAuth exitosa |
| RF02 | Gestionar usuarios | US02, US04 | Gestión de usuarios con roles diferenciados | Registrar nuevo docente / Registrar nuevo alumno |
| RF03 | Iniciar sesión | US01 | Administración de roles (Administrador, Docente y Alumno) | Redirección según rol |
| RF04 | Navegar por el sistema | US03 | Restricción de acceso según rol | Menú adaptado al rol del usuario |
| RF05 | Gestionar usuarios | US02, US04 | Alta, edición, consulta y desactivación de usuarios | Editar docente existente / Editar alumno existente |
| RF06 | Gestionar cursos | US07 | Gestión de cursos y asignaciones | Asignar docentes y alumnos a cursos |
| RF07 | Gestionar materias | US05, US12 | Gestión de materias e información académica | Registrar nueva materia / Actualizar información de la materia |
| RF08 | Crear actividades | US09 | Creación de actividades evaluables | Crear actividad con fecha límite |
| RF09 | Visualizar actividades | US13 | Visualización de materias y actividades pendientes | Visualizar materias y actividades pendientes |
| RF10 | Realizar entregas | US10 | Entrega de actividades mediante archivo o texto | Entregar actividad correctamente |
| RF11 | Revisar entregas | US11 | Corrección, calificación y devolución | Registrar nota y devolución |
| RF12 | Gestionar archivos | US08, US10 | Carga y visualización de materiales y entregas | Subir material correctamente / Entregar actividad correctamente |
| RF13 | Recibir notificaciones | US14 | Envío de mensajes transaccionales | Recibir notificación de nueva actividad |
| RF14 | Recibir notificaciones | US14 | Notificaciones en tiempo real mediante WebSockets | Actualización automática de notificaciones |
| RF15 | Recibir notificaciones | US14 | Registro de eventos e historial en MongoDB | Persistencia de notificaciones y eventos |
| RF16 | N/A | N/A | Listados paginados cuando existan más de 10 registros | Consultar listado paginado de docentes / alumnos / materias |
| RF17 | Visualizar actividades | US13, US15 | Aplicación de filtros en listados | Filtrar actividades por criterios |
| RF18 | Visualizar actividades | US13, US15 | Búsqueda avanzada por múltiples criterios | Buscar entregas aplicando múltiples filtros |
| RF19 | Exportar información | US15 | Exportación de listados en CSV, PDF o Excel | Exportar listado con filtros aplicados |
| RF20 | Recibir notificaciones | US14 | Publicación de avisos institucionales | Visualizar aviso institucional |
| RF21 | Navegar por el sistema | US03, US13 | Panel principal con accesos según rol | Menú adaptado al rol del usuario |
| RF22 | Participar en foro | N/A | Módulo de consultas o foro | No definido |
| RF23 | Consultar calendario | N/A | Calendario académico avanzado | No definido |