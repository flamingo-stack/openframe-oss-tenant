# Push Impl Repositories

## Overview

The Push Impl Repositories module provides the custom MongoDB implementation used to register and re-associate push-notification devices. It belongs to the `openframe-data-mongo-sync` library and supplies the implementation of `CustomPushDeviceRepository` through `CustomPushDeviceRepositoryImpl`.

The implementation is intentionally focused: it maintains the relationship between a user, a push token, a platform, and the application version that most recently registered the token. Registration is tenant-aware, uses MongoDB upsert operations, and includes recovery for concurrent insert races.

The implementation is provided by the OpenFrame OSS Library artifact `com.openframe.oss:openframe-data-mongo-sync`, version `7.0.11`, consumed by OpenFrame OSS Tenant.

## Responsibilities

The module is responsible for:

- Registering a push token for a user within the active tenant.
- Re-associating an existing token with a different user when the token is registered again.
- Removing stale copies of the same token from other tenants before registration.
- Persisting the push platform and latest application version.
- Maintaining creation and update timestamps.
- Handling a duplicate-key race caused by concurrent registrations.
- Activating only when tenant isolation is enabled.

The module does not define a public HTTP endpoint, notification provider integration, or delivery scheduler. Those concerns are outside the provided repository implementation.

## Module Context

Push token persistence sits below application services and above the MongoDB driver. The repository implementation receives a tenant-aware MongoDB template and writes `PushDevice` documents. Its repository contract is `CustomPushDeviceRepository`, while the broader push repository area also contains the standard `PushDeviceRepository` contract.

```mermaid
flowchart TD
    Service["Push registration service"] --> Contract["CustomPushDeviceRepository"]
    Contract --> Impl["CustomPushDeviceRepositoryImpl"]
    Impl --> Template["TenantAwareMongoTemplate"]
    Template --> Mongo["MongoDB PushDevice documents"]
    Impl --> Index["Unique tenant and token index"]
```

The class extends `TenantAwareRepositorySupport`. This gives the implementation access to the current tenant identifier and the tenant-aware MongoDB template used for scoped operations.

## Activation And Dependencies

`CustomPushDeviceRepositoryImpl` is conditional on the property `openframe.tenant-isolation.enabled` being set to `true`. When the property is disabled or absent, Spring does not activate this implementation.

The constructor accepts a `TenantAwareMongoTemplate` and passes it to the superclass. The implementation also depends on the following domain and persistence types:

| Dependency | Role |
| --- | --- |
| `TenantAwareMongoTemplate` | Executes tenant-aware MongoDB remove, upsert, and update operations. |
| `TenantAwareRepositorySupport` | Supplies tenant-scoped repository behavior and the current tenant identifier. |
| `CustomPushDeviceRepository` | Defines the custom registration operation implemented here. |
| `PushDevice` | MongoDB document type being written. |
| `PushPlatform` | Enumerates the platform associated with the token. |
| `DuplicateKeyException` | Signals a unique-index conflict during concurrent registration. |

## Data Model Written By the Module

The implementation updates the following `PushDevice` fields:

| Field | Write behavior |
| --- | --- |
| `token` | Used as the registration lookup key. It is supplied by the caller and is not changed by the update document. |
| `tenantId` | Supplied by tenant-aware persistence scoping during the tenant-local write. |
| `userId` | Set to the user from the latest registration. |
| `platform` | Set to the supplied `PushPlatform`. |
| `appVersion` | Set verbatim on every registration, including `null`. |
| `createdAt` | Set only when the upsert inserts a new document. |
| `updatedAt` | Set on every registration attempt that updates or inserts the row. |

The implementation relies on a unique index over tenant and token identity. This supports one token association per tenant while allowing the same token to be handled deliberately when it appears in another tenant.

## Registration Flow

`registerToken(String userId, String token, PushPlatform platform, String appVersion)` is the module's main operation. It returns `true` when the operation creates a new document and `false` when it re-associates an existing document.

```mermaid
flowchart TD
    Start["Receive registration"] --> Remove["Remove same token from other tenants"]
    Remove --> Build["Build token query and update"]
    Build --> Upsert["Attempt tenant-aware upsert"]
    Upsert --> Created{{"Document inserted?"}}
    Created -->|"Yes"| True["Log registration and return true"]
    Created -->|"No"| False["Log re-association and return false"]
    Upsert --> Duplicate{{"Duplicate key exception?"}}
    Duplicate -->|"Yes"| Existing["Update first matching token"]
    Existing --> Matched{{"Existing row matched?"}}
    Matched -->|"Yes"| RaceFalse["Log race recovery and return false"]
    Matched -->|"No"| Retry["Retry upsert"]
    Retry --> RetryResult["Return whether retry inserted"]
```

### 1. Remove Cross-Tenant Copies

The first operation removes any `PushDevice` document whose token matches the incoming token and whose tenant differs from the current tenant.

