# 7. Deployment view

The infrastructure diagram is in the C4 model: [C4 deployment view](../03-c4-model/05-deployment.md).

## What the repository provides

| Item | Present | Notes |
|------|---------|-------|
| `docker-compose.yml` | Yes | Local PostgreSQL 16 and optional Redis 7 containers. |
| `docker/init-test-db.sql` | Yes | Creates a second database for tests in the local container. |
| Application Dockerfile | No | Not in the repository. |
| CI workflow files | No | No workflow directory in the repository. |
| Hosting configuration (for example a Render blueprint) | No | Not in the repository. Hosting details come from `docs/architecture.md` section 9. |
| Node version pin | Yes | `.node-version` (22.18.0). |

## Local run

Commands from `package.json` and `README.md`. These were not run for this documentation.

| Step | Command | What it does |
|------|---------|--------------|
| Start containers | `npm run db:up` | `docker compose up -d` |
| Apply migrations | `npm run db:migrate` | `prisma migrate dev` |
| Seed data | `npm run db:seed` | `node prisma/seed.js`; prints the seeded accounts for development |
| Start with reload | `npm run dev` | Runs `src/server.js` with `node --watch` and `--env-file=.env` |
| Start without reload | `npm start` | `node src/server.js` |
| Check the stack | `npm run check` | Runs `scripts/check.sh` against `BASE_URL` (default `http://localhost:3000`) |
| Open the data browser | `npm run db:studio` | `prisma studio` |

## Production run (documented, not configured in this repository)

`docs/architecture.md` section 9 describes the hosted setup. It is not configured in this repository:
the repository has no Dockerfile, CI file or hosting file. The build step runs `prisma generate`, and
`npm run db:deploy` runs `prisma migrate deploy` (`DIRECT_URL`). The web service runs
`node src/server.js`. The diagram is in [C4 deployment view](../03-c4-model/05-deployment.md).

## Environments

| Environment | How it is reached |
|-------------|-------------------|
| Local | `http://localhost:3000` by default (`PORT`) |
| Hosted | Address set by the host (not in the repository) |
| Test | A separate database named by `TEST_DATABASE_URL`, used only when `NODE_ENV` is `test` |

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
| `BCRYPT_ROUNDS` | No (default 10, range 4 to 15) | `src/utils/password.js` |
| `REDIS_URL` | No | `src/middleware/rateLimit.js` |
| `RATE_LIMIT_LOGIN_WINDOW_MS` | No (default 900000) | `src/middleware/rateLimit.js` |
| `RATE_LIMIT_LOGIN_MAX` | No (default 10) | `src/middleware/rateLimit.js` |
| `RATE_LIMIT_TRACKING_WINDOW_MS` | No (default 60000) | `src/middleware/rateLimit.js` |
| `RATE_LIMIT_TRACKING_MAX` | No (default 60) | `src/middleware/rateLimit.js` |
| `SEED_ADMIN_EMAIL` | No (default in code) | `prisma/seed.js` |
| `SEED_ADMIN_PASSWORD` | No (default in code) | `prisma/seed.js` |
| `SEED_STAFF_PASSWORD` | No (default in code) | `prisma/seed.js` |
| `SEED_CUSTOMER_PASSWORD` | No (default in code) | `prisma/seed.js` |

`.env.example` lists every name with placeholder values. The real `.env` file is loaded with
`process.loadEnvFile()` outside production (`src/config/env.js`). In production the host injects the
variables.

**Known gap:** `.gitignore` does not list `.env`. Only `.env.example` is tracked, so no real `.env`
is committed today, but nothing stops one from being added. See [section 11](11-risks-and-technical-debt.md), R-06.

## Container images

Local containers: `postgres:16-alpine` and `redis:7-alpine` (`docker-compose.yml`). The Redis
container has no volume. The Postgres container has a named volume.

## Related

- [Section 2](02-architecture-constraints.md) lists the platform constraints.
- [Section 11](11-risks-and-technical-debt.md) lists deployment risks.
