# C4 Level 1: System context, ParcelFlow API

This diagram shows ParcelFlow API as one box, the three kinds of user who work with it, and the
external systems it talks to. It is for everyone, including people who have never seen the code.

```mermaid
flowchart TB
    customer(["<b>Customer</b><br/>[Person]<br/>Creates parcels and follows their status"])
    staff(["<b>Delivery staff</b><br/>[Person]<br/>Moves assigned parcels through the status flow"])
    admin(["<b>Admin</b><br/>[Person]<br/>Assigns staff, reads statistics, manages roles"])
    api["<b>ParcelFlow API</b><br/>[Software System]<br/>JSON REST backend for parcel delivery"]
    frontend["<b>Frontend client</b><br/>[External System]<br/>Separate repository; not in this code (inferred)"]
    tools["<b>API client</b><br/>[External System]<br/>Postman or curl, as in the README"]
    db[("<b>PostgreSQL database</b><br/>[External System]<br/>Stores users, parcels and history")]
    redis[("<b>Redis</b><br/>[External System]<br/>Optional rate-limit counters")]

    customer -->|"Uses through<br/>[HTTPS, JSON]"| frontend
    staff -->|"Uses through<br/>[HTTPS, JSON]"| frontend
    admin -->|"Uses through<br/>[HTTPS, JSON]"| frontend
    customer -->|"Calls with a Bearer token<br/>[HTTP, JSON]"| api
    staff -->|"Calls with a Bearer token<br/>[HTTP, JSON]"| api
    admin -->|"Calls with a Bearer token<br/>[HTTP, JSON]"| api
    frontend -->|"Calls the REST API<br/>[HTTPS, JSON] (inferred)"| api
    tools -->|"Calls the REST API<br/>[HTTP, JSON]"| api
    api -->|"Reads and writes data using<br/>[SQL via Prisma]"| db
    api -.->|"Keeps rate-limit counters when REDIS_URL is set<br/>[Redis protocol]"| redis

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4system fill:#1168bd,stroke:#0b4884,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    class customer,staff,admin c4person
    class api c4system
    class frontend,tools c4external
    class db,redis c4external
```

## Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| Customer | Person (role) | Browser or API client | Creates parcels, looks them up by tracking code, reads history |
| Delivery staff | Person (role) | Browser or API client | Advances the status of parcels assigned to them |
| Admin | Person (role) | Browser or API client | Assigns staff to parcels, reads statistics, lists users, changes roles |
| ParcelFlow API | Software system | Node.js 22, Express 5 | Enforces the parcel status flow and the access rules, and records history |
| Frontend client | External system | Separate repository (`parcelFlow_Frontend`) | User interface that calls the API; not documented in this repository |
| API client | External system | Postman collection or curl | Used for manual testing (`ParcelFlow.postman_collection.json`) |
| PostgreSQL database | External system (data store) | PostgreSQL 16 through Prisma 6 | The only required data store |
| Redis | External system (data store) | Redis 7 (optional) | Shared rate-limit counters when `REDIS_URL` is set |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Customer, Delivery staff, Admin | Frontend client | Use the application | HTTPS, JSON |
| Customer, Delivery staff, Admin | ParcelFlow API | Call the endpoints with a Bearer token | HTTP, JSON |
| Frontend client | ParcelFlow API | Calls the REST API (inferred) | HTTPS, JSON |
| API client | ParcelFlow API | Calls the REST API for testing | HTTP, JSON |
| ParcelFlow API | PostgreSQL database | Reads and writes data | SQL through Prisma (`DATABASE_URL`, `DIRECT_URL`) |
| ParcelFlow API | Redis | Keeps rate-limit counters, optional | Redis protocol through ioredis (`REDIS_URL`) |

**Evidence:** `src/app.js`, `src/server.js`, `src/config/env.js`, `prisma/schema.prisma`,
`src/middleware/rateLimit.js`, `README.md`, `ParcelFlow.postman_collection.json`.
