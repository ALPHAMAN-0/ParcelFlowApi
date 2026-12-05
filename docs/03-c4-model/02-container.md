# C4 Level 2: Containers, ParcelFlow API

This diagram opens the ParcelFlow API box. It shows the three runnable or data-holding parts and
how they talk. It is for technical people.

```mermaid
flowchart TB
    customer(["<b>Customer</b><br/>[Person]"])
    staff(["<b>Delivery staff</b><br/>[Person]"])
    admin(["<b>Admin</b><br/>[Person]"])
    frontend["<b>Frontend client</b><br/>[External System]"]
    subgraph boundary ["ParcelFlow API [Software System]"]
        api["<b>API Server</b><br/>[Container: Node.js 22, Express 5]<br/>Validates requests, enforces access rules and the status flow"]
        db[("<b>PostgreSQL database</b><br/>[Container: PostgreSQL 16]<br/>Users, parcels and the status history")]
        redis[("<b>Redis rate-limit store</b><br/>[Container: Redis 7, optional]<br/>Shared counters for the login and tracking limits")]
    end

    customer -->|"Uses<br/>[HTTPS]"| frontend
    staff -->|"Uses<br/>[HTTPS]"| frontend
    admin -->|"Uses<br/>[HTTPS]"| frontend
    customer -->|"Calls with a Bearer token<br/>[HTTP, JSON]"| api
    staff -->|"Calls with a Bearer token<br/>[HTTP, JSON]"| api
    admin -->|"Calls with a Bearer token<br/>[HTTP, JSON]"| api
    frontend -->|"Calls the REST API<br/>[HTTPS, JSON] (inferred)"| api
    api -->|"Reads and writes using<br/>[SQL via Prisma]"| db
    api -.->|"Reads and writes counters using<br/>[Redis protocol]"| redis

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class customer,staff,admin c4person
    class api,db,redis c4container
    class frontend c4external
    style boundary fill:none,stroke:#444444,stroke-dasharray:5 5
```

## Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| API Server | Container | Node.js 22, Express 5, ES modules | Runs every endpoint; holds all business rules |
| PostgreSQL database | Container (data store) | PostgreSQL 16 (`postgres:16-alpine` locally) | Stores users, parcels and the append-only status history |
| Redis rate-limit store | Container (data store, optional) | Redis 7 (`redis:7-alpine` locally) | Stores rate-limit counters when `REDIS_URL` is set; without it the counters stay in memory per process |
| Customer, Delivery staff, Admin | Person (role) | | See [Level 1](01-system-context.md#elements) |
| Frontend client | External system | | See [Level 1](01-system-context.md#elements) |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Customer, Delivery staff, Admin | Frontend client | Use the application | HTTPS |
| Customer, Delivery staff, Admin | API Server | Call endpoints with a Bearer token | HTTP, JSON |
| Frontend client | API Server | Calls the REST API (inferred) | HTTPS, JSON |
| API Server | PostgreSQL database | Reads and writes data | SQL via Prisma (`DATABASE_URL` at run time, `DIRECT_URL` for migrations) |
| API Server | Redis rate-limit store | Reads and writes rate-limit counters | Redis protocol via ioredis (`REDIS_URL`) |

## Notes

* The API Server is one deployable process. There is no worker and no queue.
* Only the API Server connects to the database. The database has no public endpoint in the code.
* Level 3 shows the parts inside the API Server: [03-component.md](03-component.md).

**Evidence:** `src/app.js`, `src/server.js`, `src/middleware/rateLimit.js`, `prisma/schema.prisma`,
`docker-compose.yml`, `src/config/env.js`.
