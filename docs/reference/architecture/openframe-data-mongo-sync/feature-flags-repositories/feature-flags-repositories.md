# Feature Flags Repositories

## Introduction

The Feature Flags Repositories module provides the MongoDB persistence boundary for tenant-scoped frontend feature-flag overrides. It is implemented by `FeFeatureFlagsRepository`, a Spring Data MongoDB repository from the OpenFrame OSS Library's `openframe-data-mongo-sync` artifact.

The repository deliberately exposes a small API: standard MongoDB repository operations plus `findFirstBy()`, which retrieves the current tenant's feature-flag document when one exists. Tenant isolation is supplied by the data-layer tenant aspect rather than by callers constructing a tenant query themselves.

## Module Scope

The module contains one repository interface:

| Component | Responsibility |
| --- | --- |
| `FeFeatureFlagsRepository` | Persists and retrieves `FeFeatureFlags` documents using Spring Data MongoDB. |

The repository is part of the `openframe-data-mongo-sync` library. This tenant service consumes that library at version `7.0.11`, as recorded in the repository ecosystem metadata. The implementation source is maintained in the OpenFrame OSS Library:

[View `FeFeatureFlagsRepository.java` in OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/featureflags/FeFeatureFlagsRepository.java)

## Architecture Overview

`FeFeatureFlagsRepository` is a declarative persistence adapter. Spring discovers it through `@Repository` and creates a proxy backed by `MongoRepository`. The domain document is `FeFeatureFlags`, and the document identifier is a `String`.

```mermaid
flowchart LR
    Caller["Application Service"] --> Repository["FeFeatureFlagsRepository"]
    Repository --> Spring["Spring Data MongoDB"]
    Spring --> TenantAspect["Tenant Isolation Aspect"]
    TenantAspect --> Mongo["MongoDB"]
    Mongo --> Flags["Tenant-Scoped FeFeatureFlags Document"]
```

The repository does not contain business rules, HTTP handling, feature evaluation, or tenant selection logic. Those concerns remain in the services that call it and in the shared data infrastructure that applies tenant scoping.

## Repository Contract

The repository extends `MongoRepository<FeFeatureFlags, String>`, which provides standard persistence operations such as saving, loading by identifier, deleting, and querying the document collection through the Spring Data repository abstraction.

Its module-specific method is:

```java
Optional<FeFeatureFlags> findFirstBy();
```

The `Optional` result expresses the two supported outcomes:

- A tenant-scoped feature-flags document exists and is returned.
- No document exists for the current tenant and the result is empty.

The method does not accept a tenant identifier. The repository's documented contract relies on `FeFeatureFlags` being tenant-scoped, allowing the tenant aspect to inject the current tenant criterion automatically.

## Tenant Isolation

Tenant isolation is the defining behavior of this repository. At query execution time, the data-layer tenant aspect adds the current tenant's `tenantId` criterion to repository operations. Therefore, `findFirstBy()` means “find the first feature-flags document visible to the current tenant,” not “find an arbitrary document across all tenants.”

```mermaid
sequenceDiagram
    participant Service as Application Service
    participant Repo as FeFeatureFlagsRepository
    participant Aspect as Tenant Isolation Aspect
    participant Mongo as MongoDB
    Service->>Repo: findFirstBy()
    Repo->>Aspect: Build repository query
    Aspect->>Aspect: Add current tenant criterion
    Aspect->>Mongo: Query tenant-scoped collection
    Mongo-->>Aspect: Zero or one visible document
    Aspect-->>Repo: Optional<FeFeatureFlags>
    Repo-->>Service: Feature flags or empty result
```

This design keeps tenant identifiers out of ordinary callers and centralizes enforcement in the shared persistence infrastructure. Callers should not bypass the repository with an unscoped MongoDB client or assume that an empty result means the feature flags are globally absent.

## Data Flow

The normal read path is intentionally short:

1. An application service requests the current tenant's feature-flag overrides.
2. Spring dispatches the call to the generated `FeFeatureFlagsRepository` proxy.
3. The tenant aspect contributes the current tenant constraint.
4. Spring Data MongoDB executes the resulting query.
5. The repository returns an `Optional<FeFeatureFlags>` to the caller.
6. The caller applies its own defaulting or feature-evaluation policy when the optional is empty.

```mermaid
flowchart TD
    Request["Feature Flag Read Request"] --> Service["Application Service"]
    Service --> Query["findFirstBy()"]
    Query --> Scope["Apply Current Tenant Scope"]
    Scope --> Database["MongoDB Query"]
    Database --> Result{{"Document Found?"}}
    Result -->|"Yes"| Present["Return FeFeatureFlags"]
    Result -->|"No"| Empty["Return Empty Optional"]
    Present --> Service
    Empty --> Service
```

## Component Interaction

The repository participates in three layers:

