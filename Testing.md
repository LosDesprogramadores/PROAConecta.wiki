# 🧪 Verificación y Validación de programas - Sprint 3

## 📋 Introducción y Lineamientos Generales
A partir del **Sprint 3**, la calidad de **PROA Conecta** deja de gestionarse exclusivamente mediante requisitos y criterios de aceptación, incorporando formalmente el rol de **Tester/QA**[cite: 1]. El objetivo es aplicar un proceso riguroso de verificación y validación sobre los módulos desarrollados (Frontend en Angular, Backend con Django REST Framework y base de datos PostgreSQL) de manera ágil y colaborativa[cite: 1].

---

## 🚀 Gestión Ágil del Testing y Tablero Kanban
El proceso se integró al ciclo de desarrollo mediante las siguientes acciones de gestión:
* **Milestone de GitHub:** Creación y seguimiento del Milestone correspondiente al Sprint 3[cite: 1].
* **Issues:** Carga de cada caso de prueba principal y de los bugs detectados como *Issues* en el repositorio[cite: 1].
* **Tablero Kanban actualizado:** Organizado bajo las columnas de *Product Backlog*, *To Do (Sprint Backlog)*, *In Progress*, *Testing (QA)* y *Done*[cite: 1].

---

## 📊 Resumen de Resultados de Pruebas
Durante la ejecución de las pruebas manuales correspondientes al Sprint 3, se cubrieron los módulos críticos de **Login** y **Dashboard del Administrador**, alcanzando los siguientes resultados:
* **Total de Casos de Prueba Ejecutados:** 12 casos representativos (5 requeridos como mínimo por módulo).
* **Bugs Detectados:** Se reportaron **3 bugs** en total (2 críticos en el flujo de autenticación/navegación y 1 en la gestión administrativa)[cite: 2].
* **Clasificación de Vulnerabilidades / Defectos:**
  * 🟢 **Baja:** 1 bug[cite: 2].
  * 🟡 **Media:** 2 bugs[cite: 2].
  * 🔴 **Alta / Crítica:** 0 bugs[cite: 2].

---

## 📝 Detalle de Casos de Prueba (Test Cases) y Trazabilidad

### Módulo: Login (`http://localhost:4200/login`)[cite: 2]
| ID | Descripción / Objetivo | Tester | Resultado / Estado | Ticket / Bug Asociado |
| :--- | :--- | :--- | :--- | :--- |
| **TC-LOG-01** | Inicio de sesión exitoso con credenciales válidas (Admin, Profesor, Estudiante). | Alan Marini[cite: 2] | **Éxito:** Genera token y redirige según rol[cite: 2]. | - |
| **TC-LOG-02** | Intento de inicio de sesión con credenciales inválidas. | Carlos Scarpatti[cite: 2] | **Éxito:** Muestra error general sin revelar existencia de usuario[cite: 2]. | - |
| **TC-LOG-03** | Validación de campos obligatorios vacíos. | Julio Martín[cite: 2] | **Éxito:** Resalta campos y bloquea el envío[cite: 2]. | - |
| **TC-LOG-04** | Alternar visibilidad de contraseña (ícono de ojo). | Tomás Monton[cite: 2] | **Éxito:** Oculta y muestra texto plano correctamente[cite: 2]. | - |
| **TC-LOG-05** | Opción 'Recordarme' activa y persistencia de sesión. | Emilio Romero[cite: 2] | **Éxito:** Mantiene la sesión según configuración[cite: 2]. | - |
| **TC-LOG-06** | Acceso al flujo de recuperación de contraseña ("¿Olvidaste tu contraseña?"). | Tomás Monton[cite: 2] | **Fallo (Bug):** Redirige a la página principal (*home*) en lugar de la pantalla de recuperación[cite: 2]. | **Bug #1**[cite: 2] |
| **TC-LOG-07** | Redirección automática según el rol del usuario (Admin, Docente, Alumno). | Alan Marini[cite: 2] | **Fallo (Bug):** Al ingresar como Profesor, recarga el dashboard de estudiante en lugar del panel docente[cite: 2]. | **Bug #2**[cite: 2] |

