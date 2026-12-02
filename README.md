# EpiSentinel AI

An academic epidemiological data engineering and predictive analytics project for dengue surveillance in Colombia. The repository combines source contracts, provenance audits, time-series preparation, retrospective modeling, alert services, a local demonstration platform, and an API.

> **Scientific boundary:** this project is a research and software prototype. It does not establish clinical effectiveness, validated outbreak detection, or general predictive superiority. Historical results and component maturity vary; consult the dated evidence and limitations in `docs/`.

![EpiSentinel AI portfolio cover](assets/portfolio/cover.svg)

## Project status

The repository has progressed beyond its initial skeleton. Current `main` contains the B01/B02 CSV contract and audit, B03 series construction, B04 loader, B05 isolated pipeline, B06 forecast service, B07 signal service, B08 data observatory, Streamlit experiences, and a FastAPI service. Use [the current project state](docs/ESTADO_DEL_PROYECTO.md) and [I2 platform record](docs/PLATAFORMA_I2.md) for the authoritative status by increment.

The platform presents historical experiments, source validation, and analytical demonstrations. A visible phase or chart is not evidence that an experiment was rerun or that a model is ready for an operational health decision.

## Architecture

The following diagram summarizes the current code boundaries. It is not a deployment diagram; no production health service is implied.

```mermaid
flowchart LR
  A["SIVIGILA CSV sources"] --> B["B01/B02 contracts and provenance audit"]
  B --> C["B04 loader"]
  C --> D["B05 isolated pipeline"]
  D --> E["B03 series and calendar contracts"]
  E --> F["B06 retrospective forecasts"]
  E --> G["B07 period-level signals"]
  D --> H["B08 observatory and local demonstrations"]
  F --> I["Streamlit research UI"]
  G --> I
  H --> I
  I --> J["FastAPI v2: explicit API surface"]
```

See [architecture and data-quality flow](docs/architecture/overview.md) for component responsibilities and limitations.

## Data and reported audit

The tracked ingestion report records the following historical source audit:

| Measure | Recorded value |
|---|---:|
| Raw CSV records | 223,651 |
| Records for unrelated event codes | 22 |
| Records after unrelated event exclusion | 223,629 |
| Additional invalid records | 4,546 |
| Records accepted for the historical panel | 219,083 |
| Valid municipalities in that report | 1,124 |
| Period covered | 2007–2022 |
| Explicit week-53 records | 696 |

These figures describe a specific historical audit, not an assertion that the current portal export will reproduce the same bytes or counts. The source files are not tracked in Git. See [B02 provenance limitations](docs/PROCEDENCIA_B02.md) and [the CSV contract](docs/CONTRATO_CSV.md).

The newer CSV contract keeps event codes separate, preserves explicit zero versus missing observations, checks row keys, and blocks invalid files. Legacy analytical panels still have separately documented rules; do not transfer their assumptions into newer input paths.

## Modeling and analytics

Implemented components include seasonal and last-value baselines, SARIMA services, temporal evaluation utilities, endemic-channel and EARS-style signal rules, and platform views. The project documents historical experiments and method-specific input restrictions.

The available metrics and historical forecasts are conditional on the dataset, split, series selection, and code revision used for each run. They are not a clinical validation set. Week 53 handling, the legacy 52-position grid, territorial eligibility, missingness, and outbreak labels have known methodological limitations or open decisions.

## Engineering decisions

- Keep ingestion, canonical contracts, epidemiological series, forecasting, and signal evaluation behind explicit module boundaries.
- Reject or block invalid source input instead of silently admitting partial files.
- Keep event types and missingness explicit in the newer contracts.
- Preserve historical pipeline behavior separately from conservative newer ingestion paths.
- Use temporal evaluation utilities; do not infer an unbiased estimate of future performance from all historical demonstrations.
- Treat the interface as a presentation layer for evidence and limitations, not as proof of model maturity.

See [ADR 0001](docs/architecture/adr/0001-contract-first-research-pipeline.md), [technical decisions](docs/DECISIONES_TECNICAS.md), and the detailed contracts under `docs/`.

## Run locally

Requirements: Python 3.10+. Install only the extras needed for the selected component.

```bash
python -m venv .venv
# Windows PowerShell: .\.venv\Scripts\Activate.ps1
# macOS/Linux:
source .venv/bin/activate
python -m pip install -e ".[dev,app,api]"
python -m pytest -q
```

The current tree also supports running the main local platform on port 8504:

```powershell
.\.venv\Scripts\python.exe -B -m streamlit run app/platform_app.py --server.address 127.0.0.1 --server.port 8504 --server.headless true --browser.gatherUsageStats false
```

The repository's test suite and platform require additional packages according to the selected extras. A local run may also require source data or ignored derived files; review the specific script documentation before running data-writing commands. This documentation branch has not rerun the suite or regenerated datasets, reports, forecasts, or dashboards.

## Repository map

| Path | Purpose |
|---|---|
| `src/episentinel/data/` | CSV contracts, adapters, loader, series and synthetic data |
| `src/episentinel/services/` | Isolated pipeline, forecast result/service, signal service |
| `src/episentinel/models/` | SARIMA implementation |
| `src/episentinel/baselines/` | Baseline and endemic-channel methods |
| `src/episentinel/detection/` | Legacy alert rules |
| `src/episentinel/evaluation/` | Temporal protocol, metrics, rolling origin, selection |
| `api/` | FastAPI application and schemas |
| `app/` | Streamlit platform, demos, and presenters |
| `scripts/` | Audit, build, preflight, benchmark, and evaluation utilities |
| `tests/` | Unit and integration-contract tests |
| `docs/` | Provenance, contracts, decisions, evidence, and limitations |

## Limitations and responsible interpretation

- Results are retrospective, version-specific, and based on aggregated public surveillance records.
- The data and methodology do not establish clinical effectiveness or validated outbreak detection.
- Some historical panels combine dengue codes 210 and 220, fold week 53 into a 52-position grid, and fill some missing positions with zero; those choices can distort interpretation.
- Territory selection can use information from the full historical period in legacy experiments, limiting claims of unbiased generalization.
- Provenance records source identity and reported download date, but exact byte-for-byte recovery from the current portal export is not guaranteed.
- Data files, personal download history, credentials, and local outputs are not included in the repository.
- Prophet is listed as an optional dependency; do not describe it as implemented without checking the current source tree.
- Do not use outputs for patient-level or operational decisions.

## Team and portfolio material

Academic project — Universidad Popular del Cesar. Team DKK: Diland López, Kevin Noriega, and Kerin Maestre.

See [PORTFOLIO.md](PORTFOLIO.md) for professional descriptions, CV bullets, evidence-backed results, contribution boundaries, and interview prompts.

## Source attribution

The repository documents the SIVIGILA data source as the Colombian National Institute of Health dataset `4hyg-wa9d`. Check the current source metadata and license before reuse; consult [B02 provenance](docs/PROCEDENCIA_B02.md). The repository does not include the source CSV files.
