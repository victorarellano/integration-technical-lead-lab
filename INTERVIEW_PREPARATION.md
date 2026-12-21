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

### 1. Preguntas y respuestas mejoradas

#### 001 - Experiencia profesional en integración SAP

**Roadmap:** M00.01 · M04 · M12.08.

**Pregunta:** ¿En qué consistía el proyecto NSAMVP, qué problema buscaba resolver y cuál fue tu responsabilidad técnica?

**Respuesta sugerida:**

> NSAMVP fue un proyecto desarrollado para Nissan Argentina con el objetivo de automatizar la integración de información logística y centralizarla en SAP HANA. Anteriormente, los dealers debían consultar diferentes planillas e interfaces para identificar en qué etapa se encontraba un vehículo y estimar su fecha de llegada.
>
> Mi responsabilidad consistió en interpretar los requerimientos entregados por los stakeholders funcionales, diseñar la solución técnica que automatizara la integración e implementar sus componentes. La información centralizada serviría de base para una aplicación SAP Fiori destinada al seguimiento de las órdenes y a la gestión de reservas de vehículos.

**Evaluación:** contexto funcional y responsabilidad personal explicados. Destacar el problema del negocio antes de enumerar tecnologías.

#### 002 - Diseño de la solución de integración

**Roadmap:** M00.02 · M01 · M04 · M02.10.

**Pregunta:** ¿Cómo diseñaste la arquitectura de integración desde los orígenes hasta SAP HANA y por qué?

**Respuesta sugerida:**

> Una restricción del negocio era adoptar el entorno cloud de SAP. Diseñamos una solución que recibía archivos CSV correspondientes a distintas etapas logísticas. Las plantas depositaban las interfaces en servidores FTP, un proceso batch externo normalizaba esos archivos antes de su consumo por iFlows programados en SAP Cloud Integration.
>
> Los iFlows procesaban los registros e invocaban un servicio OData implementado con SAP CAP. La solución aplicaba las reglas de negocio y persistía la información en SAP HANA. Las etapas logísticas que utilizaban planillas Excel disponían de una vía de ingreso mediante la aplicación destinada a los dealers y un servicio OData.
>
> Con esto se establecía una base centralizada de información logística para el seguimiento de vehículos. La solución separaba la preparación de interfaces, la integración y el procesamiento de negocio.

La configuración de accesos mediante SAP Cloud Connector fue delegada. El alcance original descrito incluía una segunda etapa funcional en Fiori, no se ha confirmado aquí su fecha de puesta en producción ni la responsabilidad personal del participante sobre esa aplicación.

#### 003 - Justificación del preprocesamiento externo

**Roadmap:** M02.10 · M01.05 · M04.05.

**Pregunta:** ¿Por qué incorporar un proceso externo de normalización en lugar de efectuar toda la transformación dentro del iFlow mediante Groovy?

**Respuesta sugerida:**

> Las interfaces CSV de cada etapa logística tenían necesidades de normalización propias. Opté por resolverlas mediante procesos batch independientes porque facilitaba la implementación y permitía reducir la complejidad de los iFlows y la cantidad de código Groovy personalizado. Cada interfaz disponía de su propio proceso de normalización, con un mecanismo centralizado de manejo de errores.
>
> De esta manera, los iFlows recibían archivos preparados para su procesamiento por registro y se enfocaban en la integración. La contrapartida era contar con componentes externos que también debían mantenerse y monitorearse.

**Refuerzo:** minimizar scripts personalizados cuando existen mecanismos estándar adecuados es un criterio de diseño, no una regla absoluta. La normalización externa debe justificarse frente a las capacidades de transformación disponibles en la plataforma.

#### 004 - Experiencia con SAP Cloud Connector

**Roadmap:** M00.01 · M04.08.

**Pregunta:** ¿Instalaste y configuraste personalmente Cloud Connector en Nissan?

**Respuesta sugerida:**

> Incorporamos SAP Cloud Connector en el diseño para habilitar la comunicación entre SAP Integration Suite y el servidor FTP. Delegué la configuración de los accesos a un tercero responsable de la conectividad. Posteriormente trabajé con Cloud Connector en mi laboratorio de SAP Integration Suite, por lo que conozco su propósito y los fundamentos de su configuración, aunque no fui quien configuró directamente esa conectividad en el entorno productivo de Nissan.

**Distinción:** diseño y coordinación profesional confirmados por el relato, configuración productiva directa no realizada. Práctica de laboratorio declarada, validación práctica pendiente en este diagnóstico.

#### 005 - Fundamentos de SAP Cloud Connector

**Roadmap:** M04.08 · M08 · M00.02.

**Pregunta:** ¿Qué problema resuelve Cloud Connector y cómo permite acceder desde la nube a un servidor de una red privada?

**Respuesta sugerida tras el refuerzo:**

> Cloud Connector habilita el acceso controlado desde SAP BTP a sistemas de una red privada. Establece un túnel TLS iniciado desde la red interna hacia la nube y permite definir mapeos de hosts y puertos virtuales hacia sistemas internos autorizados.
>
> Esto evita exponer directamente el servidor interno a Internet y centraliza el control de los accesos. No reemplaza al firewall: deben permitirse las comunicaciones salientes necesarias y mantenerse los controles de red correspondientes.

**Evaluación:** el propósito y la seguridad fueron identificados autónomamente. El mecanismo de establecimiento del túnel y el mapeo virtual se reforzaron durante la revisión.

#### 006 - Aplicación práctica de Cloud Connector

**Roadmap:** M04.08 · M04.07.

**Pregunta:** ¿Cómo configurarías un iFlow para consumir archivos desde un servidor SFTP ubicado en una red privada?

**Respuesta sugerida tras el refuerzo:**

> Primero vincularía Cloud Connector con la subcuenta BTP y configuraría un mapeo TCP del host y puerto virtual al servidor SFTP interno. En Cloud Integration configuraría el adaptador SFTP Sender con proxy On-Premise y el host virtual, junto con el Location ID cuando corresponda.
>
> Configuraría las credenciales o la autenticación por clave SSH, verificaría la clave pública del servidor mediante Known Hosts y definiría el directorio, filtro de archivos y programación de la lectura. Finalmente comprobaría la conectividad y ejecutaría una prueba de extremo a extremo.

**Evaluación:** recordó la subcuenta y el mapeo, requirió ayuda para recordar el adaptador. El participante manifestó haber comprendido el refuerzo. No se ejecutó una nueva configuración: acceso al trial BTP no disponible, al menos hasta fines de enero de 2027.

La sección 3 contiene el procedimiento ilustrativo utilizado en el repaso. SFTP es un protocolo basado en SSH, no debe identificarse automáticamente con el FTP mencionado en la experiencia Nissan.

#### 007 - Enterprise Integration Patterns y manejo de fallos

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

#### 008 - SAP CAP como capa de servicios

**Roadmap:** M02.10 · M04.12 · M05.09.

**Pregunta:** ¿Por qué utilizar SAP CAP entre CPI y SAP HANA en lugar de una escritura directa desde el iFlow?

**Respuesta sugerida:**

> La solución no consistía únicamente en persistir información. Había reglas de negocio definidas en el análisis funcional y era necesario registrar el resultado de la carga de cada interfaz. SAP CAP proporcionaba la capa de servicios que coordinaba ese procesamiento y la persistencia.
>
> De este modo CPI podía concentrarse en el flujo de integración, mientras que CAP coordinaba las operaciones de negocio y los procedimientos almacenados de HANA implementaban parte de las reglas.

**Evaluación:** separación de responsabilidades y trazabilidad justificadas. La respuesta incorpora la aclaración posterior de la pregunta 009 sobre la ubicación de las reglas en HANA.

#### 009 - Autonomía y liderazgo técnico

**Roadmap:** M11.03 · M11.10 · M11.11 · M12.05.

**Pregunta:** ¿Qué autonomía tenías para tomar decisiones y cómo las coordinabas con el equipo y los stakeholders?

**Respuesta sugerida:**

> Tenía autonomía para definir cómo implementar la solución y seleccionar las herramientas. Presentaba las decisiones al equipo y comunicaba a los stakeholders funcionales aquellas que afectaban al negocio.
>
> Por ejemplo, decidimos que CAP coordinara las operaciones e invocara procedimientos almacenados en SAP HANA para una parte de las reglas de negocio. Los stakeholders necesitaban comprender esas reglas y nos habían indicado que conocían SQL en HANA. La decisión aprovechaba ese conocimiento y atendía una necesidad específica del proyecto.

**Evaluación:** evidencia declarada de autonomía, comunicación de decisiones y alineamiento con las capacidades del equipo funcional. No implica que los stakeholders modificaran procedimientos productivos ni que esta estrategia sea recomendable en todos los proyectos.

---

### 2. Arquitectura conceptual de Nissan NSAMVP

#### 2.1. Flujo de integración y consumo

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

#### 2.2. Responsabilidades principales

| Componente | Responsabilidad descrita |
|---|---|
| FTP | Recepción de interfaces logísticas de origen. |
| Batch externo | Preparar y normalizar archivos según la interfaz, con manejo centralizado de errores. |
| Cloud Connector | Habilitar la conectividad entre CPI y la red donde se ubicaba el servidor. |
| CPI | Lectura programada, procesamiento de registros, invocación de servicios y tratamiento de errores. |
| CAP | Exponer servicios OData y coordinar las operaciones de procesamiento. |
| HANA | Persistir información logística y ejecutar procedimientos almacenados con reglas de negocio. |
| Fiori / Dealer Portal | Ingreso y consulta de información para dar soporte al seguimiento de vehículos, según la etapa funcional descrita. |

#### 2.3. Manejo de fallos y recuperación operacional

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

### 3. Refuerzo técnico - Conectividad SFTP on-premise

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

#### 3.1. Configuración de ejemplo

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

#### 3.2. Referencias oficiales para consultar

