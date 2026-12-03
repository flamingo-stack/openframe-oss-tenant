# Onboarding Repositories

## Overview

The Onboarding Repositories module provides MongoDB persistence access for onboarding progress in the OpenFrame SaaS runtime. It is supplied by the `com.openframe.oss:openframe-data-mongo-sync` artifact from OpenFrame OSS Library and is consumed by the tenant application as part of its data-access layer.

The module contains two Spring Data MongoDB repository interfaces:

- `TenantOnboardingProgressRepository`, which stores and retrieves one onboarding-progress record per tenant.
- `UserOnboardingProgressRepository`, which stores and retrieves one onboarding-progress record per user and tenant combination.

Both repositories extend `MongoRepository`, so they expose the standard Spring Data CRUD and pagination operations in addition to their onboarding-specific finder methods.

## Module Boundary

The module is intentionally narrow. It does not define onboarding workflows, HTTP endpoints, validation rules, or tenant provisioning behavior. Instead, it supplies persistence contracts that higher-level services can use to load, create, update, and delete onboarding-progress documents.

The repository interfaces are defined in the upstream OpenFrame OSS Library source:

- [`TenantOnboardingProgressRepository.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/onboarding/TenantOnboardingProgressRepository.java)
- [`UserOnboardingProgressRepository.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/onboarding/UserOnboardingProgressRepository.java)

## Architecture Overview

The application layer calls the repository contracts. Spring Data MongoDB provides the runtime implementation, while MongoDB stores the onboarding-progress documents. The repository methods use method-name query derivation, so no explicit query strings are declared in this module.

```mermaid
flowchart LR
    App["Onboarding Application Services"] --> TenantRepo["Tenant Onboarding Progress Repository"]
    App --> UserRepo["User Onboarding Progress Repository"]
    TenantRepo --> SpringData["Spring Data MongoDB"]
    UserRepo --> SpringData
    SpringData --> Mongo["MongoDB"]
    Mongo --> TenantDoc["Tenant Onboarding Progress Document"]
    Mongo --> UserDoc["User Onboarding Progress Document"]
```

### Repository Responsibilities

| Repository | Document Scope | Explicit Finder | Lookup Keys |
| --- | --- | --- | --- |
| `TenantOnboardingProgressRepository` | Tenant-level progress | `findByTenantId` | `tenantId` |
| `UserOnboardingProgressRepository` | User-level progress within a tenant | `findByUserIdAndTenantId` | `userId`, `tenantId` |

## Tenant Progress Persistence

`TenantOnboardingProgressRepository` extends `MongoRepository<TenantOnboardingProgress, String>`. The `String` type is the repository identifier type, while `TenantOnboardingProgress` is the persisted document type.

Its domain-specific method is:

```java
Optional<TenantOnboardingProgress> findByTenantId(String tenantId)
```

The method returns an `Optional`, which makes the absence of a tenant progress document explicit. Callers can use the inherited `save` operation to create or update the record and the inherited lookup and deletion operations when appropriate.

The repository is annotated with `@Repository`, allowing Spring component scanning and exception translation to recognize it as a persistence component.

## User Progress Persistence

`UserOnboardingProgressRepository` extends `MongoRepository<UserOnboardingProgress, String>`. It uses the same identifier type as the tenant repository, but its document scope is a user within a tenant.

Its domain-specific method is:

```java
Optional<UserOnboardingProgress> findByUserIdAndTenantId(String userId, String tenantId)
```

Spring Data derives the query from the method name and applies both predicates. The explicit tenant key prevents a user-progress lookup from being expressed only in terms of `userId`, which is important when the same user identifier can exist in more than one tenant context.

## Tenant Isolation Contract

Both interfaces are deliberately plain `@Repository` components rather than tenant-aware repositories. Their source documentation states that the SaaS-side runtime runs with tenant isolation disabled and bypasses the tenant aspect.

Consequently, callers must provide the tenant identifier explicitly:

- Tenant progress uses `findByTenantId(String tenantId)`.
- User progress uses `findByUserIdAndTenantId(String userId, String tenantId)`.

This is a caller responsibility and should be preserved when adding service methods around these repositories. A caller that omits or misidentifies `tenantId` can retrieve the wrong progress record or fail to find the intended record.

## Data Access Flow

A typical read or write follows the sequence below:

```mermaid
sequenceDiagram
    participant Service as "Onboarding Service"
    participant Repo as "Spring Data Repository"
    participant Mongo as "MongoDB"

    Service->>Repo: Provide tenantId or userId and tenantId
    Repo->>Mongo: Execute derived onboarding-progress query
    Mongo-->>Repo: Return matching document or no result
    Repo-->>Service: Return Optional progress record
    Service->>Repo: Save changed progress when onboarding advances
    Repo->>Mongo: Insert or update progress document
    Mongo-->>Repo: Confirm persistence
    Repo-->>Service: Return saved progress record
```

## Operational Considerations

### Missing Records

Both finder methods return `Optional`. Higher-level services should define the behavior for a missing record, such as initializing progress, reporting that onboarding has not started, or returning a domain-specific error. The repository itself does not choose that policy.

### Query Derivation

The finder names are part of the persistence contract. The property names in the methods must match the corresponding document properties:

- `tenantId` for tenant progress.
- `userId` and `tenantId` for user progress.

If a document property is renamed, the repository method and any callers must be updated together.

### Identifier Type

The repository identifier generic is `String` for both document types. The exact identifier-generation and document-field behavior belongs to the document definitions and MongoDB mapping configuration outside this module.

## Dependency And Delivery Context

OpenFrame OSS Tenant consumes the OpenFrame OSS Library MongoDB synchronization artifact at version `7.0.11`. The onboarding repositories are therefore library-provided persistence contracts assembled into the tenant runtime rather than locally implemented repository classes.

The module participates in the broader application architecture as follows:

```mermaid
flowchart TD
    TenantRuntime["OpenFrame OSS Tenant Runtime"] --> DataArtifact["openframe-data-mongo-sync 7.0.11"]
    DataArtifact --> Onboarding["Onboarding Repositories"]
    Onboarding --> TenantProgress["Tenant Progress Storage"]
    Onboarding --> UserProgress["User Progress Storage"]
    TenantProgress --> MongoDB["MongoDB"]
    UserProgress --> MongoDB
```

## Extension Guidelines

When extending this module:

1. Keep repository interfaces focused on persistence queries rather than onboarding business rules.
2. Include `tenantId` explicitly in user- and tenant-scoped queries.
3. Prefer Spring Data method derivation when a query can be expressed clearly through the method name.
4. Preserve `Optional` return types for lookups where no progress document is a valid state.
5. Use the existing upstream source as the authoritative implementation reference before changing behavior.
6. Add indexes or custom query implementations only when the corresponding document mapping and workload requirements have been verified.

## Summary

The Onboarding Repositories module is the persistence boundary for tenant and user onboarding progress. Its two repository interfaces provide standard MongoDB CRUD operations plus explicit, tenant-aware lookup methods. The most important design constraint is that tenant isolation is not applied automatically in the SaaS runtime, so every caller must supply the correct `tenantId` when reading or writing onboarding state.
