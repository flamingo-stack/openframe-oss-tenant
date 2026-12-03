# Push Device Repositories

## Purpose

The Push Device Repositories module provides the persistence boundary for push-notification device registrations. It stores the relationship between a tenant, an application user, a push token, the platform that issued the token, and the application version that most recently registered it.

The module is implemented by the OpenFrame OSS Library artifact `com.openframe.oss:openframe-data-mongo-sync`, pinned by this repository to version `7.0.11`. The source implementation is shared library code rather than application-local code:

- [`PushDeviceRepository`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/push/PushDeviceRepository.java)
- [`CustomPushDeviceRepositoryImpl`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/push/impl/CustomPushDeviceRepositoryImpl.java)

## Architectural Role

Push Device Repositories sits in the MongoDB synchronization and persistence layer. Its public repository interface exposes narrowly scoped query and deletion operations, while the custom implementation owns token registration because registration requires an atomic insert-or-rebind strategy and explicit tenant-boundary handling.

```mermaid
flowchart LR
    Service["Push Registration Service"] --> Repository["Push Device Repository"]
    Repository --> Custom["Custom Push Device Repository"]
    Custom --> Template["Tenant-Aware Mongo Template"]
    Template --> Mongo["MongoDB Push Device Collection"]
    Tenant["Tenant Context"] --> Template
    Index["Unique Tenant and Token Index"] --> Mongo
```

The module does not define an HTTP endpoint, notification provider integration, or token delivery mechanism. Those concerns belong to callers and higher-level services. This module ensures that token registrations are persisted consistently and that destructive operations respect ownership and tenant isolation.

## Components

### `PushDeviceRepository`

`PushDeviceRepository` is a Spring Data repository interface for `PushDevice` documents keyed by `String` identifiers. It deliberately extends the bare Spring Data `Repository` interface rather than `MongoRepository`.

That choice prevents inherited `count()` and `deleteAll()` operations from appearing as generally available repository methods. The source documentation specifically warns that those operations are not tenant-scoped and that an unrestricted `deleteAll()` could remove rows belonging to every tenant.

The interface is annotated with `@TenantAwareRepository`, which identifies it as a tenant-aware persistence boundary. It also extends `CustomPushDeviceRepository`, making the registration operation part of the repository contract while keeping its implementation in a dedicated custom class.

### `CustomPushDeviceRepositoryImpl`

`CustomPushDeviceRepositoryImpl` implements the custom registration behavior using `TenantAwareMongoTemplate` and `TenantAwareRepositorySupport`. It is active only when `openframe.tenant-isolation.enabled` is set to `true`.

The implementation uses MongoDB update operations rather than `save()`. This is important because `save()` would require a racy read-modify-write sequence, whereas registration must update or insert based on the token and the tenant-aware uniqueness rules.

The implementation also explicitly manages fields that are not automatically stamped by entity callbacks during update operations:

| Field | Registration behavior |
| --- | --- |
| `token` | Used as the token lookup key. |
| `tenantId` | Constrained through the tenant-aware template and tenant context. |
| `userId` | Replaced with the user associated with the latest registration. |
| `platform` | Replaced with the platform supplied by the latest registration. |
| `appVersion` | Set on every registration, including `null`. |
| `createdAt` | Set only when a new row is inserted. |
| `updatedAt` | Refreshed on every registration or re-association. |

## Repository Contract

### Find Tokens for a User

`findByUserId(String userId)` returns the push-device rows associated with the supplied user. Tenant-aware repository behavior ensures that the query runs in the current tenant context rather than exposing another tenant's registrations.

The method returns a list because one user may have multiple registered devices or tokens.

### Delete One User-Owned Token

`deleteByUserIdAndToken(String userId, String token)` deletes a token only when both the user and token match. It returns the number of deleted rows, expected to be zero or one.

Requiring the user identifier is a security boundary: a token that has been rebound to another user cannot be deregistered by the previous owner using only the token value.

### Delete a Collection of Tokens

`deleteByTokenIn(Collection<String> tokens)` removes rows whose token is in the supplied collection and returns the number of deleted rows. This supports bulk cleanup, such as removing invalid or expired tokens reported by a push provider.

Callers should treat the input collection as an explicitly bounded cleanup set. The interface intentionally does not expose a broad delete-all operation.

### Register or Re-associate a Token

`registerToken(String userId, String token, PushPlatform platform, String appVersion)` returns `true` when a new registration row is created and `false` when an existing registration is updated or re-associated.

The operation updates the user, platform, application version, and update timestamp. It sets the creation timestamp only for an inserted row. Consequently, a token can move between users while retaining its original creation time and receiving a fresh update time.

## Registration Flow

