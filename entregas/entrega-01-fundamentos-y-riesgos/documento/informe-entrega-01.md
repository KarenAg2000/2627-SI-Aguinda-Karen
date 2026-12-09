# Informe de avance — Entrega 01: Fundamentos y riesgos

## Portada

**Universidad:** Universidad Estatal Amazónica (UEA)

**Asignatura:** Seguridad Informática (`UEA-L-UFPTI-015`)

**Práctica:** Diseño, análisis y evaluación de un esquema integral de seguridad informática

**Entrega:** 01 — Fundamentos y riesgos (secciones 1, 2 y 3)

**Caso de estudio:** Gobierno Autónomo Descentralizado Municipal de El Chaco

**Integrante(s):** [Completar]

**Docente:** [Completar]

**Lugar:** El Chaco, Napo
**Fecha:** [Completar]

## Resumen

Este avance caracteriza, a nivel inicial, al Gobierno Autónomo Descentralizado Municipal de El Chaco (GAD Municipal de El Chaco) como caso de estudio para identificar activos y analizar riesgos de seguridad de la información. Los servicios digitales declarados para el ejercicio son el portal institucional, Gestión documental, Correo institucional, Trámites en línea, Control de asistencia, LOTAIP y Rendición de Cuentas. La ubicación proporcionada es 26 de Mayo y calle Quito, cantón El Chaco, provincia de Napo.

Se propone una clasificación preliminar de confidencialidad, integridad y disponibilidad (CIA) y una matriz cualitativa para orientar la priorización. Como no se obtuvo información técnica ni autorización para verificar los sistemas, la arquitectura, los controles y los escenarios se presentan como hipótesis de análisis, no como hallazgos. No se realizaron pruebas sobre servicios reales. El resultado es una línea base documental que requiere validación institucional.

**Palabras clave:** seguridad de la información, activos, CIA, amenazas, riesgo, GAD municipal.

## 1. Introducción

### 1.1 Fundamentación

Las entidades municipales gestionan información y servicios que apoyan la atención ciudadana y la operación administrativa. La confidencialidad, integridad y disponibilidad de esa información son objetivos complementarios: se debe proteger el acceso a datos, conservar su exactitud y asegurar que estén disponibles cuando se necesiten. Un inventario y una evaluación inicial de riesgos ayudan a decidir qué información se debe validar y qué controles conviene priorizar.

### 1.2 Antecedentes

La Guía de Prácticas #01 de Seguridad Informática de la UEA plantea una práctica integral y progresiva. Esta primera entrega cubre el entorno organizacional y los activos, fundamentos y estándares, y riesgos, amenazas y vulnerabilidades. El caso seleccionado para este ejercicio es el GAD Municipal de El Chaco. Para el análisis se consideran únicamente los servicios y la ubicación indicados por el solicitante, sin consulta externa ni inspección de la institución.

### 1.3 Justificación

Los servicios digitales enumerados procesan información administrativa y de atención pública, por lo que un análisis inicial permite identificar qué activos podrían requerir protección diferenciada. La evaluación preliminar permite formular preguntas y recomendaciones para la siguiente etapa de validación, sin exponer ni intervenir sistemas reales.

## 2. Objetivos

### 2.1 Objetivo general

Desarrollar una línea base documental de activos, principios de seguridad y riesgos para los servicios digitales declarados del GAD Municipal de El Chaco, dentro del alcance de las secciones 1, 2 y 3 de la guía.

### 2.2 Objetivos específicos

1. Describir el contexto del caso y organizar un inventario preliminar con clasificación CIA.
2. Relacionar los objetivos de seguridad con modelos de referencia y controles físicos y lógicos propuestos.
3. Identificar escenarios de amenaza, estimar su prioridad cualitativa y plantear tratamientos sujetos a validación.

## 3. Alcance, método y limitaciones

El alcance comprende los siete servicios digitales proporcionados para el caso, la información que conceptualmente podrían tratar y los activos de soporte que sería necesario confirmar. Se aplicó un análisis documental cualitativo: identificación de activos; estimación inicial de confidencialidad, integridad y disponibilidad; formulación de escenarios de riesgo; y asignación de probabilidad e impacto en una escala de 1 a 3. La puntuación y sus umbrales se detallan en los anexos.

Los servicios se conocen por la descripción del caso, no por una verificación independiente. No se conocen su alojamiento, proveedores, bases de datos, redes, controles, responsables, volumen o categorías reales de datos, ni historial de incidentes. Las dependencias y relaciones dibujadas son conceptuales. Por tanto, las puntuaciones son una priorización inicial para orientar preguntas, no una medición institucional ni evidencia de vulnerabilidades existentes. No se consultó Internet, no se realizaron entrevistas y no se accedió, escaneó ni probó ningún sistema.

