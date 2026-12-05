# 4. Solution strategy

The table lists the main choices. Each one links to the ADR that records it.

| Concern | Choice | Why (short) | Record |
|---------|--------|-------------|--------|
| Shape of the system | One deployable modular monolith with feature folders | Three resources and one team. Each feature is one directory. | [docs/architecture.md](../architecture.md) ADR-001 (legacy) |
| Language and runtime | Node.js 22, ES modules | Native env file loading, no build step | [ADR-0002](../adr/0002-node-express-esm-api.md) |
| Web framework | Express 5 | Forwards rejected promises to the error handler | [ADR-0002](../adr/0002-node-express-esm-api.md) |
| Data store | PostgreSQL 16 | Relational data, foreign keys, transactions | [ADR-0003](../adr/0003-postgresql-with-prisma.md) |
| Data access | Prisma 6, one client per process | Schema file, migrations, generated client | [ADR-0003](../adr/0003-postgresql-with-prisma.md) |
| Authentication | Stateless JWT (HS256), user reloaded per request | Role changes apply at once | [ADR-0004](../adr/0004-stateless-jwt-user-reloaded-per-request.md) |
| Authorization | Role gate (403) plus scoped queries (404) | No disclosure of other users' records | [ADR-0005](../adr/0005-authorization-role-gate-and-scoped-queries.md) |
| Status rules | Frozen transition table in a module with no imports | Testable, readable, one place | [ADR-0006](../adr/0006-status-transition-rules-as-code.md) |
| Input validation | Zod strict schemas into `req.validated` | One parsed copy, unknown keys rejected | [docs/architecture.md](../architecture.md) ADR-004 (legacy) |
| Configuration | Zod schema at import, exit on error | Misconfiguration fails at deploy time | [docs/architecture.md](../architecture.md) ADR-005 (legacy) |
| Concurrency | Conditional UPDATE on the status just read | No locks, no lost update | [docs/architecture.md](../architecture.md) ADR-014 (legacy) |
| Rate limiting | express-rate-limit with optional Redis store | Shared budget across instances when needed | [docs/architecture.md](../architecture.md) ADR-016 (legacy) |
| Deployment | Single web service, Neon Postgres, optional Upstash Redis | Free-tier style hosting (documented, not in the repository) | [section 7](07-deployment-view.md) |

## How the choices fit together

The request passes a fixed pipeline: request ID, security headers, body parsing, logging, then the
feature router (see [section 5](05-building-block-view.md)). Each route then runs its own chain:
rate limit, authentication, role gate, validation, controller, service. The service applies the
scope and the domain rules, and writes inside a transaction when it changes data.

Source: `src/app.js`, `docs/architecture.md` section 4.
