# Auth Repositories

## Overview

The Auth Repositories module provides the MongoDB persistence adapter used to maintain authentication-related fields on `AuthUser` records. It is supplied by the OpenFrame OSS Library through the `com.openframe.oss:openframe-data-mongo-sync` artifact, pinned by this repository at version `7.0.11`.

The module intentionally exposes a small, field-level update contract rather than a general-purpose user repository. It supports two authentication-adjacent operations:

- Recording the latest successful login for a user within a tenant.
- Updating a user's profile image URL.

Both operations execute targeted MongoDB updates through Spring Data's `MongoTemplate`. They do not load and save the complete user document, which reduces unnecessary object mapping and avoids conflicts caused by unrelated edits.

## Module Location and Ownership

The implementation is defined in the OpenFrame OSS Library, not in this repository's source tree:

- [CustomAuthUserRepository interface](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/auth/CustomAuthUserRepository.java)
- [CustomAuthUserRepositoryImpl implementation](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/auth/CustomAuthUserRepositoryImpl.java)

The package is `com.openframe.data.repository.auth`. The implementation operates on the `AuthUser` MongoDB document and requires a configured `MongoTemplate` supplied by the consuming application context.

## Architecture Overview

The Auth Repositories module sits between authentication and user-management services and the MongoDB persistence layer. Callers depend on the interface, while Spring Data infrastructure injects the implementation with a `MongoTemplate`.

```mermaid
flowchart LR
    Caller["Authentication or User Service"] --> Contract["CustomAuthUserRepository"]
    Contract --> Adapter["CustomAuthUserRepositoryImpl"]
    Adapter --> Template["Spring Data MongoTemplate"]
    Template --> Mongo["MongoDB AuthUser Document"]
```

The module does not define authentication flows, token issuance, authorization rules, or HTTP endpoints. Those concerns remain in the services that call this persistence contract and in the security-related modules that configure them.

## Core Components

### CustomAuthUserRepository

`CustomAuthUserRepository` is the persistence-facing contract. It declares two operations:

- `updateLastLogin(String email, String tenantId, Instant lastLogin)` updates the login timestamp for the user identified by email and tenant.
- `updateImageUrl(String userId, String imageUrl)` updates the image URL for the user identified by ID.

Keeping these operations in an interface allows callers to remain independent of MongoDB query construction and makes the persistence behavior replaceable in tests or alternate adapters.

### CustomAuthUserRepositoryImpl

`CustomAuthUserRepositoryImpl` implements the contract with `MongoTemplate`. Its constructor receives the template through dependency injection. The implementation centralizes the MongoDB field names used by the updates:

- `_id` identifies a user for image updates.
- `email` and `tenantId` identify a user for login updates.
- `lastLogin` stores the login timestamp.
- `imageUrl` stores the profile image location.
- `version` participates in optimistic-concurrency handling.

## Update Operations

### Recording the Last Login

`updateLastLogin` builds a query matching both `email` and `tenantId`, then performs `updateFirst` against the `AuthUser` collection. The update sets `lastLogin` to the supplied `Instant` and increments `version` by zero.

The zero increment is deliberate. It prevents Spring's normal version increment behavior from turning a login timestamp write into a conflicting edit of the user record. A login can therefore be recorded without competing with a separate user change merely because both operations touch the same document.

```mermaid
sequenceDiagram
    participant Service as "Authentication Service"
    participant Repository as "CustomAuthUserRepositoryImpl"
    participant Mongo as "MongoDB"

    Service->>Repository: updateLastLogin(email, tenantId, timestamp)
    Repository->>Mongo: Match email and tenantId
    Repository->>Mongo: Set lastLogin and preserve version
    Mongo-->>Repository: Update result
    Repository-->>Service: Return after updateFirst
```

The method is void and does not expose the matched or modified count. Consequently, callers cannot distinguish a successful update from a query that matched no document through this contract alone.

### Updating the Image URL

`updateImageUrl` builds a query using the user's `_id` and performs a field-level update that sets `imageUrl`. Unlike the login update, it does not explicitly modify `version` in the `Update` object. The implementation comment records that Spring continues to apply its normal version behavior for this write.