## 4. Desarrollo

### 4.1 Sección 1 — Entorno organizacional y activos

#### 4.1.1 Perfil del caso

El caso de estudio es el Gobierno Autónomo Descentralizado Municipal de El Chaco, entidad municipal situada —según la información proporcionada para este ejercicio— en 26 de Mayo y calle Quito, cantón El Chaco, provincia de Napo. El análisis se limita a su función municipal en términos generales y a los activos digitales declarados; no se atribuyen áreas, organigramas, cantidades de personal ni procesos específicos que no hayan sido proporcionados.

Los servicios declarados son:

1. Portal web institucional: `gadmunicipalelchaco.gob.ec`.
2. Gestión documental.
3. Correo institucional.
4. Trámites en línea.
5. Control de asistencia.
6. LOTAIP.
7. Rendición de Cuentas.

Como grupos de usuarios a validar se consideran ciudadanía, personal municipal, responsables de publicación y administración técnica autorizada. Su existencia como perfiles funcionales es una hipótesis de trabajo, no una descripción confirmada de roles institucionales.

#### 4.1.2 Inventario y clasificación CIA

El anexo [`inventario-activos.md`](../evidencias/inventario-activos.md) contiene el inventario inicial. La clasificación indica la necesidad de protección relativa para el análisis y no representa una clasificación oficial del GAD:

- **Portal, LOTAIP y Rendición de Cuentas:** confidencialidad baja para el contenido publicado; integridad alta para evitar alteraciones; disponibilidad media-alta por su función de información pública.
- **Gestión documental, correo y trámites en línea:** confidencialidad e integridad altas como hipótesis por la posible presencia de comunicaciones, expedientes y datos suministrados en trámites; disponibilidad alta para la continuidad del servicio. Los tipos de datos deben confirmarse.
- **Control de asistencia:** confidencialidad e integridad altas como hipótesis por la posible presencia de registros individuales; disponibilidad media-alta para el proceso administrativo.
- **Identidades, credenciales, dispositivos, red, respaldos, personal e instalaciones:** activos de soporte incluidos para que se validen con la institución; su existencia, configuración y alcance no están comprobados.

#### 4.1.3 Diagrama de entorno

El anexo [`diagrama-entorno.mmd`](../evidencias/diagrama-entorno.mmd) muestra una vista lógica conceptual para hacer visibles los servicios y sus posibles dependencias. No describe una topología real. Los enlaces entre usuarios, servicios, infraestructura, administración y respaldo son relaciones a validar; no se conoce si los sistemas comparten infraestructura o si son provistos por terceros.

### 4.2 Sección 2 — Fundamentos, modelos y controles

#### 4.2.1 Principios aplicados

- **Confidencialidad:** limitar el acceso a información no pública a personas y servicios autorizados.
- **Integridad:** evitar o detectar modificaciones no autorizadas o errores en expedientes, trámites, registros y publicaciones.
- **Disponibilidad:** mantener los servicios y la información accesibles cuando se requieran, con recuperación planificada.
- **Autenticación y autorización:** verificar identidades y conceder solo los permisos necesarios.
- **Trazabilidad:** conservar registros protegidos y revisables de acciones relevantes, conforme a políticas y obligaciones aplicables.
- **Continuidad y recuperación:** preparar respaldos comprobables y procedimientos para restablecer servicios prioritarios.

#### 4.2.2 Modelos y estándares de referencia

ISO/IEC 27001 puede servir como referencia para estructurar un sistema de gestión de seguridad de la información basado en riesgos; ISO/IEC 27002 ofrece orientación sobre controles. El NIST Cybersecurity Framework (CSF) 2.0 puede ayudar a organizar resultados de gobierno, identificación, protección, detección, respuesta y recuperación. En este trabajo se usan únicamente como marcos de referencia para ordenar recomendaciones. No se realizó una auditoría, análisis de brechas ni evaluación de cumplimiento, y no se afirma que el GAD esté certificado o cumpla con estos estándares.

#### 4.2.3 Controles propuestos para validar

**Físicos y ambientales**

- Confirmar controles de ingreso a espacios donde se administren equipos, documentos o respaldos.
- Proteger equipos y medios de almacenamiento contra robo, daño, pérdida y acceso no autorizado.
- Revisar medidas de energía, climatización y protección ambiental según el equipamiento existente.
- Establecer custodia y eliminación segura de documentos y medios, conforme a las políticas institucionales.

**Lógicos y administrativos**

