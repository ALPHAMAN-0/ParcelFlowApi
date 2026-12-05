---
status: accepted
date: 2026-08-27
decision-makers: project maintainers
---

# Authorization is two questions: role gate and scoped queries

## Context and Problem Statement

Two checks are often merged into one: "may this role call this endpoint?" and "may this user see
this record?". Merging them causes one of two problems. Either the check sits in the wrong place,
or a denial reveals that a record exists. A customer who asks for another customer's parcel should
not learn that the parcel exists. Where should each check live?

## Decision Drivers

* A forgotten check must not leak a row
* A denial must not reveal that a record exists
* Route-level rules are visible in one place

## Considered Options

* Two checks: a role gate in middleware, and a scope condition in the query
* Role checks only, then a check after fetching the row
* One central policy file for all rules
* Return 403 for records that belong to someone else

## Decision Outcome

Chosen option: "Two checks: a role gate in middleware, and a scope condition in the query",
because the row never leaves the database when the caller may not see it, and the caller gets 404,
not 403, for another user's record.

1. `authorize(...roles)` in `src/middleware/authorize.js` answers "may this role call this endpoint?".
   A denial is 403 `FORBIDDEN`. The admin router calls `adminRouter.use(authenticate, authorize('ADMIN'))`
   once in `src/modules/admin/admin.routes.js`.
2. `scopeFor(user)` in `src/modules/parcels/parcels.service.js` returns a `WHERE` fragment that is
   spread into every parcel read and update. A row outside the scope is not found, so the answer is
   404 `PARCEL_NOT_FOUND`.

### Consequences

* Good, because ownership is enforced in the query, so there is no separate check to forget in a handler.
* Good, because a customer cannot tell whether someone else's tracking code exists.
* Bad, because every new read or write on parcels must include `scopeFor(user)`. A missed call is a data leak.
* Bad, because `assignStaff` in the same file does not use `scopeFor`. It relies on the admin-only
  route. This is deliberate but easy to miss.
* Bad, because no automated test covers `scopeFor` yet (see [RTM](../05-rtm/README.md), NFR-13).

### Confirmation

Review checks that each parcel query in `src/modules/parcels/parcels.service.js` spreads
`scopeFor(user)`. The role gates are visible in `src/modules/parcels/parcels.routes.js` and
`src/modules/admin/admin.routes.js`. There is no automated check yet.

## Pros and Cons of the Options

### Role checks only, then a check after fetching the row

* Good, because it is simple to read.
* Bad, because the row leaves the database before the check, and a forgotten check leaks data.

### One central policy file

* Good, because every rule is in one place.
* Bad, because it adds indirection. The repository keeps the rules next to the queries (inferred).

### 403 for other people's records

* Good, because the error is clearer for the caller.
* Bad, because it confirms that the record exists. The code returns `PARCEL_NOT_FOUND` for both
  "unknown" and "not yours".

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence:
`src/middleware/authorize.js`, `src/modules/parcels/parcels.service.js` (`scopeFor`, first added
2026-08-27), `src/modules/admin/admin.routes.js`, `src/modules/parcels/parcels.routes.js`. The
original reasoning was not recorded; points marked (inferred) are reconstructed. Related legacy
note: `docs/architecture.md` ADR-009.
