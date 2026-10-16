# 🧪 Verificación y Validación de programas - Sprint 3

## 📋 Introducción y Lineamientos Generales
A partir del **Sprint 3**, la calidad de **PROA Conecta** deja de gestionarse exclusivamente mediante requisitos y criterios de aceptación, incorporando formalmente el rol de **Tester/QA**. El objetivo es aplicar un proceso riguroso de verificación y validación sobre los módulos desarrollados (Frontend en Angular, Backend con Django REST Framework y base de datos PostgreSQL) de manera ágil y colaborativa.

---

## 🚀 Gestión Ágil del Testing y Tablero Kanban
El proceso se integró al ciclo de desarrollo mediante las siguientes acciones de gestión:
* **Milestone de GitHub:** Creación y seguimiento del Milestone correspondiente al Sprint 3.
* **Issues:** Carga de cada caso de prueba principal y de los bugs detectados como *Issues* en el repositorio.


---

## 📊 Resumen de Resultados de Pruebas
Durante la ejecución de las pruebas manuales correspondientes al Sprint 3, se cubrieron los módulos críticos de **Login** y **Dashboard del Administrador**, alcanzando los siguientes resultados:
* **Total de Casos de Prueba Ejecutados:** 12 casos representativos (5 requeridos como mínimo por módulo).
* **Bugs Detectados:** Se reportaron **3 bugs** en total (2 críticos en el flujo de autenticación/navegación y 1 en la gestión administrativa).
* **Clasificación de Vulnerabilidades / Defectos:**
  * 🟢 **Baja:** 1 bug.
  * 🟡 **Media:** 2 bugs.
  * 🔴 **Alta / Crítica:** 0 bugs.

---

## 📝 Detalle de Casos de Prueba (Test Cases) y Trazabilidad

### Módulo: Login (`http://localhost:4200/login`)
| ID | Descripción / Objetivo | Tester | Resultado / Estado | Ticket / Bug Asociado |
| :--- | :--- | :--- | :--- | :--- |
| **TC-LOG-01** | Inicio de sesión exitoso con credenciales válidas (Admin, Profesor, Estudiante). | Alan Marini | **Éxito:** Genera token y redirige según rol. | - |
| **TC-LOG-02** | Intento de inicio de sesión con credenciales inválidas. | Carlos Scarpatti | **Éxito:** Muestra error general sin revelar existencia de usuario. | - |
| **TC-LOG-03** | Validación de campos obligatorios vacíos. | Julio Martín | **Éxito:** Resalta campos y bloquea el envío. | - |
| **TC-LOG-04** | Alternar visibilidad de contraseña (ícono de ojo). | Tomás Monton | **Éxito:** Oculta y muestra texto plano correctamente. | - |
| **TC-LOG-05** | Opción 'Recordarme' activa y persistencia de sesión. | Emilio Romero | **Éxito:** Mantiene la sesión según configuración. | - |
| **TC-LOG-06** | Acceso al flujo de recuperación de contraseña ("¿Olvidaste tu contraseña?"). | Tomás Monton | **Fallo (Bug):** Redirige a la página principal (*home*) en lugar de la pantalla de recuperación. | **Bug #1** |
| **TC-LOG-07** | Redirección automática según el rol del usuario (Admin, Docente, Alumno). | Alan Marini | **Fallo (Bug):** Al ingresar como Profesor, recarga el dashboard de estudiante en lugar del panel docente. | **Bug #2** |

### Módulo: Dashboard Administrador (`http://localhost:4200/dashboard-admin/...`)
| ID | Descripción / Objetivo | Tester | Resultado / Estado | Ticket / Bug Asociado |
| :--- | :--- | :--- | :--- | :--- |
| **TC-ADM-01** | Visualización del dashboard de administración y pestañas principales. | Alan Marini | **Éxito:** Muestra pestañas de gestión y sección activa. | - |
| **TC-ADM-02** | Navegación mediante las pestañas superiores (Estudiantes, Materias, Notificaciones). | Carlos Scarpatti | **Éxito:** Navega correctamente entre módulos. | - |
| **TC-ADM-03** | Visualización del listado de profesores registrados en la tabla. | Julio Martín | **Éxito:** Despliega correctamente los datos tabulares. | - |
| **TC-ADM-04** | Acción de consulta detallada de un profesor ('Consultar'). | Tomás Monton | **Éxito:** Abre vista/modal con información académica completa. | - |
| **TC-ADM-05** | Acción de asignación académica del profesor ('Asignar'). | Emilio Romero | **Éxito:** Permite vincular materias y cursos. | - |
| **TC-ADM-06** | Acción de edición de datos del profesor ('Editar'). | Marcelo Portillo | **Éxito parcial / Advertencia:** Permite modificar campos, pero requiere control en el método de guardado posterior. | - |
| **TC-ADM-07** | Acción de baja lógica o eliminación de profesor ('Eliminar'). | Alan Marini | **Fallo (Bug):** El botón de eliminar no ejecuta la acción de baja sobre el registro. | **Bug #3** |

