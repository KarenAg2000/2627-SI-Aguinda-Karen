# Propuesta de Trabajo — Entregable No. 1

## Caso de Estudio: GAD Municipal del Cantón Tena (Napo, Ecuador)

> **Estado:** Propuesta lista para revisión y aprobación antes de consolidar los entregables definitivos.  
> **Estudiante:** Karen Jaela Aguinda Grefa — Paralelo B  
> **Docente:** Mgtr. Fernández Sánchez Edwin Gustavo  
> **Fecha de inicio:** 09/12/2026  
> **Alcance de la Entrega 01:** Secciones 1, 2 y 3 de la *Guía de Prácticas #01* (UEA-L-UFPTI-015).  
> **Formato de trabajo:** 100 % en archivos Markdown (`.md`) versionados en el repositorio para revisión continua.

---

## 1. Definición de la Organización y Enfoque Metodológico-Ético

### 1.1 Identificación de la Entidad Seleccionada

| Atributo | Detalle Institucional |
| :--- | :--- |
| **Razón social oficial** | Gobierno Autónomo Descentralizado Municipal del Cantón Tena (GAD Municipal del Cantón Tena) |
| **Naturaleza jurídica** | Entidad pública de gobierno local autónomo (COOTAD) |
| **Ubicación geográfica** | Barrio Central, Calle Juan Montalvo 277 y Abdón Calderón, Tena, Provincia de Napo, Ecuador |
| **Portal web oficial** | https://tena.gob.ec |
| **Portal LOTAIP / Transparencia** | https://tena.gob.ec (Período base de consulta: Noviembre 2026) |
| **Pertinencia académica UEA** | Entidad pública real del entorno amazónico cercano a la Universidad Estatal Amazónica, cumpliendo la orientación oficial de la guía sobre escenarios cercanos con fuentes primarias reales. |

### 1.2 Delimitación Ética y Legal (Enfoque Híbrido Controlado)

Al tratarse de una institución pública real, aplicaremos estrictamente la regla ética de la guía UEA:

1. **Levantamiento documental 100 % pasivo y público (Fuente Primaria):** Toda la caracterización organizacional, estructura de áreas, volumen de personal, inventario preliminar de servicios y trámites se obtiene exclusivamente de fuentes abiertas oficiales (`tena.gob.ec` y matrices de transparencia activa LOTAIP — Noviembre 2026).
2. **Modelado técnico de escritorio (Fuente Secundaria Controlada):** Ante la ausencia de evidencia pública suficiente sobre infraestructura, controles, servidores y bases de datos, estos elementos se definirán como un escenario académico hipotético e imaginado en laboratorio local. El modelo asumirá una **madurez aproximada del 70 %** en implementación y cumplimiento de seguridad, sin describirlo como una medición real del GAD Municipal de Tena.

   Ningún dato interno será obtenido mediante escaneo, prueba activa, consulta técnica de los servidores o interacción intrusiva. Tampoco se afirmará que la infraestructura pública propuesta existe realmente. Quedarán claramente identificados como supuestos la topología, los dispositivos, las políticas, los niveles de continuidad y los controles incluidos en el diagrama y en las matrices.

   El escenario académico deberá considerar una realidad municipal con **pocos canales digitales operativos**, especialmente en cobros como impuestos y tributos. Como consecuencia, una parte de los trámites podrá requerir desplazamiento presencial de los usuarios y el GAD podría mantener procesos combinados entre ventanillas físicas, formularios, documentos en papel y sistemas internos parciales.

---

## 2. Aprovechamiento de Fuentes Primarias (Web Institucional + LOTAIP Noviembre 2026)

El cruce entre `https://tena.gob.ec` y los documentos publicados en Transparencia 2026 (bajo los Artículos 19 y 24 de la LOTAIP vigente, corte Noviembre 2026) da sustento documental real para cada punto del Entregable 01:

