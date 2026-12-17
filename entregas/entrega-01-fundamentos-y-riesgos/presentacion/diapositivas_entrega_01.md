# Diapositivas — Entrega 01: Fundamentos y riesgos

- **Caso:** GAD Municipal del Cantón Tena
- **Período base de Transparencia (LOTAIP):** exclusivamente noviembre de 2026
- **Estudiante:** Karen Jaela Aguinda Grefa · **Paralelo:** B
- **Docente:** Mgtr. Fernández Sánchez Edwin Gustavo
- **Asignatura:** Seguridad Informática (UEA-L-UFPTI-015)
- **Fecha:** 09/12/2026

> Esquema breve para trasladar a PowerPoint, Canva u otra herramienta. Las valoraciones son académicas y no describen controles internos verificados.

## Diapositiva 1 — Portada

- Guía de Prácticas #01 — Entrega 01: Fundamentos y riesgos
- Caso de estudio: Gobierno Autónomo Descentralizado Municipal del Cantón Tena
- Estudiante, paralelo, asignatura y fecha del proyecto

**Visual sugerido:** nombre del caso y una imagen institucional de uso permitido, con atribución.

## Diapositiva 2 — Objetivo y alcance

- Caracterizar el contexto con información pública.
- Identificar clases de activos y valorarlas en Confidencialidad, Integridad y Disponibilidad (CIA).
- Priorizar escenarios de riesgo y proponer controles iniciales.
- Corte documental LOTAIP: **noviembre de 2026**.
- Método: revisión pasiva y documental; sin escaneos, inicios de sesión ni pruebas técnicas.

**Visual sugerido:** secuencia “fuentes públicas → activos → riesgos → controles”.

## Diapositiva 3 — Caso y servicios digitales identificados

- Institución pública municipal de Tena, provincia de Napo.
- Enlaces institucionales observados a:
  - Tena en Línea / Portal al Ciudadano.
  - QUIPUX — Gestión Documental.
  - Facturación Electrónica.
  - Información y consulta de Tránsito.
- Son enlaces y descripciones públicas; no se verificaron arquitectura, funciones internas ni datos tratados.

**Visual sugerido:** mapa conceptual desde ciudadanía a los servicios enlazados, rotulado “no es arquitectura verificada”.

## Diapositiva 4 — Evidencia pública y calidad de acceso

- Dos enlaces CSV de noviembre comprobados devolvieron **HTTP 404**.
- El Comité de Transparencia muestra informes mensuales hasta octubre; no se observó el informe de noviembre.
- El PDF del Estatuto Orgánico es un escaneo sin capa de texto OCR.
- Esto dificulta localizar, buscar y verificar documentos; no demuestra por sí solo un incumplimiento ni una vulnerabilidad informática.

**Visual sugerido:** tres hallazgos con etiquetas “enlace roto”, “informe no observado” y “PDF sin OCR”.

## Diapositiva 5 — Inventario y valoración CIA

- Inventario académico de **10 clases de activos**: contenidos y transparencia, portales y trámites, gestión documental, facturación, tránsito, identidades, expedientes, respaldos e infraestructura/dependencias.
- Escala: 1 = impacto bajo, 2 = moderado, 3 = alto.
- Ejemplos:

| Activo | C | I | A |
|---|---:|---:|---:|
| Sitio y contenidos institucionales (A01) | 1 | 3 | 2 |
| Tena en Línea (A03) | 2 | 3 | 3 |
| Gestión documental, si trata información no pública (A04) | 3 | 3 | 3 |
| Respaldo y recuperación, como activo propuesto (A09) | 1 | 3 | 3 |

- Los puntajes son preliminares y condicionales; no equivalen a una clasificación institucional.

**Visual sugerido:** tabla CIA o barras por activo.

## Diapositiva 6 — Método y principales riesgos

- Riesgo preliminar = **Probabilidad (P) × Impacto (I)**.
- Niveles: 1–4 bajo; 5–9 moderado; 10–16 alto; 17–25 crítico.
- Escenarios altos priorizados: exposición de información (R01), uso indebido de cuentas (R04), malware o cifrado (R05) y publicación de información protegida (R09): **15, alto** cada uno.
- Accesibilidad de información pública (R10): **9, moderado**, sustentado en los enlaces 404 y el PDF escaneado sin OCR.
- Excepto la observación documental R10, son escenarios hipotéticos, no hallazgos sobre sistemas del GAD.

**Visual sugerido:** matriz 5×5 con R04, R01, R05, R09 y R10 señalados.

## Diapositiva 7 — Controles iniciales

- Clasificar información y revisar los documentos antes de publicarlos.
- Aplicar mínimo privilegio y gestión ordenada de cuentas.
- Definir respaldos, recuperación y alternativas de atención.
- Acordar responsabilidades con proveedores o servicios enlazados.
- Corregir enlaces públicos y ofrecer documentos escaneados con OCR revisado.
- Validar propuestas con responsables institucionales y documentación autorizada.

**Visual sugerido:** controles agrupados en gobierno, acceso, continuidad y transparencia accesible.

## Diapositiva 8 — Conclusiones y límites

- Las fuentes públicas permiten caracterizar servicios visibles y construir un punto de partida académico.
- El inventario y los riesgos no verifican la infraestructura ni los controles del GAD.
- El análisis fue pasivo y documental; no se recopilaron datos personales ni se probaron servicios.
- Cualquier actividad técnica futura requiere laboratorio propio/simulado o autorización expresa.

**Cierre:** “La prioridad es mejorar la gestión y accesibilidad de la información sin confundir hipótesis académicas con hallazgos técnicos”.

## Documentos de respaldo

- [Caracterización del GAD](../documento/01_caracterizacion_gad_tena.md)
- [Inventario de activos CIA](../documento/02_inventario_activos_criticos.md)
- [Matriz de riesgos](../documento/03_matriz_riesgos_amenazas.md)
- [Registro de fuentes](../evidencias/fuentes_lotaip_2026.md)
- [Presentación PowerPoint](Presentacion_Entrega_01_GAD_Tena.pptx)
