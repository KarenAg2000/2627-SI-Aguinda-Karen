# Guion de video — Entrega 01: Fundamentos y riesgos

**Duración objetivo:** 10–12 minutos.

**Formato:** exposición con apoyo de las diapositivas de la entrega.

**Antes de grabar:** completar nombres, docente y fecha. No mostrar datos personales, capturas de sistemas, credenciales ni información institucional no autorizada. Mantener visibles las advertencias de que arquitectura, controles y puntuaciones son preliminares.

## 00:00–00:45 — Diapositiva 1: Presentación

Buenos días/tardes. Presentamos la Entrega 01 de la práctica de Seguridad Informática de la Universidad Estatal Amazónica, correspondiente a fundamentos y riesgos. El caso de estudio es el Gobierno Autónomo Descentralizado Municipal de El Chaco. En este avance cubrimos el entorno y los activos, los fundamentos de seguridad y una identificación preliminar de riesgos.

## 00:45–01:50 — Diapositiva 2: Caso y alcance

Para este ejercicio se nos proporcionó como ubicación 26 de Mayo y calle Quito, en el cantón El Chaco, provincia de Napo. Los servicios digitales declarados son el portal institucional gadmunicipalelchaco.gob.ec, Gestión documental, Correo institucional, Trámites en línea, Control de asistencia, LOTAIP y Rendición de Cuentas.

El alcance no incluye descubrir servicios adicionales ni verificar los indicados. No hemos navegado a Internet, ingresado a plataformas, entrevistado funcionarios ni realizado pruebas. Por eso distinguimos la información del caso de las hipótesis que se proponen para orientar una futura validación.

## 01:50–03:00 — Diapositiva 3: Método y límites

La guía organiza esta primera entrega en tres partes: caracterizar organización y activos; aplicar fundamentos y marcos de referencia; e identificar y priorizar riesgos. Para ordenar los activos usamos confidencialidad, integridad y disponibilidad. Para los riesgos usamos una escala cualitativa de uno a tres para probabilidad e impacto, y multiplicamos ambos valores.

Esta técnica nos sirve para comparar escenarios preliminares, pero no reemplaza datos históricos, entrevistas, inventario institucional o una evaluación profesional. No conocemos la arquitectura, el alojamiento, los proveedores, los controles, el número de usuarios ni los datos específicos que trata cada servicio. Esos puntos permanecen por validar.

## 03:00–04:20 — Diapositiva 4: Servicios y activos

El portal, LOTAIP y Rendición de Cuentas se consideran principalmente desde la integridad de su contenido y la disponibilidad de información pública. Gestión documental, correo y trámites podrían manejar comunicaciones, expedientes o datos proporcionados por usuarios; asignamos alta necesidad de confidencialidad e integridad como hipótesis preventiva. Control de asistencia podría contener registros individuales, por lo que también requiere validar quién accede y cómo se preserva la exactitud.

La palabra “podría” es importante: no hemos visto el contenido de esos sistemas ni confirmamos qué tipos de datos procesan. El inventario anexo debe actualizarse cuando exista información institucional autorizada.

## 04:20–05:30 — Diapositiva 5: Clasificación CIA

Confidencialidad significa impedir que información no pública sea conocida por personas no autorizadas. Integridad busca evitar cambios indebidos y conservar registros exactos. Disponibilidad busca que la información y los servicios puedan usarse cuando se necesitan.

Asignamos valores relativos, no oficiales. Los servicios que potencialmente procesan información administrativa reciben una clasificación más alta de confidencialidad. Los registros y publicaciones requieren proteger su integridad. La disponibilidad se considera importante para la operación y la atención. También señalamos activos de soporte —como identidades, dispositivos, redes, respaldos e instalaciones— que todavía se deben confirmar.

## 05:30–06:35 — Diapositiva 6: Diagrama

Este diagrama es una vista lógica conceptual. Representa de manera general que ciudadanía y personal autorizado podrían relacionarse con los servicios declarados, los cuales dependen de algún tipo de infraestructura y administración. No conocemos si el alojamiento es interno o externo, si hay proveedores, qué sistemas se conectan entre sí ni si comparten bases de datos.

Por lo tanto, las conexiones dibujadas son relaciones que deben validarse y no una topología real del GAD. La intención es ayudar a formular preguntas, no describir una configuración observada.

## 06:35–07:45 — Diapositiva 7: Fundamentos y referencias

Como principios consideramos confidencialidad, integridad, disponibilidad, autenticación, autorización, trazabilidad y recuperación. Se señalan ISO/IEC 27001 y 27002 y el NIST Cybersecurity Framework como referencias que pueden organizar gestión de riesgos y controles.

La referencia a estos marcos no significa que se haya auditado o certificado a la institución. Aquí solo los usamos para estructurar recomendaciones. La elección y aplicación de controles concretos dependerá de las políticas, requisitos y arquitectura que confirme la entidad.

## 07:45–08:50 — Diapositiva 8: Controles a validar

Entre las medidas propuestas están definir responsables de activos y revisar periódicamente permisos; utilizar cuentas individuales y limitar privilegios; proteger y probar respaldos; conservar registros de eventos con acceso restringido; proteger físicamente equipos y medios; y definir responsabilidades con proveedores, si los hubiera.

Estas medidas no son una lista de controles observados. Son preguntas de validación y opciones de tratamiento. Deben revisarse con la institución para determinar pertinencia, prioridad y viabilidad.

## 08:50–10:15 — Diapositiva 9: Riesgos

La matriz registra seis escenarios. Los de mayor prioridad inicial son el acceso no autorizado o exposición de información, la interrupción de servicios, el impacto de malware y la alteración o pérdida de registros. También se incluyen la exposición de comunicaciones y un evento físico que afecte equipos o medios.

Los niveles altos reflejan la combinación hipotética de probabilidad e impacto, no evidencia de que estos eventos hayan ocurrido ni de que existan debilidades. La incertidumbre es alta. La matriz detalla qué condiciones se deben comprobar y propone tratamientos como revisión de accesos, protección de respaldos y continuidad.

## 10:15–11:20 — Diapositiva 10: Próximos pasos y cierre

Como siguientes pasos recomendamos confirmar con responsables autorizados quién es propietario de cada activo, qué información trata, cómo se aloja, qué terceros participan y qué controles ya existen. Luego se puede recalibrar la matriz usando evidencia aprobada y acordar tratamientos.

Toda prueba técnica, captura o acceso requerirá autorización expresa y un alcance definido. Este avance no reporta vulnerabilidades ni incidentes. Su resultado es una línea base para orientar la siguiente fase de manera responsable. Muchas gracias.

