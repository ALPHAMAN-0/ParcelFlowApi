# 5. Building block view

## Level 1: whole system

The system is one deployable process. The building blocks below are the same names as in the C4
model, and the diagram is in [C4 Level 2](../03-c4-model/02-container.md) and
[C4 Level 3](../03-c4-model/03-component.md). The blocks, their responsibility and their source path:

| Building block | Responsibility | Source path |
|----------------|----------------|-------------|
| Server entry | Binds the port, handles SIGTERM and SIGINT | `src/server.js` |
| App factory | Builds the Express app, global middleware, health routes | `src/app.js` |
| Config | Reads and validates environment variables at import | `src/config/env.js` |
| Middleware | Request ID, logging, authentication, role gate, validation, rate limits, not-found, error handler | `src/middleware/` |
| Auth module | Register, login, current user | `src/modules/auth/` |
| Parcels module | Create, list, track, history, status, assign | `src/modules/parcels/` |
| Admin module | Stats, users, role changes | `src/modules/admin/` |
| Domain rules | Status flow and transition table, no imports | `src/domain/parcelStatus.js` |
| Prisma client | One database client per process | `src/lib/prisma.js` |
| Logger | JSON-line logger | `src/lib/logger.js` |
| Utilities | Response envelope, AppError, JWT, password hashing, tracking codes | `src/utils/` |
| Database schema | Models, enums, indexes, migrations | `prisma/schema.prisma`, `prisma/migrations/` |

The project's own diagrams in `docs/diagrams/` (`system-architecture.mmd`, `rbac-scoping.mmd`) show
the same structure in more detail.

## Level 2: modules

Each feature module has the same four files. Routes declare the chain. The controller calls one
service function. The service holds the rules and the queries. Schemas hold the Zod shapes.
See [C4 Level 3](../03-c4-model/03-component.md#per-module-detail) for the file table.

### Parcels service functions

| Function | Purpose |
|----------|---------|
| `createParcel` | Creates a parcel and its first history row in one transaction. Retries the tracking code up to five times. |
| `listParcels` | Filters, pages and sorts. Applies `scopeFor` before counting. |
| `getByTrackingCode` | Returns one parcel with its history. Out of scope gives not found. |
| `getHistory` | Returns the history of one parcel, oldest first. |
| `updateStatus` | Checks the transition, then runs a conditional update and writes the history row ([ADR-0007](../04-adr/0007-conditional-update-for-status-changes.md)). |
| `assignStaff` | Admin only. Checks the parcel and the target role, then sets or clears the assignment. |

### Admin service functions

| Function | Purpose |
|----------|---------|
| `getStats` | Counts and groupings computed in the database, plus one raw SQL aggregate for the average delivery time. |
| `listUsers` | Lists users by role and search text. |
| `updateUserRole` | Changes a role. Demoting staff releases their undelivered parcels in the same transaction. |

Source: `src/modules/parcels/parcels.service.js`, `src/modules/admin/admin.service.js`.

## Important interfaces between blocks

- `scopeFor(user)` (parcels service) is the shared rule for who may see a parcel. Every parcel read
  and update uses it, except `assignStaff`, which is admin-only ([ADR-0005](../04-adr/0005-authorization-role-gate-and-scoped-queries.md)).
- `explainTransition(from, to)` (domain rules) returns the verdict and the allowed next statuses. The
  parcels service turns it into a 409 response.
- `req.validated` (validate middleware) is the only input the controllers read.

## Related

- [Section 6](06-runtime-view.md) shows these blocks in motion.
- [Section 8](08-crosscutting-concepts.md) describes what the middleware does.
