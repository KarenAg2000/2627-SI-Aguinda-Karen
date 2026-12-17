# 01. Caracterización del GAD Municipal de Tena

## 1. Propósito y alcance

Este documento desarrolla la caracterización organizacional y del entorno de la sección 1 de la Guía de Prácticas #01, y fija el contexto para el inventario de activos y la matriz de riesgos de las secciones 2 y 3. El caso de estudio es el Gobierno Autónomo Descentralizado Municipal del Cantón Tena, provincia de Napo, Ecuador.

La investigación se limita a información institucional publicada y fuentes oficiales consultables sin autenticación. El período base para revisar Transparencia (LOTAIP) es **noviembre de 2026**, último mes vencido al inicio del proyecto el 09/12/2026; las páginas se consultaron el **9 de diciembre de 2026**. No se realizaron escaneos, pruebas de seguridad, inicio de sesión, envío de formularios, consultas transaccionales ni interacción con sistemas municipales o de terceros.

Las observaciones describen lo que la institución publica; no prueban la arquitectura, los controles, el volumen de usuarios, las bases de datos ni el estado de seguridad de sus sistemas. Las inferencias se identifican como supuestos académicos y deberán validarse únicamente con autorización y documentación institucional.

## 2. Contexto institucional

El GAD Municipal de Tena es la entidad pública local que presta servicios y ejerce competencias municipales en el cantón. Su sitio institucional publica información organizacional, noticias, transparencia y accesos a servicios digitales. La página institucional de la Dirección de Tránsito describe atribuciones relacionadas con la gestión del tránsito y el transporte terrestre; se utiliza como referencia funcional, no como evidencia de la configuración tecnológica de esa Dirección.

La institución publica un **Estatuto Orgánico de Procesos**, fechado en agosto de 2025, como PDF accesible desde su sitio. El lector disponible no permitió extraer su texto de forma legible; por ello, el documento se registra como fuente organizacional, pero no se atribuyen nombres de unidades, flujos internos ni responsables de sistemas. La autoridad, las unidades responsables y la asignación de responsabilidades de seguridad deberán verificarse en el texto vigente del Estatuto y en normativa institucional aplicable antes de convertirlas en un plan de implementación.

### Actores y personas interesadas

| Grupo | Relación con el caso | Evidencia / límite |
|---|---|---|
| Habitantes y personas usuarias de servicios municipales | Potenciales consultantes o solicitantes de trámites | Categoría inferida por la naturaleza de los servicios publicados; no equivale a un conteo de usuarios o cuentas |
| Contribuyentes y titulares de trámites | Posibles interesados en facturación, movilidad u otros servicios | Las categorías y datos concretos tratados por cada plataforma no se confirmaron |
| Servidores municipales | Potenciales usuarios de herramientas de gestión institucional | QUIPUX aparece como “Gestión Documental” en el sitio institucional; no se verificaron roles ni permisos |
| Proveedores o entidades que operan plataformas enlazadas | Posibles dependencias de servicio | Se observan enlaces a dominios externos; no se examinaron contratos, alojamiento, integraciones ni responsabilidades |
| Autoridades y ciudadanía | Interesadas en transparencia y continuidad de servicios | La página institucional remite al portal de transparencia de la Defensoría del Pueblo |

## 3. Servicios e interfaces digitales identificados

La tabla documenta enlaces visibles en páginas oficiales. “Identificado” significa que se observó el enlace o la descripción pública, no que se haya utilizado o probado el servicio.

