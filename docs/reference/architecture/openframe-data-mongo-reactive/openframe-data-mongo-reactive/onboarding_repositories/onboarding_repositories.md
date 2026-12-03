# Onboarding Repositories

## Purpose

The Onboarding Repositories sub-module provides reactive read and CRUD contracts for tenant and user onboarding progress. It is designed for the shared or SaaS runtime and requires tenant scope to be passed explicitly.

## Core Components

### `ReactiveTenantOnboardingProgressRepository`

This repository extends `ReactiveMongoRepository<TenantOnboardingProgress, String>` and defines:

- `findByTenantId(String tenantId)`, returning `Mono<TenantOnboardingProgress>`.

The query identifies the onboarding progress record by tenant ID. The repository is explicitly not tenant-aware because the shared runtime bypasses the tenant aspect.

### `ReactiveUserOnboardingProgressRepository`

This repository extends `ReactiveMongoRepository<UserOnboardingProgress, String>` and defines:

- `findByUserIdAndTenantId(String userId, String tenantId)`, returning `Mono<UserOnboardingProgress>`.

The compound lookup requires both identities, ensuring that a user onboarding record is resolved within an explicit tenant boundary.

## Query Flow

```mermaid
sequenceDiagram
    participant Gateway as "WebFlux Gateway"
    participant TenantRepo as "Tenant Repository"
    participant UserRepo as "User Repository"
    participant Mongo as "MongoDB"

    Gateway->>TenantRepo: Query with tenantId
    TenantRepo->>Mongo: Find tenant onboarding progress
    Mongo-->>TenantRepo: Emit record or empty result
    TenantRepo-->>Gateway: Return Mono
    Gateway->>UserRepo: Query with userId and tenantId
    UserRepo->>Mongo: Find user onboarding progress
    Mongo-->>UserRepo: Emit record or empty result
    UserRepo-->>Gateway: Return Mono
```

## Tenant Scope

The repository methods do not obtain tenant context implicitly. Callers must validate and propagate the tenant ID associated with the authenticated request or service operation. A user ID alone is insufficient for the user progress query.

This design mirrors the blocking onboarding repositories in Openframe Data Mongo Sync while preserving the non-blocking execution model required by WebFlux. It does not replace the synchronous repositories; the appropriate repository family should be selected according to the calling application model.

## Empty Results and Error Handling

Both custom methods return `Mono` values. No matching document produces an empty publisher rather than a null value. A gateway or service should explicitly map that case to its domain response, such as an onboarding-not-found result or a default first-time state, according to application policy.

## Source

- [ReactiveTenantOnboardingProgressRepository.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-reactive/src/main/java/com/openframe/data/reactive/repository/onboarding/ReactiveTenantOnboardingProgressRepository.java)
- [ReactiveUserOnboardingProgressRepository.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-reactive/src/main/java/com/openframe/data/reactive/repository/onboarding/ReactiveUserOnboardingProgressRepository.java)
