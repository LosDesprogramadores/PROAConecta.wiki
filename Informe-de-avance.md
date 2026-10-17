# 📑 Informe de Avance de Proyecto — PROA Conecta

<details>
<summary><h2>📄 Reporte Ejecutivo de Cierre: Sprint 2</h2></summary>

### 📋 Información General

| Parámetro | Detalle |
| :--- | :--- |
| **Proyecto** | PROA Conecta |
| **Periodo** | Agosto de 2026 (Sprint 2 — 3 semanas) |
| **Integrantes** | Alan, Marcelo, Tomás, Emilio, Julio, Maxi |
| **Sprint Goal** | Desarrollar el núcleo funcional de PROA Conecta, permitiendo inicio de sesión seguro y flujo navegable por roles (Login, Dashboard, Materias y Actividades). |

---

### 1. Planificación vs. Logros del Sprint

Durante el Sprint 2 se abordó la construcción del núcleo operativo del sistema. A continuación se detalla el cumplimiento de las Historias de Usuario (US) y sus tareas técnicas asociadas:

| US | Título / Alcance | Implementación Técnica Realizada | Estado |
| :---: | :--- | :--- | :---: |
| **US01** | Autenticación de Usuarios | **Backend:** Endpoint de login JWT (`SimpleJWT`, Bearer Token con expiración/refresh), roles (Docente/Alumno) en Django y persistencia PostgreSQL.<br>**Frontend:** Formulario de login en Angular integrado al consumo de la API (`/api/auth/login/`). | `COMPLETADO` |
| **US03** | Navegación Base & Layout | **Frontend:** Estructura de carpetas, layouts base (Header, Sidebar, Footer), vista Home y Dashboard dinámico según rol. | `COMPLETADO` |
| **US05** | Gestión de Materias | **Backend & Frontend:** Modelos según DER, endpoints CRUD de Materias, vistas de listado y servicio `materia.service.ts` en Angular. | `COMPLETADO` |
| **US09** | Gestión de Actividades | **Backend & Frontend:** Modelos y endpoints de Actividades evaluables asociadas a materias, vistas integradas y `actividad.service.ts`. | `PARCIAL` |

---

### 2. Problemas Surgidos y Desafíos Técnicos

> [!WARNING]
> **Imprevisto Principal: Dockerización y Configuración de Entornos**
> 
> Durante la etapa de cierre se identificó la exigencia de entrega mediante contenedores Docker. Los entornos de desarrollo locales estaban configurados de forma nativa sin aislamiento, la base de datos falló al desplegar sobre Docker.
> 
> **Solución aplicada:** Se ejecutó una dockerización de emergencia (a cargo de Julio), reconfigurando la vinculación con la base de datos configurada localmente hasta lograr contenedores plenamente funcionales.

---

### 3. Tareas Pendientes, Deuda Técnica y Causas

* **Prototipado en Figma:** Faltó aplicar los ajustes finales derivados de las correcciones y sugerencias previas.
* **Fragilidad de Entornos:** Alta dependencia de instrucciones manuales en el `README.md` (comandos extensos y creación manual de entidades).
* **Trabajo en Silos:** Frontend y Backend avanzaron de manera independiente, generando fricciones e inconvenientes de último momento al integrar los tokens JWT con los servicios HTTP de Angular.

---

### 4. Lecciones Aprendidas y Acciones Correctoras (Sprint 3)

| Debilidades Detectadas en Retrospectiva | Acciones Comprometidas para Sprint 3 |
| :--- | :--- |
| ❌ Falta de previsión sobre requerimientos de infraestructura (Docker). | 📌 **Estimación Atómica:** Dividir historias en tareas pequeñas utilizando *Talles de Ropa* (S, M, L, XL). |
| ❌ Tareas del backlog demasiado generales e imprecisas. | 📌 **Definition of Done (DoD):** Definir criterios estrictos para declarar tareas como "Terminadas". |
| ❌ Dificultades de coordinación síncrona (migración a WhatsApp). | 📌 **Revisiones Cruzadas:** Exigir al menos 1 aprobación de Pull Request (PR) previa integración a `main`. |
| ❌ Poca visibilidad del trabajo entre áreas (Frontend/Backend). | 📌 **Canales y Actas:** Obligatoriedad de redactar actas resumidas en Discord tras reuniones cortas. |

