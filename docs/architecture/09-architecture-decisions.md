# 9. Architecture decisions

Full records are in the [adr folder](../adr/README.md). The index there is the place to add new ones.

| ADR | Title | Status |
|-----|-------|--------|
| [ADR-0001](../adr/0001-record-architecture-decisions.md) | Record architecture decisions | accepted |
| [ADR-0002](../adr/0002-node-express-esm-api.md) | Node.js 22 with Express 5 and plain ES modules | accepted |
| [ADR-0003](../adr/0003-postgresql-with-prisma.md) | PostgreSQL 16 accessed through Prisma 6 | accepted |
| [ADR-0004](../adr/0004-stateless-jwt-user-reloaded-per-request.md) | Stateless JWT, with the user reloaded on every request | accepted |
| [ADR-0005](../adr/0005-authorization-role-gate-and-scoped-queries.md) | Authorization is two questions: role gate and scoped queries | accepted |
| [ADR-0006](../adr/0006-status-transition-rules-as-code.md) | Status transition rules live in code as data | accepted |

## Older decision list

`docs/architecture.md` section 10 holds 20 earlier decisions, numbered ADR-001 to ADR-020 inside that
file. Source comments in `src/middleware/authorize.js`, `src/utils/response.js` and
`src/utils/password.js` cite some of them. They are not converted to files yet. The ones that are
covered by the records above are:

| Legacy ID | Topic | Covered by |
|-----------|-------|------------|
| ADR-003 | Node's native `.env` loading | [ADR-0002](../adr/0002-node-express-esm-api.md) |
| ADR-006 | One Prisma client | [ADR-0003](../adr/0003-postgresql-with-prisma.md) |
| ADR-007 | Stateless JWT, user re-read | [ADR-0004](../adr/0004-stateless-jwt-user-reloaded-per-request.md) |
| ADR-009 | Authorization is two questions | [ADR-0005](../adr/0005-authorization-role-gate-and-scoped-queries.md) |
| ADR-010 | Transition rules in code | [ADR-0006](../adr/0006-status-transition-rules-as-code.md) |
| ADR-019 | Pooled and direct database URLs | [ADR-0003](../adr/0003-postgresql-with-prisma.md) |

The other legacy decisions (for example ADR-011 response envelope, ADR-012 bcryptjs, ADR-014
optimistic concurrency, ADR-015 tracking codes) are still described only in `docs/architecture.md`.
They can get their own ADR when they are next changed.
