# 📋 Ceremonias de Scrum — PROA Conecta

Aquí vas a encontrar información clara y organizada sobre las principales ceremonias que guían nuestro proceso de desarrollo ágil, su propósito, frecuencia y cómo las aplicamos dentro del proyecto PROA Conecta.

---
# Sprint 4

## 🎯 Sprint Planning

* ⏱ **Duración:** 3 semanas
* 👥 **Participantes:** Alan, Marcelo, Tomás, Emilio, Julio, Maxi

### Sprint Goal
Integrar y consolidar las funcionalidades desarrolladas durante los sprints anteriores, realizar pruebas funcionales y de seguridad, corregir errores, mejorar la accesibilidad y preparar **PROA Conecta** para su despliegue y presentación final.

---

### 📋 Historias de Usuario y áreas de trabajo seleccionadas

| US / Área | Título | Descripción |
| :--- | :--- | :--- |
| **US01** | Autenticación y Seguridad | Como usuario quiero iniciar sesión de forma segura y acceder únicamente a las funcionalidades correspondientes a mi rol. |
| **US02 / US04** | Gestión de Docentes y Alumnos | Como administrador quiero gestionar docentes y alumnos para mantener actualizada la información de la institución. |
| **US03** | Navegación Base | Como usuario autenticado quiero navegar entre los módulos del sistema de acuerdo con mis permisos. |
| **US05** | Gestión de Materias | Como administrador quiero gestionar materias y sus datos asociados. |
| **US08** | Gestión de Contenidos | Como docente quiero administrar materiales y recursos vinculados a mis materias. |
| **US09** | Integración y Funcionalidades Complementarias | Como usuario quiero utilizar las funcionalidades complementarias del sistema de manera integrada. |
| **QA** | Pruebas y Validación | Como equipo de desarrollo queremos verificar el funcionamiento del sistema y registrar los errores detectados. |
| **DEVOPS** | Docker y Despliegue | Como equipo queremos ejecutar y desplegar la aplicación de forma reproducible. |
| **DOC** | Documentación Final | Como equipo queremos mantener actualizada la documentación técnica, funcional y de pruebas del proyecto. |

---

### ⚙️ Tareas técnicas por área

#### US01 - Autenticación y Seguridad
* **Backend:** Revisión de autenticación mediante JWT, permisos por rol, protección de endpoints y controles de acceso.
* **Frontend:** Validación de las rutas protegidas y de la navegación según el rol del usuario.
* Revisión de los mecanismos de seguridad y de los errores relacionados con la autenticación.

#### US02 y US04 - Gestión de Docentes y Alumnos
* **Backend:** Revisión de los endpoints de administración y de los filtros por tipo de usuario.
* **Frontend:** Integración de las vistas administrativas con los servicios de la API.
* Validación de las operaciones de consulta, creación, modificación y eliminación según los permisos correspondientes.

#### US03 - Navegación Base
* **Frontend:** Revisión de la navegación general y de la coherencia entre las vistas.
* Verificación de que cada usuario pueda acceder a los módulos habilitados para su rol.
* Corrección de errores de navegación e integración detectados durante las pruebas.

#### US05 - Gestión de Materias
* **Backend:** Validación de los endpoints y de las relaciones entre materias y entidades asociadas.
* **Frontend:** Revisión de los formularios, listados y operaciones administrativas.
* Verificación de la consistencia de los datos intercambiados entre frontend y backend.

#### US08 - Gestión de Contenidos y Materiales
* Revisión de la gestión y consulta de materiales vinculados a las materias.
* Validación de los permisos de acceso a los archivos y recursos.
* Integración con los servicios de almacenamiento y persistencia correspondientes.

#### Integración de funcionalidades complementarias
* Revisión de la búsqueda avanzada, los filtros y la paginación.
* Validación de las funcionalidades de comunicación en tiempo real mediante WebSockets.
* Revisión de las notificaciones y de los mecanismos de comunicación entre usuarios.
* Validación de la exportación de información a PDF y CSV, considerando los filtros aplicados.
* Revisión de los registros de auditoría y de los mecanismos de protección de recursos.

