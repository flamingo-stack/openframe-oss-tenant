# Feature Flags Repositories

## Overview

The Feature Flags Repositories module provides the persistence boundary for tenant-specific frontend feature-flag overrides. It is implemented by `FeFeatureFlagsRepository`, a Spring Data MongoDB repository in the OpenFrame OSS Library's `openframe-data-mongo-sync` artifact.

The repository is intentionally small: it inherits standard CRUD and query operations from `MongoRepository` and adds one domain-specific lookup, `findFirstBy()`. That lookup returns the current tenant's feature-flag document when one exists. Tenant isolation is supplied by the data layer's tenant aspect rather than by a method parameter or an explicit query predicate.

This module is a library component, not an HTTP endpoint or an application service. Consumers call it from higher-level configuration, API, or feature-flag services that decide how the stored overrides affect runtime behavior.

## Module Location And Ownership

| Item | Value |
| --- | --- |
| Repository interface | `com.openframe.data.repository.featureflags.FeFeatureFlagsRepository` |
| Persistence technology | Spring Data MongoDB |
| Aggregate type | `FeFeatureFlags` |
| Identifier type | `String` |
| Spring stereotype | `@Repository` |
| Artifact | `com.openframe.oss:openframe-data-mongo-sync` |
| Artifact version used by this repository | `7.0.11` |
| Source | [FeFeatureFlagsRepository.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/featureflags/FeFeatureFlagsRepository.java) |

The implementation belongs to the OpenFrame OSS Library. The OpenFrame OSS Tenant service consumes that library at runtime; therefore, the source file linked above is the authoritative implementation reference for this module.

## Architecture Overview

`FeFeatureFlagsRepository` sits between application-layer feature-flag logic and the tenant-aware MongoDB infrastructure. Spring discovers the interface through `@Repository`, creates a runtime proxy, and supplies the inherited persistence implementation.

```mermaid
flowchart LR
    Service["Feature Flag Service"] --> Repository["FeFeatureFlagsRepository"]
    Repository --> Spring["Spring Data MongoDB Proxy"]
    Spring --> Tenant["Tenant Data Aspect"]
    Tenant --> Mongo["MongoDB Feature Flag Document"]
```

The repository does not own tenant resolution, MongoDB connection configuration, or feature-flag evaluation. Those concerns remain in the surrounding application and data infrastructure.

## Public Contract

### Repository Declaration

```java
@Repository
public interface FeFeatureFlagsRepository extends MongoRepository<FeFeatureFlags, String> {
    Optional<FeFeatureFlags> findFirstBy();
}
```

The contract has two layers:

1. **Inherited persistence operations** — `MongoRepository<FeFeatureFlags, String>` supplies standard repository operations such as saving, retrieving, deleting, and querying `FeFeatureFlags` documents by their `String` identifiers.
2. **Tenant-scoped lookup** — `findFirstBy()` provides the module-specific operation for retrieving the current tenant's overrides document.

### `findFirstBy()`

| Property | Description |
| --- | --- |
| Return type | `Optional<FeFeatureFlags>` |
| Query shape | First matching document with no explicit method parameter |
| Tenant selection | Applied automatically by the tenant aspect because `FeFeatureFlags` is tenant scoped |
| Empty result | No overrides document exists for the current tenant |
| Multiple matches | The method returns one matching document; the domain expects a single current-tenant document |

The `Optional` return type makes absence explicit. Callers must choose the behavior for a tenant with no stored overrides, such as using defaults or leaving a flag unset. The repository itself does not define that fallback policy.

## Tenant Isolation

The method signature deliberately omits a `tenantId` argument. According to the repository contract, `FeFeatureFlags` is `TenantScoped`, and the tenant aspect injects the tenant criterion into the MongoDB operation. Consequently, the same repository method resolves against the tenant associated with the running pod or request context.

```mermaid
sequenceDiagram
    participant Caller as Feature Flag Consumer
    participant Repo as FeFeatureFlagsRepository
    participant Aspect as Tenant Data Aspect
    participant Mongo as MongoDB
    Caller->>Repo: findFirstBy()
    Repo->>Aspect: Build tenant-aware query
    Aspect->>Mongo: Query feature-flag document for current tenant
    Mongo-->>Aspect: Document or no result
    Aspect-->>Repo: Optional<FeFeatureFlags>
    Repo-->>Caller: Tenant overrides or empty Optional
```

This design has two important consequences:

- Callers should not attempt to select another tenant by adding an identifier to this method; tenant selection is an infrastructure concern.
- Correct tenant context initialization is a prerequisite for safe reads and writes through the repository.

## Data And Persistence Flow

The repository works with one document model, `FeFeatureFlags`, and delegates storage behavior to Spring Data MongoDB. The provided component does not expose the document's fields, collection name, indexes, or serialization rules, so those details should be treated as belonging to the document and Mongo configuration rather than inferred from this interface.

```mermaid
flowchart TD
    Start["Feature Flag Read"] --> Context["Resolve Current Tenant Context"]
    Context --> Query["Invoke findFirstBy()"]
    Query --> Filter["Tenant Aspect Adds Tenant Criterion"]
    Filter --> Store["Read FeFeatureFlags From MongoDB"]
    Store --> Found{{"Document Found?"}}
    Found -->|"Yes"| Overrides["Return Optional With Overrides"]
    Found -->|"No"| Empty["Return Empty Optional"]
```

