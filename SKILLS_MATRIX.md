# Integration Technical Lead Lab - Matriz de competencias

**Corte:** 19 de diciembre de 2026 · Sesión 001 (preguntas 001–020).
**Etapa:** 1 - Preparación entrevista Megacentro.
**Estado:** evaluación diagnóstica inicial, M00 en curso.

Fuentes: respuestas del participante registradas en INTERVIEW_PREPARATION.md, CV.md, JOB_DESCRIPTION.md, ROADMAP.md y METHODOLOGY.md. Las experiencias son declaradas por el participante o en el CV; no se han inspeccionado sistemas de producción. Las respuestas a escenarios no equivalen a validación práctica.

## 1. Evaluación inicial

Niveles según METHODOLOGY.md: 0 sin conocimiento demostrado en evaluación; 1 conceptual básico; 2 comprensión y aplicación con asistencia; 3 aplicación autónoma; 4 diseño, evaluación y justificación de soluciones; 5 liderazgo, orientación y evaluación técnica de otros. Los niveles indicados son provisionales, limitados al alcance de las preguntas, no una certificación global. Cuando falta evidencia para asignar un nivel, se deja pendiente. No se utiliza nivel 0 para competencias no evaluadas.

| Competencia / roadmap | Conocimiento y autonomía demostrados | Experiencia declarada / evidencia | Nivel provisional | Brecha o próxima acción | Prioridad inmediata |
|---|---|---|---|---|---|
| Integración empresarial (M01.02–04) | Distinguió integración síncrona/asíncrona y propuso plataforma empresarial; requirió ampliar criterios de selección. | Q010–011; diseño descrito en Nissan. | 2 (selección de plataforma); comprensión autónoma de modalidades | Defender trade-offs según contexto. | Baja |
| EIP, idempotencia y consistencia (M01.05, 07–08) | Propuso unicidad, control en CPI, consulta de referencia y Message ID. | Q007, Q012; Request-Reply y errores en Nissan; escenarios de diseño. | 4 en el escenario de alternativas de Q012 | Precisar garantías de deduplicación y recuperación; mecanismo histórico no confirmado. | Baja |
| Orquestación y coreografía (M01.06) | Requirió explicación de la diferencia; después identificó la trazabilidad distribuida y Correlation ID. | Q013; experiencia de orquestación declarada en CV (Ultramar), no evaluada en detalle. | 2 (refuerzo conceptual y escenario asistido) | Reforzar solo si surge en entrevista. | Baja |
| Arquitectura y microservicios (M02.04–07, 10) | Justificó separación, escalabilidad, consistencia distribuida, latencia, fallos y observabilidad; recordó eventos en monolito. | Q002–003, Q014; microservicios sin práctica declarada. | 4 en escenario conceptual de comparación, no aplicación productiva | Despliegue autónomo, madurez operacional; práctica posterior. | Baja |
| SAP BTP, CPI, iFlows (M04.03–06, 13) | Describió arquitectura, procesamiento programado, Request-Reply y gestión de fallos. | Q001–003, 007; experiencia Nissan, alcance exacto de ajustes de iFlows no confirmado. | Pendiente de nivel integral | Evitar atribuir configuración o implementación no confirmada. | Baja |
| SAP CAP / HANA / OData (M04.12, M05.09) | Argumentó separación de responsabilidades y trazabilidad; justificó procedimientos almacenados por necesidades de stakeholders. | Q008–009; diseño e implementación declarados en Nissan. | 4 en discusión de decisiones | No asumir transacción global ni resultados no confirmados. | Baja |
| SAP Cloud Connector (M04.08) | Identificó propósito y mapeo; necesitó refuerzo de conectividad y adaptador. | Q004–006; coordinación productiva, configuración delegada; práctica previa de laboratorio declarada. | 1 inicial demostrado (Q005); refuerzo con asistencia, sin reevaluación autónoma posterior | Validar en trial BTP cuando se recupere acceso (no antes de fines de enero de 2027). | Baja antes de entrevista; práctica diferida |
| SAP S/4HANA e integración (M04.02, 09) | No evaluado. | Experiencia directa no acreditada; precisar alcance. | No evaluado | Fundamentos, mecanismos de integración, límites de experiencia. | Alta |
| SAP Datasphere (M05.08) | No evaluado. | Sin experiencia declarada. | No evaluado | Propósito, relación con integración y arquitectura de datos. | Alta |
| ETL/ELT y calidad de datos (M05.02–03) | Distinguió transformación y criterios de elección; propuso modelo canónico y deduplicación exacta/difusa. | Q015–016; experiencia ETL declarada. | 3 en resolución conceptual de escenarios | Fuentes autorizadas y reglas de resolución de inconsistencias. | Baja |
| Power BI y arquitectura de datos (M05, M07) | Power BI no evaluado; ETL/ELT y calidad revisados por separado. | Sin desarrollo especializado de Power BI; coordinación de reportería y experiencia BI declaradas en CV. | No evaluado para Power BI | Reforzar componentes, modelado, relación con SAP y datos. | Alta |
| SQL Server y rendimiento (M06.03, 05–09) | Propuso diagnóstico por bloqueos, esperas y planes; alternativas de mitigación y ajuste. | Q017; experiencia profesional SQL Server declarada. | 4 en diseño de diagnóstico | Query Store y aplicación práctica posterior según necesidad. | Baja |
| Seguridad de integración (M08.01–04) | Diferenció mTLS, JWT y OAuth 2.0 correctamente. | Q018; conocimientos conceptuales demostrados. | 1 conceptual demostrado; nivel superior pendiente de aplicación | Relacionar mecanismos en escenario práctico si corresponde. | Baja |
| Observabilidad y continuidad (M09.03–05, 10) | Propuso Correlation ID y estrategia de gestión de incidente, recuperación y prevención. | Q013, Q019; experiencia operacional declarada. | 4 en escenario de incidente | Validación de consistencia y coordinación de responsables. | Baja |
| API Management (M03.06, M04.10) | No evaluado. | Alcance de experiencia por confirmar. | No evaluado | Propósito, políticas, gateway y diferencias respecto a CPI. | Media |
| Azure, CI/CD (M10.05–07) | No evaluado en sesión. | Uso y mantenimiento de CI/CD declarados; sin diseño de pipeline desde cero. Azure según CV. | No evaluado | Precisar responsabilidades y conocer alternativas de integración. | Media |
| Liderazgo (M11.03–05, 08–11) | Explicó decisiones, delegación, comunicación y equilibrio deuda técnica/urgencia; propuso gestión de incidentes. | Q004, Q009, Q019–020; experiencia Nissan y liderazgo declarado en CV. | 4 en escenarios y justificación de decisiones | Formalizar riesgos, responsables, plazos y evidencias; no inferir nivel 5 global. | Baja |
| Comunicación técnica (M12.02–05, 08) | Expuso contexto de negocio y fundamentos; mejoró síntesis en preguntas transversales. | Q001–020; evaluación textual, no verbal. | Pendiente de nivel integral | Practicar respuestas verbales breves y entrevista simulada. | Media transversal |

## 2. Continuidad

- Prioridades de aprendizaje aprobadas en ROADMAP.md, sección 4.2.
- Mantener diagnóstico M00 en curso. No marcar módulos técnicos completados por las respuestas de esta sesión.
- En sesión 002, dedicar el esfuerzo a brechas del cargo y evaluar antes de enseñar; no repetir contenidos dominados.
- El refuerzo práctico de Cloud Connector queda diferido mientras no haya acceso al trial.
