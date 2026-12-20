# OpsLens

**Operations Intelligence & MIS Analytics** — a local-first workspace for turning operational case data into reliable KPIs, SLA analysis and decision-ready reports.

> Early development scaffold. Features and calculations are being built incrementally; see the roadmap below for current scope.

## Product principles

- **Evidence before metrics:** every KPI must be traceable to validated case records.
- **Configurable SLA policy:** define the start event, stop event, target duration, calendar and exclusion conditions.
- **Separate measures:** total, closed, pending, rejected, SLA-compliant and SLA-breached cases remain distinct.
- **Local-first data handling:** uploaded operational data is processed in the browser by default.
- **Transparent calculations:** document denominator rules and expose case-level outcomes.

## Planned modules

1. Data import and column mapping (CSV, then XLSX)
2. Validation, duplicate detection and data-quality report
3. Case classification and configurable status mapping
4. SLA policy engine (elapsed-hours first; business calendars and pause/resume later)
5. Operational dashboard and monthly/category/team analysis
6. CSV/XLSX/PDF reporting

## AI-assisted development

OpsLens is developed with support from ChatGPT and Claude, combined with the maintainer's practical MIS and operations knowledge. The repository—not an individual chat—is the source of truth for project requirements and decisions. See [AI-assisted development & project knowledge](docs/ai-assisted-development.md). Core app workflows do not require an AI provider or API key.

## Architecture

See [Architecture](docs/architecture.md), [Data model](docs/data-model.md), and [SLA policy specification](docs/sla-policy.md).

## Development

Prerequisites: Node.js 20+ and npm.

```bash
npm install
npm run dev
npm run test
npm run build
```

## Sample data

`sample-data/cases.csv` contains synthetic records only. Do not commit confidential employer, customer or personal data.

## Status

The repository contains an early MVP scaffold with a sample dashboard, CSV import/export, an initial SLA evaluation engine, documentation and tests. It is not production-ready. Priority improvements include robust import mapping and row-level validation, configurable exclusion conditions and open-case handling in the UI, XLSX support, stronger regression coverage, accessibility and performance review. Business-hours SLA, pause/resume events, persistence, authentication and advanced reporting remain later-stage work.

## Licence

No licence has been added yet. Until a licence is selected, default copyright applies; reuse is not automatically permitted.
