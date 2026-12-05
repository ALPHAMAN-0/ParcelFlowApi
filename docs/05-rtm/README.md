# Requirements traceability matrix

Traced against commit `e6d2a9a` (the HEAD of the repository when these pages were written) on
2026-12-06. Static reading only: no tests were run and no code was changed. The functional
requirements (FR) come from `README.md`, from the endpoint reference and the roles section, and from
the code where the README is silent (marked `Inferred from code`). The non-functional requirements
(NFR) come from `docs/architecture.md` sections 4, 7, 8 and 11, and from the code and configuration.

**Status legend:** `Implemented` (code exists and does what the requirement says) ·
`Partial` (some of it exists) · `Not implemented` (stated but missing in code) ·
`Unverified` (code exists, but reading it cannot tell whether it works) · `Removed`
(dropped, kept for history).

## Functional requirements

| ID | Requirement | Source | Design | Implementation | Verification | Status |
|----|-------------|--------|--------|----------------|--------------|--------|
| FR-01 | A visitor can register a customer account. The role is always CUSTOMER and cannot be set in the request. | `README.md` | [§8](../02-arc42/08-crosscutting-concepts.md), [ADR-0005](../04-adr/0005-authorization-role-gate-and-scoped-queries.md) | `src/modules/auth/auth.service.js`, `src/modules/auth/auth.schemas.js` | `ParcelFlow.postman_collection.json` | Implemented |
| FR-02 | A user can log in with email and password and receive a bearer token. | `README.md` | [§8](../02-arc42/08-crosscutting-concepts.md), [ADR-0004](../04-adr/0004-stateless-jwt-user-reloaded-per-request.md) | `src/modules/auth/auth.service.js`, `src/utils/jwt.js` | `ParcelFlow.postman_collection.json` | Implemented |
| FR-03 | A signed-in user can read their own account details (GET /auth/me). | `README.md` | [§6](../02-arc42/06-runtime-view.md), [ADR-0004](../04-adr/0004-stateless-jwt-user-reloaded-per-request.md) | `src/modules/auth/auth.routes.js`, `src/middleware/authenticate.js` | None (no automated test) | Implemented |
| FR-04 | A customer or admin can create a parcel. It starts in PENDING with a tracking code and a first history row (POST /parcels). | `README.md` | [§6](../02-arc42/06-runtime-view.md), [ADR-0003](../04-adr/0003-postgresql-with-prisma.md) | `src/modules/parcels/parcels.service.js`, `src/modules/parcels/parcels.routes.js`, `src/utils/trackingCode.js` | `ParcelFlow.postman_collection.json` | Implemented |
| FR-05 | A user can list the parcels they may see, with filters for status, pickup area, delivery area and tracking code, plus paging and sorting (GET /parcels). | `README.md` | [§5](../02-arc42/05-building-block-view.md), [ADR-0005](../04-adr/0005-authorization-role-gate-and-scoped-queries.md) | `src/modules/parcels/parcels.service.js`, `src/modules/parcels/parcels.schemas.js` | None (no automated test) | Implemented |
| FR-06 | A user can look up a parcel by tracking code and see its history. Another user's code returns 404 (GET /parcels/:trackingCode). | `README.md` | [§5](../02-arc42/05-building-block-view.md), [ADR-0005](../04-adr/0005-authorization-role-gate-and-scoped-queries.md) | `src/modules/parcels/parcels.service.js`, `src/modules/parcels/parcels.routes.js` | None (no automated test) | Implemented |
| FR-07 | A user can read a parcel's history, oldest first (GET /parcels/:id/history). | `README.md` | [§5](../02-arc42/05-building-block-view.md), [ADR-0005](../04-adr/0005-authorization-role-gate-and-scoped-queries.md) | `src/modules/parcels/parcels.service.js` | `ParcelFlow.postman_collection.json` | Implemented |
| FR-08 | Delivery staff can advance the status of their assigned parcels, and admins can advance any parcel. Customers get 403 (PATCH /parcels/:id/status). | `README.md` | [§6](../02-arc42/06-runtime-view.md), [ADR-0005](../04-adr/0005-authorization-role-gate-and-scoped-queries.md) | `src/modules/parcels/parcels.routes.js`, `src/modules/parcels/parcels.service.js` | `ParcelFlow.postman_collection.json` | Implemented |
| FR-09 | An illegal or repeated status move is rejected with 409, and the response lists the allowed next statuses. | `README.md` | [§5](../02-arc42/05-building-block-view.md), [ADR-0006](../04-adr/0006-status-transition-rules-as-code.md) | `src/domain/parcelStatus.js` | `ParcelFlow.postman_collection.json` | Implemented |
| FR-10 | An admin can assign a delivery staff member to a parcel, or clear the assignment (PATCH /parcels/:id/assign). Non-staff targets get 422 and delivered parcels get 409. | `README.md` | [§5](../02-arc42/05-building-block-view.md), [ADR-0005](../04-adr/0005-authorization-role-gate-and-scoped-queries.md) | `src/modules/parcels/parcels.service.js`, `src/modules/parcels/parcels.routes.js` | None (the Postman request has no assertion) | Implemented |
| FR-11 | An admin can read aggregate statistics: counts by status and role, delivery rate, average delivery time and top areas (GET /admin/stats). Other roles get 403. | `README.md` | [§8](../02-arc42/08-crosscutting-concepts.md), [ADR-0005](../04-adr/0005-authorization-role-gate-and-scoped-queries.md) | `src/modules/admin/admin.service.js`, `src/modules/admin/admin.routes.js` | `ParcelFlow.postman_collection.json` (403 case only) | Implemented |
| FR-12 | An admin can list users, filter by role and search by name or email (GET /admin/users). | `README.md` | [§5](../02-arc42/05-building-block-view.md), [ADR-0005](../04-adr/0005-authorization-role-gate-and-scoped-queries.md) | `src/modules/admin/admin.service.js`, `src/modules/admin/admin.schemas.js` | None (no automated test) | Implemented |
| FR-13 | An admin can change a user's role (PATCH /admin/users/:id/role). Demoting staff releases their undelivered parcels. An admin cannot change their own role. | `README.md` | [§6](../02-arc42/06-runtime-view.md), [ADR-0005](../04-adr/0005-authorization-role-gate-and-scoped-queries.md) | `src/modules/admin/admin.service.js`, `src/modules/admin/admin.routes.js` | None (no automated test) | Implemented |
| FR-14 | The service reports its name, version and route prefixes (GET /), and offers shallow and deep health checks (GET /health, GET /health/db). | `README.md` | [§5](../02-arc42/05-building-block-view.md), [§7](../02-arc42/07-deployment-view.md) | `src/app.js` | None (Postman requests have no assertion) | Implemented |
| FR-15 | Developers can seed users and sample parcels for local work (npm run db:seed). | `README.md` | [§7](../02-arc42/07-deployment-view.md) | `prisma/seed.js` | None (no automated test) | Implemented |
| FR-16 | Tracking codes are matched without regard to letter case or surrounding spaces when a parcel is looked up. | Inferred from code | [§5](../02-arc42/05-building-block-view.md) | `src/utils/trackingCode.js`, `src/modules/parcels/parcels.schemas.js` | None (no automated test) | Implemented |

