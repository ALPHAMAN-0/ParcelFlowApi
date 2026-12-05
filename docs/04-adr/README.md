# Architecture Decision Records

This folder records the significant technical decisions of ParcelFlow API in the
[MADR](https://adr.github.io/madr/) format: one file per decision, numbered, never deleted.
Each record gives the context, the options that were considered, the choice and its consequences.

| ADR | Title | Status | Date |
|-----|-------|--------|------|
| [0001](0001-use-markdown-architectural-decision-records.md) | Use Markdown Architectural Decision Records | accepted | 2026-12-05 |
| [0002](0002-node-express-esm-api.md) | Use Node.js 22 with Express 5 and plain ES modules | accepted | 2026-08-27 |
| [0003](0003-postgresql-with-prisma.md) | Use PostgreSQL 16 accessed through Prisma 6 | accepted | 2026-08-27 |
| [0004](0004-stateless-jwt-user-reloaded-per-request.md) | Stateless JWT, with the user reloaded on every request | accepted | 2026-08-27 |
| [0005](0005-authorization-role-gate-and-scoped-queries.md) | Authorization is two questions: role gate and scoped queries | accepted | 2026-08-27 |
| [0006](0006-status-transition-rules-as-code.md) | Status transition rules live in code as data, not in the database | accepted | 2026-08-27 |
| [0007](0007-conditional-update-for-status-changes.md) | Status changes use a conditional update instead of row locks | accepted | 2026-08-27 |

Dates are the earliest git evidence for each decision (the first commit or migration that shows it).
Records 0002 to 0007 were backfilled from the code, so their date is the evidence date, not the date
the decision was made. The original reasoning was not recorded; points marked `(inferred)` are
reconstructed. The older list of 20 decisions in [docs/architecture.md](../architecture.md)
section 10 (ADR-001 to ADR-020) is a separate numbering; each record names its legacy ID.

## Adding a decision

1. Copy [template.md](template.md) to the next free number: `NNNN-short-title.md`.
2. Fill it in with `status: proposed` and include it in the same commit (or pull request) as the
   code change.
3. Set `status: accepted` when the change is merged, and add a row to this table and to
   [arc42 §9](../02-arc42/09-architecture-decisions.md).
4. To change an accepted decision, write a new ADR and set the old one to
   `superseded by ADR-NNNN`. Do not edit the old ADR's content.