#### QA - Pruebas y Validación
* Ejecución y revisión de los casos de prueba para los perfiles de administrador, docente y alumno.
* Registro de errores e incidencias vinculados con las funcionalidades afectadas.
* Validación de los flujos principales y de los permisos de acceso.
* Revisión de las pruebas automatizadas y de los resultados obtenidos.
* Auditoría de accesibilidad mediante herramientas como Lighthouse y axe-core, complementada con pruebas manuales.

#### DEVOPS - Docker y Despliegue
* Revisión de la configuración de Docker Compose y de los servicios necesarios para ejecutar el sistema.
* Validación de las dependencias entre frontend, backend, PostgreSQL, MongoDB y Redis.
* Revisión de las variables de entorno y de la configuración del entorno de despliegue.
* Verificación del procedimiento de instalación y ejecución documentado en el README.

#### DOC - Documentación Final
* Actualización de la documentación técnica y funcional.
* Revisión de las instrucciones de instalación y ejecución.
* Organización de los casos de prueba, incidencias y resultados de validación.
* Preparación de la documentación para la demostración y la entrega final.

---

## 🗣️ Daily Scrums — Sprint 4

El seguimiento del sprint se centró en la integración de los módulos, la resolución de incidencias y la preparación de la entrega. Se mantuvo la necesidad de mejorar la comunicación entre los integrantes y de dejar registro de los avances y bloqueos.

### Daily 1
* **General:**
  * Revisión de las tareas pendientes y de las incidencias registradas en el repositorio.
  * Organización de prioridades para integrar las funcionalidades desarrolladas en los sprints anteriores.
  * Distribución de las tareas relacionadas con frontend, backend, pruebas y despliegue.
* **Frontend:**
  * Revisión de las vistas principales y de la navegación por roles.
  * Validación de la comunicación con los endpoints del backend.
* **Backend:**
  * Revisión de los endpoints, permisos y respuestas de la API.
  * Identificación de los puntos que requerían pruebas adicionales.
> **Estado general:** Organización del trabajo de integración y priorización de las funcionalidades principales.

### Daily 2
* **Integración:**
  * Revisión de los flujos de autenticación y acceso según los roles.
  * Validación de las funcionalidades de administración y gestión académica.
  * Revisión de los servicios utilizados por las vistas del frontend.
* **Pruebas:**
  * Organización de los casos de prueba por perfil de usuario.
  * Registro de errores detectados y vinculación con las incidencias correspondientes.
> **Estado general:** Trabajo centrado en la integración funcional y en la detección de errores.

### Daily 3
* **Testing y accesibilidad:**
  * Revisión de los resultados de las pruebas funcionales y de seguridad.
  * Evaluación de la accesibilidad de las principales vistas.
  * Identificación de problemas relacionados con el contraste, los controles accesibles y la navegación mediante teclado.
* **DevOps:**
  * Revisión de la configuración de Docker Compose y de los servicios necesarios para ejecutar la aplicación.
  * Análisis de los problemas de compatibilidad entre la configuración de desarrollo y la de despliegue.
> **Estado general:** Validación de los aspectos funcionales y técnicos necesarios para preparar la entrega.

### Daily 4
* **General:**
  * Revisión global de las funcionalidades integradas.
  * Organización de la documentación técnica y de las instrucciones de ejecución.
  * Revisión de las incidencias pendientes y de los resultados registrados en las planillas de pruebas.
  * Preparación de los elementos necesarios para la demostración final.
> **Estado general:** Consolidación del trabajo del sprint y preparación de la entrega del proyecto.

---

## 🔍 Sprint Review — Sprint 4