## Non-functional requirements

| ID | Requirement | Source | Design | Implementation | Verification | Status |
|----|-------------|--------|--------|----------------|--------------|--------|
| NFR-01 | Passwords are stored only as bcrypt hashes. The cost factor is configurable from 4 to 15. Passwords over 72 characters are rejected. | `docs/architecture.md` section 7 | [§8](../02-arc42/08-crosscutting-concepts.md) | `src/utils/password.js`, `src/config/env.js`, `src/modules/auth/auth.schemas.js` | None (no automated test) | Implemented |
| NFR-02 | Login does not reveal whether an email is registered. Unknown and wrong-password cases return the same 401 and take similar time. Registration does reveal it, through EMAIL_TAKEN. | `docs/architecture.md` section 7 | [§8](../02-arc42/08-crosscutting-concepts.md), [§10](../02-arc42/10-quality-requirements.md) (QS-06), [§11](../02-arc42/11-risks-and-technical-debt.md) (R-03) | `src/modules/auth/auth.service.js` | `ParcelFlow.postman_collection.json` | Partial |
| NFR-03 | Login is limited to 10 attempts per 15 minutes, and tracking lookups to 60 per minute, per client IP. | `README.md`, `docs/architecture.md` section 7 | [§10](../02-arc42/10-quality-requirements.md) (QS-05), [§11](../02-arc42/11-risks-and-technical-debt.md) (R-01, R-02) | `src/middleware/rateLimit.js`, `src/config/env.js`, `src/modules/auth/auth.routes.js`, `src/modules/parcels/parcels.routes.js` | None (limiters are skipped when NODE_ENV is test) | Partial |
| NFR-04 | Request bodies are limited to 100 kb, and unknown keys in validated input are rejected with 422. | `README.md` | [§8](../02-arc42/08-crosscutting-concepts.md) | `src/app.js`, `src/middleware/validate.js` | None (no automated test) | Implemented |
| NFR-05 | The process refuses to start when configuration is missing or invalid, including a JWT_SECRET shorter than 32 characters. | `README.md`, `docs/architecture.md` section 8 | [§8](../02-arc42/08-crosscutting-concepts.md), [§2](../02-arc42/02-architecture-constraints.md) | `src/config/env.js` | None (no automated test) | Implemented |
| NFR-06 | Every response and error carries a request ID. The same ID is in the X-Request-Id header and the JSON log lines. | `README.md`, `docs/architecture.md` section 8 | [§8](../02-arc42/08-crosscutting-concepts.md), [§6](../02-arc42/06-runtime-view.md) | `src/middleware/requestId.js`, `src/middleware/requestLogger.js`, `src/middleware/errorHandler.js`, `src/lib/logger.js` | None (no automated test) | Implemented |
| NFR-07 | The status history is append-only. Creation and each status change write the parcel and its history row in one transaction. | `README.md`, `docs/architecture.md` section 5 | [§5](../02-arc42/05-building-block-view.md), [§6](../02-arc42/06-runtime-view.md), [ADR-0003](../04-adr/0003-postgresql-with-prisma.md) | `src/modules/parcels/parcels.service.js` | None (no automated test) | Implemented |
| NFR-08 | Two concurrent status changes on one parcel cannot both succeed. The second gets 409 STATUS_CONFLICT and no second history row. | `README.md`, `docs/architecture.md` section 4 | [§6](../02-arc42/06-runtime-view.md), [ADR-0007](../04-adr/0007-conditional-update-for-status-changes.md), [§10](../02-arc42/10-quality-requirements.md) (QS-01) | `src/modules/parcels/parcels.service.js` | None (no automated test) | Implemented |
| NFR-09 | Tracking codes are unpredictable and unique. They come from a cryptographic random source, the database enforces uniqueness, and a collision is retried. | `README.md`, `docs/architecture.md` section 8 | [§8](../02-arc42/08-crosscutting-concepts.md), [§10](../02-arc42/10-quality-requirements.md) | `src/utils/trackingCode.js`, `src/modules/parcels/parcels.service.js`, `prisma/schema.prisma` | None (no automated test) | Implemented |
| NFR-10 | The liveness check does not touch the database. The readiness check returns 503 DATABASE_UNAVAILABLE when the database is unreachable. | `README.md` | [§8](../02-arc42/08-crosscutting-concepts.md), [§10](../02-arc42/10-quality-requirements.md) (QS-09) | `src/app.js`, `src/middleware/errorHandler.js` | None (no automated test) | Implemented |
| NFR-11 | On SIGTERM or SIGINT the server stops accepting connections, finishes in-flight requests, disconnects the database and exits within 10 seconds. | `docs/architecture.md` section 8 | [§8](../02-arc42/08-crosscutting-concepts.md) | `src/server.js` | None (no automated test) | Implemented |
| NFR-12 | Secrets are not committed. The .env file is git-ignored, and .env.example holds placeholder values for secrets. | `README.md`, `.gitignore` | [§7](../02-arc42/07-deployment-view.md), [§8](../02-arc42/08-crosscutting-concepts.md), [§11](../02-arc42/11-risks-and-technical-debt.md) (R-06) | `.gitignore`, `.env.example` | None (no automated test) | Partial |
| NFR-13 | Automated tests cover the transition table, record scope for each role, the 409 race and the login path. | `docs/architecture.md` section 11 (roadmap) | [§11](../02-arc42/11-risks-and-technical-debt.md) (R-04) | None (no test files in the repository) | None (no automated test) | Not implemented |
| NFR-14 | Every response uses one envelope: a success flag with data or meta, or a failure with a stable error code, a message and the request ID. Clients branch on the code. | `README.md` (Response format) | [§8](../02-arc42/08-crosscutting-concepts.md#response-format) | `src/utils/response.js`, `src/middleware/errorHandler.js` | None (no automated test) | Implemented |

## Coverage summary

| Measure | Count |
|---------|-------|
| Requirements | 30 (16 FR, 14 NFR) |
| With an automated check (Postman assertions; no script runs them) | 8 |
| With a test that a script runs | 0 |
| Implemented / Partial / Not implemented / Unverified / Removed | 26 / 3 / 1 / 0 / 0 |

Added in this update: FR-16 and NFR-14 (missed by the earlier matrix). NFR-12 changed from
Implemented to Partial, because `.env` is not in `.gitignore`. No ID was renumbered or reused.

## Gaps

- **No automated test:** 22 of 30 requirements have no automated check: FR-03, FR-05, FR-06, FR-10,
  FR-12, FR-13, FR-14, FR-15, FR-16, NFR-01, NFR-03, NFR-04, NFR-05, NFR-06, NFR-07, NFR-08, NFR-09,
  NFR-10, NFR-11, NFR-12, NFR-13, NFR-14.
- **Automated check that no script runs:** the Postman collection holds 13 `pm.test` calls, which
  cover FR-01, FR-02, FR-04, FR-07, FR-08, FR-09, FR-11 (403 case only) and NFR-02. FR-10 and FR-14
  have requests with no assertion. `README.md` says the collection has 14 test scripts.
- **Stated but not implemented:** NFR-13, the automated test suite. `docs/architecture.md` section 11
  says the harness exists and the tests are missing. `package.json` has no test script.
- **Partial:** NFR-02 (registration reveals whether an email exists, R-03). NFR-03 (the limit is keyed
  on `req.ip`, and a proxy setting can make it weaker, R-01; if Redis fails, requests pass, R-02).
  NFR-12 (`.env` is not git-ignored, R-06; no real `.env` is committed).
- **Roadmap items not counted as requirements here:** a rate limit on registration
  (`docs/architecture.md` section 11 item 2), cursor-based paging and refresh tokens (section 11 item 7).
- **Documents that disagree with the code:** the Bengali project PDF and Word file in `docs/`
  (cover table) say 8 valid status transitions; the code and `README.md` have 4. The Postman count
  differs (see Gaps above). `docs/architecture.md` section 7 describes a limiter key and password
  length that the code does not use. See [arc42 §11](../02-arc42/11-risks-and-technical-debt.md).
