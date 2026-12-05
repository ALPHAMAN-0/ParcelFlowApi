# 10. Quality requirements

The quality tree shows the ISO 25010 characteristics used, and the scenarios below give each one a
stimulus and a response. The requirement IDs (FR, NFR) are in the
[RTM](../05-rtm/README.md#non-functional-requirements).

## Quality tree

```mermaid
flowchart LR
    Q["Quality"]
    Q --> Integrity["Data integrity (reliability)"]
    Q --> Security["Security"]
    Q --> Operability["Operability (maintainability)"]
    Q --> Config["Configuration safety"]
    Integrity --> QS01["QS-01 Concurrent status changes"]
    Integrity --> QS02["QS-02 Failed history write"]
    Integrity --> QS03["QS-03 Illegal status move"]
    Security --> QS04["QS-04 Other customer's parcel"]
    Security --> QS05["QS-05 Password guessing"]
    Security --> QS06["QS-06 Unknown email versus wrong password"]
    Security --> QS07["QS-07 Token with another algorithm"]
    Security --> QS08["QS-08 Demoted user's old token"]
    Operability --> QS09["QS-09 Database down"]
    Operability --> QS10["QS-10 Request ID"]
    Operability --> QS12["QS-12 Shutdown during a request"]
    Config --> QS11["QS-11 Missing or short JWT_SECRET"]
```

## Quality scenarios

Measures are taken from the code and configuration. No measured timings exist in the repository,
so no response-time targets are given.

| ID | Quality | Stimulus | Expected response | Measure in code | Verified by | Related requirement |
|----|---------|----------|-------------------|-----------------|-------------|---------------------|
| QS-01 | Integrity | Two staff advance the same parcel at once | One succeeds. The other gets 409 `STATUS_CONFLICT`. No second history row. | Conditional update and rollback in `src/modules/parcels/parcels.service.js` | None (no automated test) | NFR-08 ([RTM](../05-rtm/README.md#non-functional-requirements)) |
| QS-02 | Integrity | Status change fails while writing history | Neither the status change nor the history row is kept | One transaction in `updateStatus` | None (no automated test) | NFR-07 |
| QS-03 | Integrity | Illegal status move (for example DELIVERED to PICKED_UP) | 409 `INVALID_STATUS_TRANSITION` with `allowedNext` | `src/domain/parcelStatus.js` | `ParcelFlow.postman_collection.json` (illegal transition request) | FR-09 |
| QS-04 | Security | Customer asks for another customer's tracking code | 404 `PARCEL_NOT_FOUND`, same as an unknown code | `scopeFor` in the parcels service | None (no automated test) | FR-06 |
| QS-05 | Security | Guessing passwords for one email | After 10 attempts in 15 minutes from one client IP, 429 `TOO_MANY_LOGIN_ATTEMPTS` (default settings) | `src/middleware/rateLimit.js` | None (limiters are skipped under test) | NFR-03 |
| QS-06 | Security | Unknown email versus wrong password | Same 401 `INVALID_CREDENTIALS` and a bcrypt compare on both paths | `src/modules/auth/auth.service.js` | `ParcelFlow.postman_collection.json` (two login requests) | NFR-02 |
| QS-07 | Security | Token signed with another algorithm | 401 `TOKEN_INVALID` | Algorithm list in `src/utils/jwt.js` | None (no automated test) | NFR-01 |
| QS-08 | Security | Demoted staff member keeps an old token | Next request uses the database role. Access ends at once. | `src/middleware/authenticate.js` | None (no automated test) | FR-13 |
| QS-09 | Operability | Database is down | `/health` returns 200. Data routes and `/health/db` return 503 `DATABASE_UNAVAILABLE`. | `src/app.js`, `src/middleware/errorHandler.js` | None (no automated test) | NFR-10 |
| QS-10 | Operability | Request fails | Response has `requestId`, matching the `X-Request-Id` header and the log line | `src/middleware/requestId.js` | None (no automated test) | NFR-06 |
| QS-11 | Configuration | `JWT_SECRET` missing or shorter than 32 characters | Process prints the variable name and exits with code 1 | `src/config/env.js` | None (no automated test) | NFR-05 |
| QS-12 | Operability | SIGTERM during a request | Server stops accepting connections, finishes in-flight requests, and exits within 10 seconds | `src/server.js` | None (no automated test) | NFR-11 |

## Coverage

Only the Postman collection contains assertions (13 `pm.test` calls). It is not run by any npm
script, and `README.md` says it has 14 test scripts. See [section 11](11-risks-and-technical-debt.md)
and the [traceability matrix](../05-rtm/README.md).
