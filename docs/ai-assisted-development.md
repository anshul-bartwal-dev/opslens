# AI-Assisted Development & Project Knowledge

OpsLens is developed with assistance from both **ChatGPT** and **Claude**, alongside the maintainer's own MIS and operational knowledge.

AI tools are used as development collaborators—not as sources of truth for business rules or operational metrics.

## How the tools are used

- **ChatGPT:** product planning, requirements clarification, architecture review, test-case design, documentation, and critical review of proposed changes.
- **Claude:** implementation assistance, code exploration, refactoring proposals, debugging, and review of development tasks.
- **Maintainer knowledge:** real-world understanding of MIS reporting, case workflows, SLA interpretation, rejection categories, and operational reporting requirements.

Tool usage may change over time. No specific provider is required to run OpsLens.

## Project knowledge is kept in the repository

The repository is the shared source of truth for project-specific context:

- `docs/architecture.md` — system boundaries and data flow.
- `docs/data-model.md` — canonical case concepts and fields.
- `docs/sla-policy.md` — calculation rules and policy decisions.
- `README.md` — product scope, principles and current status.
- Tests and synthetic sample data — executable examples of expected behaviour.

When an AI assistant is used, it should read the relevant project documents and tests before proposing changes. Important decisions must be written back to the repository so they are not trapped in a chat history or tied to one AI provider.

## Rules for AI-assisted changes

1. Never invent SLA rules, denominators, rejection handling or status meanings. Ask for clarification when requirements are ambiguous.
2. Preserve the distinction between total, closed, pending, rejected, excluded, incomplete, compliant and breached cases.
3. Treat existing tests and documented policy as constraints. Add or update tests when behaviour changes.
4. Prefer small, reviewable changes over broad rewrites.
5. Do not send confidential employer, customer, employee or personal records to AI services.
6. Use synthetic or anonymised data for examples, debugging and public demonstrations.
7. Never commit API keys, access tokens, credentials or private datasets.
8. Do not claim a feature is complete until it is implemented and verified by tests/build checks.

## Provider-independent workflow

1. Read the relevant docs and inspect the current implementation.
2. State the problem, expected behaviour and acceptance criteria.
3. Propose the smallest safe implementation.
4. Implement and add regression tests.
5. Run type-check, tests and production build.
6. Review the diff for privacy, correctness, accessibility and performance.
7. Update documentation to reflect the actual shipped behaviour.

OpsLens remains usable without ChatGPT, Claude, an AI API key or an internet connection for its core local-first workflows. AI-assisted development does not mean user data is sent to an AI model.
