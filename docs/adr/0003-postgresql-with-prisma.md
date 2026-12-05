# ADR-0003: PostgreSQL 16 accessed through Prisma 6

**Date**: 2026-08-27
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The date is the timestamp in the first migration folder name, `prisma/migrations/20260827092934_init`. The original decision date is unknown.

**Legacy reference**: `docs/architecture.md` ADR-006 (one Prisma client) and ADR-019 (pooled and direct URLs).

## Context

The data is relational. There are users, parcels and an append-only history table. Parcels and history reference users with foreign keys. Each status change must write a parcel update and a history row together. Filters need indexes on status, delivery area and owner. The deployment uses Neon, which has a pooled endpoint and a direct endpoint. The pooled endpoint cannot run schema changes.

## Decision

We store data in PostgreSQL 16. The code reads and writes it through Prisma 6, using the `prisma-client-js` generator. One shared client is exported from `src/lib/prisma.js`. The schema is `prisma/schema.prisma`. Migrations use `prisma migrate` through the npm scripts `db:migrate` and `db:deploy`.

## Alternatives Considered

### Alternative 1: Document database (for example MongoDB)
- **Pros**: Flexible documents.
- **Cons**: Foreign keys, `onDelete` rules and multi-row transactions would be done in application code.
- **Why not**: (inferred) The repository relies on foreign keys with `Restrict`, `SetNull` and `Cascade` rules in `prisma/schema.prisma`, and on transactions in `src/modules/parcels/parcels.service.js`.

### Alternative 2: Raw SQL with a driver only
- **Pros**: Full control of queries.
- **Cons**: No schema file, no generated types, and migrations written by hand.
- **Why not**: (inferred) The repository uses raw SQL once, for the average delivery time in `src/modules/admin/admin.service.js`. Everything else goes through Prisma.

### Alternative 3: Another ORM (for example Drizzle or Sequelize)
- **Pros**: Different query style.
- **Cons**: Not used here.
- **Why not**: (inferred) The repository does not compare ORMs. Prisma is already in use with migrations and a schema file.

## Consequences

### Positive
- The schema, indexes and foreign key rules live in one file, `prisma/schema.prisma`.
- Transactions cover the parcel change and its history row (`createParcel` and `updateStatus` in `src/modules/parcels/parcels.service.js`).
- `prisma/migrations/20260827092934_init/migration.sql` gives a reviewable starting point.

### Negative
- Two connection strings are needed in production: `DATABASE_URL` for runtime and `DIRECT_URL` for migrations.
- The pooled endpoint uses `connection_limit=1`, which serialises interactive transactions in the process.
- The schema has a `binaryTargets` list for two platforms. Both must stay in step with the build image.

### Risks
- The database enum can hold five statuses but cannot enforce the allowed moves. That rule lives in code (see ADR-0006).
- Prisma upgrades can change generated code. The `^6.19.3` range in `package.json` allows minor updates.
