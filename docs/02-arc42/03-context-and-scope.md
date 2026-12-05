# 3. Context and scope

The business and technical context are summarised below. The diagram is in the C4 model:
[C4 Level 1: System Context](../03-c4-model/01-system-context.md).

## Business context

| Partner | Input to the system | Output from the system |
|---------|---------------------|------------------------|
| Customer | Registers, creates parcels, checks status and history | Parcel records, tracking codes, history |
| Delivery staff | Advances status of assigned parcels | Assigned parcel list, updated status |
| Admin | Assigns staff, changes roles | Stats, user lists, assignments |

Source: `README.md` (Roles and visibility), `docs/architecture.md` section 1.

## Technical context

| Interface | Protocol / format | Channel | Notes |
|-----------|-------------------|---------|-------|
| REST API | HTTP, JSON | Frontend client or API client | Bearer token for authenticated routes |
| PostgreSQL | SQL through Prisma | TCP | `DATABASE_URL` at run time, `DIRECT_URL` for migrations |
| Redis | Redis protocol through ioredis | TCP | Optional, `REDIS_URL` |

The names of the external systems are the same as in the C4 model. The frontend is a separate
repository, `parcelFlow_Frontend`, and its code is not in this repository. The arrow from the
frontend to the API is an assumption based on the shared API (inferred).

Sources: `src/app.js`, `prisma/schema.prisma`, `src/middleware/rateLimit.js`,
`ParcelFlow.postman_collection.json` (saved API requests used for manual testing).

## Out of scope

Stated in `docs/architecture.md` section 1: email and SMS delivery, payments, geolocation, a user
interface, and general logistics planning. Also out of scope in the code: deletion of records and
cursor-based paging (see [section 11](11-risks-and-technical-debt.md)).