### Funcionalidades revisadas
* Integración de los módulos principales de PROA Conecta.
* Revisión de la autenticación y de los permisos por rol.
* Validación de las vistas de administración y de las funcionalidades académicas.
* Revisión de la búsqueda, los filtros y la paginación.
* Validación de las funcionalidades de comunicación y notificaciones.
* Revisión de la exportación de datos y del acceso a materiales.
* Ejecución y organización de pruebas funcionales y de seguridad.
* Evaluación de la accesibilidad de la interfaz.
* Revisión de Docker Compose y del procedimiento de despliegue.
* Actualización de la documentación del proyecto.

### Observaciones
La revisión del sprint permitió concentrar en una misma etapa las tareas de integración, validación y documentación. Las planillas de pruebas y las incidencias del repositorio sirvieron como instrumentos para organizar los errores detectados y orientar las tareas de corrección.

---

## 🔄 Sprint Retrospective — Sprint 4

### ¿Qué salió bien?
* ✅ Se mejoró la descomposición de tareas en comparación con sprints anteriores.
* ✅ Se utilizaron incidencias para organizar y dar seguimiento a los errores y funcionalidades pendientes.
* ✅ Se incorporaron revisiones mediante Pull Requests para mejorar el control de los cambios.
* ✅ Se avanzó en la integración entre los distintos componentes del sistema.
* ✅ Se utilizaron planillas de casos de prueba para organizar la validación de las funcionalidades.
* ✅ Se identificó la importancia de la accesibilidad y de la seguridad como parte de la calidad del producto.
* ✅ Se reforzó la necesidad de documentar los procedimientos de instalación, ejecución y despliegue.

### ¿Qué hicimos mal?
* ❌ La comunicación entre los integrantes continuó siendo irregular.
* ❌ Algunos avances y bloqueos no se informaron con suficiente anticipación.
* ❌ La integración entre frontend, backend y despliegue requirió mayor coordinación.
* ❌ La configuración de Docker y del entorno de publicación presentó dificultades.
* ❌ La cantidad de incidencias y tareas pendientes dificultó la priorización del trabajo.
* ❌ Algunas validaciones y correcciones necesitaron más tiempo del previsto.
* ❌ La documentación y las pruebas demandaron una mayor coordinación con las tareas de desarrollo.

### Acciones para futuros sprints
* 📌 Mantener una comunicación periódica sobre avances, bloqueos y tareas pendientes.
* 📌 Dividir las tareas grandes en actividades más pequeñas y verificables.
* 📌 Definir responsables, plazos y criterios de aceptación claros.
* 📌 Mantener las revisiones mediante Pull Requests antes de integrar cambios.
* 📌 Actualizar regularmente el Product Backlog y el estado de las incidencias.
* 📌 Incorporar las pruebas y la documentación durante todo el desarrollo.
* 📌 Verificar la configuración de Docker y el procedimiento de despliegue con anticipación.
* 📌 Mantener la trazabilidad entre requisitos, historias de usuario, funcionalidades, pruebas e incidencias.
* 📌 Registrar los resultados de las pruebas y distinguir entre casos aprobados, fallidos y pendientes de ejecución.

---

## 🏁 Conclusión

El **Sprint 4** se orientó a la integración de las funcionalidades, la validación del sistema y la preparación de **PROA Conecta** para su entrega final. El trabajo permitió reunir las tareas desarrolladas durante los sprints anteriores y abordar aspectos importantes relacionados con la calidad, la accesibilidad, la seguridad, el despliegue y la documentación.

A nivel organizativo, se reforzó el uso de incidencias y Pull Requests como herramientas de seguimiento y control del trabajo. Sin embargo, persistieron desafíos vinculados con la comunicación, la coordinación entre áreas y la administración de las tareas pendientes. Estas experiencias constituyen una base para evaluar el proceso de desarrollo y mejorar la planificación y el trabajo colaborativo en futuros proyectos.


---

## Sprint 3

### Sprint Planning

📅 **Fecha:** Septiembre de 2026  
⏱ **Duración:** 3 semanas  
👥 **Participantes:** Alan, Marcelo, Tomás, Emilio, Julio, Maxi

#### Sprint Goal

