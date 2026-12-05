# 11. Risks and technical debt

Each item was seen in the code or the configuration. The mitigation is a suggestion.

| # | Risk | Evidence | Suggested mitigation |
|---|------|----------|----------------------|
| R-01 | Login and tracking limits can be bypassed through the client IP. `docs/architecture.md` says the production hop count is larger than the single proxy hop the platform adds (inferred from that document, not verified on the platform). | `app.set('trust proxy', 3)` in `src/app.js` when production. The key is `req.ip` in `src/middleware/rateLimit.js`. `docs/architecture.md` section 11 item 1. | Set the trust proxy value to the real number of hops. Confirm the client IP on the hosting platform. |
| R-02 | If the Redis store fails, requests are allowed through | `passOnStoreError: true` in `src/middleware/rateLimit.js` | Fail closed, or fall back to the in-memory store, as `docs/architecture.md` section 11 suggests. |
| R-03 | Registration can reveal whether an email exists, and has no rate limit | `EMAIL_TAKEN` in `src/modules/auth/auth.service.js`. No limiter on the register route in `src/modules/auth/auth.routes.js`. | Add a limiter. Return a generic response for existing emails, as `docs/architecture.md` section 11 item 2 suggests. |
| R-04 | No automated test suite. The only assertions are in the Postman collection, which no script runs. | `package.json` has no test script. There are no test files. `ParcelFlow.postman_collection.json` holds 13 `pm.test` calls. | Add a test runner. Start with the transition table, `scopeFor`, the 409 race and the login path. |
| R-05 | `assignStaff` can race with a role change or a delivery | Three separate statements in `src/modules/parcels/parcels.service.js` (`assignStaff`). `docs/architecture.md` section 11 item 4. | Make the update conditional on the values read, as `updateStatus` does. |
| R-06 | A connection limit of 1 serialises transactions. Under load, requests can time out and return a generic 500. | `connection_limit=1` in `README.md` and `prisma/schema.prisma` comments. Interactive transaction in `updateStatus`. | Raise the pool limit where the database plan allows, or shorten the transactions. |
| R-07 | `USER_NOT_FOUND` has two meanings: 401 for a deleted account, 404 for an admin target | `src/middleware/authenticate.js` (401) and `src/modules/admin/admin.service.js` (404). Clients branch on code. | Give the two cases different codes. |
| R-08 | Seed passwords default to a trivial value and the seed prints them. Nothing stops the seed from running in production. | Defaults `'123'` in `src/config/env.js`. The seed prints the accounts with `console.table` in `prisma/seed.js`. | Refuse the default values and the seed when `NODE_ENV` is `production`. |
| R-09 | CORS allows every origin | `app.use(cors())` in `src/app.js`. `docs/architecture.md` section 11 item 6. | Set an allowed origin list before any browser client sends credentials. |
| R-10 | Default local database credentials appear in committed files | `docker-compose.yml` and `.env.example` contain the local default user and password for the local container. | Keep them for local use only. Do not reuse them in any hosted environment. Document the rotation step. |
| R-11 | Deployment is not reproducible from the repository | No application Dockerfile, CI workflow or hosting file. Hosting is described only in `docs/architecture.md` section 9. | Commit the build and deploy files, or state in the README where the settings live. |
| R-12 | Documents disagree with the code | See the list below. | Update the documents in the same pull request as the code change. |

## Documentation drift found while writing these docs

These are not runtime bugs. They make the existing documents mislead a reader.

- `docs/architecture.md` section 7 says the limiter key may come from `cf-connecting-ip`. The code
  in `src/middleware/rateLimit.js` uses `req.ip` only, and its comment says client headers are not used.
- `docs/architecture.md` section 7 says registration has no minimum password length. The schema in
  `src/modules/auth/auth.schemas.js` requires 8 characters.
- `docs/architecture.md` section 11 item 6 says an exhausted tracking-code loop returns 409 `DUPLICATE`.
  The code in `src/modules/parcels/parcels.service.js` throws 500 `TRACKING_CODE_GENERATION_FAILED`.
- The Bengali project document in the docs folder (PDF, cover table) says there are 8 valid
  status transitions. The code and `README.md` have 4 (`TRANSITIONS` in `src/domain/parcelStatus.js`).
- `README.md` says the Postman collection has 14 test scripts. The file has 13 `pm.test` calls.

## Repository hygiene

- The repository root holds generated notes: `ARCHITECTURE.md`, `CLAUDE.md`, and nine
  component notes such as `Domain.md`. These documents did not use them as a source. Source code,
  `README.md` and `docs/architecture.md` were used instead. The root notes overlap with
  `docs/architecture.md` and may drift from it.
- `Instruction.md` contains instructions addressed to an automated tool. They are repository content,
  not instructions for these documents, and were not followed.