---

## 🐛 Reporte y Gestión de Bugs (Sprint 3)

1. **Bug #1: Redirección errónea en recuperación de contraseña**
   * **Módulo:** Login (`TC-LOG-06`).
   * **Descripción:** Al hacer clic en el enlace de recuperación, el sistema redirige al *home* principal en lugar de abrir el flujo de recuperación por correo.
   * **Severidad:** Media.
   * **Acción requerida:** Verificar rutas y enlaces en el enrutador de Angular.

2. **Bug #2: Conflicto de rol al iniciar sesión como Profesor**
   * **Módulo:** Login / Autenticación (`TC-LOG-07`).
   * **Descripción:** Al iniciar sesión con credenciales de Docente, la aplicación recarga el dashboard correspondiente al estudiante en lugar de renderizar los componentes del profesor.
   * **Severidad:** Media.
   * **Acción requerida:** Revisar la lógica de redirección por roles en el backend (DRF) y guards de Angular.

3. **Bug #3: Inexistencia de acción en el botón Eliminar Profesor**
   * **Módulo:** Dashboard Administrador (`TC-ADM-07`).
   * **Descripción:** Al hacer clic en "Eliminar" en la tabla de gestión de profesores y confirmar el diálogo, el sistema no ejecuta la baja del registro.
   * **Severidad:** Baja.
   * **Acción requerida:** Revisar la conexión del evento de borrado con el servicio HTTP y el endpoint correspondiente.


**Proyecto:** PROAConecta  
**Normativas aplicadas:** IEEE 829 (Plan de Pruebas) y WCAG 2.2 Nivel AA (Accesibilidad).

---


# 🧪 Documentación de Testing y Calidad - Sprint 4
**Proyecto:** PROAConecta  
**Fase:** Sprint 4 - Automatización y Accesibilidad  
**Normativas aplicadas:** WCAG 2.2 Nivel AA (Accesibilidad web) y Pirámide de Testing.

---------------------------------------------------------------------------------------------------

## 🎯 Objetivos del Sprint 4
Durante este sprint, el equipo de QA se enfocó en evolucionar las pruebas manuales (Sprint 3) hacia una estrategia de automatización continua y en garantizar que la plataforma cumpla con los estándares internacionales de accesibilidad web.

---

## 1. 🤖 Estrategia de Automatización
Se implementó la automatización de los flujos críticos del sistema utilizando diferentes herramientas según la capa de la aplicación:

### 1.1. Pruebas End-to-End (E2E) - Frontend Angular
* **Framework:** Playwright (TypeScript)
* **Alcance:** Validación de flujos de interfaz de usuario, inicio de sesión (Login) y redirección correcta a los dashboards según el control de acceso basado en roles (RBAC).
* **Ubicación de los scripts:** Directorio 📂 `/e2e/tests/`

### 1.2. Pruebas de Integración y API - Backend Django REST Framework
* **Frameworks:** `pytest` / Postman
* **Alcance:** Verificación de endpoints (`/api/`), validación de respuestas HTTP, estructura de los JSON devueltos y seguridad (protección de datos sensibles de usuarios).
* **Ubicación de evidencias:** Directorio 📂 `/backend/usuario/tests/` y `/tests/api/coleccion_postman.json`

---

## 2. ♿ Auditoría de Accesibilidad (WCAG 2.2 Nivel AA)
Para asegurar que PROAConecta sea inclusivo y utilizable mediante tecnologías de asistencia, se ejecutó una auditoría combinada:

