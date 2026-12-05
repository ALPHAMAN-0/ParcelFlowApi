# 3. Context and scope

## Business context

| Partner | Input to the system | Output from the system |
|---------|---------------------|------------------------|
| Customer | Registers, creates parcels, checks status and history | Parcel records, tracking codes, history |
| Delivery staff | Advances status of assigned parcels | Assigned parcel list, updated status |
| Admin | Assigns staff, changes roles | Stats, user lists, assignments |

Source: `README.md` (Roles and visibility), `docs/architecture.md` section 1.

## Technical context

```mermaid
flowchart LR
    Customer["Customer"]
    Staff["Delivery staff"]
    Admin["Admin"]
    Frontend["parcelFlow_Frontend (external, separate repository)"]
    Tools["curl or Postman"]
    API["ParcelFlow API (this repository)"]
    PG[("PostgreSQL 16")]
    Redis[("Redis (optional)")]

    Customer --> Frontend
    Staff --> Frontend
    Admin --> Frontend
    Customer --> Tools
    Frontend -- "HTTPS JSON Bearer token" --> API
    Tools -- "HTTP JSON Bearer token" --> API
    API -- "Prisma queries" --> PG
    API -. "rate-limit counters when REDIS_URL is set" .-> Redis
```

The frontend is a separate repository, `parcelFlow_Frontend`. It is documented separately. This
repository does not contain its code, so the diagram shows it as an external system. The arrow
from the frontend to the API is an assumption based on the shared API. (inferred)

## External interfaces

| Interface | Protocol | Notes | Source |
|-----------|----------|-------|--------|
| REST API | HTTP, JSON | Bearer token for authenticated routes | `src/app.js` |
| PostgreSQL | Prisma | `DATABASE_URL` at runtime, `DIRECT_URL` for migrations | `prisma/schema.prisma` |
| Redis | Redis protocol (ioredis) | Optional, `REDIS_URL` | `src/middleware/rateLimit.js` |
| Postman collection | JSON file | 23 saved requests | `ParcelFlow.postman_collection.json` |

## Out of scope

Stated in `docs/architecture.md` section 1: email and SMS delivery, payments, geolocation, a user
interface, and general logistics planning. Also out of scope in the code: deletion of records and
cursor-based paging (see [section 11](11-risks-and-technical-debt.md)).
