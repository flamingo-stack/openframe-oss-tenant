# Push Repositories

## Overview

The Push Repositories module defines the persistence contract for push-device registrations. It belongs to the `openframe-data-mongo-sync` artifact in OpenFrame OSS Library and exposes a Spring Data repository for `PushDevice` records.

The module is intentionally small: its core component is `PushDeviceRepository`. The interface supports looking up registrations by user, removing one registration by both user and token, and removing a collection of tokens. Tenant-aware repository infrastructure supplies the tenant boundary while the repository limits the inherited Spring Data surface to operations that are appropriate for this data set.

The implementation is consumed at runtime through the `openframe-data-mongo-sync` dependency pinned by OpenFrame OSS Tenant at version `7.0.11`.

## Module Position

Push Repositories is part of the MongoDB synchronous data layer. It works with the push-device document model and the common tenant-aware repository infrastructure. The module tree also identifies a separate Push Implementation Repositories module, which supplies custom repository behavior; that implementation is not part of the core component documented here.

```mermaid
flowchart LR
    caller["Application Service"] --> contract["PushDeviceRepository"]
    contract --> tenant["Tenant-Aware Repository Infrastructure"]
    tenant --> mongo["MongoDB PushDevice Collection"]
    contract -.-> document["PushDevice Document"]
```

## Core Component

### PushDeviceRepository

`PushDeviceRepository` is a Java interface in the `com.openframe.data.repository.push` package.

```java
@TenantAwareRepository
public interface PushDeviceRepository
        extends Repository<PushDevice, String>, CustomPushDeviceRepository {

    List<PushDevice> findByUserId(String userId);

    long deleteByUserIdAndToken(String userId, String token);

    long deleteByTokenIn(Collection<String> tokens);
}
```

The interface has three notable characteristics:

- It is annotated with `@TenantAwareRepository`, marking it for tenant-aware data access.
- It extends Spring Data's `Repository` rather than `MongoRepository`.
- It extends `CustomPushDeviceRepository`, allowing custom behavior to be supplied separately from the contract.

The source comment explicitly explains why the narrow `Repository` base is important: inherited `count()` and `deleteAll()` operations would not be tenant-scoped in this repository shape. In particular, an inherited `deleteAll()` could remove push-device rows across every tenant. Keeping the base interface narrow prevents those operations from being exposed accidentally.

## Repository Operations

### Find Registrations by User

`findByUserId(String userId)` returns a list of `PushDevice` records associated with the supplied user identifier.

This operation is useful when a caller needs to enumerate all push registrations for a user. The return type is `List<PushDevice>`, so callers should handle both an empty result and multiple registrations. The repository contract does not impose ordering, pagination, or deduplication semantics.

### Delete One User-Bound Token

`deleteByUserIdAndToken(String userId, String token)` removes registrations matching both the user identifier and the token. It returns the number of deleted rows.

The compound predicate is a deliberate authorization and ownership safeguard. A token that has been rebound to another user cannot be deregistered by supplying only the old user's identifier. The expected result is normally zero or one row, as documented by the repository source.

### Delete a Collection of Tokens

`deleteByTokenIn(Collection<String> tokens)` removes registrations whose tokens occur in the supplied collection and returns the number of deleted rows.

This operation is intended for batch cleanup. Unlike the user-bound deletion method, its method name does not include `userId`; callers must therefore treat it as a broader operation and use it only where the surrounding tenant-aware and application-level authorization rules make the requested token set safe. The repository contract does not specify behavior for an empty collection, duplicate tokens, or tokens that do not exist.

## Tenant Isolation

Tenant isolation is a primary design concern for this module. The `@TenantAwareRepository` annotation identifies the repository as subject to the shared tenant-aware data access mechanism. The repository also avoids exposing generic inherited methods whose behavior would not automatically be tenant-scoped.

The effective safety model has two layers:

1. **Repository boundary:** only the explicitly declared lookup and deletion methods are exposed through the public contract.
2. **Tenant-aware infrastructure:** the repository is marked for tenant-aware handling when it accesses `PushDevice` data.

```mermaid
flowchart TD
    request["Repository Request"] --> scope["Resolve Caller Tenant"]
    scope --> predicate["Apply Tenant Boundary"]
    predicate --> operation{{"Requested Operation"}}
    operation --> find["Find by User"]
    operation --> deleteOne["Delete by User and Token"]
    operation --> deleteMany["Delete Tokens in Collection"]
    find --> result["Return Matching PushDevice Rows"]
    deleteOne --> count["Return Deleted Row Count"]
    deleteMany --> count
```

