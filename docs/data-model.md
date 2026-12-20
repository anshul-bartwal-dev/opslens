# Canonical Data Model

## Case

| Field | Type | Notes |
|---|---|---|
| caseId | string | Required stable identifier |
| createdAt | ISO-8601 timestamp | Source event used only if selected by policy |
| startedAt | ISO-8601 timestamp or null | Optional explicit SLA start |
| stoppedAt | ISO-8601 timestamp or null | Optional explicit SLA stop |
| status | enum/string | Normalized through user-defined mapping |
| category | string | Business category |
| rejectionCategory | string or null | One of configured rejection buckets |
| owner | string or null | Optional analyst/team owner |
| updatedAt | ISO-8601 timestamp or null | Optional source update timestamp |

## Import batch

Tracks file name, import time, source column mapping, row counts, validation errors and a non-sensitive content fingerprint. Raw source files are not committed to the repository.

## SLA evaluation

Each case evaluation records policy ID/version, eligibility, selected start/stop events, elapsed duration, target, outcome and exclusion reason. Persisting the policy version makes historical reports explainable after policy changes.

## Data-quality rules

- Case IDs must be non-empty.
- Duplicate IDs must be surfaced; the app must not silently discard them.
- Dates must parse unambiguously and retain timezone/offset semantics.
- Unknown statuses remain visible for mapping.
- Rejection category is required only when the mapped status is rejected.