> Lograr una navegación fluida, permitiendo que los usuarios puedan utilizar el flujo principal del sistema (Login, Dashboard, Materias y Actividades) de una forma dinámica, acorde a sus roles y carga de datos.

#### Historias de Usuario seleccionadas

| US | Título | Descripción |
|---|---|---|
| US01 | Autenticación | Como usuario del sistema quiero iniciar sesión para acceder de forma segura a las funcionalidades correspondientes a mi rol |
| US03 | Navegación Base | Como usuario autenticado quiero navegar entre los módulos del sistema desde cualquier pantalla |
| US05 | Gestión de Materias | Como administrador quiero gestionar materias |
| US02 | Gestión de Materias | Como administrador quiero gestionar docentes|
| US04 | Gestión de Materias | Como administrador quiero gestionar alumnos|
| US08 | Gestión de Actividades | Como docente quiero subir materiales y recursos a mis materias |

#### Tareas técnicas por historia

**US01 - Autenticación:**
- Backend: Endpoint de login (JWT), sistema de roles (docente/alumno) en Django, configuración de PostgreSQL
- Frontend: Implementación de guards de navegación en Angular (AuthGuard) y almacenamiento/refresco del Bearer Token en localStorage / sessionStorage

**US03 - Navegación Base:**
- Backend: Endpoint de perfil/persona para retornar los datos del usuario autenticado y su rol activo.
- Frontend: Consumo dinámico del endpoint de usuario en el Header/Sidebar; eliminación de datos hardcodeados en la navegación (exceptuando actividades y notificaciones) y redirección condicional al Dashboard según el rol.

**US05 - Gestión de Materias y Unidades:**
- **Backend:** Endpoints CRUD para la entidad Materia y creación de endpoints para la gestión de **Unidades** asociadas (`/api/materias/`, `/api/unidades/`).
- **Frontend:** Vistas completas de administración en Angular para crear, listar, editar y eliminar materias; integración del servicios y sistema centralizado de notificaciones flotantes (*Toast*) para feedback visual.

**US02 & US04 - Gestión de Docentes y Alumnos (Admin):**
- **Backend:** Endpoints de gestión para Personas filtrados por rol.
- **Frontend:** Formularios y tablas dinámicas con operaciones CRUD completas para la administración de docentes y alumnos, con alertas *Toast* de confirmación/error.

**US08 - Gestión de Contenidos:**
- **Backend:** Endpoints para la consulta de unidades, material general y recursos por materia. Configuración e integración inicial con **MongoDB** (conexión probada) para futura persistencia de archivos/logs.
- **Frontend:** Maquetación e integración de la vista detallada de la materia, desplegando sus unidades y materiales correspondientes según el usuario. *(Queda en desarrollo la lógica avanzada de entregas de actividades)*.

---

### Daily Scrums — Sprint 3

Debido a dificultades para coordinar horarios en común, las reuniones de seguimiento se adaptaron a un formato escrito y asíncrono a través de WhatsApp.

#### Daily 1

**Backend:**
- Alan y Marcelo desarrollaron los endpoints backend para la gestión de Unidades y ajustaron la segmentación de datos por rol.
- Se realizaron pruebas iniciales de conexión con la base de datos **MongoDB** para verificar su funcionamiento.

**Frontend:**
- Tomás y Emilio avanzaron en la eliminación de datos *hardcodeados* en la interfaz, conectando la navegación y el Navbar para consumir la información real del usuario autenticado.

**Estado general:** Sin bloqueos. Trabajo enfocado en reemplazar mocks por servicios HTTP.

#### Daily 2

**Backend:**
- Marcelo y Alan completaron la lógica de endpoints para la gestión de personas (filtrado por docentes y alumnos) para el panel de administración.

**Frontend:**
- Julio implemento la gestión visual (CRUD) en la sección administrativa para docentes, alumnos y materias.
- Maxi integró el sistema global de notificaciones flotantes (*Toast*) para brindar retroalimentación en todas las acciones de la app.

