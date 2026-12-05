# 10. Quality requirements

## Quality tree

```mermaid
flowchart TD
    Q["Quality"]
    Q --> Integrity["Data integrity"]
    Q --> Security["Security"]
    Q --> Operability["Operability"]
    Q --> Config["Configuration safety"]
    Integrity --> I1["Status history is complete and never duplicated"]
    Integrity --> I2["Concurrent status changes do not both succeed"]
    Security --> S1["Customers cannot see other customers' parcels"]
    Security --> S2["Login does not reveal registered emails"]
    Security --> S3["Login guessing is slowed by a rate limit"]
    Operability --> O1["A failure can be traced by request ID"]
    Operability --> O2["Liveness is separate from database readiness"]
    Config --> C1["Missing secret stops the process at boot"]
```

## Quality scenarios

Measures are taken from the code and configuration. No measured timings exist in the repository,
so no response-time targets are given.

| ID | Quality | Stimulus | Expected response | Measure in code | Verified by |
|----|---------|----------|-------------------|-----------------|-------------|
| QS-01 | Integrity | Two staff advance the same parcel at once | One succeeds. The other gets 409 `STATUS_CONFLICT`. No second history row. | Conditional update and rollback in `src/modules/parcels/parcels.service.js` | None (no automated test) |
| QS-02 | Integrity | Status change fails while writing history | Neither the status change nor the history row is kept | One transaction in `updateStatus` | None |
| QS-03 | Integrity | Illegal status move (for example DELIVERED to PICKED_UP) | 409 `INVALID_STATUS_TRANSITION` with `allowedNext` | `src/domain/parcelStatus.js` | `ParcelFlow.postman_collection.json` (illegal transition request) |
| QS-04 | Security | Customer asks for another customer's tracking code | 404 `PARCEL_NOT_FOUND`, same as an unknown code | `scopeFor` in the parcels service | None |
| QS-05 | Security | Guessing passwords for one email | After 10 attempts in 15 minutes from one client IP, 429 `TOO_MANY_LOGIN_ATTEMPTS` (default settings) | `src/middleware/rateLimit.js` | None (limiters are skipped under test) |
| QS-06 | Security | Unknown email versus wrong password | Same 401 `INVALID_CREDENTIALS` and a bcrypt compare on both paths | `src/modules/auth/auth.service.js` | `ParcelFlow.postman_collection.json` (two login requests) |
| QS-07 | Security | Token signed with another algorithm | 401 `TOKEN_INVALID` | Algorithm list in `src/utils/jwt.js` | None |
| QS-08 | Security | Demoted staff member keeps an old token | Next request uses the database role. Access ends at once. | `src/middleware/authenticate.js` | None |
| QS-09 | Operability | Database is down | `/health` returns 200. Data routes return 503 `DATABASE_UNAVAILABLE`. | `src/app.js`, `src/middleware/errorHandler.js` | None |
| QS-10 | Operability | Request fails | Response has `requestId`, matching the `X-Request-Id` header and the log line | `src/middleware/requestId.js` | None |
| QS-11 | Configuration | `JWT_SECRET` missing or shorter than 32 characters | Process prints the variable name and exits with code 1 | `src/config/env.js` | None |
| QS-12 | Operability | SIGTERM during a request | Server stops accepting connections, finishes in-flight requests, and exits within 10 seconds | `src/server.js` | None |

## Coverage

Only the Postman collection contains assertions. It is not run by any npm script. See
[section 11](11-risks-and-technical-debt.md) and the [traceability matrix](../requirements/traceability-matrix.md).
