---
status: accepted
date: 2026-08-27
decision-makers: project maintainers
---

# Stateless JWT, with the user reloaded on every request

## Context and Problem Statement

Three roles use the API: customers, delivery staff and admins. Admins can change a user's role or
delete an account, and that change must apply at once. The service keeps no session table and no
session cache. How should clients prove who they are on each request?

## Decision Drivers

* A role change or account deletion takes effect on the next request
* No session store to run
* Tokens that cannot be forged by changing the algorithm

## Considered Options

* Stateless JWT (HS256), with the user row reloaded on every request
* Server-side sessions with a session store
* A JWT whose role claim is trusted without a database read
* JWT with refresh tokens and logout

## Decision Outcome

Chosen option: "Stateless JWT (HS256), with the user row reloaded on every request", because
`src/middleware/authenticate.js` loads the user from the database on every request and uses that
row for authorization, so a role change applies at once without a session store. The role claim
is informational only.

### Consequences

* Good, because a deleted account or a changed role takes effect on the next request.
* Good, because the algorithm is pinned to HS256 and the issuer is checked, which blocks the
  `alg: none` class of attacks (`src/utils/jwt.js`).
* Good, because `JWT_SECRET` must be at least 32 characters, or the process refuses to start
  (`src/config/env.js`).
* Bad, because there is no logout and no revocation before a token expires. The default lifetime
  is `JWT_EXPIRES_IN=1d`.
* Bad, because each request costs one primary-key lookup.
* Bad, because a leaked `JWT_SECRET` lets anyone sign tokens for any user id until the secret is
  rotated, and rotating it signs out every user at once.

### Confirmation

`src/utils/jwt.js` passes `algorithms: ['HS256']` and `issuer` to `jwt.verify`.
`src/middleware/authenticate.js` calls `prisma.user.findUnique` on every authenticated request.
A change that reads the role from the token for an access decision should fail review.

## Pros and Cons of the Options

### Server-side sessions

* Good, because revocation is immediate, and no role is copied into a token.
* Bad, because it needs a session store. The service has none (inferred: the code keeps no state
  between requests except in the database).

### Trust the role claim in the token

* Good, because there is no database read per request.
* Bad, because a demoted or deleted user keeps the old role until the token expires. The code
  comment in `src/utils/jwt.js` says the role is re-read for this reason.

### JWT with refresh tokens and logout

* Good, because the access token can be short-lived, with a way to end sessions.
* Bad, because it needs more endpoints and storage. Not built: `docs/architecture.md` section 11
  lists it as work not yet done.

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence:
`src/utils/jwt.js` (`jsonwebtoken` first added to `package.json` on 2026-08-27),
`src/middleware/authenticate.js`, `src/config/env.js`. The original reasoning was not recorded;
points marked (inferred) are reconstructed. Related legacy note: `docs/architecture.md` ADR-007.
