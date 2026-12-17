# 03. Matriz preliminar de amenazas y riesgos

## 1. Alcance

La matriz desarrolla la identificación y priorización de riesgos de la sección 3 de la Guía de Prácticas #01, usando como contexto los activos académicos de [02_inventario_activos_criticos.md](02_inventario_activos_criticos.md).

Es una **evaluación documental preliminar**, no una auditoría, prueba de penetración, análisis de vulnerabilidades ni confirmación de incidentes. El período base de revisión de Transparencia (LOTAIP) es **exclusivamente noviembre de 2026**. Las amenazas son escenarios generales de seguridad de la información. Las vulnerabilidades se presentan como **condiciones hipotéticas** (“si…”) porque no se evaluaron controles internos. Los niveles no describen el riesgo real o residual del GAD.

## 2. Método de valoración

- **Probabilidad (P):** estimación ordinal de la posibilidad del escenario durante un período de planificación por definir.
- **Impacto (I):** estimación ordinal del efecto sobre confidencialidad, integridad, disponibilidad, privacidad, atención ciudadana y cumplimiento.
- **Riesgo inherente preliminar:** `P × I`, sin descontar controles existentes, que se desconocen.

| Valor | Probabilidad | Impacto |
|---:|---|---|
| 1 | Raro en el escenario considerado | Menor y fácilmente reversible |
| 2 | Improbable, aunque posible | Limitado a una función o período breve |
| 3 | Posible | Afectación relevante que requiere gestión |
| 4 | Probable | Afectación seria a varios procesos o grupos |
| 5 | Muy probable o recurrente en el escenario | Afectación crítica a derechos, servicios o cumplimiento |

| Resultado P×I | Nivel académico |
|---:|---|
| 1–4 | Bajo |
| 5–9 | Moderado |
| 10–16 | Alto |
| 17–25 | Crítico |

Las puntuaciones son orientativas y deben recalibrarse con datos institucionales, apetito de riesgo, controles existentes, obligaciones y responsables. No deben utilizarse para afirmar que un sistema es vulnerable o que un evento es probable en una plataforma concreta.

## 3. Amenazas y perfiles genéricos

| Perfil o fuente | Amenazas generales pertinentes | Límite |
|---|---|---|
| Error humano accidental | Publicar un documento incorrecto, seleccionar destinatario equivocado, borrar o modificar información | No se registró ningún error real |
| Persona externa oportunista o ciberdelincuente | Phishing, uso de credenciales ajenas, interrupción deliberada o malware | Perfil genérico; no se atribuye actividad a un actor o servicio específico |
| Usuario interno con acceso legítimo | Error, abuso de privilegios o acceso mayor al necesario | No se evaluaron cuentas, permisos ni registros |
| Proveedor o dependencia externa | Fallo, interrupción, cambio o incidente que afecte un servicio enlazado | No se conocen contratos, arquitectura ni responsabilidades compartidas |
| Evento accidental o ambiental | Falla eléctrica, indisponibilidad de comunicaciones, daño físico u otro evento disruptivo | No se inspeccionaron instalaciones ni planes de continuidad |

## 4. Matriz de escenarios

| ID | Activos relacionados | Escenario de amenaza | Condición hipotética o evidencia observada | P | I | Nivel | Tratamiento inicial |
|---|---|---|---|---:|---:|---|---|
| R01 | A03–A08 | Divulgación de datos personales o información protegida a través de un trámite, documento o publicación | Si la clasificación, revisión previa a la publicación, minimización o control de acceso fueran insuficientes | 3 | 5 | 15 — Alto | Mitigar; confirmar datos tratados, bases legales, roles, revisión de documentos y procedimiento de publicación |
| R02 | A03–A06, A09–A10 | Interrupción de un canal digital municipal que retrase servicios o atención | Si la capacidad de recuperación, redundancia, canal alternativo o escalamiento no cubriera las necesidades del servicio | 3 | 4 | 12 — Alto | Mitigar; definir prioridades, alternativa de atención, responsables y objetivos de recuperación |
| R03 | A01–A02 | Alteración o publicación no autorizada de información institucional | Si la aprobación editorial, protección de cuentas o trazabilidad de cambios fuera insuficiente | 3 | 4 | 12 — Alto | Mitigar; segregación de funciones, autenticación robusta, revisión de cambios y procedimiento de corrección |
| R04 | A03–A07 | Compromiso o uso indebido de una cuenta con acceso a información o trámites | Si la gestión de credenciales, privilegios, altas/bajas o revisión de accesos fuera insuficiente | 3 | 5 | 15 — Alto | Mitigar prioritariamente; revisar ciclo de vida de cuentas, mínimo privilegio y controles de autenticación, sin probar cuentas reales |
| R05 | A03–A10 | Malware o cifrado malicioso afecta información o servicios | Si la prevención, segregación, monitoreo, recuperación o respuesta no redujera suficientemente el impacto | 3 | 5 | 15 — Alto | Mitigar; proponer protección de endpoints, copias aisladas, respuesta a incidentes y recuperación ensayada en entorno autorizado |
| R06 | A03–A06, A10 | Interrupción o cambio de un servicio externo enlazado afecta la experiencia del trámite | Si no estuvieran claros el propietario, el nivel de servicio, la notificación de cambios o la alternativa operativa | 2 | 4 | 8 — Moderado | Mitigar/compartir; inventariar dependencias y establecer responsabilidades, notificación y continuidad contractual |
| R07 | A02, A04, A08 | Divulgación accidental de contenido no destinado a publicación | Si no hubiera revisión proporcional al tipo de documento o reglas de redacción de datos protegidos | 3 | 4 | 12 — Alto | Mitigar; checklist de publicación, revisión por responsable y capacitación sobre privacidad y transparencia |
| R08 | A03–A10 | Copias de respaldo inexistentes, incompletas o no recuperables cuando se necesitan | Si las copias no fueran independientes, protegidas o probadas periódicamente | 2 | 5 | 10 — Alto | Mitigar; política de respaldo y retención, pruebas de restauración documentadas y responsables |
| R09 | A01–A08 | Publicación de información pública que incluya datos personales que debían protegerse | Si el proceso de transparencia no conciliara LOTAIP, protección de datos y excepciones aplicables | 3 | 5 | 15 — Alto | Mitigar; revisión jurídica y de privacidad, minimización/redacción y trazabilidad de aprobaciones |
| R10 | A02, A08 | Dificultad para localizar, consultar y verificar información pública institucional | Observado: dos enlaces CSV de noviembre devolvieron HTTP 404; el PDF del Estatuto Orgánico es un escaneo sin capa de texto OCR | 3 | 3 | 9 — Moderado | Mitigar; corregir/publicar enlaces funcionales y ofrecer una versión OCR accesible y revisada, conservando el original |

