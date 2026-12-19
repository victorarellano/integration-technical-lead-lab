# Integration Technical Lead Lab - Preparación de entrevista técnica

## Sesión 001 - Diagnóstico y preparación de entrevista técnica

- **Etapa:** 1 - Preparación entrevista Megacentro.
- **Cargo:** Líder Técnico de Integraciones y Arquitectura de Soluciones.
- **Bloques:** 01 - Nissan Argentina (NSAMVP) y SAP; 02 - Diagnóstico transversal.
- **Alcance:** preguntas 001–020, incluidas las aclaraciones de la pregunta 007.
- **Estado:** sesión 001 cerrada; diagnóstico general M00 en curso.
- **Fuentes:** respuestas del participante durante la sesión 001, CV.md, JOB_DESCRIPTION.md, ROADMAP.md y METHODOLOGY.md.

> Documento de preparación, no especificación técnica del sistema original. Las respuestas propuestas sintetizan la experiencia declarada durante la sesión; los diagramas son reconstrucciones conceptuales. No se han inspeccionado los artefactos de Nissan ni se han validado las configuraciones en un entorno SAP durante esta sesión. Los contenidos de refuerzo y las alternativas hipotéticas se identifican como tales.

### Objetivo

Preparar respuestas claras y técnicamente fundamentadas sobre una experiencia real de integración empresarial, enfatizando el valor de negocio, la responsabilidad personal, la arquitectura, las decisiones y sus restricciones. No memorizar configuraciones ni reconstruir detalles de proyectos antiguos sin una necesidad concreta.

---

## 1. Preguntas y respuestas mejoradas

### 001 - Experiencia profesional en integración SAP

**Roadmap:** M00.01 · M04 · M12.08.

**Pregunta:** ¿En qué consistía el proyecto NSAMVP, qué problema buscaba resolver y cuál fue tu responsabilidad técnica?

**Respuesta sugerida:**

> NSAMVP fue un proyecto desarrollado para Nissan Argentina con el objetivo de automatizar la integración de información logística y centralizarla en SAP HANA. Anteriormente, los dealers debían consultar diferentes planillas e interfaces para identificar en qué etapa se encontraba un vehículo y estimar su fecha de llegada.
>
> Mi responsabilidad consistió en interpretar los requerimientos entregados por los stakeholders funcionales, diseñar la solución técnica que automatizara la integración e implementar sus componentes. La información centralizada serviría de base para una aplicación SAP Fiori destinada al seguimiento de las órdenes y a la gestión de reservas de vehículos.

**Evaluación:** contexto funcional y responsabilidad personal explicados. Destacar el problema del negocio antes de enumerar tecnologías.

### 002 - Diseño de la solución de integración

**Roadmap:** M00.02 · M01 · M04 · M02.10.

**Pregunta:** ¿Cómo diseñaste la arquitectura de integración desde los orígenes hasta SAP HANA y por qué?

**Respuesta sugerida:**

> Una restricción del negocio era adoptar el entorno cloud de SAP. Diseñamos una solución que recibía archivos CSV correspondientes a distintas etapas logísticas. Las plantas depositaban las interfaces en servidores FTP, un proceso batch externo normalizaba esos archivos antes de su consumo por iFlows programados en SAP Cloud Integration.
>
> Los iFlows procesaban los registros e invocaban un servicio OData implementado con SAP CAP. La solución aplicaba las reglas de negocio y persistía la información en SAP HANA. Las etapas logísticas que utilizaban planillas Excel disponían de una vía de ingreso mediante la aplicación destinada a los dealers y un servicio OData.
>
> Con esto se establecía una base centralizada de información logística para el seguimiento de vehículos. La solución separaba la preparación de interfaces, la integración y el procesamiento de negocio.

La configuración de accesos mediante SAP Cloud Connector fue delegada. El alcance original descrito incluía una segunda etapa funcional en Fiori, no se ha confirmado aquí su fecha de puesta en producción ni la responsabilidad personal del participante sobre esa aplicación.

### 003 - Justificación del preprocesamiento externo

**Roadmap:** M02.10 · M01.05 · M04.05.

**Pregunta:** ¿Por qué incorporar un proceso externo de normalización en lugar de efectuar toda la transformación dentro del iFlow mediante Groovy?

**Respuesta sugerida:**

> Las interfaces CSV de cada etapa logística tenían necesidades de normalización propias. Opté por resolverlas mediante procesos batch independientes porque facilitaba la implementación y permitía reducir la complejidad de los iFlows y la cantidad de código Groovy personalizado. Cada interfaz disponía de su propio proceso de normalización, con un mecanismo centralizado de manejo de errores.
>
> De esta manera, los iFlows recibían archivos preparados para su procesamiento por registro y se enfocaban en la integración. La contrapartida era contar con componentes externos que también debían mantenerse y monitorearse.

**Refuerzo:** minimizar scripts personalizados cuando existen mecanismos estándar adecuados es un criterio de diseño, no una regla absoluta. La normalización externa debe justificarse frente a las capacidades de transformación disponibles en la plataforma.

### 004 - Experiencia con SAP Cloud Connector

**Roadmap:** M00.01 · M04.08.

**Pregunta:** ¿Instalaste y configuraste personalmente Cloud Connector en Nissan?

**Respuesta sugerida:**

> Incorporamos SAP Cloud Connector en el diseño para habilitar la comunicación entre SAP Integration Suite y el servidor FTP. Delegué la configuración de los accesos a un tercero responsable de la conectividad. Posteriormente trabajé con Cloud Connector en mi laboratorio de SAP Integration Suite, por lo que conozco su propósito y los fundamentos de su configuración, aunque no fui quien configuró directamente esa conectividad en el entorno productivo de Nissan.

**Distinción:** diseño y coordinación profesional confirmados por el relato, configuración productiva directa no realizada. Práctica de laboratorio declarada, validación práctica pendiente en este diagnóstico.

### 005 - Fundamentos de SAP Cloud Connector

**Roadmap:** M04.08 · M08 · M00.02.

**Pregunta:** ¿Qué problema resuelve Cloud Connector y cómo permite acceder desde la nube a un servidor de una red privada?

**Respuesta sugerida tras el refuerzo:**

> Cloud Connector habilita el acceso controlado desde SAP BTP a sistemas de una red privada. Establece un túnel TLS iniciado desde la red interna hacia la nube y permite definir mapeos de hosts y puertos virtuales hacia sistemas internos autorizados.
>
> Esto evita exponer directamente el servidor interno a Internet y centraliza el control de los accesos. No reemplaza al firewall: deben permitirse las comunicaciones salientes necesarias y mantenerse los controles de red correspondientes.

