# 7. Deployment view

## What the repository provides

| Item | Present | Notes |
|------|---------|-------|
| `docker-compose.yml` | Yes | Local PostgreSQL 16 and optional Redis 7 containers. |
| `docker/init-test-db.sql` | Yes | Creates a second database, `parcelflow_test`, in the local container. |
| Application Dockerfile | No | Not in the repository. |
| CI workflow files | No | No workflow directory in the repository. |
| Hosting configuration (for example a Render blueprint) | No | Not in the repository. Hosting details come from `docs/architecture.md` section 9. |
| Node version pin | Yes | `.node-version` (22.18.0). |

## Local run

Commands from `package.json` and `README.md`:

| Step | Command | What it does |
|------|---------|--------------|
| Start containers | `npm run db:up` | `docker compose up -d` |
| Apply migrations | `npm run db:migrate` | `prisma migrate dev` |
| Seed data | `npm run db:seed` | `node prisma/seed.js` |
| Start with reload | `npm run dev` | Runs `src/server.js` with `node --watch` and the env file option |
| Start without reload | `npm start` | `node src/server.js` |
| Check the stack | `npm run check` | Runs `scripts/check.sh` |

## Production run

`docs/architecture.md` section 9 describes the hosted setup. It is not configured in this repository.

```mermaid
flowchart LR
    Client["Client"] -->|"HTTPS"| Web["Web service running node src/server.js"]
    Web -->|"DATABASE_URL runtime queries"| Pooled[("Neon pooled endpoint")]
    Build["Build step runs prisma generate"] -->|"DIRECT_URL migrations"| Direct[("Neon direct endpoint")]
    Web -.->|"REDIS_URL optional"| Upstash[("Upstash Redis")]
    Build --> Web
```

The existing `docs/diagrams/deployment.mmd` file shows the same topology.

Migrations run with `npm run db:deploy` (`prisma migrate deploy`). Local development uses
`npm run db:migrate`.

## Environment variables

Names only. Values are never stored in this document. The full list with purposes is in `README.md`.
The Zod schema in `src/config/env.js` is the source of truth.

| Variable | Required | Used by |
|----------|----------|---------|
| `NODE_ENV` | No (default `development`) | Logging, error detail, `.env` loading |
| `PORT` | No (default 3000) | `src/server.js` |
| `DATABASE_URL` | Yes | `src/lib/prisma.js` through `prisma/schema.prisma` |
| `DIRECT_URL` | No in code, required for migrations | `prisma/schema.prisma` |
| `TEST_DATABASE_URL` | No | `src/config/env.js` when `NODE_ENV` is `test` |
| `JWT_SECRET` | Yes, at least 32 characters | `src/utils/jwt.js` |
| `JWT_EXPIRES_IN` | No (default `1d`) | `src/utils/jwt.js` |
| `BCRYPT_ROUNDS` | No (default 10) | `src/utils/password.js` |
| `REDIS_URL` | No | `src/middleware/rateLimit.js` |
| `RATE_LIMIT_LOGIN_WINDOW_MS` | No (default 900000) | `src/middleware/rateLimit.js` |
| `RATE_LIMIT_LOGIN_MAX` | No (default 10) | `src/middleware/rateLimit.js` |
| `RATE_LIMIT_TRACKING_WINDOW_MS` | No (default 60000) | `src/middleware/rateLimit.js` |
| `RATE_LIMIT_TRACKING_MAX` | No (default 60) | `src/middleware/rateLimit.js` |
| `SEED_ADMIN_EMAIL` | No | `prisma/seed.js` |
| `SEED_ADMIN_PASSWORD` | No (default in code) | `prisma/seed.js` |
| `SEED_STAFF_PASSWORD` | No (default in code) | `prisma/seed.js` |
| `SEED_CUSTOMER_PASSWORD` | No (default in code) | `prisma/seed.js` |

`.env.example` lists every name with placeholder values. The real env file is ignored by git
(`.gitignore`). In production the env file is not loaded. The host injects variables (`src/config/env.js`).

## Container images

Local containers: `postgres:16-alpine` and `redis:7-alpine` (`docker-compose.yml`). The Redis
container has no volume. The Postgres container has a named volume.

## Related

- [Section 2](02-architecture-constraints.md) lists the platform constraints.
- [Section 11](11-risks-and-technical-debt.md) lists deployment risks.