| Fuente / Numeral LOTAIP (Noviembre 2026) | Información Pública Extraíble | Apartado de la Entrega 01 que Alimenta |
| :--- | :--- | :--- |
| **Portal Web (`tena.gob.ec`)** | Misión, ubicación, trámites ciudadanos, canales digitales publicados y servicios municipales visibles. Los medios digitales podrán ser limitados y no se asumirá una plataforma integral de pago de impuestos en línea sin comprobación pública. | **1.1, 1.2 y 1.3** (Contexto, usuarios, canales digitales presenciales y aplicaciones web). |
| **Art. 19 Num. 1 — Estructura orgánica funcional** | Organigrama por procesos: Alcaldía/Concejo, Direcciones (Administrativa con Unidad TIC, Financiera, Planificación, Obras Públicas, Seguridad Ciudadana, Ambiente) y órganos adscritos (Registro de la Propiedad). | **1.2 y 1.5** (Áreas/departamentos y distribución lógica en el diagrama tecnológico). |
| **Art. 19 Num. 2 — Base legal y regulaciones** | Ordenanzas, estatuto orgánico por procesos y reglamentos internos vigentes a noviembre de 2026. | **2.2** (Políticas internas y marco regulatorio). |
| **Art. 19 Num. 4 y 5 — Directorio y Distributivo de Personal** | Número de servidores y trabajadores municipales (LOSEP y Código del Trabajo) en noviembre de 2026, cargos, unidades, teléfonos y correos electrónicos publicados. | **1.2** (Número de usuarios internos) y **3.1 / 3.3** (Análisis real de exposición a spear-phishing e ingeniería social por datos públicos). |
| **Art. 19 Num. 7 — Servicios, formularios y trámites** | Catálogo oficial de trámites municipales presenciales y digitales, requisitos y canales de atención. La disponibilidad limitada de cobros y pagos en línea podrá obligar a los usuarios a desplazarse a una ventanilla municipal. | **1.2 y 1.3** (Servicios tecnológicos, atención presencial y información sensible ciudadana). |
| **Art. 19 Num. 8 y 10 — Procesos y rubros tecnológicos** | Procesos institucionales, enlaces de internet/fibra, equipamiento, licenciamiento y servicios contratados de TIC. | **1.2 y 1.3** (Conectividad, infraestructura tecnológica y proveedores). |

---

## 3. Propuesta de Desarrollo Técnico por Sección (Guía UEA)

### Bloque A — Sección 1: Caracterización del Entorno y Activos de Información

1. **Contexto organizacional (1.1 y 1.2):**
   - Documentar la operación del GAD Municipal de Tena atendiendo a la ciudadanía, diferenciando usuarios internos (autoridades, personal administrativo en edificio matriz y personal operativo/adscrito según el distributivo LOTAIP Noviembre 2026) y usuarios externos (ciudadanía, contribuyentes y proveedores).
   - Mapear sistemas publicados y canales hipotéticos de apoyo: portal institucional y transparencia (`tena.gob.ec`), atención presencial, servicios digitales municipales disponibles, gestión documental QUIPUX, correspondencia interna, recaudación o tesorería, avalúos y catastros. Los modelos específicos de cobro en línea no se describirán como reales si no cuentan con evidencia pública.
   - Reconocer que la baja disponibilidad de servicios municipales totalmente digitales puede exigir desplazamiento, atención en ventanilla y entrega física de formularios o comprobantes.

2. **Inventario y clasificación de activos (1.3 y 1.4):**
   - Construir un inventario estructurado de 16 a 18 activos críticos cubriendo las 9 categorías exigidas por la guía (equipos informáticos, servidores, bases de datos, aplicaciones web, sistemas de autenticación, información sensible, redes LAN/Wi-Fi, dispositivos móviles y servicios en la nube/gubernamentales externos).
   - Como no existe verificación técnica pública de estos activos, todos se clasificarán como componentes de un escenario académico hipotético con **70 % de implementación propuesta**. En este modelo, el 30 % restante representará controles parciales, procesos manuales o mejoras pendientes.
   - Evaluar cada activo con una matriz cuantitativa CIA (Confidencialidad, Integridad, Disponibilidad) en escala `1 (Bajo)`, `2 (Medio)`, `3 (Alto)` para obtener su Nivel de Criticidad Global (`Crítico`, `Alto`, `Medio`).

3. **Diagrama general del entorno tecnológico inicial (1.5):**
   - Diseñar el diagrama como el estado académico imaginado de una institución con aproximadamente 70 % de madurez TI: edificio matriz del GAD (áreas administrativas, financieras, catastros y alcaldía), posibles dependencias externas, red LAN, red Wi-Fi administrativa y de atención ciudadana, cuarto o área TIC, salida a internet, servicios web/nube y controles perimetrales representativos.
   - No se incluirán direcciones IP reales, versiones de software, proveedores confirmados ni capacidades técnicas no comprobadas. El diagrama será claramente identificable como escenario hipotético.
   - Se incluirá en **Mermaid** (visible directamente en GitHub) y estará preparado para recreación en Draw.io.

