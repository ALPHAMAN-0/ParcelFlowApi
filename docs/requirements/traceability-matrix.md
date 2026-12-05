# Requirements traceability matrix

**Date of this review**: 2026-12-05. Static reading only. No tests were run.

## Where the requirements come from

- **`README.md`**: functional requirements (FR), from the feature list, the endpoint reference and
  the roles section. Most FR rows have this source.
- **`docs/architecture.md`**: non-functional requirements (NFR) from sections 4, 7 and 8, and the
  roadmap in section 11.
- **Inferred from code**: a few rows come only from the code and comments. Those are marked in the
  Source column.
- **Not used as a requirement source**: the Bengali project PDF and DOCX in the docs folder, and
  `docs/overview.bn.html`. Only the cover page of the PDF was read. Its stack table is consistent
  with `README.md` except for one point listed under Gaps.

## Status legend

| Status | Meaning |
|--------|---------|
| Implemented | The code does what the requirement says. |
| Partial | The code does some of it, or has a known weakness that limits it. |
| Not implemented | Described in a document, but missing from the code. |
| Unverified | Cannot be decided by reading the code alone. None in this review. |

Design links point to the arc42 section or ADR that describes the design. Implementation paths are
files that contain the logic. Verification names the file with the check. The only file with automated
checks in the repository is the Postman collection, and no npm script runs it.

## Requirements

