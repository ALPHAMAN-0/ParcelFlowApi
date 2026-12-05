---
status: accepted
date: 2026-08-27
decision-makers: project maintainers
---

# Use PostgreSQL 16 accessed through Prisma 6

## Context and Problem Statement

The data is relational. There are users, parcels and an append-only history table. Parcels and
history reference users with foreign keys. Each status change must write a parcel update and a
history row together. Filters need indexes on status, delivery area and owner. Which data store
and data-access layer should the service use?

## Decision Drivers

* Foreign keys and multi-row transactions for the parcel and its history
* Schema and indexes in one reviewable file
* Migrations tracked in the repository
* A hosted PostgreSQL with a pooled and a direct endpoint (documented in `docs/architecture.md`)

## Considered Options

* PostgreSQL 16 with Prisma 6
* A document database (for example MongoDB)
* PostgreSQL 16 with a driver and raw SQL only
* Another ORM (for example Drizzle or Sequelize)

## Decision Outcome

Chosen option: "PostgreSQL 16 with Prisma 6", because the relational rules (foreign keys with
`Restrict`, `SetNull` and `Cascade`, and transactions) are expressed in `prisma/schema.prisma`
and used by the services, and Prisma gives generated types and migrations.

### Consequences

* Good, because the schema, indexes and foreign key rules live in `prisma/schema.prisma`.
* Good, because the parcel change and its history row are written in one transaction
  (`createParcel` and `updateStatus` in `src/modules/parcels/parcels.service.js`).
* Good, because `prisma/migrations/20260827092934_init/migration.sql` is a reviewable starting point.
* Bad, because two connection strings are needed in production: `DATABASE_URL` for runtime and
  `DIRECT_URL` for migrations.
* Bad, because the pooled endpoint uses `connection_limit=1` (noted in the schema comments), which
  serialises interactive transactions in one process.
* Bad, because complex reporting needs raw SQL. The average delivery time uses `$queryRaw` in
  `src/modules/admin/admin.service.js`.
* Bad, because Prisma upgrades can change generated code. The `^6.19.3` range allows minor updates.

### Confirmation

`package.json` depends on `@prisma/client` and `prisma`. `prisma/schema.prisma` declares
`provider = "postgresql"`. A query that bypasses the shared client in `src/lib/prisma.js` should
fail code review.

## Pros and Cons of the Options

### Document database (MongoDB)

* Good, because documents are flexible.
* Bad, because foreign keys, `onDelete` rules and multi-row transactions would be written in
  application code (inferred).

### PostgreSQL with raw SQL only

* Good, because it gives full control of queries.
* Bad, because there is no schema file, no generated types and hand-written migrations (inferred).

### Another ORM (Drizzle or Sequelize)

* Good, because it has a different query style.
* Bad, because it is not used here, and Prisma already has the schema file and migrations
  (inferred: the repository does not compare ORMs).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. The date is the
timestamp in the first migration folder name, `prisma/migrations/20260827092934_init`, and the
first commit that added `prisma` to `package.json` (2026-08-27). Evidence: `prisma/schema.prisma`,
`prisma/migrations/`, `src/lib/prisma.js`, `docker-compose.yml` (`postgres:16-alpine`).
The original reasoning was not recorded; points marked (inferred) are reconstructed.
Related legacy notes: `docs/architecture.md` ADR-006 (one Prisma client) and ADR-019 (pooled and
direct URLs).
