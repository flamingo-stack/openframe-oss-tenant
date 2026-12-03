# Auth Repositories

## Overview

The Auth Repositories module provides MongoDB persistence operations for authenticated users. It is implemented by the OpenFrame OSS Library's `openframe-data-mongo-sync` artifact and consumed by OpenFrame OSS Tenant at version `7.0.11`.

The module deliberately exposes a narrow, field-level write API rather than general user-document replacement. It updates authentication-related fields on `AuthUser` documents while preserving tenant scoping and avoiding unnecessary optimistic-lock conflicts.

## Module Location and Ownership

- **Owning library:** OpenFrame OSS Library
- **Artifact:** `com.openframe.oss:openframe-data-mongo-sync`
- **Pinned runtime version:** `7.0.11`
- **Package:** `com.openframe.data.repository.auth`
- **Persistence technology:** Spring Data MongoDB through `MongoTemplate`
- **Primary document:** `AuthUser`
- **Repository role:** Custom write operations for authentication-user state

The implementation source is maintained in the OpenFrame OSS Library:

- [`CustomAuthUserRepository`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/auth/CustomAuthUserRepository.java)
- [`CustomAuthUserRepositoryImpl`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/auth/CustomAuthUserRepositoryImpl.java)

## Responsibilities

The Auth Repositories module has two focused responsibilities:

1. Update a user's last-login timestamp using the combination of email address and tenant identifier.
2. Update a user's profile image URL using the user's MongoDB identifier.

It does not authenticate credentials, issue tokens, define HTTP endpoints, or manage authorization policy. Those concerns belong to higher-level authentication and application services that call this persistence boundary.

## Architecture Overview

The module follows a standard repository-interface and custom-implementation arrangement. The interface defines the application-facing contract, while the implementation translates each operation into a targeted MongoDB update against the `AuthUser` collection.

```mermaid
flowchart LR
    Service["Authentication Service"] --> Repository["CustomAuthUserRepository"]
    Repository --> Implementation["CustomAuthUserRepositoryImpl"]
    Implementation --> Template["MongoTemplate"]
    Template --> Document["AuthUser Document"]
    Document --> Mongo["MongoDB"]
```

The implementation receives `MongoTemplate` through its constructor. This keeps database execution infrastructure outside callers and allows each repository method to issue a focused update without loading and saving the complete user document.

## Core Components

### CustomAuthUserRepository

`CustomAuthUserRepository` is the public repository contract. It declares two operations:

- `updateLastLogin(String email, String tenantId, Instant lastLogin)`
- `updateImageUrl(String userId, String imageUrl)`

The contract uses `Instant` for login time, making the timestamp unambiguous across deployment regions and tenant locations. Both methods return `void`, so callers use them as state-update commands rather than as document retrieval operations.

### CustomAuthUserRepositoryImpl

`CustomAuthUserRepositoryImpl` implements the contract with Spring Data MongoDB's `MongoTemplate`. It centralizes MongoDB field names as constants, including:

- `_id`
- `email`
- `tenantId`
- `lastLogin`
- `imageUrl`
- `version`

Each operation uses `updateFirst` and targets `AuthUser.class` so the update is mapped to the authentication-user document model.

## Data Operations

### Updating Last Login

`updateLastLogin` builds a query using both `email` and `tenantId`:

```text
email = supplied email
AND
tenantId = supplied tenant identifier
```

It then applies two update operations:

1. Sets `lastLogin` to the supplied `Instant`.
2. Increments `version` by zero.

The zero increment is intentional. It prevents Spring from adding its own version increment for this write, allowing a login timestamp update to avoid conflicting with a concurrent edit of the user. This makes last-login bookkeeping independent from ordinary user-profile changes.

```mermaid
flowchart TD
    Start["Login Completed"] --> Query["Match email and tenantId"]
    Query --> Update["Set lastLogin"]
    Update --> Version["Increment version by zero"]
    Version --> Write["MongoTemplate updateFirst"]
    Write --> Result["AuthUser Updated"]
```

Because the operation uses `updateFirst`, it updates the first matching `AuthUser` document. The email-plus-tenant predicate is the module's logical scope for this operation; callers are responsible for providing the identity values associated with the authenticated user.

