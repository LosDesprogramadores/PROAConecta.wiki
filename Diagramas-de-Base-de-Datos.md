Link a DRAW IO: [Diagrama Entidad-Relación](https://app.diagrams.net/?libs=general;er#G1cSB9xLKOzog5NvcZ0c9tEUmTPPmWQ7r9#%7B%22pageId%22%3A%22R2lEEEUBdFMjLlhIrx00%22%7D)


# Diagrama Entidad-Relación — PROA Conecta

El DER representa la estructura de persistencia del sistema PROA Conecta, separando entidades relacionales en PostgreSQL, colecciones documentales en MongoDB y funcionalidades previstas como Post-MVP.

## Criterios de representación

Azul: tablas PostgreSQL.

Verde: colecciones MongoDB.

Amarillo punteado: módulo Post-MVP.

Línea sólida: relación mediante clave foránea.

Línea punteada: referencia lógica, no FK física.

PK: clave primaria.

FK: clave foránea.

## Usuarios, roles y perfiles

El módulo de usuarios modela la identidad, autenticación y perfiles institucionales del sistema.

Entidades principales:

`persona`: datos personales del usuario.

`usuario`: cuenta de acceso vinculada a una persona.

`rol`: catálogo de roles del sistema.

`usuario_rol`: tabla intermedia para asignación de roles.

`administrador`, `docente`, `estudiante`: perfiles específicos derivados de persona.

Relaciones principales:

`persona 1 ─── 1 usuario`

`usuario 1 ─── 0..* usuario_rol`

`rol 1 ─── 0..* usuario_rol`

`persona 1 ─── 0..1 administrador`

`persona 1 ─── 0..1 docente`

`persona 1 ─── 0..1 estudiante`

## Gestión académica

El módulo académico concentra las entidades necesarias para gestionar materias, inscripciones, materiales, actividades, entregas, calificaciones y estados.

Entidades principales:

`materia`: espacio curricular asociado opcionalmente a un docente.

`inscripcion`: vincula estudiantes con materias.

`material`: recurso publicado en una materia.

`actividad`: tarea o consigna asociada a una materia.

`entrega`: entrega realizada por un estudiante.

`nota`: calificación asociada a una entrega.

`estado`: catálogo de estados posibles.

`cambio_estado`: historial de estados de una entrega.

Relaciones principales:

`docente 1 ─── 0..* materia`

`materia 1 ─── 0..* inscripcion`

`estudiante 1 ─── 0..* inscripcion`

`materia 1 ─── 0..* material`

`materia 1 ─── 0..* actividad`

`actividad 1 ─── 0..* entrega`

`estudiante 1 ─── 0..* entrega`

`entrega 1 ─── 0..1 nota`

`entrega 1 ─── 0..* cambio_estado`

`estado 1 ─── 0..* cambio_estado`

Restricciones relevantes:

`inscripcion`: UNIQUE (`materia_id`, `estudiante_id`)

`nota`: `entrega_id` único

`estado.codigo`: único

`materia.docente_id`: nullable

El estado actual de una entrega se determina mediante el registro vigente de `cambio_estado`, identificado por `fecha_fin = null`.

## Notificaciones MongoDB

El módulo de notificaciones se modela como colecciones MongoDB para permitir mensajes flexibles, individuales, masivos o asociados a eventos del sistema.

Colecciones principales:

`tipo_notificacion`: catálogo de tipos de notificación.
`notificacion`: documento que representa un mensaje enviado a un usuario.

Campos clave de `notificacion`:

`tipo_notificacion_codigo`: referencia lógica al tipo de notificación.

`usuario_destino_id`: usuario receptor.

`usuario_origen_id`: usuario emisor, administrador, docente o sistema.

`referencia_tipo` y `referencia_id`: entidad funcional asociada.

`alcance`: individual, materia, rol o todos.

`leida` y `fecha_lectura`: control de lectura por destinatario.


Relaciones lógicas:

`tipo_notificacion 1 - - - 0..* notificacion`

`usuario 1 - - - 0..* notificacion como origen/destino`

Estas relaciones no son claves foráneas físicas, sino referencias lógicas mediante IDs o códigos.

## Módulo Post-MVP

El módulo de foro se documenta como funcionalidad prevista para una etapa posterior al MVP.

Entidades principales:

`foro`: espacio de discusión asociado a una materia.
`publicacion`: publicación creada por un docente.
`comentario`: comentario realizado por un estudiante sobre una publicación.

Relaciones principales:

`materia 1 ─── 0..1 foro`

`foro 1 ─── 0..* publicacion`

`docente 1 ─── 0..* publicacion`

`publicacion 1 ─── 0..* comentario`

`estudiante 1 ─── 0..* comentario`

## Conclusión técnica

El DER combina PostgreSQL para datos estructurados y relacionales, MongoDB para notificaciones documentales y un módulo Post-MVP para foro. Esta separación permite mantener integridad relacional en la gestión académica y flexibilidad documental en el sistema de notificaciones.