**Evaluación:** el propósito y la seguridad fueron identificados autónomamente. El mecanismo de establecimiento del túnel y el mapeo virtual se reforzaron durante la revisión.

### 006 - Aplicación práctica de Cloud Connector

**Roadmap:** M04.08 · M04.07.

**Pregunta:** ¿Cómo configurarías un iFlow para consumir archivos desde un servidor SFTP ubicado en una red privada?

**Respuesta sugerida tras el refuerzo:**

> Primero vincularía Cloud Connector con la subcuenta BTP y configuraría un mapeo TCP del host y puerto virtual al servidor SFTP interno. En Cloud Integration configuraría el adaptador SFTP Sender con proxy On-Premise y el host virtual, junto con el Location ID cuando corresponda.
>
> Configuraría las credenciales o la autenticación por clave SSH, verificaría la clave pública del servidor mediante Known Hosts y definiría el directorio, filtro de archivos y programación de la lectura. Finalmente comprobaría la conectividad y ejecutaría una prueba de extremo a extremo.

**Evaluación:** recordó la subcuenta y el mapeo, requirió ayuda para recordar el adaptador. El participante manifestó haber comprendido el refuerzo. No se ejecutó una nueva configuración: acceso al trial BTP no disponible, al menos hasta fines de enero de 2027.

La sección 3 contiene el procedimiento ilustrativo utilizado en el repaso. SFTP es un protocolo basado en SSH, no debe identificarse automáticamente con el FTP mencionado en la experiencia Nissan.

### 007 - Enterprise Integration Patterns y manejo de fallos

**Roadmap:** M01.05 · M01.07 · M01.08 · M04.06 · M04.13.

**Pregunta:** ¿Qué patrones de integración utilizaste y cómo manejabas los errores durante el procesamiento de registros?

**Respuesta sugerida:**

> Uno de los patrones utilizados fue Request-Reply, para invocar de forma síncrona el servicio OData desde CPI y recibir el resultado. Ante una excepción del iFlow, utilizábamos un Exception Subprocess para tratar el error, generar un mensaje personalizado y enviar al operador un correo con la información necesaria para diagnosticar el problema, incluida la identificación del archivo.
>
> Cuando se producía un fallo, la carga quedaba pendiente de corrección y posterior procesamiento. El sistema también manejaba estados de los registros cargados. No recuerdo con precisión el mecanismo de consistencia y recuperación de una carga parcial, por lo que no afirmaría que todo el archivo se ejecutaba en una única transacción.

**Aclaraciones 007.1 y 007.2:**
- Se mencionó el manejo transaccional del servicio OData y un estado previo de los registros persistidos.
- No se confirmó si existía una transacción global, una operación de finalización de carga, compensación o una estrategia concreta de reintentos e idempotencia.
- Una excepción en CPI no revierte por sí sola transacciones independientes ya confirmadas en el sistema receptor.
- El procesamiento por registro se relaciona conceptualmente con el patrón Splitter, pero no se confirmó el componente específico que realizaba la división.
- Exception Subprocess es un mecanismo de tratamiento de excepciones de CPI, no equivale por sí solo a un patrón EIP.

Se acordó no profundizar en detalles que obliguen a recuperar el proyecto original antes de la entrevista. La revisión de consistencia, idempotencia y recuperación puede retomarse posteriormente mediante escenarios hipotéticos claramente diferenciados.

### 008 - SAP CAP como capa de servicios

**Roadmap:** M02.10 · M04.12 · M05.09.

**Pregunta:** ¿Por qué utilizar SAP CAP entre CPI y SAP HANA en lugar de una escritura directa desde el iFlow?

**Respuesta sugerida:**

> La solución no consistía únicamente en persistir información. Había reglas de negocio definidas en el análisis funcional y era necesario registrar el resultado de la carga de cada interfaz. SAP CAP proporcionaba la capa de servicios que coordinaba ese procesamiento y la persistencia.
>
> De este modo CPI podía concentrarse en el flujo de integración, mientras que CAP coordinaba las operaciones de negocio y los procedimientos almacenados de HANA implementaban parte de las reglas.

**Evaluación:** separación de responsabilidades y trazabilidad justificadas. La respuesta incorpora la aclaración posterior de la pregunta 009 sobre la ubicación de las reglas en HANA.

### 009 - Autonomía y liderazgo técnico

**Roadmap:** M11.03 · M11.10 · M11.11 · M12.05.

**Pregunta:** ¿Qué autonomía tenías para tomar decisiones y cómo las coordinabas con el equipo y los stakeholders?

**Respuesta sugerida:**

> Tenía autonomía para definir cómo implementar la solución y seleccionar las herramientas. Presentaba las decisiones al equipo y comunicaba a los stakeholders funcionales aquellas que afectaban al negocio.
>
> Por ejemplo, decidimos que CAP coordinara las operaciones e invocara procedimientos almacenados en SAP HANA para una parte de las reglas de negocio. Los stakeholders necesitaban comprender esas reglas y nos habían indicado que conocían SQL en HANA. La decisión aprovechaba ese conocimiento y atendía una necesidad específica del proyecto.

**Evaluación:** evidencia declarada de autonomía, comunicación de decisiones y alineamiento con las capacidades del equipo funcional. No implica que los stakeholders modificaran procedimientos productivos ni que esta estrategia sea recomendable en todos los proyectos.

---

## 2. Arquitectura conceptual de Nissan NSAMVP

### 2.1. Flujo de integración y consumo

```mermaid
flowchart TD
    P["Plantas de origen<br/>Interfaces CSV"] --> F["Servidor FTP"]
    F --> B["Procesos batch externos<br/>Normalización por interfaz"]
    B --> N["Archivos normalizados<br/>Ubicación exacta no confirmada"]
    N -->|"Lectura programada"| CPI["SAP Cloud Integration (CPI)<br/>iFlows"]
    CPI -->|"Request-Reply / OData"| CAP["SAP CAP<br/>Capa de servicios y coordinación"]
    CAP -->|"Invocación"| SP["SAP HANA<br/>Procedimientos almacenados"]
    SP --> DB["SAP HANA<br/>Repositorio logístico"]
    E["Planillas Excel"] --> DP["Aplicación para dealers<br/>SAP Fiori (etapa funcional)"]
    DP -->|"Ingreso / consulta vía servicio"| CAP
    CC["SAP Cloud Connector<br/>Acceso a red interna"] -. "Habilita conectividad" .-> CPI
    CC -. "Accesos configurados por tercero" .-> F
```

**Lectura del diagrama:** las flechas sólidas representan el flujo lógico de datos u operaciones, no necesariamente conexiones físicas directas. Cloud Connector habilitaba el acceso al FTP desde CPI; no efectuaba la normalización. La ubicación del archivo normalizado, el tipo exacto de adaptador FTP/SFTP y los detalles del mecanismo de consulta de Fiori no se han verificado.

