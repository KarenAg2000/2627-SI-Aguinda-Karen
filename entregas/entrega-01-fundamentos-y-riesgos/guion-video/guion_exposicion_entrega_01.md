# Guion de exposición — Entrega 01

- **Duración estimada:** 4 minutos
- **Caso:** GAD Municipal del Cantón Tena
- **Período base LOTAIP:** exclusivamente noviembre de 2026

> Guion para grabar con el repositorio abierto en GitHub. Antes de grabar, confirma que los archivos que vas a mostrar ya estén publicados en el repositorio remoto.

## 0:00–0:25 | Presentación

**En pantalla:** página principal del repositorio y su README.

**Locución:**

“Hola. Soy Karen Jaela Aguinda Grefa, estudiante del paralelo B de Seguridad Informática. En este video presento la Entrega 01 de la Guía de Prácticas número uno. El caso de estudio es el Gobierno Autónomo Descentralizado Municipal del Cantón Tena, en la provincia de Napo.”

## 0:25–0:55 | Propósito y límites

**En pantalla:** README de Entrega 01.

**Locución:**

“Esta entrega cubre la caracterización del entorno, el inventario académico de activos y la identificación preliminar de riesgos. El período base de revisión de Transparencia LOTAIP es exclusivamente noviembre de 2026. El trabajo es pasivo y documental: no se escanearon sistemas, no se inició sesión, no se enviaron formularios y no se realizaron pruebas técnicas. Por eso, las hipótesis no deben confundirse con hallazgos sobre la institución.”

## 0:55–1:35 | Caracterización institucional

**En pantalla:** `documento/01_caracterizacion_gad_tena.md`, sección de servicios digitales.

**Locución:**

“La caracterización registra información publicada por el GAD y distingue los enlaces visibles de lo que no se pudo comprobar. Se identificaron accesos a Tena en Línea, QUIPUX como Gestión Documental, Facturación Electrónica y páginas de Tránsito. No afirmamos cómo están construidos esos sistemas, qué datos específicos almacenan ni cómo se integran. El diagrama incluido es conceptual, no representa la arquitectura de la Municipalidad.”

## 1:35–2:05 | Transparencia y fuentes

**En pantalla:** sección de Transparencia 2026 y `evidencias/fuentes_lotaip_2026.md`.

**Locución:**

“La revisión se fija en noviembre. Dos enlaces CSV de ese mes, correspondientes al conjunto de datos y los metadatos, devolvieron error 404. En la página del Comité se observan informes mensuales hasta octubre, pero no encontramos uno de noviembre en el contenido consultado. Además, el Estatuto Orgánico está disponible como un escaneo sin capa de texto OCR. Estas son limitaciones de disponibilidad y accesibilidad de la información pública; no son, por sí solas, vulnerabilidades informáticas ni prueba de incumplimiento.”

## 2:05–2:45 | Inventario CIA

**En pantalla:** `documento/02_inventario_activos_criticos.md`, tabla del inventario.

**Locución:**

“El inventario organiza diez clases de activos, entre ellas los contenidos institucionales, transparencia, portales de atención, gestión documental, facturación, movilidad, cuentas, respaldos y dependencias. La valoración usa una escala de uno a tres para Confidencialidad, Integridad y Disponibilidad. Por ejemplo, la información del sitio institucional tiene baja necesidad de confidencialidad, pero la integridad de sus publicaciones es importante. Los puntajes de trámites y servicios son estimaciones condicionales: deberán validarse con la institución.”

## 2:45–3:35 | Riesgos y tratamiento

**En pantalla:** `documento/03_matriz_riesgos_amenazas.md`, método y matriz.

**Locución:**

“La matriz calcula el nivel preliminar multiplicando probabilidad por impacto. Entre los escenarios altos están la exposición de información, el uso indebido de cuentas, el malware y la publicación de datos protegidos. El riesgo R10, de nivel moderado, recoge la dificultad de consultar y verificar documentos públicos por los enlaces rotos y la falta de OCR. Para cada escenario se proponen controles como clasificación, revisión previa a la publicación, mínimo privilegio, respaldos y mejora de accesibilidad. La matriz no afirma que esos controles estén ausentes ni que haya ocurrido un incidente.”

## 3:35–4:15 | Cierre y recorrido del repositorio

**En pantalla:** volver al README de Entrega 01 y señalar los enlaces al informe, inventario, matriz, evidencias, diapositivas y guion.

**Locución:**

“Como conclusión, las fuentes públicas permiten establecer un contexto inicial, pero no conocer la infraestructura ni validar controles internos. El repositorio conserva las fuentes y deja claros los límites del análisis para que el trabajo sea verificable y ético. Cualquier prueba técnica futura se realizaría únicamente en un laboratorio propio o con autorización expresa y documentada. Gracias.”
