# Graph Report - SportsOpsPlatform  (2026-11-30)

## Corpus Check
- Corpus is ~1,243 words - fits in a single context window. You may not need a graph.

## Summary
- 191 nodes · 190 edges · 23 communities (10 shown, 13 thin omitted)
- Extraction: 95% EXTRACTED · 5% INFERRED · 0% AMBIGUOUS · INFERRED: 10 edges (avg confidence: 0.86)
- Token cost: 0 input · 0 output

## Community Hubs (Navigation)
- SportsOps Product Spec
- Tech Stack Dependencies
- Client Package Metadata
- TSConfig App Settings
- TSConfig Node Settings
- Client App and Assets
- Django Server Bootstrap
- Oxlint Config
- NPM Scripts
- Django App Config
- AGENTS Graphify Knowledge
- Testing Strategy
- TSConfig Root
- Docker Compose
- Nginx

## God Nodes (most connected - your core abstractions)
1. `Sports & Activities Management Platform` - 26 edges
2. `compilerOptions` - 18 edges
3. `compilerOptions` - 15 edges
4. `Three-tier web architecture` - 13 edges
5. `scripts` - 5 edges
6. `Django` - 5 edges
7. `react` - 4 edges
8. `Layered testing strategy` - 4 edges
9. `PostgreSQL` - 4 edges
10. `rules` - 3 edges

## Surprising Connections (you probably didn't know these)
- `Django 6.1.3` --semantically_similar_to--> `Django`  [INFERRED] [semantically similar]
  server/requirements.txt → main.pdf
- `djangorestframework 3.18.3` --semantically_similar_to--> `Django REST Framework`  [INFERRED] [semantically similar]
  server/requirements.txt → main.pdf
- `psycopg 3.3.9` --semantically_similar_to--> `PostgreSQL`  [INFERRED] [semantically similar]
  server/requirements.txt → main.pdf
- `psycopg2-binary 2.9.13` --semantically_similar_to--> `PostgreSQL`  [INFERRED] [semantically similar]
  server/requirements.txt → main.pdf
- `Sports and Activities Management (README title)` --semantically_similar_to--> `Sports & Activities Management Platform`  [INFERRED] [semantically similar]
  README.md → main.pdf

## Import Cycles
- None detected.

## Hyperedges (group relationships)
- **Three-tier technology stack** — sportsopsplatform_main_react, sportsopsplatform_main_django, sportsopsplatform_main_django_rest_framework, sportsopsplatform_main_postgresql, sportsopsplatform_main_redis, sportsopsplatform_main_s3_object_store [INFERRED 0.90]
- **Platform core abstractions** — sportsopsplatform_main_platform, sportsopsplatform_main_data_model_core, sportsopsplatform_main_cross_cutting_modules, sportsopsplatform_main_activity_abstraction, sportsopsplatform_main_multi_tenant_institution_id [INFERRED 0.85]
- **Testing stack** — sportsopsplatform_main_testing_strategy, sportsopsplatform_main_pytest, sportsopsplatform_main_vitest, sportsopsplatform_main_playwright [INFERRED 0.85]

## Communities (23 total, 13 thin omitted)

### Community 0 - "SportsOps Product Spec"
Cohesion: 0.06
Nodes (32): Constraint-satisfaction venue scheduling, Cross-cutting modules (notifications, reports, analytics, permissions), Data collection (interviews, artefact review, usability testing), Core data model (Institution, Activity, Event), Eight development phases, Expected project outputs, Feasibility study (technical, economic, operational), Inventory management (assets, condition, history) (+24 more)

### Community 1 - "Tech Stack Dependencies"
Cohesion: 0.09
Nodes (23): React root mount point (index.html), asgiref 3.13.0, Django 6.1.3, django-cors-headers 4.9.0, django-environ 0.14.0, djangorestframework 3.18.3, psycopg 3.3.9, psycopg2-binary 2.9.13 (+15 more)

### Community 2 - "Client Package Metadata"
Cohesion: 0.12
Nodes (21): @tailwindcss/vite@^4.3.5, devDependencies, oxlint@^1.90.0, @types/node@^24.19.2, @types/react@^19.3.0, @types/react-dom@^19.3.0, typescript@~7.0.2, vite@^8.3.6 (+13 more)

### Community 3 - "TSConfig App Settings"
Cohesion: 0.10
Nodes (19): compilerOptions, allowArbitraryExtensions, allowImportingTsExtensions, erasableSyntaxOnly, jsx, lib, module, moduleDetection (+11 more)

### Community 4 - "TSConfig Node Settings"
Cohesion: 0.12
Nodes (16): compilerOptions, allowImportingTsExtensions, erasableSyntaxOnly, lib, module, moduleDetection, noEmit, noFallthroughCasesInSwitch (+8 more)

### Community 5 - "Client App and Assets"
Cohesion: 0.16
Nodes (8): dependencies, react@^19.3.1, react-dom@^19.3.1, tailwindcss@^4.3.5, App(), react, react-dom, tailwindcss

### Community 7 - "Oxlint Config"
Cohesion: 0.33
Nodes (5): plugins, rules, react/only-export-components, react/rules-of-hooks, $schema

### Community 8 - "NPM Scripts"
Cohesion: 0.40
Nodes (5): scripts, build, dev, lint, preview

### Community 11 - "AGENTS Graphify Knowledge"
Cohesion: 0.50
Nodes (4): Community structure, God nodes, graphify (knowledge graph tool), graphify-out project knowledge graph

### Community 12 - "Testing Strategy"
Cohesion: 0.50
Nodes (4): Playwright, pytest / pytest-django, Layered testing strategy, Vitest

## Knowledge Gaps
- **48 isolated node(s):** `graphify (knowledge graph tool)`, `God nodes`, `Community structure`, `Sports and Activities Management (README title)`, `React root mount point (index.html)` (+43 more)
  These have ≤1 connection - possible missing edges or undocumented components. (Counts symbols only; 124 node(s) total have ≤1 connection when file, concept and rationale nodes are included.)
- **13 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `Sports & Activities Management Platform` connect `SportsOps Product Spec` to `Tech Stack Dependencies`, `Testing Strategy`?**
  _High betweenness centrality (0.090) - this node is a cross-community bridge._
- **What connects `graphify (knowledge graph tool)`, `God nodes`, `Community structure` to the rest of the system?**
  _48 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Should `SportsOps Product Spec` be split into smaller, more focused modules?**
  _Cohesion score 0.05873015873015873 - nodes in this community are weakly interconnected._
- **Why does `Three-tier web architecture` connect `Tech Stack Dependencies` to `SportsOps Product Spec`?**
  _High betweenness centrality (0.061) - this node is a cross-community bridge._
- **Should `Tech Stack Dependencies` be split into smaller, more focused modules?**
  _Cohesion score 0.08695652173913043 - nodes in this community are weakly interconnected._
- **Should `Client Package Metadata` be split into smaller, more focused modules?**
  _Cohesion score 0.1225296442687747 - nodes in this community are weakly interconnected._
- **Should `TSConfig App Settings` be split into smaller, more focused modules?**
  _Cohesion score 0.1 - nodes in this community are weakly interconnected._