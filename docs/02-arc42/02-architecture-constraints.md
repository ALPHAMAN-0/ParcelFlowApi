# 2. Architecture constraints

## Technical constraints

| Constraint | Source | Effect |
|------------|--------|--------|
| Node.js 22 or newer. Pinned to 22.18.0 for local work. | `package.json` (`engines`), `.node-version` | `process.loadEnvFile()` is used, so Node 22 is required. See [ADR-0002](../04-adr/0002-node-express-esm-api.md). |
| ES modules (`"type": "module"`) | `package.json` | Imports include the file extension. No build step. |
| PostgreSQL 16 | `docker-compose.yml` (image `postgres:16-alpine`), `README.md` | The only required data store. |
| Prisma 6 with a schema file | `package.json`, `prisma/schema.prisma` | Schema and migrations are Prisma's. See [ADR-0003](../04-adr/0003-postgresql-with-prisma.md). |
| Two database URLs in production | `prisma/schema.prisma` (`directUrl`), `README.md` | `DIRECT_URL` is for migrations. `DATABASE_URL` is the pooled runtime URL. |
| Pooled connection limit of 1 | `prisma/schema.prisma` comments, `README.md`, `docs/architecture.md` section 9 | Interactive transactions are serialised in one process. |
| Pure JavaScript password hashing | `src/utils/password.js` | No native build step. Slower than a native binding. |
| Redis is optional | `src/middleware/rateLimit.js`, `.env.example` | Without `REDIS_URL` the rate-limit counters are per process. |
| Body size limit of 100 kb | `src/app.js` | Larger bodies get 413. |
| Hosting on Render with Neon and Upstash (documented, not configured in the repository) | `docs/architecture.md` section 9, `src/server.js` comment (`PORT` set by the platform) | No hosting file is in the repository. See [section 7](07-deployment-view.md). |

## Organisational constraints

Not applicable: the repository has no team, process or release documents beyond `README.md`.
There are no CI workflow files in the repository.

## Conventions

These are visible in the code and in `docs/architecture.md` section 3.

- Four layers: routes, controllers, services, and the domain module. Routes hold no business logic.
  Controllers do not touch Prisma. Services do not know about `req` or `res`.
- Every input is validated with a Zod `strictObject`. Code reads `req.validated`, never `req.body`
  directly (`src/middleware/validate.js`).
- Errors are thrown as `AppError` and turned into responses only in `src/middleware/errorHandler.js`.
- Responses use one envelope: `{ success, data, meta? }` or `{ success, error }`
  (`src/utils/response.js`).
- Environment variables are read only in `src/config/env.js`.
- Clients branch on `error.code`, not on `error.message` (`README.md`).
- Registration cannot set a role. Admin and staff accounts come from the seed or from an admin
  (`src/modules/auth/auth.service.js`).
- No endpoint deletes data. There is no `DELETE` route.
- Code comments and identifiers are in English. Node's `--watch` and `--env-file` flags are used by
  `npm run dev`.

## Related

- [ADR-0006](../04-adr/0006-status-transition-rules-as-code.md) explains why the transition rules are in code.
- [Section 8](08-crosscutting-concepts.md) lists the cross-cutting rules.
