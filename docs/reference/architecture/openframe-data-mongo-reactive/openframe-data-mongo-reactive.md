# Openframe Data Mongo Reactive

## Overview

The Openframe Data Mongo Reactive module provides the non-blocking MongoDB persistence boundary used by reactive application paths in OpenFrame. It is published by the OpenFrame OSS Library as the Maven artifact `com.openframe.oss:openframe-data-mongo-reactive`, consumed by this repository at version `7.0.11`.

The module is intentionally small. It contributes:

- Spring configuration that enables reactive MongoDB repository scanning.
- A reactive OAuth client repository keyed by client identifier.
- A reactive tenant onboarding progress repository keyed by tenant identifier.
- A reactive user onboarding progress repository keyed by user and tenant identifiers.

The repository interfaces use Spring Data's `ReactiveMongoRepository` and return Reactor `Mono` values. They do not block while waiting for MongoDB results and can therefore be composed by WebFlux or other reactive callers.

## Role in the System

Openframe Data Mongo Reactive sits between reactive service or gateway code and MongoDB document models. The document types are supplied by the shared Mongo data model layer, while the blocking repository implementations remain in Openframe Data Mongo Sync. This module adds reactive access paths without duplicating domain documents or introducing a second persistence model.

```mermaid
flowchart LR
    Caller["Reactive service or WebFlux gateway"] --> Repository["Reactive repository interfaces"]
    Repository --> Spring["Spring Data Reactive MongoDB"]
    Spring --> Mongo["MongoDB"]
    Repository --> Documents["Mongo document models"]
    Documents --> Common["Openframe Data Mongo Common"]
    Sync["Openframe Data Mongo Sync"] -.->|"blocking counterpart for selected repositories"| Documents
```

### Runtime Boundary

The module is a library rather than a standalone application. It has no application entry point, controller, scheduler, database migration, or command-line interface. A consuming Spring application must provide the MongoDB connection and the reactive Mongo infrastructure; the module supplies repository registration and repository contracts.

## Architecture Overview

The module has two layers:

1. **Configuration layer** — `MongoReactiveConfig` enables repository discovery in the `com.openframe.data.reactive.repository` package.
2. **Repository layer** — reactive repository interfaces expose standard CRUD operations plus focused lookup methods for OAuth and onboarding records.

```mermaid
flowchart TD
    Config["MongoReactiveConfig"] --> Scan["Enable reactive repository scanning"]
    Scan --> OAuth["ReactiveOAuthClientRepository"]
    Scan --> Tenant["ReactiveTenantOnboardingProgressRepository"]
    Scan --> User["ReactiveUserOnboardingProgressRepository"]
    OAuth --> OAuthDoc["OAuthClient document"]
    Tenant --> TenantDoc["TenantOnboardingProgress document"]
    User --> UserDoc["UserOnboardingProgress document"]
```

The repository package is explicitly selected rather than relying on broad component scanning. This keeps reactive repository discovery scoped to the module's reactive package and avoids accidentally registering unrelated repositories.

## Configuration

### Mongo Reactive Config

`MongoReactiveConfig` is a Spring `@Configuration` class with `@EnableReactiveMongoRepositories(basePackages = "com.openframe.data.reactive.repository")`. When the containing application imports or component-scans this configuration, Spring Data creates reactive repository proxies for the interfaces under that package.

Responsibilities:

- Mark the module as Spring configuration.
- Enable Spring Data reactive Mongo repository support.
- Restrict repository discovery to the module's reactive repository namespace.
- Provide the registration hook needed by consuming reactive services.

The class does not define a Mongo client, connection URI, credentials, codec configuration, indexes, or transaction policy. Those concerns belong to the consuming application's infrastructure configuration and the complementary Mongo data modules.

Source: [MongoReactiveConfig.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-reactive/src/main/java/com/openframe/data/config/MongoReactiveConfig.java)

## Reactive Repository Contracts

### OAuth Client Repository

`ReactiveOAuthClientRepository` extends `ReactiveMongoRepository<OAuthClient, String>` and is annotated with `@Repository`.

It provides:

