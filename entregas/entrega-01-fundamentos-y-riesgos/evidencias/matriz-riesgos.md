# Matriz preliminar de riesgos

**Estado:** valoración conceptual pendiente de validación. No constituye hallazgo, auditoría ni confirmación de incidentes.

## Método

Se usa una escala cualitativa de 1 a 3 para probabilidad e impacto. El nivel es `probabilidad × impacto`.

| Puntuación | Nivel |
|---:|---|
| 1–2 | Bajo |
| 3–4 | Medio |
| 6 | Alto |
| 9 | Crítico |

No se genera puntuación 5, 7 u 8 con esta escala discreta. La probabilidad y el impacto reflejan una estimación inicial basada en el tipo de activo y las consecuencias plausibles; no en mediciones, incidentes observados o datos institucionales.

## Escenarios

| ID | Activo(s) | Amenaza y evento de riesgo | Condición/vulnerabilidad a validar (no observada) | P | I | Nivel | Tratamiento recomendado |
|---|---|---|---|---:|---:|---|---|
| R01 | Gestión documental, correo, trámites, asistencia; A08 | Un usuario no autorizado accede a información no pública mediante credenciales comprometidas o permisos indebidos. | Cuentas compartidas, privilegios excesivos, autenticación insuficiente o baja oportuna de cuentas; todas por verificar. | 3 | 3 | 9 — Crítico | Reducir: inventariar cuentas, asignar mínimo privilegio, usar cuentas individuales, reforzar autenticación y revisar accesos. Validar con responsables. |
| R02 | Siete servicios declarados; A09–A11 | Malware o ransomware interrumpe servicios o afecta la disponibilidad/integridad de información. | Actualizaciones, protección de endpoints, segmentación y respaldos/restauración no comprobados. | 2 | 3 | 6 — Alto | Reducir: confirmar controles de endpoint y cambios, proteger copias separadas y probar restauración con autorización. |
| R03 | Portal, LOTAIP, Rendición de Cuentas; A01, A06, A07 | Publicación o modificación no autorizada de contenido institucional, afectando su integridad y confianza. | Flujo de aprobación, permisos de publicación, autenticación y registro de cambios desconocidos. | 2 | 3 | 6 — Alto | Reducir: separar funciones de edición/aprobación, limitar permisos y conservar registros de cambios. |
| R04 | Trámites en línea, portal y servicios de gestión | Una interrupción técnica o de proveedor impide temporalmente utilizar servicios digitales. | Dependencias, redundancia, acuerdos de servicio y planes de continuidad desconocidos. | 2 | 3 | 6 — Alto | Reducir/transferir: identificar dependencias, acordar responsabilidades y objetivos de recuperación, preparar alternativa de atención y probar continuidad. |
| R05 | Gestión documental, correo, trámites y asistencia | Error humano, fallo técnico o cambio indebido causa pérdida o alteración de registros. | Control de cambios, validaciones, auditoría, retención y recuperación por validar. | 2 | 3 | 6 — Alto | Reducir: definir aprobación de cambios, trazabilidad, retención aplicable, respaldo y restauración de muestra en entorno autorizado. |
| R06 | Equipos, respaldos, documentos e instalaciones (A09, A11, A13) | Robo, daño físico o evento ambiental afecta equipos, medios o continuidad. | Acceso físico, custodia, energía y protección ambiental no verificados. | 2 | 2 | 4 — Medio | Reducir/aceptar tras evaluación: confirmar controles físicos y ambientales, custodia de medios, inventario y recuperación. |
| R07 | Correo y gestión documental | Un destinatario equivocado, reenvío indebido o exposición de una cuenta divulga información. | Procedimientos de envío, clasificación, monitoreo y prevención de errores por verificar. | 2 | 3 | 6 — Alto | Reducir: clasificar información, capacitar, revisar permisos y definir reporte y respuesta a divulgaciones. |

## Orden de revisión sugerido

1. **R01:** validar cuentas, roles y datos tratados, sin solicitar ni divulgar credenciales o datos personales.
2. **R02 y R05:** confirmar alcance de respaldos, protección y recuperación mediante documentación autorizada.
3. **R03:** confirmar quién puede publicar y cómo se aprueban y registran los cambios.
4. **R04:** identificar servicios externos, responsabilidades y alternativas de continuidad.
5. **R06 y R07:** validar controles físicos, procedimientos de manejo de información y respuesta a errores.

## Criterio de tratamiento

Las opciones de tratamiento son propuestas. El propietario del riesgo debe decidir, con información suficiente, si se reduce, evita, transfiere o acepta el riesgo. Para reducirlo se recomienda asignar responsable, fecha objetivo y evidencia de implementación. Antes de actualizar valores de probabilidad o impacto, registrar la evidencia autorizada que sustenta el cambio. No ejecutar pruebas técnicas en sistemas reales sin autorización expresa y alcance documentado.

