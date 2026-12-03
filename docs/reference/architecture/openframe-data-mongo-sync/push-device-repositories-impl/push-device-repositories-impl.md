# Push Device Repositories Impl

The Push Device Repositories Impl module provides the MongoDB persistence implementation for push-notification device tokens. It belongs to the `openframe-data-mongo-sync` artifact from the OpenFrame OSS Library and implements the tenant-aware registration behavior required to associate a mobile push token with a user and platform.

The module currently contains one core component: `CustomPushDeviceRepositoryImpl`. Its primary responsibility is to register or re-associate a token safely while preserving tenant isolation, handling token movement between tenants, and tolerating concurrent insert races.

## Module Identity

| Property | Value |
|---|---|
| Display name | Push Device Repositories Impl |
| Implementation | `CustomPushDeviceRepositoryImpl` |
| Java package | `com.openframe.data.repository.push.impl` |
| Artifact | `com.openframe.oss:openframe-data-mongo-sync` |
| Consumed version | `7.0.11` |
| Persistence technology | Spring Data MongoDB |
| Activation condition | `openframe.tenant-isolation.enabled=true` |
| Source repository | [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib) |
| Source file | [CustomPushDeviceRepositoryImpl.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/push/impl/CustomPushDeviceRepositoryImpl.java) |

## Responsibilities

Push Device Repositories Impl handles the persistence part of push-token registration:

- Removes the same token from every other tenant before registration.
- Upserts the token record instead of using `save`, avoiding a racy read-modify-write sequence.
- Re-associates an existing token with the registering user, platform, and application version.
- Sets creation time only when a document is inserted.
- Updates the modification time on every registration.
- Preserves the latest registering application version, including an explicit `null` value.
- Recovers from a duplicate-key race caused by concurrent registration attempts.
- Delegates tenant-aware MongoDB behavior to `TenantAwareRepositorySupport` and `TenantAwareMongoTemplate`.

It does not expose an HTTP endpoint, publish a notification, validate a token with a mobile provider, or coordinate user authentication. Those concerns belong to the application and service layers that consume the repository contract.

## Architecture Overview

The implementation sits between the push-device repository contracts and the tenant-aware MongoDB infrastructure. The `PushDevice` document and `PushPlatform` value are supplied by the shared data model from the OpenFrame OSS Library.

```mermaid
flowchart LR
    Caller["Push registration caller"] --> Contract["CustomPushDeviceRepository"]
    Contract --> Impl["CustomPushDeviceRepositoryImpl"]
    Impl --> Support["TenantAwareRepositorySupport"]
    Support --> Template["TenantAwareMongoTemplate"]
    Template --> Mongo["MongoDB PushDevice collection"]
    Impl --> Document["PushDevice document"]
    Impl --> Platform["PushPlatform value"]
```

### Component Relationships

| Component | Role |
|---|---|
| `CustomPushDeviceRepository` | Custom repository contract that declares token registration behavior. |
| `CustomPushDeviceRepositoryImpl` | Implements registration, cross-tenant cleanup, upsert, and duplicate-key recovery. |
| `TenantAwareRepositorySupport` | Supplies shared tenant context and tenant-aware repository behavior. |
| `TenantAwareMongoTemplate` | Executes MongoDB remove, upsert, and update operations with tenant scoping rules. |
| `PushDevice` | MongoDB document type representing a registered push token. |
| `PushPlatform` | Platform value stored with the token registration. |
| MongoDB unique index | Enforces uniqueness for the token and tenant registration model; the implementation also handles the remaining concurrent insert race. |

## Activation And Tenant Scope

The class is conditionally available only when the following property is enabled:

```yaml
openframe:
  tenant-isolation:
    enabled: true
```

This guard prevents the implementation from being registered when tenant isolation is disabled. Once active, the class extends `TenantAwareRepositorySupport`, which provides the current tenant identifier through `tenantId()` and supplies the tenant-aware MongoDB template.

The first removal operation is intentionally cross-tenant:

```java
new Query(Criteria.where("token").is(token).and("tenantId").ne(tenantId()))
```

The explicit `tenantId` criterion is important. It prevents the tenant-aware template from silently adding the current tenant filter, allowing a token previously associated with another tenant to be removed before it is registered for the current tenant. This is a deliberate exception to ordinary tenant-scoped access because a device token must not remain registered in another tenant.