```mermaid
flowchart LR
    C["Ciudadanía"] --> P["Portal institucional y Tena en Línea"]
    P --> T["Trámites publicados y atención presencial"]
    C --> WI["Red Wi-Fi pública"]
    A["Usuarios internos"] --> LAN["LAN administrativa"]
    LAN --> GW["Firewall y controles perimetrales"]
    GW --> TIC["Unidad TIC"]
    TIC --> FIN["Sistema financiero y tributario"]
    TIC --> CAT["Avalúos y catastros"]
    TIC --> DOC["QUIPUX"]
    TIC --> TH["Talento Humano y correo"]
    TIC --> DB["Bases de datos internas"]
    TIC --> COP["Respaldos"]
    TIC --> NET["Internet y fibra"]
    NET --> SRI["Facturación electrónica / SRI"]
    NET --> RP["Registro de la Propiedad"]
    NET --> GOV["Servicios gubernamentales externos"]
```

### Bloque B — Sección 2: Fundamentos, Modelos y Estándares de Seguridad

1. **Conceptos básicos aterrizados al Municipio (2.1):**
   - **Confidencialidad:** Protección de datos personales ciudadanos (LOPDP), fichas socioeconómicas y datos tributarios.
   - **Integridad:** Inalterabilidad de avalúos catastrales, títulos de crédito predial, ordenanzas e inscripciones del Registro de la Propiedad.
   - **Disponibilidad:** Continuidad de ventanillas de recaudación, portal web, facturación electrónica y trámites ciudadanos.
   - **Autenticación y Autorización:** Credenciales individuales y permisos por rol entre cajeros de Tesorería, técnicos de Catastros y administradores TIC.
   - **Trazabilidad y No Repudio:** Bitácoras de auditoría y firma electrónica (`FirmaEC` / archivo `.p12`) en resoluciones administrativas, QUIPUX y comprobantes SRI.
   - **Continuidad de Servicios:** Operación ante cortes eléctricos, caídas de enlace de fibra en zona amazónica o incidentes de malware.

   Estos conceptos se aplicarán al escenario académico de una institución con pocos servicios digitales públicos y con una madurez TI imaginada del 70 %. Los procesos presenciales, los archivos físicos y las gestiones combinadas presenciales/digitales seguirán formando parte de la línea base propuesta.

2. **Alineación con estándares internacionales y normativa nacional (2.2):**
   - **ISO/IEC 27001:2022** (SGSI y gestión de riesgos) e **ISO/IEC 27002:2022** (controles organizacionales, de personas, físicos y tecnológicos).
   - **NIST Cybersecurity Framework (CSF) 2.0** (funciones *Govern, Identify, Protect, Detect, Respond, Recover*).
   - **Valor agregado para entidad pública ecuatoriana:** Articulación directa con el **EGSI** (Esquema Gubernamental de Seguridad de la Información — MINTEL), la **LOPDP** (Ley Orgánica de Protección de Datos Personales) y la **LOTAIP**.

3. **Tabla comparativa de controles (2.4):**

| Control adaptado | Aplicación en el GAD de Tena | Evidencia propuesta |
| :--- | :--- | :--- |
| Inventario y clasificación | Registrar activos, responsables y valoración CIA | Inventario aprobado y revisado |
| Control de acceso y mínimo privilegio | Separar permisos entre Alcaldía, Tesorería, Catastros y TIC | Matriz de roles y revisiones |
| MFA y gestión de identidades | Proteger cuentas administrativas y recuperación | Política y registros de activación |
| Segmentación de red | Separar LAN administrativa, Wi-Fi pública y servidores | Diagrama y reglas documentadas |
| Protección física y climatización | Controlar acceso, energía UPS y temperatura del cuarto TIC | Actas e inspecciones |
| Gestión de parches y vulnerabilidades | Mantener equipos y servicios con actualizaciones autorizadas | Historial y plan de remediación |
| Respaldos offline y recuperación | Conservar copias separadas y probar restauraciones | Bitácoras y pruebas de recuperación |
| Detección y respuesta | Centralizar registros y establecer alertas básicas | Política de logs y escalamiento |
| Protección de datos personales | Clasificar, minimizar y validar publicaciones antes de divulgarlas | Matriz de datos y revisión previa |
| Concienciación contra phishing | Capacitar en correos falsos y manejo seguro de credenciales | Asistencias y simulaciones |

Los controles representan una selección académica para alcanzar o mantener aproximadamente el 70 % de madurez hipotética. No constituyen una descripción de controles ya implementados ni sustituyen una evaluación técnica autorizada.