This query includes an explicit `tenantId` criterion. The implementation documents that this is intentional: the explicit tenant criterion prevents the tenant-aware template from automatically adding the current tenant filter. As a result, the cleanup can remove stale copies outside the current tenant rather than being restricted to the current tenant.

### 2. Build The Registration Update

The update sets `userId`, `platform`, `appVersion`, and `updatedAt`. The token is used in the query rather than being rewritten by the update. For an insert, the upsert additionally sets `createdAt`.

`appVersion` is always written, including when it is `null`. This ensures that the stored row describes the application version from the latest registration and does not retain capabilities associated with an older installation after a reinstall or downgrade.

### 3. Perform The Upsert

The implementation queries by token and performs an upsert. On insertion, `createdAt` is set to the current `Instant`; on an existing row, only the registration fields and `updatedAt` change.

The result's upserted identifier determines the return value:

- A non-null upserted identifier means a new `PushDevice` document was created, so the method returns `true`.
- A null upserted identifier means an existing document was updated, so the method returns `false`.

### 4. Recover From A Duplicate-Key Race

MongoDB upsert is not fully atomic with respect to a competing insert against the unique index. If another registration wins the insert race, the first upsert can throw `DuplicateKeyException`.

The recovery path avoids immediately repeating the same competing upsert:

1. Execute `updateFirst` for the token.
2. If a row is matched, treat the race as a successful re-association and return `false`.
3. If no row is matched, perform one more upsert and return whether that retry inserted a document.

```mermaid
sequenceDiagram
    participant Caller as Registration caller
    participant Repo as CustomPushDeviceRepositoryImpl
    participant Mongo as TenantAwareMongoTemplate
    participant Store as MongoDB
    Caller->>Repo: registerToken(userId, token, platform, appVersion)
    Repo->>Mongo: Remove token copies from other tenants
    Mongo->>Store: Delete matching stale documents
    Repo->>Mongo: Upsert token with registration fields
    Mongo->>Store: Insert or update PushDevice
    alt Upsert succeeds
        Store-->>Mongo: Upsert result
        Mongo-->>Repo: Upsert result
        Repo-->>Caller: created flag
    else Unique index race
        Store-->>Mongo: Duplicate key
        Mongo-->>Repo: DuplicateKeyException
        Repo->>Mongo: Update first matching token
        Mongo->>Store: Set latest registration fields
        Store-->>Mongo: Match result
        Mongo-->>Repo: Match result
        Repo-->>Caller: false when existing row matched
    end
```

## Tenant Isolation Behavior

Tenant isolation is central to the implementation:

- Bean activation is gated by `openframe.tenant-isolation.enabled`.
- The tenant-aware template applies the current tenant scope to normal tenant-local writes.
- Cleanup deliberately uses a token and non-current-tenant criterion so stale cross-tenant copies can be removed.
- The unique tenant-and-token identity is used to coordinate registration and prevent duplicate associations within a tenant.

Because cleanup is intentionally broader than an ordinary tenant-scoped query, changes to this behavior should be reviewed carefully for data-isolation and token-reuse implications.

## Consistency And Concurrency

The implementation chooses upsert over `save` for registration. A `save`-based read-modify-write sequence would introduce a race between reading a document and writing it back. Upsert combines the lookup and write intent and allows the unique index to arbitrate competing inserts.

The duplicate-key handler acknowledges that the unique index can still detect a concurrent insert after the upsert has started. The follow-up `updateFirst` makes the operation converge on the row that won the race instead of repeatedly attempting an insert.

The method is therefore designed to provide these practical outcomes:

- A new token creates one row and returns `true`.
- An existing token is rebound to the latest user and returns `false`.
- A concurrent registration is resolved by updating the row that already exists.
- The latest platform and application version overwrite older registration metadata.

## Observability

The implementation uses debug-level logging for registration outcomes without exposing a separate metrics or event-publishing mechanism in the provided class. It logs whether a token was:

- Registered as a new token.
- Re-associated with a user.
- Re-associated after losing an insert race.

The log messages include the user identifier but intentionally use a descriptive outcome for the token rather than logging the token value itself.

## Source Reference

The implementation is defined in the OpenFrame OSS Library:

- [`CustomPushDeviceRepositoryImpl.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/push/impl/CustomPushDeviceRepositoryImpl.java)

The source belongs to the `com.openframe.oss:openframe-data-mongo-sync` artifact consumed at version `7.0.11`.

## Maintenance Considerations

When modifying this module, preserve the following invariants:

1. Keep registration tenant-aware except for the explicitly intentional cross-tenant cleanup query.
2. Retain upsert semantics rather than replacing them with a read-modify-write save.
3. Preserve the unique-index race recovery path.
4. Continue writing `appVersion` on every registration, including `null`.
5. Keep `createdAt` insert-only and `updatedAt` registration-driven.
6. Avoid logging the push token value.
7. Reassess cleanup behavior whenever token uniqueness or tenant-isolation rules change.