- Formalizar responsables de activos, clasificación de información y revisión periódica de accesos.
- Aplicar mínimo privilegio, cuentas individuales y autenticación reforzada para accesos administrativos cuando sea viable.
- Proteger respaldos, separar permisos de administración y probar periódicamente la restauración.
- Mantener actualizaciones y configuraciones seguras bajo un proceso autorizado de gestión de cambios.
- Proteger registros de auditoría y definir quién puede consultarlos y por cuánto tiempo.
- Establecer procedimientos de respuesta a incidentes, continuidad y comunicación.
- Para servicios administrados por terceros, confirmar contratos, responsabilidades, notificación de incidentes, respaldo y recuperación.

Estas son recomendaciones, no controles que se hayan observado. Su viabilidad y aplicación dependen de la arquitectura y las políticas confirmadas por la institución.

### 4.3 Sección 3 — Amenazas, vulnerabilidades y riesgos

Una **amenaza** es una causa potencial de daño; una **vulnerabilidad** es una debilidad que podría ser aprovechada; un **riesgo** combina la posibilidad de que un escenario ocurra con sus consecuencias sobre un activo. No se ha identificado ni probado una vulnerabilidad concreta del GAD. Los escenarios del anexo [`matriz-riesgos.md`](../evidencias/matriz-riesgos.md) relacionan amenazas plausibles con condiciones que se deben verificar, como permisos excesivos, ausencia de recuperación probada o dependencia de un proveedor.

La matriz prioriza inicialmente el acceso no autorizado o exposición de información, la interrupción de servicios, el daño por software malicioso y la alteración de registros. Las puntuaciones son estimaciones cualitativas con incertidumbre alta debido a la falta de evidencia técnica. Se recomiendan primero medidas de gobierno y validación: confirmar propietarios, tipos de datos, arquitectura, autenticación, permisos, registros, respaldos y acuerdos de servicio. No se deben efectuar comprobaciones técnicas sobre activos reales sin autorización expresa.

## 5. Resultados

1. Se delimitó el caso con los siete servicios digitales declarados y la ubicación proporcionada.
2. Se elaboró un inventario conceptual con valores CIA y activos de soporte que necesitan confirmación.
3. Se preparó un diagrama que distingue el contexto funcional del diseño técnico aún desconocido.
4. Se relacionaron los objetivos de seguridad con marcos de referencia y controles propuestos, sin presentar conclusiones de cumplimiento.
5. Se construyó una matriz preliminar de seis escenarios para orientar la validación y el tratamiento.

Los artefactos de respaldo están en [`evidencias/`](../evidencias/README.md). No se generaron capturas, resultados de escaneo ni datos institucionales adicionales porque no se realizaron pruebas ni se consultaron sistemas.

## 6. Conclusiones

El caso cuenta con varios servicios digitales declarados que hacen pertinente analizar la protección de la información, la exactitud de los registros y la continuidad. La clasificación CIA preliminar muestra que los servicios de gestión, correo, trámites y asistencia requieren validar con especial cuidado qué datos tratan y quién puede acceder a ellos, mientras que los servicios de transparencia también requieren proteger la integridad y disponibilidad de lo publicado.

La matriz ofrece un orden inicial de conversación, no una determinación de riesgo real: sin información de arquitectura, controles, incidentes y probabilidad, sus estimaciones mantienen alta incertidumbre. No puede concluirse que el GAD tenga vulnerabilidades, incidentes o incumplimientos. La siguiente acción responsable es solicitar información y autorización formal a los responsables institucionales, confirmar alcance y activos, y revisar controles con evidencia aprobada antes de recalibrar riesgos o ejecutar cualquier prueba.

## 7. Bibliografía

Universidad Estatal Amazónica. (s. f.). *Guía de Prácticas #01: Seguridad Informática* [Material de asignatura, archivo PDF local].

International Organization for Standardization. (2022). *Information security, cybersecurity and privacy protection—Information security management systems—Requirements* (ISO/IEC Standard No. 27001:2022).

International Organization for Standardization. (2022). *Information security, cybersecurity and privacy protection—Information security controls* (ISO/IEC Standard No. 27002:2022).

National Institute of Standards and Technology. (2024). *The NIST Cybersecurity Framework (CSF) 2.0* (NIST CSWP 29).

> Las normas ISO y NIST se citan como marcos propuestos para contextualizar recomendaciones. La consulta de sus textos íntegros no formó parte de esta revisión local; completar datos editoriales o consultar los documentos deberá hacerse por los canales académicos autorizados.

## 8. Anexos

- **Anexo A:** [Inventario y clasificación preliminar de activos](../evidencias/inventario-activos.md).
- **Anexo B:** [Matriz preliminar de riesgos](../evidencias/matriz-riesgos.md).
- **Anexo C:** [Diagrama lógico conceptual](../evidencias/diagrama-entorno.mmd).
- **Anexo D:** [Criterios, supuestos y pendientes de validación](../evidencias/criterios-y-supuestos.md).

