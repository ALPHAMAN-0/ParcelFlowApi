---
status: accepted
date: 2026-08-27
decision-makers: project maintainers
---

# Status changes use a conditional update instead of row locks

## Context and Problem Statement

Two staff members can try to advance the same parcel at the same moment. Both would pass the
transition check, and both would write a history row, which would break the append-only history.
How should concurrent status changes be kept safe, without locking rows for the whole request?

## Decision Drivers

* Two concurrent changes must not both succeed, and must not write two history rows
* No lock is held across the HTTP request
* The loser gets a clear answer the client can act on

## Considered Options

* An `updateMany` conditional on the status that was just read, rolled back when zero rows match
* A row lock with `SELECT ... FOR UPDATE` before the check (inferred)
* Serializable transaction isolation (inferred)

## Decision Outcome

Chosen option: "An `updateMany` conditional on the status that was just read", because
`updateStatus` in `src/modules/parcels/parcels.service.js` updates only where `id` and the status it
read still match. If zero rows change, the transaction is rolled back and the caller gets
409 `STATUS_CONFLICT`. No history row is written for the loser.

### Consequences

* Good, because the second of two concurrent changes gets 409 `STATUS_CONFLICT` and no second history row.
* Good, because no row lock is held while the request runs.
* Bad, because the client must reload and retry after a conflict.
* Bad, because the same pattern is not used everywhere. `assignStaff` in the same file reads and
  then writes in separate statements (see [arc42 §11](../02-arc42/11-risks-and-technical-debt.md), R-05).
* Bad, because no automated test covers the race yet (see [RTM](../05-rtm/README.md), NFR-08 and NFR-13).

### Confirmation

Review checks that `updateStatus` keeps the status in the `where` clause of its `updateMany`
and that the history row is written in the same transaction. No automated check of the race exists
yet (arc42 §10, QS-01 says "None").

## Pros and Cons of the Options

### Row lock before the check

* Good, because the check and the write see the same row.
* Bad, because the lock is held across more work, and it needs a pattern the code does not use
  (inferred).

### Serializable isolation

* Good, because the database enforces the ordering for the whole transaction.
* Bad, because it raises the chance of retries, and Prisma's interactive transactions run through
  one pooled connection (`connection_limit=1`, see [ADR-0003](0003-postgresql-with-prisma.md)) (inferred).

## More Information

Backfilled on 2026-12-06 from the code. Evidence: `src/modules/parcels/parcels.service.js`
(`updateStatus`, first added 2026-08-27), `prisma/schema.prisma`. The option names are reconstructed
(inferred). Related legacy note: `docs/architecture.md` ADR-014 (optimistic concurrency), which is
not yet a separate record; this ADR gives it one. The original reasoning was not recorded.
