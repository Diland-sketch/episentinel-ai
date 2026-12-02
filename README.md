# EpiSentinel AI

**Epidemiological data engineering and predictive research with Python.**

![EpiSentinel AI portfolio cover](assets/portfolio/cover.svg)

[Download the 2× high-resolution LinkedIn cover](assets/portfolio/cover-linkedin-2x.png)

## Project snapshot

A team-built platform for auditing and analyzing aggregated SIVIGILA dengue records. The repository combines CSV contracts and provenance checks, validated series construction, retrospective forecast services, an evidence-oriented Streamlit platform, and a separate FastAPI interface.

| Historical source audit | Recorded result |
|---|---:|
| Raw records read | 223,651 |
| Unrelated event-code records | 22 |
| Additional invalid records | 4,546 |
| Records accepted for the historical panel | 219,083 |
| Municipalities in the accepted report | 1,124 |
| Period covered | 2007–2022 |

These figures come from the tracked audit report and refer to the historical source files used by the team. The source CSVs are not in Git; a current portal export may not reproduce the same bytes or counts.

## Problem and solution

The project addresses the difficulty of turning heterogeneous epidemiological CSVs into auditable time-series analyses without hiding parsing decisions, missing data, or source changes.

The newer path uses explicit input contracts, source hashes, structured diagnostics, event and territory checks, calendar metadata, and a series-building boundary. Separate legacy experiments and interfaces remain identifiable so their historical assumptions are not silently applied to new data.

## Architecture

The repository has distinct execution paths. [Architecture diagrams and module boundaries](docs/architecture/overview.md) are based on imports and route handlers in the current code.

### New CSV and series path

```mermaid
flowchart TD
  A["CSV entered in Streamlit Observatory"] --> B["B04 canonical loader"]
  B --> C{"Accepted?"}
  C -->|no| D["Show diagnostics; no partial series"]
  C -->|yes| E["B05 isolated pipeline"]
  E --> F["B03 series builder"]
  F --> G["SeriesBundle: coverage and provenance"]
  H["FastAPI v2 upload/manual routes"] --> I["B04 loader"]
  I --> J["In-memory SessionStore"]
  J --> K["FastAPI series route: B05 then B03"]
```

This path constructs and displays series. It does not automatically run B06 forecasts or B07 signals.

### Historical research and API path

```mermaid
flowchart TD
  A["Versioned local panel"] --> B["Streamlit historical views"]
  B --> C["Baselines and SARIMA"]
  B --> D["Legacy alert rules"]
  E["FastAPI retrospective endpoint"] --> F["app.retrospective"]
  F --> G["B06 forecast service"]
  F --> H["B10 temporal evaluation"]
  I["B07 signal service: standalone module; not wired to app/API"]
```

The Streamlit laboratory presents phase evidence and navigates between views; browsing does not train models. FastAPI runs as a separate interface. B07 exists as a service module but is not called by the current Streamlit or FastAPI entry points.

## Technology and engineering capabilities

| Area | Components in the repository |
|---|---|
| Data contracts and provenance | Python, pandas, CSV schema validation, SHA-256 source audit |
| Series construction | B03 calendars, territory/event contracts, coverage and lineage |
| Pipeline orchestration | B05 calls B04, then B03 only after accepted input |
| Retrospective analytics | B06 forecast service, B10 temporal protocol and rolling-origin planning |
| Signal research | B07 period-level signal service with explicit non-evaluable states |
| Interfaces | Streamlit research platform; separate FastAPI v2 endpoints |
| Validation | pytest, synthetic fixtures, source-audit scripts, recorded historical evidence |

## Engineering decisions

- Block invalid files instead of publishing partial ingestion.
- Preserve explicit zero separately from missing periods in the newer input contracts.
- Keep the canonical CSV path, historical adapter, B05 pipeline, retrospective forecasting, and signal evaluation as distinct responsibilities.
- Preserve legacy panels and their assumptions separately from newer validated inputs.
- Treat territory/calendar metadata as explicit and versionable; syntactic municipality candidates are not proof of official DIVIPOLA validity.

See [ADR 0001](docs/architecture/adr/0001-contract-first-research-pipeline.md) and [ADR 0002](docs/architecture/adr/0002-separate-historical-and-current-input-paths.md).

## Reproduce locally

Requirements: Python 3.10+. Install only the extras needed for the selected component.

```bash
python -m venv .venv
# Windows PowerShell: .\.venv\Scripts\Activate.ps1
# macOS/Linux:
source .venv/bin/activate
python -m pip install -e ".[dev,app,api]"
python -m pytest -q
```

Run the integrated Streamlit platform:

```powershell
.\.venv\Scripts\python.exe -B -m streamlit run app/platform_app.py --server.address 127.0.0.1 --server.port 8504 --server.headless true --browser.gatherUsageStats false
```

For B08's real-source demonstration, first review [the exact preparation and data-handling procedure](docs/DEMO_B08.md). It requires locally held, hash-verified source files. The API starts separately; see [API v2](docs/API_V2.md). Data and derived outputs are not tracked.

The documentation branch has not rerun Python tests or regenerated data, forecasts, reports, or dashboards. The repository contains dated test and data-validation evidence; do not treat those historical results as a fresh run.

## Limitations and roadmap

- This is an academic research prototype; it does not demonstrate clinical effectiveness or validated outbreak detection.
- Legacy panel experiments may combine event codes 210+220, fold week 53 into a 52-position grid, or fill absent periods with zero. Those assumptions do not describe the newer canonical contract.
- Historical territory selection and retrospective evaluation may have used information from the full period.
- Exact reproduction depends on the original source files and their recorded hashes.
- The B07 service is implemented but is not wired into the current Streamlit or API path.
- Scientific choices such as calendar interpretation, missingness policy, territorial catalog validation, and operational outbreak definitions remain matters for team and domain review.

## Team and attribution

Academic project, Universidad Popular del Cesar. Team DKK: Diland López, Kevin Noriega, and Kerin Maestre.

See [PORTFOLIO.md](PORTFOLIO.md) for concise Spanish and English summaries, evidence-backed results, team/individual contribution boundaries, and interview prompts.

## Data source and reference

The repository identifies the source as the Colombian National Institute of Health SIVIGILA dataset `4hyg-wa9d`, available through the [Colombian Open Data Portal](https://www.datos.gov.co/d/4hyg-wa9d). Review current source metadata and license before reuse. The original CSV files are not included.