## Registration Data Model

The implementation writes the following fields to the `PushDevice` document:

| Field | Source | Write behavior |
|---|---|---|
| `token` | Method argument and query predicate | Identifies the token being registered. It is used to locate the document. |
| `tenantId` | Tenant-aware persistence scope | Supplied by the scoped persistence behavior rather than by the update builder. |
| `userId` | Method argument | Set on every registration. |
| `platform` | Method argument | Set on every registration. |
| `appVersion` | Method argument | Set verbatim on every registration, including `null`. |
| `createdAt` | Current `Instant` | Set only on insert through `setOnInsert`. |
| `updatedAt` | Current `Instant` | Set on every registration. |

The distinction between `createdAt` and `updatedAt` preserves the original registration time while recording each later association change.

## Registration Flow

The public operation is `registerToken(String userId, String token, PushPlatform platform, String appVersion)`. It returns `true` when the operation inserts a new document and `false` when it re-associates an existing document or resolves a concurrent insert won by another request.

```mermaid
flowchart TD
    Start["Register token"] --> Remove["Remove same token from other tenants"]
    Remove --> Build["Build token query and update values"]
    Build --> Upsert["Attempt tenant-aware upsert"]
    Upsert --> Created{"Inserted document?"}
    Created -->|"Yes"| True["Log registration and return true"]
    Created -->|"No"| False["Log re-association and return false"]
    Upsert --> Duplicate["Duplicate key exception"]
    Duplicate --> ExistingUpdate["Update existing token document"]
    ExistingUpdate --> Matched{"Existing document matched?"}
    Matched -->|"Yes"| RaceFalse["Log race recovery and return false"]
    Matched -->|"No"| Retry["Retry tenant-aware upsert"]
    Retry --> RetryResult["Return whether retry inserted"]
```

### Step 1: Remove Cross-Tenant Associations

The method removes documents whose token matches the incoming token and whose tenant differs from the current tenant. This ensures that a token does not remain attached to another tenant after registration.

The operation intentionally runs before the upsert. It also uses a query containing `tenantId`, because the implementation must bypass the normal current-tenant query augmentation for this specific cleanup operation.

### Step 2: Prepare The Registration Update

The method captures one `Instant` and passes it to both the update builder and the insert-only creation field. The update builder sets:

- `userId`
- `platform`
- `appVersion`
- `updatedAt`

The token itself is selected by the query. The tenant identifier is supplied by tenant-aware persistence infrastructure.

### Step 3: Upsert The Token

The implementation calls MongoDB `upsert` with a token query. The operation either updates the matching token document or inserts a new document. `createdAt` is attached with `setOnInsert`, so an existing document does not receive a new creation timestamp.

The result is interpreted through `UpdateResult.getUpsertedId()`:

- A non-null upserted identifier means a new token document was created.
- A null identifier means an existing token document was updated.

### Step 4: Recover From A Duplicate-Key Race

MongoDB upsert does not make the insert path completely immune to a concurrent unique-index race. Two registrations can both observe no matching document and then compete to insert. If another request wins, MongoDB raises `DuplicateKeyException`.

The recovery path avoids immediately repeating the same upsert, because another retry could lose the same race again. Instead, it:

1. Performs `updateFirst` against the token query.
2. Returns `false` if an existing row is matched and updated.
3. Performs one final upsert only when no row was available to update.
4. Returns whether that final operation inserted a document.

```mermaid
sequenceDiagram
    participant Caller as Registration Caller
    participant Repo as Push Device Repository
    participant Mongo as MongoDB
    Caller->>Repo: registerToken(userId, token, platform, appVersion)
    Repo->>Mongo: Remove token from other tenants
    Repo->>Mongo: Upsert token with update and setOnInsert
    alt Insert succeeds
        Mongo-->>Repo: Upserted identifier
        Repo-->>Caller: true
    else Existing token is updated
        Mongo-->>Repo: No upserted identifier
        Repo-->>Caller: false
    else Concurrent insert wins
        Mongo-->>Repo: Duplicate key error
        Repo->>Mongo: Update first matching token
        alt Existing row is found
            Mongo-->>Repo: Matched row
            Repo-->>Caller: false
        else Row is not found
            Repo->>Mongo: Final upsert
            Mongo-->>Repo: Insert result
            Repo-->>Caller: Insert result
        end
    end
```