**Estado general:** Sin bloqueos. Buen ritmo en la integración de paneles de administración.

#### Daily 3

**Backend:**
- Validación en Postman de los endpoints de Unidades y Materias Asignadas.
- Preparación del entorno para la definición de modelos en MongoDB (planificado para el siguiente sprint).

**Frontend:**
- Tomás y Emilio conectaron la vista detallada de materias para que renderice dinámicamente sus unidades y material de estudio asociado.
- Maxi rediseño y ajuste visual en la vista de presentación del perfil docente.

**Estado general:** En proceso de pruebas de integración.

#### Daily 4

**General:**
- Pruebas de integración frontend-backend sobre el flujo de administración y navegación por roles.
- El módulo de **Notificaciones/Alertas del sistema** requiere trabajo adicional, quedando con su desarrollo iniciado pero no finalizado.
- Se actualizó la documentación del proyecto, CHANGELOG (`0.2.0-alpha`) y actas de ceremonias.

**Estado general:** Sprint finalizado con éxito en los módulos clave de navegación y administración.

---

### Sprint Retrospective — Sprint 3

#### ¿Qué salió bien?

- ✅ Las tareas se analizaron bien y se tomo en consideración el sprint anterior y las tareas fueron más átomicas
- ✅ Comenzamos a dejar dudas en los canales pertinente del discord, para que fuera más dinamica la resolución de problemas y flujo de trabajo.
- ✅ Commits descriptivos y siguiendo la semantica de Commit Convention
- ✅ Avance sólido en los endpoints y conexiones de la API. Integración de MongoDB.

#### ¿Qué hicimos mal?

- ❌ Mala comunicación entre el grupo
- ❌ Ritmos de entrega desfasados: Tareas estancadas que retrasaron la integración general.
- ❌ Commits no atómicos: No estamos subiendo cambios chicos.
- ❌ Falta de visibilidad diaria
- ❌ Falta de previsión de agendas
- ❌ Centrarse en solamente las tareas asignadas.
- ❌ No haber realizado algún pull request en el sprint.

#### Acciones para el próximo sprint

- 📌 Mejorar la comunicación entre equipos.
- 📌 Medir tareas con "Talles de Ropa": Para combatir el problema de las tareas muy abarcativas, clasifíquenlas en S, M, L o XL
- 📌 Revisiones cruzadas obligatorias: Antes de unir el código nuevo al proyecto, al menos un compañero debe darle el visto bueno (Pull Request)
- 📌 Criterio de "Definición de Hecho" (Definition of Done): Establezcan qué significa exactamente que una tarea esté "terminada"
- 📌 Tiempos claros: Acordar plazos intermedios y reportar avances semanales para evitar demoras prolongadas.

#### Conclusión

El Sprint 3 marcó un avance significativo en la madurez técnica del proyecto: se logró una descomposición de tareas más atómica, un historial de Git más limpio mediante Commit Conventions y una sólida integración con la API y MongoDB. No obstante, el sprint puso en evidencia desafíos importantes en la dinámica de trabajo en equipo, como desfasajes en los tiempos de entrega, baja visibilidad del avance diario y una marcada fragmentación del esfuerzo (trabajo en silos).

---

## Sprint 2

### Sprint Planning

📅 **Fecha:** Agosto de 2026  
⏱ **Duración:** 3 semanas  
👥 **Participantes:** Alan, Marcelo, Tomás, Emilio, Julio, Maxi

#### Sprint Goal

> Desarrollar el núcleo funcional de PROA Conecta, permitiendo que los usuarios puedan iniciar sesión y utilizar el flujo principal del sistema (Login, Dashboard, Materias y Actividades).

#### Historias de Usuario seleccionadas

| US | Título | Descripción |
|---|---|---|
| US01 | Autenticación | Como usuario del sistema quiero iniciar sesión para acceder de forma segura a las funcionalidades correspondientes a mi rol |
| US03 | Navegación Base | Como usuario autenticado quiero navegar entre los módulos del sistema desde cualquier pantalla |
| US05 | Gestión de Materias | Como administrador quiero gestionar materias |
| US09 | Gestión de Actividades | Como docente quiero crear actividades evaluables asociadas a una materia |