This approach avoids a read-modify-save cycle. The repository changes only the requested field and does not overwrite unrelated user properties that may have changed since a caller last read the document.

## Data and Concurrency Behavior

The module uses two distinct update policies:

| Operation | Query key | Updated fields | Version behavior |
| --- | --- | --- | --- |
| Last login | `email` plus `tenantId` | `lastLogin` | Explicit `inc(version, 0)` to avoid a login/edit conflict |
| Image URL | `_id` | `imageUrl` | Spring's normal version handling remains active |

Both operations use `MongoTemplate.updateFirst`, so each call targets at most the first matching `AuthUser` document. The repository does not validate input values, normalize email addresses, verify image URLs, or report missing records. Those policies belong to the calling service or a higher validation layer.

## Runtime Dependencies

The module relies on the following runtime capabilities provided by the OpenFrame OSS Library and the consuming service:

1. A MongoDB connection configured for the application.
2. A Spring-managed `MongoTemplate` bean.
3. The `AuthUser` document mapping used by Spring Data MongoDB.
4. Tenant-aware data access configuration where required by the application.
5. A caller that supplies the correct user identity and timestamp values.

The repository itself does not create connections, manage transactions, or configure indexes. Database and tenant-isolation behavior is supplied by the surrounding MongoDB infrastructure modules.

## Error and Result Semantics

The methods return `void`. They do not return an updated `AuthUser`, an update count, or a domain result. MongoDB and Spring Data exceptions are not caught in the implementation, so persistence failures propagate to the caller.

Because the operations are field-level writes, callers should consider the following behavior when designing retries:

- Repeating a last-login update is safe with respect to the targeted field, but the timestamp supplied by the caller determines the final value.
- Repeating an image URL update is safe if the same URL is supplied.
- A missing user is not represented as a distinct return value.
- Exceptions from MongoDB or the mapping layer remain visible to the calling service.

## Integration Flow

The typical runtime flow is:

```mermaid
flowchart TD
    Start["Authentication or Profile Event"] --> Identity["Resolve User Identity"]
    Identity --> Operation{"Which field changes?"}
    Operation -->|"Login"| Login["Query email and tenantId"]
    Operation -->|"Profile image"| Image["Query _id"]
    Login --> LoginUpdate["Set lastLogin and preserve version"]
    Image --> ImageUpdate["Set imageUrl"]
    LoginUpdate --> Write["MongoTemplate updateFirst"]
    ImageUpdate --> Write
    Write --> Result["Return to Calling Service"]
```

## Design Considerations

### Tenant Scoping

The last-login operation includes `tenantId` in its query so that the same email value can be resolved within the correct tenant boundary. The image update uses the user ID as its key; the caller and the surrounding data-access configuration are responsible for ensuring that the ID is valid in the active tenant context.

### Partial Writes

Partial updates reduce the risk of replacing unrelated fields with stale values. They are especially appropriate for login metadata and profile image metadata, which can change independently of the rest of an authentication user record.

### Optimistic Concurrency

The implementation treats login metadata differently from profile metadata. Login recording is designed not to conflict with an ordinary user edit, while image changes retain the standard version behavior. Consumers should preserve this distinction when adding new methods rather than applying one concurrency policy indiscriminately.

## Extension Guidance

When extending the Auth Repositories module:

- Keep query construction and MongoDB field names inside the repository implementation.
- Add narrowly scoped methods for independently mutable authentication fields.
- Preserve tenant criteria for operations whose identity is tenant-relative.
- Prefer atomic field updates over read-modify-save when the operation changes one or a few fields.
- Define explicit result semantics if a new operation must distinguish a missing user from a successful update.
- Avoid adding authentication policy or token logic to this persistence adapter.

## Summary

The Auth Repositories module is a focused MongoDB adapter for authentication-user metadata. `CustomAuthUserRepository` defines the update contract, and `CustomAuthUserRepositoryImpl` executes atomic `MongoTemplate` updates against `AuthUser` documents. Its most important behavior is the deliberate concurrency distinction between last-login writes and image URL writes, combined with tenant-aware lookup for login updates.
