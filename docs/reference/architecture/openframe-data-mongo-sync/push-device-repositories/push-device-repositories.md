# Push Device Repositories

The Push Device Repositories module defines the persistence contract for push-notification device registrations. It is supplied by the `com.openframe.oss:openframe-data-mongo-sync` library and is consumed by the tenant service at runtime through Spring Data repository discovery.

The module is intentionally small: its public surface is the `PushDeviceRepository` interface. The interface provides user-based lookup and token-based deletion while preserving the repository's tenant-aware boundary. The custom implementation is a sibling concern that supplies behavior declared by `CustomPushDeviceRepository`; this document focuses on the repository contract exposed by this module.

## Module Location and Ownership

- **Artifact:** `com.openframe.oss:openframe-data-mongo-sync`
- **Pinned dependency version:** `7.0.11`
- **Package:** `com.openframe.data.repository.push`
- **Primary type:** `PushDeviceRepository`
- **Source repository:** [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/push/PushDeviceRepository.java)
- **Persistence model:** `PushDevice`
- **Repository key:** `String`

The source file belongs to OpenFrame OSS Library rather than the tenant repository. OpenFrame OSS Tenant assembles the library artifact into its services, so changes to this contract should be reviewed as an upstream library compatibility change as well as a tenant-runtime change.

## Responsibilities

Push Device Repositories has four primary responsibilities:

1. Expose a Spring Data repository for `PushDevice` records.
2. Find all push-device registrations associated with a user.
3. Remove one registration using both user identity and token.
4. Remove registrations for a collection of tokens.

It does not define notification delivery, token generation, Firebase or other provider integration, tenant resolution, or HTTP endpoints. Those concerns belong to callers and neighboring application services.

## Architecture Overview

The repository extends Spring Data's minimal `Repository` abstraction and a custom repository contract. It is marked with `TenantAwareRepository`, which allows the surrounding persistence infrastructure to apply tenant-aware behavior.

```mermaid
flowchart LR
    Caller["Notification or Device Service"] --> Repository["PushDeviceRepository"]
    Repository --> SpringData["Spring Data Repository Infrastructure"]
    Repository --> CustomContract["CustomPushDeviceRepository"]
    SpringData --> TenantBoundary["Tenant-Aware Persistence Boundary"]
    CustomContract --> TenantBoundary
    TenantBoundary --> Mongo["MongoDB PushDevice Records"]
```

### Contract Composition

The interface has three layers:

- **Spring Data base contract:** `Repository<PushDevice, String>` supplies the repository identity and infrastructure integration.
- **Custom contract:** `CustomPushDeviceRepository` adds module-specific operations that are not shown in the provided interface declaration.
- **Explicit query methods:** the methods declared by `PushDeviceRepository` are translated by Spring Data from their names and signatures.

The base type is deliberately `Repository`, not `MongoRepository`. The source comment calls out that inherited `count()` and `deleteAll()` are not tenant-scoped. Omitting `MongoRepository` prevents those broad operations from being exposed through this interface, reducing the risk of an accidental cross-tenant operation.

## Repository Contract

### `findByUserId`

```java
List<PushDevice> findByUserId(String userId);
```

Returns all push-device registrations associated with `userId`.

- **Input:** the user identifier.
- **Output:** a list of `PushDevice` records; an empty list represents no registrations.
- **Use:** enumerate the user's registered devices or obtain tokens for a notification fan-out operation.
- **Tenant consideration:** the repository is tenant-aware, so the call must execute inside the correct tenant context.

### `deleteByUserIdAndToken`

```java
long deleteByUserIdAndToken(String userId, String token);
```

Deletes the registration matching both a user identifier and a push token.

- **Input:** the owning user identifier and the token to remove.
- **Output:** the number of deleted rows, documented by the source as `0` or `1`.
- **Expected outcomes:** `1` means the registration was removed; `0` means no matching registration existed.
- **Security property:** requiring both values prevents a token that has been rebound to another user from being deregistered through this operation.
- **Idempotency:** repeated deletion of the same user-token pair is safe from the contract perspective because a subsequent call returns `0`.

### `deleteByTokenIn`

```java
long deleteByTokenIn(Collection<String> tokens);
```

Deletes registrations whose token is contained in `tokens`.

- **Input:** a collection of push tokens.
- **Output:** the number of deleted rows.
- **Use:** bulk cleanup, such as removing invalid or expired tokens discovered during notification delivery.
- **Scope consideration:** unlike `deleteByUserIdAndToken`, this method has no explicit user argument. Callers should invoke it only with tokens selected within the intended tenant and cleanup workflow, and should preserve the tenant context for the entire operation.
- **Empty input:** callers should avoid unnecessary calls with an empty collection unless the configured Spring Data behavior is explicitly covered by tests.

## Data and Request Flows

### User Registration Lookup

The module does not create registrations; it provides the read path used by a higher-level service when it needs a user's destinations.

```mermaid
sequenceDiagram
    participant Service as Device or Notification Service
    participant Repo as PushDeviceRepository
    participant Store as MongoDB
    Service->>Repo: findByUserId(userId)
    Repo->>Store: Query PushDevice records for userId
    Store-->>Repo: Matching registrations
    Repo-->>Service: List of PushDevice records
    Service->>Service: Select tokens for delivery
```

