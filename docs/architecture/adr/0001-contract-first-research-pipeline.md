# ADR 0001: Contract-first, isolated epidemiological research pipeline

- **Status:** Adopted in current module boundaries; specific scientific policies remain open where noted in existing decisions
- **Date:** 2026-12-02 documentation of current implementation
- **Scope:** CSV ingestion, series construction, forecasting, and signal services
- **Evidence:** Current source modules, `docs/CONTRATO_CSV.md`, and B04–B07 contracts

## Context

The repository contains historical workflows and newer input services. Their assumptions differ: some legacy panels combine events, use 52-position periods, fold week 53, or fill missing positions, while the newer contracts preserve explicit event and missingness semantics and block invalid sources. Mixing these paths could turn parsing behavior into an unreviewed scientific decision.

## Decision

Use explicit contracts for source input, calendar metadata, series selection, forecasting, and signal evaluation. Keep the B04 loader and B03 series builder behind the B05 orchestration boundary. Keep forecasting and signal services separately callable. Return blocking diagnostics or explicit `not_evaluable` states where requirements are not met.

Treat dashboards and APIs as interfaces to documented evidence, not as evidence that a model is validated. Keep historical assumptions visible and distinguish them from newer contract behavior.

## Alternatives considered

The repository does not show a single team record comparing all alternatives at one time. This ADR records current design alternatives for clarity; it does not claim they were formally evaluated at project inception:

- A permissive parser that coerces, drops, or repairs rows silently.
- One universal transformation path for both historical panels and new CSV uploads.
- A UI that treats missing alert inputs as a negative signal.
- An operational deployment that exposes retrospective model output as outbreak confirmation.

## Rationale and trade-offs

Explicit contracts improve traceability and make invalid states visible, but require callers to handle structured diagnostics. Keeping legacy and newer paths distinct avoids silently changing historical results, but creates more than one methodology to explain. This increases documentation and testing needs and leaves some policy questions open.

## Validation evidence and limitations

Existing documentation records unit tests, audits, historical experiments, and platform checks at different revisions. No suite or data pipeline was run for this ADR. Do not combine those historical results into one current validation claim.

The project remains an academic research prototype. It has no demonstrated clinical effectiveness, validated outbreak-detection outcome, or production deployment.
