# Auth User Repositories

## Overview

The Auth User Repositories module provides targeted persistence operations for authenticated users in the MongoDB-backed data layer. It is supplied by the `com.openframe.oss:openframe-data-mongo-sync` library and is consumed by the OpenFrame OSS Tenant service through the library's repository infrastructure.

The module contains two cooperating components:

- `CustomAuthUserRepository` defines the application-facing contract for authentication-related user updates.
- `CustomAuthUserRepositoryImpl` implements that contract with Spring Data MongoDB's `MongoTemplate`.

The implementation deliberately performs field-level updates rather than loading and saving a complete `AuthUser` document. This keeps login metadata and profile-image changes narrowly scoped and reduces the chance of optimistic-lock conflicts with unrelated user edits.

## Module Position

Auth User Repositories is a repository sub-module of the MongoDB synchronous data layer. It does not expose an HTTP endpoint, command-line interface, or standalone process. Instead, it supplies persistence behavior to higher-level authentication and user-management services that are assembled by the consuming OpenFrame applications.

The module uses the `openframe-data-mongo-sync` artifact, which the tenant service consumes at version `7.0.11` according to the repository ecosystem metadata.

## Architecture Overview

```mermaid
flowchart LR
    Caller["Authentication or User Service"] -->|"CustomAuthUserRepository"| Contract["CustomAuthUserRepository"]
    Contract -->|"implemented by"| Impl["CustomAuthUserRepositoryImpl"]
    Impl -->|"MongoTemplate updateFirst"| Mongo["MongoDB AuthUser Document"]
    Impl -->|"targets"| AuthUser["AuthUser Entity"]
```

`CustomAuthUserRepositoryImpl` is constructed with a `MongoTemplate`. Each operation builds a MongoDB `Query` and `Update`, then invokes `updateFirst` for the `AuthUser` entity type. The repository therefore updates the first matching document and does not return the modified entity.

## Components

### CustomAuthUserRepository

Source: [CustomAuthUserRepository.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/auth/CustomAuthUserRepository.java)

`CustomAuthUserRepository` is the persistence contract for two narrowly defined authentication-user mutations:

- `updateLastLogin(String email, String tenantId, Instant lastLogin)` updates the last-login timestamp for a user identified by email and tenant.
- `updateImageUrl(String userId, String imageUrl)` updates the user's profile-image URL using the user identifier.

The interface intentionally contains no query implementation, MongoDB field names, or entity-management details. Callers depend on the semantic operations while the implementation owns the persistence strategy.

### CustomAuthUserRepositoryImpl

Source: [CustomAuthUserRepositoryImpl.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/auth/CustomAuthUserRepositoryImpl.java)

`CustomAuthUserRepositoryImpl` implements the repository contract with `MongoTemplate`. It defines constants for the MongoDB fields used by the two operations:

- `_id` for user-identifier matching.
- `email` and `tenantId` for tenant-scoped login matching.
- `lastLogin` for the authentication timestamp.
- `imageUrl` for the profile-image value.
- `version` for the login-update version behavior.

The constructor receives the `MongoTemplate` dependency and stores it for both update methods. The implementation does not perform an explicit read, does not call `save`, and does not map a result back to a DTO.

## Update Flows

### Last-Login Update

The last-login operation identifies a user by the compound pair of email address and tenant identifier. It sets `lastLogin` to the supplied `Instant` and applies an increment of zero to `version`.

```mermaid
flowchart TD
    Start["Login succeeds"] --> Input["Receive email, tenantId, and lastLogin"]
    Input --> Query["Match email and tenantId"]
    Query --> Update["Set lastLogin and increment version by zero"]
    Update --> Write["MongoTemplate updateFirst"]
    Write --> Document["AuthUser document updated"]
```

The zero increment is intentional. It prevents the login timestamp write from introducing a competing version increment, so a login update does not conflict with a concurrent edit of the user's other fields. The method has no return value, so callers do not receive a match count or updated document.