#### Tareas técnicas por historia

**US01 - Autenticación:**
- Backend: Endpoint de login (JWT), sistema de roles (docente/alumno) en Django, configuración de PostgreSQL
- Frontend: Login estático en Angular y preparación para consumo de API

**US03 - Navegación Base:**
- Frontend: Estructura de carpetas, layouts base (header, sidebar, footer), vista Home y Dashboard dinámico según rol

**US05 - Gestión de Materias:**
- Backend & Frontend: Modelos según DER, endpoints CRUD de Materia, vista de listado en Angular

**US09 - Gestión de Actividades:**
- Backend & Frontend: Modelos, endpoints de Actividad, vistas integradas

---

### Daily Scrums — Sprint 2

Debido a dificultades para coordinar horarios en común, las reuniones de seguimiento se adaptaron a un formato escrito y asíncrono a través de WhatsApp.

#### Daily 1

**Frontend:**
- Tomás implementó login estático y comenzó estructurar las vistas del rol estudiante junto a Emilio
- Maxi organizó al equipo para basar el diseño en componentes reutilizables según el rol, asumiendo la vista docente
- Julio tomó la vista de administrador
- Maxi confirmó haber finalizado el diseño del footer
- Emilio completó la vista home, layout principal, organizó las rutas y avanzó en el análisis del dashboard

**Backend:**
- Alan y Marcelo generaron el endpoint de Persona (gestión de roles y usuarios para dashboard admin)
- Marcelo incorporó SimpleJWT para autenticación con refresh de 300 minutos mediante Bearer Token
- Próximo paso: avanzar con el módulo académico, específicamente Materias

**Estado general:** Sin bloqueos.

#### Daily 2

**Backend:** Migración de modelos a PostgreSQL y configuración de la estructura base del CRUD

**Frontend:** Desarrollo de vistas de Materias y Actividades en Angular, definición de estructura de servicios HTTP (materia.service.ts, actividad.service.ts)

**Estado general:** Sin bloqueos. Trabajo constante en separación de componentes y modelado de datos.

#### Daily 3

**Backend:** Ajustes finales en sistema de roles y validación de endpoints principales en Postman

**Frontend:** Pruebas de integración del contrato de API para login (`/api/auth/login/`) con el frontend

**Estado general:** Ajustando recepción del Bearer Token en Angular para mantener sesión activa.

#### Daily 4

**General:**
- Tomás unificó las vistas desarrolladas
- Maxi actualizó Plan de Gestión de la Configuración, CHANGELOG y documentó ceremonias del sprint
- Julio realizó dockerización de emergencia tras descubrir que la entrega debía ser dockerizada

**Imprevisto:** Al levantar contenedores en Docker, la base de datos (configurada localmente) no funcionaba correctamente. Tras resolver el problema, los entregables quedaron funcionales.

**Estado general:** Bloqueo resuelto. Entregables listos para demostrar flujo base.

---

### Sprint Retrospective — Sprint 2

#### ¿Qué salió bien?

- ✅ Avance sólido en las vistas del frontend
- ✅ Manejo del token implementado con éxito en backend y frontend
- ✅ Conexión del frontend con la base de datos lograda
- ✅ Como equipo, superamos la inercia inicial del proyecto

#### ¿Qué hicimos mal?

- ❌ **Falta de previsión:** No estábamos al tanto del requisito de dockerización. Julio tuvo que trabajar a último momento, causando complicaciones porque la BD estaba configurada localmente
- ❌ Las tareas planteadas fueron muy generales y abarcativas
- ❌ Poca comunicación e insuficiente informe de avances entre integrantes
- ❌ Se trabajó en silos: frontend y backend como si fueran proyectos distintos
- ❌ Dependencia de instrucciones frágiles (README con comandos largos, creación manual de entidades)
- ❌ Faltó ajustar detalles en Figma tras las correcciones sugeridas

