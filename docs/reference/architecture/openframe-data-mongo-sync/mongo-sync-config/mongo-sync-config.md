# Mongo Sync Config

## Purpose

Mongo Sync Config is the MongoDB configuration slice of the `com.openframe.oss:openframe-data-mongo-sync` library. OpenFrame OSS Tenant consumes this library at version `7.0.11`. The module assembles the Spring Data MongoDB infrastructure required by OpenFrame services, including:

- Conditional MongoDB activation and auditing.
- A single shared custom-conversions bean.
- UTC-stable `LocalDate` persistence and Decimal128 `BigDecimal` persistence.
- Synchronous repository scanning for shared and tenant-isolated deployments.
- Tenant-aware MongoDB operations when tenant isolation is enabled.
- Startup index creation, migration cleanup, and selected TTL policies.
- Spring Retry enablement for retryable data operations.

The implementation is supplied by the OpenFrame OSS Library rather than this repository. The source files documented here are in [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/tree/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync).

## Architectural Role

Mongo Sync Config sits between Spring Boot's MongoDB auto-configuration and the repository implementations in `com.openframe.data.repository`. It selects one of two repository modes, configures the mapping converter used by both modes, and initializes operational indexes after the application context has refreshed.

```mermaid
flowchart TD
    Properties["Spring configuration properties"] --> Mode{"Tenant isolation enabled?"}
    Mode -->|"false"| Shared["Mongo Sync Config"]
    Mode -->|"true"| Tenant["Tenant-Aware Sync Config"]
    Infra["Mongo Infra Config"] --> Converter["Mapping Mongo Converter"]
    Conversions["Mongo Custom Conversions Config"] --> Converter
    Shared --> Repositories["Standard Mongo repositories"]
    Tenant --> TenantTemplate["Tenant-Aware Mongo Template"]
    TenantTemplate --> Repositories
    Converter --> Repositories
    Indexes["Mongo Index Config"] --> Database["MongoDB collections and indexes"]
    Repositories --> Database
    Retry["Retry Configuration"] --> RepositoryOperations["Retry-enabled operations"]
    RepositoryOperations --> Database
```

### Runtime Preconditions

The infrastructure is enabled only when `spring.data.mongodb.enabled` is `true`. Repository scanning additionally requires that MongoDB is enabled. Tenant isolation is selected with `openframe.tenant-isolation.enabled`:

| MongoDB | Tenant isolation | Active repository configuration | Result |
|---|---|---|---|
| Disabled | Either value | None from the sync configurations | Mongo Sync Config does not activate Mongo infrastructure |
| Enabled | `false` | `MongoSyncConfig` | Standard repositories use the regular Mongo operations bean |
| Enabled | `true` | `TenantAwareSyncConfig` and `TenantIsolationAutoConfiguration` | All repositories can use tenant-aware operations |

`MongoInfraConfig` is conditional on MongoDB being enabled and is ordered before Spring Boot's `DataMongoAutoConfiguration`. `TenantIsolationAutoConfiguration` is conditional on tenant isolation, and publishes the tenant-aware bean under the conventional `mongoTemplate` name so repository resolution continues to work without service-specific changes.

## Configuration Components

### Mongo Infra Config

`MongoInfraConfig` is the base MongoDB infrastructure configuration. It enables Mongo auditing, imports `MongoCustomConversionsConfig`, and creates the `MappingMongoConverter` used to map domain objects to MongoDB documents.

The converter is built with:

- A `DefaultDbRefResolver` backed by the application's `MongoDatabaseFactory`.
- The shared `MongoMappingContext`.
- The single `MongoCustomConversions` bean.
- `__dot__` as the replacement for dots in MongoDB map keys.

The mapping converter is available only when MongoDB is explicitly enabled, preventing accidental database initialization in services that do not use MongoDB.

### Mongo Custom Conversions Config

`MongoCustomConversionsConfig` defines the module's one and only `MongoCustomConversions` bean. Spring Data MongoDB accepts one conversions bean for this infrastructure; defining another bean can make the application context ambiguous.

The bean applies conversions in a deterministic sequence:

1. Configure `BigDecimal` to use MongoDB `Decimal128`.
2. Register the UTC `LocalDate` converters.
3. Apply each ordered `MongoConversionsContributor` supplied by an application or another library.

The contributor interface is the extension point for additional conversions. Applications should register a `MongoConversionsContributor` bean instead of defining a second `MongoCustomConversions` bean. This is especially important because the OpenFrame services scan `com.openframe.data`, which can cause configuration classes to be discovered through component scanning as well as auto-configuration.

### Local Date UTC Mongo Converters

`LocalDateUtcMongoConverters` prevents host timezone differences from changing the stored instant for a logical date.

- Writing converts a `LocalDate` to the start of that date at `UTC`, then to `java.util.Date`.
- Reading converts the MongoDB date instant back to a `LocalDate` in `UTC`.

This avoids the default system-zone behavior in Spring's JSR-310 converters. Without the explicit UTC policy, pods in different timezones can encode the same date as different instants. That can break exact-date lookups and create duplicate or overlapping period documents.

