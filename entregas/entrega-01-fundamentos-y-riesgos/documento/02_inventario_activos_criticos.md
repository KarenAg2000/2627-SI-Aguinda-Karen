# 02. Inventario académico de activos críticos

## 1. Alcance y cautela

Este inventario responde a la identificación y clasificación de activos de información de la sección 1 de la Guía de Prácticas #01. Se construyó a partir de procesos y servicios descritos públicamente por el GAD Municipal de Tena y de categorías que razonablemente podrían resultar necesarias para prestarlos. El período de consulta de Transparencia (LOTAIP) considerado aquí es **exclusivamente noviembre de 2026**.

**No es un inventario oficial del GAD.** No se tuvo acceso a redes, sistemas internos, bases de datos, equipos, contratos, registros de activos, usuarios ni procedimientos institucionales. Las clases de datos y las dependencias no confirmadas se señalan como potenciales. No se incluyeron nombres de personas, direcciones IP, versiones de software, configuraciones, credenciales ni datos de trámites.

## 2. Escala CIA

Valoración preliminar de **1 a 3**, donde el número expresa el impacto potencial para la continuidad y las obligaciones del servicio si se comprometiera la propiedad correspondiente:

| Valor | Confidencialidad (C) | Integridad (I) | Disponibilidad (A) |
|---|---|---|---|
| 1 — Bajo | Divulgación con impacto limitado | Error corregible con efecto limitado | Interrupción breve con alternativa sencilla |
| 2 — Moderado | Exposición que afectaría a personas o procesos | Alteración que podría afectar decisiones o trámites | Interrupción que retrasa servicios y requiere recuperación |
| 3 — Alto | Exposición con consecuencias serias, por ejemplo, de privacidad o cumplimiento | Alteración que podría afectar derechos, obligaciones o registros oficiales | Interrupción prolongada de una función municipal relevante |

Las cifras representan **estimaciones didácticas iniciales**, no impacto medido ni una clasificación institucional. “N/A” no se usa: cuando una propiedad tiene algún impacto posible, se puntúa y se explica el supuesto en la descripción.

## 3. Inventario inicial

| ID | Activo o clase de información | Base documental / estado | C | I | A | Justificación y condición a validar |
|---|---|---|---:|---:|---:|---|
| A01 | Sitio institucional, contenidos y avisos públicos | Sitio y portada institucional observados | 1 | 3 | 2 | La confidencialidad pública suele ser baja; la alteración de información oficial o la indisponibilidad de avisos podría causar perjuicio. Confirmar responsables editoriales, copias y proceso de publicación |
| A02 | Publicaciones y expedientes de transparencia | Página institucional y enlaces a DPE observados; disponibilidad incompleta para algunos recursos 2026 | 1 | 3 | 2 | La integridad y trazabilidad de la publicación son importantes. Revisar procedimiento de validación y separación de datos publicables y protegidos |
| A03 | Canal Tena en Línea / Portal al Ciudadano | Enlace público observado; funciones internas no verificadas | 2 | 3 | 3 | Se asigna C=2 y no 3 porque la existencia y sensibilidad de datos no se confirmó; si se tramitan solicitudes con datos sensibles, revisar la valoración. La continuidad podría afectar atención ciudadana |
| A04 | Gestión documental asociada al enlace QUIPUX | Enlace institucional “QUIPUX — Gestión Documental” observado; contenido y uso no inspeccionados | 3 | 3 | 3 | Condicionado a que se gestionen documentos no públicos o datos personales. Validar clasificación, roles, retención, trazabilidad y recuperación |
| A05 | Proceso o servicio de facturación electrónica | Enlace institucional hacia plataforma de AME observado; transacciones no consultadas | 3 | 3 | 3 | Condicionado al tratamiento de datos identificativos o tributarios y a la emisión de comprobantes. Confirmar flujo, responsabilidades y continuidad con las áreas competentes |
| A06 | Procesos y registros relacionados con tránsito y movilidad | Descripción funcional municipal observada; la aplicación enlazada no fue usada | 3 | 3 | 3 | Podrían involucrarse datos personales, vehiculares y registros administrativos. Categorías reales, bases y responsables requieren confirmación |
| A07 | Identidades, cuentas y autorizaciones de acceso | Activo transversal hipotético asociado a servicios digitales; mecanismo no observado | 3 | 3 | 3 | Si existen cuentas, su compromiso podría facilitar exposición o alteración. No se verificaron métodos de autenticación ni controles |
| A08 | Documentación de procesos y expedientes municipales | Estatuto Orgánico de Procesos publicado; no se inventariaron expedientes internos | 2 | 3 | 2 | Los documentos pueden incluir información pública, personal o restringida. Clasificación variable; debe definirse por contenido y obligación de acceso |
| A09 | Copias de respaldo y capacidad de recuperación | Activo necesario propuesto; existencia y diseño no verificados | 1 | 3 | 3 | Sin respaldos recuperables, la integridad y disponibilidad de los servicios podrían verse afectadas. No se conoce frecuencia, segregación ni prueba de restauración |
| A10 | Infraestructura, alojamiento, red y dependencias de terceros | Dependencias posibles dado que se publican enlaces externos; arquitectura desconocida | 1 | 3 | 3 | Riesgo potencial de continuidad y control compartido; no se infiere proveedor de hosting ni integración. Confirmar contratos, responsables y acuerdos de servicio |

