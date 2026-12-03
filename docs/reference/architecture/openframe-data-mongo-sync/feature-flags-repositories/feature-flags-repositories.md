# Feature Flags Repositories

The Feature Flags Repositories module provides the MongoDB persistence boundary for frontend feature-flag overrides. It is implemented by the OpenFrame OSS Library's `openframe-data-mongo-sync` artifact and consumed by tenant-aware application services at runtime. The module contains one repository interface, `FeFeatureFlagsRepository`, which reads the current tenant's feature-flag document from the `fe_feature_flags` MongoDB collection.

The repository is part of the OpenFrame OSS Tenant dependency graph through `com.openframe.oss:openframe-data-mongo-sync:7.0.11`. Its entity type is supplied by the companion `openframe-data-mongo-common` artifact.

## Module Scope

Feature Flags Repositories deliberately contains persistence concerns rather than feature-flag evaluation or API concerns. Its responsibility is to expose a Spring Data MongoDB repository for the tenant-scoped `FeFeatureFlags` document.

| Concern | Responsibility | Implementation |
| --- | --- | --- |
| Persistence abstraction | Declare CRUD access to feature-flag documents | `FeFeatureFlagsRepository` |
| Tenant selection | Resolve the document for the active tenant | `findFirstBy()` plus the tenant aspect |
| Storage model | Map feature flags to MongoDB | `FeFeatureFlags` in `openframe-data-mongo-common` |
| Feature-flag policy | Decide how flags affect application behavior | Outside this module |
| HTTP or GraphQL exposure | Publish feature flags to clients | Outside this module |

## Architecture Overview

The repository is a thin adapter between Spring Data MongoDB and the tenant-scoped feature-flag document. Spring Data supplies standard CRUD operations, while the OpenFrame tenant aspect contributes the tenant criterion to repository queries.

```mermaid
flowchart LR
    Service["Feature Flag Service"] --> Repository["FeFeatureFlagsRepository"]
    Repository --> SpringData["Spring Data MongoRepository"]
    SpringData --> TenantAspect["Tenant Isolation Aspect"]
    TenantAspect --> Mongo["MongoDB"]
    Mongo --> Collection["fe_feature_flags collection"]
    Collection --> Document["Tenant-scoped FeFeatureFlags document"]
```

### Components

#### FeFeatureFlagsRepository

`FeFeatureFlagsRepository` is a Spring `@Repository` interface:

```java
@Repository
public interface FeFeatureFlagsRepository extends MongoRepository<FeFeatureFlags, String> {

    Optional<FeFeatureFlags> findFirstBy();
}
```

The generic parameters establish the persistence contract:

- `FeFeatureFlags` is the MongoDB document type.
- `String` is the document identifier type.
- `MongoRepository` provides standard operations such as lookup by identifier, insert, update, delete, and collection-wide operations as permitted by the application's tenant-isolation configuration.
- `findFirstBy()` provides the module-specific lookup used to obtain the current tenant's overrides document.

The method returns `Optional<FeFeatureFlags>` because a tenant may not yet have a feature-flag document. Callers must therefore handle both the present-document and absent-document cases.

#### FeFeatureFlags

The document model is defined in the `openframe-data-mongo-common` artifact. It is mapped to the `fe_feature_flags` collection and implements `TenantScoped`.

| Field | Type | Persistence behavior |
| --- | --- | --- |
| `id` | `String` | MongoDB identifier via `@Id` |
| `flags` | `Map<String, Boolean>` | Feature-flag values; defaults to an empty insertion-ordered map |
| `createdAt` | `LocalDateTime` | Populated through Spring Data auditing with `@CreatedDate` |
| `updatedAt` | `LocalDateTime` | Populated through Spring Data auditing with `@LastModifiedDate` |
| `tenantId` | `String` | Indexed tenant discriminator via `@Indexed` |

The `flags` map supports named boolean flags without requiring a separate document type for every flag. The default empty `LinkedHashMap` makes a newly constructed model usable even when no overrides have been configured.

## Tenant Isolation

The key behavior of this module is tenant-aware lookup. `FeFeatureFlags` implements `TenantScoped`, and the library's tenant aspect injects the active `tenantId` criterion into the repository query. Consequently, `findFirstBy()` is not intended to search every tenant's documents. It resolves the first document visible to the tenant associated with the running application context.

```mermaid
sequenceDiagram
    participant Caller as Feature Flag Service
    participant Repo as FeFeatureFlagsRepository
    participant Aspect as Tenant Isolation Aspect
    participant Mongo as MongoDB

    Caller->>Repo: findFirstBy()
    Repo->>Aspect: Build tenant-aware query
    Aspect->>Mongo: Find one document for active tenantId
    alt Document exists
        Mongo-->>Aspect: FeFeatureFlags document
        Aspect-->>Repo: Optional containing document
        Repo-->>Caller: Tenant overrides
    else Document is absent
        Mongo-->>Aspect: No matching document
        Aspect-->>Repo: Empty result
        Repo-->>Caller: Optional.empty()
    end
```

This design provides two protections:

1. **Query scoping:** the tenant criterion is applied by the persistence infrastructure rather than being supplied by each caller.
2. **Tenant metadata:** the document retains an indexed `tenantId`, supporting efficient tenant filtering and consistent multi-tenant persistence.