### Interpretación

- R04 comparte el nivel alto con otros escenarios y se propone como primera prioridad por su relación transversal con los servicios, **no** porque se haya observado una cuenta vulnerable ni un incidente.
- R01 y R09 separan dos problemas relacionados pero distintos: exposición a través de procesos digitales y divulgación durante la publicación de información pública.
- R02 y R06 diferencian interrupciones internas o generales de una dependencia externa; la arquitectura real no fue verificada.
- R10 es una observación de **calidad, disponibilidad y accesibilidad de datos públicos**, no una vulnerabilidad de ciberseguridad. El HTTP 404 se observó al solicitar los dos enlaces públicos de noviembre; el Estatuto escaneado sin OCR dificulta la búsqueda y extracción textual. Ninguna observación demuestra por sí sola incumplimiento legal ni un incidente.
- No se identificaron vulnerabilidades técnicas verificadas. Las condiciones hipotéticas de la matriz son preguntas de validación y no deben confundirse con hallazgos; R10 registra únicamente las limitaciones documentales citadas.

## 5. Controles iniciales recomendados

Las siguientes medidas son propuestas para discusión institucional, alineadas de forma general con LOPDP, LOTAIP, EGSI, ISO/IEC 27001/27002 y referencias NIST:

1. **Gobierno y responsables:** designar responsables de activos, procesos, protección de datos, transparencia, continuidad y respuesta a incidentes.
2. **Inventario y clasificación:** mantener un inventario aprobado y clasificar la información conforme a su sensibilidad, obligaciones de acceso y ciclo de vida.
3. **Acceso:** aplicar mínimo privilegio, cuentas individuales, procesos de alta/cambio/baja, autenticación robusta y revisiones periódicas.
4. **Transparencia y privacidad:** revisar los documentos antes de publicar, separar el contenido público del personal o protegido, y registrar aprobaciones y correcciones.
5. **Continuidad:** priorizar servicios, definir canales alternativos, objetivos de recuperación y procedimientos de comunicación.
6. **Respaldo y recuperación:** proteger las copias, separar su administración cuando proceda y comprobar restauraciones bajo autorización.
7. **Terceros:** documentar dependencias, responsables, obligaciones de protección, niveles de servicio, aviso de incidentes y medidas de continuidad.
8. **Gestión de incidentes:** definir canales de reporte, clasificación, escalamiento, preservación de evidencias y coordinación con las áreas competentes.
9. **Capacitación:** formar al personal en phishing, protección de datos, uso de documentos y publicación responsable, sin campañas de simulación no autorizadas.
10. **Accesibilidad de información pública:** comprobar periódicamente los enlaces publicados y facilitar versiones digitales con texto buscable y OCR revisado cuando la fuente sea un documento escaneado.

Las medidas no describen controles existentes ni garantizan cumplimiento. La institución debe determinar su viabilidad, prioridad, presupuesto, responsables y riesgo residual.

## 6. Priorización y siguiente paso

| Prioridad propuesta | Escenarios | Acción académica siguiente |
|---|---|---|
| 1 — Inmediata en la planificación | R04, R01, R09 | Confirmar categorías de datos, responsabilidades, gestión de acceso y revisión de publicaciones mediante documentación autorizada |
| 2 — Alta | R02, R03, R05, R07, R08, R10 | Solicitar políticas de continuidad, cambios editoriales, respaldo y protección de datos; reportar los enlaces rotos y la limitación OCR por el canal institucional correspondiente |
| 3 — Moderada | R06 | Identificar dependencias externas y validar responsabilidades y alternativas de continuidad |

La aceptación, transferencia o tratamiento de riesgos reales corresponde a la autoridad institucional competente. El proyecto estudiantil no puede aceptar riesgos en nombre del GAD ni solicitar pruebas en producción. Cualquier actividad técnica futura se limitará a un laboratorio propio, simulado o expresamente autorizado.

## Referencias de método

- NIST, [SP 800-30 Rev. 1: Guide for Conducting Risk Assessments](https://csrc.nist.gov/pubs/sp/800/30/r1/final).
- NIST, [SP 800-53 Rev. 5, versión 5.2.0](https://csrc.nist.gov/projects/cprt/catalog#/cprt/framework/version/SP_800_53_5_2_0/home).
- ISO, [ISO/IEC 27001:2022](https://www.iso.org/standard/27001.html) e [ISO/IEC 27002:2022](https://www.iso.org/standard/75652.html).
- [Caracterización institucional y marco de referencia](01_caracterizacion_gad_tena.md).
- [Inventario académico de activos](02_inventario_activos_criticos.md).
- [Registro de fuentes públicas y notas de verificación](../evidencias/fuentes_lotaip_2026.md).
