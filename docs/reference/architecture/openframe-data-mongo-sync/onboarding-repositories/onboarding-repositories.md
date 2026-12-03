# Onboarding Repositories

The Onboarding Repositories module provides MongoDB persistence interfaces for tracking onboarding progress at two scopes:

- **Tenant scope**: one progress record per tenant.
- **User scope**: one progress record per user within a tenant.

The module is supplied by the OpenFrame OSS Library through the `com.openframe.oss:openframe-data-mongo-sync` artifact. In this repository, that dependency is pinned to version `7.0.11`. The repository interfaces are implemented at runtime by Spring Data MongoDB, so the module contains persistence contracts rather than hand-written query or service logic.

## Module Position

Onboarding Repositories belongs to the MongoDB synchronization and persistence layer. It is consumed by application services that need to read or update onboarding state, while MongoDB provides the durable storage backend.

```mermaid
flowchart LR
    Services["Onboarding Services"] --> Repositories["Onboarding Repositories"]
    Repositories --> SpringData["Spring Data MongoDB"]
    SpringData --> MongoDB[("MongoDB")]
    Repositories --> TenantRecord["Tenant Onboarding Progress"]
    Repositories --> UserRecord["User Onboarding Progress"]
```

## Responsibilities

The module has two repository interfaces:

| Repository | Aggregate scope | Lookup key | Return type |
| --- | --- | --- | --- |
| `TenantOnboardingProgressRepository` | Tenant | `tenantId` | `Optional<TenantOnboardingProgress>` |
| `UserOnboardingProgressRepository` | User within tenant | `userId` and `tenantId` | `Optional<UserOnboardingProgress>` |

Both interfaces extend `MongoRepository`, which supplies standard CRUD operations such as creation, retrieval by document identifier, replacement, and deletion. Each interface adds a derived finder for the business key used by its scope.

## Architecture Overview

```mermaid
flowchart TD
    TenantService["Tenant Onboarding Service"] --> TenantRepository["TenantOnboardingProgressRepository"]
    UserService["User Onboarding Service"] --> UserRepository["UserOnboardingProgressRepository"]
    TenantRepository --> TenantMongo["MongoRepository<TenantOnboardingProgress, String>"]
    UserRepository --> UserMongo["MongoRepository<UserOnboardingProgress, String>"]
    TenantMongo --> TenantCollection[("Tenant Progress Documents")]
    UserMongo --> UserCollection[("User Progress Documents")]
```

The two paths are intentionally separate. Tenant progress is addressed by a single tenant identifier, whereas user progress requires both the user identifier and tenant identifier to preserve tenant context.

## Tenant Onboarding Progress Repository

`TenantOnboardingProgressRepository` is a Spring `@Repository` for `TenantOnboardingProgress` documents. It models one onboarding progress record per tenant.

### Persistence Contract

- Extends `MongoRepository<TenantOnboardingProgress, String>`.
- Uses `String` as the MongoDB entity identifier type.
- Exposes `findByTenantId(String tenantId)`.
- Returns `Optional<TenantOnboardingProgress>` when a matching record exists.
- Returns an empty `Optional` when no tenant progress record exists.

The finder name is a Spring Data derived query. Spring Data interprets `findByTenantId` as a query against the `tenantId` property without requiring a manually written query document.

### Tenant Isolation Consideration

This repository is deliberately a plain `@Repository`, not a tenant-aware repository. The SaaS-side runtime runs with tenant isolation disabled and bypasses the tenant aspect for this access path. Callers must therefore provide the tenant identifier explicitly through `findByTenantId`.

That design makes the tenant boundary visible at the call site and avoids relying on implicit tenant context for this cross-tenant-aware persistence operation.

[View the Tenant Onboarding Progress Repository source](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/onboarding/TenantOnboardingProgressRepository.java)

## User Onboarding Progress Repository

`UserOnboardingProgressRepository` is a Spring `@Repository` for `UserOnboardingProgress` documents. It models one onboarding progress record for a user and tenant combination.

### Persistence Contract

