# Presentación — Entrega 01: Fundamentos y riesgos

Material editable para trasladar a PowerPoint, Canva u otra herramienta. Las etiquetas **hipótesis** y **por validar** deben conservarse al exponer.

## Diapositiva 1 — Portada

**Seguridad Informática — Entrega 01: Fundamentos y riesgos**

Caso: Gobierno Autónomo Descentralizado Municipal de El Chaco

UEA · Integrante(s): [Completar] · Fecha: [Completar]

**Nota oral:** Presentar el alcance de las secciones 1, 2 y 3 de la guía.

## Diapositiva 2 — Caso y alcance

- Entidad: GAD Municipal de El Chaco.
- Ubicación indicada: 26 de Mayo y calle Quito, cantón El Chaco, Napo.
- Activos declarados: portal institucional, Gestión documental, Correo institucional, Trámites en línea, Control de asistencia, LOTAIP y Rendición de Cuentas.
- Alcance: contexto, activos, principios de seguridad y riesgos preliminares.
- No se accedió ni se probó ningún sistema.

## Diapositiva 3 — Método y límites

- Análisis documental a partir de la guía local y los datos del caso.
- Inventario conceptual y clasificación CIA.
- Riesgo cualitativo: probabilidad (1–3) × impacto (1–3).
- Arquitectura, controles y tipos de datos: **por validar**.
- Las puntuaciones no son hallazgos ni auditoría.

## Diapositiva 4 — Servicios y activos

| Servicio declarado | Aspecto a proteger (preliminar) |
|---|---|
| Portal institucional | Integridad y disponibilidad de contenido público |
| Gestión documental | Confidencialidad, integridad y continuidad de expedientes |
| Correo institucional | Confidencialidad e integridad de comunicaciones |
| Trámites en línea | Protección de datos de trámite e integridad de solicitudes |
| Control de asistencia | Confidencialidad e integridad de registros |
| LOTAIP y Rendición de Cuentas | Integridad y disponibilidad de información pública |

**Nota:** La categoría real de datos de cada servicio debe confirmarse.

## Diapositiva 5 — Clasificación CIA

- **C — Confidencialidad:** alta en documentos, correo, trámites y asistencia (hipótesis).
- **I — Integridad:** alta en registros administrativos y publicaciones institucionales.
- **A — Disponibilidad:** alta en servicios de atención y gestión; media-alta en transparencia.
- La clasificación es relativa y preliminar, no una clasificación oficial institucional.
- Identidades, dispositivos, red, respaldos e instalaciones son activos de soporte por confirmar.

## Diapositiva 6 — Entorno conceptual

Insertar o reproducir el diagrama [`../evidencias/diagrama-entorno.mmd`](../evidencias/diagrama-entorno.mmd).

- Las relaciones entre usuarios, servicios e infraestructura están por validar.
- No se conoce alojamiento, proveedor, base de datos ni topología real.
- No asumir que los servicios comparten plataformas.

## Diapositiva 7 — Fundamentos y referencias

- Confidencialidad, integridad, disponibilidad, autenticación, autorización y trazabilidad.
- ISO/IEC 27001/27002: referencias para gestión de riesgos y controles.
- NIST CSF 2.0: referencia para organizar resultados de ciberseguridad.
- Se proponen como orientación; no se afirma certificación ni cumplimiento.

## Diapositiva 8 — Controles a validar

- **Personas y procesos:** responsables de activos, permisos mínimos, revisión de accesos.
- **Lógicos:** cuentas individuales, autenticación reforzada para administración, registros protegidos.
- **Recuperación:** respaldos protegidos y restauración probada.
- **Físicos:** acceso a equipos y medios, protección ambiental y custodia.
- **Terceros:** responsabilidades, incidentes y continuidad definidos contractualmente.

## Diapositiva 9 — Riesgos priorizados

| Escenario | Nivel preliminar |
|---|---|
| Acceso indebido o exposición de información | Crítico |
| Interrupción de servicios digitales | Alto |
| Malware o ransomware afectando información | Alto |
| Alteración o pérdida de registros | Alto |
| Exposición de comunicaciones o documentos | Alto |
| Daño o indisponibilidad de activos físicos | Medio |

**Advertencia:** puntuación orientativa, basada en hipótesis, pendiente de evidencia institucional. R01 es crítico según la escala aplicada; el resto de escenarios se detalla en la matriz anexa.

## Diapositiva 10 — Tratamiento y próximos pasos

1. Confirmar propietarios, datos tratados, arquitectura y proveedores.
2. Validar controles de identidad, permisos, registros y respaldos.
3. Obtener autorización formal antes de cualquier prueba técnica.
4. Revisar puntuaciones con responsables y evidencia aprobada.
5. Documentar decisiones y controles priorizados.

**Cierre:** esta entrega establece una línea base prudente y no atribuye fallas a la institución.

