# Graph Report - 2627-SI-Aguinda-Karen  (2026-12-09)

## Corpus Check
- cluster-only mode — file stats not available

## Summary
- 11 nodes · 22 edges · 3 communities
- Extraction: 0% EXTRACTED · 100% INFERRED · 0% AMBIGUOUS · INFERRED: 22 edges (avg confidence: 1.0)
- Token cost: 0 input · 0 output

## Community Hubs (Navigation)
- Community 0
- Community 1
- Community 2

## God Nodes (most connected - your core abstractions)
1. `Guía de Prácticas #01` - 9 edges
2. `Gestión de riesgos` - 5 edges
3. `Propuesta integral de seguridad` - 5 edges
4. `Tráfico, monitoreo y evidencias` - 4 edges
5. `Seguridad LAN e inalámbrica` - 4 edges
6. `Seguridad para sistemas web` - 4 edges
7. `Seguridad en bases de datos` - 3 edges
8. `Entorno organizacional y activos` - 3 edges
9. `Límite ético y de autorización` - 3 edges
10. `Fundamentos, modelos y estándares` - 2 edges

## Surprising Connections (you probably didn't know these)
- `Seguridad en bases de datos` --contribuye-a--> `Propuesta integral de seguridad`  [INFERRED]
  guia/Guia_Practicas_01_Seguridad_Informatica.pdf → guia/Guia_Practicas_01_Seguridad_Informatica.pdf  _Bridges community 0 → community 2_
- `Gestión de riesgos` --orienta-controles-de--> `Seguridad LAN e inalámbrica`  [INFERRED]
  guia/Guia_Practicas_01_Seguridad_Informatica.pdf → guia/Guia_Practicas_01_Seguridad_Informatica.pdf  _Bridges community 0 → community 1_
- `Tráfico, monitoreo y evidencias` --aporta-evidencias-a--> `Propuesta integral de seguridad`  [INFERRED]
  guia/Guia_Practicas_01_Seguridad_Informatica.pdf → guia/Guia_Practicas_01_Seguridad_Informatica.pdf  _Bridges community 1 → community 2_

## Communities (3 total, 0 thin omitted)

### Community 0 - "Community 0"
Cohesion: 0.70
Nodes (5): Entorno organizacional y activos, Fundamentos, modelos y estándares, Gestión de riesgos, Guía de Prácticas #01, Seguridad en bases de datos

### Community 1 - "Community 1"
Cohesion: 1.00
Nodes (3): Límite ético y de autorización, Seguridad LAN e inalámbrica, Tráfico, monitoreo y evidencias

### Community 2 - "Community 2"
Cohesion: 0.67
Nodes (3): Informe y presentación final, Propuesta integral de seguridad, Seguridad para sistemas web

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `Guía de Prácticas #01` connect `Community 0` to `Community 1`, `Community 2`?**
  _High betweenness centrality (0.455) - this node is a cross-community bridge._
- **Are the 9 inferred relationships involving `Guía de Prácticas #01` (e.g. with `Entorno organizacional y activos` and `Fundamentos, modelos y estándares`) actually correct?**
  _`Guía de Prácticas #01` has 9 INFERRED edges - model-reasoned connections that need verification._
- **Why does `Propuesta integral de seguridad` connect `Community 2` to `Community 0`, `Community 1`?**
  _High betweenness centrality (0.074) - this node is a cross-community bridge._
- **Are the 5 inferred relationships involving `Gestión de riesgos` (e.g. with `Entorno organizacional y activos` and `Seguridad en bases de datos`) actually correct?**
  _`Gestión de riesgos` has 5 INFERRED edges - model-reasoned connections that need verification._
- **Why does `Gestión de riesgos` connect `Community 0` to `Community 1`, `Community 2`?**
  _High betweenness centrality (0.074) - this node is a cross-community bridge._
- **Are the 5 inferred relationships involving `Propuesta integral de seguridad` (e.g. with `Guía de Prácticas #01` and `Informe y presentación final`) actually correct?**
  _`Propuesta integral de seguridad` has 5 INFERRED edges - model-reasoned connections that need verification._
- **Are the 4 inferred relationships involving `Tráfico, monitoreo y evidencias` (e.g. with `Guía de Prácticas #01` and `Límite ético y de autorización`) actually correct?**
  _`Tráfico, monitoreo y evidencias` has 4 INFERRED edges - model-reasoned connections that need verification._