### Image-URL Update

The image-update operation identifies the user by `_id` and sets `imageUrl` to the supplied value.

```mermaid
flowchart TD
    Start["Profile image changes"] --> Input["Receive userId and imageUrl"]
    Input --> Query["Match _id"]
    Query --> Update["Set imageUrl"]
    Update --> Write["MongoTemplate updateFirst"]
    Write --> Document["AuthUser document updated"]
```

This is also a field-level write. The implementation comment indicates that avoiding a read-and-save cycle prevents this operation from encountering a version conflict while still allowing Spring Data's update behavior to manage the document version as configured by the persistence layer.

## Data-Access Behavior

### Query Scope

The two operations use different lookup keys because they serve different lifecycle events:

| Operation | Query fields | Updated field | Value type |
| --- | --- | --- | --- |
| `updateLastLogin` | `email`, `tenantId` | `lastLogin` | `Instant` |
| `updateImageUrl` | `_id` | `imageUrl` | `String` |

The tenant identifier is part of the last-login query, making that update tenant-scoped even when the same email address could occur in more than one tenant. The image update uses the user identifier as the document identity.

### Write Semantics

Both methods call `mongoTemplate.updateFirst(query, update, AuthUser.class)`. Consequently:

1. A query is constructed from the method arguments.
2. A MongoDB update document is constructed using `set`, with a version-specific operation for last-login updates.
3. The first matching `AuthUser` document is updated.
4. No entity is returned by the repository method.

The source does not define behavior for a missing match, such as throwing an exception or returning a status. Callers should therefore not infer successful persistence from the method's `void` return type alone.

## Concurrency Considerations

The module's main design concern is avoiding unnecessary optimistic-lock contention:

- Login metadata is auxiliary state. The implementation uses `inc("version", 0)` so the login write does not add its own version increment.
- Image updates are performed directly against one field instead of reading and saving the entire user. This narrows the write set and avoids a stale aggregate round trip.
- Neither operation merges a caller-provided full `AuthUser` object. Unrelated fields are not intentionally rewritten by these methods.

These guarantees apply to the repository operations shown here. Transaction boundaries, authentication orchestration, document indexes, and the behavior of higher-level callers are outside the module's two provided components.

## Integration Contract

Higher-level services can use the module through the following semantic contract:

```java
void updateLastLogin(String email, String tenantId, Instant lastLogin);
void updateImageUrl(String userId, String imageUrl);
```

Callers should provide:

- A tenant-qualified email and the timestamp representing the completed login event for `updateLastLogin`.
- The persisted user identifier and the desired image URL for `updateImageUrl`.

Because both methods return `void`, callers should use their surrounding workflow for error handling and observability. The repository itself does not expose a result object, status enum, or validation policy in the provided contract.

## Failure And Boundary Behavior

The provided implementation delegates query execution directly to `MongoTemplate`. It does not show custom exception translation, retry handling, input normalization, or explicit validation for blank identifiers, malformed URLs, or null values. Those concerns, if present, belong to the surrounding service, shared MongoDB configuration, or Spring Data infrastructure.

The module also does not define the `AuthUser` document in the provided source. It relies on that entity's mapping and on the configured MongoDB collection and conversion rules supplied by the broader `openframe-data-mongo-sync` data layer.

## Maintenance Notes

When changing this module, preserve the distinction between the two lookup strategies:

- Keep login updates scoped by both email and tenant.
- Keep image updates scoped by the user identifier.
- Avoid replacing the targeted updates with a full read-and-save cycle unless the concurrency implications are reviewed.
- Treat MongoDB field constants as persistence-schema contracts. Renaming them requires coordinated changes to the mapped `AuthUser` document and any existing stored data.

The source of truth for the implementation is the linked OpenFrame OSS Library revision above. This repository consumes that library rather than defining a duplicate local implementation.