### User-Scoped Deregistration

```mermaid
flowchart TD
    Request["Deregistration Request"] --> Context["Establish Tenant Context"]
    Context --> Match["Match userId and token"]
    Match --> Delete["Delete Matching PushDevice"]
    Delete --> Count["Return Deleted Count"]
    Count --> Result["0 or 1 Result"]
```

The user identifier is part of the deletion predicate. This makes the repository operation narrower than token-only deletion and supports safe, repeatable deregistration behavior.

### Bulk Invalid-Token Cleanup

```mermaid
flowchart TD
    Delivery["Push Delivery Attempt"] --> Invalid["Identify Invalid Tokens"]
    Invalid --> Tenant["Retain Tenant Context"]
    Tenant --> Batch["Build Token Collection"]
    Batch --> Repository["deleteByTokenIn(tokens)"]
    Repository --> Count["Return Deleted Count"]
    Count --> Metrics["Record Cleanup Outcome"]
```

The delivery workflow, invalid-token classification, and metrics are outside this module. Push Device Repositories supplies only the persistence operation used by that workflow.

## Tenant Isolation and Safety

Tenant isolation is a central design constraint of this module.

- `PushDeviceRepository` is annotated with `@TenantAwareRepository`.
- The source explicitly avoids exposing the inherited `count()` and `deleteAll()` operations from `MongoRepository`, because those operations would not be tenant-scoped.
- Repository calls must run with the correct tenant context established by the application or persistence layer.
- `deleteByUserIdAndToken` adds an ownership predicate to the token predicate.
- `deleteByTokenIn` is broader at the method-signature level because it has no user argument. Its callers must provide a correctly scoped token set and use the correct tenant context.

This module should not be treated as a replacement for authorization. The repository constrains persistence queries; the service layer remains responsible for authenticating the actor, validating tenant membership, and deciding whether a registration may be removed.

## Relationship to the Custom Implementation

The interface extends `CustomPushDeviceRepository`, indicating that some repository behavior is implemented outside the derived query methods. The module tree identifies a sibling implementation module containing `CustomPushDeviceRepositoryImpl`.

The separation is useful for keeping concerns distinct:

- **Push Device Repositories:** stable repository contract and Spring Data-derived operations.
- **Custom Push Device Repositories Implementation:** custom query or persistence behavior required by the extended contract.
- **Application services:** tenant context, authorization, notification orchestration, retry policy, and provider integration.

Because the implementation source was not included in the provided core components, implementation-specific query pipelines, indexes, and transaction settings should not be inferred from this contract alone.

## Operational Behavior

### Empty Results and Missing Records

- `findByUserId` should be handled as a normal empty-list case.
- `deleteByUserIdAndToken` returning `0` is a normal idempotent outcome, not necessarily an error.
- `deleteByTokenIn` returning `0` means that none of the supplied tokens matched registrations in the active persistence scope.

### Bulk Operation Boundaries

The interface accepts an arbitrary `Collection<String>`. Callers should batch large token sets according to the MongoDB query limits and the application's latency budget. Batching policy is not defined by this module and must remain in the calling service.

### Observability

This interface does not declare logging or metrics. Services using it should record relevant outcomes without logging complete push tokens, because tokens are credential-like device identifiers. Prefer counts, stable internal identifiers, and redacted token representations.

## Testing Guidance

Tests for this module and its callers should cover:

1. A user with multiple registrations receives all matching `PushDevice` records.
2. An unknown user returns an empty list.
3. User-scoped deletion removes the matching user-token pair and returns `1`.
4. Repeating user-scoped deletion returns `0` without changing unrelated records.
5. A token belonging to another user is not removed by `deleteByUserIdAndToken`.
6. Bulk token deletion removes only supplied tokens and reports the deleted count.
7. Repository operations execute with the intended tenant context.
8. Broad unscoped operations such as `deleteAll()` are not exposed through the repository type.
9. Empty and large token collections follow the calling service's agreed batching behavior.

Integration tests should verify the actual tenant filter and MongoDB mapping for `PushDevice`; unit tests alone cannot prove that the persistence boundary is correctly applied.

## Extension and Change Guidance

When extending this module:

- Prefer narrowly scoped derived query methods over broad destructive methods.
- Include ownership or tenant predicates in destructive operations whenever the domain permits it.
- Preserve the minimal `Repository` base type unless tenant-safe replacements for broad operations are deliberately designed.
- Document whether a new method returns an entity, a count, or an idempotent status.
- Review callers before changing method names or parameter semantics, because Spring Data derives query behavior from the method signature.
- Keep provider-specific delivery logic out of the repository contract.

## Summary

Push Device Repositories is the persistence boundary for user-to-push-token registrations. Its small contract supports lookup, ownership-aware single deletion, and bulk token cleanup. The most important architectural property is its tenant-aware, deliberately minimal repository surface: it enables the required device-registration operations without exposing broad inherited operations that could bypass tenant isolation.
