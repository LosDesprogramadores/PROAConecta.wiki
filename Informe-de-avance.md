# 📑 Informe de Avance de Proyecto — PROA Conecta
> **Reporte Ejecutivo de Cierre: Sprint 2**

---

### 📋 Información General
| Parámetro | Detalle |
| :--- | :--- |
| **Proyecto** | PROA Conecta |
| **Periodo** | Agosto de 2026 (Sprint 2 — 3 semanas) |
| **Integrantes** | Alan, Marcelo, Tomás, Emilio, Julio, Maxi |
| **Sprint Goal** | Desarrollar el núcleo funcional de PROA Conecta, permitiendo inicio de sesión seguro y flujo navegable por roles (Login, Dashboard, Materias y Actividades). |

---

## 1. Planificación vs. Logros del Sprint

Durante el Sprint 2 se abordó la construcción del núcleo operativo del sistema. A continuación se detalla el cumplimiento de las Historias de Usuario (US) y sus tareas técnicas asociadas:

| US | Título / Alcance | Implementación Técnica Realizada | Estado |
| :---: | :--- | :--- | :---: |
| **US01** | Autenticación de Usuarios | **Backend:** Endpoint de login JWT (`SimpleJWT`, Bearer Token con expiración/refresh), roles (Docente/Alumno) en Django y persistencia PostgreSQL.<br>**Frontend:** Formulario de login en Angular integrado al consumo de la API (`/api/auth/login/`). | `COMPLETADO` |
| **US03** | Navegación Base & Layout | **Frontend:** Estructura de carpetas, layouts base (Header, Sidebar, Footer), vista Home y Dashboard dinámico según rol. | `COMPLETADO` |
| **US05** | Gestión de Materias | **Backend & Frontend:** Modelos según DER, endpoints CRUD de Materias, vistas de listado y servicio `materia.service.ts` en Angular. | `COMPLETADO` |
| **US09** | Gestión de Actividades | **Backend & Frontend:** Modelos y endpoints de Actividades evaluables asociadas a materias, vistas integradas y `actividad.service.ts`. | `PARCIAL` |

---

## 2. Problemas Surgidos y Desafíos Técnicos

> [!WARNING]
> **Imprevisto Principal: Dockerización y Configuración de Entornos**
> 
> Durante la etapa de cierre se identificó la exigencia de entrega mediante contenedores Docker. Los entornos de desarrollo locales estaban configurados de forma nativa sin aislamiento, la base de datos falló al desplegar sobre Docker.
> 
> **Solución aplicada:** Se ejecutó una dockerización de emergencia (a cargo de Julio), reconfigurando la vinculación con la base de datos configurada localmente hasta lograr contenedores plenamente funcionales.

---

## 3. Tareas Pendientes, Deuda Técnica y Causas

* **Prototipado en Figma:** Faltó aplicar los ajustes finales derivados de las correcciones y sugerencias previas.
* **Fragilidad de Entornos:** Alta dependencia de instrucciones manuales en el `README.md` (comandos extensos y creación manual de entidades).
* **Trabajo en Silos:** Frontend y Backend avanzaron de manera independiente, generando fricciones e inconvenientes de último momento al integrar los tokens JWT con los servicios HTTP de Angular.

---

## 4. Lecciones Aprendidas y Acciones Correctoras (Sprint 3)

| Debilidades Detectadas en Retrospectiva | Acciones Comprometidas para Sprint 3 |
| :--- | :--- |
| ❌ Falta de previsión sobre requerimientos de infraestructura (Docker). | 📌 **Estimación Atómica:** Dividir historias en tareas pequeñas utilizando *Talles de Ropa* (S, M, L, XL). |
| ❌ Tareas del backlog demasiado generales e imprecisas. | 📌 **Definition of Done (DoD):** Definir criterios estrictos para declarar tareas como "Terminadas". |
| ❌ Dificultades de coordinación síncrona (migración a WhatsApp). | 📌 **Revisiones Cruzadas:** Exigir al menos 1 aprobación de Pull Request (PR) previa integración a `main`. |
| ❌ Poca visibilidad del trabajo entre áreas (Frontend/Backend). | 📌 **Canales y Actas:** Obligatoriedad de redactar actas resumidas en Discord tras reuniones cortas. |

---

## 5. Cronograma y Seguimiento del Proyecto

El seguimiento cronológico de las tareas, la reprogramación de semanas y el estado del backlog se encuentran documentados en el diagrama de Gantt del equipo:

📊 **[Ver Diagrama de Gantt del Proyecto (Google Sheets)](https://docs.google.com/spreadsheets/d/1t_hPGU_5z2sEl9CAk6NEPQPHgITvLz-M0Q7t7xo7rpU/edit?gid=0#gid=0)**