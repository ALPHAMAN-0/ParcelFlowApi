# 8. Crosscutting concepts

## Authentication

Bearer JWT, HS256, issuer `parcelflow-api`, subject set to the user id. Signing and verifying are in
`src/utils/jwt.js`. `src/middleware/authenticate.js` loads the user on every request. Error codes:
`TOKEN_MISSING`, `TOKEN_EXPIRED`, `TOKEN_INVALID` (401) and `USER_NOT_FOUND` (401). See
[ADR-0004](../04-adr/0004-stateless-jwt-user-reloaded-per-request.md).

Passwords are hashed with bcrypt (`bcryptjs`, cost from `BCRYPT_ROUNDS`). Login compares against a
dummy hash when the email is unknown, so both failure paths take similar time
(`src/modules/auth/auth.service.js`).

## Authorization

Two layers. The role gate in `src/middleware/authorize.js` returns 403 `FORBIDDEN`. The record scope
from `scopeFor` in `src/modules/parcels/parcels.service.js` returns 404 `PARCEL_NOT_FOUND` for records
the caller may not see. See [ADR-0005](../04-adr/0005-authorization-role-gate-and-scoped-queries.md).

| Role | Sees | Create parcel | Advance status | Admin routes |
|------|------|---------------|----------------|--------------|
| CUSTOMER | Own parcels | Yes | No | No |
| DELIVERY_STAFF | Assigned parcels | No | Own parcels | No |
| ADMIN | All parcels | Yes | Any parcel | Yes |

Source: `README.md` (Roles and visibility), `src/modules/parcels/parcels.routes.js`.

## Input validation

Zod `strictObject` schemas per module, applied by `src/middleware/validate.js`. Unknown keys are a
422. Parsed values go to `req.validated`. Failures return `VALIDATION_ERROR` with a `details` array
naming the location and the field.

Password rules: 8 to 72 characters (`src/modules/auth/auth.schemas.js`). The 72 limit matches the
bcrypt input limit. Registration does not set a role; the schema rejects unknown keys.

## Error handling

`AppError` (`src/utils/AppError.js`) is the only error type thrown on purpose. The handler in
`src/middleware/errorHandler.js` maps it, and maps some library errors:

| Source | Result |
|--------|--------|
| Invalid JSON body | 400 `INVALID_JSON` |
| Body over 100 kb | 413 `PAYLOAD_TOO_LARGE` |
| Prisma unique violation (P2002) | 409 `DUPLICATE` |
| Prisma record not found (P2025) | 404 `NOT_FOUND` |
| Prisma bad reference (P2003) | 422 `VALIDATION_ERROR` |
| Database unreachable at initialisation | 503 `DATABASE_UNAVAILABLE` |
| Anything else | 500 `INTERNAL_ERROR`, generic message |

The stack trace is added to 5xx responses only outside production. The full message goes to the log.

## Response format

Success: `{ success: true, data, meta? }`. Failure: `{ success: false, error: { code, message, details?, requestId } }`.
`meta` appears on list endpoints only. Clients branch on `code`. Source: `src/utils/response.js`,
`README.md`.

## Logging and correlation

- `src/lib/logger.js` writes JSON lines to stdout, and errors to stderr. It is silent when `NODE_ENV` is `test`.
- `src/middleware/requestId.js` gives every request an ID. A client header `x-request-id` is kept
  when it is 1 to 128 characters of letters, digits, dots, underscores and hyphens. Otherwise a UUID is made.
- `src/middleware/requestLogger.js` writes one line per finished request: method, path, status,
  duration and user id.
- Callers log identifiers, not tokens or passwords (convention stated in `src/lib/logger.js`).

## Rate limiting

| Limiter | Route | Default |
|---------|-------|---------|
| `loginLimiter` | POST /auth/login | 10 per 15 minutes |
| `trackingLimiter` | GET /parcels/:trackingCode | 60 per minute |

The key is `req.ip`. The code comment in `src/middleware/rateLimit.js` says client headers are not
used for the key, because a forged header would give each attempt its own bucket. Counters live in
Redis when `REDIS_URL` is set, otherwise in memory. If the Redis store fails, requests are let
through (`passOnStoreError`). The limiters are skipped when `NODE_ENV` is `test`. The weak points are
in [section 11](11-risks-and-technical-debt.md).

## Persistence and transactions

- One Prisma client per process (`src/lib/prisma.js`).
- Creation and status changes write the parcel and the history row in one transaction.
- Status updates are conditional on the status just read ([ADR-0007](../04-adr/0007-conditional-update-for-status-changes.md)).
- The history table has no update or delete path in the code. Foreign keys use `Restrict` for
  the changing user, and `Cascade` from parcel to history.
- Schema details: `prisma/schema.prisma`. The field-by-field reasoning is in `docs/architecture.md` section 5,
  and the entities are in [C4 Level 4](../03-c4-model/04-code.md).

## Configuration

All variables are declared in `src/config/env.js`. The file is parsed at import. A missing or invalid
value prints the variable name and exits with code 1. Nothing else reads `process.env` directly,
apart from `src/config/env.js` itself and the `DATABASE_URL` and `DIRECT_URL` copies it makes for the test
environment.

## Security headers and CORS

`helmet()` sets the standard security headers. `x-powered-by` is disabled. `cors()` is called with no
options, so every origin is allowed (`src/app.js`). See [section 11](11-risks-and-technical-debt.md).

## Health checks

Liveness at the shallow health endpoint and readiness at the deep one (`src/app.js`).

## Graceful shutdown

`src/server.js` stops accepting connections on SIGTERM or SIGINT, waits for in-flight requests,
disconnects Prisma and exits. A 10-second timer forces the exit.

## Internationalisation

Not applicable: messages are in English and there is no translation code. The repository includes a
Bengali project document (`docs/overview.bn.html`, and a Bengali PDF and Word file in `docs/`). These
are documents for people, not code.
