# ADR-0005: Authorization is two questions: role gate and scoped queries

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

**Legacy reference**: `docs/architecture.md` ADR-009. Cited by `src/middleware/authorize.js`.

## Context

Two checks are often merged into one: "may this role call this endpoint?" and "may this user see this parcel?". Merging them causes one of two problems. Either the check is in the wrong place, or a denial reveals that a record exists. A customer asking for another customer's parcel should not learn that the parcel exists.

## Decision

The two questions are answered in two places.

1. `authorize(...roles)` in `src/middleware/authorize.js` answers "may this role call this endpoint?". A denial is 403. Admin routes call `router.use(authenticate, authorize('ADMIN'))` once in `src/modules/admin/admin.routes.js`.
2. `scopeFor(user)` in `src/modules/parcels/parcels.service.js` returns a `WHERE` fragment. It is spread into every parcel read and update. A row outside the scope is not found, so the answer is 404.

## Alternatives Considered

### Alternative 1: Role checks only, then a check after fetching the row
- **Pros**: Simple to read.
- **Cons**: The row leaves the database before the check. A forgotten check leaks data.
- **Why not**: `docs/architecture.md` section 7 states that the codebase has no post-fetch ownership check, because an out-of-scope row never leaves the database.

### Alternative 2: One central policy file
- **Pros**: Every rule in one place.
- **Cons**: More indirection.
- **Why not**: (inferred) The repository keeps the rules near the queries. ADR-009 in the legacy list names the trade-off: visibility rules live in services, not in one policy file.

### Alternative 3: Return 403 for other people's records
- **Pros**: Clearer error for the caller.
- **Cons**: Confirms that the record exists.
- **Why not**: 404 is the chosen answer so that existence is not disclosed. `src/modules/parcels/parcels.service.js` returns `PARCEL_NOT_FOUND` for both cases.

## Consequences

### Positive
- Ownership is enforced in the query, so there is no separate check to forget in a single handler.
- A customer cannot tell whether someone else's tracking code exists.

### Negative
- Every new read or write on parcels must include `scopeFor(user)`. A missed call is a data leak.
- `assignStaff` in the same file does not use `scopeFor`. It relies on the admin-only route. This is deliberate but easy to miss.

### Risks
- No automated test covers `scopeFor` yet. `docs/architecture.md` section 11 lists it as the first test target.
