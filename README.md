# Guía de Prácticas #01 — Seguridad Informática

## Datos informativos

| Dato | Información |
|---|---|
| Estudiante | Karen Jaela Aguinda Grefa |
| Paralelo | B |
| Docente | Mgtr. Fernández Sánchez Edwin Gustavo |
| Asignatura | Seguridad Informática |
| Código | UEA-L-UFPTI-015 |
| Práctica | Guía de Prácticas #01 |
| Inicio del proyecto | 09/12/2026 |
| Organización / caso de estudio | Gobierno Autónomo Descentralizado Municipal del Cantón Tena |
| Sitio institucional | [tena.gob.ec](https://tena.gob.ec/) |

## Propósito y análisis de la guía

La práctica propone diseñar, analizar y evaluar un esquema integral de seguridad informática para un entorno organizacional controlado. Sus 32 horas de trabajo integran fundamentos de seguridad, identificación y tratamiento de riesgos, seguridad web, bases de datos, redes LAN e inalámbricas, monitoreo y una propuesta final. La guía se desarrolla durante las semanas 1 a 15; el informe y la presentación en video se entregan al finalizar la semana 16.

El caso de estudio seleccionado es el **Gobierno Autónomo Descentralizado Municipal del Cantón Tena (GAD Municipal de Tena)**. Esta elección define el contexto académico del proyecto; no implica colaboración, autorización, acceso a sistemas ni validación de información interna por parte de la institución. La investigación se limitará a información pública y a supuestos claramente identificados. Cualquier prueba técnica se hará únicamente en laboratorios propios, simulados o expresamente autorizados.

La guía solicita que el informe siga el formato de la Universidad Estatal Amazónica e incluya introducción con fundamentación, antecedentes y justificación; desarrollo y procedimientos; resultados; conclusiones; bibliografía en formato APA 7.ª edición; y anexos con evidencias. Se recomienda usar bibliografía reciente (preferiblemente publicada en los últimos cinco años). El trabajo puede ser individual o en grupos de hasta tres personas.

## Restricciones éticas y legales

- No escanear, acceder, probar, explotar ni intervenir el sitio web, redes, aplicaciones, bases de datos, dispositivos o servicios reales del GAD Municipal de Tena ni de terceros sin autorización expresa y documentada.
- La consulta de información pública no autoriza pruebas técnicas. No se introducirán datos reales, personales, confidenciales ni credenciales en laboratorios o herramientas.
- Limitar cualquier práctica a sistemas propios, simuladores y laboratorios deliberadamente vulnerables (por ejemplo, OWASP Juice Shop o DVWA) configurados en un entorno controlado.
- Tratar al GAD como escenario de análisis académico: distinguir hechos públicos, supuestos, propuestas y aspectos no verificados; no afirmar detalles sobre su infraestructura interna sin fuente fiable.
- Proteger la privacidad en capturas y anexos; ocultar datos personales, identificadores, direcciones y secretos. No publicar credenciales, configuraciones sensibles ni evidencia de acceso.
- Citar las fuentes consultadas y respetar las condiciones de uso y la normativa aplicable.

## Hoja de ruta de la práctica

- [ ] **1. Entorno organizacional y activos:** caracterizar el escenario, identificar y clasificar activos por confidencialidad, integridad y disponibilidad, y preparar un diagrama general.
- [ ] **2. Fundamentos, modelos y estándares:** explicar principios de seguridad, relacionar el caso con marcos como ISO/IEC 27001, ISO/IEC 27002 y NIST, y organizar amenazas, impactos y controles.
- [ ] **3. Gestión de riesgos:** identificar amenazas y perfiles de riesgo, elaborar una matriz con probabilidad e impacto y priorizar tratamientos.
- [ ] **4. Seguridad web:** definir una arquitectura de referencia, reconocer superficies de riesgo con orientación OWASP y proponer controles; cualquier revisión práctica será en un laboratorio autorizado.
- [ ] **5. Seguridad de bases de datos:** describir datos y riesgos, definir roles de mínimo privilegio y proponer medidas de protección, respaldo, auditoría y prevención de inyección SQL.
- [ ] **6. Redes LAN e inalámbricas:** diseñar o simular una topología y proponer segmentación, controles de acceso, monitoreo y configuración inalámbrica segura.
- [ ] **7. Tráfico, monitoreo y evidencias:** observar e interpretar tráfico o registros únicamente en un entorno propio, simulado o autorizado y documentar evidencias protegidas.
- [ ] **8. Propuesta integral:** integrar activos, riesgos y controles físicos, lógicos, web, de bases de datos y redes; incluir continuidad y respuesta a incidentes.
- [ ] **9. Presentación final:** consolidar el informe UEA y preparar un video o exposición virtual de 10 a 15 minutos con resultados, evidencias y conclusiones.

### Herramientas sugeridas

Draw.io, Lucidchart, Visio, PowerPoint o Canva para diagramas y presentaciones; Cisco Packet Tracer, GNS3 o EVE-NG para simulación de redes; OWASP ZAP, Burp Suite Community, Juice Shop, DVWA o WebGoat para laboratorios web; MySQL, PostgreSQL, MariaDB, SQLite o phpMyAdmin para ejercicios de bases de datos; y Wireshark, Wazuh o registros del sistema para monitoreo. Son opciones sujetas a disponibilidad y autorización; no se requiere instalar ni utilizar todas.

## Organización de las entregas

Las entregas son parciales e incrementales: cada etapa conserva su avance y agrega el bloque asignado. Cada una dispone de `documento/`, `presentacion/`, `guion-video/` y `evidencias/`.

1. [Entrega 01 — Fundamentos y riesgos](entregas/entrega-01-fundamentos-y-riesgos/README.md): secciones 1, 2 y 3. [Propuesta ejecutiva del Entregable 01](entregas/entrega-01-fundamentos-y-riesgos/PROPUESTA_ENTREGABLE_01.md).
2. [Entrega 02 — Seguridad web](entregas/entrega-02-seguridad-web/README.md): integra el avance previo y desarrolla la sección 4.
3. [Entrega 03 — Seguridad en bases de datos](entregas/entrega-03-seguridad-bases-datos/README.md): integra el avance previo y desarrolla la sección 5.
4. [Entrega 04 — Redes y propuesta final](entregas/entrega-04-redes-y-propuesta-final/README.md): integra el avance previo y desarrolla las secciones 6, 7, 8 y 9.

La estructura sigue la [metodología base para estudiantes](https://github.com/gusfersa/2627-SI-Fernandez-Gustavo/blob/main/guia/INSTRUCCIONES_BASE_ESTUDIANTES.md), adaptada al caso de estudio y los datos de esta estudiante.

## Estado del proyecto

- [x] Datos académicos y caso de estudio definidos.
- [x] Estructura inicial de las cuatro entregas preparada.
- [x] PDF oficial de la Guía de Prácticas #01 guardado en `guia/`.
- [x] Graphify inicializado con grafo, reporte, visualización HTML, wiki y hooks de Git.
- [ ] Análisis académico y desarrollo de actividades pendientes.
- [ ] Evidencias, diagramas, matrices y propuesta final pendientes.
- [ ] Cualquier evaluación técnica pendiente y condicionada a autorización y uso de entornos controlados.

**Fase actual:** configuración base lista para revisión, commit y push a `main`. No se han ejecutado actividades técnicas ni pruebas sobre sistemas del GAD Municipal de Tena. La información institucional interna, el inventario real de activos y la arquitectura tecnológica no se presumen ni se consideran verificados.