#### Acciones para el próximo sprint

- 📌 Dividir el trabajo en tareas más atómicas usando "Talles de Ropa" (S, M, L, XL)
- 📌 Mejorar comunicación usando canales Discord pertinentes para que todo el equipo esté al tanto
- 📌 Implementar Actas obligatorias de Discord: si hay llamadas rápidas fuera de horario, dejar resumen escrito
- 📌 Exigir revisiones cruzadas obligatorias: al menos un compañero debe aprobar PR antes de unir código
- 📌 Redactar commits descriptivos en el repositorio
- 📌 Definir claramente el Criterio de "Definición de Hecho" (Definition of Done) para establecer qué significa exactamente que una tarea esté "terminada"

#### Conclusión

El Sprint 2 permitió desarrollar el núcleo funcional del sistema. Como equipo identificamos puntos de mejora claros en comunicación, división de tareas y previsión de requisitos técnicos. Para próximos sprints aplicaremos estas lecciones para mejorar la eficiencia y la colaboración.

---

## Sprint 1

### Sprint Planning

📅 **Fecha:** 28 de mayo de 2026  
⏱ **Duración:** 60 minutos  
👥 **Participantes:** Alan, Marcelo, Tomás, Emilio, Julio, Maxi

#### Sprint Goal

> Construir la base técnica y documental inicial de PROA Conecta para permitir el desarrollo incremental del sistema en futuros sprints.

**Metodología:** Scrum · **Duración:** 3 semanas

#### Ítems del backlog seleccionados

Este sprint no incluyó funcionalidades de usuario finales. El foco estuvo en establecer la infraestructura técnica, la documentación base del proyecto y los primeros prototipos UX.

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

#### Riesgos e impedimentos identificados

| Riesgo | Estrategia de mitigación |
|---|---|
| Problemas con Docker | Investigación previa y trabajo colaborativo entre integrantes |
| Conflictos en Git | Uso correcto de feature branches por tarea |
| Retrasos académicos | División en tareas pequeñas e independientes |
| Integración Angular / Django | Integración incremental y gradual desde el inicio |
| Sobrecarga documental | Distribución clara por responsable desde el planning |

#### Notas y acuerdos del planning

- El Git Workflow acordado define las ramas: `main`, `develop` y ramas de feature por tarea (`feature/backend-setup`, `feature/models`, `feature/documentation`).
- La **Definition of Done** acordada para todas las tareas es: código subido a GitHub, Pull Request existente, revisado por otro integrante, funciona localmente, documentación actualizada, criterios de aceptación cumplidos y tarea movida a DONE en el Kanban.
- Roles del sprint:
  - **PM/Scrum Master:** Maxi
  - **Backend:** Marcelo, Alan, Tomás
  - **Frontend:** Tomás
  - **DevOps:** Julio
  - **UX/UI:** Julio, Maxi
  - **Documentación:** Maxi, Alan

---

### Daily Scrums — Sprint 1

Cada Daily Scrum tuvo una duración aproximada de 15 minutos y siguió el formato estándar: ¿Qué hice desde la última daily? · ¿Qué voy a hacer hoy? · ¿Tengo algún bloqueo?

#### Daily 1 — 02/05/2025

**Presentes:** Alan, Marcelo, Tomás, Emilio, Julio, Maxi

Primera reunión de coordinación del sprint. El equipo alineó responsabilidades y arrancó con las tareas de setup:
- Marcelo comenzó la investigación para la configuración de Django + DRF
- Emilio y Marcelo iniciaron el relevamiento para armar el DER
- Tomás levantó el proyecto Angular y organizó la estructura inicial de carpetas
- Julio investigó la configuración de Docker para el entorno de desarrollo local
- Julio y Maxi coordinaron el inicio del trabajo en Figma para los wireframes
- Maxi arrancó con el refinamiento del backlog y la revisión INVEST de las historias de usuario

