# ADR-0006: Status transition rules live in code as data, not in the database

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

**Legacy reference**: `docs/architecture.md` ADR-010 and section 6.

## Context

A parcel moves through five statuses in a fixed order: PENDING, PICKED_UP, IN_TRANSIT, OUT_FOR_DELIVERY, DELIVERED. The database enum in `prisma/schema.prisma` can limit a column to those five values. It cannot say that PENDING may only move to PICKED_UP. Every status change writes a history row, so an illegal or no-op move would put a false row in the audit trail.

## Decision

The allowed moves are a frozen object, `TRANSITIONS`, in `src/domain/parcelStatus.js`. That module imports nothing. `explainTransition` returns a reason and the allowed next statuses. `updateStatus` in `src/modules/parcels/parcels.service.js` calls it before writing. Setting a parcel to the status it already has is rejected.

## Alternatives Considered

### Alternative 1: Database check constraints or triggers
- **Pros**: Enforced for any writer, including direct SQL.
- **Cons**: Harder to read and to change. Needs a migration for each rule change.
- **Why not**: (inferred) The repository states that the rules can be read and tested without a database. The database is still the last line for the enum values only.

### Alternative 2: A state machine library
- **Pros**: Ready-made model and diagrams.
- **Cons**: One more dependency for five states.
- **Why not**: (inferred) Not used in the repository. The table is small enough to read in one place.

### Alternative 3: Rules inside the controller
- **Pros**: Fewer files.
- **Cons**: Breaks the layering in `docs/architecture.md` section 3, where controllers must not hold business logic.
- **Why not**: The layer rule places business rules in services and the domain module.

## Consequences

### Positive
- The rules are one object. Changing them is a small edit in `src/domain/parcelStatus.js`.
- The module can be tested without a database. No test exists yet.
- A 409 response names the current status, the requested one and the allowed next status.

### Negative
- A direct SQL update can still break the rules, because the database does not enforce them.
- Adding a status means changing the Prisma enum in `prisma/schema.prisma` and the `TRANSITIONS` object. The Zod enum in `src/modules/parcels/parcels.schemas.js` reads `STATUS_ORDER` from the same domain module, so it follows automatically.

### Risks
- Older project notes in the repository (the Bengali project PDF in the docs folder, cover table) say "8 valid transitions". The code has four. The code is the reference. See the risks chapter.
