**Link del documento:** [Diagrama de clases](https://app.diagrams.net/#G1_AMHqWoW1h4qrUHUqCxvDXnTlO0AvIiI#%7B%22pageId%22%3A%22xGbI_Ut2NBWQhWgXm9m3%22%7D)

## Diagrama de clases UML

El diagrama de clases UML de PROA Conecta representa la estructura principal del sistema, incluyendo la gestión de usuarios, roles, perfiles institucionales, materias, actividades, entregas, notas, estados y notificaciones.
También se incluye el módulo de Foro y Comentario como funcionalidad Post-MVP, es decir, prevista para una etapa futura del proyecto.
________________________________________

## Relaciones de usuarios y roles

Relación-----Cardinalidad-----Descripción

Persona — Usuario	1 a 1	        Cada persona posee una cuenta de usuario para acceder al sistema.

Usuario — UsuarioRol	1 a 0..* 	Un usuario puede tener uno o varios roles asignados.

Rol — UsuarioRol	1 a 0..*	Un rol puede estar asociado a múltiples usuarios mediante la clase intermedia UsuarioRol.

Docente — Persona	Herencia	Docente especializa a Persona.

Estudiante — Persona	Herencia	Estudiante especializa a Persona.

Administrador — Persona	Herencia	Administrador especializa a Persona.

### Criterio técnico

La separación entre Persona y Usuario permite diferenciar los datos personales de los datos de acceso al sistema.
La clase UsuarioRol resuelve la relación entre usuarios y roles, permitiendo asignar uno o más roles a un mismo usuario.
________________________________________
## Relaciones académicas

Relación-----Cardinalidad------Descripción

Docente — Materia	1 a 0..*	Un docente puede tener asignadas varias materias.

Materia — Inscripcion	1 a 0..*	Una materia puede tener múltiples estudiantes inscriptos.

Estudiante — Inscripcion	1 a 0..*	Un estudiante puede estar inscripto en varias materias.

Materia — Material	1 a 0..*	Una materia puede tener múltiples materiales publicados.

Materia — Actividad	1 a 0..*	Una materia puede tener múltiples actividades.

Actividad — Entrega	1 a 0..*	Una actividad puede recibir múltiples entregas.

Estudiante — Entrega	1 a 0..*	Un estudiante puede realizar múltiples entregas.

Entrega — Nota	1 a 0..1	Una entrega puede no tener nota o tener una única calificación asociada.

Entrega — CambioEstado	1 a 0..*	Una entrega puede registrar múltiples cambios de estado.

Estado — CambioEstado	1 a 0..*	Un estado puede estar asociado a varios registros de cambio.


### Flujo académico representado

El modelo permite representar el flujo principal del sistema:

1.	El docente gestiona materias.
2.	El docente publica materiales.
3.	El docente crea actividades.
4.	El estudiante consulta materias y actividades.
5.	El estudiante realiza una entrega.
6.	El docente revisa la entrega.
7.	El docente registra una nota o devolución.
8.	El sistema registra cambios de estado de la entrega.
________________________________________

## Relaciones de notificaciones

Relación-----Cardinalidad-----Descripción

Administrador — Notificacion «MongoDB»	1 a 0..*	Un administrador puede generar múltiples notificaciones o comunicaciones.

Materia — Notificacion «MongoDB»	1 a 0..*	Una materia puede generar notificaciones asociadas a actividades, materiales o novedades.

TipoNotificacion — Notificacion «MongoDB»	1 a 0..*	Un tipo de notificación puede clasificar múltiples notificaciones.

### Criterio técnico
Las notificaciones se modelan como documentos en MongoDB porque representan información dinámica y orientada a eventos.
La clase TipoNotificacion permite clasificar mensajes como:

•	avisos generales;

•	nuevas actividades;

•	publicación de materiales;

•	recordatorios;

•	actualización de notas.

________________________________________

## Relaciones Post-MVP

Relación-----Cardinalidad-----Descripción

Materia — Foro «Post-MVP»	1 a 0..*	Una materia podrá tener foros asociados en una etapa futura.

Foro «Post-MVP» — Comentario «Post-MVP»	1 a 0..*	Un foro podrá contener múltiples comentarios.

Estudiante — Comentario «Post-MVP»	1 a 0..*	Un estudiante podrá realizar múltiples comentarios.

### Alcance
El módulo Foro «Post-MVP» y Comentario «Post-MVP» no forma parte del alcance inicial obligatorio del MVP.
Se deja modelado como posible ampliación futura del sistema.
________________________________________

## Conclusión técnica

Las relaciones definidas permiten representar el núcleo funcional de PROA Conecta:

•	autenticación y acceso de usuarios;

•	asignación de roles;

•	perfiles institucionales;

•	gestión de materias;

•	publicación de materiales;

•	creación de actividades;

•	entregas de estudiantes;

•	registro de notas;

•	control de estados;

•	generación de notificaciones.

El modelo diferencia las entidades principales del sistema, almacenadas en una base relacional, de las notificaciones dinámicas almacenadas en MongoDB. Esta separación mantiene una estructura coherente con el alcance del MVP y permite futuras extensiones del sistema.