| Servicio o interfaz | Observación documental | Datos o procesos que podrían estar relacionados | Estado de verificación |
|---|---|---|---|
| Sitio institucional | Publica información institucional, noticias, accesos a servicios y enlaces de transparencia | Contenidos, avisos y documentos publicados | Enlace y contenido público observados; tecnología interna y controles desconocidos |
| Tena en Línea / Portal al Ciudadano | Enlace institucional a `https://tenaenlinea.tena.gob.ec/`; la interfaz consultada presenta una página tipo portal | Potenciales solicitudes y datos de trámites; no se presume qué funciones están activas | Solo se consultó la presentación pública; no se inició sesión ni se usaron formularios |
| QUIPUX — Gestión Documental | El sitio institucional incluye un acceso titulado “QUIPUX — Gestión Documental” dirigido a `https://quipux.tena.gob.ec/` | Documentos y comunicaciones institucionales, potencialmente con datos personales o información de acceso restringido | Se verificó el enlace y su rótulo institucional; no se accedió a la aplicación ni se verificaron sus datos |
| Facturación Electrónica | El sitio institucional enlaza un servicio en `https://plataformamunicipal.ame.gob.ec/Servicios_FacturacionElectronica.html` | Posibles comprobantes e información de contribuyentes | Enlace observado; no se inició sesión, consultó comprobantes ni verificó integración o proveedor |
| Tránsito | La página municipal de la Dirección de Tránsito describe atribuciones y servicios del área; la portada institucional enlaza además una consulta externa de movilidad | Procesos y registros vinculados a movilidad, matriculación y revisión vehicular, según la descripción institucional | Se consultó información descriptiva; no se accedió a la aplicación enlazada ni se comprobó su operación |
| Transparencia institucional | La página “Transparencia 2026” enlaza al portal de la Defensoría del Pueblo (entidad 963) y presenta secciones mensuales | Información pública y materiales de transparencia activa y pasiva | Se revisó la página y la existencia de enlaces; algunos archivos no fueron accesibles al comprobarlos |

El inventario de activos [02](02_inventario_activos_criticos.md) registra las clases de información y servicios que podrían estar involucrados. Los datos personales concretos, las bases de datos, los proveedores, las ubicaciones de alojamiento y las integraciones permanecen **no verificados**.

## 4. Vista conceptual del entorno

El siguiente esquema representa una relación funcional hipotética para orientar el análisis. **No es un diagrama de arquitectura, red, integración ni flujo de datos verificado del GAD.**

```mermaid
flowchart LR
    C[Ciudadanía y personas usuarias]
    W[Sitio institucional y enlaces públicos]
    P[Procesos municipales<br/>por confirmar]
    X[Servicios digitales enlazados<br/>Tena en Línea, QUIPUX,<br/>Facturación y Tránsito]
    T[Publicación de transparencia]
    D[Portal de transparencia DPE]

    C --> W
    W --> X
    X -. posible gestión del trámite .-> P
    W --> T
    T --> D
```

La presencia de enlaces externos implica una **dependencia potencial** que debe aclararse con la institución; no demuestra que exista integración técnica ni que el tercero procese datos por cuenta del GAD.

## 5. Fundamentos, legislación y marcos de referencia

La aplicación concreta de cada norma debe confirmarse contra su texto vigente, su ámbito y las competencias institucionales. Esta síntesis es académica y no sustituye asesoría jurídica.

| Referencia | Relevancia para el caso | Aplicación en esta práctica |
|---|---|---|
| Ley Orgánica de Protección de Datos Personales (LOPDP) y normativa conexa | Orienta el tratamiento lícito, transparente y seguro de datos personales, así como la protección de los derechos de sus titulares | Tratar como sensibles a protección las categorías de datos personales que podrían aparecer en trámites, documentos o facturación; no se recopilaron datos reales |
| Ley Orgánica de Transparencia y Acceso a la Información Pública (LOTAIP) y normativa técnica vigente | Enmarca la publicación de información pública y la atención de solicitudes de acceso | Distinguir transparencia de publicación indiscriminada: valorar la revisión de datos personales y otra información protegida antes de divulgar documentos |
| Esquema Gubernamental de Seguridad de la Información (EGSI), versión 3 | Referencia gubernamental para organizar la gestión de seguridad de la información en instituciones públicas; MINTEL publicó información institucional sobre su versión 3 | Se utiliza como guía técnica para proponer gobierno, gestión de riesgos, protección, continuidad y mejora. La obligación y el instrumento vigente deben verificarse formalmente |
| ISO/IEC 27001:2022 e ISO/IEC 27002:2022 | Sistemas de gestión de seguridad de la información y controles de referencia | Referencias para estructurar el tratamiento; no se afirma certificación ni conformidad del GAD |
| NIST SP 800-30 Rev. 1 y NIST SP 800-53 Rev. 5 | Guía para evaluación de riesgos y catálogo de controles de seguridad y privacidad | Apoyan el lenguaje de escenarios, impacto, probabilidad y controles; son referencias técnicas, no legislación ecuatoriana |