### 2.1. Metodología de Pruebas
1. **Escaneo Automatizado:** Se integró `@axe-core/playwright` para evaluar el DOM dinámico de la SPA y auditar contrastes, estructura HTML5 y landmarks.
2. **Inspección Manual:** Se utilizó un checklist riguroso (`TC-ACC-01` a `TC-ACC-09`) para evaluar el orden del foco (teclado), nombres accesibles en elementos interactivos (aria-labels) y comportamiento bajo zoom al 200%.

### 2.2. Artefactos y Evidencia Técnica
Los reportes en formato `.json` generados automáticamente por `axe-core` se encuentran resguardados como evidencia técnica de las pruebas de contraste:
[axe-estudiante-welcome.json](https://github.com/user-attachments/files/33557943/axe-estudiante-welcome.json)
[axe-admin-materia-modal-alta.json](https://github.com/user-attachments/files/33557946/axe-admin-materia-modal-alta.json)
[axe-admin-materias-listado.json](https://github.com/user-attachments/files/33557950/axe-admin-materias-listado.json)

---

## 3. 🐛 Reporte de Incidencias (Bugs)
Como resultado de la auditoría de accesibilidad, se documentaron y trazaron formalmente 3 incidencias (Issues) en el repositorio, listas para su corrección:

| ID Bug | Tipo de Defecto | Severidad | Estado | Enlace al Ticket |
| :--- | :--- | :---: | :---: | :--- |
| **ACC-03** | Contraste insuficiente en subtítulos descriptivos administrativos (WCAG 1.4.3) | Serious | Abierto | [Ver Issue #1](https://github.com/LosDesprogramadores/PROAConecta/issues/370) |
| **ACC-04** | Contraste insuficiente en metadatos de tarjetas dinámicas (WCAG 1.4.3) | Serious | Abierto | [Ver Issue #2](https://github.com/LosDesprogramadores/PROAConecta/issues/371) |
| **ACC-05** | Ausencia de nombre accesible (`aria-label`) en botón del login (WCAG 4.1.2) | Serious | Abierto | [Ver Issue #3](https://github.com/LosDesprogramadores/PROAConecta/issues/372) |

---

## 4. 🔗 Matriz de Trazabilidad Maestra
Todos los casos de prueba (funcionales, de seguridad y de accesibilidad), sus resultados y la vinculación con las Historias de Usuario (US) se encuentran detallados en la planilla maestra de QA:
* 📊 **Excel de QA (Test Cases & Accesibilidad):** [Test Cases & Accesibilidad](https://docs.google.com/spreadsheets/d/1RsND5iyoiPT1D_qNbN9dqmpwNXtJypVT/edit?usp=sharing&ouid=105559546782215433039&rtpof=true&sd=true)

---
*Elaborado por el equipo de QA.*
---

## 🔗 Documentación y Enlaces de Referencia
* **Product Backlog:** [PROAConecta Product Backlog](https://docs.google.com/spreadsheets/d/1S_7ra4yaFLOFd81bhOG_uv2uLfl-BdsA/edit?usp=drive_link&ouid=106790421448462091687&rtpof=true&sd=true)
* **Planilla de Casos de Prueba:** [PROAConecta Test Cases principal](https://docs.google.com/spreadsheets/d/1RsND5iyoiPT1D_qNbN9dqmpwNXtJypVT/edit?usp=sharing&ouid=105559546782215433039&rtpof=true&sd=true)
* **Informe Técnico de Testing:** [Informe de testing sprint 3 PROAConecta](https://docs.google.com/document/d/1q550ILBBTQ7og-C-1BtjJEzaXskQliSY/edit?usp=drive_link&ouid=106790421448462091687&rtpof=true&sd=true)
* **Plan de Pruebas de Software:** [Plan de Pruebas de Software](https://docs.google.com/document/d/1fDsI19skLHwfI5lpOodejAeJp2rlEipi/edit?usp=sharing&ouid=105559546782215433039&rtpof=true&sd=true)
* **Informe de Accesibilidad:** [Informe de Accesibilidad: PROAConecta](https://docs.google.com/document/d/1oCYlsgnmev7h9rabiHcrOzfgBelwZ_D5VqKqfsQDhVg/edit?usp=sharing)