### Módulo: Dashboard Administrador (`http://localhost:4200/dashboard-admin/...`)[cite: 2]
| ID | Descripción / Objetivo | Tester | Resultado / Estado | Ticket / Bug Asociado |
| :--- | :--- | :--- | :--- | :--- |
| **TC-ADM-01** | Visualización del dashboard de administración y pestañas principales. | Alan Marini[cite: 2] | **Éxito:** Muestra pestañas de gestión y sección activa[cite: 2]. | - |
| **TC-ADM-02** | Navegación mediante las pestañas superiores (Estudiantes, Materias, Notificaciones). | Carlos Scarpatti[cite: 2] | **Éxito:** Navega correctamente entre módulos[cite: 2]. | - |
| **TC-ADM-03** | Visualización del listado de profesores registrados en la tabla. | Julio Martín[cite: 2] | **Éxito:** Despliega correctamente los datos tabulares[cite: 2]. | - |
| **TC-ADM-04** | Acción de consulta detallada de un profesor ('Consultar'). | Tomás Monton[cite: 2] | **Éxito:** Abre vista/modal con información académica completa[cite: 2]. | - |
| **TC-ADM-05** | Acción de asignación académica del profesor ('Asignar'). | Emilio Romero[cite: 2] | **Éxito:** Permite vincular materias y cursos[cite: 2]. | - |
| **TC-ADM-06** | Acción de edición de datos del profesor ('Editar'). | Marcelo Portillo[cite: 2] | **Éxito parcial / Advertencia:** Permite modificar campos, pero requiere control en el método de guardado posterior[cite: 2]. | - |
| **TC-ADM-07** | Acción de baja lógica o eliminación de profesor ('Eliminar'). | Alan Marini[cite: 2] | **Fallo (Bug):** El botón de eliminar no ejecuta la acción de baja sobre el registro[cite: 2]. | **Bug #3**[cite: 2] |

---

## 🐛 Reporte y Gestión de Bugs (Sprint 3)

1. **Bug #1: Redirección errónea en recuperación de contraseña**[cite: 2]
   * **Módulo:** Login (`TC-LOG-06`)[cite: 2].
   * **Descripción:** Al hacer clic en el enlace de recuperación, el sistema redirige al *home* principal en lugar de abrir el flujo de recuperación por correo[cite: 2].
   * **Severidad:** Media[cite: 2].
   * **Acción requerida:** Verificar rutas y enlaces en el enrutador de Angular.

2. **Bug #2: Conflicto de rol al iniciar sesión como Profesor**[cite: 2]
   * **Módulo:** Login / Autenticación (`TC-LOG-07`)[cite: 2].
   * **Descripción:** Al iniciar sesión con credenciales de Docente, la aplicación recarga el dashboard correspondiente al estudiante en lugar de renderizar los componentes del profesor[cite: 2].
   * **Severidad:** Media[cite: 2].
   * **Acción requerida:** Revisar la lógica de redirección por roles en el backend (DRF) y guards de Angular.

3. **Bug #3: Inexistencia de acción en el botón Eliminar Profesor**[cite: 2]
   * **Módulo:** Dashboard Administrador (`TC-ADM-07`)[cite: 2].
   * **Descripción:** Al hacer clic en "Eliminar" en la tabla de gestión de profesores y confirmar el diálogo, el sistema no ejecuta la baja del registro[cite: 2].
   * **Severidad:** Baja[cite: 2].
   * **Acción requerida:** Revisar la conexión del evento de borrado con el servicio HTTP y el endpoint correspondiente.

---

## 🔗 Documentación y Enlaces de Referencia
* **Product Backlog:** [PROAConecta Product Backlog](https://docs.google.com/spreadsheets/d/1S_7ra4yaFLOFd81bhOG_uv2uLfl-BdsA/edit?usp=drive_link&ouid=106790421448462091687&rtpof=true&sd=true)
* **Planilla de Casos de Prueba:** [PROAConecta Test Cases principal](https://docs.google.com/spreadsheets/d/1_2D3ERwTIaAHLcqwtP3Mf9m4EKWEs1Mc/edit?usp=drive_link&ouid=106790421448462091687&rtpof=true&sd=true)
* **Informe Técnico de Testing:** [Informe de testing sprint 3 PROAConecta](https://docs.google.com/document/d/1q550ILBBTQ7og-C-1BtjJEzaXskQliSY/edit?usp=drive_link&ouid=106790421448462091687&rtpof=true&sd=true)
* **Tablero Ágil:** [Trello Board](https://trello.com/b/LQ1vamJP/proaconecta)