**Lectura de los puntajes:** las calificaciones altas de A04–A07 no afirman que el servicio trate efectivamente datos de esa sensibilidad. Son un escenario conservador que se debe revisar con el inventario de tratamiento, los responsables y la documentación institucional. En particular, la valoración de los activos asociados a trámites solo es válida si se confirma el tipo de datos y el impacto operativo.

## 4. Relación preliminar entre activos y controles

| Activo(s) | Amenaza o evento a considerar | Condición hipotética; no es una vulnerabilidad constatada | Impacto principal | Control inicial propuesto |
|---|---|---|---|---|
| A01, A02 | Publicación errónea o modificación no autorizada | Si la revisión previa, segregación de funciones o trazabilidad fueran insuficientes | Integridad, confianza pública, cumplimiento | Flujo de aprobación, cuentas individuales, mínimo privilegio, registro de cambios y revisión periódica |
| A02, A04, A05, A06, A08 | Divulgación indebida de datos personales o información protegida | Si la clasificación, revisión de documentos o permisos no fueran adecuados | Confidencialidad, privacidad y obligaciones legales | Clasificación, minimización, revisión antes de publicar, control de acceso y retención definida |
| A03–A06 | Indisponibilidad de un canal o servicio digital | Si no hubiera redundancia, recuperación o alternativa de atención suficiente | Disponibilidad de trámites y atención | Continuidad documentada, canales alternativos, contactos de escalamiento y objetivos de recuperación aprobados |
| A04–A07 | Uso indebido de una cuenta o privilegio | Si credenciales o permisos no se gestionaran con controles adecuados | Confidencialidad e integridad | Autenticación robusta, ciclo de vida de cuentas, revisión de privilegios y registro de actividad |
| A03–A10 | Pérdida o corrupción de información | Si copias de seguridad o procedimientos de restauración no fueran suficientes | Integridad y disponibilidad | Copias protegidas y segregadas, pruebas periódicas de recuperación y responsabilidades asignadas |
| A03–A06, A10 | Fallo o cambio en un tercero enlazado | Si una dependencia contractual o técnica no estuviera identificada o gestionada | Disponibilidad, privacidad y cumplimiento | Inventario de dependencias, acuerdos de servicio, obligaciones de protección y plan de salida/continuidad |

## 5. Prioridades para validar con la institución

Antes de una evaluación real, y siempre con autorización formal, solicitar a las áreas responsables:

1. Inventario institucional de activos, servicios, propietarios y custodios.
2. Mapa de datos personales y procesos de tratamiento, finalidades, bases legales y períodos de conservación.
3. Clasificación de información, política de publicación y procedimiento de revisión para LOTAIP.
4. Diagrama autorizado de servicios, integraciones, proveedores y responsabilidades compartidas.
5. Esquema de identidades, roles, altas/bajas y revisiones de acceso.
6. Planes de respaldo, continuidad, recuperación y respuesta a incidentes, junto con evidencia de ejercicios autorizados.

La revisión de esta lista no autoriza pruebas sobre sistemas en producción. En esta práctica, las preguntas se mantienen como brechas de información y los controles como propuestas.

## Fuentes

- [Caracterización del GAD Municipal de Tena](01_caracterizacion_gad_tena.md).
- [Registro de fuentes públicas y límites de verificación](../evidencias/fuentes_lotaip_2026.md).
