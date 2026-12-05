# 9. Architecture decisions

The decisions are recorded one per file in the [ADR index](../04-adr/README.md), in MADR format.

| ADR | Title | Status | Date |
|-----|-------|--------|------|
| [ADR-0001](../04-adr/0001-use-markdown-architectural-decision-records.md) | Use Markdown Architectural Decision Records | accepted | 2026-12-05 |
| [ADR-0002](../04-adr/0002-node-express-esm-api.md) | Use Node.js 22 with Express 5 and plain ES modules | accepted | 2026-08-27 |
| [ADR-0003](../04-adr/0003-postgresql-with-prisma.md) | Use PostgreSQL 16 accessed through Prisma 6 | accepted | 2026-08-27 |
| [ADR-0004](../04-adr/0004-stateless-jwt-user-reloaded-per-request.md) | Stateless JWT, with the user reloaded on every request | accepted | 2026-08-27 |
| [ADR-0005](../04-adr/0005-authorization-role-gate-and-scoped-queries.md) | Authorization is two questions: role gate and scoped queries | accepted | 2026-08-27 |
| [ADR-0006](../04-adr/0006-status-transition-rules-as-code.md) | Status transition rules live in code as data, not in the database | accepted | 2026-08-27 |
| [ADR-0007](../04-adr/0007-conditional-update-for-status-changes.md) | Status changes use a conditional update instead of row locks | accepted | 2026-08-27 |

The dates of ADR-0002 to ADR-0007 are the earliest git evidence, not the date the decision was made.

## Older decision list

`docs/architecture.md` section 10 holds 20 earlier decisions, numbered ADR-001 to ADR-020 inside that
file. Source comments in `src/middleware/authorize.js`, `src/utils/response.js` and
`src/utils/password.js` cite some of them. The ones covered by the records above are:

| Legacy ID | Topic | Covered by |
|-----------|-------|------------|
| ADR-003 | Node's native `.env` loading | [ADR-0002](../04-adr/0002-node-express-esm-api.md) |
| ADR-006 | One Prisma client | [ADR-0003](../04-adr/0003-postgresql-with-prisma.md) |
| ADR-007 | Stateless JWT, user re-read | [ADR-0004](../04-adr/0004-stateless-jwt-user-reloaded-per-request.md) |
| ADR-009 | Authorization is two questions | [ADR-0005](../04-adr/0005-authorization-role-gate-and-scoped-queries.md) |
| ADR-010 | Transition rules in code | [ADR-0006](../04-adr/0006-status-transition-rules-as-code.md) |
| ADR-014 | Optimistic concurrency for status changes | [ADR-0007](../04-adr/0007-conditional-update-for-status-changes.md) |
| ADR-019 | Pooled and direct database URLs | [ADR-0003](../04-adr/0003-postgresql-with-prisma.md) |

The other legacy decisions (for example ADR-011 response envelope, ADR-012 bcryptjs, ADR-015
tracking codes, ADR-016 rate limiting) are still described only in `docs/architecture.md`. They
can get their own ADR when they are next changed.
