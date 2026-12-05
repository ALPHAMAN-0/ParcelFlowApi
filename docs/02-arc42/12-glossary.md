# 12. Glossary

Terms are sorted alphabetically.

| Term | Definition |
|------|------------|
| Access token | The JWT returned by login. Sent as `Authorization: Bearer`. |
| Admin | A user with role ADMIN. Assigns staff, reads statistics and changes roles. |
| ADR | Architecture decision record. See the [ADR index](../04-adr/README.md). |
| AppError | The error type thrown on purpose. Has a status, a code, a message and optional details. |
| arc42 | The architecture documentation template used in this folder. https://arc42.org |
| Assignment | The link from a parcel to one delivery staff member, stored as `assignedStaffId`. |
| bcrypt | Password hashing function. Implemented here by `bcryptjs`. |
| C4 model | Architecture diagrams at four zoom levels. See the [C4 model](../03-c4-model/README.md). |
| Customer | A user with role CUSTOMER. Owns parcels. |
| Delivery staff | A user with role DELIVERY_STAFF. Works on parcels assigned to them. |
| Direct URL | Connection string that can run schema changes (`DIRECT_URL`). |
| Domain rules | The status order and transition table in `src/domain/parcelStatus.js`. Imports nothing. |
| Error code | Stable identifier in an error response, such as `INVALID_STATUS_TRANSITION`. Clients branch on it. |
| JWT | JSON Web Token. Signed with HS256 here. |
| Liveness | `/health`. Says the process is running. Does not touch the database. |
| Modular monolith | One deployable application split into feature folders. |
| Neon | Hosted PostgreSQL service named in the deployment notes in `docs/architecture.md`. |
| Optimistic concurrency | Update that matches the status just read. Zero rows matched means a conflict. |
| Parcel | A package to be delivered. The main record, in the `parcels` table. |
| Pooled URL | Runtime connection string through a connection pooler (`DATABASE_URL`). |
| Prisma | ORM and migration tool for PostgreSQL. |
| Readiness | `/health/db`. Says the database answers `SELECT 1`. |
| Render | Hosting platform named in the deployment notes in `docs/architecture.md`. |
| Request ID | Value in the `X-Request-Id` header and in every error body. Also in the logs. |
| RTM | Requirements traceability matrix. See [the matrix](../05-rtm/README.md). |
| Role gate | The role check in `authorize`. Answers 403. |
| Scope | The `WHERE` condition from `scopeFor`. Records outside it are not found (404). |
| Status | One of PENDING, PICKED_UP, IN_TRANSIT, OUT_FOR_DELIVERY, DELIVERED. |
| Status history | Append-only list of status changes for one parcel, in `parcel_status_history`. The first row has no old status. |
| Tracking code | Public code for a parcel, in the form `PF-XXXXX-XXXXX`. Generated in `src/utils/trackingCode.js`. |
| Transition | A legal move from one status to the next. Listed in `TRANSITIONS` in `src/domain/parcelStatus.js`. |
| Upstash | Hosted Redis service named in the deployment notes in `docs/architecture.md`. |
| Zod | Schema library used for environment and input validation. |
