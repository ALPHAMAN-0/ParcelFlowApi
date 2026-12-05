# C4 Level 3: Components, API Server

This page zooms into the API Server container. The layers are: entry point and app factory,
configuration, middleware, three feature modules, domain rules, and the shared utilities. Only the
API Server has meaningful internal structure, so there is no component diagram for the database or
the Redis store.

```mermaid
flowchart TB
    client["<b>API client</b><br/>[External System]"]
    db[("<b>PostgreSQL database</b><br/>[Container: PostgreSQL 16]")]
    redis[("<b>Redis rate-limit store</b><br/>[Container: Redis 7]")]
    subgraph apiBoundary ["API Server [Container: Node.js 22, Express 5]"]
        entry["<b>Server entry</b><br/>[Component: src/server.js]<br/>Starts listening and shuts down gracefully"]
        app["<b>App factory</b><br/>[Component: src/app.js]<br/>Builds the Express app, global middleware and health routes"]
        config["<b>Config</b><br/>[Component: src/config/env.js]<br/>Reads and validates environment variables"]
        mw["<b>Middleware</b><br/>[Component: src/middleware/]<br/>Request ID, logging, authentication, role gate, validation, rate limits, errors"]
        auth["<b>Auth module</b><br/>[Component: src/modules/auth/]<br/>Register, log in, current user"]
        parcels["<b>Parcels module</b><br/>[Component: src/modules/parcels/]<br/>Create, list, track, history, status, assign"]
        admin["<b>Admin module</b><br/>[Component: src/modules/admin/]<br/>Statistics, user list, role changes"]
        domain["<b>Domain rules</b><br/>[Component: src/domain/parcelStatus.js]<br/>Status flow and transition table; imports nothing"]
        prismaC["<b>Prisma client</b><br/>[Component: src/lib/prisma.js]<br/>One shared database client per process"]
        logger["<b>Logger</b><br/>[Component: src/lib/logger.js]<br/>JSON-line logs to stdout and stderr"]
        utils["<b>Utilities</b><br/>[Component: src/utils/]<br/>Response envelope, AppError, JWT, password hashing, tracking codes"]
    end

    client -->|"Calls endpoints<br/>[HTTP, JSON]"| entry
    entry -->|"Creates the app with"| app
    entry -->|"Reads settings from"| config
    app -->|"Runs the pipeline in"| mw
    app -->|"Mounts routes of"| auth
    app -->|"Mounts routes of"| parcels
    app -->|"Mounts routes of"| admin
    mw -->|"Verifies tokens with"| utils
    mw -->|"Loads the caller with"| prismaC
    auth -->|"Applies the rules of"| domain
    parcels -->|"Applies the rules of"| domain
    admin -->|"Applies the rules of"| domain
    auth -->|"Reads and writes through"| prismaC
    parcels -->|"Reads and writes through"| prismaC
    admin -->|"Reads and writes through"| prismaC
    prismaC -->|"Reads and writes using<br/>[SQL]"| db
    mw -.->|"Keeps rate-limit counters in<br/>[Redis protocol]"| redis
    mw -->|"Writes request lines to"| logger

    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4component fill:#85bbf0,stroke:#5d82a8,color:#000000
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class client c4external
    class db,redis c4container
    class entry,app,config,mw,auth,parcels,admin,domain,prismaC,logger,utils c4component
    style apiBoundary fill:none,stroke:#444444,stroke-dasharray:5 5
```

## Elements

| Element | Type | Technology | Responsibility | Source path |
|---------|------|------------|----------------|-------------|
| Server entry | Component | Node.js | Binds the port, handles SIGTERM and SIGINT | `src/server.js` |
| App factory | Component | Express 5 | Builds the app, global middleware, health routes and the feature routers | `src/app.js` |
| Config | Component | Zod | Reads and validates environment variables at import; exits if invalid | `src/config/env.js` |
| Middleware | Component | Express middleware | Request ID, request logging, authentication, role gate, validation, rate limits, not-found, error handler | `src/middleware/` |
| Auth module | Component | Express router, Zod | Register, login, current user | `src/modules/auth/` |
| Parcels module | Component | Express router, Zod | Create, list, track by code, history, status change, assign staff | `src/modules/parcels/` |
| Admin module | Component | Express router, Zod | Statistics, user list, role changes | `src/modules/admin/` |
| Domain rules | Component | Plain JavaScript | Status order and the transition table; no imports | `src/domain/parcelStatus.js` |
| Prisma client | Component | Prisma 6 | One shared client for the process | `src/lib/prisma.js` |
| Logger | Component | Node.js | JSON-line logger; silent under test | `src/lib/logger.js` |
| Utilities | Component | Node.js crypto, jsonwebtoken, bcryptjs | Response envelope, `AppError`, JWT sign and verify, password hashing, tracking codes | `src/utils/` |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Server entry | App factory | Creates the app | Function call |
| Server entry | Config | Reads the port and the environment | Import |
| App factory | Middleware | Runs the global pipeline (request ID, security headers, body parsing, logging) | Express |
| App factory | Auth, Parcels, Admin modules | Mounts the routers at `/auth`, `/parcels` and `/admin` | Express |
| Middleware | Utilities | Verifies JWTs and formats errors | Import |
| Middleware | Prisma client | Loads the user on every authenticated request | Prisma |
| Auth, Parcels, Admin modules | Domain rules | Apply the status flow and the transition table | Import |
| Auth, Parcels, Admin modules | Prisma client | Read and write data | Prisma |
| Prisma client | PostgreSQL database | Runs SQL | SQL over TCP |
| Middleware | Redis rate-limit store | Keeps counters when `REDIS_URL` is set | Redis protocol |

## Per-module detail

Each feature module has four files: routes, controller, service and schemas. Routes declare the
middleware chain. The controller calls one service function. The service holds the rules and the
queries. The schemas hold the Zod shapes.

| Module | Routes | Service | Controller | Schemas |
|--------|--------|---------|------------|---------|
| Auth | `src/modules/auth/auth.routes.js` | `src/modules/auth/auth.service.js` | `src/modules/auth/auth.controller.js` | `src/modules/auth/auth.schemas.js` |
| Parcels | `src/modules/parcels/parcels.routes.js` | `src/modules/parcels/parcels.service.js` | `src/modules/parcels/parcels.controller.js` | `src/modules/parcels/parcels.schemas.js` |
| Admin | `src/modules/admin/admin.routes.js` | `src/modules/admin/admin.service.js` | `src/modules/admin/admin.controller.js` | `src/modules/admin/admin.schemas.js` |

**Evidence:** `src/app.js`, `src/server.js`, `src/config/env.js`, `src/middleware/`,
`src/modules/`, `src/domain/parcelStatus.js`, `src/lib/`, `src/utils/`.