| ID | Requirement | Source | Design (arc42 / ADR) | Implementation | Verification | Status |
|----|-------------|--------|----------------------|----------------|--------------|--------|
| FR-01 | A visitor can register a customer account. The role is always CUSTOMER and cannot be set in the request. | `README.md` | [§8](../architecture/08-crosscutting-concepts.md), [ADR-0005](../adr/0005-authorization-role-gate-and-scoped-queries.md) | `src/modules/auth/auth.service.js`, `src/modules/auth/auth.schemas.js` | `ParcelFlow.postman_collection.json` | Implemented |
| FR-02 | A user can log in with email and password and receive a bearer token. | `README.md` | [§8](../architecture/08-crosscutting-concepts.md), [ADR-0004](../adr/0004-stateless-jwt-user-reloaded-per-request.md) | `src/modules/auth/auth.service.js`, `src/utils/jwt.js` | `ParcelFlow.postman_collection.json` | Implemented |
| FR-03 | A signed-in user can read their own account details (GET /auth/me). | `README.md` | [§6](../architecture/06-runtime-view.md), [ADR-0004](../adr/0004-stateless-jwt-user-reloaded-per-request.md) | `src/modules/auth/auth.routes.js`, `src/middleware/authenticate.js` | None (no automated test) | Implemented |
| FR-04 | A customer or admin can create a parcel. It starts in PENDING with a tracking code and a first history row (POST /parcels). | `README.md` | [§6](../architecture/06-runtime-view.md), [ADR-0003](../adr/0003-postgresql-with-prisma.md) | `src/modules/parcels/parcels.service.js`, `src/modules/parcels/parcels.routes.js`, `src/utils/trackingCode.js` | `ParcelFlow.postman_collection.json` | Implemented |
| FR-05 | A user can list the parcels they may see, with filters for status, pickup area, delivery area and tracking code, plus paging and sorting (GET /parcels). | `README.md` | [§5](../architecture/05-building-block-view.md), [ADR-0005](../adr/0005-authorization-role-gate-and-scoped-queries.md) | `src/modules/parcels/parcels.service.js`, `src/modules/parcels/parcels.schemas.js` | None (no automated test) | Implemented |
| FR-06 | A user can look up a parcel by tracking code and see its history. Another user's code returns 404 (GET /parcels/:trackingCode). | `README.md` | [§5](../architecture/05-building-block-view.md), [ADR-0005](../adr/0005-authorization-role-gate-and-scoped-queries.md) | `src/modules/parcels/parcels.service.js`, `src/modules/parcels/parcels.routes.js` | None (no automated test) | Implemented |
| FR-07 | A user can read a parcel's history, oldest first (GET /parcels/:id/history). | `README.md` | [§5](../architecture/05-building-block-view.md), [ADR-0005](../adr/0005-authorization-role-gate-and-scoped-queries.md) | `src/modules/parcels/parcels.service.js` | `ParcelFlow.postman_collection.json` | Implemented |
| FR-08 | Delivery staff can advance the status of their assigned parcels, and admins can advance any parcel. Customers get 403 (PATCH /parcels/:id/status). | `README.md` | [§6](../architecture/06-runtime-view.md), [ADR-0005](../adr/0005-authorization-role-gate-and-scoped-queries.md) | `src/modules/parcels/parcels.routes.js`, `src/modules/parcels/parcels.service.js` | `ParcelFlow.postman_collection.json` | Implemented |
| FR-09 | An illegal or repeated status move is rejected with 409, and the response lists the allowed next statuses. | `README.md` | [§5](../architecture/05-building-block-view.md), [ADR-0006](../adr/0006-status-transition-rules-as-code.md) | `src/domain/parcelStatus.js` | `ParcelFlow.postman_collection.json` | Implemented |
| FR-10 | An admin can assign a delivery staff member to a parcel, or clear the assignment (PATCH /parcels/:id/assign). Non-staff targets get 422 and delivered parcels get 409. | `README.md` | [§5](../architecture/05-building-block-view.md), [ADR-0005](../adr/0005-authorization-role-gate-and-scoped-queries.md) | `src/modules/parcels/parcels.service.js`, `src/modules/parcels/parcels.routes.js` | None (the Postman request has no assertion) | Implemented |
| FR-11 | An admin can read aggregate statistics: counts by status and role, delivery rate, average delivery time and top areas (GET /admin/stats). Other roles get 403. | `README.md` | [§8](../architecture/08-crosscutting-concepts.md), [ADR-0005](../adr/0005-authorization-role-gate-and-scoped-queries.md) | `src/modules/admin/admin.service.js`, `src/modules/admin/admin.routes.js` | `ParcelFlow.postman_collection.json` (403 case only) | Implemented |
| FR-12 | An admin can list users, filter by role and search by name or email (GET /admin/users). | `README.md` | [§5](../architecture/05-building-block-view.md), [ADR-0005](../adr/0005-authorization-role-gate-and-scoped-queries.md) | `src/modules/admin/admin.service.js`, `src/modules/admin/admin.schemas.js` | None (no automated test) | Implemented |
| FR-13 | An admin can change a user's role (PATCH /admin/users/:id/role). Demoting staff releases their undelivered parcels. An admin cannot change their own role. | `README.md` | [§6](../architecture/06-runtime-view.md), [ADR-0005](../adr/0005-authorization-role-gate-and-scoped-queries.md) | `src/modules/admin/admin.service.js`, `src/modules/admin/admin.routes.js` | None (no automated test) | Implemented |
| FR-14 | The service reports its name, version and route prefixes (GET /), and offers shallow and deep health checks (GET /health, GET /health/db). | `README.md` | [§5](../architecture/05-building-block-view.md), [§7](../architecture/07-deployment-view.md) | `src/app.js` | None (Postman requests have no assertion) | Implemented |
| FR-15 | Developers can seed users and sample parcels for local work (npm run db:seed). | `README.md` | [§7](../architecture/07-deployment-view.md) | `prisma/seed.js` | None (no automated test) | Implemented |
| NFR-01 | Passwords are stored only as bcrypt hashes. The cost factor is configurable from 4 to 15. Passwords over 72 characters are rejected. | `docs/architecture.md` section 7 | [§8](../architecture/08-crosscutting-concepts.md) | `src/utils/password.js`, `src/config/env.js`, `src/modules/auth/auth.schemas.js` | None (no automated test) | Implemented |
| NFR-02 | Login does not reveal whether an email is registered. Unknown and wrong-password cases return the same 401 and take similar time. Registration does reveal it, through EMAIL_TAKEN. | `docs/architecture.md` section 7 | [§8](../architecture/08-crosscutting-concepts.md), [§10](../architecture/10-quality-requirements.md) (QS-06), [§11](../architecture/11-risks-and-technical-debt.md) (R-03) | `src/modules/auth/auth.service.js` | `ParcelFlow.postman_collection.json` | Partial |
| NFR-03 | Login is limited to 10 attempts per 15 minutes, and tracking lookups to 60 per minute, per client IP. | `README.md`, `docs/architecture.md` section 7 | [§10](../architecture/10-quality-requirements.md) (QS-05), [§11](../architecture/11-risks-and-technical-debt.md) (R-01, R-02) | `src/middleware/rateLimit.js`, `src/config/env.js`, `src/app.js` | None (limiters are skipped when NODE_ENV is test) | Partial |
| NFR-04 | Request bodies are limited to 100 kb, and unknown keys in validated input are rejected with 422. | `README.md` | [§8](../architecture/08-crosscutting-concepts.md) | `src/app.js`, `src/middleware/validate.js` | None (no automated test) | Implemented |
| NFR-05 | The process refuses to start when configuration is missing or invalid, including a JWT_SECRET shorter than 32 characters. | `README.md`, `docs/architecture.md` section 8 | [§8](../architecture/08-crosscutting-concepts.md), [§2](../architecture/02-architecture-constraints.md) | `src/config/env.js` | None (no automated test) | Implemented |
| NFR-06 | Every response and error carries a request ID. The same ID is in the X-Request-Id header and the JSON log lines. | `README.md`, `docs/architecture.md` section 8 | [§8](../architecture/08-crosscutting-concepts.md), [§6](../architecture/06-runtime-view.md) | `src/middleware/requestId.js`, `src/middleware/requestLogger.js`, `src/middleware/errorHandler.js`, `src/lib/logger.js` | None (no automated test) | Implemented |
| NFR-07 | The status history is append-only. Creation and each status change write the parcel and its history row in one transaction. | `README.md`, `docs/architecture.md` section 5 | [§5](../architecture/05-building-block-view.md), [§6](../architecture/06-runtime-view.md), [ADR-0003](../adr/0003-postgresql-with-prisma.md) | `src/modules/parcels/parcels.service.js` | None (no automated test) | Implemented |
| NFR-08 | Two concurrent status changes on one parcel cannot both succeed. The second gets 409 STATUS_CONFLICT and no second history row. | `README.md`, `docs/architecture.md` section 4 | [§6](../architecture/06-runtime-view.md), [§10](../architecture/10-quality-requirements.md) (QS-01) | `src/modules/parcels/parcels.service.js` | None (no automated test) | Implemented |
| NFR-09 | Tracking codes are unpredictable and unique. They come from a cryptographic random source, the database enforces uniqueness, and a collision is retried. | `README.md`, `docs/architecture.md` section 8 | [§8](../architecture/08-crosscutting-concepts.md), [§10](../architecture/10-quality-requirements.md) | `src/utils/trackingCode.js`, `src/modules/parcels/parcels.service.js`, `prisma/schema.prisma` | None (no automated test) | Implemented |
| NFR-10 | The liveness check does not touch the database. The readiness check returns 503 DATABASE_UNAVAILABLE when the database is unreachable. | `README.md` | [§8](../architecture/08-crosscutting-concepts.md), [§10](../architecture/10-quality-requirements.md) (QS-09) | `src/app.js`, `src/middleware/errorHandler.js` | None (no automated test) | Implemented |
| NFR-11 | On SIGTERM or SIGINT the server stops accepting connections, finishes in-flight requests, disconnects the database and exits within 10 seconds. | `docs/architecture.md` section 8 | [§8](../architecture/08-crosscutting-concepts.md) | `src/server.js` | None (no automated test) | Implemented |
| NFR-12 | Secrets are not committed. The .env file is git-ignored, and .env.example holds placeholder values for secrets. | `README.md`, `.gitignore` | [§7](../architecture/07-deployment-view.md), [§8](../architecture/08-crosscutting-concepts.md) | `.gitignore`, `.env.example` | None (no automated test) | Implemented |
| NFR-13 | Automated tests cover the transition table, record scope for each role, the 409 race and the login path. | `docs/architecture.md` section 11 (roadmap) | [§11](../architecture/11-risks-and-technical-debt.md) (R-04) | None (no test files in the repository) | None (no automated test) | Not implemented |

