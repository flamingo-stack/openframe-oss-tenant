# Onboarding Repositories

## Purpose

The Onboarding Repositories module provides MongoDB persistence interfaces for onboarding progress at two scopes:

- **Tenant scope**: one onboarding progress record per tenant.
- **User scope**: one onboarding progress record per user within a tenant.

The module is supplied by the OpenFrame OSS Library through the `com.openframe.oss:openframe-data-mongo-sync` artifact at version `7.0.11`. The OpenFrame OSS Tenant service consumes these interfaces as part of its MongoDB-backed data layer; the repository interfaces themselves are defined in the library rather than in this repository.

The module contains two Spring Data repositories:

| Repository | Document | Logical key used by the finder | Scope |
| --- | --- | --- | --- |
| `TenantOnboardingProgressRepository` | `TenantOnboardingProgress` | `tenantId` | Tenant |
| `UserOnboardingProgressRepository` | `UserOnboardingProgress` | `userId` and `tenantId` | User within tenant |

## Architecture Overview

The repositories are thin persistence boundaries. Spring Data MongoDB generates their implementations at runtime from the repository interfaces and finder method names. Each interface also inherits the standard CRUD and query operations exposed by `MongoRepository`.

```mermaid
flowchart LR
    App["OpenFrame application service"] --> TenantRepo["TenantOnboardingProgressRepository"]
    App --> UserRepo["UserOnboardingProgressRepository"]
    TenantRepo --> TenantDoc["TenantOnboardingProgress document"]
    UserRepo --> UserDoc["UserOnboardingProgress document"]
    TenantDoc --> Mongo["MongoDB"]
    UserDoc --> Mongo
```

The two repository types intentionally separate tenant-level progress from user-level progress. This prevents a user onboarding record from being addressed without its tenant context and permits tenant-wide progress to be queried independently.

## Repository Components

### Tenant Onboarding Progress Repository

`TenantOnboardingProgressRepository` is a Spring `@Repository` for `TenantOnboardingProgress` documents. It extends `MongoRepository<TenantOnboardingProgress, String>`, so its identifier type is `String` and it inherits standard operations such as save, find by identifier, delete, and existence checks.

Its module-specific operation is:

```java
Optional<TenantOnboardingProgress> findByTenantId(String tenantId);
```

The method expresses a lookup for the tenant's onboarding progress record. The `Optional` result makes the absence of a record explicit, which is appropriate for tenants that have not started onboarding or for environments where progress has not yet been initialized.

The source implementation is maintained in the OpenFrame OSS Library:

- [TenantOnboardingProgressRepository.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/onboarding/TenantOnboardingProgressRepository.java)

### User Onboarding Progress Repository

`UserOnboardingProgressRepository` is a Spring `@Repository` for `UserOnboardingProgress` documents. It extends `MongoRepository<UserOnboardingProgress, String>` and therefore receives the standard MongoDB CRUD repository contract in addition to its user-specific finder.

Its module-specific operation is:

```java
Optional<UserOnboardingProgress> findByUserIdAndTenantId(String userId, String tenantId);
```

The compound finder requires both identifiers. This makes the tenant boundary part of the repository query rather than relying on the caller to find a user record first and apply tenant filtering later. The `Optional` result represents the case where the user has no stored onboarding progress for the specified tenant.

The source implementation is maintained in the OpenFrame OSS Library:

- [UserOnboardingProgressRepository.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/onboarding/UserOnboardingProgressRepository.java)

## Query and Persistence Contract

### Inherited Repository Contract

Both interfaces inherit the `MongoRepository` contract. The inherited API provides the persistence operations needed by a service layer without requiring hand-written MongoDB templates for basic access:

- Create or replace a progress document with `save`.
- Retrieve a document by its MongoDB identifier with `findById`.
- Test for an identifier with `existsById`.
- Remove a document with `delete`, `deleteById`, or related methods.
- Retrieve multiple documents with the standard collection methods.

The two declared finder methods add the business keys used by onboarding flows. Their names follow Spring Data's derived-query convention, so the framework derives the MongoDB predicates from the method names.

### Finder Semantics

```mermaid
flowchart TD
    Start["Onboarding progress lookup"] --> Scope{"Requested scope?"}
    Scope -->|"tenant"| TenantQuery["findByTenantId(tenantId)"]
    Scope -->|"user"| UserQuery["findByUserIdAndTenantId(userId, tenantId)"]
    TenantQuery --> TenantResult["Optional tenant progress"]
    UserQuery --> UserResult["Optional user progress"]
    TenantResult --> Persist["Read or update MongoDB document"]
    UserResult --> Persist
```