- Extends `MongoRepository<UserOnboardingProgress, String>`.
- Uses `String` as the MongoDB entity identifier type.
- Exposes `findByUserIdAndTenantId(String userId, String tenantId)`.
- Returns `Optional<UserOnboardingProgress>` when a matching record exists.
- Returns an empty `Optional` when no matching user and tenant record exists.

The compound finder makes the tenant boundary explicit. A user identifier alone is not sufficient for lookup because the same user identity may need to be interpreted within a tenant-specific onboarding context.

### Tenant Isolation Consideration

Like the tenant repository, this interface is deliberately a plain `@Repository` rather than a tenant-aware repository. Callers must pass both `userId` and `tenantId` to `findByUserIdAndTenantId` so that the query is scoped explicitly.

[View the User Onboarding Progress Repository source](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/onboarding/UserOnboardingProgressRepository.java)

## Read And Write Flow

The repositories do not define onboarding transitions themselves. A service above them is responsible for deciding whether to create, read, update, or delete progress. The repository layer supplies the persistence operations and scoped lookup methods.

```mermaid
sequenceDiagram
    participant Service as "Onboarding Service"
    participant Repo as "Repository Interface"
    participant Spring as "Spring Data MongoDB"
    participant DB as "MongoDB"

    Service->>Repo: Lookup progress with explicit scope
    Repo->>Spring: Execute derived finder
    Spring->>DB: Query progress document
    DB-->>Spring: Matching document or no result
    Spring-->>Repo: Optional progress value
    Repo-->>Service: Progress state
    Service->>Repo: Save updated progress
    Repo->>Spring: Persist entity
    Spring->>DB: Insert or replace document
    DB-->>Spring: Persistence acknowledgement
    Spring-->>Repo: Saved entity
    Repo-->>Service: Updated progress
```

## Data Access Semantics

### Optional Results

Both scoped finder methods return `Optional`. Consumers should handle the first-onboarding case explicitly rather than assuming that a progress document already exists. A typical service-level flow is:

1. Query using the complete scope key.
2. Treat an empty result as an uninitialized onboarding record.
3. Create or initialize the corresponding progress entity.
4. Save the entity through the inherited `MongoRepository` contract.
5. Update the record as onboarding steps complete.

### Explicit Scope Keys

The lookup methods encode the module's scope rules:

- Tenant records use `tenantId`.
- User records use the pair `(userId, tenantId)`.

Services should not substitute a broader query or omit `tenantId`. Doing so would weaken the intended tenant boundary and could associate progress with the wrong tenant context.

### Inherited CRUD Operations

Because both interfaces extend `MongoRepository`, consumers also receive Spring Data's standard repository operations. The exact document schema, collection naming, indexes, and lifecycle rules are defined by the corresponding `TenantOnboardingProgress` and `UserOnboardingProgress` document models and the surrounding MongoDB configuration, not by these interfaces.

## Dependency And Runtime Context

The module is part of the OpenFrame OSS Library's MongoDB synchronization artifact:

- **Artifact**: `com.openframe.oss:openframe-data-mongo-sync`
- **Pinned version consumed by OpenFrame OSS Tenant**: `7.0.11`
- **Implementation technology**: Spring Data MongoDB
- **Persistence backend**: MongoDB
- **Repository package**: `com.openframe.data.repository.onboarding`

The repository source is maintained in the upstream library rather than this tenant repository. The source links above therefore point to the upstream OpenFrame OSS Library at the exact commit represented in the supplied component metadata.

## Operational And Maintenance Notes

- Preserve the explicit `tenantId` parameter in both lookup paths.
- Avoid replacing these interfaces with tenant-aware variants without reviewing the SaaS runtime's tenant-isolation behavior.
- Keep finder property names aligned with the document fields: `tenantId` and `userId`.
- Treat an empty `Optional` as a supported state for a new tenant or user.
- Put onboarding business rules and state transitions in services rather than repository interfaces.
- When changing the document identifiers or scope fields, review indexes and every caller that relies on the derived finder names.

## Summary

Onboarding Repositories is a small but important persistence boundary. It separates tenant-level and user-level onboarding state, uses Spring Data's derived queries for scoped retrieval, and requires callers to pass tenant context explicitly. Its two interfaces provide the durable storage contract while leaving onboarding workflows, initialization, and transition rules to higher-level services.
