# 1. Introduction and goals

The service is the JSON REST backend for a parcel delivery operation. It has no user interface, so
clients are a separate frontend and API tools.

## Purpose

Customers create parcels and follow them. Admins assign delivery staff and read counts. Delivery
staff move parcels through a fixed status flow: PENDING, PICKED_UP, IN_TRANSIT, OUT_FOR_DELIVERY,
DELIVERED. Every status change is written to an append-only history table.

The service has no user interface, no email or SMS, no payment handling and no geolocation.
Sources: `README.md`, `docs/architecture.md` section 1.

## Requirements overview

The full list, with design, code, tests and status, is in the [RTM](../05-rtm/README.md). The key
features are:

- Register a customer account and log in with email and password (FR-01, FR-02, [RTM](../05-rtm/README.md#functional-requirements)).
- Create a parcel with a generated tracking code (FR-04).
- List, filter and sort parcels, scoped to what the caller may see (FR-05).
- Look up a parcel by tracking code, with its history (FR-06, FR-07).
- Advance a parcel's status along the fixed flow, with illegal moves rejected (FR-08, FR-09).
- Admin: assign staff, read statistics, list users and change roles (FR-10 to FR-13).
- Health checks: a shallow and a deep endpoint (FR-14).

The request flow is in [section 6](06-runtime-view.md).

## Quality goals

The priority order is (inferred) from the emphasis in `docs/architecture.md` section 1 and the code
comments. Details are in [section 10](10-quality-requirements.md).

| Priority | Goal (ISO 25010) | Motivation in this code | Requirement |
|----------|------------------|-------------------------|-------------|
| 1 | Reliability (data integrity) | Every status change writes one history row in the same transaction. Concurrent changes produce a 409, not a duplicate row. | NFR-07, NFR-08 ([RTM](../05-rtm/README.md#non-functional-requirements)) |
| 2 | Security (access) | Ownership is a `WHERE` clause in every read. Someone else's parcel returns 404. | FR-06, FR-08 ([RTM](../05-rtm/README.md#functional-requirements)) |
| 3 | Security (credentials) | bcrypt hashes, pinned JWT algorithm, identical login errors, and a rate limit on login. | NFR-01, NFR-02, NFR-03 ([RTM](../05-rtm/README.md#non-functional-requirements)) |
| 4 | Maintainability and operability | Request IDs on every error, JSON logs, separate liveness and readiness checks, and a fail-fast config check. | NFR-05, NFR-06, NFR-10 ([RTM](../05-rtm/README.md#non-functional-requirements)) |

## Stakeholders

| Role | Expectation |
|------|-------------|
| Customer | Books a parcel and checks where it is. |
| Delivery staff | Sees assigned parcels and records each step. |
| Admin | Assigns work, reads counts, manages roles. |
| API client developer | Uses a stable response envelope and stable error codes. The frontend is a separate repository, `parcelFlow_Frontend`, documented elsewhere. |
| Maintainer | Keeps the code, tests and docs in step. |

Roles come from `prisma/schema.prisma` (`enum Role`). The frontend relationship is described in
[section 3](03-context-and-scope.md).
