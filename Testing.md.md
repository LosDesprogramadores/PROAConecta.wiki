# 🧪 Guía de Despliegue Local y Ejecución de Pruebas

Seguí este paso a paso ordenado para clonar el proyecto, levantar la infraestructura con Docker y ejecutar la suite completa de pruebas (API y End-to-End).

---

## 1. Clonar el Repositorio y Configurar el Entorno

Ejecutá los siguientes comandos en tu terminal para descargar el código fuente y preparar las variables de entorno necesarias:

```bash
# Clonar el repositorio oficial
git clone https://github.com/LosDesprogramadores/PROAConecta/
cd PROAConecta

# Configurar el archivo de variables de entorno
cp backend/.env.example backend/.env
```
Copiar aquí el contenido del archivo [.env](https://docs.google.com/document/d/1X8MHLKYs3o8bKBt_33szi3pHIcnWOm4Iq6eaweHW0Dk/edit?usp=sharing) provisto para la cátedra


---

## 2. Pruebas de API (Newman & Postman)

Las pruebas de integración de la API se gestionan desde la raíz del proyecto y se ejecutan contra los contenedores de Docker.

```bash
# Cambiar a la rama de testing y configurar el directorio seguro si es necesario
git checkout testing
git config --global --add safe.directory 'TU/RUTA'
git checkout testing (si tuviste que aprobarlo primero)

# Instalar Newman y el generador de reportes HTML como dependencias de desarrollo
npm install --save-dev newman newman-reporter-htmlextra

# Construir y levantar todos los servicios de la infraestructura
docker compose up --build

# Ejecutar la colección de pruebas de API con Newman
newman run tests/api/PROAConecta_API.postman_collection.json \
  -e tests/api/PROAConecta_Local.postman_environment.json \
  -r cli,htmlextra,junit \
  --reporter-htmlextra-export tests/api/reporte.html \
  --reporter-junit-export tests/api/reporte-junit.xml
```

> 📂 **Resultados:** Podés revisar los reportes interactivos generados directamente dentro de la carpeta `tests/api/`.

---

## 3. Pruebas End-to-End (Playwright & Accesibilidad)

Para evitar conflictos de dependencias en Node, el entorno de pruebas de interfaz está aislado por completo dentro del directorio `e2e/`.

```bash
# Navegar al subdirectorio dedicado a pruebas E2E
cd e2e

# Instalar los paquetes base del subproyecto y herramientas de accesibilidad
npm install
npm install -D @axe-core/playwright

# Descargar los binarios de los navegadores oficiales de Playwright
npx playwright install

# Ejecutar la suite completa de pruebas en modo headless (consola)
npx playwright test

# (Opcional) Abrir la interfaz interactiva gráfica para debugging paso a paso
npx playwright test --ui
```
Se genera archivo con los test, video, fotos y demás en http://localhost:9323/
[Playwright Test Report.pdf](https://github.com/user-attachments/files/33657496/Playwright.Test.Report.pdf)


# 🧪 Documentación de Testing y Calidad - Sprint 4
**Proyecto:** PROAConecta  
**Fase:** Sprint 4 - Automatización E2E y Accesibilidad  
**Normativas aplicadas:** WCAG 2.2 Nivel AA (Accesibilidad web) y Testing End-to-End (Lógica de Negocio UI).


---

## 🎯 Objetivos del Sprint 4
Durante este sprint, el equipo de QA se enfocó en evolucionar las pruebas funcionales manuales hacia una estrategia de automatización continua (E2E) y en garantizar que la plataforma cumpla con los estándares internacionales de accesibilidad web.

---

## 1. 🤖 Estrategia de Automatización (Pruebas E2E y Lógica de Negocio)
Se implementó la automatización de los flujos críticos del sistema simulando la interacción de usuarios reales mediante el framework **Playwright**. Todos los scripts se encuentran alojados en el directorio 📂 `/e2e/tests/`.

### Alcance de la Suite de Pruebas Automatizadas:
La suite consta de múltiples archivos `.spec.ts` que validan las siguientes reglas de negocio:

* 🔐 **Autenticación y Seguridad:**
  * `auth.setup.ts`: Configuración global de inicio de sesión y persistencia de estado para roles (Administrador, Profesor, Estudiante).
  * `login-bloqueo.spec.ts`: Validación de seguridad informática que comprueba el bloqueo de la cuenta ("demasiados intentos") tras superar el límite de ingresos fallidos.
* 📚 **Gestión Académica y Calificaciones:**
  * `profesor-estudiante-entregas.spec.ts`: Flujo end-to-end donde un profesor crea una actividad, el estudiante la entrega y el profesor la califica exitosamente.
  * `calificaciones.spec.ts`: Validación de la vista de notas del estudiante y comprobación de la descarga correcta del boletín en formato PDF.
  * `portada-material.spec.ts`: Verificación de la navegación dinámica a los recursos y unidades de estudio[.
* 💬 **Comunicación y Notificaciones:**
  * `mensajeria.spec.ts` y `mensajeria-hilo.spec.ts`: Validación de envío, recepción y visualización correcta del historial de hilos de chat entre profesores y estudiantes.
  * `anuncios.spec.ts`: Comprobación de la publicación de anuncios dentro de una materia.
  * `avisos-administrador.spec.ts`: Pruebas de notificaciones globales, incluyendo la lógica de "Avisos Programados" para fechas futuras.

---

## 2. ♿ Auditoría de Accesibilidad (WCAG 2.2 Nivel AA)
Para asegurar que PROAConecta sea inclusivo y utilizable mediante tecnologías de asistencia, se ejecutó una auditoría combinada integrada directamente en la suite E2E:

### 2.1. Metodología de Pruebas
1. **Escaneo Automatizado:** Se desarrolló el script `accesibilidad.spec.ts` integrando `@axe-core/playwright`. Este test audita el DOM dinámico de la SPA comprobando contrastes, estructura HTML5 y landmarks en las vistas con sesión de Administrador y Estudiante.
2. **Inspección Manual:** Se utilizó un checklist riguroso (`TC-ACC-01` a `TC-ACC-08`) para evaluar componentes visuales, el orden del foco (teclado) y comportamiento bajo zoom al 200%.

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

En los siguientes ZIP veremos test que pasaron ok, como test que fallaron.
[test-results B.zip](https://github.com/user-attachments/files/33649200/test-results.B.zip)
[test-results A.zip](https://github.com/user-attachments/files/33649204/test-results.A.zip)

---

## 4. 🔗 Matriz de Trazabilidad Maestra
Todos los casos de prueba (funcionales, de seguridad y de accesibilidad), sus resultados y la vinculación con las Historias de Usuario (US) se encuentran detallados en la planilla maestra de QA:
* 📊 **Excel de QA (Test Cases & Accesibilidad):** [Test Cases & Accesibilidad](https://docs.google.com/spreadsheets/d/1RsND5iyoiPT1D_qNbN9dqmpwNXtJypVT/edit?usp=sharing&ouid=105559546782215433039&rtpof=true&sd=true)

---

## 5. 🧪 Pruebas de API (Caja Negra - Postman y Newman)

El proyecto incluye una colección de pruebas automatizadas para verificar el cumplimiento del contrato de la API, flujos CRUD encadenados, aserciones y pruebas negativas (códigos 400 y 401).

### Requisitos previos
* Tener Node.js instalado globalmente.
* Tener instalado Newman y los reporteros:
  ```bash
  npm install -g newman newman-reporter-htmlextra

Acceso al archivo ZIP con resultados 
[tests.zip](https://github.com/user-attachments/files/33652468/tests.zip)

---

## 🔗 Documentación y Enlaces de Referencia
* **Product Backlog:** [PROAConecta Product Backlog](https://docs.google.com/spreadsheets/d/1S_7ra4yaFLOFd81bhOG_uv2uLfl-BdsA/edit?usp=drive_link&ouid=106790421448462091687&rtpof=true&sd=true)
* **Planilla de Casos de Prueba:** [PROAConecta Test Cases principal](https://docs.google.com/spreadsheets/d/1RsND5iyoiPT1D_qNbN9dqmpwNXtJypVT/edit?usp=sharing&ouid=105559546782215433039&rtpof=true&sd=true)
* **Informe Técnico de Testing:** [Informe de testing PROAConecta](https://docs.google.com/document/d/1q550ILBBTQ7og-C-1BtjJEzaXskQliSY/edit?usp=drive_link&ouid=106790421448462091687&rtpof=true&sd=true)
* **Plan de Pruebas de Software:** [Plan de Pruebas de Software](https://docs.google.com/document/d/1fDsI19skLHwfI5lpOodejAeJp2rlEipi/edit?usp=sharing&ouid=105559546782215433039&rtpof=true&sd=true)
* **Informe de Accesibilidad:** [Informe de Accesibilidad: PROAConecta](https://docs.google.com/document/d/1oCYlsgnmev7h9rabiHcrOzfgBelwZ_D5VqKqfsQDhVg/edit?usp=sharing)
* **Informe de ABP:** [Informe de ABP: PROAConecta](https://docs.google.com/document/d/1_NkxUF8rjmFLzu2mfLmcSVX42aSroOl31vKf60pvvyg/edit?tab=t.0)
* **Informe de API SWAGGER:** [Informe de Api Swagger: PROAConecta](https://github.com/LosDesprogramadores/PROAConecta/wiki/API-SWAGGER-DOCUMENTACI%C3%93N-DE-ENDPOINTS)
* **Poster ABP:** [Poster del ABP](https://drive.google.com/file/d/1WfIhpxvNRRM-LNv9Yb1_XyaYpSV9pt_w/view)