The finder methods do not create records. A caller must decide how to handle an empty `Optional`, such as initializing progress, returning an onboarding default, or reporting that progress has not yet been recorded. Those policies belong to the consuming service layer and are not defined by these repository interfaces.

## Tenant Isolation Considerations

Both repository source files explicitly document that they are deliberately plain `@Repository` interfaces rather than tenant-aware repositories. The SaaS-side runtime runs with tenant isolation disabled and bypasses the tenant aspect for these repositories.

As a result:

- `TenantOnboardingProgressRepository` requires callers to provide the tenant identifier through `findByTenantId(String tenantId)`.
- `UserOnboardingProgressRepository` requires callers to provide both the user identifier and tenant identifier through `findByUserIdAndTenantId(String userId, String tenantId)`.
- The repository layer does not infer the tenant from ambient context.
- Callers must validate and propagate the correct `tenantId` explicitly.

This explicit-tenant contract is especially important for user lookups: querying by `userId` alone is not part of the module's API and would not provide the same tenant boundary as the compound finder.

## Data Flow

A typical read or update flow is handled by a higher-level onboarding service:

1. The application identifies whether the operation is tenant-scoped or user-scoped.
2. The caller supplies the required tenant identifier, and the user identifier when applicable.
3. Spring Data invokes the derived finder against MongoDB.
4. The caller receives an `Optional` containing the progress document or an empty result.
5. The caller applies onboarding policy and may persist a new or updated document through the inherited `save` operation.

```mermaid
sequenceDiagram
    participant Service as "Onboarding service"
    participant Repo as "Spring Data repository"
    participant DB as "MongoDB"

    Service->>Repo: Supply tenantId or userId and tenantId
    Repo->>DB: Execute derived MongoDB query
    DB-->>Repo: Matching progress document or no result
    Repo-->>Service: Return Optional progress
    Service->>Repo: Save new or updated progress when required
    Repo->>DB: Persist progress document
    DB-->>Repo: Confirm persistence
    Repo-->>Service: Return saved progress
```

## Dependencies and Integration Boundary

The module relies on the following runtime abstractions:

- **Spring Data MongoDB**: supplies `MongoRepository`, repository proxy generation, CRUD behavior, and derived-query interpretation.
- **OpenFrame onboarding documents**: `TenantOnboardingProgress` and `UserOnboardingProgress` are the persisted document types referenced by the repositories.
- **OpenFrame OSS Library**: owns and publishes the repository interfaces in `com.openframe.oss:openframe-data-mongo-sync`.
- **OpenFrame OSS Tenant**: consumes the library artifact and provides the application runtime, MongoDB configuration, and higher-level onboarding behavior.

The repository interfaces do not define HTTP endpoints, message topics, onboarding step names, or progress-transition rules. Those concerns belong to the services and APIs that use the repositories.

## Operational and Security Notes

- Treat `tenantId` as a required isolation input for every repository call.
- Do not replace the user compound finder with a user-only lookup in consuming code.
- Handle empty `Optional` values deliberately; absence is part of the repository contract.
- Keep persistence policy outside the repository interfaces so onboarding workflows can define initialization and transition behavior.
- Ensure MongoDB configuration and indexes are supplied by the surrounding data layer. The provided interfaces declare no explicit indexes or custom query annotations.

## Component Inventory

| Component | Responsibility | Source |
| --- | --- | --- |
| `TenantOnboardingProgressRepository` | Reads and persists tenant-level onboarding progress, including lookup by `tenantId`. | [OpenFrame OSS Library source](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/onboarding/TenantOnboardingProgressRepository.java) |
| `UserOnboardingProgressRepository` | Reads and persists user-level onboarding progress within an explicit tenant, including lookup by `userId` and `tenantId`. | [OpenFrame OSS Library source](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/onboarding/UserOnboardingProgressRepository.java) |

## Summary

The Onboarding Repositories module is a small but important persistence boundary for onboarding state. It offers standard MongoDB repository behavior plus two explicit business-key lookups: one for a tenant and one for a user within a tenant. Because tenant isolation is intentionally disabled in the SaaS-side runtime, every caller is responsible for passing the correct tenant identifier and handling missing progress records safely.