- Standard reactive CRUD operations inherited from `ReactiveMongoRepository`.
- `findByClientId(String clientId)`, which returns `Mono<OAuthClient>`.

The identifier type for the repository is `String`. The derived query method expresses a lookup by the OAuth client's logical `clientId`, rather than by the Mongo document identifier. A missing client is represented by an empty `Mono`, while a matching client produces one `OAuthClient` value.

Source: [ReactiveOAuthClientRepository.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-reactive/src/main/java/com/openframe/data/reactive/repository/oauth/ReactiveOAuthClientRepository.java)

### Tenant Onboarding Progress Repository

`ReactiveTenantOnboardingProgressRepository` extends `ReactiveMongoRepository<TenantOnboardingProgress, String>` and exposes `findByTenantId(String tenantId)` as `Mono<TenantOnboardingProgress>`.

The repository is explicitly described as a reactive view of tenant onboarding progress for the WebFlux gateway. It mirrors the blocking `TenantOnboardingProgressRepository` in Openframe Data Mongo Sync.

This repository is **not tenant-aware through an implicit aspect**. The shared SaaS runtime bypasses the tenant aspect, so callers must pass `tenantId` explicitly in every query. That explicit parameter is part of the isolation contract: callers must not omit it or substitute a tenant value obtained from an unrelated request context.

Source: [ReactiveTenantOnboardingProgressRepository.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-reactive/src/main/java/com/openframe/data/reactive/repository/onboarding/ReactiveTenantOnboardingProgressRepository.java)

### User Onboarding Progress Repository

`ReactiveUserOnboardingProgressRepository` extends `ReactiveMongoRepository<UserOnboardingProgress, String>` and exposes `findByUserIdAndTenantId(String userId, String tenantId)` as `Mono<UserOnboardingProgress>`.

The compound derived query requires both dimensions of the lookup:

- `userId` identifies the user whose progress is being requested.
- `tenantId` scopes the lookup to the tenant that owns the user progress record.

As with tenant onboarding progress, the repository is not tenant-aspect-aware. The tenant identifier must be supplied explicitly by the caller on every query. The two-field predicate prevents a user progress record from being selected solely by user identifier when identifiers may be interpreted within a tenant boundary.

Source: [ReactiveUserOnboardingProgressRepository.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-reactive/src/main/java/com/openframe/data/reactive/repository/onboarding/ReactiveUserOnboardingProgressRepository.java)

## Data Access Flow

A reactive caller composes repository operations as part of a Reactor pipeline. The repository does not return a nullable value or require a blocking call; it returns a publisher that completes with zero or one document for the lookup methods shown here.

```mermaid
sequenceDiagram
    participant Gateway as "Reactive gateway"
    participant Repo as "Reactive repository"
    participant Mongo as "MongoDB"

    Gateway->>Repo: Query with explicit identifier or tenant scope
    Repo->>Mongo: Execute reactive derived query
    Mongo-->>Repo: Zero or one matching document
    Repo-->>Gateway: Mono completes with value or empty
    Gateway->>Gateway: Continue reactive pipeline
```

### Empty Results

The lookup methods return `Mono`, so no matching document is represented by completion without a value. Consumers should handle that case through normal reactive operators such as `switchIfEmpty`, `defaultIfEmpty`, or an application-specific not-found mapping. They should not call blocking extraction methods such as `block()` in a reactive request path.

### Error Propagation

MongoDB connection failures, query errors, and mapping failures propagate through the reactive publisher. Error handling belongs in the consuming service or WebFlux boundary, where the application can apply its retry, fallback, logging, and HTTP error policies.

## Tenant Isolation Considerations

The onboarding repositories make tenant scope visible in their method signatures rather than hiding it behind a repository aspect. This is important for shared or SaaS deployments:

- Tenant onboarding queries require `tenantId`.
- User onboarding queries require both `userId` and `tenantId`.
- The repository layer does not infer tenant context.
- Callers are responsible for obtaining and validating the tenant identifier before invoking the repository.
- A repository result should be treated as belonging to the requested tenant only when the query includes the correct tenant value.