### Updating the Image URL

`updateImageUrl` builds a query against the user's MongoDB identifier:

```text
_id = supplied userId
```

It then sets only the `imageUrl` field. This is a field-level write rather than a read-modify-save sequence. The implementation therefore avoids replacing unrelated fields and avoids a version conflict caused by stale document state. Spring Data still applies the normal version behavior for this update path.

```mermaid
sequenceDiagram
    participant Caller as "Authentication Service"
    participant Repo as "CustomAuthUserRepositoryImpl"
    participant Mongo as "MongoTemplate"
    participant Store as "AuthUser Collection"

    Caller->>Repo: updateImageUrl(userId, imageUrl)
    Repo->>Mongo: Query by _id
    Mongo->>Store: Set imageUrl
    Store-->>Mongo: Update result
    Mongo-->>Repo: Completion
    Repo-->>Caller: Return
```

## Persistence and Concurrency Model

The module is designed around narrow atomic updates:

- It does not fetch an `AuthUser` before changing a single field.
- It does not construct a replacement document.
- It scopes last-login writes by tenant as well as email.
- It uses MongoDB update operations through `MongoTemplate`.
- It treats login metadata and profile-image metadata as independent field updates.

This approach reduces the chance that a background authentication event overwrites concurrent profile changes. The version handling differs intentionally between the two operations: last-login updates explicitly use a zero increment to avoid a version conflict, while image URL updates use the normal update behavior described by the implementation.

## Runtime Integration

OpenFrame OSS Tenant assembles this module from the OpenFrame OSS Library dependency. The repository is therefore not a tenant-local controller or service; it is a reusable persistence component loaded into application services that need authentication-user updates.

At runtime, the surrounding application supplies:

- A configured MongoDB connection.
- A Spring-managed `MongoTemplate`.
- The `AuthUser` document mapping.
- Calling services that provide the email, tenant identifier, user identifier, timestamp, or image URL.

The shared tenant application configuration connects the platform to MongoDB. The repository itself does not define connection properties, collection names, HTTP routes, authentication flows, or token handling.

## Operational Flow

```mermaid
flowchart TD
    Event["Authentication or Profile Event"] --> Select["Select Repository Operation"]
    Select --> Login["Last Login Update"]
    Select --> Image["Image URL Update"]
    Login --> LoginQuery["Query by email and tenantId"]
    LoginQuery --> LoginWrite["Set lastLogin and preserve version"]
    Image --> ImageQuery["Query by userId"]
    ImageQuery --> ImageWrite["Set imageUrl"]
    LoginWrite --> Mongo["MongoDB AuthUser Document"]
    ImageWrite --> Mongo
```

## Error and Result Semantics

Both methods return `void` and do not expose the `UpdateResult`. Consequently, the repository contract does not distinguish between a matched document, an unchanged value, or no matching document. Callers that require validation of persistence success must perform that policy at a higher layer or use a different repository contract.

The implementation also does not declare custom exception translation. Errors raised by `MongoTemplate`, MongoDB connectivity, query mapping, or persistence configuration propagate through the surrounding Spring data-access stack.

## Extension Guidance

Changes to this module should preserve its narrow-write design. When adding an operation:

1. Add the operation to `CustomAuthUserRepository`.
2. Implement it in `CustomAuthUserRepositoryImpl` using a targeted query and update.
3. Confirm whether the operation should be tenant-scoped.
4. Decide explicitly whether normal version handling or conflict-avoidance behavior is required.
5. Avoid read-modify-save logic for independent field updates unless the operation requires document-level validation.
6. Keep MongoDB field names centralized with the existing constants.

For authentication behavior, token issuance, authorization rules, or API contracts, refer to the higher-level service documentation rather than expanding this repository's responsibilities.

## Summary

Auth Repositories is a small but important persistence boundary for authentication-user metadata. Its interface exposes two field-level commands, and its MongoDB implementation performs targeted updates through `MongoTemplate`. Tenant-aware last-login matching and focused image URL updates reduce accidental cross-tenant writes and minimize optimistic-lock contention while keeping authentication persistence separate from authentication orchestration.
