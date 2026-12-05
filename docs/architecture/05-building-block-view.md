# 5. Building block view

## Level 1: whole system

```mermaid
flowchart TD
    Entry["Server entry"]
    App["App factory"]
    Config["Config"]
    MW["Middleware"]
    Auth["Auth module"]
    Parcels["Parcels module"]
    Admin["Admin module"]
    Domain["Domain rules"]
    Lib["Prisma client and logger"]
    Utils["Utilities"]
    DB[("PostgreSQL")]

    Entry --> App
    Entry --> Config
    App --> MW
    App --> Auth
    App --> Parcels
    App --> Admin
    Auth --> Domain
    Parcels --> Domain
    Admin --> Domain
    MW --> Utils
    Auth --> Lib
    Parcels --> Lib
    Admin --> Lib
    Lib --> DB
    App --> Config
    Lib --> Config
```

| Block | Responsibility | Source path |
|-------|----------------|-------------|
| Server entry | Binds the port, handles SIGTERM and SIGINT | `src/server.js` |
| App factory | Builds the Express app, global middleware, health routes | `src/app.js` |
| Config | Reads and validates environment variables at import | `src/config/env.js` |
| Middleware | Request ID, logging, authentication, role gate, validation, rate limits, not found, error handler | `src/middleware/` |
| Auth module | Register, login, current user | `src/modules/auth/` |
| Parcels module | Parcel create, list, track, history, status, assign | `src/modules/parcels/` |
| Admin module | Stats, users, role changes | `src/modules/admin/` |
| Domain rules | Status flow and transition table, no imports | `src/domain/parcelStatus.js` |
| Prisma client and logger | One database client, JSON-line logger | `src/lib/prisma.js`, `src/lib/logger.js` |
| Utilities | Response envelope, AppError, JWT, password hashing, tracking codes | `src/utils/` |
| Database schema | Models, enums, indexes, migrations | `prisma/schema.prisma`, `prisma/migrations/` |

The existing diagrams in `docs/diagrams/system-architecture.mmd` and `docs/diagrams/rbac-scoping.mmd`
show the same structure in more detail.

## Level 2: modules

Each feature module has the same four files. Routes declare the chain. The controller calls one
service function. The service holds the rules and the queries. Schemas hold the Zod shapes.

| Module | Routes file | Service | Controller | Schemas |
|--------|-------------|---------|------------|---------|
| Auth | `src/modules/auth/auth.routes.js` | `src/modules/auth/auth.service.js` | `src/modules/auth/auth.controller.js` | `src/modules/auth/auth.schemas.js` |
| Parcels | `src/modules/parcels/parcels.routes.js` | `src/modules/parcels/parcels.service.js` | `src/modules/parcels/parcels.controller.js` | `src/modules/parcels/parcels.schemas.js` |
| Admin | `src/modules/admin/admin.routes.js` | `src/modules/admin/admin.service.js` | `src/modules/admin/admin.controller.js` | `src/modules/admin/admin.schemas.js` |

### Parcels service functions

| Function | Purpose |
|----------|---------|
| `createParcel` | Creates a parcel and its first history row in one transaction. Retries the tracking code up to five times. |
| `listParcels` | Filters, pages and sorts. Applies `scopeFor` before counting. |
| `getByTrackingCode` | Returns one parcel with its history. Out of scope gives not found. |
| `getHistory` | Returns the history of one parcel, oldest first. |
| `updateStatus` | Checks the transition, then runs a conditional update and writes the history row. |
| `assignStaff` | Admin only. Checks the parcel and the target role, then sets or clears the assignment. |

### Admin service functions

| Function | Purpose |
|----------|---------|
| `getStats` | Counts and groupings computed in the database, plus one raw SQL aggregate. |
| `listUsers` | Lists users by role and search text. |
| `updateUserRole` | Changes a role. Demoting staff releases their undelivered parcels in the same transaction. |

Source: `src/modules/parcels/parcels.service.js`, `src/modules/admin/admin.service.js`.

## Related

- [Section 6](06-runtime-view.md) shows these blocks in motion.
- [Section 8](08-crosscutting-concepts.md) describes what the middleware does.