This design is different from a repository that automatically injects tenant criteria. It favors an explicit contract suitable for reactive gateway access, where request context and persistence execution may be separated across asynchronous stages.

## Relationship to Adjacent Modules

### Openframe Data Mongo Common

Openframe Data Mongo Common supplies the document classes referenced by this module, including `OAuthClient`, `TenantOnboardingProgress`, and `UserOnboardingProgress`, along with shared Mongo document types and value objects. Openframe Data Mongo Reactive owns the reactive access contracts; it does not redefine those documents.

### Openframe Data Mongo Sync

Openframe Data Mongo Sync contains the blocking Mongo configuration and repository ecosystem. The onboarding repositories in this module mirror their blocking counterparts for reactive consumers. The two modules should be selected according to the execution model of the caller:

- Use reactive repositories in WebFlux or Reactor pipelines.
- Use synchronous repositories in blocking service paths.
- Avoid mixing the two models within one request path unless the boundary and scheduling strategy are deliberate.

### Openframe Security and Authorization Paths

The OAuth client repository supports reactive access to OAuth client persistence. Authentication and authorization behavior remains the responsibility of the consuming security or authorization service. This module only provides the persistence operation and does not validate credentials, issue tokens, or apply authorization policy.

## Component Inventory

| Component | Type | Persistent model | Operations |
|---|---|---|---|
| `MongoReactiveConfig` | Spring configuration | Reactive repository infrastructure | Enables scanning for `com.openframe.data.reactive.repository` |
| `ReactiveOAuthClientRepository` | Reactive repository | `OAuthClient` | CRUD plus `findByClientId` |
| `ReactiveTenantOnboardingProgressRepository` | Reactive repository | `TenantOnboardingProgress` | CRUD plus `findByTenantId` |
| `ReactiveUserOnboardingProgressRepository` | Reactive repository | `UserOnboardingProgress` | CRUD plus `findByUserIdAndTenantId` |

## Operational Expectations

### Application Configuration

A consuming application must configure the reactive MongoDB infrastructure expected by Spring Data, including the connection details and any environment-specific security settings. `MongoReactiveConfig` does not provide those values.

### Indexing

The module declares derived queries but does not declare indexes in the provided configuration or repository interfaces. Deployments should ensure that the underlying collections have appropriate indexes for `clientId`, `tenantId`, and the compound `userId` plus `tenantId` lookup used by the onboarding repositories. Index ownership and migration policy should be verified in the application's Mongo configuration and deployment process.

### Backpressure and Blocking

Repository operations are reactive and should remain inside Reactor chains. CPU-heavy or blocking work should be isolated according to the consuming application's scheduler policy. The repository itself does not create a scheduler or convert reactive operations into blocking calls.

### Observability

This module does not define metrics, tracing, audit logging, or retry behavior in the provided components. Those policies should be implemented at the application or shared infrastructure layer so they can be applied consistently across repository operations.

## Failure Modes and Handling Guidance

| Situation | Reactive result or behavior | Handling responsibility |
|---|---|---|
| No OAuth client matches `clientId` | Empty `Mono` | Map to the caller's not-found or authentication policy |
| No tenant onboarding record matches `tenantId` | Empty `Mono` | Decide whether to initialize, return a default, or report not found |
| No user onboarding record matches the compound key | Empty `Mono` | Apply user and tenant-aware not-found behavior |
| MongoDB is unavailable | Error signal | Apply application-level retry, fallback, or failure response |
| Tenant identifier is missing or incorrect | Empty or incorrect-scope result is possible | Validate request context before repository invocation |
| Blocking operation is introduced by a caller | Reactive execution can be stalled | Keep the request path non-blocking and isolate unavoidable blocking work |

## Summary

Openframe Data Mongo Reactive is a focused persistence adapter for reactive MongoDB access. Its configuration enables repository discovery, while three repository interfaces expose non-blocking OAuth and onboarding lookups. The module deliberately keeps connection configuration, document definitions, tenant-context acquisition, error policy, and operational instrumentation outside the repository contracts. Its most important safety property is the explicit tenant scope required by the onboarding queries, which places tenant isolation responsibilities directly in the consuming reactive service.