### 2.2. Responsabilidades principales

| Componente | Responsabilidad descrita |
|---|---|
| FTP | Recepción de interfaces logísticas de origen. |
| Batch externo | Preparar y normalizar archivos según la interfaz, con manejo centralizado de errores. |
| Cloud Connector | Habilitar la conectividad entre CPI y la red donde se ubicaba el servidor. |
| CPI | Lectura programada, procesamiento de registros, invocación de servicios y tratamiento de errores. |
| CAP | Exponer servicios OData y coordinar las operaciones de procesamiento. |
| HANA | Persistir información logística y ejecutar procedimientos almacenados con reglas de negocio. |
| Fiori / Dealer Portal | Ingreso y consulta de información para dar soporte al seguimiento de vehículos, según la etapa funcional descrita. |

### 2.3. Manejo de fallos y recuperación operacional

```mermaid
flowchart TD
    A["Archivo normalizado"] --> B["iFlow: procesamiento de registros"]
    B --> C["Invocación OData / CAP"]
    C --> D{"¿Excepción?"}
    D -->|No| E["Continuar carga"]
    D -->|Sí| F["Exception Subprocess"]
    F --> G["Mensaje personalizado y detalle técnico"]
    G --> H["Notificar operador e identificar archivo"]
    H --> I["Carga pendiente de corrección"]
    I --> J["Corrección y reprocesamiento"]
    J -. "Mecanismo exacto no confirmado" .-> B
```

El diagrama presenta el flujo operacional descrito. No establece garantías de atomicidad, ausencia de duplicados ni confirmación de todos los registros como una única transacción.

---

## 3. Refuerzo técnico - Conectividad SFTP on-premise

Ejercicio ilustrativo para recuperar conocimientos; **no representa la configuración real de Nissan**.

```mermaid
flowchart TD
    subgraph CLOUD["SAP BTP - Subcuenta"]
        IF["Cloud Integration<br/>SFTP Sender"]
        CS["Conectividad de BTP"]
        IF -->|"Proxy On-Premise<br/>sftp-logistica:22"| CS
    end
    subgraph ONPREM["Red privada"]
        CC["SAP Cloud Connector<br/>Mapeo virtual a interno"]
        SF["Servidor SFTP<br/>192.168.1.100:22"]
        CC -->|"TCP / SSH"| SF
    end
    CC -. "Establece túnel TLS hacia BTP" .-> CS
    CS -->|"Acceso mediante túnel establecido"| CC
```

### 3.1. Configuración de ejemplo

1. Vincular SAP Cloud Connector con la subcuenta correspondiente.
2. Crear el mapeo en Cloud To On-Premises / Access Control:

| Parámetro | Ejemplo |
|---|---|
| Backend Type | Non-SAP System |
| Protocol | TCP |
| Internal Host | 192.168.1.100 |
| Internal Port | 22 |
| Virtual Host | sftp-logistica |
| Virtual Port | 22 |

3. En Cloud Integration, preparar el material de seguridad: credenciales de usuario o claves para autenticación SSH, según corresponda; establecer la confianza en la clave pública del servidor con SSH Known Hosts. Verificar la huella de la clave a través de una fuente confiable, no aceptar automáticamente claves desconocidas.
4. Configurar el adaptador SFTP Sender:

| Parámetro | Ejemplo |
|---|---|
| Address | sftp-logistica:22 |
| Proxy Type | On-Premise |
| Location ID | El configurado en Cloud Connector, si aplica |
| Directory | interfaces/logistica |
| File Name | *.csv |
| Authentication | User Name/Password (o clave pública, según el servidor) |
| Credential Name | SFTP_LOGISTICA (para credenciales de usuario) |
| Scheduler | Cada 15 minutos |

5. Comprobar la conectividad y autenticación mediante las pruebas SSH disponibles en Cloud Integration. Desplegar el iFlow y validar la lectura de un archivo controlado, la ejecución esperada y los errores.

**Validación pendiente:** ejecutar este procedimiento en el laboratorio cuando se recupere el acceso a BTP. Los nombres y opciones pueden variar según el perfil de runtime y versión del adaptador.

### 3.2. Referencias oficiales para consultar

