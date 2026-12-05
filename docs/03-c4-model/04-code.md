# C4 Level 4: Code, core data model

This page shows the core entities from `prisma/schema.prisma`: the users, the parcels and the
append-only status history. Only the fields and relations the schema declares are shown. It is for
developers.

```mermaid
classDiagram
    class User {
        +uuid id
        +string name
        +string email
        +string password
        +Role role
        +datetime createdAt
    }
    class Parcel {
        +uuid id
        +string trackingCode
        +string senderName
        +string receiverName
        +string pickupArea
        +string deliveryArea
        +string parcelType
        +ParcelStatus status
        +uuid customerId
        +uuid assignedStaffId
        +datetime createdAt
        +datetime updatedAt
    }
    class ParcelStatusHistory {
        +uuid id
        +uuid parcelId
        +ParcelStatus oldStatus
        +ParcelStatus newStatus
        +uuid changedById
        +datetime createdAt
    }
    class Role {
        <<enumeration>>
        CUSTOMER
        DELIVERY_STAFF
        ADMIN
    }
    class ParcelStatus {
        <<enumeration>>
        PENDING
        PICKED_UP
        IN_TRANSIT
        OUT_FOR_DELIVERY
        DELIVERED
    }
    User "1" --> "*" Parcel : owns (customer)
    User "0..1" --> "*" Parcel : is assigned to (delivery staff)
    Parcel "1" *-- "*" ParcelStatusHistory : has history
    User "1" --> "*" ParcelStatusHistory : changed by
    User --> Role
    Parcel --> ParcelStatus
    ParcelStatusHistory --> ParcelStatus
```

## Notes on the model

| Entity | Table | Rules from the schema |
|--------|-------|-----------------------|
| User | `users` | `email` is unique. `password` holds a bcrypt hash and is never returned. `role` defaults to CUSTOMER. |
| Parcel | `parcels` | `trackingCode` is unique. `customerId` is required and uses `Restrict` on delete. `assignedStaffId` is optional and uses `SetNull` on delete. Indexes on status, delivery area, customer and assigned staff. |
| ParcelStatusHistory | `parcel_status_history` | Append-only (no update or delete path in the code). `oldStatus` is null only for the creation row. Deleting a parcel cascades to its history. Index on parcel and creation time. |
| Role | enum | CUSTOMER, DELIVERY_STAFF, ADMIN. |
| ParcelStatus | enum | Five values. The allowed moves are not in the schema; they are in `src/domain/parcelStatus.js`. |

**Evidence:** `prisma/schema.prisma`, `src/domain/parcelStatus.js`, `src/modules/parcels/parcels.service.js`.
The field-by-field reasoning is in `docs/architecture.md` section 5.
