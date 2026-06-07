# Gestión de Calidad, Mantenimiento y Sustentabilidad

---

# 1. Plan de Mantenimiento de Riesgos

A partir de los riesgos identificados durante el Sprint 0, se definieron las siguientes estrategias de mantenimiento para minimizar su impacto sobre el proyecto.

| Riesgo | Probabilidad | Impacto | Tipo de Mantenimiento | Plan de Mitigación | Herramientas |
|----------|------------|---------|----------------------|-------------------|-------------|
| Problemas de integración Frontend/Backend | Media | Alta | Preventivo | Realizar pruebas de integración desde el Sprint 1, validar contratos de API y revisar continuamente la comunicación entre Angular y Django. | Postman, GitHub, Jira |
| Falta de experiencia en Docker | Media | Media | Adaptativo | Capacitación temprana del equipo, documentación técnica y pruebas periódicas de despliegue. | Docker, Docker Compose, GitHub Wiki, Confluence |
| Conflictos en Git/GitHub | Media | Media | Preventivo | Implementar estrategia de ramas, Pull Requests obligatorios y convenciones de commits. | Git, GitHub, GitHub Kanban |

---

# 2. Plan de Gestión de Calidad

## Objetivo

Garantizar que PROA Conecta cumpla los requisitos funcionales y no funcionales definidos para el proyecto, asegurando seguridad, mantenibilidad, usabilidad y confiabilidad.

## Estándares de Calidad Adoptados

| Estándar | Aplicación |
|-----------|------------|
| Scrum | Control continuo mediante revisiones y retrospectivas. |
| Definition of Done (DoD) | Validación de entregables antes de considerar una tarea completada. |
| QA (Quality Assurance) | Prevención de defectos mediante buenas prácticas y revisiones. |
| QC (Quality Control) | Detección de defectos mediante pruebas y validaciones. |

## Actividades de Aseguramiento de Calidad (QA)

- Revisión INVEST de historias de usuario.
- Definición clara de criterios de aceptación.
- Revisión de código mediante Pull Requests.
- Aplicación de buenas prácticas de programación.
- Trazabilidad entre requisitos, historias de usuario y pruebas.
- Testing Shift-Left desde etapas tempranas.

## Actividades de Control de Calidad (QC)

- Pruebas unitarias.
- Pruebas de integración.
- Pruebas funcionales.
- Validación de criterios de aceptación.
- Corrección y seguimiento de errores detectados.

## Métricas de Calidad (KPIs)

Para hacer medible el plan de calidad, el equipo define los siguientes indicadores de seguimiento a lo largo del desarrollo de PROA Conecta:

| Métrica | Descripción | Umbral aceptable |
|---------|-------------|-----------------|
| Tasa de éxito del sprint | Porcentaje de historias de usuario completadas según el DoD al cierre de cada sprint. | ≥ 80% por sprint |
| Densidad de defectos | Cantidad de bugs detectados por módulo funcional implementado. | ≤ 2 defectos por módulo en fase de testing |
| Cobertura de criterios de aceptación | Porcentaje de criterios de aceptación validados sobre el total definido en el backlog. | 100% antes de mover una tarjeta a "Done" |
| Tiempo medio de resolución de errores (MTTR) | Tiempo promedio entre la detección de un bug y su corrección integrada al repositorio. | ≤ 3 días para errores no críticos / ≤ 24 hs para errores críticos |
| Pull Requests revisados | Porcentaje de PRs que pasan por revisión de al menos un integrante antes de merge. | 100% de los PRs |

Estos indicadores serán registrados en el tablero Kanban de GitHub y revisados en cada Sprint Review, permitiendo detectar desvíos y aplicar acciones correctivas de forma oportuna.

## Relación con la Definition of Done

El Plan de Gestión de Calidad no opera de forma aislada: sus actividades de QA y QC están directamente articuladas con la Definition of Done (DoD) definida en el Sprint 0. Ninguna historia de usuario puede considerarse completada sin cumplir simultáneamente los criterios funcionales, técnicos, de calidad, de documentación y de integración establecidos en el DoD.

