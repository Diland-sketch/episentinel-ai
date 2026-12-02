# Portfolio brief — EpiSentinel AI

## Project title

**EpiSentinel AI — Epidemiological Data Quality and Predictive Research Platform**

## Short technical description

Academic software project for auditable ingestion and analysis of aggregated dengue surveillance data. It provides CSV contracts and provenance checks, series-building and forecasting services, period-level signals, a local Streamlit research platform, and a FastAPI interface.

## Descripción para LinkedIn (español)

Coordiné y contribuí a EpiSentinel AI, un proyecto académico de ingeniería de datos epidemiológicos. Implementamos contratos de entrada y auditoría de procedencia para CSV, una canalización aislada de validación y construcción de series, y servicios de análisis retrospectivo expuestos mediante una plataforma local. Documentamos los límites de calendario, calidad y evaluación para evitar presentar resultados experimentales como alertas clínicas validadas.

## LinkedIn description (English)

Coordinated and contributed to EpiSentinel AI, an academic epidemiological data engineering project. The team implemented CSV input contracts and provenance audits, an isolated validation and series-building pipeline, and retrospective analytics services exposed through a local platform. We documented calendar, data-quality, and evaluation limits so experimental outputs are not presented as clinically validated alerts.

## CV bullets

- Coordinated an academic team building a Python data-quality workflow for aggregated Colombian surveillance CSVs, including schema contracts, source hashes, diagnostics, and blocked-file behavior.
- Contributed to an isolated ingestion-to-series pipeline and documented interfaces for forecasting and period-level signal services.
- Helped build a local Streamlit research platform and FastAPI API; kept historical experiments, newer input contracts, and scientific limitations distinct.

## Technologies

Python 3.10+, pandas, NumPy, statsmodels, scikit-learn, PyArrow, pytest, Streamlit, Plotly, FastAPI, Pydantic, Uvicorn.

## Competencies demonstrated

Data contracts, provenance, schema validation, data lineage, temporal data modeling, Python service boundaries, reproducible diagnostics, time-series evaluation, software testing, scientific communication.

## Evidence-backed results

The tracked ingestion report records 223,651 raw rows, 22 unrelated event rows, 4,546 additional invalid rows, and 219,083 records accepted for the historical panel across 2007–2022. These are versioned historical audit results; exact recreation from a current portal export is not guaranteed.

The project contains historical forecasts and signal methods, but they do not establish clinical effectiveness or validated outbreak detection. See [project status](docs/ESTADO_DEL_PROYECTO.md), [B02 provenance](docs/PROCEDENCIA_B02.md), and [architecture](docs/architecture/overview.md).

## Contribution boundaries

Team: Diland López, Kevin Noriega, and Kerin Maestre. Diland's documented contribution includes coordination and the B01/B02 CSV contract/source-audit work. Other modules were developed across team increments; avoid claiming sole authorship of the broader platform or models unless the commit-level contribution is verified.

## Interview prompts

1. How do the canonical CSV and historical adapter differ?
2. Why should a blocked file not publish a partial dataset?
3. How do you distinguish zero observations from missing periods?
4. What is the risk of week-53 folding into a 52-position grid?
5. Why can a temporal test set still be biased by territory selection?
6. What evidence would be required before validating an outbreak-detection model?
