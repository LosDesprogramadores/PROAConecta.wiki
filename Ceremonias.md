**Ceremonias de Scrum**
Aquí vas a encontrar información clara y organizada sobre las principales ceremonias que guían nuestro proceso de desarrollo ágil, su propósito, frecuencia y cómo las aplicamos dentro del proyecto Proa Conecta.


# Ceremonias Scrum — Sprint 1

## Sprint Planning

📅 **Fecha:** 28 de mayo de 2026
⏱ **Duración:** 60 minutos
👥 **Participantes:** Alan, Marcelo, Tomás, Emilio, Julio, Maxi
🔗 **Presentación:** [Sprint Planning — PROA Conecta Sprint 1](https://docs.google.com/presentation/d/1zzy_9W07TDYSHjrCCHYr1Wxmo0elgLsy/edit?usp=sharing&ouid=104279174511288832774&rtpof=true&sd=true) *(reemplazar con el link real del repo)*

---

### Sprint Goal

> Construir la base técnica y documental inicial de PROA Conecta para permitir el desarrollo incremental del sistema en futuros sprints.

**Metodología:** Scrum · **Duración:** 3 semanas

---

### Ítems del backlog seleccionados para el Sprint

Este sprint no incluyó funcionalidades de usuario finales. El foco estuvo en establecer la infraestructura técnica, la documentación base del proyecto y los primeros prototipos UX. Los ítems trabajados fueron:

| Área | Entregable | Responsable |
|---|---|---|
| Documentación | Refinamiento y mantenimiento del Product Backlog (INVEST) | Maxi |
| Documentación | User Personas | Maxi |
| Documentación | Casos de uso | Maxi |
| Documentación | Matriz de trazabilidad | Alan |
| UX/UI | Wireframes y prototipos en Figma | Julio · Maxi |
| Frontend | Levantar proyecto Angular | Tomás |
| Backend | DER (Diagrama Entidad-Relación) | Marcelo · Emilio |
| Backend | Configuración Django + DRF | Marcelo |
| Backend | Configuración PostgreSQL + Modelos iniciales | Marcelo · Alan · Tomás |


> Ver estado actualizado en el [Milestone del repositorio](https://github.com/LosDesprogramadores/PROAConecta/milestones).

---

### Riesgos e impedimentos identificados

| Riesgo | Estrategia de mitigación |
|---|---|
| Problemas con Docker | Investigación previa y trabajo colaborativo entre integrantes |
| Conflictos en Git | Uso correcto de feature branches por tarea |
| Retrasos académicos | División en tareas pequeñas e independientes |
| Integración Angular / Django | Integración incremental y gradual desde el inicio |
| Sobrecarga documental | Distribución clara por responsable desde el planning |

---

### Notas y acuerdos del planning

- El Git Workflow acordado define las ramas: `main`, `develop` y ramas de feature por tarea (`feature/backend-setup`, `feature/models`, `feature/documentation`).
- La **Definition of Done** acordada para todas las tareas del sprint es: código subido a GitHub, Pull Request existente, revisado por otro integrante, funciona localmente, documentación actualizada, criterios de aceptación cumplidos y tarea movida a DONE en el Kanban.
- Los roles del sprint son: **Maxi** como PM y Scrum Master, **Marcelo, Alan y Tomás** en Backend, **Tomás** en Frontend, **Julio** en DevOps, **Julio y Maxi** en UX/UI, **Maxi y Alan** en Documentación.

---

## Daily Scrums

Cada Daily Scrum tuvo una duración aproximada de 15 minutos y siguió el formato estándar: ¿Qué hice desde la última daily? · ¿Qué voy a hacer hoy? · ¿Tengo algún bloqueo?

---

### Daily 1 — 02/05/2025

**Presentes:** Alan, Marcelo, Tomás, Emilio, Julio, Maxi

**Resumen de la reunión**

Primera reunión de coordinación del sprint. El equipo alineó responsabilidades y arrancó con las tareas de setup. Marcelo comenzó la investigación para la configuración de Django + DRF. Emilio y Marcelo iniciaron el relevamiento para armar el DER. Tomás levantó el proyecto Angular y organizó la estructura inicial de carpetas. Julio investigó la configuración de Docker para el entorno de desarrollo local. Julio y Maxi coordinaron el inicio del trabajo en Figma para los wireframes. Maxi arrancó con el refinamiento del backlog y la revisión INVEST de las historias de usuario.

**Estado general:** Sin bloqueos. El equipo en etapa de setup y planificación técnica.

---

### Daily 2 — 06/05/2025

**Presentes:** Alan, Marcelo, Tomás, Emilio, Julio, Maxi

**Resumen de la reunión**

Primeros avances concretos en todas las áreas. Marcelo avanzó con la configuración de Django + DRF y PostgreSQL. Emilio y Marcelo tuvieron una versión preliminar del DER lista para revisión del equipo. Alan, Marcelo y Tomás comenzaron a discutir los modelos en base al DER. Tomás continuó con la estructura del proyecto Angular. Julio y Maxi avanzaron con los primeros wireframes en Figma. Maxi cerró la primera versión de los User Personas y comenzó a redactar los casos de uso.

**Estado general:** Sin bloqueos. Buen ritmo en backend y documentación.

---

### Daily 3 — 14/05/2025

**Presentes:** Alan, Marcelo, Tomás, Emilio, Julio, Maxi

**Resumen de la reunión**

Revisión de avance a mitad de sprint. Marcelo finalizó la configuración de Django + DRF y comenzó con los modelos en PostgreSQL junto a Alan y Tomás. Emilio y Marcelo cerraron el DER definitivo. Tomás continuó trabajando en la estructura Angular. Julio y Maxi presentaron al equipo el avance de los wireframes en Figma para recibir feedback. Maxi cerró los casos de uso y coordinó con Alan el inicio de la matriz de trazabilidad. .

**Estado general:** .

---

### Daily 4 — 18/05/2025

**Presentes:** Alan, Marcelo, Tomás, Emilio, Julio, Maxi

**Resumen de la reunión**

Última daily antes del cierre del sprint. Alan, Marcelo y Tomás cerraron los modelos de PostgreSQL alineados con el DER. Marcelo verificó que el entorno Django + DRF levantaba correctamente. Tomás confirmó el proyecto Angular funcional y listo para el desarrollo de componentes en el próximo sprint. Julio y Maxi cerraron los prototipos en Figma. Alan finalizó la matriz de trazabilidad. Maxi cerró el backlog refinado y los User Personas. El equipo confirmó que todos los entregables del sprint estaban cubiertos.

**Estado general:** Sprint en condiciones de Review. Sin bloqueos. Todos los entregables cubiertos.

---


## Sprint Retrospective — Sprint 1

### ¿Qué salió bien?

Durante el Sprint 1 pudimos organizarnos y avanzar con la base inicial del proyecto PROA Conecta. Se trabajó en la documentación, el backlog, los casos de uso, la matriz de trazabilidad, los wireframes en Figma, el proyecto Angular, la configuración inicial de Django y el diseño del DER.

También fue positivo dividir las tareas por responsable, ya que eso permitió que cada integrante pudiera avanzar en un área concreta. Las reuniones diarias ayudaron a revisar el progreso y a mantener al equipo alineado.

### ¿Qué se puede mejorar?

Algunas tareas técnicas llevaron más tiempo del esperado, especialmente la configuración del backend, el DER y los modelos de base de datos. Para próximos sprints sería conveniente validar antes las decisiones técnicas para evitar cambios o retrabajo.

También vimos que la documentación fue bastante extensa, por lo que deberíamos mantenerla actualizada durante el sprint y no dejarla para el final.

### Impedimentos o dificultades

No tuvimos bloqueos graves, pero sí identificamos algunos riesgos, como posibles problemas con Docker, conflictos en Git, integración entre Angular y Django, y la carga de tareas académicas.

### Acciones para el próximo sprint

Para el siguiente sprint acordamos trabajar con tareas más pequeñas, hacer Pull Requests más ordenados, revisar mejor los cambios antes de integrarlos y mantener actualizada la documentación del proyecto.

También vamos a priorizar la integración progresiva entre frontend y backend para detectar problemas técnicos con más anticipación.

### Para finalizar, concluímos:

El Sprint 1 cumplió su objetivo principal, que fue dejar preparada la base técnica y documental del proyecto. Como equipo logramos organizarnos, repartir responsabilidades y avanzar sobre los primeros entregables. Para el próximo sprint buscaremos mejorar la coordinación técnica y reducir el retrabajo.


*Documento generado por el equipo Los Desprogramadores — PROA Conecta · Sprint 1 · ISPC 2025*