### Bloque C — Sección 3: Gestión y Análisis Inicial de Riesgos

1. **Metodología y criterio de valoración (3.1):**
   - La propuesta utilizará una metodología semicuantitativa con `Probabilidad (1-5) × Impacto (1-5) = Nivel de Riesgo (1-25)`.
   - Rangos sugeridos: `1-4 Bajo`, `5-9 Moderado`, `10-16 Alto` y `17-25 Crítico`.

2. **Perfiles de atacantes (3.2):**

| Perfil | Caracterización académica |
| :--- | :--- |
| Funcionario negligente | Error humano, mala configuración o incumplimiento accidental |
| Interno malintencionado o exfuncionario | Uso indebido de privilegios vigentes o pendientes de revocar |
| Atacante externo | Acceso no autorizado con interés técnico o económico |
| Ciberdelincuente o ransomware | Secuestro de información, extorsión o interrupción |
| Bot automatizado | Exploración automatizada de servicios web gubernamentales |
| Actor interesado en contrataciones o catastros | Manipulación o acceso indebido a información sensible |
| Oportunista en red Wi-Fi abierta | Intento de captura o fraude desde una conexión pública |

3. **Matriz básica de riesgos y priorización (3.3 y 3.4):**

| ID | Escenario | P | I | Nivel |
| :--- | :--- | ---: | ---: | :--- |
| R01 | Acceso no autorizado a expedientes ciudadanos | 3 | 5 | Alto |
| R02 | Alteración de avalúos o catastros | 3 | 5 | Alto |
| R03 | Compromiso de credenciales administrativas | 4 | 4 | Alto |
| R04 | Ransomware en servidores o estaciones | 3 | 5 | Alto |
| R05 | Fallo de respaldo o restauración | 3 | 5 | Alto |
| R06 | Interrupción del portal o Tena en Línea | 3 | 4 | Alto |
| R07 | Pérdida de conectividad por fibra o energía | 4 | 4 | Alto |
| R08 | Publicación indebida de datos personales | 3 | 5 | Alto |
| R09 | Manipulación de documentos en QUIPUX | 3 | 5 | Alto |
| R10 | Fraude en facturación o tesorería | 3 | 5 | Alto |
| R11 | Ingeniería social dirigida al personal | 4 | 4 | Alto |
| R12 | Fallo de proveedor externo crítico | 3 | 4 | Alto |
| R13 | Acceso compartido o baja tardía | 3 | 4 | Alto |
| R14 | Enlaces LOTAIP rotos o documentos inaccesibles | 3 | 3 | Moderado |

La matriz describe riesgos de un entorno académico imaginado con 70 % de implementación; no representa vulnerabilidades observadas ni hallazgos de seguridad del GAD. La hoja de ruta separará acciones inmediatas para riesgos críticos y altos, seguidas de controles preventivos, correctivos y de monitoreo continuo. Cada tratamiento deberá indicar responsable, plazo, indicador y evidencia de cierre.

---

## 4. Estructura de Archivos Markdown que Generaremos en el Repositorio

```text
entregas/entrega-01-fundamentos-y-riesgos/
├── README.md
├── PROPUESTA_ENTREGABLE_01.md
├── evidencias/
├── documento/
├── presentacion/
└── guion-video/
```

Los archivos `.md` desarrollarán la caracterización, el inventario CIA, la matriz de riesgos, las evidencias públicas, las diapositivas y el guion de exposición sin incluir información sensible real ni credenciales.

---

## 5. Secuencia de Trabajo Propuesta (Pasos Siguientes)

1. **Paso 1 — Verificación de datos LOTAIP Noviembre 2026:** consolidar en `evidencias/fuentes_lotaip_2026.md` los enlaces y datos verificados del portal institucional `tena.gob.ec` y Transparencia Noviembre 2026.
2. **Paso 2 — Construcción de Evidencias Técnicas:** consolidar el inventario CIA, el diagrama general de red/sistemas del GAD de Tena en Mermaid y la matriz de riesgos.
3. **Paso 3 — Redacción del Informe de Avance #01:** integrar la fundamentación teórica y las referencias académicas reales 2022–2026 en formato APA 7ma edición.
4. **Paso 4 — Diapositivas y Guion de Video:** revisar las láminas (`Presentacion_Entrega_01_GAD_Tena.pptx`) y preparar la exposición siguiendo `guion_exposicion_entrega_01.md`.
