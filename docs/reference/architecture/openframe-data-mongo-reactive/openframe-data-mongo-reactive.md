# Openframe Data Mongo Reactive

## Overview

Openframe Data Mongo Reactive is the reactive MongoDB persistence module used by the OpenFrame tenant services. It enables Spring Data MongoDB repositories that return Project Reactor publishers, allowing WebFlux request paths to access OAuth client and onboarding-progress data without blocking application threads.

The module is published by the OpenFrame OSS Library as `com.openframe.oss:openframe-data-mongo-reactive` version `7.0.11`. The tenant repository consumes that artifact as part of its service runtime. The implementation is supplied by the library source rather than duplicated in this repository.

## Purpose and Scope

The module has two responsibilities:

- Register reactive MongoDB repositories under `com.openframe.data.reactive.repository`.
- Provide non-blocking repository contracts for OAuth clients and tenant or user onboarding progress.

It is a persistence boundary, not a domain-service layer. It does not define HTTP endpoints, authentication flows, onboarding business rules, tenant resolution, or MongoDB connection properties. Those concerns are supplied by the consuming applications and by the synchronous MongoDB and common-data modules.

## Architecture Overview

```mermaid
flowchart LR
    App["WebFlux Application"] --> Config["MongoReactiveConfig"]
    Config --> Repositories["Reactive Mongo Repositories"]
    Repositories --> Mongo["MongoDB"]
    Repositories --> OAuth["OAuthClient"]
    Repositories --> TenantProgress["TenantOnboardingProgress"]
    Repositories --> UserProgress["UserOnboardingProgress"]
```

`MongoReactiveConfig` enables repository scanning for the module's reactive repository package. Spring Data then creates runtime implementations for the repository interfaces and connects them to the configured MongoDB infrastructure.

## Module Components

### Reactive Mongo Configuration

[`MongoReactiveConfig`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-reactive/src/main/java/com/openframe/data/config/MongoReactiveConfig.java) is a Spring `@Configuration` class with `@EnableReactiveMongoRepositories`. Its scan base is `com.openframe.data.reactive.repository`, which includes the OAuth and onboarding repositories described below.

The configuration class is intentionally empty. Its annotation is the integration contract: once the library is on the application classpath and component scanning reaches the package, Spring registers reactive repository beans.

### OAuth Client Repository

[`ReactiveOAuthClientRepository`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-reactive/src/main/java/com/openframe/data/reactive/repository/oauth/ReactiveOAuthClientRepository.java) extends `ReactiveMongoRepository<OAuthClient, String>`.

It provides:

- Standard reactive CRUD operations keyed by a string identifier.
- `findByClientId(String clientId)`, a derived Spring Data query returning `Mono<OAuthClient>`.
- A repository bean marked with `@Repository` for injection into reactive services.

A missing client is represented by an empty `Mono`, while a matching client produces one `OAuthClient` value. The repository does not itself enforce OAuth policy or transform the stored document.

### Tenant Onboarding Progress Repository

[`ReactiveTenantOnboardingProgressRepository`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-reactive/src/main/java/com/openframe/data/reactive/repository/onboarding/ReactiveTenantOnboardingProgressRepository.java) extends `ReactiveMongoRepository<TenantOnboardingProgress, String>` and adds `findByTenantId(String tenantId)`.

This repository is intended for the shared or SaaS runtime's reactive gateway path. It is explicitly not tenant-aware through an aspect. Callers must supply the tenant identifier in every query, which keeps the tenant boundary visible at the repository call site.

### User Onboarding Progress Repository

[`ReactiveUserOnboardingProgressRepository`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-reactive/src/main/java/com/openframe/data/reactive/repository/onboarding/ReactiveUserOnboardingProgressRepository.java) extends `ReactiveMongoRepository<UserOnboardingProgress, String>` and adds `findByUserIdAndTenantId(String userId, String tenantId)`.

The compound lookup requires both identity dimensions. This prevents a user-progress lookup from relying on user ID alone and makes the tenant partition explicit in the reactive API.

## Repository Composition

All three repositories use Spring Data's interface-based repository model:

