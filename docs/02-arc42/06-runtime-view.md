# 6. Runtime view

Four scenarios, chosen because they touch most of the code: login, status change, parcel creation
and role change. The participant names match the C4 components where they exist.

## Scenario 1: login

Login is rate limited before the body is parsed. An unknown email still runs a bcrypt compare, so
the response time does not reveal which emails are registered.

```mermaid
sequenceDiagram
    participant C as Client
    participant A as App pipeline
    participant L as loginLimiter
    participant V as validate
    participant S as auth.service login
    participant DB as PostgreSQL

    C->>A: POST /auth/login
    A->>L: check counter for client IP
    alt limit reached
        L-->>C: 429 TOO_MANY_LOGIN_ATTEMPTS
    else under limit
        L->>V: next
        V->>V: parse email and password
        alt invalid body
            V-->>C: 422 VALIDATION_ERROR
        else valid
            V->>S: login
            S->>DB: find user by email
            DB-->>S: user or nothing
            S->>S: bcrypt compare against hash or dummy hash
            alt wrong password or unknown email
                S-->>C: 401 INVALID_CREDENTIALS
            else match
                S->>S: sign JWT with subject and role
                S-->>C: 200 token and user
            end
        end
    end
```

Source: `src/modules/auth/auth.routes.js`, `src/modules/auth/auth.service.js`,
`src/middleware/rateLimit.js`.

## Scenario 2: advance a parcel's status

This is the richest path. It uses authentication, both authorization layers, the domain rules and
the conditional update. The same flow is drawn in `docs/diagrams/request-lifecycle.mmd`.

```mermaid
sequenceDiagram
    participant C as Client
    participant MW as authenticate and authorize
    participant V as validate
    participant S as parcels.service updateStatus
    participant D as parcelStatus domain
    participant DB as PostgreSQL

    C->>MW: PATCH /parcels/id/status with Bearer token
    MW->>DB: load user by token subject
    alt token missing or invalid or user gone
        MW-->>C: 401
    else role not DELIVERY_STAFF or ADMIN
        MW-->>C: 403 FORBIDDEN
    else allowed
        MW->>V: next
        V->>S: validated id and status
        S->>DB: find parcel with scope
        alt not found or not in scope
            S-->>C: 404 PARCEL_NOT_FOUND
        else found
            S->>D: explainTransition from to
            alt illegal move
                D-->>S: reason and allowed next
                S-->>C: 409 INVALID_STATUS_TRANSITION
            else legal
                S->>DB: transaction update where status equals value read
                alt zero rows updated
                    S->>DB: rollback
                    S-->>C: 409 STATUS_CONFLICT
                else one row updated
                    S->>DB: insert history row
                    S-->>C: 200 parcel
                end
            end
        end
    end
```

Source: `src/modules/parcels/parcels.routes.js`, `src/modules/parcels/parcels.service.js`,
`src/domain/parcelStatus.js`.

## Scenario 3: create a parcel

Creation writes the parcel and its first history row together. A tracking code collision is
retried, up to five attempts.

```mermaid
sequenceDiagram
    participant C as Customer or admin
    participant S as parcels.service createParcel
    participant G as generateTrackingCode
    participant DB as PostgreSQL

    C->>S: POST /parcels with validated body
    loop up to 5 attempts
        S->>G: new code PF-XXXXX-XXXXX
        G-->>S: code
        S->>DB: transaction insert parcel and history row
        alt unique constraint on tracking code
            DB-->>S: P2002 collision
            S->>S: try again
        else inserted
            DB-->>S: parcel
            S-->>C: 201 parcel in PENDING
        end
    end
    Note over S,C: after 5 collisions the service throws 500 TRACKING_CODE_GENERATION_FAILED
```

Source: `src/modules/parcels/parcels.service.js`, `src/utils/trackingCode.js`.

## Scenario 4: change a user's role

An admin demotes a delivery staff member. The same transaction releases the member's undelivered
parcels. An admin cannot change their own role.

```mermaid
sequenceDiagram
    participant A as Admin
    participant S as admin.service updateUserRole
    participant DB as PostgreSQL

    A->>S: PATCH /admin/users/id/role
    alt target is the caller
        S-->>A: 409 CANNOT_CHANGE_OWN_ROLE
    else target not found
        S-->>A: 404 USER_NOT_FOUND
    else target is staff and new role is not staff
        S->>DB: transaction release undelivered parcels
        S->>DB: update role
        S-->>A: 200 with released parcel count
    else other change
        S->>DB: update role
        S-->>A: 200
    end
```

Source: `src/modules/admin/admin.service.js`, `src/modules/admin/admin.routes.js`.

## Health checks

The shallow health endpoint answers without touching the database. The deep one runs a `SELECT 1`
query and returns 503 `DATABASE_UNAVAILABLE` when the database cannot be reached. Source: `src/app.js`.