En concreto, las actividades de QA del equipo — revisión INVEST, Pull Requests obligatorios, pruebas funcionales y trazabilidad — son los mecanismos concretos que garantizan que el DoD se cumpla en cada entrega. Las actividades de QC — pruebas unitarias, de integración y validación de criterios de aceptación — son la instancia de verificación final antes de mover una tarjeta al estado "Done" en el tablero Kanban de GitHub.

Esta articulación entre el plan de calidad y el DoD asegura que los estándares no queden como declaraciones abstractas, sino que se traduzcan en acciones concretas y verificables en cada sprint.

---

# 3. Evaluación de Impacto Ambiental (EIA)

## Impactos Identificados y Medidas de Mitigación

| Impacto Ambiental | Nivel | Medidas de Mitigación |
|------------------|---------|-----------------------|
| Consumo eléctrico por computadoras y servidores | Medio | Apagar equipos cuando no estén en uso y optimizar recursos. |
| Consumo energético de servicios cloud | Bajo | Utilizar servicios Free Tier y recursos bajo demanda. |
| Generación de residuos electrónicos | Bajo | Promover reciclaje responsable y extender la vida útil del hardware. |
| Consumo de papel para documentación | Bajo | Utilizar documentación digital y repositorios online. |
| Emisiones por traslados a reuniones | Bajo | Favorecer reuniones virtuales mediante Discord o Google Meet. |

## Resultado de la EIA

Se concluye que PROA Conecta posee un impacto ambiental bajo debido a que se trata de un proyecto digital que utiliza principalmente recursos informáticos y documentación electrónica.

---

# 4. Aplicación de las 4R

| Principio | Aplicación en PROA Conecta |
|------------|---------------------------|
| ♻ Reducir | Minimizar impresiones, evitar archivos duplicados y optimizar el consumo energético. |
| 🔄 Reutilizar | Reutilizar componentes Angular, librerías, plantillas y módulos de software. |
| 🗑️ Reciclar | Disponer correctamente residuos electrónicos y reciclar papel utilizado. |
| 🔧 Recuperar | Recuperar información mediante backups y restauración de versiones desde GitHub. |

---

# 5. Eficiencia Energética y Tecnologías Limpias

## Medidas Adoptadas

| Decisión | Beneficio |
|-----------|-----------|
| Uso de Docker y Docker Compose | Optimiza recursos y simplifica despliegues. |
| Servicios Free Tier para pruebas | Reduce la necesidad de infraestructura física. |
| Repositorios GitHub | Disminuye el uso de documentación impresa. |
| Wiki y documentación digital | Reduce el consumo de papel. |
| Optimización del código | Disminuye procesamiento innecesario y consumo energético. |
| Reuniones virtuales | Reduce traslados y emisiones indirectas de CO₂. |

Además, el proyecto adopta principios de Green IT, utilizando herramientas open source y aprovechando recursos computacionales de manera eficiente.

---

# 6. Conclusión

El equipo **Los Desprogramadores** asume el compromiso de incorporar criterios de calidad, mantenimiento y sustentabilidad durante todo el desarrollo de **PROA Conecta**. La aplicación de estándares de calidad, pruebas continuas y estrategias de mantenimiento permitirá reducir riesgos y asegurar la confiabilidad del sistema.

Asimismo, se implementarán acciones orientadas al cuidado ambiental mediante el uso de documentación digital, reutilización de recursos, optimización energética y reducción de residuos. Estas medidas contribuyen a desarrollar una solución tecnológica eficiente, sostenible y alineada con las buenas prácticas de la ingeniería de software.

De esta manera, PROA Conecta busca generar valor para la comunidad educativa de PROA Embalse promoviendo una gestión responsable de los recursos y un enfoque de mejora continua durante todo el ciclo de vida del proyecto. La mejora continua se implementa de forma concreta a través de las retrospectivas al cierre de cada sprint, instancia en la que el equipo revisa qué funcionó, qué debe ajustarse y qué compromisos se asumen para el siguiente ciclo. Este ciclo PDCA (Planificar → Hacer → Verificar → Actuar) opera tanto sobre la calidad del producto — a través del DoD y las métricas definidas — como sobre la sustentabilidad del proceso, revisando periódicamente las decisiones de eficiencia energética y uso de recursos adoptadas. El compromiso del equipo no es estático: se renueva y ajusta sprint a sprint, en línea con los principios del desarrollo ágil y la responsabilidad ambiental asumida.