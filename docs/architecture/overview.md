# Architecture overview

## Scope and evidence

This view reflects current source imports, endpoint handlers, and UI composition. It separates runtime data flow from navigation and presentation. It is not a deployment diagram and does not imply that every service module is reachable from every interface.

## 1. Canonical CSV to series

```mermaid
flowchart TD
  A["CSV upload/manual input"] --> B["B04: csv_loader and csv_contract"]
  B --> C{"Load accepted?"}
  C -->|no| D["Structured diagnostics"]
  D --> E["Caller stops; no partial series"]
  C -->|yes| F["B05: isolated_pipeline"]
  F --> G["B03: build_series"]
  G --> H["SeriesBundle with coverage and provenance"]
  I["Streamlit Observatory: analysis_presenter"] --> A
  J["FastAPI v2: datasets and series routes"] --> A
```

The Streamlit presenter calls B04 to load the input and B05 to build series. The API has separate upload/manual endpoints that use B04, an in-memory `SessionStore`, and a series endpoint that invokes B05. B05 invokes B03 only after B04 accepts the source. B03/B05 return series and diagnostics; they do not run B06 or B07.

## 2. Historical research interfaces

```mermaid
flowchart TD
  A["Local panel_casos.parquet"] --> B["Streamlit historical_app"]
  B --> C["Last-value and seasonal baselines"]
  B --> D["SARIMA"]
  B --> E["Legacy alert rules"]
  F["Streamlit platform_app"] --> G["analysis_app: Observatory"]
  F --> H["lab_app: phase and evidence navigation"]
  F --> B
  H -. "opens historical views or explicit demos" .-> B
```

The historical view reads a versioned local panel and uses the legacy model and alert modules. The lab presents recorded sources and evidence. Selecting a phase or navigating to a view is not a data-pipeline dependency and does not train a model by itself.

## 3. FastAPI routes

```mermaid
flowchart TD
  A["API upload/manual routes"] --> B["B04 loader"]
  B --> C["SessionStore in process memory"]
  C --> D["API series route"]
  D --> E["B05 then B03"]
  F["API retrospective endpoint"] --> G["app.retrospective"]
  G --> H["B06 forecast service"]
  G --> I["B10 protocol and rolling-origin evaluation"]
```

FastAPI is a separate process from Streamlit. The B06 path uses the retrospective runner and explicit B10 origins; it is not the automatic continuation of a newly uploaded B04/B05 dataset. Session datasets are temporary and are not used as forecast input.

## 4. B07 boundary

`src/episentinel/services/signal_service.py` defines the B07 service and imports the B03 series contracts plus the historical EARS kernel. The current Streamlit entry points and `api/main.py` do not call `evaluate_signals`. The legacy historical dashboard calls `detection.alertas.tabla_alertas`, which is a different path. B07 must therefore be described as an implemented service module, not as an integrated Observatory/API feature.

## Component inventory

| Component | Source entry | Runtime relationship |
|---|---|---|
| B01/B02 contract and provenance | `csv_contract.py`, `sivigila_adapter.py`, `audit_csv_sources.py` | Source contract and audit; the historical adapter is not the B04 upload parser |
| B03 series | `epidemiological_series.py` | Called by B05 after an accepted load |
| B04 loader | `csv_loader.py` | Called by the Observatory, B05, and API input routes |
| B05 orchestration | `isolated_pipeline.py` | Calls B04, then B03; has no model/UI/storage side effects |
| B06 forecast | `forecast_service.py` | Called by `app.retrospective` for explicit retrospective work; API exposes that runner |
| B07 signals | `signal_service.py` | Implemented module; not currently called by app/API entry points |
| B08 Observatory | `analysis_app.py`, `analysis_presenter.py` | Local UI path for B04/B05 series validation and display |
| Historical Streamlit | `streamlit_app.py`, `historical_app.py` | Reads local panel and calls legacy baselines, SARIMA, and alert rules |
| Lab navigation | `platform_app.py`, `lab_app.py`, `lab_evidence.py` | Composes views and reads recorded evidence; navigation is not model execution |
| FastAPI v2 | `api/main.py`, `api/store.py` | Separate API process; B04/B05 input path, temporary session store, explicit retrospective endpoint |

## Reproducibility boundaries

The repository tracks reports, contracts, tests, and experiment summaries, but not the original source CSVs or local parquet panels. Reproduction requiring them depends on locally held files matching the documented provenance. Existing historic test results have different dates and environments; this documentation update did not rerun them.