- [SAP Help - Configure Access Control (TCP)](https://help.sap.com/docs/CP_CONNECTIVITY/cca91383641e40ffbe03bdc78f00f681/befd4374d33a4833be117d7149b6a103.html?locale=en-US).
- [SAP Help - Configure the SFTP Sender Adapter](https://help.sap.com/docs/cloud-integration/sap-cloud-integration/configure-sftp-sender-adapter).
- [SAP Help - Maintaining SSH Known Hosts for SFTP Connectivity](https://help.sap.com/docs/integration-suite/sap-integration-suite/update-known-hosts-file).
- [SAP Help - Cloud Connector](https://help.sap.com/docs/connectivity/sap-btp-connectivity-cf/cloud-connector).

---

### 4. Decisiones arquitectónicas y trade-offs

Las ventajas y riesgos son criterios de análisis para defender las decisiones, no son resultados medidos en Nissan.

| Decisión | Fundamento declarado | Trade-offs que conviene reconocer |
|---|---|---|
| Integración en SAP BTP/CPI | El negocio planteó adoptar el entorno cloud de SAP. | Aprovechamiento del ecosistema frente a dependencia de plataforma y necesidades de operación de la nube. |
| Normalización externa | Facilitar preparación de interfaces y reducir scripts personalizados en iFlows. | Menor complejidad del flujo frente a mayor número de componentes, monitoreo y coordinación operacional. |
| Procesamiento programado | Las interfaces de las etapas logísticas llegaban como archivos. | Automatización de cargas frente a latencia dependiente del calendario, volumen y tiempo de procesamiento. |
| SAP CAP y OData | Necesidad de coordinar reglas y registrar el resultado de las cargas. | Contrato de servicio y separación de responsabilidades frente a latencia, versionamiento y gestión de errores entre capas. |
| Procedimientos almacenados en HANA | Los stakeholders conocían SQL y necesitaban comprender las reglas. | Aprovechamiento del conocimiento existente y procesamiento próximo a los datos frente a acoplamiento a HANA y coordinación de pruebas y versiones. |
| Notificación al operador | Informar errores y mantener identificada la carga pendiente. | Facilita intervención humana, no reemplaza una estrategia de recuperación, idempotencia ni observabilidad integral. |

### 5. Posibles contrapreguntas de entrevista

No es necesario responderlas ahora. Son escenarios de preparación, no afirmaciones sobre la implementación original.

| Pregunta posible | Eje de respuesta |
|---|---|
| ¿Cuándo preferirías transformar dentro de CPI en vez de usar un batch externo? | Transformaciones estándar, simplicidad operativa, mantenibilidad y complejidad de la lógica. |
| ¿Qué harías si una llamada a OData falla después de procesar parte de un archivo? | Determinar límites transaccionales y estados, evaluar idempotencia, reintento, reconciliación o compensación. Distinguir propuesta actual de experiencia pasada. |
| ¿Qué ventaja aporta CAP si existen procedimientos almacenados? | Contrato de servicio, coordinación de operaciones y desacoplamiento de consumidores respecto a acceso directo a la base de datos. |
| ¿Qué harías si los stakeholders requiriesen reglas más fáciles de cambiar? | Evaluar impacto, responsables, pruebas, trazabilidad y alternativas de ubicación de lógica según el contexto. |
| ¿Has configurado Cloud Connector en producción? | No directamente en Nissan: decisión de diseño y coordinación, práctica declarada en laboratorio. |
| ¿Qué resultados obtuvo el proyecto? | Explicar el objetivo de centralización y trazabilidad, evitando métricas o resultados de producción no confirmados. |

### 6. Evaluación preliminar del bloque Nissan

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

#### Puntos para el cierre y la siguiente sesión

- Mantener como fortaleza preliminar la capacidad de justificar decisiones en función de restricciones y necesidades del negocio.
- Priorizar respuestas de alto nivel, con profundidad adaptada a la pregunta del entrevistador.
- Registrar las brechas planteadas sin exigir revisar código histórico de Nissan.
- Desde la pregunta 010, el participante aprobó un diagnóstico transversal, sin reconstruir exhaustivamente cada proyecto.
- Consultar SKILLS_MATRIX.md para la evaluación global y ROADMAP.md para el avance y las prioridades.
- Documento de apoyo anticipado autorizado por el participante, la actualización documental se prepara para su incorporación al repositorio.

---

### 7. Bloque transversal - Preguntas 010–020

Preguntas originales completas y respuestas sugeridas, basadas en las respuestas del participante y los refuerzos realizados durante la sesión. Las respuestas mejoradas no constituyen evidencia adicional de conocimiento autónomo ni de experiencia productiva.

#### 010 - Arquitectura de integración empresarial

**Roadmap:** M01.02–03 · M02.10.

**Pregunta:** Si una empresa necesita integrar múltiples aplicaciones con su ERP, ¿qué criterios utilizarías para decidir entre una integración punto a punto y una plataforma centralizada de integración como SAP Integration Suite?

Evalúa las alternativas desde la perspectiva de un líder técnico.

**Respuesta sugerida:**

> Si la empresa ya dispone de SAP Integration Suite y necesita integrar múltiples aplicaciones con su ERP, evaluaría utilizar esa plataforma porque ofrece mecanismos estandarizados de conectividad, transformación, monitoreo y gestión de errores. Esto puede reducir la necesidad de desarrollar componentes específicos para cada integración.
>
> Sin embargo, no descartaría una integración punto a punto para escenarios simples y acotados. Evaluaría la cantidad de interfaces, su complejidad, los requisitos de seguridad, las necesidades operacionales, la mantenibilidad y el costo de la solución. La decisión debe responder al contexto del negocio, no solamente a la disponibilidad de una herramienta.

**Observación:** el participante priorizó una plataforma consolidada. Se reforzó que desarrollar una integración en el backend no implica necesariamente una mayor tasa de errores, deben compararse las alternativas y sus trade-offs.

#### 011 - Integración síncrona y asíncrona

**Roadmap:** M01.04 · M01.07.

**Pregunta:** ¿En qué circunstancias utilizarías una integración síncrona y en cuáles una asíncrona? Menciona un ejemplo de cada una.

**Respuesta sugerida:**

> Utilizaría integración síncrona cuando necesito obtener una respuesta inmediata del sistema externo para continuar una operación, por ejemplo, consultar la disponibilidad de stock antes de confirmar un pedido.
>
> Utilizaría integración asíncrona cuando no necesito esperar el resultado para continuar el proceso, por ejemplo, enviar un correo al cliente notificando que su orden de compra fue generada. Podría incorporar una cola de mensajes para desacoplar ese procesamiento y mejorar la confiabilidad mediante persistencia, confirmaciones de recepción, reintentos e idempotencia.

**Observación:** respuesta correcta y con ejemplos pertinentes. Una cola no garantiza por sí sola que el destinatario procese el mensaje exitosamente.

#### 012 - Idempotencia

**Roadmap:** M01.07–08 · M04.06.

**Pregunta:** Supongamos que una integración envía una orden de compra a SAP, pero se produce un timeout antes de recibir la respuesta. El sistema de origen desconoce si SAP registró la orden.

¿Cómo diseñarías la integración para permitir un reintento sin correr el riesgo de generar una orden de compra duplicada?

**Complemento:** Si SAP es un sistema externo y no tienes control sobre su base de datos, ¿cómo resolverías el mismo problema?

**Respuesta sugerida:**

> Utilizaría un identificador único de la orden, que se mantenga estable entre los reintentos. Si tuviera control sobre el sistema receptor, podría implementar una restricción de unicidad que impida registrar dos veces la misma orden.
>
> Si no controlo SAP, evaluaría las capacidades de idempotencia de su API. En CPI podría registrar las órdenes procesadas exitosamente y evitar repetirlas. Ante un timeout con resultado desconocido, consultaría SAP utilizando la referencia externa de la orden, si la API permite hacerlo, antes de reintentar la creación. También reutilizaría el Message ID cuando el servicio receptor soporte explícitamente la detección de duplicados mediante ese identificador.

**Observación:** el participante propuso tres alternativas: control de procesados mediante Idempotent Process Call/Data Store, consulta previa GET antes de POST y reutilización de Message ID. El control en CPI no garantiza por sí solo que una llamada que terminó con timeout no haya sido confirmada en SAP. Una consulta previa tampoco evita necesariamente duplicados concurrentes. La garantía depende del contrato del receptor, si no se puede determinar el resultado, corresponde reconciliar o gestionar el caso pendiente en lugar de reintentar ciegamente.

#### 013 - Orquestación y coreografía

**Roadmap:** M01.06 · M09.03–04.

**Pregunta:** ¿Cuál es la diferencia entre **orquestación y coreografía de servicios**, y qué criterios utilizarías para elegir una u otra en una arquitectura de integración empresarial?

**Respuesta sugerida tras el refuerzo:**

> En una orquestación existe un componente que coordina la ejecución de los servicios, determina su secuencia y controla el flujo del proceso. La utilizaría cuando necesito gestionar explícitamente las dependencias, decisiones y excepciones de un proceso empresarial.
>
> En una coreografía no existe un coordinador global del flujo: los servicios reaccionan a eventos y ejecutan sus responsabilidades de manera autónoma. La elegiría cuando esa autonomía y el desacoplamiento aporten valor al sistema. Consideraría la dificultad adicional para comprender el flujo completo y diagnosticar fallos. Ambos enfoques pueden coexistir.

**Validación del aprendizaje:** Considerando esta explicación, ¿por qué crees que la coreografía puede dificultar el diagnóstico de un incidente en producción?

> Como la ejecución del proceso está distribuida entre varios servicios, resulta más difícil reconstruir la secuencia y el estado de una operación. Utilizaría un Correlation ID para relacionar los registros y eventos de una misma operación de negocio, complementándolo con logs estructurados y trazabilidad distribuida.

**Observación:** el participante solicitó explicación inicial de los conceptos, después identificó autónomamente la dificultad de trazabilidad y el mecanismo de correlación. No se evaluó implementación práctica.

#### 014 - Arquitectura de soluciones

**Roadmap:** M02.04–07 · M02.10.

**Pregunta:** ¿En qué circunstancias recomendarías una arquitectura de microservicios en lugar de una arquitectura monolítica y qué desventajas considerarías antes de tomar esa decisión?

**Respuesta sugerida:**

> Consideraría microservicios cuando necesitara separar responsabilidades de negocio que requieran evolucionar, desplegarse y escalarse de forma independiente, y cuando la organización tuviera capacidad para operar ese tipo de arquitectura.
>
> Si esas necesidades no justifican la distribución, preferiría un monolito modular. Un monolito también permite separar responsabilidades y desacoplar operaciones mediante eventos.
>
> Los microservicios introducen complejidad operacional, problemas de latencia y fallos de red, y requieren estrategias de resiliencia, consistencia de datos entre servicios y recuperación o compensación de operaciones. También hacen más complejas la trazabilidad y la depuración.

**Observación:** el participante identificó los principales trade-offs de sistemas distribuidos. La complejidad del negocio por sí sola no obliga a usar microservicios. Conocimiento conceptual demostrado, sin experiencia práctica declarada en microservicios.

#### 015 - Integración de datos: ETL y ELT

**Roadmap:** M05.02.

**Pregunta:** ¿Cuál es la diferencia entre los procesos **ETL y ELT**, y qué criterios utilizarías para decidir cuál implementar?

**Respuesta sugerida:**

> La diferencia principal es dónde y cuándo transformamos los datos. En ETL extraemos la información, la transformamos y luego la cargamos en el destino. En ELT primero la cargamos en el destino y posteriormente ejecutamos allí las transformaciones.
>
> La decisión depende de la sensibilidad y el volumen de los datos, los requerimientos de calidad, y la capacidad de procesamiento del destino. Usaría ETL cuando necesitara validar o anonimizar información antes de almacenarla en el destino. ELT resulta conveniente cuando la plataforma de destino tiene capacidad para transformar los datos y es válido conservar la información original según las políticas aplicables.

**Observación:** respuesta inicial correcta, identificó sensibilidad y capacidad de procesamiento como criterios.

#### 016 - Calidad e integración de datos

**Roadmap:** M05.03 · M05.09.

**Pregunta:** Debes integrar información de clientes provenientes de cinco sistemas empresariales en un repositorio central.

¿Cómo abordarías los problemas de duplicidad, diferencias de formatos e inconsistencias de información entre los sistemas de origen?

**Respuesta sugerida:**

> Definiría un modelo de datos canónico para que los distintos sistemas transformen su información a un formato común. Para resolver la duplicidad, establecería identificadores únicos y reglas de coincidencia exacta o difusa, dependiendo de la calidad de los datos de origen.
>
> Para las inconsistencias, acordaría con los responsables funcionales las reglas de calidad de datos, la fuente autorizada para cada atributo y los criterios para resolver conflictos. Los casos ambiguos se tratarían de forma controlada para evitar unir clientes que no corresponden a la misma entidad.

**Observación:** el participante identificó el modelo canónico y la deduplicación, se complementó la respuesta con reglas de resolución de inconsistencias y fuente autorizada. Estos problemas también se relacionan con Master Data Management (MDM).

#### 017 - Rendimiento de bases de datos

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

#### 018 - Seguridad de integraciones

**Roadmap:** M08.01–04.

**Pregunta:** ¿Cuál es la diferencia entre OAuth 2.0, JWT y mTLS, y cómo podrían complementarse para proteger una integración entre dos sistemas empresariales?

**Respuesta sugerida:**

> mTLS establece un canal cifrado y autentica mutuamente a ambos sistemas mediante certificados digitales. OAuth 2.0 es un framework de autorización que permite obtener y utilizar tokens para acceder a recursos protegidos.
>
> JWT es un formato de token que permite transportar atributos o claims, por ejemplo, un access token de OAuth 2.0 puede expresarse como JWT, aunque no es obligatorio.
>
> En una integración entre dos sistemas utilizaría mTLS para proteger el canal y verificar la identidad de las partes, y OAuth 2.0 para controlar el acceso a los recursos. Si el token fuese un JWT firmado, el sistema receptor debería verificar su firma y los claims aplicables, como emisor, audiencia y vigencia.

**Observación:** respuesta inicial conceptualmente correcta. La validación de una conexión TLS y la validación de los permisos del token cumplen responsabilidades distintas, JWT no es un protocolo de autorización.

#### 019 - Continuidad operacional y gestión de incidentes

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

#### 020 - Liderazgo técnico y gestión de deuda técnica

**Roadmap:** M11.04 · M11.08 · M11.10–11.

**Pregunta:** El área de negocio solicita implementar urgentemente una integración, pero la solución rápida propuesta compromete la mantenibilidad y genera deuda técnica.

¿Cómo abordarías esta situación como líder técnico?

**Respuesta sugerida:**

> Buscaría una solución que permita responder a la urgencia del negocio, sin comprometer la seguridad, la consistencia de los datos ni otros requisitos críticos. Evaluaría el alcance mínimo necesario y comunicaría a los stakeholders las restricciones y los riesgos de la alternativa temporal.
>
> Si es razonable asumir deuda técnica, la acordaría explícitamente, documentaría las mejoras pendientes y su impacto, y establecería responsables, prioridad y plazo para regularizarlas. La deuda técnica debe ser una decisión consciente y gestionada, no una consecuencia que se ignore después de entregar la solución.

**Observación:** el participante priorizó correctamente la necesidad del negocio sin comprometer seguridad ni consistencia. Se reforzó la comunicación de riesgos y el seguimiento explícito de la deuda.

---

### 8. Cierre de sesión 001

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
- **Estado:** sesión 002 cerrada; tres bloques y evaluaciones aprobados por el participante.
- **Alcance de este registro:** Q021–041, incluido el complemento XI de Q023.
- **Evidencia:** respuestas textuales y escenarios hipotéticos de esta sesión. Las respuestas sugeridas incorporan los refuerzos y no representan conocimiento autónomo adicional. No se realizaron laboratorios ni se acreditó experiencia productiva con S/4HANA o Datasphere. Las referencias SAP son puntos de consulta; no se verificaron en línea las particularidades de versiones, ediciones o conectores durante estos bloques.

### 9. Bloque 1 - SAP S/4HANA y mecanismos de integración

#### 021 - Conocimiento previo de SAP S/4HANA

**Roadmap:** M04.02.

**Pregunta:** ¿Qué entiendes por SAP S/4HANA y qué función cumple dentro de una empresa?

**Respuesta sugerida tras el refuerzo:**

> S/4HANA es el ERP de nueva generación de SAP, diseñado para operar sobre SAP HANA. Integra procesos empresariales como finanzas, ventas, compras, inventario y logística. ECC es el ERP de la generación anterior, HANA es la plataforma de base de datos y BTP proporciona capacidades tecnológicas de integración, desarrollo, extensibilidad y datos.

**Observación:** el participante identificó inicialmente S/4HANA como el ERP de SAP. Se reforzaron sus fundamentos y la distinción de productos. La experiencia con BTP, CPI, CAP y HANA no implica experiencia directa con S/4HANA.

#### 022 - Integración de comercio electrónico con SAP

**Roadmap:** M04.02 · M04.09 · M01.03.

**Pregunta:** Una empresa utiliza S/4HANA para inventario y ventas y una aplicación externa de comercio electrónico. Cada compra debe incorporarse al ERP. ¿Qué función cumpliría Integration Suite y por qué utilizarla en lugar de integrar directamente ambas aplicaciones?

**Respuesta sugerida:**

> Utilizaría CPI para mediar la consulta de disponibilidad y el registro del pedido en el ERP, centralizando las interfaces y desacoplando consumidores de detalles de implementación. El ERP ejecutaría las operaciones de negocio y sus validaciones. CPI asumiría la transformación, enrutamiento y coordinación de mensajes. Evaluaría también latencia, costos y dependencia operacional antes de optar por una capa intermedia.

**Observación:** el participante identificó ambas operaciones y, al solicitarse la justificación, explicó centralización, abstracción y separación de responsabilidades. La abstracción reduce el impacto de cambios en el ERP, no garantiza que desaparezca. Una consulta de disponibilidad no garantiza reserva de inventario.

#### 023 - Conocimiento previo de mecanismos de integración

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

##### 023 - Complemento: XI Adapter y ABAP Proxy

**Roadmap:** M04.07 · M04.09.

**Refuerzo:** XI Adapter permite intercambiar mensajes mediante XI 3.0 con sistemas compatibles. Los proxies ABAP se generan desde una interfaz de servicio y pueden emplear runtime XI o de servicios web; no todos los proxies son XI. CPI dispone de adaptadores XI sender y receiver. Distinguir IDoc (documento), BAPI (operación de negocio) y XI (protocolo de mensajería). XI permite comunicación síncrona y asíncrona según configuración. QoS como Best Effort o Exactly Once requiere considerar el flujo extremo a extremo; EOIO no está soportado de forma nativa por el adaptador y requiere modelamiento adicional.

**Pregunta:** Una empresa dispone de SAP ECC y SAP PI/PO con 40 interfaces basadas en proxies ABAP y protocolo XI. La gerencia decide reemplazar PI/PO por CPI. ¿Qué ventaja tendría XI Adapter en lugar de reemplazar todas las interfaces con REST u OData?

**Respuesta sugerida:** Reutilizaría los proxies existentes cuando sean compatibles, evitando rediseño innecesario y reduciendo el impacto sobre ABAP. Revisaría contratos, destinos, conectividad, QoS, tratamiento de errores y pruebas de regresión; una migración no es necesariamente transparente.

**Observación:** el participante identificó la reutilización de proxies después del refuerzo. Evaluación conceptual aprobada; sin validación práctica. Referencias: [XI Adapter](https://help.sap.com/docs/cloud-integration/sap-cloud-integration/xi-adapter), [Setup XI Proxy Runtime](https://help.sap.com/docs/migration-guide-po/migration-guide-for-sap-process-orchestration/setting-up-xi-proxy-runtime), [XI Receiver Adapter](https://help.sap.com/docs/SAP_INTEGRATION_SUITE/51ab953548be4459bfe8539ecaeee98d/configure-xi-receiver-adapter).

#### 024 - Protección de las reglas de negocio

**Roadmap:** M04.09 · M02.02.

**Pregunta:** ¿Qué riesgos introduce escribir directamente sobre las tablas de ventas de SAP HANA desde una aplicación externa, en lugar de utilizar una BAPI o una API de negocio?

**Respuesta sugerida:**

> Rompe la encapsulación de la lógica de negocio y puede eludir la protección de invariantes, validaciones, controles de autorización y auditoría. Puede generar inconsistencias entre módulos y acoplar la aplicación al modelo físico de datos, dificultando actualizaciones y mantenimiento.

**Observación:** el participante reconoció el riesgo de romper reglas y reformuló correctamente con encapsulación e invariantes. Las reglas las aplica la lógica del ERP, no la interfaz por sí sola. Se relacionó con Beridian de manera conceptual.

#### 025 - Selección de mecanismos de integración

**Roadmap:** M04.09 · M01.04–05.

**Pregunta:** A) Consultar desde comercio electrónico disponibilidad de un producto con respuesta inmediata. B) Transferir durante la noche miles de pedidos hacia SAP, sin requerir respuesta funcional inmediata. Suponiendo que existen las interfaces necesarias, ¿qué mecanismos seleccionarías y por qué?

**Respuesta sugerida:**

> Para A usaría una API síncrona REST, eventualmente OData si está disponible. Para B evaluaría IDoc por su naturaleza documental y uso habitual asíncrono, considerando volumen, trazabilidad, recuperación y capacidades del ERP.

**Observación:** el participante seleccionó REST/OData e IDoc correctamente. Se aclaró que OData es un estándar abierto, no está limitado al ecosistema SAP y utiliza convenciones RESTful como $filter, $select, $expand y $metadata; la capacidad concreta depende del servicio. La asincronía no obliga a utilizar IDoc.

#### 026 - Migración de ECC a S/4HANA

**Roadmap:** M04.02 · M04.09 · M02.10 · M11.03–04.

**Pregunta:** Una empresa migra de ECC a S/4HANA y tiene diez aplicaciones externas integradas mediante CPI con RFC, BAPI e IDoc. Como líder técnico, ¿qué revisarías antes de migrar para minimizar el impacto?

**Respuesta sugerida:**

> Inventariaría las interfaces y verificaría compatibilidad, disponibilidad y comportamiento funcional en S/4HANA. Procuraría preservar los contratos con las aplicaciones externas y concentrar ajustes en CPI cuando fuera viable. Compararía rendimiento antes y después, revisaría datos, endpoints, conectividad y credenciales, ejecutaría pruebas de regresión extremo a extremo y planificaría transición, recuperación de mensajes pendientes y reversión según corresponda.

**Observación:** el participante identificó compatibilidad de BAPI, preservación de contratos, desacoplamiento por CPI y rendimiento. Se reforzó que el contrato intacto no garantiza comportamiento inalterado y se complementaron las dimensiones operacionales. No es evidencia de una migración real.

#### Cierre del bloque 1

- M04.02 y M04.09: revisados para la entrevista, sin marcar completado integral.
- Niveles provisionales aprobados: S/4HANA conceptual 1; mecanismos de integración 2 después de refuerzo asistido; razonamiento arquitectónico compatible con 4 en el escenario Q026, con omisiones operacionales.
- Validación productiva y práctica pendientes.

### 10. Bloque 2 - SAP Datasphere

#### 027 - Conocimiento previo de Datasphere

**Roadmap:** M05.08.

**Pregunta:** ¿Qué sabes actualmente de SAP Datasphere?

**Respuesta sugerida tras el refuerzo:**

> Es una solución de gestión, integración y modelamiento de datos en la nube orientada a su consumo analítico, que permite trabajar con fuentes SAP y no SAP mediante capacidades como federación, replicación, transformación y modelamiento semántico.

**Observación:** el participante identificó correctamente la federación y la posibilidad de consolidar vistas de diversos orígenes. Se distinguieron consultas federadas sin copia persistente previa y replicación con almacenamiento local, relacionándolas con FDW de PostgreSQL y ETL tradicional como analogías conceptuales.

#### 028 - Federación frente a replicación

**Roadmap:** M05.08 · M05.02 · M05.07.

**Pregunta:** Un dashboard Power BI debe consolidar ventas de S/4HANA, clientes de PostgreSQL y cinco años de datos históricos; lo consultarán frecuentemente 100 usuarios y requiere una actualización diaria. ¿Utilizarías federación, replicación o ambas? ¿Por qué?

**Respuesta sugerida:**

> Preferiría replicación diaria, porque cumple la frecuencia requerida y desacopla las consultas analíticas de los sistemas operacionales. Programaría la extracción en periodos de menor carga y evaluaría cargas incrementales cuando sea viable. La replicación requiere almacenamiento y deja datos con cierto desfase; la vigencia depende de la ejecución exitosa de las cargas y su duración. El rendimiento y consumo de red deben medirse.

**Observación:** el participante justificó correctamente la decisión por frecuencia, menor impacto esperado sobre producción, red y rendimiento, a cambio de almacenamiento y data staleness. Se precisó que la extracción sí genera carga sobre el origen y que las mejoras no están garantizadas sin medir.

**Refuerzo de componentes:** Connections; Spaces; Data Integration Monitor; Data Builder y Business Builder; Catalog; Remote Tables y Local Tables; Replication Flows, Transformation Flows/Data Flows; vistas gráficas y SQL; Analytic Models. Se explicó su relación con una arquitectura de almacenamiento y transformación de datos. Los componentes se revisaron, pero su funcionamiento no fue validado independientemente ni en un entorno.

#### 029 - Capa semántica

**Roadmap:** M05.08 · M07.04.

**Pregunta:** ¿Qué entiendes por capa semántica de datos y qué beneficios aporta al consumo desde Power BI?

**Respuesta sugerida:**

> Es una capa de abstracción que representa los datos mediante conceptos de negocio, medidas, dimensiones, relaciones y reglas de cálculo compartidas. Facilita el consumo y la consistencia de indicadores sin exponer necesariamente el modelo físico. Un cubo OLAP es un ejemplo, pero no es la única implementación posible.

**Observación:** el participante relacionó correctamente la capa semántica con conceptos de negocio y cubos OLAP. Se precisó que distintos consumidores pueden no conservar la misma semántica según el mecanismo de acceso; no se comprobó la conexión concreta entre Power BI y Datasphere.

#### 030 - Integración transaccional y analítica SAP

**Roadmap:** M04.05 · M04.02 · M05.08 · M07.

**Pregunta:** A) Registrar ventas de comercio electrónico en el ERP. B) Construir dashboards de ventas, inventario y rentabilidad de diferentes unidades. ¿Qué responsabilidad asignarías a S/4HANA, CPI, Datasphere y Power BI?

**Respuesta sugerida:**

> En A, CPI integra y media las operaciones, mientras S/4HANA ejecuta las validaciones y registra la venta. En B, Datasphere integra y modela los datos, y Power BI los consume para análisis y visualización. La estrategia de federación o replicación dependerá de vigencia, carga, rendimiento y capacidades de los orígenes.

**Observación:** el participante identificó CPI y Datasphere inicialmente y, al solicitar completar responsabilidades, incorporó el ERP y Power BI. Se reforzó la separación de responsabilidades con asistencia.

#### 031 - Evaluación tecnológica y adopción de Datasphere

**Roadmap:** M05.08 · M02.10 · M11.03–04 · M11.11.

**Pregunta:** Una empresa dispone de DW sobre SQL Server, ETL y Power BI; incorpora S/4HANA y la gerencia propone contratar Datasphere. ¿Qué evaluarías antes de recomendarlo?

**Complemento planteado durante el refuerzo:** si el DW actual satisface el negocio y tiene costos controlados, ¿qué responderías ante la propuesta de incorporar Datasphere por pertenecer al ecosistema SAP?

**Respuesta sugerida, distinguiendo escenarios:**

> Si la incorporación todavía está en evaluación, presentaría una comparación de las alternativas, incluyendo costos totales, rendimiento, conectividad, capacidades, limitaciones, mantenibilidad, riesgos y necesidad de nuevas competencias. Validaría aspectos críticos con pruebas de concepto y mediciones.
>
> Si la jefatura ya definió incorporar Datasphere, propondría una arquitectura híbrida y adopción progresiva para preservar la continuidad y adquirir experiencia. Evaluaría una migración posterior del DW de SQL Server con base en beneficios demostrables, evitando asumir ahorros sin comparar costos totales y riesgos.

**Observación y rectificación aprobada:** el participante interpretó la incorporación como una decisión ya tomada por la jefatura. Propuso una arquitectura híbrida, adquirir experiencia y eventualmente migrar el DW con objetivo de reducir costos. En la discusión posterior distinguió explícitamente la responsabilidad del líder técnico: entregar un cuadro comparativo de herramientas, costos, rendimiento y limitaciones para informar a la gerencia. El asistente reconoció la ambigüedad del escenario y retiró la observación de falta de justificación bajo la premisa del participante. La estrategia, gestión de riesgos y análisis comparativo fueron reconocidos como correctos; el posible ahorro permanece sujeto a validación. No se realizó una comparación económica ni prueba de rendimiento real.

#### Cierre del bloque 2

- M05.08 revisado; nivel conceptual provisional 2 (con asistencia), aprobado.
- Comprensión demostrada de federación, replicación y sus trade-offs, propósito, semántica y separación de integración transaccional y analítica. Razonamiento asistido sobre adopción híbrida y análisis comparativo.
- Componentes, conectores y aplicación práctica pendientes de validación independiente; sin experiencia práctica ni productiva acreditada.
- Referencias de consulta: [SAP Help Portal](https://help.sap.com/), [SAP Business Accelerator Hub](https://api.sap.com/), [SAP Datasphere](https://help.sap.com/docs/SAP_DATASPHERE) y [OData](https://www.odata.org/documentation/).

### 11. Bloque 3 - Power BI y arquitectura de datos

#### 032 - Diagnóstico previo

**Roadmap:** M05 · M07.

**Pregunta:** ¿Qué conocimientos y experiencia tienes actualmente con Power BI, distinguiendo implementación, supervisión y conocimiento conceptual?

**Respuesta declarada:** no ha implementado Power BI; ha solicitado dashboards para visualizar indicadores. El CV registra coordinación de reportería y experiencia previa en ETL, DW y BI. No atribuir desarrollo especializado Power BI.

**Refuerzo:** Power BI Desktop (desarrollo de modelos y reportes), Power Query (preparación de datos), modelo semántico y DAX (relaciones y cálculos), Power BI Service (publicación, colaboración, seguridad y actualización), Mobile y Report Server. Analogías con SSIS, SSAS y SSRS no implican equivalencia ni reemplazo obligatorio.

#### 033 - Reutilización de arquitectura analítica

**Pregunta:** Ya existe un DW SQL Server alimentado por SSIS. ¿Es necesario reemplazar los ETL por Power Query para incorporar Power BI?

**Respuesta sugerida:** No. Conservaría SSIS y el DW si cumplen los requerimientos. Si existe SSAS compatible, utilizaría conexión en vivo al modelo tabular o multidimensional, aprovechando sus medidas y relaciones; si no, evaluaría Import o DirectQuery. El servicio nube necesita un gateway cuando debe conectarse a SSAS on-premise.

**Observación:** propuso autónomamente reutilizar SSAS y no reemplazar los ETL. Se confirmó que la conexión es posible.

#### 034 - Import frente a DirectQuery

**Pregunta:** DW SQL Server sin SSAS, 200 usuarios, datos actualizados diariamente. ¿Qué modo elegirías y qué información técnica solicitarías?

**Respuesta sugerida:** Compararía volumen del modelo, concurrencia real, dimensionamiento de DW y capacidad de Power BI, rendimiento y tiempos de actualización, restricciones de funcionalidad, costos y seguridad. Import es candidato razonable para actualización diaria y consultas frecuentes, pero DirectQuery también es válido si el volumen o necesidades de acceso lo justifican y el origen soporta las consultas. Validaría con pruebas de carga.

**Observación:** eligió DirectQuery al tratarse de un DW, no OLTP. En complemento identificó capacidad del servidor y usuarios concurrentes. Se reforzó que DW dimensionado no obliga a DirectQuery, ni DW con capacidad insuficiente garantiza que Import sea viable. En Import se consulta la copia cargada; DirectQuery depende de consultas al origen y puede usar cachés. Live Connection consume un modelo semántico externo (por ejemplo, SSAS).

#### 035 - Power Query y DAX

**Pregunta:** El DW ya tiene datos depurados por SSIS. Se necesita calcular dinámicamente crecimiento de ventas respecto al año anterior según sucursal y período. ¿SSIS, Power Query o DAX?

**Respuesta sugerida:** DAX mediante una medida evaluada según el contexto de filtros del modelo semántico. SSIS y Power Query preparan y transforman datos. En Import, las columnas calculadas se materializan al procesar el modelo; las medidas se evalúan al consultar. Ejemplo: Total Ventas = SUM(Ventas[Importe]).

**Observación:** seleccionó DAX correctamente por el carácter dinámico del cálculo. No se evaluó sintaxis avanzada ni implementación.

#### 036 - Modelamiento dimensional y granularidad

**Pregunta:** Diseñar un modelo de ingresos por sucursal, producto, cliente y período. ¿Qué granularidad elegirías?

**Respuesta sugerida:** Esquema estrella con FactIngresos, claves a DimSucursal, DimProducto, DimCliente y DimPeriodo, más medidas de ingresos y eventualmente cantidad. Definir primero qué representa cada fila junto con stakeholders. Evaluar granularidad diaria, mensual o transaccional según detalle, almacenamiento y análisis; una granularidad diaria puede ser adecuada, pero no recupera el detalle transaccional perdido. Frecuencia de carga y granularidad son decisiones independientes: la primera afecta principalmente frescura de datos.

**Observación:** identificó hechos y dimensiones, propuso granularidad diaria con carga diaria y señaló la necesidad de acordar ambas decisiones con negocio; no atribuir implementación de Power BI. Razonamiento de modelamiento demostrado en el escenario.

#### 037 - On-premises Data Gateway

**Pregunta:** ¿Qué función cumple el Gateway entre SQL Server privado y Power BI Service?

**Respuesta sugerida:** Componente instalado en infraestructura accesible al origen que actúa como intermediario de conectividad para servicios Microsoft compatibles; inicia conexiones salientes sin requerir puertos entrantes a la red. No es un túnel genérico. Analogía conceptual con SAP Cloud Connector, no equivalencia técnica.

**Observación:** identificó correctamente el propósito y la analogía con SAP Cloud Connector. Sin configuración práctica.

#### 038 - Continuidad y distribución de reportes

**Pregunta:** ¿Qué sucede si falla el Gateway mientras se utiliza Import o DirectQuery?

**Respuesta sugerida:** En Import se mantiene el reporte con la última carga exitosa, pero falla la actualización. En DirectQuery fallan consultas que necesitan el origen; resultados almacenados en caché pueden seguir visibles. Evaluar disponibilidad del gateway, origen y modo de acceso.

**Observación:** respuesta correcta, con matiz de cachés. El participante propuso distribuir un archivo PBIX actualizado mediante carpeta compartida o repositorio documental y accesos directos de escritorio. Un PBIX no es ejecutable autónomo: requiere Power BI Desktop; en Import contiene datos/modelo/visuales. La copia central puede distribuirse, pero requiere estrategia de actualización, guardado, reemplazo concurrente, permisos y exposición de datos. No se confirmó un mecanismo nativo soportado para automatizar el refresco/guardado local del PBIX sin Service o Report Server. PDF es una exportación estática, no equivalente al PBIX.

#### 039 - Publicación y residencia de datos

**Pregunta:** 200 usuarios necesitan indicadores, pero las políticas impiden almacenar datos corporativos en nube. ¿Qué alternativa recomendarías?

**Respuesta sugerida:** Si la política solo prohíbe replicar el DW y permite procesamiento y almacenamiento de resultados en nube, evaluaría Power BI Service con DirectQuery y Gateway, sujeto a aprobación de seguridad. Si prohíbe almacenar o procesar cualquier dato corporativo en nube, recomendaría Power BI Report Server on-premise, considerando funcionalidad, compatibilidad y licenciamiento.

**Observación:** eligió Service con DirectQuery para evitar copiar íntegramente el origen. Se precisó que resultados pueden procesarse y almacenarse en caché en la nube. La pregunta era ambigua respecto a la política; se diferenciaron ambos escenarios y el participante comprendió Report Server. No confundir ausencia de importación completa con ausencia total de datos en nube.

#### 040 - Row-Level Security (RLS)

**Pregunta:** Un mismo reporte debe mostrar a cada gerente solo ingresos de sus sucursales. ¿Cómo resolverlo? ¿Por qué no basta un filtro visual?

**Respuesta sugerida:** RLS dinámico en el modelo semántico mediante tabla UsuarioSucursal (UsuarioEmail, SucursalKey), relacionada con DimSucursal y FactIngresos. Se crea un rol cuya regla DAX en UsuarioSucursal es [UsuarioEmail] = USERPRINCIPALNAME(). Habilitar propagación del filtro de seguridad hacia DimSucursal en la relación correspondiente (Apply security filter in both directions), y de DimSucursal a FactIngresos; revisar efectos de la bidireccionalidad y probar. Publicar y asignar usuarios al rol de seguridad. En Service RLS no restringe los roles de workspace Admin, Member ni Contributor; aplica a Viewer. Si se usa Live Connection a SSAS, la seguridad se define en SSAS.

**Observación:** solicitó enseñanza y explicación específica de la propagación, relacionándola con un JOIN/EXISTS de SQL. Después del refuerzo identificó que un filtro visual podría modificarse y permitir ver información no autorizada. RLS aplica a las consultas del modelo de los usuarios sujetos al rol, no solo a la visualización. Comprensión conceptual con asistencia, sin implementación ni prueba.

#### 041 - Arquitectura Datasphere y Power BI

**Pregunta:** SAP S/4HANA, SQL Server, Datasphere, Power BI; actualización diaria, 200 usuarios. Diseñar responsabilidades y modos de integración/conexión.

**Respuesta sugerida:** Fuentes S/4HANA y SQL Server; replicación diaria hacia Datasphere en horario de baja demanda, integración y modelamiento/exposición de datos. Power BI Service consume datos expuestos mediante una interfaz compatible, por ejemplo OData o SQL vía ODBC, en modo Import cuando sea viable. Coordinar actualizaciones para que Power BI cargue tras éxito de Datasphere, verificar frescura, almacenamiento duplicado, capacidad y controles de acceso/semántica. No asumir que todos los tipos de objetos o semántica son compatibles con todos los conectores.

**Observación:** eligió correctamente replicación diaria y carga en horarios de bajo movimiento, más Import en Power BI; se complementó con dependencia de cargas, duplicación, seguridad y conectividad. Escenario conceptual, sin validar configuración real.

#### Referencias oficiales de consulta del bloque 3

- [Power BI — fundamentos](https://learn.microsoft.com/en-us/power-bi/fundamentals/power-bi-overview)
- [Modelos semánticos y SSAS](https://learn.microsoft.com/en-us/power-bi/connect-data/service-datasets-understand)
- [DirectQuery](https://learn.microsoft.com/en-us/power-bi/connect-data/desktop-directquery-about)
- [On-premises data gateway](https://learn.microsoft.com/en-us/power-bi/connect-data/service-gateway-onprem)
- [Power BI Report Server](https://learn.microsoft.com/en-us/power-bi/report-server/get-started)
- [RLS](https://learn.microsoft.com/en-us/power-bi/service-admin-rls)
- [Datasphere: exposición de datos para consumo](https://help.sap.com/docs/SAP_DATASPHERE/c8a54ee704e94e15926551293243fd1d/40ec77ec24f244279a81448969a7e769.html)
- [Datasphere: consumo OData](https://help.sap.com/docs/SAP_DATASPHERE/c8a54ee704e94e15926551293243fd1d/add771abf6f54c9d8de4c7e470a0e6f0.html)

#### Cierre del bloque 3

Objetivo conceptual alcanzado y evaluación aprobada. Power BI nivel 2 con asistencia; modelamiento dimensional nivel 4 limitado al escenario; razonamiento arquitectónico nivel 4 limitado a los escenarios. Sin implementación práctica de Power BI declarada ni laboratorios ejecutados. Mantener M07 revisado, sin marcar competencias completadas integralmente.

### 12. Cierre de sesión 002

- 21 preguntas trabajadas (Q021–041), más complemento XI de Q023.
- Cerrados con aprobación: S/4HANA y mecanismos de integración, Datasphere y Power BI/arquitectura de datos.
- Se preservan las rectificaciones de Q031 y la aclaración de Q039, así como los límites de experiencia y validación práctica.
- No se midió el tiempo efectivo. Ver ROADMAP.md para estimación restante y SKILLS_MATRIX.md para niveles provisionales.
- Próximo punto: sesión 003, API Management (M03.06, M04.10), pregunta 042. Después Azure y CI/CD, investigación de Megacentro y simulación según planificación y disponibilidad.

---

## Sesión 003 - Refuerzo de brechas técnicas y simulación de entrevista

- **Fecha:** 20 de diciembre de 2026.
- **Etapa:** 1 - Preparación entrevista Megacentro.
- **Alcance cerrado con aprobación:** API Management (Q042–046), Azure/CI/CD (Q047–058), investigación de Megacentro (Q059–062) y simulación escrita de entrevista (Q063–070, incluido Q068.1).
- **Estado:** sesión 003 cerrada con aprobación del participante. El repaso final y las preguntas al entrevistador son la siguiente actividad.
- **Objetivo:** comprender y explicar tecnologías relevantes para el cargo, resolver escenarios conceptuales, defender experiencia real en automatización y practicar respuestas para la entrevista. No se realizaron laboratorios ni se acreditaron nuevas implementaciones productivas; la simulación fue escrita.
- **Criterio documental solicitado:** cuando se declara desconocimiento o experiencia limitada, conservar explicaciones suficientes para repasar autónomamente: propósito, componentes, funcionamiento, escenarios, relación con tecnologías conocidas, preguntas, respuestas, correcciones, referencias y pendientes. Los refuerzos de las sesiones anteriores permanecen en Q005–006, Q013 y Q021–041.

### 13. Bloque 1 - API Management (M03.06, M04.10)

#### 042 - Diagnóstico y fundamentos

**Pregunta:** ¿Qué entiendes por API Management y qué problema resuelve en una organización con múltiples sistemas y servicios REST?

**Declaración:** conoce someramente el concepto, nunca lo ha utilizado; solicitó partir de los fundamentos.

**Refuerzo conceptual:** API Management reúne capacidades para publicar, proteger, administrar, monitorear y gobernar el consumo y el ciclo de vida de APIs. Ante sistemas SAP y no SAP (por ejemplo, servicios Java o .NET), permite aplicar políticas comunes sin duplicar innecesariamente controles en cada implementación. No reemplaza la lógica de negocio ni elimina la necesidad de controles de seguridad internos.

| Componente lógico | Propósito |
|---|---|
| API Gateway / Data Plane | Recibe solicitudes, aplica políticas de ejecución, dirige el tráfico al servicio backend y genera telemetría. |
| Management Plane / Control Plane | Define y administra APIs, configuraciones, versiones, políticas y permisos. No es el componente que procesa cada solicitud del consumidor. |
| Developer Portal | Descubrimiento, documentación y mecanismos de acceso o suscripción disponibles en la plataforma para consumidores de APIs. |
| Observabilidad / analítica | Recopilación, procesamiento, almacenamiento y consulta de métricas y registros; puede combinar herramientas nativas y externas. |

| Función o política | Finalidad |
|---|---|
| Autenticación y autorización | Validar la identidad y los permisos del consumidor; puede apoyarse en OAuth 2.0, tokens, certificados u otros mecanismos compatibles. |
| Rate Limiting | Limitar frecuencia de peticiones; ayuda a proteger contra ráfagas y saturación. |
| Quota | Limitar volumen acumulado de consumo en un período. |
| Enrutamiento | Derivar una solicitud al backend correspondiente. |
| Transformaciones | Ajustes de encabezados, solicitudes y respuestas cuando sean necesarios. |
| Versionamiento y documentación | Administrar contratos y versiones y facilitar consumo por los clientes. |
| Monitoreo | Observar solicitudes, latencia, errores y consumo. |

La monitorización no se reduce a configurar políticas en el plano de control: el Gateway genera telemetría durante la ejecución; mecanismos de observabilidad recolectan y procesan esa información, y una interfaz administrativa permite consultarla. Según plataforma, puede integrarse con servicios externos para análisis y alertas. Se relacionó con Prometheus y Grafana como analogía de separación entre recopilación y visualización, no como componentes obligatorios.

```mermaid
flowchart TD
    Admin["Administrador"] --> CP["Control Plane: APIs y políticas"]
    CP -. "Configuración" .-> GW
    Dev["Consumidor / proveedor"] --> GW["Data Plane: API Gateway"]
    Portal["Developer Portal: documentación y acceso"] -.-> Dev
    GW --> CPI["iFlow de SAP CPI"]
    CPI --> ERP["SAP S/4HANA"]
    GW --> NET["API REST .NET"]
    GW --> T["Recopilar y almacenar telemetría"]
    T --> Dash["Analítica y dashboards"]
    T -. "Integración opcional" .-> Obs["Observabilidad externa"]
```

Representación lógica, no topología física de un fabricante. SAP Integration Suite ofrece API Management y Cloud Integration (CPI); Microsoft ofrece Azure API Management. Azure Monitor, Application Insights y Log Analytics son ejemplos revisados de herramientas relacionadas con observabilidad; la disponibilidad concreta depende de la configuración y producto.

**API Management frente a CPI:**

| Aspecto | API Management | CPI |
|---|---|---|
| Objetivo principal | Exposición, consumo y gobierno de APIs | Integración y mediación entre sistemas |
| Controles | Políticas transversales de acceso, tráfico y consumo | Seguridad y tratamiento de flujos de integración |
| Transformación | Adecuación de solicitudes y respuestas | Transformación de mensajes, patrones EIP y orquestación |
| Relación | Puede publicar un endpoint HTTP de un iFlow o directamente una API backend compatible | Ejecuta las operaciones de integración que lo requieren |

No son tecnologías excluyentes. El Gateway no necesita enviar todo el tráfico a CPI. Se estudiaron también productos equivalentes en su propósito general, como Apigee, Kong y Amazon API Gateway, sin asumir equivalencia exacta de capacidades.

#### 043 - Distribución de responsabilidades

**Pregunta:** S/4HANA y CPI; cinco proveedores externos requieren consultar stock con control individual de acceso, límites de consumo y monitorización. ¿Cómo incorporar API Management y qué responsabilidades asignar?

**Respuesta del participante (síntesis):** CPI consulta stock al ERP; API Management controla accesos y cuotas por políticas. El control y consumo se consultan mediante el plano administrativo.

**Evaluación:** correcto en la separación de responsabilidades. Se precisó que el plano de control configura, el plano de datos ejecuta y las herramientas de monitorización consultan la telemetría. El participante pidió profundizar en dónde reside la monitorización, aclarada en el refuerzo anterior.

#### 044 - Rate Limiting y Quota

**Pregunta:** Cada proveedor puede realizar 100 solicitudes por minuto y 50.000 por mes. ¿Qué política y finalidad corresponden a cada restricción?

**Respuesta del participante:** Rate Limiting de 100 solicitudes por minuto y Quota de 50.000 al mes, aplicadas a cada proveedor.

**Evaluación:** correcta selección; se complementó el objetivo de proteger frente a ráfagas y controlar consumo acumulado respectivamente. Debe identificarse al proveedor para contabilizar de forma individual, no global. Los números son supuestos del ejercicio, no límites reales de una plataforma.

#### 045 - Acceso directo a un servicio backend

**Pregunta:** Si una API de stock usa CPI y una API de clientes está implementada en .NET, ¿es necesario que esta última pase por CPI?

**Respuesta del participante:** no, salvo que el proceso de integración lo requiera; API Management gestiona centralizadamente el ciclo de vida de las APIs.

**Evaluación:** correcta y autónoma. Siempre que se cumplan conectividad, compatibilidad y seguridad, el Gateway puede invocar directamente la API .NET. Evitar un intermediario innecesario reduce complejidad, latencia potencial y puntos de fallo; aplicar KISS. CPI se justifica cuando aporta integración, transformación u orquestación.

#### 046 - Evitar el bypass del Gateway

**Pregunta:** Un proveedor descubre la URL original del servicio .NET y lo consume directamente. ¿Qué problema genera y cómo evitarlo?

**Respuesta del participante:** se pierden las políticas de seguridad, cuotas, rate limiting y monitorización centralizadas de API Management, aunque el backend podría contar con sus propios controles; no se debe exponer públicamente el backend, sino restringir su acceso para consumo a través del Gateway.

**Evaluación:** correcta y fundamentada. Refuerzo: red privada y restricciones de red/firewall, autenticación entre Gateway y backend mediante mTLS o tokens OAuth 2.0 según capacidades, defensa en profundidad. No asumir que el backend carece de protección ni eliminar autorización de negocio.

#### Referencias de consulta del bloque 1

- [SAP Integration Suite — documentación](https://help.sap.com/docs/integration-suite).
- [Azure API Management — conceptos](https://learn.microsoft.com/es-es/azure/api-management/api-management-key-concepts).
- [Monitorización de Azure API Management](https://learn.microsoft.com/en-us/azure/api-management/api-management-howto-use-azure-monitor).

#### Cierre del bloque 1

Objetivo conceptual alcanzado y cierre aprobado por el participante. Nivel provisional 2 (comprensión y aplicación con asistencia) para API Management; resolución autónoma de los escenarios finales de diseño y seguridad. M03.06 y M04.10 revisados, sin marcar completados. Sin experiencia práctica declarada; configuración, despliegue y pruebas diferidos a etapa 2. Prioridad de refuerzo inmediato baja.

### 14. Bloque 2 - Azure, CI/CD y automatización (M10.05–M10.07)

#### 047 - Conocimiento previo de servicios Azure para integración

**Pregunta:** ¿Qué conocimientos o experiencia tienes con Logic Apps, Service Bus y Azure Functions?

**Declaración:** sin experiencia práctica en estos servicios; solo nociones de Service Bus y Functions. Se solicitó comenzar desde fundamentos.

**Refuerzo introductorio:**

| Servicio | Problema que resuelve | Funcionamiento y relación con tecnologías conocidas |
|---|---|---|
| Logic Apps | Automatizar flujos de trabajo e integrar sistemas | Workflows activados por eventos o programación, con conectores, acciones y condiciones; analogía funcional con iFlows de CPI. |
| Service Bus | Desacoplar productores y consumidores de mensajes | Colas para procesar mensajes y tópicos/suscripciones para distribuirlos; analogía con brokers de mensajería como RabbitMQ. |
| Functions | Ejecutar código personalizado bajo demanda | Funciones activadas por HTTP, mensajes, eventos o programación; ejemplo de extensión de un flujo con lógica específica. |

```mermaid
flowchart TD
    E["E-commerce: genera pedido"] --> Q["Service Bus: cola"]
    Q --> LA["Logic Apps: coordina flujo"]
    LA <-->|"Opcional: lógica personalizada"| F["Azure Functions"]
    LA --> ERP["Interfaz del ERP S/4HANA"]
```

Ejemplo hipotético. Las analogías entre Logic Apps y CPI, Service Bus y Event Mesh/JMS, Functions y scripts de iFlows son funcionales, no equivalencias exactas. No es obligatorio incorporar todos los componentes.

**Ajuste de alcance aprobado:** el participante cuestionó la relevancia de estos servicios: el aviso solo indica como conocimientos adicionales «Experiencia en Azure, CI/CD y automatización de procesos». No exige estos tres productos ni se confirmó su uso en Megacentro. La pregunta de validación originalmente planteada sobre una indisponibilidad del ERP y Service Bus quedó sin respuesta; no se acredita dominio. Se deja M10.07 revisado introductoriamente, pendiente de validación. Se reorientó el bloque hacia CI/CD, automatización y servicios que permiten relacionar la preparación con la experiencia real (App Service, Azure SQL, DevOps, configuración y secretos). La numeración Q048 se dedicó al diagnóstico de CI/CD.

Referencias: [Logic Apps](https://learn.microsoft.com/en-us/azure/logic-apps/logic-apps-overview), [Service Bus](https://learn.microsoft.com/en-us/azure/service-bus-messaging/service-bus-messaging-overview), [Functions](https://learn.microsoft.com/en-us/azure/azure-functions/functions-overview).

#### 048 - CI, Continuous Delivery y Continuous Deployment

**Pregunta:** ¿Qué entiendes por CI/CD y cuáles son las diferencias entre CI, Continuous Delivery y Continuous Deployment? ¿Qué experiencia práctica tienes?

**Respuesta inicial:** relacionó CI con integrar la solución en un repositorio y ejecutar pruebas; Deployment con el paso a producción manual o automático; desconocía Continuous Delivery. La experiencia práctica fue precisada en Q049–050.

**Refuerzo:**

| Práctica | Qué busca | Ejemplo |
|---|---|---|
| Continuous Integration | Integrar cambios frecuentemente y verificarlos automáticamente | Compilar, ejecutar pruebas y generar un artefacto; una revisión/merge puede requerir aprobación humana. |
| Continuous Delivery | Mantener software validado y preparado para liberar a producción | Automatizar construcción, pruebas y preparación/despliegues previos; la decisión de producción puede ser manual. |
| Continuous Deployment | Desplegar en producción automáticamente cada cambio que supera los controles establecidos | Sin aprobación manual por cada despliegue. |

```mermaid
flowchart TD
    C["Código fuente versionado"] --> B["Build + pruebas"]
    B --> A["Artefacto versionado"]
    A --> QA["QA / Staging: despliegue y validación"]
    QA --> G{"Estrategia de liberación"}
    G -->|"Delivery: decisión humana"| AP["Aprobación"]
    AP --> P["Producción"]
    G -->|"Deployment: controles superados"| P
```

Un repositorio por ambiente no es requisito. Se distinguió código fuente de repositorio de artefactos versionados y se introdujo Build Once, Deploy Many. CI/CD no requiere una plataforma comercial: puede automatizarse mediante scripts.

Referencia: [Microsoft Learn — Continuous Delivery](https://learn.microsoft.com/en-us/devops/deliver/what-is-continuous-delivery).

#### 049 - Aprobación humana y estrategia de liberación

**Pregunta:** Una integración de órdenes de compra a S/4HANA exige validación por QA y autorización del responsable antes del despliegue productivo. ¿Delivery o Deployment?

**Respuesta:** Continuous Delivery, dado que no se requiere despliegue automático y debe existir validación por QA.

**Evaluación:** correcta. El factor determinante es el requisito de autorización humana para producción; Continuous Deployment también puede aplicar controles automatizados de QA.

**Experiencia declarada:** mantenimiento y operación de un flujo de CI/CD (Delivery) en Bash en Tecsal; no diseño desde cero.

#### 050 - Experiencia real en Tecsal

**Pregunta:** ¿Cómo funcionaba el flujo Bash mantenido y cuáles eran sus etapas automáticas y manuales?

**Respuesta declarada:** compilación de código, pruebas unitarias y generación de un WAR; despliegue en QA y Staging; después de revisión y aprobación del stakeholder, ejecución manual del proceso de paso a producción.

```mermaid
flowchart LR
    C["Código"] --> B["Compilación"]
    B --> T["Pruebas unitarias"]
    T --> W["WAR"]
    W --> Q["QA"]
    Q --> S["Staging"]
    S --> A["Revisión y aprobación del stakeholder"]
    A --> M["Invocación manual del paso a producción"]
```

Diagrama conceptual del flujo relatado. No se comprobó el código de scripts, los disparadores de integración ni la forma exacta de almacenar/promover artefactos, por lo que no se afirma que siguiera Build Once, Deploy Many.

**Respuesta sugerida para entrevista:**

> Tengo experiencia en la mantención y operación de procesos de CI/CD implementados mediante Bash. En Tecsal, el flujo contemplaba compilación, pruebas unitarias, generación del WAR y despliegue en QA y Staging. Tras validar y aprobar los cambios con el stakeholder, se ejecutaba manualmente el proceso de despliegue en producción.

**Evaluación:** el relato es consistente con un flujo de automatización de CI y Continuous Delivery; no atribuir diseño original, implementación de Azure Pipelines ni métricas de resultados. El concepto de integración frecuente y sus disparadores queda sin verificación.

#### 051 - Build Once, Deploy Many

**Pregunta:** QA valida un WAR. ¿Recompilar para producción o promover el mismo WAR? ¿Qué riesgos aparecen al recompilar?

**Respuesta:** utilizar el mismo WAR siguiendo Build Once, Deploy Many; si el repositorio cambió, podríamos desplegar código distinto.

**Evaluación:** correcta, autónoma en el escenario. Incluso con el mismo commit, cambios en dependencias, herramientas y entorno pueden alterar el resultado. El principio reduce variabilidad al promover el mismo artefacto inmutable; versionar, registrar el commit de origen y verificar integridad (por ejemplo, SHA-256). No implica que el proceso descrito en Q050 implementara formalmente ese principio.

#### 052 - Configuración por ambiente

**Pregunta:** El mismo WAR opera en DEV, QA y PROD, con distintos endpoints, credenciales y niveles de logging. ¿Cómo resolver sin modificarlo o recompilarlo?

**Respuesta:** variables de entorno.

**Evaluación:** correcta, siempre que la aplicación esté preparada para leer la configuración externa. Ejemplos: DB_HOST, DB_NAME, LOG_LEVEL, SAP_ENDPOINT.

| Mecanismo de Azure | Responsabilidad |
|---|---|
| App Service App Settings | Proporcionar configuración de ejecución a la aplicación; puede exponerse como variables de entorno. |
| Azure App Configuration | Administración centralizada de configuración. |
| Azure Key Vault | Gestión de secretos, claves y certificados. |
| Managed Identity | Identidad administrada para autenticar el recurso frente a servicios compatibles con Microsoft Entra ID. |

Referencia: [The Twelve-Factor App — Config](https://12factor.net/config).

#### 053 - Gestión de secretos (Key Vault)

**Pregunta:** Una API .NET en App Service necesita usuario y contraseña de BD. Un desarrollador propone almacenarlos en appsettings.json y versionarlos en Git privado. ¿Qué riesgos y solución propones?

**Respuesta:** no almacenar credenciales de esa manera; usar Azure Key Vault o variables de entorno.

**Evaluación:** propuesta correcta; faltó explicitar exposición a quienes tienen acceso al repositorio, persistencia en el historial, copias locales y artefactos, y dificultad de rotación. Las variables de entorno externalizan configuración, pero no constituyen por sí mismas un almacén de secretos con gobierno, auditoría y versionamiento. Se pueden combinar con Key Vault mediante referencias desde App Service.

```mermaid
flowchart LR
    A["App Service / App Settings"] -->|"Managed Identity + token"| K["Key Vault: secretos"]
    K -->|"Valor del secreto autorizado"| A
    A -->|"Conexión a BD"| D["Azure SQL"]
```

La aplicación también puede acceder a Azure SQL mediante autenticación Entra ID y permisos apropiados, evitando credenciales de usuario y contraseña cuando se cumplen las condiciones.

Referencia: [Key Vault References en App Service](https://learn.microsoft.com/en-us/azure/app-service/app-service-key-vault-references).

#### 054 - Managed Identity y Azure RBAC

**Pregunta inicial:** ¿Qué es Managed Identity y qué problema resuelve al acceder a Key Vault?

**Respuesta inicial:** solicitó comenzar desde fundamentos.

**Refuerzo:** una identidad administrada permite autenticar un recurso Azure ante servicios compatibles con Microsoft Entra ID sin que la aplicación administre un Client Secret. Azure gestiona las credenciales subyacentes. La aplicación o la plataforma obtiene un token y lo presenta a Key Vault; el servicio valida la identidad y la autorización.

| Tipo | Ciclo de vida |
|---|---|
| System-assigned | Vinculada al recurso al que se habilita. |
| User-assigned | Recurso independiente que puede asociarse a distintos recursos compatibles. |

Autenticación identifica al solicitante; autorización determina qué operaciones puede efectuar. Habilitar la identidad no concede automáticamente permisos. Key Vault puede utilizar el modelo Azure RBAC; asignar permisos con mínimo privilegio.

```mermaid
sequenceDiagram
    participant App as App Service
    participant ID as Microsoft Entra ID
    participant KV as Key Vault
    App->>ID: Obtiene token mediante identidad administrada
    ID-->>App: Token de acceso
    App->>KV: Solicitud autenticada
    KV->>KV: Validación de token y autorización
    KV-->>App: Secreto si está autorizado
```

Flujo conceptual simplificado, sin representar los detalles del endpoint de identidad administrada.

**Validación:** dos App Services, facturación y RRHH, necesitan acceder al mismo Key Vault pero solo a sus propios secretos. ¿Cómo garantizar separación?

**Respuesta del participante:** configurar autorización con Azure RBAC.

**Discusión y rectificación:** inicialmente se calificó como incompleta por no explicitar identidades independientes. El participante objetó que asumía que ambas aplicaciones tenían una identidad asignada. El asistente reconoció que el enunciado no precisaba ese supuesto y rectificó a respuesta correcta bajo esa condición. Desplegar un App Service no implica que tenga una Managed Identity habilitada. Con identidades independientes y RBAC como modelo del almacén, asignar a cada identidad únicamente el ámbito y rol que permiten sus secretos; en el escenario de un Key Vault compartido puede usarse el ámbito de secreto cuando corresponda. Como recomendación de diseño revisada, preferir Key Vault por aplicación y ambiente y permisos al nivel del almacén, reservando asignaciones individuales para escenarios específicos. Se mantiene comprensión conceptual con asistencia (nivel 2), sin configuración realizada.

Referencias: [Managed Identities](https://learn.microsoft.com/en-us/entra/identity/managed-identities-azure-resources/overview), [Key Vault y RBAC](https://learn.microsoft.com/en-us/azure/key-vault/general/rbac-guide).

#### 055 - Azure DevOps y Azure Pipelines

**Pregunta:** ¿Qué conoces de Azure DevOps? ¿Qué servicios utilizaste profesionalmente o en laboratorio?

**Declaración:** no lo ha implementado. Lo utilizó como desarrollador en Banco Santander, pero su funcionamiento era transparente; no atribuir diseño ni configuración de pipelines.

**Refuerzo:** plataforma de servicios para gestionar el ciclo de vida del software.

| Servicio | Responsabilidad |
|---|---|
| Azure Boards | Tareas, sprints, historias, bugs. |
| Azure Repos | Repositorios de código (Git y TFVC). |
| Azure Pipelines | Automatización de CI/CD. |
| Azure Test Plans | Pruebas manuales y exploratorias, gestión de pruebas. |
| Azure Artifacts | Paquetes y dependencias (NuGet, Maven, npm). |

**Pipeline Artifacts** permite publicar artefactos generados por un pipeline, como el WAR; no confundir con Azure Artifacts como servicio de gestión de paquetes.

| Concepto de Pipelines | Función |
|---|---|
| Pipeline / YAML | Definición versionable del flujo automatizado. |
| Stage | Etapa lógica (Build, Deploy, etc.). |
| Job | Conjunto de pasos; en jobs basados en agentes se ejecuta en un agente. |
| Step | Tarea o script individual. |
| Agent | Infraestructura de ejecución de jobs compatibles. |
| Trigger | Evento que inicia el pipeline automáticamente. |
| Environment | Representación de un destino de despliegue. |
| Service Connection | Conexión autenticada a un servicio externo. |

Se relacionó con el flujo Bash de Tecsal: código fuente → Build/Test/Package → Pipeline Artifact → QA/Staging → aprobación → producción. Se revisó la posibilidad de definir el pipeline con YAML y ejecutar scripts existentes. Los controles de aprobación de producción se asocian a Approvals and Checks de recursos/ambientes; los detalles concretos no se configuraron.

Referencia: [Conceptos de Azure Pipelines](https://learn.microsoft.com/en-us/azure/devops/pipelines/get-started/key-pipelines-concepts).

#### 056 - Migración de pipelines Bash a Azure DevOps

**Pregunta:** ¿Es necesario reescribir todos los scripts Bash al migrar CI/CD a Azure DevOps? ¿Cómo abordarías la migración?

**Respuesta inicial:** reescribiría todos los scripts, utilizándolos como base o apoyo durante la implementación.

**Alternativa explicada por el asistente:** Azure Pipelines no exige reescritura; puede invocar scripts existentes, por ejemplo:

```yaml
steps:
  - task: Bash@3
    displayName: 'Compilar aplicación'
    inputs:
      targetType: 'filePath'
      filePath: 'scripts/build.sh'
```

Posible estrategia: inventariar dependencias y responsabilidades, reutilizar scripts compatibles, reemplazar gradualmente por tareas nativas cuando aporte valor, validar y retirar el proceso anterior. Ejemplo ilustrativo, no ejecutado.

**Objeción y rectificación:** el participante defendió reimplementar tomando los scripts como referencia, sin intervenirlos ni reutilizarlos, para preservar un mecanismo alternativo de contingencia intacto. El asistente aceptó la justificación y corrigió la evaluación: decisión técnicamente válida en una migración en paralelo; no es una exigencia del producto. Trade-off: mayor esfuerzo y necesidad de verificar equivalencia frente a independencia del proceso previo. La reutilización también es una alternativa viable si el respaldo permanece íntegro y se controlan dependencias. Mantener procedimiento de contingencia, pruebas y criterio de transición; no afirmar que esta migración se realizó.

Referencia: [Azure Pipelines — Bash@3](https://learn.microsoft.com/en-us/azure/devops/pipelines/tasks/reference/bash-v3).

#### 057 - Recuperación ante fallos de despliegue

**Pregunta:** El pipeline despliega en producción, pero minutos después se detecta un error crítico no detectado por QA. ¿Qué mecanismos incorporarías para recuperar el servicio?

**Respuesta del participante:** restaurar la versión anterior. En Tecsal se restauraba el WAR cuando cambios en la BD no afectaban la compatibilidad; si existían cambios incompatibles, la solución era corregir.

**Evaluación:** correcta. Identificó la dependencia entre la versión de la aplicación y el esquema de BD. Rollback restaura una versión anterior compatible; roll forward despliega una corrección. Se distingue lo declarado en Tecsal de las recomendaciones generales. No se confirmó un procedimiento automatizado de reversión ni una restauración efectiva de BD.

**Refuerzo preventivo:** conservar artefactos versionados, automatizar recuperación cuando sea viable, versionar migraciones, ejecutar health checks y smoke tests posteriores al despliegue, procurar migraciones retrocompatibles. En Azure App Service, Deployment Slots y Slot Swap pueden facilitar una reversión de aplicación en servicios/planes compatibles, pero no revierten automáticamente cambios de la BD externa.

#### 058 - Expand and Contract: compatibilidad de base de datos

**Pregunta:** V2 requiere renombrar una columna que V1 utiliza. ¿Cómo mantener la posibilidad de rollback de aplicación sin restaurar la BD?

**Respuesta inicial:** no se le ocurrió una solución; solicitó refuerzo.

**Patrón explicado:** Expand and Contract (o Parallel Change) introduce modificaciones de esquema en fases. Ejemplo hipotético: renombrar nombre a nombre_completo.

| Fase | Operación | Criterio |
|---|---|---|
| Expand | Agregar nombre_completo sin eliminar nombre | V1 continúa operando sobre el esquema expandido. |
| Migrate | Copiar datos existentes y sincronizar escrituras durante la transición; desplegar y validar V2 | V1 y V2 deben leer/escribir datos compatibles. Un trigger correctamente diseñado o estrategia equivalente puede ayudar a sincronizar. |
| Contract | Retirar nombre y sincronización temporal | Solo cuando V2 esté estable, finalice el período de reversión y se verifique que ningún consumidor depende de la columna anterior. |

```mermaid
flowchart LR
    A["Esquema: nombre"] --> B["Expand: nombre + nombre_completo"]
    B --> C["Migrate: backfill y sincronización"]
    C --> D["V2 validada; V1 compatible"]
    D -->|"Rollback si falla"| C
    D -->|"Fin de ventana de rollback"| E["Contract: retirar nombre"]
```

**Validación:** ¿Qué ocurre si se realiza la copia inicial, pero no se sincronizan ambas columnas durante la transición?

**Respuesta:** los datos de la columna original dejarían de estar sincronizados. También advirtió que restaurar una BD desde un respaldo previo puede perder registros ingresados posteriormente.

**Evaluación:** correcta tras el refuerzo. Se aclaró que el patrón busca mantener el esquema retrocompatible para restaurar solo la aplicación, evitando recuperar toda la BD. Por ejemplo, si se capturó un respaldo antes del despliegue y posteriormente se ingresaron 50 registros, restaurar exclusivamente ese respaldo omitiría dichos registros si no se recuperan mediante otro mecanismo. Con ambos esquemas compatibles y datos sincronizados, restaurar solo la aplicación no implica perder esos registros por esa operación. Escenario hipotético, no garantía de ausencia de pérdida.

Riesgos: inconsistencias y concurrencia de escrituras, backfill y carga sobre BD, cambios irreversibles, nuevas semánticas que V1 no pueda interpretar y retirada prematura del esquema antiguo. La sincronización debe verificarse y la reversión requiere pruebas; Expand and Contract facilita el rollback, no lo garantiza por sí solo. Conocimiento inicial no demostrado y comprensión con asistencia después del ejercicio, con análisis crítico sobre integridad de datos.

Referencia: [Martin Fowler — Parallel Change](https://martinfowler.com/bliki/ParallelChange.html).

#### Cierre del bloque 2

- M10.05 (CI/CD): fundamentos revisados, distinción Delivery/Deployment comprendida tras refuerzo; aplicación autónoma de Build Once, Deploy Many en Q051. Experiencia operativa declarada en Tecsal.
- M10.06 (automatización): revisión y escenarios de migración, contingencia, recuperación y compatibilidad; diseño original y ejecución de un pipeline Azure DevOps no acreditados.
- M10.07: introducción a Logic Apps, Service Bus y Functions, sin validación; profundidad reducida por ajuste aprobado del alcance. No se completó la pregunta introductoria original de Service Bus.
- Configuración externa, Key Vault, Managed Identity/RBAC, Azure Pipelines y Expand and Contract: refuerzo conceptual, práctica posterior.
- Rectificaciones Q054 y Q056 preservadas. No asignar nivel integral de Azure ni asumir que el participante implementó productos por haber explicado conceptos.
- Cierre aprobado por el participante; no se realizaron laboratorios.

### 15. Corte parcial de sesión 003

- 17 preguntas numeradas trabajadas (Q042–058); dos bloques cerrados con aprobación.
- API Management: 45 min presupuestados. El asistente reportó 63 min de reloj y el participante aclaró que los 18 min adicionales correspondían a tiempos muertos, no estudio. Es una estimación basada en esa aclaración, no cronometraje independiente. No se midió el tiempo efectivo del bloque Azure/CI/CD.
- El participante solicitó realizar este corte documental antes de continuar para no acumular información. M00 permanece en curso.
- Revisar ROADMAP.md y SKILLS_MATRIX.md para el seguimiento. Próximo punto: investigación de Megacentro (M13.01), Q059 sobre desafíos potenciales de integración desde la perspectiva del negocio. Se presentó una introducción y se planteó la pregunta, pero el participante decidió pausar para documentar; no se evaluó ni aprobó el bloque.
- Las referencias técnicas son las utilizadas durante las explicaciones, para consulta posterior; este corte no acredita verificación práctica ni una nueva comprobación de cada versión, enlace o plan comercial.

### 16. Bloque 3 - Investigación de Megacentro (M13.01)

#### Antecedentes de negocio verificables

Megacentro se dedica al desarrollo y arrendamiento de infraestructura inmobiliaria industrial. Su sitio corporativo informa presencia en Chile, Perú y Estados Unidos, más de 2.000 empresas clientes y más de 1,9 millones de m² de superficie arrendable. Sus soluciones incluyen bodegas logísticas, bodegas flexibles y proyectos a medida (Build to Suit). Su memoria anual 2025 incluye también minibodegas y otros espacios y servicios asociados. Las cifras corresponden a lo comunicado por la empresa, no a mediciones propias.

La memoria anual 2025 informa la venta de la totalidad de las participaciones en Megalogística SpA y Mega Frío Chile SpA durante 2025. No confundir el arrendamiento de infraestructura con la prestación directa de servicios logísticos de esas antiguas filiales.

Fuentes consultadas:
- [Megacentro — sitio corporativo](https://www.megacentro.com/): soluciones, presencia y dimensiones declaradas.
- [Megacentro — Memoria Anual 2025](https://www.megacentro.com/app/uploads/2026/04/Memoria-2025_Megacentro-1.pdf), pp. 9, 177 y 196: modelo de negocio y desinversiones.

**Límite:** el descriptor del cargo menciona SAP y tecnologías de integración/datos, pero no confirma una arquitectura interna específica, versiones, CRM, interfaces, productos desplegados ni incidentes reales. Los escenarios siguientes son hipotéticos.

Posibles ámbitos a explorar (inferencias, no implementaciones confirmadas):

| Área | Necesidad potencial de integración |
|---|---|
| Comercial | Clientes, cotizaciones y contratos de arrendamiento. |
| Finanzas | Facturación, cuentas por cobrar, pagos y conciliación. |
| Operaciones | Ocupación, control de acceso, mantenimiento y administración de recursos. |
| Gerencia | Indicadores y consolidación de información de centros y sociedades. |
| Operaciones internacionales | Consolidación financiera y tratamiento de diferencias entre países. |

#### 059 - Comprensión del negocio

**Pregunta:** considerando los centros inmobiliarios industriales, contratos, clientes y presencia internacional, ¿qué desafíos de integración podría enfrentar la organización?

**Respuesta del participante:** gestión de la relación con clientes y contratos; administración de recursos, ventas, compras, finanzas y operación, considerando la cantidad de clientes declarada.

**Evaluación:** identificó áreas fundamentales desde la perspectiva de negocio. Se complementó con desafíos concretos de integración: consistencia de datos de clientes y contratos, intercambio automatizado, trazabilidad, continuidad y consolidación de indicadores entre centros, sociedades y países.

#### 060 - Integración CRM–ERP y resiliencia

**Escenario inicial:** un contrato formalizado en un CRM debe incorporarse a un ERP SAP S/4HANA para gestionar facturación. Se preguntó cómo diseñar la integración y considerar aspectos funcionales y técnicos.

**Respuesta inicial:** declaró desconocer el funcionamiento específico del CRM y el ERP. Asoció la formalización de contratos con la creación de cuentas contables para registrar movimientos.

**Refuerzo funcional:**

| Sistema | Propósito general |
|---|---|
| CRM (Customer Relationship Management) | Administrar relaciones comerciales, clientes, oportunidades y cotizaciones. La responsabilidad sobre contratos depende de la arquitectura. |
| ERP (Enterprise Resource Planning) | Integrar procesos de negocio y recursos, tales como ventas, compras, inventario, facturación y finanzas. |

Ejemplo hipotético: una bodega arrendada requiere gestionar cliente, condiciones contractuales, periodicidad del cobro, facturación, registro de cuentas por cobrar, pagos y conciliación. En general no se abre una cuenta del libro mayor por cada contrato; el detalle se registra sobre cuentas y documentos según el diseño funcional. Los procesos y el momento del registro deben corroborarse con los especialistas SAP y de negocio.

```mermaid
flowchart LR
    A["CRM: cliente y contrato"] --> B["CPI: transformación e integración"]
    B --> C["ERP: condiciones contractuales"]
    C --> D["Facturación y cuentas por cobrar"]
    D --> E["Pagos y conciliación"]
```

**Pregunta reformulada:** el CRM formaliza un contrato, pero el ERP está temporalmente indisponible. ¿Cómo asegurar su incorporación posterior sin pérdida ni duplicaciones?

**Respuesta:** diseñar un iFlow de CPI con cola de mensajes persistente y patrón de idempotencia mediante Data Store y claves idempotentes.

**Evaluación:** aplicación autónoma de principios de integración. La cola desacopla temporalmente los sistemas y permite procesar/reintentar cuando el ERP se recupera. Debe existir una clave de negocio estable y verificarse la idempotencia en el receptor, pues si el ERP confirma una operación pero se pierde su respuesta, el Data Store de CPI por sí solo no asegura ausencia de duplicados. Diseñar aceptación durable del evento, reintentos, gestión de mensajes fallidos, trazabilidad y reconciliación para el flujo extremo a extremo; estos puntos son complementos técnicos, no garantías derivadas automáticamente de usar una cola. No se ejecutó una implementación.

#### 061 - Levantamiento de información

**Pregunta:** al incorporarte como líder técnico, ¿con quién te reunirías y qué información solicitarías antes de modernizar integraciones SAP?

**Respuesta del participante:**
1. Dueños de negocio comercial, financiero y operacional: dolores diarios, procesos principales y necesidades de integración.
2. Equipo SAP: versión del ERP, interfaces existentes y restricciones.
3. Arquitectura: tecnologías autorizadas y estándares.
4. Desarrollo: mecanismos de integración, dependencias y restricciones.
5. Mesa de soporte: incidentes recurrentes en operación.

**Evaluación:** correcta, estructurada, centrada primero en el negocio. Se complementó con infraestructura y seguridad (redes, disponibilidad, accesos, políticas), y jefatura (presupuesto, plazos, prioridades y objetivos). Entregables sugeridos: inventario de integraciones, diagnóstico AS-IS y propuesta TO-BE, con riesgos y prioridades.

**Nivel provisional:** 4, limitado al razonamiento y diseño del escenario; no certifica dominio integral ni ejecución real en Megacentro.

#### 062 - Priorización de iniciativas

**Escenario:** fallos recurrentes de facturación con SAP; integraciones legadas difíciles de mantener pero estables; nuevas solicitudes comerciales. Equipo de tres desarrolladores y recursos limitados.

**Respuesta del participante:**

| Prioridad propuesta | Fundamento |
|---|---|
| 1. Estabilizar facturación | Afecta el núcleo del negocio y su continuidad. |
| 2. Nuevas integraciones comerciales | Aportan valor y pueden mejorar procesos operacionales. |
| 3. Modernizar integraciones legadas | Mejora mantenibilidad y reduce deuda técnica; actualmente estables. |

**Evaluación:** correcta bajo las condiciones del escenario. Se aclaró que la deuda técnica puede amenazar la continuidad futura aunque no existan incidentes en el presente; evaluar su riesgo, criticidad y costo antes de postergarla. Validar las prioridades con gerencia considerando impacto, urgencia, riesgo, esfuerzo y recursos.

**Nivel provisional:** 4, limitado a la justificación de la priorización.

#### Cierre del bloque 3

- Cierre aprobado (Q059–062). M13.01 finalizado dentro del alcance de investigación previa a la entrevista.
- Comprensión del modelo de negocio, necesidades potenciales, levantamiento y priorización de iniciativas demostrados en contexto de preparación; conocimiento funcional CRM/ERP/SAP por reforzar posteriormente.
- Ninguna suposición de arquitectura o estado operacional de Megacentro constituye un hecho confirmado.

### 17. Bloque 4 - Simulación de entrevista (M12, M13.05–08)

Simulación escrita, una pregunta por vez, con correcciones y, cuando el participante las solicitó, orientación antes de responder. Las respuestas sugeridas son guías de comunicación, no guiones para memorizar. Los tiempos recomendados de respuesta no se midieron. No se evaluó entonación, expresión verbal ni lenguaje corporal.

#### 063 - Presentación profesional

**Pregunta:** cuéntanos brevemente tu trayectoria y cómo se relaciona con el cargo de Líder Técnico de Integraciones.

**Estructura de respuesta:** identidad profesional (aprox. 15 s), trayectoria y liderazgo (20 s), experiencias relevantes (50 s) y motivación (20 s); estimación orientativa de 105 s, ajustar según ritmo real.

**Respuesta del participante:** ingeniero en Computación de la Universidad de La Serena, más de 20 años de desarrollo, integración y modernización; coordinación técnica en salud, RRHH, logística y banca. Destacó Nissan Argentina, portal de pagos Ultramar y Tecsal. Declaró el uso en Ultramar de infraestructura Azure IaaS sobre Linux según estándares de Arquitectura. Explicó que la estandarización de información logística de Nissan apoyaba el pronóstico comercial y el seguimiento de órdenes; detalló objetivo de actualización tecnológica y optimización de costos de Ultramar, y alcance de la plataforma de salud e integraciones en más de 30 clientes.

**Evaluación:** relato centrado en valor de negocio; identidad, experiencia y liderazgo claros. Mejorar síntesis y cierre de motivación; precisar que en Nissan se estandarizó la información logística, no atribuir transformación de todo el proceso productivo. No afirmar ahorros o resultados medidos que no han sido aportados.

**Presentación ajustada solicitada por el participante para este resumen:**

> Soy ingeniero en Computación de la Universidad de La Serena, con más de 20 años de experiencia en desarrollo de software, integración de sistemas y modernización de soluciones tecnológicas. He combinado el trabajo técnico con la coordinación y liderazgo de equipos en sectores como salud, recursos humanos, logística y banca.
>
> Dentro de mis experiencias destacaría un proyecto en Nissan Argentina, donde trabajamos con SAP BTP, Cloud Integration, CAP y HANA para estandarizar y centralizar información logística desde las plantas de producción hasta los mercados sudamericanos. Esto permitió apoyar el pronóstico de tiempos de entrega y el seguimiento de órdenes de vehículos.
>
> También participé y lideré técnicamente la modernización del portal de pagos de Ultramar hacia Microsoft Azure, sobre infraestructura Linux IaaS y siguiendo los estándares de Arquitectura. Migramos la plataforma, la base de datos y la integración bancaria, con el objetivo de actualizar la solución y optimizar los costos operacionales.
>
> Más recientemente lideré técnicamente una plataforma de agendamiento y gestión clínica utilizada por más de 30 clientes, integrada con laboratorios, sistemas radiológicos, ERP y sistemas de reportería, mediante distintos protocolos según las necesidades de cada cliente.
>
> Me interesa este cargo porque combina la integración de sistemas empresariales, la modernización tecnológica y el liderazgo técnico, manteniendo una participación activa en el diseño e implementación de soluciones.

**Anclas para el repaso:** identidad → Nissan (SAP y trazabilidad) → Ultramar (modernización y Azure) → Tecsal (integraciones, clientes y operación) → motivación. Usar lenguaje colaborativo («trabajamos», «logramos», «me tocó liderar») y destacar aportes verificables.

#### 064 - Experiencia y competencias SAP

**Pregunta:** ¿cuál es tu nivel de dominio del ecosistema SAP y cómo abordarías un proyecto S/4HANA?

**Respuesta del participante tras guía:** experiencia de integración y desarrollo de nuevas funcionalidades sobre BTP (CPI, CAP, HANA en Nissan); conocimiento de S/4HANA y mecanismos OData, IDoc, RFC y BAPI; trabajo previo con especialistas para conocer negocio e interfaces y diseñar soluciones seguras, funcionales y escalables.

**Respuesta ajustada:**

> Mi experiencia en SAP está relacionada principalmente con el desarrollo de procesos de integración y nuevas funcionalidades sobre SAP BTP. En Nissan Argentina trabajé con SAP Cloud Integration, CAP y HANA para integrar y centralizar información logística.
>
> Respecto a S/4HANA, conozco conceptualmente sus principales funcionalidades y mecanismos de integración, como OData, IDoc, RFC y BAPI, aunque no tengo experiencia directa implementando integraciones con ese ERP.
>
> Para abordar nuevos proyectos, comenzaría trabajando con los especialistas funcionales y técnicos de SAP para comprender los procesos de negocio y las interfaces disponibles. A partir de ese conocimiento, utilizaría mi experiencia en integración empresarial para diseñar soluciones seguras, mantenibles y escalables que aporten valor al negocio.

**Evaluación:** adecuada tras guía, precisar el alcance conceptual de S/4HANA y la denominación SAP Cloud Integration (CPI). No atribuir experiencia funcional ni implementaciones no realizadas.

#### 065 - Liderazgo y resolución de discrepancias

**Pregunta:** ¿cómo abordarías una propuesta técnica diferente de la tuya por parte de un miembro del equipo?

**Respuesta del participante:** escuchar primero, evaluar alternativas con criterios de costos, performance, escalabilidad, mantenibilidad y complejidad; destacar aspectos positivos y comunicar desventajas constructivamente.

**Respuesta ajustada:**

> Primero escucharía al integrante del equipo para comprender su propuesta y los fundamentos de sus decisiones. Posteriormente, evaluaríamos ambas alternativas utilizando criterios objetivos, como costos, rendimiento, escalabilidad, mantenibilidad y complejidad.
>
> Procuraría destacar los aspectos positivos de su propuesta y conversar constructivamente sobre las posibles desventajas. Si su solución resulta más adecuada, no tendría inconvenientes en adoptarla.
>
> Mi objetivo no es imponer mi criterio por mi posición de líder técnico, sino lograr que el equipo adopte la solución que mejor responda a las necesidades del negocio.

**Evaluación:** escucha activa, criterio técnico y comunicación constructiva. Complemento: evaluar imparcialmente ambas propuestas y aceptar cambiar de opinión; no presuponer superioridad de la alternativa propia.

#### 066 - Plazos no realistas y negociación

**Pregunta:** la gerencia solicita una integración crítica en un plazo técnicamente inviable. ¿Cómo manejarías la situación y protegerías al equipo?

**Respuesta del participante tras guía:** estimar complejidad, riesgos y tiempos con el equipo; comunicar a gerencia estimaciones y riesgos; proponer entregas incrementales, deuda técnica con compromiso de pago; ante urgencia normativa evaluar nuevos recursos; buscar acuerdos sin deteriorar calidad o sobrecargar al equipo.

**Respuesta ajustada:**

> Primero analizaría el requerimiento junto con el equipo para estimar su complejidad, riesgos y tiempos de implementación.
>
> Posteriormente, conversaría con la gerencia para presentar nuestra estimación y explicar los riesgos asociados al plazo solicitado.
>
> Propondría alternativas, como una entrega incremental de las funcionalidades críticas. Si fuera necesario asumir deuda técnica, procuraría que quedara identificada y que existiera un compromiso para abordarla posteriormente.
>
> Ante una urgencia normativa, también evaluaría si incorporar recursos adicionales permitiría reducir efectivamente los plazos.
>
> Mi objetivo sería alcanzar un acuerdo que satisfaga las necesidades del negocio, preserve la calidad de la solución y evite sobrecargar al equipo.

**Evaluación:** adecuada, reconoce urgencias normativas y deuda técnica explícita. Incorporar personal adicional no garantiza reducción de plazos; evaluar onboarding, coordinación y dependencias. Cualquier deuda asumida requiere alcance, riesgos, responsable y compromiso de resolución; no omitir controles indispensables.

#### 067 - Adaptabilidad: SAP Datasphere y Power BI

**Pregunta:** ¿qué experiencia tienes con ambas herramientas y cómo abordarías un proyecto que las requiera?

**Respuesta del participante:** sin experiencia práctica en Datasphere; comprende su propósito de integrar, modelar, catalogar y gobernar datos. Sin desarrollo directo con Power BI; conoce el propósito de dashboards y ha desarrollado cubos OLAP para organismos públicos.

**Respuesta ajustada:**

> No tengo experiencia práctica con SAP Datasphere, pero conozco sus fundamentos y capacidades de integración, modelamiento, catalogación y gobierno de datos.
>
> Respecto a Power BI, conozco sus principales funcionalidades y componentes, aunque no he desarrollado reportes directamente con esta herramienta. Anteriormente he trabajado en proyectos de inteligencia de negocios para organismos públicos, desarrollando procesos ETL, modelos dimensionales, cubos OLAP y reportes mediante SSIS, SSAS y SSRS.
>
> Para abordar un proyecto con estas tecnologías, aprovecharía mis conocimientos previos de arquitectura de datos, complementándolos con documentación oficial, apoyo de especialistas y pruebas de concepto para validar la solución.

**Evaluación:** honesta, conocimiento conceptual y experiencia transferible. Se complementó cómo abordaría el nuevo proyecto; no equiparar herramientas ni inferir dominio práctico. Los detalles del CV se mantienen como experiencia declarada.

#### 068 - Resolución de incidentes críticos

**Pregunta original:** narrar una situación real de producción, con enfoque técnico y de liderazgo. El participante pidió una guía. Se propuso STAR (Situation, Task, Action, Result) y recuperar una experiencia real de Tecsal, Nissan, BancoEstado o Banco de Chile. No se confirmó un incidente específico para narrar en primera persona; el participante prefirió resolver un escenario hipotético.

**Escenario hipotético planteado por el participante:** un cambio posterior causa emisión duplicada de documentos tributarios al enviar órdenes de compra.

**Respuesta inicial:** identificar el problema a partir de antecedentes de negocio/mesa de ayuda; obtener logs; analizar posibilidad de respuesta funcional y trazas; evaluar corrección rápida; si no es viable, hacer rollback; en caso contrario aplicar corrección mediante CI/CD; avisar al usuario para validar.

**Evaluación y refuerzo:** diagnóstico, recuperación y validación identificados correctamente. Incorporar contención temprana del flujo afectado, evaluación de alcance, prioridad y comunicación, reconciliación de operaciones ya ejecutadas y RCA. Los duplicados pueden ser errores de lógica o reintentos sin excepción; el rollback de la aplicación no revierte automáticamente operaciones consumadas.

**Respuesta ajustada para un escenario hipotético:**

> Mi primera prioridad sería contener el incidente y evitar que continúe afectando al negocio. Coordinaría con el equipo el diagnóstico mediante los antecedentes proporcionados por los usuarios, los registros de ejecución y la revisión de los cambios recientes.
>
> Dependiendo de la complejidad y del impacto, evaluaría aplicar una corrección mediante el proceso de CI/CD o realizar un rollback hacia una versión estable.
>
> Posteriormente, coordinaría con el área de negocio la identificación y regularización de las operaciones afectadas, validaría la recuperación del servicio y realizaría un análisis de causa raíz para evitar que el incidente vuelva a ocurrir.

**Importante:** no presentar este escenario como un incidente vivido, ni inventar resultados o métricas. Si el entrevistador pide un caso real, recuperar uno confirmado con STAR; aún pendiente de reconstruir.

##### 068.1 - Recuperación funcional y regularización de duplicados

**Pregunta complementaria:** tras rollback exitoso, se emitieron 20 documentos tributarios duplicados. ¿Cerrarías el incidente?

**Respuesta:** no, debe regularizarse la situación; propuso eliminar las duplicaciones y posteriormente sugirió evaluar notas de crédito.

**Evaluación:** correcta distinción entre recuperación técnica y resolución funcional. Los documentos efectivamente emitidos deben regularizarse con responsables contables y funcionales, conservando la trazabilidad; no asumir que una eliminación directa de la BD basta. En el supuesto particular de facturas electrónicas chilenas aceptadas por el SII, la regularización de anulación se realiza mediante nota de crédito electrónica según las condiciones pertinentes. Otros tipos de DTE o estados de emisión pueden requerir otro procedimiento; verificar con los responsables tributarios.

Fuente de consulta: [SII — ¿Es posible anular DTE ya emitidos?](https://www.sii.cl/preguntas_frecuentes/factura_electronica/001_003_2167.htm) y [SII — Nota de crédito de anulación](https://www.sii.cl/destacados/factura_electronica/guias_ayuda/nota_credito_anular_fe.htm).

#### 069 - Fortalezas y aspectos por mejorar

**Pregunta:** ¿cuáles son tus fortalezas y qué competencias necesitas seguir desarrollando?

**Respuesta declarada:** capacidad de adaptación a equipos, aprendizaje de herramientas, análisis, investigación de causas y búsqueda de soluciones. Desea fortalecer la proactividad al establecer vínculos en equipos nuevos.

**Fortalezas — respuesta ajustada:**

> Considero que mis principales fortalezas son mi capacidad de adaptación a diferentes equipos de trabajo y entornos tecnológicos, mi autonomía para aprender nuevas herramientas y mi capacidad de análisis.
>
> Me gusta comprender los problemas, investigar sus causas y evaluar alternativas antes de tomar una decisión. También considero importante compartir conocimientos con el equipo y aprender de las experiencias de los demás.

**Aspectos por mejorar — respuesta ajustada:**

> Soy una persona algo reservada cuando me incorporo a un equipo nuevo. Inicialmente me tomo un tiempo para conocer a las personas y establecer confianza.
>
> Es un aspecto que quiero seguir desarrollando, procurando ser más proactivo al establecer relaciones, generar espacios de conversación y fortalecer la comunicación interpersonal.

**Evaluación:** formulación aprobada por el participante. Transmite autoconocimiento y voluntad de mejora sin exponer antecedentes personales innecesarios. Ser reservado no equivale a carecer de capacidad de liderazgo; la comunicación interpersonal efectiva permanece como objetivo de desarrollo.

#### 070 - Motivación por el cargo

**Pregunta:** ¿por qué postulaste a Megacentro y por qué este cargo es adecuado para esta etapa de tu trayectoria?

**Respuesta del participante:** combina aplicar conocimientos adquiridos durante su carrera con liderazgo técnico; interés en resolver diversidad de problemas utilizando distintas herramientas, conocimiento de negocio e interacción con equipos multidisciplinarios.

**Respuesta ajustada:**

> Al conocer el cargo, me pareció interesante porque combina la aplicación de los conocimientos técnicos adquiridos durante mi trayectoria con responsabilidades de liderazgo técnico.
>
> Me motiva la diversidad de desafíos que puede presentar una organización como Megacentro, donde es necesario comprender distintos procesos de negocio, evaluar alternativas tecnológicas y trabajar con equipos multidisciplinarios.
>
> Considero que es una oportunidad para aportar desde mi experiencia profesional y, al mismo tiempo, continuar desarrollando mis competencias.

**Evaluación:** motivación coherente con su trayectoria y preferencia por liderazgo técnico con participación activa en diseño e implementación, sin afirmar conocimiento interno de la empresa.

#### Cierre de la simulación

| Dimensión | Evaluación cualitativa de las respuestas escritas |
|---|---|
| Presentación profesional | Muy buena; comunica contexto y valor de negocio. Reforzar síntesis. |
| Razonamiento técnico | Muy bueno en escenarios discutidos; brechas específicas reconocidas. |
| Orientación al negocio | Muy buena; criterios de priorización y continuidad. |
| Liderazgo técnico | Muy bueno en escenarios; colaboración, riesgos, negociación y equipo. |
| Comunicación escrita | Buena; se realizaron ajustes de estructura y terminología. |
| Empatía y colaboración | Buen enfoque expresado en escenarios, no comportamiento observado en entrevista real. |
| Honestidad respecto a brechas | Muy buena; distinguir conocimiento conceptual de experiencia práctica. |

La mayoría de las respuestas de simulación se formularon después de guía o recibieron ajustes; no se trata de una prueba autónoma ni de una evaluación oral. No se anticipa el resultado de la entrevista real.

### 18. Cierre de sesión 003

- **Cerrada con aprobación del participante.** Q042–070: 29 preguntas numeradas, más el complemento Q068.1.
- Bloques completados para la preparación inmediata: API Management, Azure/CI/CD y automatización, investigación de Megacentro y simulación escrita. No se acreditan nuevas implementaciones ni certificación de dominio práctico.
- Conservar ajuste de alcance Q047 y rectificaciones Q054 y Q056, así como el cierre de la investigación y el discurso profesional ajustado pedido expresamente por el participante.
- Mantener distinción entre escenarios hipotéticos y experiencias declaradas. En Q068 sigue pendiente recuperar un incidente real para STAR, si se necesita en entrevista.
- **Siguiente sesión:** repaso final, preparación de preguntas al entrevistador y, si hay disponibilidad, ensayo oral breve (M13.09–10, antes de la entrevista del lunes 21 a las 16:30). El presupuesto restante se mantiene en ROADMAP.md; no fue cronometrado el tiempo efectivo de todos los bloques de esta sesión.

## Sesión 004 - Repaso final y preparación de entrevista

- **Fecha:** 21 de diciembre de 2026.
- **Etapa:** 1 - Preparación entrevista Megacentro.
- **Cargo:** Líder Técnico de Integraciones y Arquitectura de Soluciones.
- **Alcance:** Q071–084 (14 preguntas numeradas), preparación de preguntas al entrevistador y guía de apoyo.
- **Referencia:** M13.09–10; repaso de M01, M03–05, M07, M09–13. El presupuesto acordado de 45 min está en ROADMAP.md; no se registró tiempo efectivo.
- **Criterio:** responder con precisión, claridad, síntesis y honestidad, justificando decisiones; no acreditar dominio práctico ni expresión oral a partir de una sesión escrita.

### 19. Bloque 1 - Repaso técnico

#### 071 - Responsabilidades de Integration Suite, Datasphere y Power BI

**Pregunta:** una empresa integra aplicaciones comerciales con SAP S/4HANA y requiere reportes consolidados con datos del ERP y SQL Server. ¿Qué responsabilidad asignarías a cada plataforma?

**Respuesta del participante:** Integration Suite integra procesos comerciales con el ERP; Datasphere unifica datos de ERP y SQL Server para reportes; Power BI construye dashboards.

**Evaluación:** correcta. Diferenció integración operacional y analítica; comunicación concisa. Reforzar «transaccional» y «capa semántica».

**Respuesta ajustada:**

> Utilizaría SAP Integration Suite para integrar los procesos transaccionales entre las aplicaciones comerciales y SAP S/4HANA. Para fines analíticos, emplearía SAP Datasphere para unificar datos del ERP y SQL Server y construir una capa semántica orientada al negocio. Usaría Power BI para reportes y dashboards que apoyen la toma de decisiones.

#### 072 - Interfaces SAP y patrones empresariales

**Pregunta:** consultar stock en tiempo real y enviar órdenes de venta asíncronas a S/4HANA. ¿Qué mecanismos considerarías y por qué?

**Respuesta del participante:** Request-Reply para obtener disponibilidad inmediata; cola JMS e idempotencia para envío de órdenes.

**Evaluación:** parcialmente correcta: patrones adecuados, pero no indicó interfaz SAP solicitada. Se distinguió patrón, mecanismo de comunicación y garantía de procesamiento.

**Respuesta ajustada:**

> Para consultar stock utilizaría Request-Reply, consumiendo una API OData o una BAPI mediante RFC si está disponible. Para órdenes de venta consideraría una cola JMS en Cloud Integration y una interfaz apropiada para el ERP, por ejemplo IDoc si está soportado. Complementaría con idempotencia, reintentos y tratamiento de errores.

Seleccionar la interfaz según edición de S/4HANA, contrato, requisitos funcionales y disponibilidad; no asumir que cualquier BAPI o IDoc es apropiado o está disponible.

#### 073 - Idempotencia ante resultado incierto (timeout)

**Pregunta:** SAP crea una orden, pero Cloud Integration recibe timeout. ¿Cómo evitar que un reintento duplique la orden?

**Respuesta inicial:** exigir identificador único de transacción, por ejemplo GUID; si la orden se creó correctamente, los reintentos no deberían causar duplicados.

**Evaluación inicial:** se reconoció el enfoque y se solicitó detallar la persistencia y validación. El participante objetó que no había asumido una garantía automática del ERP, sino omitido detalles no pedidos. Aclaró que el receptor debe almacenar el identificador y que la integración podría persistir su estado mediante Data Store.

**Rectificación:** evaluación técnica final correcta; no confundir omisión de detalle con una suposición incorrecta. El participante distinguió la responsabilidad del receptor y la de CPI. No se acredita implementación de este escenario.

**Respuesta ajustada:**

> Cada orden debe incorporar un identificador único y estable durante todos los reintentos. El receptor debe persistirlo y comprobarlo de forma que el registro del identificador y la creación de la orden sean coherentes, incluso ante solicitudes concurrentes. Si ya existe, debe evitar crear nuevamente la orden y, cuando la interfaz lo permita, recuperar el resultado original. En CPI podría mantener el estado de procesamiento con Data Store.

**Refuerzo:** Data Store en CPI por sí solo no elimina la ventana de incertidumbre si el ERP confirmó internamente la transacción y se perdió la respuesta. Confirmar mecanismos de idempotencia admitidos por el receptor y, si procede, reconciliar por referencia antes de reprocesar. No se presupone que S/4HANA garantice automáticamente esta semántica.

#### 074 - API Management frente a Cloud Integration

**Pregunta:** si existe Cloud Integration y se deben exponer APIs a proveedores/terceros, ¿qué valor aporta API Management?

**Respuesta del participante:** centralizar la administración del ciclo de vida de APIs, publicación, autenticación, autorización, monitorización y políticas de consumo (cuotas y límites).

**Evaluación:** correcta y concisa. Terminología: rate limiting, no «rating»; se repasaron Quota y Spike Arrest.

**Respuesta ajustada:**

> API Management centraliza el gobierno, publicación, seguridad, monitorización y control de consumo de APIs mediante políticas. Cloud Integration se ocupa de la transformación, enrutamiento y orquestación de los procesos de integración. Son capacidades complementarias.

#### 075 - Federación, replicación y cargas incrementales

**Pregunta:** ¿cuándo utilizar federación o replicación en Datasphere para consolidar S/4HANA y SQL Server?

**Respuesta inicial:** dependería de la capacidad de procesamiento de la plataforma de reportería; si fuese suficiente, replicaría y transformaría a ese nivel.

**Evaluación inicial:** parcialmente correcta; distinguir capacidad de Datasphere de capacidad de Power BI y considerar frescura, volumen, frecuencia, carga y disponibilidad del origen, almacenamiento y procesamiento. Ambas modalidades permiten transformación; la federación consulta datos en origen, la replicación conserva copias con una actualización definida.

**Segundo intento:** ERP crítico, 200 usuarios de reportes y actualización diaria aceptable. El participante eligió replicación para evitar impacto de consultas de reportería en producción; propuso transferencia Bash en horario de baja demanda, incremental por período o tiempo.

**Evaluación final:** correcta decisión arquitectónica en el segundo escenario. Priorizar mecanismos nativos (Replication Flows) cuando sean apropiados y compatibles. Evaluar delta/CDC para cambios y eliminaciones; el criterio temporal debe ser confiable y contemplar actualizaciones de históricos.

**Respuesta ajustada:**

> Replicaría porque el negocio acepta actualización diaria y quiero minimizar el impacto de las consultas analíticas sobre el ERP. Programaría cargas en horarios de baja demanda, preferentemente con capacidades nativas de Datasphere y mecanismos incrementales cuando las fuentes los soporten. Así desacoplaría la explotación analítica de la operación transaccional.

La replicación también consume recursos del origen; medir su impacto. La configuración concreta, compatibilidad y prueba práctica quedan para etapa 2.

#### 076 - Power BI: Import o DirectQuery

**Pregunta:** para los datos consolidados en Datasphere y actualizados diariamente, ¿qué modo seleccionarías?

**Respuesta del participante:** tras mencionar DirectQuery al inicio, eligió explícitamente Import porque no requiere sincronización permanente y se necesita una fotografía con actualizaciones diarias.

**Evaluación:** correcta elección final y fundamento. Import puede reducir consultas al origen y favorecer el rendimiento; comprobar volumen y capacidad. Coordinar la actualización del modelo con la finalización de la carga.

**Respuesta ajustada:**

> Utilizaría Import dado que el negocio acepta información actualizada diariamente. Esto favorece el rendimiento de los reportes y reduce las consultas a Datasphere; actualizaría el modelo semántico después de finalizar la replicación.

#### 077 - RLS dinámico en Power BI

**Pregunta:** un único modelo debe restringir a cada gerente a su sucursal, y permitir al gerente general visualizar todas. ¿Cómo hacerlo? Complemento: 50 sucursales y movilidad de gerentes, sin crear un rol por sucursal.

**Respuesta:** identificó correctamente la seguridad a nivel de fila y la posibilidad de configurar un criterio. Solicitó explicación del diseño dinámico, reconociendo que no tiene experiencia de implementación.

**Evaluación:** conocimiento conceptual básico demostrado; implementación explicada por el asistente, sin nueva respuesta autónoma ni laboratorio.

**Refuerzo explicado (ejemplo ilustrativo, no implementación realizada):**

- Tabla de autorizaciones con Usuario (UPN) y SucursalId; un usuario puede tener varios registros autorizados. El gerente general puede tener registros para todas las sucursales autorizadas.
- Relacionar Autorizaciones (N) → DimSucursal (1) → FactVentas (N). Configurar y comprobar la propagación del filtro de seguridad desde Autorizaciones hacia DimSucursal y hechos; la relación normal de 1 a N no garantiza por sí sola la propagación inversa.
- Crear un rol con filtro DAX en Autorizaciones: `[Usuario] = USERPRINCIPALNAME()`.
- Asignar consumidores al rol en Power BI Service, verificar sus permisos y probar cada identidad (incluido un usuario sin autorización). RLS no restringe a administradores, miembros y colaboradores del workspace de igual modo que a Viewer. Si la tabla se importa, los cambios de permisos exigen actualización del modelo.
- Validar la configuración y la propagación en laboratorio antes de afirmar dominio práctico.

**Respuesta sugerida:**

> Utilizaría RLS dinámico mediante una tabla de autorizaciones que relacione cada usuario con las sucursales que puede visualizar. Así administraría los permisos centralizadamente sin crear un rol para cada sucursal. Conozco el mecanismo conceptualmente, pero todavía no lo he implementado.

Referencia revisada en el repaso: [Microsoft Learn — Seguridad a nivel de fila](https://learn.microsoft.com/es-es/fabric/security/service-admin-row-level-security).

#### 078 - Mensajería asíncrona en Azure (alcance reducido)

**Pregunta:** ¿qué servicio de Azure utilizarías para desacoplar sistemas mediante mensajería asíncrona?

**Respuesta del participante:** expresó que el tema no era parte del alcance prioritario de la entrevista, que no ha implementado mensajería asíncrona en Azure y que sí ha implementado envío de mensajes entre aplicaciones mediante RabbitMQ. Solicitó una respuesta para el caso de que se pregunte.

**Evaluación:** reconocimiento claro del límite y experiencia transferible declarada, sin reconstruir un caso de RabbitMQ ni acreditar dominio de Azure Service Bus. El servicio fue proporcionado por el asistente, no identificado autónomamente. No profundizar antes de la entrevista.

**Respuesta sugerida:**

> Consideraría Azure Service Bus, que ofrece colas y publicación/suscripción mediante topics y subscriptions. No he implementado mensajería asíncrona en Azure, pero sí integraciones utilizando RabbitMQ. Conozco los fundamentos de desacoplamiento y procesamiento asíncrono; tendría que familiarizarme con la configuración y particularidades de Azure Service Bus.

Referencia del repaso: [Microsoft Learn — Introducción a Azure Service Bus](https://learn.microsoft.com/es-es/azure/service-bus-messaging/service-bus-messaging-overview).

### 20. Bloque 2 - Liderazgo y comunicación profesional

#### 079 - Liderazgo y gobierno de arquitectura

**Pregunta:** una solución propuesta por un desarrollador cumple requerimientos funcionales, pero presenta problemas de mantenibilidad y escalabilidad. ¿Cómo abordarías la discrepancia?

**Respuesta inicial:** explicaría contras, correcciones necesarias y los estándares que el equipo de arquitectura exigiría para aceptar el diseño.

**Evaluación inicial:** distinguir requisitos funcionales de no funcionales; escuchar y buscar una alternativa conjuntamente. El participante aclaró que sí participaría en la solución y que el líder técnico no inventa las normas: debe conocerlas, explicarlas y asegurar su cumplimiento como parte de una cadena de producción con responsabilidades delimitadas.

**Rectificación:** criterio técnico y de liderazgo correcto; la evaluación inicial subvaloró la responsabilidad de gobierno arquitectónico. Escuchar y colaborar no excluye hacer cumplir estándares; si no resultan adecuados, gestionar excepción con los responsables, no ignorarlos.

**Respuesta definitiva:**

> Escucharía los fundamentos de la propuesta y explicaría los riesgos de mantenibilidad y escalabilidad, así como los lineamientos arquitectónicos que debemos cumplir. Como líder técnico, debo asegurar su cumplimiento. Trabajaría en conjunto con el desarrollador para encontrar una alternativa que satisfaga requisitos funcionales y no funcionales, respetando los estándares de la organización.

#### 080 - Negociación de prioridades y deuda técnica

**Pregunta:** negocio solicita adelantar una integración crítica, faltan pruebas y existen riesgos técnicos. ¿Cómo gestionarlo?

**Respuesta:** negociaría el adelanto, explicaría riesgos técnicos y establecería un compromiso de regularización de deuda, bajo supuesto explícito de que los requerimientos funcionales están terminados.

**Evaluación:** correcta con observaciones. Funcionalmente terminada no equivale a lista para producción. Identificar pruebas pendientes y distinguir mejoras diferibles de riesgos no aceptables de seguridad, integridad o continuidad. No comprometer controles obligatorios.

**Respuesta ajustada:**

> Evaluaría con el equipo factibilidad, riesgos y pruebas pendientes. Negociaría con el negocio una alternativa que responda a sus necesidades sin comprometer seguridad, datos ni continuidad operacional. Si es viable diferir mejoras, formalizaría la deuda con responsables y plazos.

#### 081 - Gestión de incidentes productivos

**Pregunta:** integración crítica falla después de un despliegue; negocio afectado, causa desconocida. ¿Cómo organizar respuesta y comunicación?

**Respuesta:** informar a negocio; reunión técnica para buscar reparación que preserve continuidad; investigación de logs y trazas en paralelo; evaluar rollback si no hay solución, o gestionar CI/CD para una corrección; posteriormente análisis de causa raíz.

**Evaluación:** correcta, secuencia ordenada y criterio de liderazgo. Reforzar comunicación continua, contención y evaluación temprana del rollback según criticidad, validación de corrección, reconciliación de operaciones afectadas y RCA.

**Respuesta ajustada:**

> Informaría a las áreas afectadas y coordinaría al equipo para dimensionar impacto. Priorizaría recuperar la continuidad mientras investigamos trazas y cambios recientes. Dependiendo de gravedad y diagnóstico, evaluaría pronto rollback o una corrección validada mediante CI/CD. Mantendría informado al negocio, comprobaría consistencia y regularizaría transacciones afectadas. Finalmente realizaría RCA y acordaría acciones preventivas.

Escenario hipotético, no caso real STAR; no inventar resultados ni incidentes.

#### 082 - Presentación profesional

**Pregunta:** cuéntame tu trayectoria y experiencia en integraciones en aproximadamente dos minutos.

**Respuesta del participante:** más de 20 años en desarrollo, integración y modernización, tanto en roles de desarrollo como de liderazgo; sectores salud, RRHH, banca y logística. Nissan Argentina: repositorio centralizado y trazabilidad de vehículos desde compra hasta recepción en concesionario con Integration Suite, CAP y HANA. Ultramar: modernización portal de pagos, migración a IaaS, desacoplamiento de presentación y lógica, Oracle a SQL Server y eliminación de InterSystems Ensemble en favor de API; declaró reducción de costos y mencionó Clean Architecture, SOLID y POO. Tecsal: coordinación de mantenimiento evolutivo SIS/RIS para más de 30 clientes e integraciones clínicas y administrativas. Motivación por integración, arquitectura desacoplada, ecosistema SAP y liderazgo.

**Evaluación:** muy buen contenido; pertinencia de los tres ejemplos y motivación. Reforzar capacidad de síntesis. No se midió duración oral. La denominación de título del CV.md es Ingeniero en Computación; en la respuesta escrita utilizó «ingeniero en Informática». Usar la denominación oficial confirmada y no afirmar Clean Architecture en Ultramar sin confirmar su aplicación efectiva. La reducción de costos es declarada, sin métricas verificadas.

**Presentación de repaso sugerida (conservar Q063 como antecedente):**

> Soy ingeniero en Computación de la Universidad de La Serena, con más de 20 años de trayectoria en desarrollo de sistemas, integración empresarial y modernización de aplicaciones, desempeñándome tanto en roles de desarrollo como de liderazgo técnico. He trabajado en salud, banca, recursos humanos y logística.
>
> Destacaría tres proyectos. En Nissan Argentina participé en una solución de integración de información logística con SAP Integration Suite, SAP CAP y SAP HANA, para centralizar información y apoyar la trazabilidad de vehículos hasta su recepción en concesionarios.
>
> En Ultramar lideré técnicamente la modernización del portal de pagos, migrando a infraestructura cloud IaaS, desacoplando lógica de negocio y presentación, y reemplazando tecnologías para optimizar costos operacionales.
>
> En mi último trabajo coordiné al equipo encargado del mantenimiento evolutivo de un SIS/RIS para más de 30 clientes, liderando integraciones clínicas y administrativas.
>
> Me motiva este cargo porque combina integración de sistemas, modernización de soluciones y liderazgo técnico, y me permite continuar desarrollándome en el ecosistema SAP.

**Anclas:** trayectoria → Nissan → Ultramar → Tecsal → motivación. Hablar con naturalidad, escuchar y permitir preguntas; no memorizar un discurso ni agregar resultados no acreditados.

#### 083 - Experiencia y brechas SAP / datos

**Pregunta:** ¿qué nivel de experiencia tienes con S/4HANA, Integration Suite, Datasphere y Power BI?

**Respuesta:** el participante solicitó ayuda por disponibilidad de tiempo; se preparó una formulación asistida basada en Q064 y Q067. No fue reevaluada autónomamente.

> Mi experiencia práctica en SAP se concentra principalmente en SAP BTP, Integration Suite, CAP y HANA, tecnologías con las que trabajé en Nissan Argentina. Respecto de S/4HANA, conozco conceptualmente mecanismos de integración como BAPI, IDoc y OData, aunque no tengo experiencia directa implementando integraciones con ese ERP. En Datasphere y Power BI tengo conocimiento conceptual, no experiencia de implementación especializada. Sí cuento con experiencia en ETL, integración de datos, modelamiento dimensional e inteligencia de negocios. Aprovecharía esa base, documentación, especialistas y pruebas de concepto para adquirir progresivamente experiencia en las herramientas.

Distinguir experiencia real, laboratorio y conocimiento conceptual; no presentarse como especialista funcional SAP ni como desarrollador Power BI.

#### 084 - Fortalezas y aspecto por mejorar

**Actividad:** se recuperó la respuesta preparada en Q069, no una nueva respuesta evaluada autónomamente.

> Mi principal fortaleza es mi capacidad de adaptación a nuevos equipos y tecnologías. Soy analítico: me gusta investigar problemas, comprender sus causas y buscar soluciones. Como aspecto a mejorar, estoy trabajando en una comunicación más proactiva al incorporarme a nuevos equipos, para facilitar la confianza y la colaboración.

### 21. Bloque 3 - Preguntas al entrevistador (M13.09)

Preguntas preparadas; formular las pertinentes según lo que ya haya explicado el entrevistador:

1. ¿Cuáles son los principales desafíos técnicos que esperan que resuelva la persona que asuma este cargo?
2. ¿Cómo está conformado actualmente el equipo de integraciones y cómo se relaciona con las áreas de arquitectura y negocio?
3. ¿Qué tecnologías tienen actualmente implementadas y cuáles forman parte de su planificación futura?
4. **¿Qué esperan de la persona que asuma este cargo durante los primeros tres a seis meses?**

La última formulación fue propuesta por el participante y adoptada como pregunta de cierre. No suponer respuestas, aplicaciones productivas ni procesos internos.

### 22. Guía de apoyo para la entrevista online

Usar una sola hoja o ventana cercana a la cámara, con anclas y espacio de notas, no respuestas para leer.

- **Presentación:** Universidad de La Serena; más de 20 años; Nissan (BTP/CPI/CAP/HANA y trazabilidad), Ultramar (modernización, desacoplamiento, costos), Tecsal (SIS/RIS, más de 30 clientes, liderazgo); motivación integración + diseño + liderazgo.
- **Técnico:** Integration Suite (orquestación, transformación, enrutamiento); API Management (gobierno, seguridad, cuotas, monitorización); S/4HANA (BAPI, IDoc, OData); EIP (Request-Reply, JMS, idempotencia); Datasphere (federación, replicación, semántica); Power BI (Import, DirectQuery, RLS); seguridad (OAuth 2.0, JWT, mTLS); incidentes (comunicación, mitigación, rollback, reconciliación, RCA); CI/CD (pruebas, aprobación, despliegue).
- **Liderazgo:** escucha, estándares de arquitectura, colaboración, negociación, evaluación de riesgos, deuda técnica y continuidad.
- **Fortalezas/brechas:** adaptabilidad, análisis, aprendizaje; comunicación proactiva; separar experiencia productiva, laboratorio y conocimiento conceptual.
- **Preguntas:** usar la selección de §21.
- **Notas:** desafíos, equipo, tecnologías, expectativas, próximas etapas. Pedir un momento para anotar si conviene.
- **Preparación del espacio:** videollamada y anclas cerca de la cámara; CV y descriptor en pantalla secundaria si resulta cómodo; cerrar notificaciones y ventanas innecesarias. Mantener contacto visual y respuestas naturales.

### 23. Cierre de sesión 004

**Cerrada con aprobación del participante.** Objetivo de preparación inmediata alcanzado. Q071–084 trabajadas (14 preguntas numeradas); acumulado Q001–084, además de complementos previos. Mantener las rectificaciones de Q073, Q079, el segundo intento Q075 y la experiencia RabbitMQ declarada en Q078. Q077 y Q078 fueron asistidas; Q083 y Q084 se prepararon con ayuda debido al tiempo. No se realizaron laboratorios, ni se evaluaron voz, comunicación no verbal, tiempo real de respuesta ni desempeño ante entrevistador.

| Dimensión | Evaluación cualitativa de la sesión |
|---|---|
| Razonamiento técnico | Bueno; separación de responsabilidades, patrones, idempotencia y justificación de decisiones. |
| Liderazgo y gobierno | Bueno; estándares, colaboración, negociación e incidentes. |
| Conocimiento SAP y BI | Heterogéneo; conceptos y escenarios repasados, práctica específica pendiente. |
| Comunicación escrita | Buena; reforzar síntesis y precisión; guías asistidas no acreditan desempeño autónomo. |
| Transparencia profesional | Buena; distingue límites y experiencia transferible. |
| Comunicación verbal y práctica | No evaluadas. |

Proponer consolidación posterior de S/4HANA, iFlows/adaptadores, Datasphere, Power BI (DAX/RLS), API Management, Azure/CI/CD y comunicación. No alterar los niveles globales de dominio sin evidencia adicional.

**Siguiente actividad:** entrevista Megacentro (21 de diciembre a las 16:30, pendiente al corte). Sesión 005: retrospectiva de preguntas reales, dificultades, percepción, aprendizaje y planificación consensuada de etapa 2, con independencia del resultado. El caso real STAR y el ensayo oral evaluado siguen pendientes; M00 continúa abierto. No anticipar el resultado de la selección.