```java
@Repository
public interface ReactiveUserOnboardingProgressRepository
        extends ReactiveMongoRepository<UserOnboardingProgress, String> {

    Mono<UserOnboardingProgress> findByUserIdAndTenantId(String userId, String tenantId);
}
```

The method names are query derivation contracts. Spring Data parses the names and creates MongoDB queries at runtime; the module contains no handwritten query implementation in these components.

## Request and Data Flow

```mermaid
sequenceDiagram
    participant Request as "WebFlux Request"
    participant Service as "Reactive Service"
    participant Repo as "Repository Proxy"
    participant DB as "MongoDB"

    Request->>Service: Request onboarding or OAuth data
    Service->>Repo: Invoke derived repository method
    Repo->>DB: Execute non-blocking MongoDB operation
    DB-->>Repo: Return document or no result
    Repo-->>Service: Mono value or empty Mono
    Service-->>Request: Continue reactive response pipeline
```

The repository methods return immediately with a `Mono`. Subscription and completion are managed by the surrounding Reactor pipeline. Consumers should preserve this behavior by composing publishers rather than calling blocking extraction methods.

## Tenant Isolation Model

The onboarding repositories document an important boundary: tenant context is not injected by a tenant-aware repository aspect in this reactive module. Instead:

1. The caller obtains or determines the tenant identifier.
2. The caller passes it to `findByTenantId` or `findByUserIdAndTenantId`.
3. Spring Data derives a MongoDB query containing the supplied tenant field.
4. The returned `Mono` completes with the matching progress document or no value.

This design is appropriate for shared or SaaS flows where the request path already carries tenant context. It also means callers must not omit, substitute, or reuse tenant identifiers across requests.

## Integration Boundaries

### MongoDB Configuration

`MongoReactiveConfig` enables repositories but does not configure the MongoDB URI, credentials, database name, codecs, retry behavior, or connection pool. Those settings must be provided by the consuming Spring application and its broader MongoDB configuration modules.

### Domain Documents

The repository interfaces refer to `OAuthClient`, `TenantOnboardingProgress`, and `UserOnboardingProgress` documents. Their fields, MongoDB mappings, and lifecycle behavior belong to the data model supplied by the OpenFrame data modules. This module only declares the reactive access contracts.

### Synchronous Persistence

The onboarding repository comments identify corresponding blocking repositories in the synchronous MongoDB module. The reactive repositories are intended for WebFlux paths and should not be treated as replacements for synchronous repositories in blocking workflows.

## Operational Considerations

- **Non-blocking execution:** Keep repository calls inside Reactor operators and avoid converting the `Mono` to a blocking value on an event-loop thread.
- **Explicit tenant criteria:** Always pass the correct tenant ID to onboarding queries.
- **Empty results:** Handle an empty `Mono` as a normal not-found case where appropriate.
- **Bean discovery:** Ensure the consuming application scans the `com.openframe.data` package and loads the configuration class.
- **Database readiness:** Repository initialization depends on the application's reactive MongoDB client and MongoDB availability.

## Dependency and Delivery Context

The tenant service consumes the reactive MongoDB artifact from the OpenFrame OSS Library at version `7.0.11`. The library source links above are pinned to the source revision represented by the provided component definitions.

At deployment time, the tenant services use MongoDB through the platform's configured data-source services. This module does not publish a standalone process or container; it is packaged into applications that use the reactive repository beans.

## Component Reference

| Component | Role | Reactive result |
|---|---|---|
| `MongoReactiveConfig` | Enables reactive repository scanning | Configuration bean |
| `ReactiveOAuthClientRepository` | Reads OAuth client documents | `Mono<OAuthClient>` |
| `ReactiveTenantOnboardingProgressRepository` | Reads tenant onboarding progress | `Mono<TenantOnboardingProgress>` |
| `ReactiveUserOnboardingProgressRepository` | Reads user onboarding progress within a tenant | `Mono<UserOnboardingProgress>` |

## Summary

Openframe Data Mongo Reactive is a small integration module with a focused responsibility: expose selected MongoDB documents through Spring Data's reactive repository abstraction. Its value comes from combining repository query derivation, Reactor-compatible return types, and explicit tenant criteria for shared-runtime onboarding data. Business services remain responsible for authorization, validation, error mapping, and response composition.