The same tenant-aware infrastructure also applies to inherited repository operations. However, the exact behavior of writes, deletes, and other queries depends on the tenant-aware configuration and the operation used by the caller.

## Component Relationships

The module has one declared component and one direct domain dependency.

```mermaid
classDiagram
    class FeFeatureFlagsRepository {
        <<interface>>
        +findFirstBy() Optional~FeFeatureFlags~
        +save(entity) FeFeatureFlags
        +findById(id) Optional~FeFeatureFlags~
        +delete(entity) void
    }

    class MongoRepository {
        <<Spring Data interface>>
        +CRUD and query operations
    }

    class FeFeatureFlags {
        <<tenant-scoped document>>
    }

    FeFeatureFlagsRepository --|> MongoRepository
    FeFeatureFlagsRepository ..> FeFeatureFlags : persists
```

The inherited method examples in the diagram describe the standard repository contract; they are not additional methods declared by this module.

## Runtime Responsibilities

### Responsibilities Of This Module

- Expose a Spring repository bean for `FeFeatureFlags` persistence.
- Provide standard MongoDB repository operations through `MongoRepository`.
- Provide a concise lookup for the current tenant's feature-flag overrides.
- Preserve tenant-aware access by relying on the tenant aspect associated with the document model.
- Represent the absence of tenant overrides with `Optional.empty()`.

### Responsibilities Outside This Module

- Defining feature-flag names, values, or evaluation rules.
- Choosing default values when no overrides document exists.
- Establishing the current tenant context.
- Configuring MongoDB connections, codecs, collections, and indexes.
- Exposing REST, GraphQL, messaging, or command-line interfaces.
- Deciding whether a document should be created, updated, or deleted.

## Typical Read Path

A higher-level service can use the repository as the storage portion of a feature-flag evaluation flow:

1. Establish the current tenant context through the platform's request or pod context.
2. Call `findFirstBy()` through dependency injection.
3. Unwrap the returned `Optional<FeFeatureFlags>`.
4. Apply stored overrides to the caller's feature-flag evaluation policy.
5. Fall back to application defaults when the optional is empty.

```java
Optional<FeFeatureFlags> overrides = feFeatureFlagsRepository.findFirstBy();
```

The snippet shows the repository boundary only. The provided component does not define how `FeFeatureFlags` is interpreted after retrieval.

## Query Semantics And Invariants

### Single Current-Tenant Document

The method name uses Spring Data's `findFirstBy` convention. It does not accept filters because the tenant aspect contributes the effective tenant criterion. The repository documentation states that this resolves to the single document belonging to the running pod's tenant.

This implies a domain invariant: a tenant is expected to have at most one active overrides document for this lookup. If the underlying data contains multiple matching documents, `findFirstBy()` still returns only one, and selection order should not be treated as a feature-flag policy unless the surrounding persistence configuration explicitly guarantees it.

### Missing Overrides

A missing document is a valid result represented by `Optional.empty()`. Consumers should handle this case deliberately rather than treating it as a repository failure.

### Tenant Boundary

The absence of a tenant parameter is intentional, not an omission. Adding a caller-supplied tenant identifier would bypass the abstraction expressed by this module and could weaken the expected isolation model.

## Error And Failure Considerations

The interface does not declare custom exceptions or fallback behavior. Normal Spring Data and MongoDB failures may therefore propagate according to the surrounding application configuration. Operational concerns include:

- unavailable MongoDB connectivity;
- an unavailable or incorrectly initialized tenant context;
- serialization or deserialization failures for `FeFeatureFlags`;
- data that violates the expected one-document-per-tenant invariant; and
- repository proxy or application-context initialization failures.

Retry, logging, metrics, and user-facing error translation belong to the calling service or shared infrastructure. They are not implemented in `FeFeatureFlagsRepository`.

## Testing Considerations

Tests for consumers of this module should cover at least these cases:

- a current tenant with an overrides document returns a populated `Optional`;
- a current tenant without an overrides document returns `Optional.empty()`;
- tenant context changes cause the lookup to address the corresponding tenant boundary;
- repository operations do not accidentally read another tenant's document; and
- persistence failures are translated or propagated according to the consuming service's policy.

A focused repository integration test should use the same tenant-aware MongoDB configuration as production. A plain MongoDB test that omits the tenant aspect may verify basic serialization but does not verify the central isolation behavior documented by this module.

## Operational And Maintenance Notes

When changing this module or its document model, verify the following:

- the `FeFeatureFlags` document remains tenant scoped;
- tenant criteria continue to be injected for repository operations;
- the one-document-per-tenant expectation remains valid;
- callers continue to handle an empty `Optional`;
- MongoDB indexes and collection configuration remain compatible with the lookup; and
- the library version consumed by OpenFrame OSS Tenant remains aligned with the deployed service artifacts.

Because the implementation is supplied by the OpenFrame OSS Library, changes to the source file should be reviewed and released with that library before they are consumed by the tenant service.

## Summary

Feature Flags Repositories is a narrow, tenant-aware MongoDB persistence boundary. `FeFeatureFlagsRepository` combines Spring Data's standard repository capabilities with `findFirstBy()`, which retrieves the current tenant's feature-flag overrides without exposing tenant identifiers to callers. The surrounding platform supplies tenant context, MongoDB configuration, and feature-flag evaluation policy, while this module supplies the typed persistence contract.