- [SAP Help - Configure Access Control (TCP)](https://help.sap.com/docs/CP_CONNECTIVITY/cca91383641e40ffbe03bdc78f00f681/befd4374d33a4833be117d7149b6a103.html?locale=en-US).
- [SAP Help - Configure the SFTP Sender Adapter](https://help.sap.com/docs/cloud-integration/sap-cloud-integration/configure-sftp-sender-adapter).
- [SAP Help - Maintaining SSH Known Hosts for SFTP Connectivity](https://help.sap.com/docs/integration-suite/sap-integration-suite/update-known-hosts-file).
- [SAP Help - Cloud Connector](https://help.sap.com/docs/connectivity/sap-btp-connectivity-cf/cloud-connector).

---

## 4. Decisiones arquitectónicas y trade-offs

Las ventajas y riesgos son criterios de análisis para defender las decisiones, no son resultados medidos en Nissan.

| Decisión | Fundamento declarado | Trade-offs que conviene reconocer |
|---|---|---|
| Integración en SAP BTP/CPI | El negocio planteó adoptar el entorno cloud de SAP. | Aprovechamiento del ecosistema frente a dependencia de plataforma y necesidades de operación de la nube. |
| Normalización externa | Facilitar preparación de interfaces y reducir scripts personalizados en iFlows. | Menor complejidad del flujo frente a mayor número de componentes, monitoreo y coordinación operacional. |
| Procesamiento programado | Las interfaces de las etapas logísticas llegaban como archivos. | Automatización de cargas frente a latencia dependiente del calendario, volumen y tiempo de procesamiento. |
| SAP CAP y OData | Necesidad de coordinar reglas y registrar el resultado de las cargas. | Contrato de servicio y separación de responsabilidades frente a latencia, versionamiento y gestión de errores entre capas. |
| Procedimientos almacenados en HANA | Los stakeholders conocían SQL y necesitaban comprender las reglas. | Aprovechamiento del conocimiento existente y procesamiento próximo a los datos frente a acoplamiento a HANA y coordinación de pruebas y versiones. |
| Notificación al operador | Informar errores y mantener identificada la carga pendiente. | Facilita intervención humana, no reemplaza una estrategia de recuperación, idempotencia ni observabilidad integral. |

## 5. Posibles contrapreguntas de entrevista

No es necesario responderlas ahora. Son escenarios de preparación, no afirmaciones sobre la implementación original.

| Pregunta posible | Eje de respuesta |
|---|---|
| ¿Cuándo preferirías transformar dentro de CPI en vez de usar un batch externo? | Transformaciones estándar, simplicidad operativa, mantenibilidad y complejidad de la lógica. |
| ¿Qué harías si una llamada a OData falla después de procesar parte de un archivo? | Determinar límites transaccionales y estados, evaluar idempotencia, reintento, reconciliación o compensación. Distinguir propuesta actual de experiencia pasada. |
| ¿Qué ventaja aporta CAP si existen procedimientos almacenados? | Contrato de servicio, coordinación de operaciones y desacoplamiento de consumidores respecto a acceso directo a la base de datos. |
| ¿Qué harías si los stakeholders requiriesen reglas más fáciles de cambiar? | Evaluar impacto, responsables, pruebas, trazabilidad y alternativas de ubicación de lógica según el contexto. |
| ¿Has configurado Cloud Connector en producción? | No directamente en Nissan: decisión de diseño y coordinación, práctica declarada en laboratorio. |
| ¿Qué resultados obtuvo el proyecto? | Explicar el objetivo de centralización y trazabilidad, evitando métricas o resultados de producción no confirmados. |

## 6. Evaluación preliminar del bloque Nissan

No se asignan niveles definitivos ni se marcan competencias como completadas. Esta tabla es evidencia preparatoria para la futura actualización de SKILLS_MATRIX.md.

| Competencia | Evidencia de la sesión | Pendiente |
|---|---|---|
| Diseño de integraciones (M01, M02) | Explicó problema, restricciones, flujo y decisiones arquitectónicas de Nissan. | Defender trade-offs de forma más concisa. |
| CPI / iFlows (M04.04–M04.06) | Describió integración batch, Request-Reply y tratamiento de excepciones. | Precisar alcance personal de implementación y mantenimiento de iFlows cuando sea relevante. |
| EIP y consistencia (M01.05, M01.07–M01.08) | Reconoció Request-Reply, gestión de errores y existencia de estados previos. | Reforzar clasificación de patrones, límites transaccionales e idempotencia, mecanismo original no confirmado. |
| Cloud Connector (M04.08) | Propósito y mapeo explicados, configuración productiva delegada, nivel conceptual inicial 1 demostrado en la pregunta 005. | Refuerzo conceptual realizado, aplicación práctica pendiente cuando vuelva el trial. No elevar el nivel sin nueva evidencia. |
| CAP / OData / HANA (M04.12, M05.09) | Explicó separación de capas, trazabilidad y uso de procedimientos almacenados. | Profundizar solo si la entrevista lo requiere. |
| Liderazgo técnico (M11) | Declaró autonomía para decidir, presentar decisiones y coordinar configuración de conectividad. | Recuperar evidencias equivalentes en otras experiencias. |
| Comunicación profesional (M12) | Buen contexto de negocio y explicación técnica, oportunidad de síntesis detectada. | Practicar respuestas verbales de 60–90 segundos sin memorizar textos. |

### Puntos para el cierre y la siguiente sesión

- Mantener como fortaleza preliminar la capacidad de justificar decisiones en función de restricciones y necesidades del negocio.
- Priorizar respuestas de alto nivel, con profundidad adaptada a la pregunta del entrevistador.
- Registrar las brechas planteadas sin exigir revisar código histórico de Nissan.
- Desde la pregunta 010, el participante aprobó un diagnóstico transversal, sin reconstruir exhaustivamente cada proyecto.
- Consultar SKILLS_MATRIX.md para la evaluación global y ROADMAP.md para el avance y las prioridades.
- Documento de apoyo anticipado autorizado por el participante, la actualización documental se prepara para su incorporación al repositorio.

---

## 7. Bloque transversal - Preguntas 010–020

Preguntas originales completas y respuestas sugeridas, basadas en las respuestas del participante y los refuerzos realizados durante la sesión. Las respuestas mejoradas no constituyen evidencia adicional de conocimiento autónomo ni de experiencia productiva.

### 010 - Arquitectura de integración empresarial

**Roadmap:** M01.02–03 · M02.10.

**Pregunta:** Si una empresa necesita integrar múltiples aplicaciones con su ERP, ¿qué criterios utilizarías para decidir entre una integración punto a punto y una plataforma centralizada de integración como SAP Integration Suite?

Evalúa las alternativas desde la perspectiva de un líder técnico.

**Respuesta sugerida:**

> Si la empresa ya dispone de SAP Integration Suite y necesita integrar múltiples aplicaciones con su ERP, evaluaría utilizar esa plataforma porque ofrece mecanismos estandarizados de conectividad, transformación, monitoreo y gestión de errores. Esto puede reducir la necesidad de desarrollar componentes específicos para cada integración.
>
> Sin embargo, no descartaría una integración punto a punto para escenarios simples y acotados. Evaluaría la cantidad de interfaces, su complejidad, los requisitos de seguridad, las necesidades operacionales, la mantenibilidad y el costo de la solución. La decisión debe responder al contexto del negocio, no solamente a la disponibilidad de una herramienta.

**Observación:** el participante priorizó una plataforma consolidada. Se reforzó que desarrollar una integración en el backend no implica necesariamente una mayor tasa de errores, deben compararse las alternativas y sus trade-offs.

### 011 - Integración síncrona y asíncrona

**Roadmap:** M01.04 · M01.07.

**Pregunta:** ¿En qué circunstancias utilizarías una integración síncrona y en cuáles una asíncrona? Menciona un ejemplo de cada una.

**Respuesta sugerida:**

> Utilizaría integración síncrona cuando necesito obtener una respuesta inmediata del sistema externo para continuar una operación, por ejemplo, consultar la disponibilidad de stock antes de confirmar un pedido.
>
> Utilizaría integración asíncrona cuando no necesito esperar el resultado para continuar el proceso, por ejemplo, enviar un correo al cliente notificando que su orden de compra fue generada. Podría incorporar una cola de mensajes para desacoplar ese procesamiento y mejorar la confiabilidad mediante persistencia, confirmaciones de recepción, reintentos e idempotencia.

**Observación:** respuesta correcta y con ejemplos pertinentes. Una cola no garantiza por sí sola que el destinatario procese el mensaje exitosamente.

### 012 - Idempotencia

**Roadmap:** M01.07–08 · M04.06.

**Pregunta:** Supongamos que una integración envía una orden de compra a SAP, pero se produce un timeout antes de recibir la respuesta. El sistema de origen desconoce si SAP registró la orden.

¿Cómo diseñarías la integración para permitir un reintento sin correr el riesgo de generar una orden de compra duplicada?

**Complemento:** Si SAP es un sistema externo y no tienes control sobre su base de datos, ¿cómo resolverías el mismo problema?

**Respuesta sugerida:**

> Utilizaría un identificador único de la orden, que se mantenga estable entre los reintentos. Si tuviera control sobre el sistema receptor, podría implementar una restricción de unicidad que impida registrar dos veces la misma orden.
>
> Si no controlo SAP, evaluaría las capacidades de idempotencia de su API. En CPI podría registrar las órdenes procesadas exitosamente y evitar repetirlas. Ante un timeout con resultado desconocido, consultaría SAP utilizando la referencia externa de la orden, si la API permite hacerlo, antes de reintentar la creación. También reutilizaría el Message ID cuando el servicio receptor soporte explícitamente la detección de duplicados mediante ese identificador.

**Observación:** el participante propuso tres alternativas: control de procesados mediante Idempotent Process Call/Data Store, consulta previa GET antes de POST y reutilización de Message ID. El control en CPI no garantiza por sí solo que una llamada que terminó con timeout no haya sido confirmada en SAP. Una consulta previa tampoco evita necesariamente duplicados concurrentes. La garantía depende del contrato del receptor, si no se puede determinar el resultado, corresponde reconciliar o gestionar el caso pendiente en lugar de reintentar ciegamente.

### 013 - Orquestación y coreografía

**Roadmap:** M01.06 · M09.03–04.

**Pregunta:** ¿Cuál es la diferencia entre **orquestación y coreografía de servicios**, y qué criterios utilizarías para elegir una u otra en una arquitectura de integración empresarial?

**Respuesta sugerida tras el refuerzo:**

> En una orquestación existe un componente que coordina la ejecución de los servicios, determina su secuencia y controla el flujo del proceso. La utilizaría cuando necesito gestionar explícitamente las dependencias, decisiones y excepciones de un proceso empresarial.
>
> En una coreografía no existe un coordinador global del flujo: los servicios reaccionan a eventos y ejecutan sus responsabilidades de manera autónoma. La elegiría cuando esa autonomía y el desacoplamiento aporten valor al sistema. Consideraría la dificultad adicional para comprender el flujo completo y diagnosticar fallos. Ambos enfoques pueden coexistir.

**Validación del aprendizaje:** Considerando esta explicación, ¿por qué crees que la coreografía puede dificultar el diagnóstico de un incidente en producción?

> Como la ejecución del proceso está distribuida entre varios servicios, resulta más difícil reconstruir la secuencia y el estado de una operación. Utilizaría un Correlation ID para relacionar los registros y eventos de una misma operación de negocio, complementándolo con logs estructurados y trazabilidad distribuida.

**Observación:** el participante solicitó explicación inicial de los conceptos, después identificó autónomamente la dificultad de trazabilidad y el mecanismo de correlación. No se evaluó implementación práctica.

### 014 - Arquitectura de soluciones

**Roadmap:** M02.04–07 · M02.10.

**Pregunta:** ¿En qué circunstancias recomendarías una arquitectura de microservicios en lugar de una arquitectura monolítica y qué desventajas considerarías antes de tomar esa decisión?

**Respuesta sugerida:**

> Consideraría microservicios cuando necesitara separar responsabilidades de negocio que requieran evolucionar, desplegarse y escalarse de forma independiente, y cuando la organización tuviera capacidad para operar ese tipo de arquitectura.
>
> Si esas necesidades no justifican la distribución, preferiría un monolito modular. Un monolito también permite separar responsabilidades y desacoplar operaciones mediante eventos.
>
> Los microservicios introducen complejidad operacional, problemas de latencia y fallos de red, y requieren estrategias de resiliencia, consistencia de datos entre servicios y recuperación o compensación de operaciones. También hacen más complejas la trazabilidad y la depuración.

**Observación:** el participante identificó los principales trade-offs de sistemas distribuidos. La complejidad del negocio por sí sola no obliga a usar microservicios. Conocimiento conceptual demostrado, sin experiencia práctica declarada en microservicios.

### 015 - Integración de datos: ETL y ELT

**Roadmap:** M05.02.

**Pregunta:** ¿Cuál es la diferencia entre los procesos **ETL y ELT**, y qué criterios utilizarías para decidir cuál implementar?

**Respuesta sugerida:**

> La diferencia principal es dónde y cuándo transformamos los datos. En ETL extraemos la información, la transformamos y luego la cargamos en el destino. En ELT primero la cargamos en el destino y posteriormente ejecutamos allí las transformaciones.
>
> La decisión depende de la sensibilidad y el volumen de los datos, los requerimientos de calidad, y la capacidad de procesamiento del destino. Usaría ETL cuando necesitara validar o anonimizar información antes de almacenarla en el destino. ELT resulta conveniente cuando la plataforma de destino tiene capacidad para transformar los datos y es válido conservar la información original según las políticas aplicables.

**Observación:** respuesta inicial correcta, identificó sensibilidad y capacidad de procesamiento como criterios.

### 016 - Calidad e integración de datos

**Roadmap:** M05.03 · M05.09.

**Pregunta:** Debes integrar información de clientes provenientes de cinco sistemas empresariales en un repositorio central.

¿Cómo abordarías los problemas de duplicidad, diferencias de formatos e inconsistencias de información entre los sistemas de origen?

**Respuesta sugerida:**

> Definiría un modelo de datos canónico para que los distintos sistemas transformen su información a un formato común. Para resolver la duplicidad, establecería identificadores únicos y reglas de coincidencia exacta o difusa, dependiendo de la calidad de los datos de origen.
>
> Para las inconsistencias, acordaría con los responsables funcionales las reglas de calidad de datos, la fuente autorizada para cada atributo y los criterios para resolver conflictos. Los casos ambiguos se tratarían de forma controlada para evitar unir clientes que no corresponden a la misma entidad.

**Observación:** el participante identificó el modelo canónico y la deduplicación, se complementó la respuesta con reglas de resolución de inconsistencias y fuente autorizada. Estos problemas también se relacionan con Master Data Management (MDM).

### 017 - Rendimiento de bases de datos

**Roadmap:** M06.03 · M06.05–09.

**Pregunta:** Un procedimiento almacenado en SQL Server que anteriormente tardaba segundos comienza a demorar varios minutos, afectando un proceso de integración empresarial.

¿Qué estrategia seguirías para diagnosticar y resolver el problema?

**Respuesta sugerida:**

> Primero revisaría si existe un problema de bloqueos, las estadísticas de espera y el plan de ejecución del procedimiento. Cuando Query Store esté disponible, compararía el comportamiento histórico y los planes de ejecución para identificar una posible regresión.
>
> En función del diagnóstico, evaluaría actualizar estadísticas, recuperar temporalmente un plan que haya demostrado buen rendimiento, u optimizar las consultas y los índices involucrados. Verificaría el efecto de los cambios antes de dar por resuelto el incidente.
>
> Si el problema está relacionado con la cantidad de información procesada, también evaluaría ajustes en la integración, como el procesamiento por lotes, teniendo en cuenta la consistencia de las operaciones.

**Observación:** buena secuencia de diagnóstico y alternativas de resolución. Actualizar estadísticas, forzar un plan o crear índices no son acciones automáticas: deben estar justificadas por la evidencia.

### 018 - Seguridad de integraciones

**Roadmap:** M08.01–04.

**Pregunta:** ¿Cuál es la diferencia entre OAuth 2.0, JWT y mTLS, y cómo podrían complementarse para proteger una integración entre dos sistemas empresariales?

**Respuesta sugerida:**

> mTLS establece un canal cifrado y autentica mutuamente a ambos sistemas mediante certificados digitales. OAuth 2.0 es un framework de autorización que permite obtener y utilizar tokens para acceder a recursos protegidos.
>
> JWT es un formato de token que permite transportar atributos o claims, por ejemplo, un access token de OAuth 2.0 puede expresarse como JWT, aunque no es obligatorio.
>
> En una integración entre dos sistemas utilizaría mTLS para proteger el canal y verificar la identidad de las partes, y OAuth 2.0 para controlar el acceso a los recursos. Si el token fuese un JWT firmado, el sistema receptor debería verificar su firma y los claims aplicables, como emisor, audiencia y vigencia.

**Observación:** respuesta inicial conceptualmente correcta. La validación de una conexión TLS y la validación de los permisos del token cumplen responsabilidades distintas, JWT no es un protocolo de autorización.

### 019 - Continuidad operacional y gestión de incidentes

**Roadmap:** M09.03–05 · M09.10 · M11.09–10.

**Pregunta:** Una integración crítica con SAP comienza a fallar intermitentemente, afectando la operación del negocio.

Como líder técnico, ¿cómo gestionarías el incidente desde su detección hasta la recuperación del servicio?

**Respuesta sugerida:**

> Primero identificaría el fallo utilizando las herramientas de monitoreo y los logs, dimensionaría el impacto y comunicaría el incidente a los interesados. Coordinaría a los responsables técnicos de los sistemas afectados.
>
> La prioridad sería restablecer la operación lo antes posible, mediante una medida de contingencia segura o una solución definitiva si ya conocemos la causa.
>
> Luego profundizaría el análisis utilizando logs, métricas y trazas para identificar el origen de los fallos e implementar las correcciones necesarias. Una vez estabilizado el servicio, identificaría y reprocesaría las operaciones pendientes con los controles necesarios para evitar duplicidad o inconsistencia de datos.
>
> Finalmente, verificaría la recuperación efectiva del servicio, comunicaría el cierre y realizaría un análisis de causa raíz (RCA) para definir acciones que reduzcan la probabilidad de que el incidente vuelva a ocurrir.

**Observación:** se evalúa la gestión integral del incidente, no solamente las medidas de contingencia. La mitigación busca recuperar rápidamente el servicio, la resolución definitiva y las acciones preventivas buscan eliminar o reducir la causa del fallo. El participante describió correctamente ambas etapas.

### 020 - Liderazgo técnico y gestión de deuda técnica

**Roadmap:** M11.04 · M11.08 · M11.10–11.

**Pregunta:** El área de negocio solicita implementar urgentemente una integración, pero la solución rápida propuesta compromete la mantenibilidad y genera deuda técnica.

¿Cómo abordarías esta situación como líder técnico?

**Respuesta sugerida:**

> Buscaría una solución que permita responder a la urgencia del negocio, sin comprometer la seguridad, la consistencia de los datos ni otros requisitos críticos. Evaluaría el alcance mínimo necesario y comunicaría a los stakeholders las restricciones y los riesgos de la alternativa temporal.
>
> Si es razonable asumir deuda técnica, la acordaría explícitamente, documentaría las mejoras pendientes y su impacto, y establecería responsables, prioridad y plazo para regularizarlas. La deuda técnica debe ser una decisión consciente y gestionada, no una consecuencia que se ignore después de entregar la solución.

**Observación:** el participante priorizó correctamente la necesidad del negocio sin comprometer seguridad ni consistencia. Se reforzó la comunicación de riesgos y el seguimiento explícito de la deuda.

---

## 8. Cierre de sesión 001

- 20 preguntas trabajadas. No se requiere repetir de inmediato los fundamentos respondidos satisfactoriamente.
- Fortalezas observadas: razonamiento y argumentación técnica, alternativas de integración, arquitectura, resolución de problemas, seguridad y liderazgo. La síntesis mejoró en las respuestas transversales.
- Refuerzos efectuados: Cloud Connector, coreografía y criterios de selección de plataformas. No se realizó una validación práctica nueva.
- Brechas: tecnologías específicas del cargo y las que figuran en SKILLS_MATRIX.md.
- Próximo punto: sesión 002, revisión focalizada de S/4HANA e integración, SAP Datasphere, Power BI y arquitectura de datos; después API Management, Azure y CI/CD según tiempo y diagnóstico. Prioridades aprobadas en el cierre.
- Mantener el formato de un único resumen de preparación y evitar detalles de implementación histórica innecesarios.

---

## Sesión 002 - Refuerzo de brechas técnicas

- **Fecha:** 19 de diciembre de 2026.
- **Etapa:** 1 - Preparación entrevista Megacentro.
- **Estado:** en curso; bloques 1 y 2 cerrados y aprobados por el participante.
- **Alcance de este registro:** Q021–031. Q032 planteada, pendiente de respuesta.
- **Evidencia:** respuestas textuales y escenarios hipotéticos de esta sesión. Las respuestas sugeridas incorporan los refuerzos y no representan conocimiento autónomo adicional. No se realizaron laboratorios ni se acreditó experiencia productiva con S/4HANA o Datasphere. Las referencias SAP son puntos de consulta; no se verificaron en línea las particularidades de versiones, ediciones o conectores durante estos bloques.

## 9. Bloque 1 - SAP S/4HANA y mecanismos de integración

### 021 - Conocimiento previo de SAP S/4HANA

**Roadmap:** M04.02.

**Pregunta:** ¿Qué entiendes por SAP S/4HANA y qué función cumple dentro de una empresa?

**Respuesta sugerida tras el refuerzo:**

> S/4HANA es el ERP de nueva generación de SAP, diseñado para operar sobre SAP HANA. Integra procesos empresariales como finanzas, ventas, compras, inventario y logística. ECC es el ERP de la generación anterior, HANA es la plataforma de base de datos y BTP proporciona capacidades tecnológicas de integración, desarrollo, extensibilidad y datos.

**Observación:** el participante identificó inicialmente S/4HANA como el ERP de SAP. Se reforzaron sus fundamentos y la distinción de productos. La experiencia con BTP, CPI, CAP y HANA no implica experiencia directa con S/4HANA.

### 022 - Integración de comercio electrónico con SAP

**Roadmap:** M04.02 · M04.09 · M01.03.

**Pregunta:** Una empresa utiliza S/4HANA para inventario y ventas y una aplicación externa de comercio electrónico. Cada compra debe incorporarse al ERP. ¿Qué función cumpliría Integration Suite y por qué utilizarla en lugar de integrar directamente ambas aplicaciones?

**Respuesta sugerida:**

> Utilizaría CPI para mediar la consulta de disponibilidad y el registro del pedido en el ERP, centralizando las interfaces y desacoplando consumidores de detalles de implementación. El ERP ejecutaría las operaciones de negocio y sus validaciones. CPI asumiría la transformación, enrutamiento y coordinación de mensajes. Evaluaría también latencia, costos y dependencia operacional antes de optar por una capa intermedia.

**Observación:** el participante identificó ambas operaciones y, al solicitarse la justificación, explicó centralización, abstracción y separación de responsabilidades. La abstracción reduce el impacto de cambios en el ERP, no garantiza que desaparezca. Una consulta de disponibilidad no garantiza reserva de inventario.

### 023 - Conocimiento previo de mecanismos de integración

**Roadmap:** M04.09.

**Pregunta:** ¿Qué mecanismos conoces entre REST, OData, SOAP, IDoc, RFC y BAPI?

**Respuesta del participante:** conocimiento somero de todos salvo BAPI.

**Refuerzo:**

| Mecanismo | Concepto |
|---|---|
| REST | Estilo arquitectónico de servicios. |
| OData | Estándar para consulta y manipulación de datos de servicios RESTful mediante convenciones uniformes. |
| SOAP | Protocolo de intercambio de mensajes XML. |
| IDoc | Documento estructurado SAP; uso habitualmente asíncrono, con registros de control, datos y estado. |
| RFC | Mecanismo SAP de invocación remota de módulos de función, con modalidades síncronas y asíncronas. |
| BAPI | Interfaz estandarizada de negocio SAP; las BAPI clásicas se implementan mediante módulos de función habilitados para RFC. |

RFC es el mecanismo de invocación y BAPI define una operación de negocio; no todo módulo RFC es una BAPI. Muchas BAPI de modificación requieren confirmación explícita de transacción (por ejemplo, BAPI_TRANSACTION_COMMIT), según su contrato y contexto de ejecución. Se revisaron ejemplos de pedidos, órdenes de compra y materiales. Para nuevas integraciones, verificar interfaces liberadas y disponibles en la edición y versión correspondiente de S/4HANA, considerando Clean Core. No se comprobó disponibilidad de las BAPI concretas por edición.

### 024 - Protección de las reglas de negocio

**Roadmap:** M04.09 · M02.02.

**Pregunta:** ¿Qué riesgos introduce escribir directamente sobre las tablas de ventas de SAP HANA desde una aplicación externa, en lugar de utilizar una BAPI o una API de negocio?

**Respuesta sugerida:**

> Rompe la encapsulación de la lógica de negocio y puede eludir la protección de invariantes, validaciones, controles de autorización y auditoría. Puede generar inconsistencias entre módulos y acoplar la aplicación al modelo físico de datos, dificultando actualizaciones y mantenimiento.

**Observación:** el participante reconoció el riesgo de romper reglas y reformuló correctamente con encapsulación e invariantes. Las reglas las aplica la lógica del ERP, no la interfaz por sí sola. Se relacionó con Beridian de manera conceptual.

### 025 - Selección de mecanismos de integración

**Roadmap:** M04.09 · M01.04–05.

**Pregunta:** A) Consultar desde comercio electrónico disponibilidad de un producto con respuesta inmediata. B) Transferir durante la noche miles de pedidos hacia SAP, sin requerir respuesta funcional inmediata. Suponiendo que existen las interfaces necesarias, ¿qué mecanismos seleccionarías y por qué?

**Respuesta sugerida:**

> Para A usaría una API síncrona REST, eventualmente OData si está disponible. Para B evaluaría IDoc por su naturaleza documental y uso habitual asíncrono, considerando volumen, trazabilidad, recuperación y capacidades del ERP.

**Observación:** el participante seleccionó REST/OData e IDoc correctamente. Se aclaró que OData es un estándar abierto, no está limitado al ecosistema SAP y utiliza convenciones RESTful como $filter, $select, $expand y $metadata; la capacidad concreta depende del servicio. La asincronía no obliga a utilizar IDoc.

### 026 - Migración de ECC a S/4HANA

**Roadmap:** M04.02 · M04.09 · M02.10 · M11.03–04.

**Pregunta:** Una empresa migra de ECC a S/4HANA y tiene diez aplicaciones externas integradas mediante CPI con RFC, BAPI e IDoc. Como líder técnico, ¿qué revisarías antes de migrar para minimizar el impacto?

**Respuesta sugerida:**

> Inventariaría las interfaces y verificaría compatibilidad, disponibilidad y comportamiento funcional en S/4HANA. Procuraría preservar los contratos con las aplicaciones externas y concentrar ajustes en CPI cuando fuera viable. Compararía rendimiento antes y después, revisaría datos, endpoints, conectividad y credenciales, ejecutaría pruebas de regresión extremo a extremo y planificaría transición, recuperación de mensajes pendientes y reversión según corresponda.

**Observación:** el participante identificó compatibilidad de BAPI, preservación de contratos, desacoplamiento por CPI y rendimiento. Se reforzó que el contrato intacto no garantiza comportamiento inalterado y se complementaron las dimensiones operacionales. No es evidencia de una migración real.

### Cierre del bloque 1

- M04.02 y M04.09: revisados para la entrevista, sin marcar completado integral.
- Niveles provisionales aprobados: S/4HANA conceptual 1; mecanismos de integración 2 después de refuerzo asistido; razonamiento arquitectónico compatible con 4 en el escenario Q026, con omisiones operacionales.
- Validación productiva y práctica pendientes.

## 10. Bloque 2 - SAP Datasphere

### 027 - Conocimiento previo de Datasphere

**Roadmap:** M05.08.

**Pregunta:** ¿Qué sabes actualmente de SAP Datasphere?

**Respuesta sugerida tras el refuerzo:**

> Es una solución de gestión, integración y modelamiento de datos en la nube orientada a su consumo analítico, que permite trabajar con fuentes SAP y no SAP mediante capacidades como federación, replicación, transformación y modelamiento semántico.

**Observación:** el participante identificó correctamente la federación y la posibilidad de consolidar vistas de diversos orígenes. Se distinguieron consultas federadas sin copia persistente previa y replicación con almacenamiento local, relacionándolas con FDW de PostgreSQL y ETL tradicional como analogías conceptuales.

### 028 - Federación frente a replicación

**Roadmap:** M05.08 · M05.02 · M05.07.

**Pregunta:** Un dashboard Power BI debe consolidar ventas de S/4HANA, clientes de PostgreSQL y cinco años de datos históricos; lo consultarán frecuentemente 100 usuarios y requiere una actualización diaria. ¿Utilizarías federación, replicación o ambas? ¿Por qué?

**Respuesta sugerida:**

> Preferiría replicación diaria, porque cumple la frecuencia requerida y desacopla las consultas analíticas de los sistemas operacionales. Programaría la extracción en periodos de menor carga y evaluaría cargas incrementales cuando sea viable. La replicación requiere almacenamiento y deja datos con cierto desfase; la vigencia depende de la ejecución exitosa de las cargas y su duración. El rendimiento y consumo de red deben medirse.

**Observación:** el participante justificó correctamente la decisión por frecuencia, menor impacto esperado sobre producción, red y rendimiento, a cambio de almacenamiento y data staleness. Se precisó que la extracción sí genera carga sobre el origen y que las mejoras no están garantizadas sin medir.

**Refuerzo de componentes:** Connections; Spaces; Data Integration Monitor; Data Builder y Business Builder; Catalog; Remote Tables y Local Tables; Replication Flows, Transformation Flows/Data Flows; vistas gráficas y SQL; Analytic Models. Se explicó su relación con una arquitectura de almacenamiento y transformación de datos. Los componentes se revisaron, pero su funcionamiento no fue validado independientemente ni en un entorno.

### 029 - Capa semántica

**Roadmap:** M05.08 · M07.04.

**Pregunta:** ¿Qué entiendes por capa semántica de datos y qué beneficios aporta al consumo desde Power BI?

**Respuesta sugerida:**

> Es una capa de abstracción que representa los datos mediante conceptos de negocio, medidas, dimensiones, relaciones y reglas de cálculo compartidas. Facilita el consumo y la consistencia de indicadores sin exponer necesariamente el modelo físico. Un cubo OLAP es un ejemplo, pero no es la única implementación posible.

**Observación:** el participante relacionó correctamente la capa semántica con conceptos de negocio y cubos OLAP. Se precisó que distintos consumidores pueden no conservar la misma semántica según el mecanismo de acceso; no se comprobó la conexión concreta entre Power BI y Datasphere.

### 030 - Integración transaccional y analítica SAP

**Roadmap:** M04.05 · M04.02 · M05.08 · M07.

**Pregunta:** A) Registrar ventas de comercio electrónico en el ERP. B) Construir dashboards de ventas, inventario y rentabilidad de diferentes unidades. ¿Qué responsabilidad asignarías a S/4HANA, CPI, Datasphere y Power BI?