The converter list is exposed as a pair of singleton enum converter instances, making it safe to register repeatedly during construction of the shared conversions adapter.

### Mongo Sync Config

`MongoSyncConfig` activates standard synchronous repository scanning when MongoDB is enabled and tenant isolation is disabled. It scans `com.openframe.data.repository` and excludes repositories marked with `TenantAwareRepository`.

This exclusion prevents tenant-aware repository fragments from being installed in a deployment that has no tenant-aware Mongo template. The configuration also imports `ClientVersionThreshold`, allowing repository behavior that depends on client-version compatibility to be initialized with the repository set.

### Tenant-Aware Sync Config

`TenantAwareSyncConfig` activates when both MongoDB and tenant isolation are enabled. Unlike the shared mode, it scans the complete `com.openframe.data.repository` package, including tenant-aware repositories.

The mode does not create a second repository hierarchy. It changes the operations implementation used by the same repository package so tenant filtering is applied centrally.

### Tenant Isolation Auto-Configuration

`TenantIsolationAutoConfiguration` provides the tenant-aware infrastructure required by tenant-aware repository fragments. It creates a primary `TenantAwareMongoTemplate` using:

- `MongoDatabaseFactory` for the underlying database connection.
- `MongoConverter` for document mapping.
- A lazily injected `TenantIdProvider` for resolving the current tenant.

The `TenantIdProvider` is lazy so construction order does not depend on the concrete provider implementation. The provider is resolved when a query needs the tenant identifier, after the application context is ready.

The bean is named `mongoTemplate`. This deliberate name causes Spring Boot's ordinary Mongo template auto-configuration to back off and allows repositories that resolve the conventional `mongoOperations` bean to use tenant-aware operations transparently.

### Retry Configuration

`RetryConfiguration` enables Spring Retry for the application context with `@EnableRetry`. Retry behavior is implemented by retryable operations elsewhere in the library; this configuration supplies the required proxying and interception infrastructure.

## Index Lifecycle

`MongoIndexConfig` implements `SmartLifecycle`. Its `start()` method initializes indexes after context refresh and before the application begins normal traffic, then marks the component as running. Its lifecycle phase is `0`.

Index initialization is intentionally explicit for indexes that enforce correctness or support operational behavior. The process is designed to be idempotent where possible by using stable index names and `ensureIndex`.

```mermaid
flowchart TD
    Refresh["Application context refresh"] --> Start["Mongo Index Config starts"]
    Start --> Ensure["Ensure required indexes"]
    Ensure --> Unique["Enforce uniqueness"]
    Ensure --> Query["Create query and sort indexes"]
    Ensure --> Ttl["Create or update TTL indexes"]
    Ensure --> Cleanup["Drop known stale indexes"]
    Ensure --> Knowledge["Create collated knowledge-base indexes"]
    Unique --> Ready["Mark lifecycle component running"]
    Query --> Ready
    Ttl --> Ready
    Cleanup --> Ready
    Knowledge --> Ready
```

### Identity, Authorization, and Event Indexes

The lifecycle initializes indexes for:

- `sso_identities`: a unique compound index on `provider` and `subject`, enforcing the one-SSO-account-to-one-user invariant.
- `oauth2_authorizations`: a sparse index on `retiredRefreshTokens.value`, accelerating unknown refresh-token lookups.
- `application_events`: compound indexes for user and timestamp queries, and for event type and metadata tags.
- `AuditEvent`: a seven-day TTL index on `occurredAt`.

The SSO and OAuth index names match the corresponding document annotations. Matching names and options make explicit initialization and annotation-driven index creation idempotent.

### OS Update Retention

Two OS-update-related TTL policies are managed:

- `DeviceOsUpdateHistoryEntry` expires according to its declared retention duration using `installedAt`.
- `OsUpdateDevice` uses a partial TTL index that applies only when status is `INSTALLED`.

The partial filter intentionally excludes pending rows. A pending update can retain its installation timestamp while waiting for a device restart and must not expire before installation completes.

If an existing TTL index has the expected name but a changed retention duration, the module uses MongoDB's `collMod` command to update `expireAfterSeconds` in place. Recreating the index would fail with an index-options conflict.

### Script and Schedule Uniqueness

The `scripts` and `script_schedules` collections receive partial unique indexes on `(tenantId, name)`. The indexes include only `ACTIVE` and `ARCHIVED` records, so a soft-deleted script or schedule does not reserve its name permanently.

The implementation uses `$in` in the partial filter rather than `$ne`. MongoDB partial indexes reject the equivalent `$not` expression produced by `$ne`. The active-status list must remain synchronized with the non-deleted values of `ScriptStatus`.

### Knowledge Base Folder Indexes

Two indexes support case-insensitive, collation-aware knowledge-base folder listing:

- A parent-scoped index on tenant, parent, type, name, and descending identifier.
- A whole-knowledge-base index on tenant, type, name, and descending identifier.

Both indexes use the folder-name collation from `CustomKnowledgeBaseItemRepositoryImpl`. A query specifying a collation can use an index only when the index was created with the same collation.

### Legacy Index Cleanup

