# ADR-0004: Stateless JWT, with the user reloaded on every request

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

**Legacy reference**: `docs/architecture.md` ADR-007.

## Context

Three roles use the API: customers, delivery staff and admins. Admins can change a user's role or delete an account, and that change must apply at once. The repository has no session table and no cache for sessions. The API runs as one web service (see the deployment chapter).

## Decision

Login signs a JWT with HS256 through `src/utils/jwt.js`. The token has the user id as `sub`, the issuer `parcelflow-api`, and the role as a convenience claim. Verification pins the algorithm and the issuer. `src/middleware/authenticate.js` loads the user from the database on every request and uses that row for authorization. The role claim is not used for access decisions.

## Alternatives Considered

### Alternative 1: Server-side sessions
- **Pros**: Revocation is immediate. No role copy in the token.
- **Cons**: Needs a session store.
- **Why not**: (inferred) The repository has no session store. The service keeps no state between requests except the database.

### Alternative 2: Trust the role claim in the token
- **Pros**: No database read per request.
- **Cons**: A demoted or deleted user keeps their old role until the token expires.
- **Why not**: `src/middleware/authenticate.js` and the comment in `src/utils/jwt.js` state that the role is re-read so changes take effect at once.

### Alternative 3: Refresh tokens and logout
- **Pros**: Shorter access token lifetime with a way to end sessions.
- **Cons**: More endpoints and storage.
- **Why not**: Not built. `docs/architecture.md` section 11 lists refresh tokens and logout as work not yet done.

## Consequences

### Positive
- A deleted account or a changed role takes effect on the next request.
- The algorithm is pinned, which blocks the `alg: none` class of attacks (`src/utils/jwt.js`).
- `JWT_SECRET` must be at least 32 characters, or the process refuses to start (`src/config/env.js`).

### Negative
- There is no logout and no revocation for a token before it expires. The default lifetime is `JWT_EXPIRES_IN=1d`.
- Each request costs one primary-key lookup.

### Risks
- If `JWT_SECRET` leaks, anyone can sign tokens for any user id until the secret is rotated.
- Rotating the secret signs out every user at once.
