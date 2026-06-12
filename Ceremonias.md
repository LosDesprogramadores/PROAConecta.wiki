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
| DevOps | Docker (backend, frontend, docker-compose, env vars) | Julio |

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

- El Git Workflow acordado define las ramas: `main`, `develop` y ramas de feature por tarea (`feature/backend-setup`, `feature/models`, `feature/docker`, `feature/documentation`).
- La **Definition of Done** acordada para todas las tareas del sprint es: código subido a GitHub, Pull Request existente, revisado por otro integrante, funciona localmente, Docker levanta correctamente, documentación actualizada, criterios de aceptación cumplidos y tarea movida a DONE en el Kanban.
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

Primeros avances concretos en todas las áreas. Marcelo avanzó con la configuración de Django + DRF y PostgreSQL. Emilio y Marcelo tuvieron una versión preliminar del DER lista para revisión del equipo. Alan, Marcelo y Tomás comenzaron a discutir los modelos en base al DER. Tomás continuó con la estructura del proyecto Angular. Julio completó el Dockerfile del backend y comenzó el del frontend. Julio y Maxi avanzaron con los primeros wireframes en Figma. Maxi cerró la primera versión de los User Personas y comenzó a redactar los casos de uso.

**Estado general:** Sin bloqueos. Buen ritmo en backend y documentación.

---

### Daily 3 — 14/05/2025

**Presentes:** Alan, Marcelo, Tomás, Emilio, Julio, Maxi

**Resumen de la reunión**

Revisión de avance a mitad de sprint. Marcelo finalizó la configuración de Django + DRF y comenzó con los modelos en PostgreSQL junto a Alan y Tomás. Emilio y Marcelo cerraron el DER definitivo. Tomás continuó trabajando en la estructura Angular. Julio completó los Dockerfiles de backend y frontend, y trabajaba en el `docker-compose.yml`. Julio y Maxi presentaron al equipo el avance de los wireframes en Figma para recibir feedback. Maxi cerró los casos de uso y coordinó con Alan el inicio de la matriz de trazabilidad. Se acordó priorizar el cierre del `docker-compose` antes del fin del sprint.

**Estado general:** Leve riesgo de tiempo en Docker Compose. Sin bloqueos bloqueantes.

---

### Daily 4 — 18/05/2025

**Presentes:** Alan, Marcelo, Tomás, Emilio, Julio, Maxi

**Resumen de la reunión**

Última daily antes del cierre del sprint. Alan, Marcelo y Tomás cerraron los modelos de PostgreSQL alineados con el DER. Marcelo verificó que el entorno Django + DRF levantaba correctamente. Tomás confirmó el proyecto Angular funcional y listo para el desarrollo de componentes en el próximo sprint. Julio terminó el `docker-compose.yml` con las variables de entorno y realizó pruebas de levantamiento local del stack completo. Julio y Maxi cerraron los prototipos en Figma. Alan finalizó la matriz de trazabilidad. Maxi cerró el backlog refinado y los User Personas. El equipo confirmó que todos los entregables del sprint estaban cubiertos.

**Estado general:** Sprint en condiciones de Review. Sin bloqueos. Todos los entregables cubiertos.

---

*Documento generado por el equipo Los Desprogramadores — PROA Conecta · Sprint 1 · ISPC 2025*
