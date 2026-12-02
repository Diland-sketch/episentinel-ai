# ADR 0002: Keep historical panels and current ingestion contracts separate

- **Status:** Documents the current implementation boundary; rationale recorded retrospectively
- **Date:** 2026-12-02
- **Scope:** B03–B08, Streamlit, and FastAPI paths
- **Evidence:** `api/main.py`, `app/platform_app.py`, `app/analysis_presenter.py`, `app/historical_app.py`, `app/lab_app.py`, B03–B07 modules, and their contracts

## Context

The repository has two analytical generations. The newer CSV/series path uses B04 loading, B05 orchestration, and B03 calendar/territory contracts. Legacy historical panels and dashboards may combine events, use a 52-position calendar, fold week 53, or fill absent values with zero. B06 retrospective forecasts consume an explicit historical panel. B07 is implemented as a standalone service module. UI navigation and evidence presentation do not imply that those components are automatically connected.

## Decision

Keep the newer B04 → B05 → B03 series path separate from legacy historical-panel analysis. Keep the Streamlit Observatory, the historical Streamlit views, the evidence/lab navigation, and FastAPI as distinct entry points. FastAPI may invoke B04/B05 for explicit input/series routes and invokes the B06 retrospective runner for its forecast route. Do not imply that the B06 route uses session-uploaded datasets. Do not claim B07 is integrated into the current app/API until an entry point calls it.

## Alternatives considered

The repository does not record a single formal comparison of these architecture options. This ADR records current alternatives, not historical team deliberations:

- A single shared pipeline that automatically feeds new input into forecasting and signals.
- One common calendar and missingness policy for both legacy panels and new contracts.
- Treating UI navigation to a phase/view as evidence of model execution.
- Exposing every service module through the API by default.

## Rationale

Keeping code paths explicit prevents a legacy panel’s assumptions from silently altering new CSV loads. It also makes it possible to explain which module validates a source, builds a series, runs a forecast, or presents recorded evidence.

## Consequences and trade-offs

Readers must understand more than one workflow, and some functionality exists without being connected to every interface. Documentation and tests must maintain the separation. To integrate B07 or make forecasts consume newly uploaded data, the team must add an explicit contract and execution path, then validate its data and scientific semantics.

## Validation evidence and limitations

The B03–B08 contracts, UI imports, API routes, and source tree support this boundary. This ADR is retrospective documentation; it does not assert a formal approval date or newly run test results.
