---
status: accepted
date: 2026-08-27
decision-makers: project maintainers
---

# Status transition rules live in code as data, not in the database

## Context and Problem Statement

A parcel moves through five statuses in a fixed order: PENDING, PICKED_UP, IN_TRANSIT,
OUT_FOR_DELIVERY, DELIVERED. The database enum in `prisma/schema.prisma` can limit a column to those
five values, but it cannot say that PENDING may only move to PICKED_UP. Every status change writes a
history row, so an illegal or repeated move would put a false row in the audit trail. Where should
the allowed moves be written down?

## Decision Drivers

* An illegal or repeated move must never write a history row
* The rules must be readable in one place
* The rules must be testable without a database

## Considered Options

* A frozen transition table in code, in a module that imports nothing
* Database check constraints or triggers
* A state machine library
* Rules inside the controller

## Decision Outcome

Chosen option: "A frozen transition table in code, in a module that imports nothing", because the
allowed moves are one object, `TRANSITIONS`, in `src/domain/parcelStatus.js`. `updateStatus` in
`src/modules/parcels/parcels.service.js` calls `explainTransition` before it writes, and setting a
parcel to the status it already has is rejected.

### Consequences

* Good, because the rules are one object. Changing them is a small edit in `src/domain/parcelStatus.js`.
* Good, because the module can be tested without a database. No test exists yet.
* Good, because a 409 response names the current status, the requested status and the allowed next
  statuses (`allowedNext`).
* Good, because `src/modules/parcels/parcels.schemas.js` builds its status enum from `STATUS_ORDER`
  in the same module, so it follows automatically.
* Bad, because a direct SQL update can still break the rules. The database does not enforce them.
* Bad, because adding a status means changing the Prisma enum in `prisma/schema.prisma` and the
  `TRANSITIONS` object together.

### Confirmation

`src/domain/parcelStatus.js` imports nothing. `updateStatus` calls `explainTransition` before the
update. A change to `TRANSITIONS` should be reviewed with the 409 cases in
`ParcelFlow.postman_collection.json` in mind.

## Pros and Cons of the Options

### Database check constraints or triggers

* Good, because they apply to any writer, including direct SQL.
* Bad, because they are harder to read and change, and every rule change needs a migration (inferred).

### A state machine library

* Good, because it gives a ready-made model and diagrams.
* Bad, because it is one more dependency for five states (inferred: not used in the repository).

### Rules inside the controller

* Good, because it means fewer files.
* Bad, because it breaks the layering in `docs/architecture.md` section 3, where business rules belong
  in services and the domain module.

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence:
`src/domain/parcelStatus.js` (first added 2026-08-27), `src/modules/parcels/parcels.service.js`
(`updateStatus`), `prisma/schema.prisma` (`enum ParcelStatus`). The original reasoning was not
recorded; points marked (inferred) are reconstructed. Related legacy note: `docs/architecture.md`
ADR-010 and section 6.

Documents disagree with the code on this point: the Bengali project document in `docs/` (cover
table) says there are 8 valid transitions. The code has 4 (`TRANSITIONS`), and the code is the
reference. See [arc42 §11](../02-arc42/11-risks-and-technical-debt.md).