The interface-level comment is an important maintenance constraint: replacing `Repository` with a broader base interface must not reintroduce unscoped bulk operations without an equivalent tenant-safe implementation.

## Data Flow

A typical single-registration removal flow is:

1. An application service receives a request to deregister a push token.
2. The service passes the caller's user identifier and token to `deleteByUserIdAndToken`.
3. Tenant-aware repository infrastructure constrains the data access to the active tenant.
4. Spring Data derives the query from the method name.
5. The repository returns the number of deleted rows.
6. The caller can distinguish a successful removal from a token that was not registered for that user.

```mermaid
sequenceDiagram
    participant Service as Application Service
    participant Repo as PushDeviceRepository
    participant Data as Tenant-Aware Mongo Data Layer
    Service->>Repo: deleteByUserIdAndToken(userId, token)
    Repo->>Data: Apply tenant scope and derived delete query
    Data-->>Repo: Deleted row count
    Repo-->>Service: Return count
```

For a lookup flow, the service calls `findByUserId`, the data layer applies the tenant boundary, and the repository returns matching `PushDevice` records. The repository itself does not define notification delivery, token validation, user authentication, or push-provider communication; those concerns belong to callers and other modules.

## API Contract

| Method | Input | Result | Primary Use |
| --- | --- | --- | --- |
| `findByUserId` | `String userId` | `List<PushDevice>` | Retrieve a user's registered push devices |
| `deleteByUserIdAndToken` | `String userId`, `String token` | `long` | Remove one token only when it belongs to the specified user |
| `deleteByTokenIn` | `Collection<String> tokens` | `long` | Batch-remove registrations by token |

The identifier type declared by the Spring Data repository is `String`, matching the repository contract for `PushDevice` identifiers. The supplied component does not expose save, update, or generic delete methods; those capabilities may be provided through the custom repository contract or another data access path, but they should not be assumed from this interface alone.

## Relationship to Custom Repository Behavior

`PushDeviceRepository` extends `CustomPushDeviceRepository`. This separates the standard Spring Data query methods shown here from custom operations that may require hand-written persistence logic. The current module documentation covers only the methods declared directly on `PushDeviceRepository`.

The module tree lists `CustomPushDeviceRepositoryImpl` under the Push Implementation Repositories module. That implementation should be treated as the companion custom behavior for this contract. Changes to either side should preserve the tenant boundary and the semantics of the declared return values.

## Failure And Edge-Case Considerations

The interface does not declare checked exceptions or document provider-specific error types. Callers should nevertheless account for normal persistence failures raised by the underlying Spring Data and MongoDB layers.

Important edge cases include:

- **Unknown user:** `findByUserId` should be handled as an empty result when no registrations match.
- **Unknown token:** `deleteByUserIdAndToken` can return zero when the token is absent or belongs to another user.
- **Multiple registrations:** a user can receive multiple rows from `findByUserId`; callers must not assume one device per user.
- **Batch input:** callers should define their own behavior for empty, duplicate, or very large token collections because the interface does not specify those cases.
- **Tenant context:** repository calls must execute with the correct active tenant context. A missing or incorrect context can undermine the purpose of the annotation and should be rejected or handled by the shared infrastructure.
- **Bulk deletion scope:** `deleteByTokenIn` should not be substituted for the user-bound deletion method when ownership must be checked explicitly.

## Maintenance Guidance

When changing this module:

- Preserve `@TenantAwareRepository` unless the replacement mechanism provides an equivalent, verified tenant boundary.
- Do not add broad inherited repository interfaces solely for convenience.
- Keep user and token predicates aligned with the security expectations of the caller.
- Preserve deletion methods' row-count return values unless all callers are migrated together.
- Document the tenant behavior of any new custom method in both its contract and implementation.
- Add tests for cross-user token deletion attempts and cross-tenant isolation before changing query derivation or repository inheritance.

## Source Reference

The core component is implemented in the OpenFrame OSS Library:

[PushDeviceRepository.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/push/PushDeviceRepository.java)

The source file is part of the `com.openframe.oss:openframe-data-mongo-sync` artifact consumed by OpenFrame OSS Tenant at version `7.0.11`.
