Link a DRAW IO: [Diagrama Entidad-Relación](https://app.diagrams.net/?libs=general;er#G1cSB9xLKOzog5NvcZ0c9tEUmTPPmWQ7r9#%7B%22pageId%22%3A%22R2lEEEUBdFMjLlhIrx00%22%7D)


# Diagrama Entidad-Relación — PROA Conecta

El DER representa la estructura de persistencia del sistema PROA Conecta, separando entidades relacionales en PostgreSQL, colecciones documentales en MongoDB y funcionalidades previstas como Post-MVP.

## Criterios de representación

Azul: tablas relacionales PostgreSQL.

Verde: colecciones MongoDB.

Amarillo punteado: módulo Post-MVP.

Línea sólida: relación mediante clave foránea (FK).

Línea punteada: referencia lógica, no FK física.

PK: clave primaria.

FK: clave foránea.

## Usuarios, roles y perfiles

El módulo de usuarios modela la identidad, autenticación y perfiles institucionales del sistema.

Entidades principales:

`persona`: datos personales del usuario y vinculación directa con su rol.

`rol`: catálogo de roles del sistema.

`usuario`: cuenta de acceso e identificación vinculada a una persona.

`administrador`, `profesor`, `estudiante`: perfiles específicos derivados de persona.

Relaciones principales:

`rol 1 ─── 0..* persona`

`persona 1 ─── 0..* usuario`

`persona 1 ─── 0..1 administrador`

`persona 1 ─── 0..1 profesor`

`persona 1 ─── 0..1 estudiante`

## Gestión académica

El módulo académico concentra las entidades necesarias para gestionar materias, unidades, inscripciones, materiales, actividades, entregas y calificaciones.

Entidades principales:

`materia`: espacio curricular asociado opcionalmente a un profesor.

`unidad`: temario o módulo conceptual en el que se organiza una materia.

`inscripcion`: vincula estudiantes con materias.

`material`: recurso publicado en una materia, opcionalmente asociado a una unidad.

`actividad`: tarea o consigna asociada a una materia, opcionalmente asociada a una unidad.

`entrega`: entrega realizada por un estudiante para una actividad.

`nota`: calificación y observaciones registradas por un profesor sobre una entrega.

Relaciones principales:

`profesor 1 ─── 0..* materia`

`materia 1 ─── 0..* unidad`

`materia 1 ─── 0..* inscripcion`

`estudiante 1 ─── 0..* inscripcion`

`materia 1 ─── 0..* material`

`unidad 1 ─── 0..* material`

`materia 1 ─── 0..* actividad`

`unidad 1 ─── 0..* actividad`

`actividad 1 ─── 0..* entrega`

`estudiante 1 ─── 0..* entrega`

`entrega 1 ─── 0..1 nota`

`profesor 1 ─── 0..* nota`

Restricciones y detalles relevantes:

`persona.rol_id`: clave foránea a `rol`.

`usuario.persona_id`: clave foránea única.

`administrador.persona_id`, `profesor.persona_id`, `estudiante.persona_id`: claves foráneas únicas.

`inscripcion`: `materia_id` y `estudiante_id` actúan como FKs.

`nota.entrega_id`: referencia única a `entrega`.

`nota.profesor_id`: referencia nullable al profesor evaluador.

## Módulo NoSQL / MongoDB

El módulo NoSQL administra mensajes de notificación y la trazabilidad del historial de las entregas.

Colecciones principales:

`tipo_notificacion`: catálogo de tipos de notificación (nombre, plantilla, canal, activo).

`notificacion`: mensaje individual o masivo enviado a los usuarios.

`historial_entrega`: trazabilidad de estados y cambios observados en las entregas de los alumnos.

Campos y referencias lógicas:

`notificacion`:
- `tipo_notificacion_codigo`: referencia lógica a `tipo_notificacion.codigo`.
- `usuario_destino_id` y `usuario_origen_id`: referencias lógicas a `usuario.id` en PostgreSQL.
- `referencia_tipo` y `referencia_id`: entidad funcional asociada.

`historial_entrega`:
- `entrega_id`: referencia lógica a `entrega.id` en PostgreSQL.
- `actividad_id`: referencia lógica a `actividad.id` en PostgreSQL.
- `usuario_id`: referencia lógica a `usuario.id` en PostgreSQL.
- Almacena `estado_anterior`, `estado_nuevo`, `motivo_o_feedback` y `metadata`.

Relaciones lógicas:

`tipo_notificacion 1 - - - 0..* notificacion`

`usuario 1 - - - 0..* notificacion (origen/destino)`

`entrega 1 - - - 0..* historial_entrega`

## Módulo previsto Post-MVP

El módulo de foro está documentado como funcionalidad prevista para una etapa posterior al MVP (Post-MVP) en PostgreSQL.

Entidades principales:

`foro`: espacio de discusión asociado de forma única a una materia.

`publicacion`: tema o entrada creada por un profesor dentro de un foro.

`comentario`: respuesta realizada por un estudiante sobre una publicación.

Relaciones principales:

`materia 1 ─── 0..1 foro`

`foro 1 ─── 0..* publicacion`

`profesor 1 ─── 0..* publicacion`

`publicacion 1 ─── 0..* comentario`

`estudiante 1 ─── 0..* comentario`

## Conclusión técnica

El DER actualizado combina PostgreSQL para la persistencia relacional principal (usuarios, estructura académica, actividades, entregas, notas y el módulo de foro Post-MVP) con MongoDB para la gestión flexible de notificaciones y la auditoría del historial de estados de las entregas (`historial_entrega`).