**Estado general:** Sin bloqueos. El equipo en etapa de setup y planificación técnica.

#### Daily 2 — 06/05/2025

**Presentes:** Alan, Marcelo, Tomás, Emilio, Julio, Maxi

Primeros avances concretos en todas las áreas:
- Marcelo avanzó con la configuración de Django + DRF y PostgreSQL
- Emilio y Marcelo tuvieron una versión preliminar del DER lista para revisión
- Alan, Marcelo y Tomás comenzaron a discutir los modelos en base al DER
- Tomás continuó con la estructura del proyecto Angular
- Julio y Maxi avanzaron con los primeros wireframes en Figma
- Maxi cerró la primera versión de los User Personas y comenzó a redactar los casos de uso

**Estado general:** Sin bloqueos. Buen ritmo en backend y documentación.

#### Daily 3 — 14/05/2025

**Presentes:** Alan, Marcelo, Tomás, Emilio, Julio, Maxi

Revisión de avance a mitad de sprint:
- Marcelo finalizó la configuración de Django + DRF y comenzó con los modelos en PostgreSQL junto a Alan y Tomás
- Emilio y Marcelo cerraron el DER definitivo
- Tomás continuó trabajando en la estructura Angular
- Julio y Maxi presentaron al equipo el avance de los wireframes en Figma para recibir feedback
- Maxi cerró los casos de uso y coordinó con Alan el inicio de la matriz de trazabilidad

**Estado general:** Buen progreso. Sin bloqueos.

#### Daily 4 — 18/05/2025

**Presentes:** Alan, Marcelo, Tomás, Emilio, Julio, Maxi

Última daily antes del cierre del sprint:
- Alan, Marcelo y Tomás cerraron los modelos de PostgreSQL alineados con el DER
- Marcelo verificó que el entorno Django + DRF levantaba correctamente
- Tomás confirmó el proyecto Angular funcional y listo para el desarrollo de componentes
- Julio y Maxi cerraron los prototipos en Figma
- Alan finalizó la matriz de trazabilidad
- Maxi cerró el backlog refinado y los User Personas
- El equipo confirmó que todos los entregables del sprint estaban cubiertos

**Estado general:** Sprint en condiciones de Review. Sin bloqueos. Todos los entregables cubiertos.

---

### Sprint Retrospective — Sprint 1

#### ¿Qué salió bien?

- Se logró organizarse y avanzar con la base inicial del proyecto PROA Conecta
- Se trabajó con éxito en documentación, backlog, casos de uso, matriz de trazabilidad, wireframes, proyecto Angular, configuración de Django y diseño del DER
- Dividir las tareas por responsable permitió que cada integrante avanzara en un área concreta
- Las reuniones diarias ayudaron a revisar el progreso y mantener al equipo alineado

#### ¿Qué se puede mejorar?

- Algunas tareas técnicas llevaron más tiempo de lo esperado (backend, DER, modelos de BD)
- La documentación fue extensa y se dejó para el final
- Se debería validar antes las decisiones técnicas para evitar cambios o retrabajo
- Mantener documentación actualizada durante el sprint, no al final

#### Impedimentos o dificultades

No hubo bloqueos graves, pero se identificaron riesgos: posibles problemas con Docker, conflictos en Git, integración entre Angular y Django, y carga de tareas académicas.

#### Acciones para el próximo sprint

- Trabajar con tareas más pequeñas
- Hacer Pull Requests más ordenados
- Revisar mejor los cambios antes de integrarlos
- Mantener actualizada la documentación del proyecto
- Priorizar la integración progresiva entre frontend y backend para detectar problemas con anticipación

#### Conclusión

El Sprint 1 cumplió su objetivo principal de dejar preparada la base técnica y documental del proyecto. Como equipo logramos organizarnos, repartir responsabilidades y avanzar sobre los primeros entregables. Para el próximo sprint buscaremos mejorar la coordinación técnica y reducir el retrabajo.

---

**Documento generado por el equipo Los Desprogramadores — PROA Conecta · ISPC 2026**