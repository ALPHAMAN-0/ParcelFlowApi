# Architecture Decision Records

Each file records one decision: the context, what we chose, the other options and the consequences.
Format: Nygard style. Start from [template.md](template.md). Numbers are never reused. An accepted
ADR is not rewritten; a new ADR supersedes it.

The decisions in [docs/architecture.md](../architecture.md) section 10 are a separate, older list
(ADR-001 to ADR-020). Each ADR below names its legacy ID where one applies.

| ADR | Title | Status | Date |
|-----|-------|--------|------|
| [0001](0001-record-architecture-decisions.md) | Record architecture decisions | accepted | 2026-12-05 |
| [0002](0002-node-express-esm-api.md) | Node.js 22 with Express 5 and plain ES modules | accepted | unknown |
| [0003](0003-postgresql-with-prisma.md) | PostgreSQL 16 accessed through Prisma 6 | accepted | 2026-08-27 |
| [0004](0004-stateless-jwt-user-reloaded-per-request.md) | Stateless JWT, with the user reloaded on every request | accepted | unknown |
| [0005](0005-authorization-role-gate-and-scoped-queries.md) | Authorization is two questions: role gate and scoped queries | accepted | unknown |
| [0006](0006-status-transition-rules-as-code.md) | Status transition rules live in code as data | accepted | unknown |

Dates are `unknown` unless a file in the repository shows the date. ADR-0003 uses the timestamp in
its migration folder name.