```mermaid
flowchart TD
    Start["Registration Request"] --> RemoveForeign["Remove Same Token Outside Current Tenant"]
    RemoveForeign --> BuildQuery["Build Token Query and Update"]
    BuildQuery --> Upsert["MongoDB Upsert"]
    Upsert --> Decision{{"Row Inserted?"}}
    Decision -->|"Yes"| Created["Return Created"]
    Decision -->|"No"| Reassociated["Return Re-associated"]
    Upsert --> Duplicate["Duplicate Key Exception"]
    Duplicate --> UpdateExisting["Update Existing Token Row"]
    UpdateExisting --> Matched{{"Existing Row Matched?"}}
    Matched -->|"Yes"| RaceSettled["Return Re-associated"]
    Matched -->|"No"| RetryUpsert["Retry Upsert"]
    RetryUpsert --> RetryResult["Return Whether Inserted"]
```

### 1. Remove a Foreign-Tenant Token

Before registering, the implementation removes any row with the same token whose `tenantId` differs from the current tenant. This is intentional cross-tenant cleanup: it prevents a token from remaining registered under a different tenant while the current tenant claims it.

The query includes an explicit tenant criterion so that the tenant-aware template does not silently add the current tenant filter to this particular cleanup operation.

### 2. Upsert by Token

The implementation builds a query by token and executes an upsert. The update portion sets the current user, platform, application version, and update timestamp. The insert-only portion sets `createdAt`.

The method determines whether the operation created a row by checking whether MongoDB returned an upserted identifier.

### 3. Handle a Concurrent Insert

A unique-index collision can still occur when concurrent registrations race to insert the same token. When MongoDB raises `DuplicateKeyException`, the implementation does not blindly repeat the same upsert. It first performs a plain update against the now-existing token row, which settles the race without immediately repeating the conflicting insert attempt.

If that update does not match a row, the implementation performs one final upsert and returns whether that fallback created the row.

## Tenant Isolation and Data Safety

Tenant isolation is a central responsibility of this module:

1. `PushDeviceRepository` is marked with `@TenantAwareRepository`.
2. The custom implementation inherits tenant-aware behavior from `TenantAwareRepositorySupport`.
3. MongoDB operations are performed through `TenantAwareMongoTemplate`.
4. The foreign-tenant cleanup query explicitly constrains `tenantId` so that it can intentionally operate across tenant ownership for the single token being re-bound.
5. Broad inherited operations are avoided by extending bare `Repository` instead of `MongoRepository`.

The foreign-tenant cleanup is narrowly scoped to the token being registered. It is not a general cross-tenant read or delete facility.

## Registration State Semantics

### Token Rebinding

A token is treated as a movable registration identity. If the same token is registered again, the stored `userId`, `platform`, and `appVersion` are replaced with the latest values. This supports account changes, device handoffs, and application reinstallation.

### Application Version Updates

`appVersion` is written verbatim on every registration, including when the supplied value is `null`. This prevents an older reinstalled client from leaving behind a capability or version value that belongs to a previous registration.

### Timestamps

`createdAt` records the initial insertion of the row. `updatedAt` records each successful registration or re-association. The implementation sets these values explicitly because update-based MongoDB operations do not receive the same entity-write stamping behavior as ordinary entity persistence.

## Operational Considerations

- The repository requires tenant isolation to be enabled for the custom implementation to be active.
- The `{tenantId, token}` uniqueness rule is part of the registration consistency model and should remain aligned with the MongoDB index configuration.
- Registration callers should use the boolean result to distinguish first registration from re-association when producing metrics or audit events.
- Deletion callers should inspect the returned count so that missing tokens and successful cleanup are distinguishable.
- Token values should be handled as sensitive identifiers in logs and diagnostics. The implementation logs registration outcomes and user identifiers at debug level, but callers should avoid adding token values to higher-volume or less-protected logs.

## Dependencies and Boundaries

The module depends on the following shared-library capabilities:

- `PushDevice` and `PushPlatform` document-domain types.
- `TenantAwareRepository`, `TenantAwareRepositorySupport`, and `TenantAwareMongoTemplate` for tenant-aware persistence.
- Spring Data repository and MongoDB query/update abstractions.
- MongoDB duplicate-key behavior and the uniqueness constraint used by registration.

It does not own user identity, push-provider delivery, device authentication, or notification retry policy. Those responsibilities should remain in the services that invoke this persistence contract.

## Summary

Push Device Repositories is a small but security-sensitive persistence module. Its interface limits destructive operations, its tenant-aware integration prevents accidental cross-tenant access, and its custom upsert implementation makes token registration resilient to rebinding and concurrent insertion races. The result is a single persistence boundary for safely maintaining push-device registrations across users, tenants, platforms, and client versions.