---

### 5. Cronograma y Seguimiento del Proyecto

El seguimiento cronológico de las tareas, la reprogramación de semanas y el estado del backlog se encuentran documentados en el diagrama de Gantt del equipo:

📊 **[Ver Diagrama de Gantt del Proyecto (Google Sheets)](https://docs.google.com/spreadsheets/d/1t_hPGU_5z2sEl9CAk6NEPQPHgITvLz-M0Q7t7xo7rpU/edit?gid=0#gid=0)**

</details>

---

<details>
<summary><h2>📄 Reporte Ejecutivo de Cierre: Sprint 3</h2></summary>

### 📋 Información General

| Parámetro | Detalle |
|---|---|
| **Proyecto** | PROA Conecta |
| **Periodo** | Septiembre de 2026 (Sprint 3 — 3 semanas) |
| **Integrantes** | Alan, Marcelo, Tomás, Emilio, Julio, Maxi |
| **Sprint Goal** | Lograr una navegación fluida y dinámica, permitiendo que los usuarios (Admin, Docente y Alumno) accedan a su contenido según su rol mediante la integración de datos reales, completando la gestión administrativa (CRUDs) y la visualización detallada de materias y unidades. |

---

### 1. Planificación vs. Logros del Sprint

Durante el Sprint 3 se eliminaron los datos *hardcodeados* principales y se completó el panel de administración junto a la carga dinámica de contenidos académicos. A continuación se detalla el cumplimiento de las Historias de Usuario (US):

| US | Título / Alcance | Implementación Técnica Realizada | Estado |
|---|---|---|---|
| **US01** | Autenticación y Persistencia | **Backend:** Emisión y validación de JWT adaptada para roles segmentados en endpoints protegidos.<br>**Frontend:** Implementación de `AuthGuard`, almacenamiento/refresco del Bearer Token y prevención de sesiones no autorizadas. | **COMPLETADO** |
| **US03** | Navegación Base Dinámica | **Backend:** Endpoint de perfil/persona para retornar datos reales del usuario.<br>**Frontend:** Consumo dinámico en Header y Navbar; desuso de componentes *hardcodeados* y redirección dinámica por rol. | **COMPLETADO** |
| **US05** | Gestión de Materias y Unidades | **Backend:** Endpoints CRUD para Materias y Unidades (`/api/materias/`, `/api/unidades/`).<br>**Frontend:** Vistas de administración en Angular para crear, listar, editar y eliminar materias, integrando notificaciones flotantes (*Toast*). | **COMPLETADO** |
| **US02 & US04** | Gestión de Docentes y Alumnos | **Backend:** Endpoints para Personas filtrados por rol (`?rol=docente`, `?rol=alumno`).<br>**Frontend:** Formularios y tablas dinámicas con operaciones CRUD completas y alertas *Toast* para el administrador. | **COMPLETADO** |
| **US08** | Gestión de Contenidos & MongoDB | **Backend:** Endpoints para consulta de materias asignadas, unidades y recursos. Conexión y pruebas exitosas con **MongoDB**.<br>**Frontend:** Vista detallada de materia con sus unidades y material correspondiente. | **PARCIAL**<br>*(Sin entregas activas)* |

---

### 2. Problemas Surgidos y Desafíos Técnicos

> [!WARNING]
> **Imprevisto Principal: Integración Incompleta de Notificaciones y Módulos Avanzados**
> 
> Durante la integración final, se identificó que el módulo de **Notificaciones/Alertas del sistema** y la lógica interactiva de **entrega de Actividades** quedaron con su desarrollo iniciado pero no completamente finalizados entre frontend y backend.
> 
> **Solución/Estrategia:** Se priorizó el cierre de los CRUDs administrativos y la navegación dinámica de materias, postergando la definición de modelos en MongoDB y el módulo de notificaciones avanzadas para el Sprint 4.

---

### 3. Tareas Pendientes, Deuda Técnica y Causas

* **Modelado en MongoDB:** Aunque se comprobó y validó la conexión técnica con la base de datos NoSQL, la creación y migración de modelos específicos quedó diferida para el próximo sprint.
* **Ritmos de Entrega Desfasados:** Existieron tareas estancadas que retrasaron la integración general debido a la falta de comunicación sobre avances diarios.
* **Proceso de Git/GitHub Incompleto:** Se detectaron commits de gran tamaño (no atómicos) y una falta de uso de **Pull Requests (PR)** con revisión cruzada previa a la integración de código.
* **Módulo de Notificaciones:** Desarrollo iniciado en este sprint pero pendiente de finalización técnica.

---

### 4. Lecciones Aprendidas y Acciones Correctoras (Sprint 4)

| Debilidades Detectadas en Retrospectiva | Acciones Comprometidas para Sprint 4 |
|---|---|
| ❌ Mala comunicación y falta de visibilidad diaria del trabajo. | 📌 **Visibilidad e Interacción:** Incrementar la dinámica de resolución de problemas en los canales dedicados de Discord. |
| ❌ Tareas muy abarcativas y ritmos de entrega desfasados. | 📌 **Estimación con Talles de Ropa:** Medir e independizar tareas usando tamaños **S, M, L y XL** con plazos intermedios. |
| ❌ Commits no atómicos y falta de Pull Requests. | 📌 **Revisiones Cruzadas Obligatorias:** Exigir al menos un visto bueno en PR antes de fusionar código nuevo a las ramas principales. |
| ❌ Fricciones en la integración de entregables. | 📌 **Definición de Hecho (DoD) & Tiempos:** Aplicar criterios estrictos de finalización y reportar avances semanales. |

---

### 5. Cronograma y Seguimiento del Proyecto

El seguimiento cronológico de las tareas, la reprogramación de semanas y el estado del backlog se encuentran documentados en el diagrama de Gantt del equipo:

📊 **[Ver Diagrama de Gantt del Proyecto (Google Sheets)](https://docs.google.com/spreadsheets/d/1t_hPGU_5z2sEl9CAk6NEPQPHgITvLz-M0Q7t7xo7rpU/edit?gid=0#gid=0)**

</details>

---

<details open>
<summary><h2>📄 Reporte Ejecutivo de Cierre: Sprint 4</h2></summary>

### 📋 Información General

| Parámetro | Detalle |
| :--- | :--- |
| **Proyecto** | PROA Conecta |
| **Periodo** | Octubre de 2026 (Sprint 4 — 4 semanas) |
| **Integrantes** | Alan Darel Marini, Carlos Maximiliano Scarpatti Vazquez, Julio Martin, Tomás Monton, Emilio Romero, Marcelo Portillo |
| **Sprint Goal** | Integrar y consolidar las funcionalidades desarrolladas durante los sprints anteriores, realizar pruebas funcionales y de seguridad, corregir errores, mejorar la accesibilidad y preparar PROA Conecta para su despliegue y presentación final. |

---

### 1. Planificación vs. Logros del Sprint

Durante el Sprint 4 el enfoque principal se alejó del desarrollo de nuevas características para centrarse en la integración, consolidación de módulos, testing (QA) y despliegue (DevOps). A continuación se detalla el cumplimiento de las áreas de trabajo:

| US / Área | Título / Alcance | Implementación Técnica Realizada | Estado |
| :---: | :--- | :--- | :---: |
| **US01 & US03** | Autenticación, Seguridad y Navegación | **Backend/Frontend:** Revisión de autenticación JWT, protección de endpoints, permisos por rol y validación de rutas protegidas según el módulo habilitado. | `COMPLETADO` |
| **US02, US04 & US05** | Gestión Administrativa y Académica | **Backend/Frontend:** Consolidación de vistas con la API para consulta, creación, modificación y eliminación de Docentes, Alumnos y Materias, verificando consistencia de datos. | `COMPLETADO` |
| **US08 & US09** | Contenidos y Funcionalidades Integradas | **Full Stack:** Revisión de acceso a materiales, websockets, notificaciones, filtros avanzados y exportación de información a PDF y CSV. | `COMPLETADO` |
| **QA & DOC** | Pruebas, Validación y Documentación Final | **QA/DOC:** Ejecución de casos de prueba, auditoría de accesibilidad (Lighthouse, axe-core/WAVE), y actualización de documentación técnica/funcional. | `COMPLETADO` |
| **DEVOPS** | Docker y Despliegue | **Infraestructura:** Configuración de Docker Compose, validación de dependencias (PostgreSQL, MongoDB, Redis) y variables de entorno para despliegue reproducible. | `COMPLETADO` |

---

### 2. Problemas Surgidos y Desafíos Técnicos

> [!WARNING]
> **Imprevisto Principal: Integración de Entornos y Despliegue en Docker**
> 
> Durante la fase de consolidación, la integración conjunta entre frontend, backend y el entorno de publicación generó fricciones. La configuración de Docker Compose presentó dificultades y problemas de compatibilidad entre el entorno de desarrollo y el de despliegue, sumado a que la gran cantidad de incidencias dificultó la priorización inicial del trabajo.
> 
> **Solución aplicada:** Se reforzó el uso de incidencias (issues) y planillas de casos de prueba para organizar y rastrear los errores. Se implementó estrictamente el flujo de revisiones mediante **Pull Requests (PR)** para controlar los cambios antes de su integración.

---

### 3. Tareas Pendientes, Deuda Técnica y Causas

- **Comunicación Irregular:** La comunicación entre los integrantes continuó presentando baches; algunos avances y bloqueos (especialmente en la integración) no se informaron con la anticipación necesaria.
- **Tiempos de Corrección Subestimados:** Ciertas validaciones funcionales, de seguridad y la resolución de errores estructurales requirieron más tiempo del previsto originalmente.
- **Sincronización de Tareas Transversales:** Las actividades de documentación final y el diseño de pruebas exhaustivas demandaron un esfuerzo de coordinación mayor al estimado en paralelo a las tareas de desarrollo y fix de bugs.

---

### 4. Lecciones Aprendidas y Acciones Correctoras (Para futuros proyectos)

| Debilidades Detectadas en Retrospectiva | Acciones a Mantener e Incorporar |
| :--- | :--- |
| ❌ Comunicación irregular y reporte tardío de bloqueos. | 📌 **Comunicación Periódica:** Mantener seguimiento activo sobre avances, bloqueos y tareas pendientes definiendo responsables y plazos claros. |
| ❌ Dificultad para priorizar un alto volumen de incidencias y tareas. | 📌 **Descomposición de Tareas:** Dividir tareas grandes en actividades más pequeñas y verificables (tallas de ropa) con criterios de aceptación claros. |
| ❌ Fricciones en la integración del código y problemas de infraestructura. | 📌 **Control de Cambios Temprano:** Mantener obligatoriamente revisiones mediante Pull Requests y verificar la configuración de Docker/despliegue con anticipación. |
| ❌ Pruebas y documentación relegadas al final del flujo. | 📌 **Trazabilidad y QA Continuo:** Incorporar pruebas y documentación durante todo el ciclo de desarrollo, registrando resultados (aprobados, fallidos, pendientes). |

---

### 5. Cronograma y Seguimiento del Proyecto

El seguimiento cronológico de las tareas, la reprogramación de semanas y el estado del backlog se encuentran documentados en el diagrama de Gantt del equipo:

📊 **[Ver Diagrama de Gantt del Proyecto (Google Sheets)](https://docs.google.com/spreadsheets/d/1t_hPGU_5z2sEl9CAk6NEPQPHgITvLz-M0Q7t7xo7rpU/edit?gid=0#gid=0)**

</details>

**Reporte generado por el equipo Los Desprogramadores — PROA Conecta · ISPC 2026**