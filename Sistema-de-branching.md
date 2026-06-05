# 🚀 Estrategia de Branching (Gestión de Ramas)

## 📌 Objetivo

Establecer una estrategia colaborativa de trabajo con ramas (branches) en GitHub para organizar el desarrollo de manera eficiente, facilitar la integración de código y minimizar conflictos. Buscamos asegurar la estabilidad de la rama principal de producción y permitir un desarrollo paralelo.

---

## 🌿 Ramas Principales

### 1. `master` (o `main`) 🌳
* **Propósito:** Rama principal de producción. Contiene el código estable y listo para despliegue.
* **Actualización:** **Solo se actualiza mediante `merge` desde `developer`** cuando hay una versión estable y probada. **¡No se permiten `commits` directos!**
* **Etiquetado:** Se recomienda usar etiquetas (tags) para versiones (`v1.0.0`).

### 2. `developer` ⚙️
* **Propósito:** Rama de integración y desarrollo. Aquí se consolidan todas las nuevas funcionalidades y correcciones del equipo.
* **Actualización:** Cada integrante hace `merge` de las ramas Frontend o Backend aquí.

### 3. `release` ⚙️
* **Propósito:** Rama intermedia entre dev y master. Se usa para estabilizar la versión que se va a desplegar, corregir errores críticos, preparar documentación y pruebas finales.
* **Actualización:** Se crea a partir de developer cuando se quiere preparar una nueva versión estable.
* **Fusión:** Cuando la versión está lista, se hace merge a master y opcionalmente a developer si se hicieron ajustes en release.
* **Etiquetado:** cada release deberá tener un número de versión (v1.0.0, v1.1.0, etc.).

### 4. `Frontend` ⚙️
* **Propósito:** Rama de integración y desarrollo. Aquí se consolidan todas las nuevas funcionalidades y correcciones del equipo correspondientes al frontend.
* **Actualización:** Cada integrante hace `merge` de las ramas personales aquí.

### 5. `Backend` ⚙️
* **Propósito:** Rama de integración y desarrollo. Aquí se consolidan todas las nuevas funcionalidades y correcciones del equipo correspondientes al backend.
* **Actualización:** Cada integrante hace `merge` de las ramas personales aquí.

---

## 🧑‍💻 Ramas de Desarrollo Personales (Feature Branches)

Estas ramas son donde cada miembro del equipo trabaja de forma aislada en sus tareas o funcionalidades específicas.

Para este proyecto estas ramas se trabajan solo de forma locales.

**Características:**
* **Propósito:** Desarrollo individual de funcionalidades o correcciones de errores.
* **Trabajo:** Se trabaja de forma local y se suben regularmente a GitHub.
* **Integración:** Una vez que una funcionalidad está completa y probada, se abre un **Pull Request (PR)** desde esta rama personal hacia `frontend o backend` para su revisión y `merge`.

---