## Concurrency And Consistency

The implementation uses three complementary mechanisms:

1. **Cross-tenant cleanup** prevents a token from remaining associated with a different tenant.
2. **Upsert** combines lookup and write behavior for the normal registration path.
3. **Duplicate-key recovery** handles the narrow interval in which concurrent upserts both attempt insertion.

The implementation deliberately does not use `save()`. A save-based read-modify-write flow would introduce a race between reading a missing document and writing a new one. The upsert path is the intended atomicity boundary, with the unique index acting as the final arbitration mechanism for concurrent inserts.

The returned boolean represents insertion, not general success:

| Outcome | Return value |
|---|---:|
| New token document inserted | `true` |
| Existing token re-associated | `false` |
| Concurrent registration won the insert race and this call updated the row | `false` |
| Final race-recovery upsert inserted a document | `true` |

## Application Version Semantics

`appVersion` is written verbatim on every registration, including `null`. This is intentional. The stored row must describe the application that registered the token most recently. If a device is reinstalled with an older build, retaining a previous version would incorrectly preserve capabilities associated with the newer build.

Consequently, callers should treat the persisted application version as current registration metadata rather than as an immutable property of the device token.

## Failure And Observability Behavior

The implementation logs at debug level without logging the token value:

- A newly inserted token is logged as registered.
- An existing token is logged as re-associated.
- A duplicate-key recovery that updates an existing row is logged as re-associated after losing an insert race.

`DuplicateKeyException` is handled locally because it is an expected concurrency outcome for this operation. Other persistence failures are not swallowed by this class and propagate to the caller for higher-level handling.

## Configuration And Infrastructure Dependencies

Push Device Repositories Impl relies on infrastructure configured outside the class:

- Tenant isolation must be enabled through `openframe.tenant-isolation.enabled`.
- A configured `TenantAwareMongoTemplate` must be available for dependency injection.
- MongoDB must contain the `PushDevice` collection mapping and the uniqueness constraint used by registration.
- The current tenant context must be established before the repository method is called.

The module does not define connection strings, credentials, collection names, indexes, or tenant-context initialization. Those are responsibilities of the surrounding MongoDB and application configuration modules.

## Testing Considerations

Tests for Push Device Repositories Impl should verify behavior rather than only method invocation:

- A new token is inserted and the method returns `true`.
- A token already belonging to the current tenant is updated and the method returns `false`.
- A token belonging to another tenant is removed before current-tenant registration.
- `createdAt` is not overwritten during re-association.
- `updatedAt` changes on every registration.
- `appVersion` is overwritten with the latest value, including `null`.
- A duplicate-key exception followed by a successful `updateFirst` returns `false`.
- A duplicate-key exception followed by no matching row executes the final upsert and reports its insertion result.
- Tenant isolation remains active for the normal upsert while the explicit cross-tenant cleanup behaves as intended.

Concurrency tests should use multiple registrations for the same token and verify that the final document has one consistent association rather than duplicate token rows.

## Operational Guidance

When diagnosing registration behavior, inspect the following in order:

1. Confirm tenant isolation is enabled.
2. Confirm the caller has an established current tenant.
3. Check whether the token existed under another tenant before registration.
4. Inspect MongoDB unique-index violations and duplicate-key frequency.
5. Compare `createdAt`, `updatedAt`, `userId`, `platform`, and `appVersion` in the final document.
6. Review debug logs for registration, re-association, and race-recovery messages.

A high rate of duplicate-key recovery is not automatically an error; it can indicate legitimate concurrent registration attempts. Persistent failures after recovery should be investigated as MongoDB availability, tenant-context, mapping, or index configuration problems.

## Design Summary

Push Device Repositories Impl is a deliberately small persistence adapter with a narrow consistency contract. Its important design choices are the cross-tenant token cleanup, tenant-aware MongoDB access, insert-only creation timestamps, verbatim latest-registration metadata, and explicit duplicate-key recovery. Together these choices ensure that one push token resolves to one current tenant association while remaining safe under concurrent registration.