### Principios aplicados

- **Confidencialidad:** limitar el acceso y la divulgación a lo autorizado, especialmente cuando haya datos personales o información protegida.
- **Integridad:** procurar que los registros, decisiones y publicaciones sean completos, exactos y trazables.
- **Disponibilidad:** mantener los servicios y la información necesarios para atender funciones públicas, con recuperación planificada.
- **Mínimo privilegio y necesidad:** conceder solo los accesos requeridos para cada función.
- **Privacidad y transparencia compatibles:** publicar información exigible sin revelar datos personales o contenidos sujetos a reserva.
- **Gestión de riesgos y mejora:** identificar escenarios, priorizar controles y revisar el riesgo residual.

## 6. Nota de disponibilidad de Transparencia 2026

El período de consulta documental se fija **exclusivamente en noviembre de 2026**, último mes vencido al inicio del proyecto el 09/12/2026. La página institucional “Transparencia 2026” fue modificada el 2 de diciembre de 2026, según sus metadatos públicos; esta fecha corresponde a los metadatos de la página, no al período consultado. El sitio enlaza al portal de la Defensoría del Pueblo para transparencia activa, focalizada y colaborativa.

La sección de noviembre presenta enlaces CSV bajo una ruta que corresponde a `08-agosto`; los enlaces comprobados para el conjunto de datos y metadatos devolvieron **HTTP 404**. La sección de octubre también muestra una ruta con directorio `07-julio` y una carpeta `transparencia-pasiva` duplicada. Por ello, **no se pudo confirmar la disponibilidad efectiva de los conjuntos de datos de transparencia pasiva de noviembre mediante los enlaces publicados**. La existencia de una etiqueta o hipervínculo no equivale a un documento accesible ni permite concluir que el documento no exista por otra vía.

La página pública del Comité de Transparencia, modificada el 2 de diciembre, enumera actas y convocatorias hasta el número 010 e informes mensuales de enero a octubre. **No se observó un informe mensual de noviembre**, por lo que octubre es el mes más reciente listado en esa sección al corte. Algunas entradas enumeradas no contienen un vínculo directo. Esta constatación se limita al contenido visible de la página y no afirma que no existan documentos internos o publicados en otra ubicación.

## 7. Conclusión de caracterización

El GAD Municipal de Tena mantiene una presencia institucional con enlaces públicos a canales de información y servicios digitales relacionados con atención ciudadana, gestión documental, facturación, tránsito y transparencia. Estos canales constituyen un punto de partida suficiente para un análisis de riesgos académico basado en escenarios, pero no permiten describir la arquitectura ni valorar la eficacia de controles reales.

La siguiente fase registra clases de activos y valoraciones CIA preliminares. La matriz de riesgos deberá leerse como una **priorización hipotética**, no como una auditoría, hallazgo técnico, diagnóstico de vulnerabilidad ni afirmación de incidente.

## Fuentes de apoyo

El registro de URL, fechas, verificación y limitaciones está en [fuentes_lotaip_2026.md](../evidencias/fuentes_lotaip_2026.md). En particular, se utilizaron el sitio institucional, sus páginas de Transparencia, Comité, Estatuto y Dirección de Tránsito, y las referencias oficiales a legislación y marcos técnicos allí anotadas.
