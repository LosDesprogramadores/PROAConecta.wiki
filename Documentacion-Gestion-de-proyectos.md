# Gestión de Calidad, Mantenimiento y Sustentabilidad
## Proyecto: PROA Conecta

---

# 1. Plan de Mantenimiento de Riesgos

A partir de los riesgos identificados durante el Sprint 0, se definieron las siguientes estrategias de mantenimiento para minimizar su impacto sobre el proyecto.

| Riesgo | Probabilidad | Impacto | Tipo de Mantenimiento | Plan de Mitigación | Herramientas |
|----------|------------|---------|----------------------|-------------------|-------------|
| Problemas de integración Frontend/Backend | Media | Alta | Preventivo | Realizar pruebas de integración desde el Sprint 1, validar contratos de API y revisar continuamente la comunicación entre Angular y Django. | Postman, GitHub Actions, GitHub |
| Falta de experiencia en Docker | Media | Media | Adaptativo | Capacitación temprana del equipo, documentación técnica y pruebas periódicas de despliegue. | Docker, Docker Compose, GitHub Wiki |
| Conflictos en Git/GitHub | Media | Media | Preventivo | Implementar estrategia de ramas, Pull Requests obligatorios y convenciones de commits. | Git, GitHub |

## Procedimiento de Mantenimiento

1. Identificación del riesgo o incidente.
2. Registro en el backlog técnico.
3. Evaluación de impacto.
4. Aplicación de la acción preventiva o correctiva.
5. Ejecución de pruebas de validación.
6. Documentación de la solución.
7. Seguimiento durante Sprint Review y Retrospective.

---

# 2. Plan de Gestión de Calidad

## Objetivo

Garantizar que PROA Conecta cumpla los requisitos funcionales y no funcionales definidos para el proyecto, asegurando seguridad, mantenibilidad, usabilidad y confiabilidad.

## Estándares de Calidad Adoptados

| Estándar | Aplicación |
|-----------|------------|
| ISO/IEC 25010 | Evaluación de funcionalidad, seguridad, mantenibilidad, usabilidad y fiabilidad. |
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

## Indicadores de Calidad

| Indicador | Objetivo |
|------------|----------|
| Cobertura de pruebas | ≥ 70% |
| Errores críticos abiertos | 0 al finalizar cada sprint |
| Cumplimiento de criterios de aceptación | 100% |
| Historias completadas según DoD | 100% |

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

## Tecnologías Limpias Utilizadas

- Docker
- GitHub
- GitHub Wiki
- Angular
- Django REST Framework
- PostgreSQL
- MongoDB
- Servicios Cloud Free Tier

Estas herramientas permiten maximizar el aprovechamiento de recursos tecnológicos minimizando el impacto ambiental.

---

# 6. Conclusión

El equipo **Los Desprogramadores** asume el compromiso de incorporar criterios de calidad, mantenimiento y sustentabilidad durante todo el desarrollo de **PROA Conecta**. La aplicación de estándares de calidad, pruebas continuas y estrategias de mantenimiento permitirá reducir riesgos y asegurar la confiabilidad del sistema.

Asimismo, se implementarán acciones orientadas al cuidado ambiental mediante el uso de documentación digital, reutilización de recursos, optimización energética y reducción de residuos. Estas medidas contribuyen a desarrollar una solución tecnológica eficiente, sostenible y alineada con las buenas prácticas de la ingeniería de software.

De esta manera, PROA Conecta busca generar valor para la comunidad educativa de PROA Embalse promoviendo una gestión responsable de los recursos y un enfoque de mejora continua durante todo el ciclo de vida del proyecto.