**Respuesta sugerida:**

> En A, CPI integra y media las operaciones, mientras S/4HANA ejecuta las validaciones y registra la venta. En B, Datasphere integra y modela los datos, y Power BI los consume para análisis y visualización. La estrategia de federación o replicación dependerá de vigencia, carga, rendimiento y capacidades de los orígenes.

**Observación:** el participante identificó CPI y Datasphere inicialmente y, al solicitar completar responsabilidades, incorporó el ERP y Power BI. Se reforzó la separación de responsabilidades con asistencia.

### 031 - Evaluación tecnológica y adopción de Datasphere

**Roadmap:** M05.08 · M02.10 · M11.03–04 · M11.11.

**Pregunta:** Una empresa dispone de DW sobre SQL Server, ETL y Power BI; incorpora S/4HANA y la gerencia propone contratar Datasphere. ¿Qué evaluarías antes de recomendarlo?

**Complemento planteado durante el refuerzo:** si el DW actual satisface el negocio y tiene costos controlados, ¿qué responderías ante la propuesta de incorporar Datasphere por pertenecer al ecosistema SAP?

**Respuesta sugerida, distinguiendo escenarios:**

> Si la incorporación todavía está en evaluación, presentaría una comparación de las alternativas, incluyendo costos totales, rendimiento, conectividad, capacidades, limitaciones, mantenibilidad, riesgos y necesidad de nuevas competencias. Validaría aspectos críticos con pruebas de concepto y mediciones.
>
> Si la jefatura ya definió incorporar Datasphere, propondría una arquitectura híbrida y adopción progresiva para preservar la continuidad y adquirir experiencia. Evaluaría una migración posterior del DW de SQL Server con base en beneficios demostrables, evitando asumir ahorros sin comparar costos totales y riesgos.