The lifecycle attempts to remove known obsolete indexes from collections such as `tags`, `device_software`, and `software`. Missing indexes are treated as normal and logged at debug level, allowing clean installations and upgraded installations to use the same startup path.

The plain `(tenantId, name)` index on `scripts` is intentionally retained. Spring may recreate it at every boot, and dropping it on a shared collection could interfere with an index build performed by another application instance.

## Data Mapping And Consistency Policies

### Decimal Values

`BigDecimal` values are written as MongoDB Decimal128 values. This is the native decimal representation and avoids creating new string-encoded decimal values. During migrations or rolling upgrades, existing collections can contain both strings and Decimal128 values, and both can be read as `BigDecimal`.

Queries that compare or aggregate mixed historical values may require data normalization first. The conversion setting does not itself migrate existing documents.

### Tenant Isolation

Tenant isolation is applied at the Mongo operations boundary rather than duplicated across every repository method. In tenant-aware mode, `TenantAwareMongoTemplate` receives the current tenant from `TenantIdProvider` and is exposed as the primary `mongoTemplate`.

This design keeps repository interfaces stable while ensuring tenant-aware repository fragments use the tenant-filtering operations implementation. In non-tenant mode, tenant-aware repositories are excluded from scanning to avoid constructing fragments without the required infrastructure.

### Auditing

Mongo auditing is enabled by `MongoInfraConfig`. Auditable document fields are therefore populated through Spring Data's auditing infrastructure whenever the relevant domain types and auditor configuration are present in the hosting service.

## Startup And Request Flow

```mermaid
sequenceDiagram
    participant App as "OpenFrame service"
    participant Spring as "Spring context"
    participant Infra as "Mongo Infra Config"
    participant Mode as "Repository mode"
    participant Index as "Mongo Index Config"
    participant Mongo as "MongoDB"

    App->>Spring: Start application
    Spring->>Infra: Evaluate MongoDB enabled property
    Infra->>Spring: Register converter and auditing infrastructure
    Spring->>Mode: Select shared or tenant-aware repository scanning
    Spring->>Index: Start lifecycle component
    Index->>Mongo: Ensure indexes and apply cleanup
    Mongo-->>Index: Index initialization result
    Index-->>Spring: Mark component running
    App->>Mode: Execute repository operation
    Mode->>Mongo: Map and execute synchronous query
```

## Extension And Integration Guidance

### Adding A Custom Converter

Add a `MongoConversionsContributor` bean and configure the supplied `MongoConverterConfigurationAdapter`. Do not add another `MongoCustomConversions` bean. This preserves the UTC date and Decimal128 policies and avoids bean ambiguity.

### Adding An Index

Prefer a stable, explicit index name for indexes managed by application startup. Use `ensureIndex` for idempotent creation. For TTL changes, inspect the existing index and use `collMod` when MongoDB rejects recreation because only the expiration option changed.

Before removing an existing index, verify whether Spring annotations recreate it or whether another application instance may be building it on a shared collection.

### Choosing Repository Mode

Use standard repository mode for a deployment where tenant isolation is disabled. Enable tenant-aware mode only when a compatible `TenantIdProvider` is available. The two modes are mutually exclusive through their conditional expressions.

## Operational Considerations

- MongoDB must be enabled explicitly with `spring.data.mongodb.enabled=true` for this module to activate.
- Tenant-aware mode requires `openframe.tenant-isolation.enabled=true` and a resolvable `TenantIdProvider`.
- Index initialization requires MongoDB access during lifecycle startup, even though a context refresh without lifecycle startup may not need a database connection.
- Stable index names are part of the migration and rollout contract. Renaming one can cause duplicate indexes or leave obsolete indexes behind.
- TTL expiration is asynchronous MongoDB behavior, so retention durations are minimum-oriented rather than exact deletion timestamps.
- Mixed string and Decimal128 historical values can affect MongoDB comparison and aggregation semantics.

## Source Components

The documented components are published by `com.openframe.oss:openframe-data-mongo-sync` in the OpenFrame OSS Library at version `7.0.11`:

- [LocalDateUtcMongoConverters.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/config/LocalDateUtcMongoConverters.java)
- [MongoConversionsContributor.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/config/MongoConversionsContributor.java)
- [MongoCustomConversionsConfig.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/config/MongoCustomConversionsConfig.java)
- [MongoIndexConfig.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/config/MongoIndexConfig.java)
- [MongoInfraConfig.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/config/MongoInfraConfig.java)
- [MongoSyncConfig.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/config/MongoSyncConfig.java)
- [RetryConfiguration.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/config/RetryConfiguration.java)
- [TenantAwareSyncConfig.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/config/TenantAwareSyncConfig.java)
- [TenantIsolationAutoConfiguration.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/config/TenantIsolationAutoConfiguration.java)

## Summary

Mongo Sync Config provides the shared MongoDB contract for OpenFrame services. It combines conditional repository selection, centralized mapping, UTC and Decimal128 conversion policies, tenant-aware database operations, retry enablement, and lifecycle-managed indexes. Its main safety properties are the single custom-conversions bean, explicit tenant-mode separation, stable index management, and timezone-independent date persistence.
