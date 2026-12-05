# 12. Glossary

| Term | Meaning in this repository |
|------|----------------------------|
| Parcel | A package to be delivered. The main record, in the `parcels` table. |
| Tracking code | Public code for a parcel, in the form `PF-XXXXX-XXXXX`. Generated in `src/utils/trackingCode.js`. |
| Status | One of PENDING, PICKED_UP, IN_TRANSIT, OUT_FOR_DELIVERY, DELIVERED. |
| Transition | A legal move from one status to the next. Listed in `TRANSITIONS` in `src/domain/parcelStatus.js`. |
| Status history | Append-only list of status changes for one parcel, in `parcel_status_history`. The first row has no old status. |
| Customer | A user with role CUSTOMER. Owns parcels. |
| Delivery staff | A user with role DELIVERY_STAFF. Works on parcels assigned to them. |
| Admin | A user with role ADMIN. Assigns staff, reads stats, changes roles. |
| Role gate | The role check in `authorize`. Answers 403. |
| Scope | The `WHERE` condition from `scopeFor`. Records outside it are not found (404). |
| Assignment | The link from a parcel to one delivery staff member, stored as `assignedStaffId`. |
| Access token | The JWT returned by login. Sent as `Authorization: Bearer`. |
| JWT | JSON Web Token. Signed with HS256 here. |
| bcrypt | Password hashing function. Implemented here by `bcryptjs`. |
| Zod | Schema library used for environment and input validation. |
| Prisma | ORM and migration tool for PostgreSQL. |
| Pooled URL | Runtime connection string through a connection pooler (`DATABASE_URL`). |
| Direct URL | Connection string that can run schema changes (`DIRECT_URL`). |
| AppError | The error type thrown on purpose. Has a status, a code, a message and optional details. |
| Error code | Stable identifier in an error response, such as `INVALID_STATUS_TRANSITION`. Clients branch on it. |
| Request ID | Value in the `X-Request-Id` header and in every error body. Also in the logs. |
| Liveness | `/health`. Says the process is running. Does not touch the database. |
| Readiness | `/health/db`. Says the database answers `SELECT 1`. |
| Optimistic concurrency | Update that matches the status just read. Zero rows matched means a conflict. |
| Modular monolith | One deployable application split into feature folders. |
| ADR | Architecture decision record. See the [adr folder](../adr/README.md). |
| arc42 | The architecture documentation template used in this folder. https://arc42.org |
| RTM | Requirements traceability matrix. See [the matrix](../requirements/traceability-matrix.md). |
| Neon | Hosted PostgreSQL service named in the deployment notes in `docs/architecture.md`. |
| Upstash | Hosted Redis service named in the deployment notes in `docs/architecture.md`. |
| Render | Hosting platform named in the deployment notes in `docs/architecture.md`. |