**Observación y rectificación aprobada:** el participante interpretó la incorporación como una decisión ya tomada por la jefatura. Propuso una arquitectura híbrida, adquirir experiencia y eventualmente migrar el DW con objetivo de reducir costos. En la discusión posterior distinguió explícitamente la responsabilidad del líder técnico: entregar un cuadro comparativo de herramientas, costos, rendimiento y limitaciones para informar a la gerencia. El asistente reconoció la ambigüedad del escenario y retiró la observación de falta de justificación bajo la premisa del participante. La estrategia, gestión de riesgos y análisis comparativo fueron reconocidos como correctos; el posible ahorro permanece sujeto a validación. No se realizó una comparación económica ni prueba de rendimiento real.

### Cierre del bloque 2

- M05.08 revisado; nivel conceptual provisional 2 (con asistencia), aprobado.
- Comprensión demostrada de federación, replicación y sus trade-offs, propósito, semántica y separación de integración transaccional y analítica. Razonamiento asistido sobre adopción híbrida y análisis comparativo.
- Componentes, conectores y aplicación práctica pendientes de validación independiente; sin experiencia práctica ni productiva acreditada.
- Referencias de consulta: [SAP Help Portal](https://help.sap.com/), [SAP Business Accelerator Hub](https://api.sap.com/), [SAP Datasphere](https://help.sap.com/docs/SAP_DATASPHERE) y [OData](https://www.odata.org/documentation/).

## 11. Continuidad de sesión 002

Bloques 1 y 2 cerrados con aprobación del participante. La sesión 002 continúa abierta. No se midió el tiempo efectivo; consultar ROADMAP.md para las estimaciones de actividades pendientes y SKILLS_MATRIX.md para niveles y límites.

**Siguiente punto — Q032 (M05, M07):** ¿Qué conocimientos y experiencia tienes actualmente con Power BI? Distinguir implementación personal, supervisión técnica y conocimiento conceptual. Pregunta planteada, todavía sin respuesta; no se inició el refuerzo del bloque 3.
