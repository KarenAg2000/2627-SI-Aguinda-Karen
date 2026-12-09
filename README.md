# Guía de Prácticas #01 — Seguridad Informática

**Asignatura:** Seguridad Informática (`UEA-L-UFPTI-015`)

**Práctica:** Diseño, análisis y evaluación de un esquema integral de seguridad informática para sistemas web, bases de datos y redes LAN e inalámbricas en un entorno organizacional controlado.

**Duración indicada:** 32 horas

## Propósito y alcance

La práctica integra los contenidos de seguridad informática, seguridad web, bases de datos, redes LAN e inalámbricas. El trabajo consiste en caracterizar una organización, identificar sus activos, amenazas y riesgos, proponer y justificar controles y documentar el análisis con matrices, diagramas y evidencias. La guía se desarrolla progresivamente durante las semanas 1 a 15; el informe y el video se presentan al finalizar la semana 16.

El trabajo puede realizarse individualmente o en grupos de hasta tres personas. El caso de estudio de la Entrega 01 es el **Gobierno Autónomo Descentralizado Municipal de El Chaco**. El análisis se limita a la información proporcionada y no incluye pruebas sobre sistemas reales.

## Reglas académicas, éticas y de seguridad

- Trabajar únicamente en escenarios propios, simulados o con autorización expresa.
- No escanear, acceder, probar ni intervenir sistemas reales sin autorización.
- Presentar el informe en el formato UEA, con introducción (fundamentación, antecedentes y justificación), desarrollo, resultados, conclusiones, bibliografía y anexos.
- Usar referencias en formato APA 7.ª edición; preferir fuentes publicadas en los últimos cinco años, salvo excepciones justificadas.
- Mantener evidencias claras y explicar los procedimientos y hallazgos de forma responsable.

## Mapa de las nueve secciones

- [ ] **1. Entorno organizacional y activos:** describir la organización, usuarios, áreas, servicios y sistemas; inventariar y clasificar activos según confidencialidad, integridad y disponibilidad; diagramar el entorno.
- [ ] **2. Fundamentos, modelos y estándares:** aplicar conceptos de seguridad; relacionar el caso con ISO/IEC 27001/27002, NIST y políticas; proponer medidas físicas y lógicas; relacionar activos, amenazas, vulnerabilidades, impactos y controles.
- [ ] **3. Riesgos, amenazas y vulnerabilidades:** identificar amenazas y perfiles de riesgo; elaborar y priorizar una matriz con probabilidad, impacto y tratamiento.
- [ ] **4. Seguridad web:** definir una aplicación y su arquitectura; identificar superficie de ataque y riesgos con referencia a OWASP; revisar solo un laboratorio controlado o autorizado; proponer controles de desarrollo seguro.
- [ ] **5. Seguridad de bases de datos:** definir la base de datos del caso; diseñar roles y privilegios mínimos; describir controles, respaldos, auditoría y mitigaciones preventivas de inyección SQL.
- [ ] **6. Redes LAN e inalámbricas:** diseñar o simular la topología; analizar amenazas; proponer segmentación, controles LAN y configuración inalámbrica segura.
- [ ] **7. Tráfico, monitoreo y evidencias:** observar tráfico y registros únicamente en un entorno propio, simulado o autorizado; interpretar protocolos, riesgos y recomendaciones; documentar evidencias.
- [ ] **8. Propuesta integral:** integrar activos, riesgos y controles web, de bases de datos y de redes; incluir políticas, monitoreo, respaldo, recuperación y respuesta a incidentes; presentar el diagrama final.
- [ ] **9. Presentación final:** completar el informe UEA y preparar un video o exposición virtual de 10–15 minutos con resultados, evidencias y conclusiones.

## Herramientas sugeridas por la guía

- **Diagramas y presentaciones:** Draw.io, Lucidchart, Visio, PowerPoint o Canva.
- **Simulación de redes:** Cisco Packet Tracer, GNS3 o EVE-NG.
- **Revisión web en laboratorios autorizados:** OWASP ZAP, Burp Suite Community, OWASP Juice Shop, DVWA o WebGoat.
- **Bases de datos:** MySQL, PostgreSQL, MariaDB, SQLite o phpMyAdmin.
- **Tráfico y monitoreo:** Wireshark, Wazuh, registros del sistema y herramientas equivalentes.

Las herramientas son opciones, no una obligación de instalar todas; su uso debe ajustarse al caso y al entorno autorizado.

## Entregas incrementales

Cada etapa conserva espacios para `documento/`, `presentacion/`, `guion-video/` y `evidencias/`.

1. [Entrega 01: Fundamentos y riesgos](entregas/entrega-01-fundamentos-y-riesgos/README.md) — secciones 1, 2 y 3.
2. [Entrega 02: Seguridad web](entregas/entrega-02-seguridad-web/README.md) — acumulado y sección 4.
3. [Entrega 03: Seguridad en bases de datos](entregas/entrega-03-seguridad-bases-datos/README.md) — acumulado y sección 5.
4. [Entrega 04: Redes y propuesta final](entregas/entrega-04-redes-y-propuesta-final/README.md) — acumulado y secciones 6, 7, 8 y 9.

## Estado del proyecto

- PDF oficial incorporado en `guia/Guia_Practicas_01_Seguridad_Informatica.pdf`.
- Instructivo base guardado en `guia/INSTRUCCIONES_BASE_ESTUDIANTES.md`.
- Análisis de la guía y estructura incremental preparados.
- Graphify configurado para Antigravity; grafo inicial, reporte, HTML y wiki generados localmente.
- Caso de estudio de la Entrega 01 definido: GAD Municipal de El Chaco.
- Entrega 01 redactada como análisis preliminar; arquitectura y controles institucionales pendientes de validación.
- No se consultó Internet ni se realizaron pruebas sobre sistemas.
