# OpsLens Architecture

## 1. Goals

OpsLens is an operations-focused MIS application for importing case-level data, validating it, applying explicit SLA rules and producing traceable operational analytics.

Non-goals for the first release: replacing general-purpose BI suites, multi-tenant enterprise administration, or silently inferring business rules from column names.

## 2. High-level design

```mermaid
flowchart TD
  A[CSV / XLSX file] --> B[Import adapter]
  B --> C[Column mapping]
  C --> D[Normalization]
  D --> E[Validation and quality report]
  E --> F[Canonical case records]
  G[SLA policy configuration] --> H[SLA evaluator]
  F --> H
  F --> I[Analytics aggregation]
  H --> I
  I --> J[Dashboard and drill-down]
  I --> K[Exports]
```

## 3. Frontend modules

- `modules/imports`: file intake, preview, mapping and parsing adapters.
- `modules/validation`: required fields, types, date validity, duplicate IDs and row-level errors.
- `modules/cases`: status normalization and case lifecycle.
- `modules/sla`: policy schema, event selection, exclusions and evaluation.
- `modules/analytics`: deterministic aggregations and KPI definitions.
- `modules/reports`: filtered exports and report metadata.
- `components`: accessible UI primitives, tables, charts and dashboard cards.

## 4. Data flow

1. User selects a local file.
2. Parser reads the file in-browser; no upload to a remote service by default.
3. User maps source columns to canonical fields.
4. Validation returns accepted rows, rejected rows and actionable reasons.
5. User confirms import into the current workspace.
6. Case records and policy configuration feed pure calculation functions.
7. Dashboard values are derived from the same validated dataset used by drill-down tables.

## 5. SLA engine contract

An SLA policy must specify:
- start event/field;
- stop event/field;
- target duration and unit;
- calendar mode (elapsed time initially; business calendar later);
- exclusion conditions;
- treatment of open cases;
- treatment of rejected/cancelled/reopened cases;
- denominator eligibility.

No hidden defaults for disputed business rules. Missing start/stop timestamps produce an unknown or incomplete outcome, not an invented pass/fail.

## 6. Privacy and security

- Local-first processing for initial releases.
- Synthetic sample data only in the repository.
- Never store secrets, API tokens or customer identifiers in source control.
- Future server mode must add authentication, authorisation, encryption, retention controls and audit logging.
- CSV exports must mitigate spreadsheet formula injection.

## 7. Quality strategy

- Unit tests for SLA boundaries, exclusions, missing timestamps and time zones.
- Property tests for aggregation invariants where practical.
- Integration tests for import mapping and invalid rows.
- Playwright tests for import-to-dashboard workflows.
- CI must run lint, type-check, tests and production build.
