# Estrategia de Branching (Gestión de Ramas) – PROA Conecta


## 📌 Objetivo

Establecer una estrategia colaborativa de trabajo con ramas (branches) en GitHub basada en Git Flow, asegurando la estabilidad de la rama principal de producción, permitiendo el desarrollo paralelo de los seis integrantes y minimizando conflictos de integración

## 🌿 Ramas Principales y de Entorno

### 1. main (o master) 🌳

Propósito: Rama principal de producción. Contiene exclusivamente el código estable, formalmente aprobado y congelado como línea base.
Gobernanza: Rama protegida. Prohibido hacer commits directos o push sin revisión.
Etiquetado: Cada incorporación se etiqueta con un Git Tag inmutable siguiendo SemVer (ej. v0.1.0-alpha, v1.0.0).

### 2. release/<versión> ⚙️

Propósito: Rama temporal de estabilización previa a un despliegue o entrega de sprint. Se utiliza para congelar el alcance (code freeze), realizar ajustes menores de configuración, corregir errores críticos y actualizar el CHANGELOG.md.
Flujo: Se crea a partir de develop (o test). Al finalizar la estabilización, se fusiona obligatoriamente tanto en main como en develop para que las correcciones queden registradas en la línea activa.

### 3. test (Staging de Integración) 🧪

Propósito: Rama destinada a pruebas de integración entre Frontend (Angular) y Backend (Django REST Framework) en un entorno contenerizado con Docker Compose.
Flujo: Recibe cambios integrados desde develop para validar flujos completos (autenticación, subida de archivos, WebSockets) antes de crear la rama release.

### 4. develop 🛠️

Propósito: Rama central de integración continua. Refleja el estado del avance global del equipo.
Actualización: Recibe los merges provenientes de las ramas feature/* tras la aprobación de sus respectivos Pull Requests.


## 🧑‍💻 Ramas de Funcionalidad (feature/*) y Flujo de Trabajo Local

Propósito: Desarrollo aislado de Historias de Usuario, casos de uso o corrección de defectos específicos (ej. feature/CU11-crear-actividades, feature/auth-roles).

Origen: Se ramifican siempre a partir de develop.

Desarrollo Local: Cada integrante trabaja y prueba sus cambios de forma individual en su entorno local (evitando ensuciar el repositorio remoto con commits intermedios).

Integración remota (Pull Request):
1. Al finalizar y probar la funcionalidad localmente, el integrante sube su rama feature al repositorio remoto en GitHub.
2. Abre un Pull Request (PR) hacia la rama develop.
3. Se realiza una revisión de código (Code Review) por al menos un compañero del equipo.
4. Una vez aprobado el PR y superados los checks, se realiza el merge hacia develop y se elimina la rama remota feature.
