**Link del documento:** [Diagrama de clases](https://app.diagrams.net/#G1_AMHqWoW1h4qrUHUqCxvDXnTlO0AvIiI#%7B%22pageId%22%3A%22xGbI_Ut2NBWQhWgXm9m3%22%7D)

# Diagrama de Clases UML — PROA Conecta

El diagrama de clases UML representa la estructura lógica del sistema PROA Conecta, organizado en módulos de usuarios, gestión académica, notificaciones y funcionalidades Post-MVP.

## Usuarios y roles

El módulo de usuarios modela la cuenta de acceso, los datos personales y los perfiles institucionales.

`Usuario` representa las credenciales y datos de autenticación.
`Persona` almacena la información personal asociada al usuario.
`Administrador`, `Docente` y `Estudiante` especializan a `Persona`.
`Rol` y `UsuarioRol` permiten asignar uno o varios roles a cada usuario.

Relaciones principales:

* `Persona 1 ─── 1 Usuario`
* `Usuario 1 ─── 0..* UsuarioRol`
* `Rol 1 ─── 0..* UsuarioRol`
* `Persona 1 ─── 0..1 Administrador`
* `Persona 1 ─── 0..1 Docente`
* `Persona 1 ─── 0..1 Estudiante`

## Gestión académica

El módulo académico concentra las entidades principales del funcionamiento educativo.

`Materia` representa un espacio curricular asociado a un docente.
`Inscripcion` vincula estudiantes con materias.
`Material` representa recursos publicados en una materia.
`Actividad` representa tareas o trabajos asignados.
`Entrega` representa la entrega realizada por un estudiante.
`Nota` almacena la calificación asociada a una entrega.
`Estado` y `CambioEstado` registran el historial de estados de una entrega.

Relaciones principales:

* `Docente 1 ─── 0..* Materia`
* `Materia 1 ─── 0..* Inscripcion`
* `Estudiante 1 ─── 0..* Inscripcion`
* `Materia 1 ─── 0..* Material`
* `Materia 1 ─── 0..* Actividad`
* `Actividad 1 ─── 0..* Entrega`
* `Estudiante 1 ─── 0..* Entrega`
* `Entrega 1 ─── 0..1 Nota`
* `Entrega 1 ─── 0..* CambioEstado`
* `Estado 1 ─── 0..* CambioEstado`

## Notificaciones MongoDB

El módulo de notificaciones se modela con clases `«MongoDB»`, ya que su persistencia corresponde a colecciones documentales.

`TipoNotificacion «MongoDB»` define el catálogo de tipos de notificación.
`Notificacion «MongoDB»` representa cada mensaje enviado a un usuario.

Campos clave de `Notificacion`:

* `usuarioDestinoId`: usuario receptor.
* `usuarioOrigenId`: usuario emisor, administrador, docente o sistema.
* `tipoNotificacionCodigo`: referencia lógica al tipo de notificación.
* `referenciaTipo` y `referenciaId`: entidad funcional asociada, por ejemplo materia, actividad, entrega o nota.
* `alcance`: define si la notificación es individual, por materia, por rol o general.
* `leida` y `fechaLectura`: control de lectura por destinatario.

Relaciones lógicas:

* `TipoNotificacion «MongoDB» 1 - - - 0..* Notificacion «MongoDB»`
* `Usuario - - - Notificacion «MongoDB»` como origen y destino lógico.

Las relaciones con MongoDB no representan claves foráneas físicas, sino referencias lógicas mediante identificadores.

## Foro Post-MVP

El módulo de foro se define como funcionalidad Post-MVP.

`Foro «Post-MVP»` se asocia a una materia.
`Publicacion «Post-MVP»` representa publicaciones creadas por docentes.
`Comentario «Post-MVP»` representa comentarios realizados por estudiantes.

Relaciones principales:

* `Materia 1 ─── 0..* Foro «Post-MVP»`
* `Foro «Post-MVP» 1 ─── 0..* Publicacion «Post-MVP»`
* `Docente 1 ─── 0..* Publicacion «Post-MVP»`
* `Publicacion «Post-MVP» 1 ─── 0..* Comentario «Post-MVP»`
* `Estudiante 1 ─── 0..* Comentario «Post-MVP»`

## Criterios de representación

* Clases azules: entidades relacionales PostgreSQL.
* Clases `«MongoDB»`: colecciones documentales.
* Clases `«Post-MVP»`: funcionalidades previstas fuera del alcance inicial.
* Líneas sólidas: relaciones estructurales.
* Líneas punteadas: referencias lógicas, no claves foráneas físicas.
