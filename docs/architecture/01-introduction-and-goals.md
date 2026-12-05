# 1. Introduction and goals

## Purpose

ParcelFlow API is the JSON REST backend for a parcel delivery operation. Customers create parcels
and follow them. Admins assign delivery staff and read counts. Delivery staff move parcels through
a fixed status flow. Every status change is written to an append-only history table.

The service has no user interface, no email or SMS, no payment handling and no geolocation.
Source: `README.md`, `docs/architecture.md` section 1.

## Key features

- Register a customer account and log in with email and password (`src/modules/auth/`).
- Create a parcel with a generated tracking code (`src/modules/parcels/parcels.service.js`).
- List, filter and sort parcels, scoped to what the caller may see.
- Look up a parcel by tracking code, with its history.
- Advance a parcel's status along PENDING, PICKED_UP, IN_TRANSIT, OUT_FOR_DELIVERY, DELIVERED.
- Admin: assign staff, view stats, list users, change roles (`src/modules/admin/`).
- Health checks: the shallow and deep health endpoints (`src/app.js`).

The full endpoint list with examples is in `README.md`. The request flow is in
[section 6](06-runtime-view.md).

## Quality goals

The goals below come from the design intent in `docs/architecture.md` section 1 and the code
comments. The priority order is (inferred) from the emphasis in those sources.

| Priority | Goal | Why it matters in this code |
|----------|------|-----------------------------|
| 1 | History is trustworthy | Every status change writes one history row in the same transaction. Concurrent changes produce a 409, not a duplicate row. |
| 2 | Customers see only their own data | Ownership is a `WHERE` clause in every read. Someone else's parcel returns 404. |
| 3 | Credentials are protected | bcrypt hashes, pinned JWT algorithm, identical login errors, and a rate limit on login. |
| 4 | The service can be operated | Request IDs on every error, JSON logs, separate liveness and readiness checks, and a fail-fast config check. |

Details are in [section 10](10-quality-requirements.md).

## Stakeholders

| Role | Expectation |
|------|-------------|
| Customer | Books a parcel and checks where it is. |
| Delivery staff | Sees assigned parcels and records each step. |
| Admin | Assigns work, reads counts, manages roles. |
| API client developers | Use a stable response envelope and stable error codes. The frontend is a separate repository, `parcelFlow_Frontend`, documented separately. |
| Repository maintainers | Keep the code, tests and docs in step. |

Roles come from `prisma/schema.prisma` (`enum Role`). The frontend relationship is described in
[section 3](03-context-and-scope.md).
