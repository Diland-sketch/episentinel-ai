# Architecture overview

## Scope

This document maps modules found in the current repository tree. It describes a local research platform and Python services, not a deployed public-health system.

## Component flow

```mermaid
flowchart LR
  A["SIVIGILA CSV"] --> B["B01/B02 contract and source audit"]
  B --> C["B04 canonical and historical readers"]
  C --> D["B05 isolated orchestration"]
  D --> E["B03 series construction"]
  E --> F["B06 forecasts"]
  E --> G["B07 period-level signals"]
  D --> H["B08 and historical demos"]
  F --> I["Streamlit platform"]
  G --> I
  H --> I
  I --> J["FastAPI v2"]
```

The diagram shows module relationships documented in source and project notes. The data flow is conditional: B05 invokes B03 after B04 accepts input; forecasting and signals are separate services and are not automatically connected to every UI or ingestion path.

## Data quality and provenance

```mermaid
flowchart TD
  A["Source file bytes"] --> B["Contract and schema checks"]
  B --> C{"File blocked?"}
  C -->|yes| D["Return diagnostics; do not publish partial data"]
  C -->|no| E["Parsed records and source hash"]
  E --> F["Territory and event interpretation"]
  F --> G["Series with explicit calendar metadata"]
  G --> H["Retrospective analysis services"]
```

The source audit and parser contracts are not equivalent to epidemiological approval. Municipal candidates do not prove a valid DIVIPOLA code unless checked against an appropriate versioned catalog. Week-53 semantics, missing weeks, event comparability, and historical revisions are separately documented limitations.

## Layer responsibilities

| Component | Responsibility | Boundary |
|---|---|---|
| B01/B02 | Canonical CSV contract, historical adapter, source audit and provenance | Does not approve epidemiological assumptions |
| B03 | Territory, event, period-grid and series construction | Explicit calendar metadata; no silent conversion of absence to zero in the new contract |
| B04 | Read and validate CSV inputs | Blocks invalid files; does not expose accepted input as a clinical conclusion |
| B05 | Orchestrate B04 then B03 | No storage, download, UI, model, or alert side effects in its documented contract |
| B06 | Forecast service over validated input series | Retrospective estimation, not outbreak confirmation |
| B07 | Period-level signals with explicit `not_evaluable` states | Rules and thresholds are not validated outbreak definitions |
| B08 / demos | Local observatory and historical research experiences | Local demonstrations do not imply production monitoring |
| API and Streamlit | Expose and present selected functionality | Not a production deployment or medical decision service |

## Reproducibility and evidence

The repository stores reports, experiment summaries, contracts, tests, and platform documentation. Raw source files and user-generated local outputs are intentionally absent. The README points to `docs/ESTADO_DEL_PROYECTO.md`, `docs/PROCEDENCIA_B02.md`, and the B04–B07 contracts as authoritative per-increment detail.

The documentation update did not install dependencies, run tests, or rebuild panels, forecasts, reports, or visualizations. Historical validation claims retain their original dates and context.
