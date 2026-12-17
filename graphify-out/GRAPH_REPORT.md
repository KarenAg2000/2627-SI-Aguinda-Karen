# Graph Report - 2627-SI-Aguinda-Karen  (2026-12-09)

## Corpus Check
- cluster-only mode — file stats not available

## Summary
- 18 nodes · 27 edges · 4 communities (3 shown, 1 thin omitted)
- Extraction: 100% EXTRACTED · 0% INFERRED · 0% AMBIGUOUS
- Token cost: 0 input · 0 output

## Graph Freshness
- Built from commit: `292b997c`
- Run `git rev-parse HEAD` and compare to check if the graph is stale.
- Run `graphify update .` after code changes (no API cost).

## Community Hubs (Navigation)
- Guía de Prácticas #01
- Metodología de cuatro entregas incrementales
- Entrega 01: fundamentos y riesgos
- Seguridad Informática (UEA-L-UFPTI-015)

## God Nodes (most connected - your core abstractions)
1. `Guía de Prácticas #01` - 10 edges
2. `Metodología de cuatro entregas incrementales` - 5 edges
3. `Entrega 01: fundamentos y riesgos` - 5 edges
4. `Entrega 04: redes y propuesta final` - 5 edges
5. `Seguridad Informática (UEA-L-UFPTI-015)` - 4 edges
6. `Entorno organizacional y activos` - 2 edges
7. `Fundamentos, modelos y estándares` - 2 edges
8. `Gestión de amenazas y riesgos` - 2 edges
9. `Presentación final del proyecto` - 2 edges
10. `Propuesta integral de seguridad` - 2 edges

## Surprising Connections (you probably didn't know these)
- `Entrega 01: fundamentos y riesgos` --references--> `Entorno organizacional y activos`  [EXTRACTED]
  entregas/entrega-01-fundamentos-y-riesgos/README.md → guia/Guia_Practicas_01_Seguridad_Informatica.pdf
- `Entrega 01: fundamentos y riesgos` --references--> `Fundamentos, modelos y estándares`  [EXTRACTED]
  entregas/entrega-01-fundamentos-y-riesgos/README.md → guia/Guia_Practicas_01_Seguridad_Informatica.pdf
- `Entrega 01: fundamentos y riesgos` --references--> `Gestión de amenazas y riesgos`  [EXTRACTED]
  entregas/entrega-01-fundamentos-y-riesgos/README.md → guia/Guia_Practicas_01_Seguridad_Informatica.pdf
- `Entrega 04: redes y propuesta final` --references--> `Presentación final del proyecto`  [EXTRACTED]
  entregas/entrega-04-redes-y-propuesta-final/README.md → guia/Guia_Practicas_01_Seguridad_Informatica.pdf
- `Entrega 04: redes y propuesta final` --references--> `Propuesta integral de seguridad`  [EXTRACTED]
  entregas/entrega-04-redes-y-propuesta-final/README.md → guia/Guia_Practicas_01_Seguridad_Informatica.pdf

## Communities (4 total, 1 thin omitted)

### Community 0 - "Guía de Prácticas #01"
Cohesion: 0.53
Nodes (6): Entrega 04: redes y propuesta final, Guía de Prácticas #01, Presentación final del proyecto, Propuesta integral de seguridad, Seguridad LAN e inalámbrica, Tráfico, monitoreo y evidencias

### Community 1 - "Metodología de cuatro entregas incrementales"
Cohesion: 0.40
Nodes (5): Entrega 02: seguridad web, Entrega 03: seguridad en bases de datos, Metodología de cuatro entregas incrementales, Seguridad en bases de datos, Seguridad para sistemas web

### Community 2 - "Entrega 01: fundamentos y riesgos"
Cohesion: 0.50
Nodes (4): Entrega 01: fundamentos y riesgos, Entorno organizacional y activos, Fundamentos, modelos y estándares, Gestión de amenazas y riesgos

## Knowledge Gaps
- **1 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `Metodología de cuatro entregas incrementales` connect `Metodología de cuatro entregas incrementales` to `Guía de Prácticas #01`, `Entrega 01: fundamentos y riesgos`?**
  _High betweenness centrality (0.062) - this node is a cross-community bridge._
- **Why does `Seguridad Informática (UEA-L-UFPTI-015)` connect `Seguridad Informática (UEA-L-UFPTI-015)` to `Metodología de cuatro entregas incrementales`?**
  _High betweenness centrality (0.026) - this node is a cross-community bridge._