| Layer | Component | Role |
| --- | --- | --- |
| Domain | `FeFeatureFlags` | Represents persisted frontend feature-flag overrides and carries tenant-scoping metadata. |
| Persistence | `FeFeatureFlagsRepository` | Declares the repository contract and the current-tenant lookup. |
| Infrastructure | Spring Data MongoDB and the tenant aspect | Generates the implementation, executes MongoDB operations, and applies tenant isolation. |

```mermaid
classDiagram
    class FeFeatureFlagsRepository {
        <<interface>>
        +findFirstBy() Optional~FeFeatureFlags~
        +save(FeFeatureFlags) FeFeatureFlags
        +findById(String) Optional~FeFeatureFlags~
        +delete(FeFeatureFlags) void
    }
    class MongoRepository {
        <<Spring Data contract>>
    }
    class FeFeatureFlags {
        <<tenant-scoped document>>
    }
    FeFeatureFlagsRepository --|> MongoRepository
    FeFeatureFlagsRepository ..> FeFeatureFlags : persists
```

The diagram shows the module's declared relationship rather than a handwritten implementation. Spring Data supplies the inherited operations and runtime proxy.

## Read And Write Semantics

### Reading Overrides

Use `findFirstBy()` when a service needs the feature-flag overrides for the tenant associated with the running application context. The method is appropriate when the data model guarantees one relevant document per tenant and the caller needs a single optional result.

Callers should handle the empty result explicitly. The repository does not define whether missing flags mean “all disabled,” “use application defaults,” or another policy; that decision belongs to the consuming service.

### Writing Overrides

Inherited `MongoRepository` methods can persist or update `FeFeatureFlags` documents. Write behavior is subject to the same tenant-aware data-layer configuration. Services performing writes should preserve the document's tenant identity and use the repository abstraction so the shared tenant and MongoDB infrastructure remains in control.

### Cardinality Assumption

The method name `findFirstBy()` returns one document even though the underlying repository abstraction can query a collection. The surrounding data model and tenant-scoping rules are expected to maintain the effective single-document-per-tenant invariant. The repository itself does not document a sorting rule or resolve multiple conflicting tenant documents.

## Process Flow

```mermaid
stateDiagram-v2
    [*] --> RequestReceived
    RequestReceived --> TenantContextAvailable
    TenantContextAvailable --> QueryExecuted
    QueryExecuted --> DocumentReturned: document exists
    QueryExecuted --> DefaultsRequired: document missing
    DocumentReturned --> [*]
    DefaultsRequired --> [*]
```

The state flow ends at the repository boundary. Feature evaluation, fallback selection, caching, and response serialization are outside this module.

## Error And Boundary Considerations

The repository returns `Optional` for absence, but infrastructure failures are still possible. MongoDB connectivity errors, mapping failures, configuration errors, and tenant-context problems are handled by the Spring and application layers rather than converted into an empty optional by this interface.

Consumers should distinguish between:

- **No document:** a valid empty result from `findFirstBy()`.
- **Persistence failure:** an exception raised while the repository or MongoDB infrastructure is unavailable or misconfigured.
- **Tenant-context failure:** a failure to determine or apply the current tenant scope.

Treating every failure as “flags are absent” could silently enable incorrect defaults or conceal tenant-isolation problems.

## Configuration And Runtime Dependencies

The module depends on the following runtime capabilities:

- Spring Data MongoDB for repository proxy generation and MongoDB access.
- MongoDB for storage of `FeFeatureFlags` documents.
- The shared tenant-aware data configuration for automatic tenant criteria injection.
- A correctly initialized tenant context for the running request or process.

The repository source does not define connection strings, collection names, indexes, retry policy, or tenant-context initialization. Those settings belong to the surrounding MongoDB and application configuration modules.

## Testing Guidance

Tests for consumers of this module should cover both repository outcomes:

1. A tenant has a feature-flags document and receives that document.
2. A tenant has no document and receives an empty `Optional`.
3. A query made under one tenant cannot return another tenant's document.
4. Persistence failures are propagated or translated according to the consuming service's error contract.

Repository integration tests should use a tenant-aware MongoDB test configuration rather than testing only an unscoped mock. A mock can verify that `findFirstBy()` was called, but it cannot prove that the tenant aspect injects the required criterion.

## Maintenance Notes

When changing this module, preserve the following invariants:

- Keep the repository tenant-safe by using the shared tenant-aware persistence path.
- Retain an optional result for the missing-document case unless all consumers are migrated to a different contract.
- Keep feature-flag evaluation policy outside the repository.
- Update consumers if the effective one-document-per-tenant assumption changes.
- Keep the source and artifact version references aligned with the OpenFrame OSS Library dependency used by this repository.

## Summary

Feature Flags Repositories is a focused persistence module centered on `FeFeatureFlagsRepository`. It combines Spring Data MongoDB's standard repository contract with a tenant-aware `findFirstBy()` lookup. Its main architectural responsibility is to make the current tenant's frontend feature-flag overrides available without exposing tenant-query mechanics to application services. Defaults, evaluation, presentation, and operational configuration remain outside the repository boundary.