## Coverage summary

- Requirements: 28 in total, 15 functional (FR) and 13 non-functional (NFR).
- Automated tests: 8 of 28 have an automated check. All 8 are assertions in
  `ParcelFlow.postman_collection.json`, which no npm script runs. FR-01, FR-02, FR-04, FR-07, FR-08,
  FR-09, FR-11 and NFR-02. FR-08 and FR-11 are covered only for the 403 case, not the success case.
- Status: 25 Implemented, 2 Partial (NFR-02, NFR-03), 1 Not implemented (NFR-13), 0 Unverified.
- Partial or missing: 3 (NFR-02, NFR-03, NFR-13).

## Gaps

### Requirements without automated tests

FR-03, FR-05, FR-06, FR-10, FR-12, FR-13, FR-14, FR-15, NFR-01, NFR-03, NFR-04, NFR-05, NFR-06,
NFR-07, NFR-08, NFR-09, NFR-10, NFR-11, NFR-12, NFR-13. That is 20 of 28.

### Documented features missing from the code

- NFR-13: the automated test suite. `docs/architecture.md` section 11 says the harness exists and the
  tests are missing. `package.json` has no test script.
- Roadmap items that are not counted as requirements here: a rate limit on registration
  (`docs/architecture.md` section 11 item 2), cursor-based paging and refresh tokens (section 11 item 7).

### Documents that disagree with the code

These are not missing features, but a reader would be misled.

- The Bengali project PDF in the docs folder (cover table) says 8 valid status
  transitions. The code and `README.md` have 4.
- `README.md` says the Postman collection has 14 test scripts. The file has 13 test calls.
- The limiter key and minimum password length described in `docs/architecture.md` section 7 do not
  match the code. See [§11](../architecture/11-risks-and-technical-debt.md).