The repository itself does not accept a tenant identifier. Callers should not treat `findFirstBy()` as a global lookup or bypass the tenant-aware repository infrastructure with an unscoped MongoDB query.

## Data Model and Persistence Flow

A typical read follows this path:

```mermaid
flowchart TD
    Start["Feature flag evaluation begins"] --> Lookup["Call findFirstBy()"]
    Lookup --> Scope["Apply active tenant scope"]
    Scope --> Query["Query fe_feature_flags"]
    Query --> Exists{"Tenant document exists?"}
    Exists -->|"Yes"| Return["Return Optional with flags"]
    Exists -->|"No"| Empty["Return Optional.empty()"]
    Return --> Evaluate["Caller applies feature policy"]
    Empty --> Default["Caller applies its documented default"]
```

The module does not define the caller's fallback policy. An absent document means that no persisted override document was found for the current tenant; it does not, by itself, define whether a feature is enabled or disabled. That decision belongs to the service that consumes the repository.

## Repository Contract

### Standard Repository Operations

Because the interface extends `MongoRepository<FeFeatureFlags, String>`, the application receives Spring Data's standard repository contract in addition to `findFirstBy()`:

- Read, create, update, and delete operations for `FeFeatureFlags` documents.
- Identifier-based operations using `String` IDs.
- Collection access through Spring Data's repository abstraction.
- Integration with configured MongoDB converters, auditing, indexes, and tenant isolation.

The effective safety of operations that can address multiple documents depends on the tenant-aware MongoDB configuration supplied by the library. Application code should prefer tenant-scoped operations and avoid assuming that inherited collection-wide methods are appropriate for request-level feature evaluation.

### Current Tenant Lookup

`findFirstBy()` has no filter fields because the tenant aspect supplies the effective filter. Its semantics are:

1. Identify the tenant in the current execution context.
2. Add the tenant criterion to the repository query.
3. Return the first matching `FeFeatureFlags` document.
4. Return an empty `Optional` when the tenant has no stored overrides.

The method name intentionally avoids exposing MongoDB-specific query construction to callers.

## Integration Boundaries

Feature Flags Repositories participates in a larger library composition:

```mermaid
flowchart TD
    TenantApp["OpenFrame OSS Tenant application"] --> DataSync["openframe-data-mongo-sync"]
    DataSync --> FeatureRepo["Feature Flags Repositories"]
    FeatureRepo --> DataCommon["openframe-data-mongo-common"]
    DataCommon --> FeatureDocument["FeFeatureFlags document"]
    DataSync --> MongoConfig["MongoDB and tenant configuration"]
    MongoConfig --> FeatureRepo
```

The relevant artifact relationship is:

- **Repository implementation:** `com.openframe.oss:openframe-data-mongo-sync:7.0.11`
- **Document model:** `com.openframe.oss:openframe-data-mongo-common:7.0.11`
- **Consumed by:** the OpenFrame OSS Tenant service and its composed application modules
- **Storage dependency:** MongoDB, configured by the tenant application's shared data configuration

The repository is not an independent service and does not expose a network endpoint. Its runtime behavior is activated when a consuming Spring application scans the library's repository and entity packages and provides the configured MongoDB and tenant context.

## Operational Considerations

### Missing Configuration

A missing document is represented by `Optional.empty()`. Consumers should define an explicit default behavior rather than dereferencing the result or assuming that a document always exists.

### Tenant Context

Correct tenant-context propagation is required. If the tenant context is absent or incorrect, the repository cannot reliably select the intended overrides document. Tenant context should be established before service code invokes the repository.

### Document Cardinality

The repository method returns one document even though the underlying collection can contain documents for many tenants. The tenant discriminator is what makes a single-document lookup appropriate for the current tenant. Data maintenance processes should preserve the expectation that a tenant has at most one active overrides document.

### Indexing

`tenantId` is indexed on `FeFeatureFlags`. This supports the tenant criterion injected into repository queries. The document identifier remains the MongoDB primary identifier, while `tenantId` is the application-level isolation key.

### Auditing

`createdAt` and `updatedAt` are managed through Spring Data auditing annotations on the document. Their values depend on auditing being enabled in the consuming application's MongoDB configuration.

## Testing Guidance

Tests for this module should focus on the persistence contract and tenant boundary:

- Return a populated `Optional` when the active tenant has a feature-flag document.
- Return `Optional.empty()` when the active tenant has no document.
- Verify that a lookup for one tenant cannot return another tenant's document.
- Verify that flag names and boolean values round-trip through MongoDB.
- Verify that auditing fields are populated when auditing is enabled.
- Verify that the `tenantId` index and tenant-aware query configuration are active in the deployed persistence setup.

The repository interface contains no custom algorithm, so most behavioral coverage belongs in integration tests that exercise Spring Data, MongoDB, tenant isolation, and the `FeFeatureFlags` mapping together.

## Source References

- [FeFeatureFlagsRepository.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/featureflags/FeFeatureFlagsRepository.java)
- [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib)

The repository source is maintained in the OpenFrame OSS Library and consumed by this tenant repository through the pinned `7.0.11` library dependency.
