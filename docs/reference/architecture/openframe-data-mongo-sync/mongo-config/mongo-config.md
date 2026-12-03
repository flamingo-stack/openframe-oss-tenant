# Mongo Config

## Purpose

Mongo Config is the MongoDB infrastructure configuration module supplied by the `com.openframe.oss:openframe-data-mongo-sync` library. OpenFrame OSS Tenant consumes that library at version `7.0.11`. The module establishes the Spring Data MongoDB conversion, auditing, repository, retry, index, and tenant-isolation behavior used by services that enable MongoDB.

The implementation is provided by OpenFrame OSS Library rather than this repository. The source links in this document point to the verified library sources used by the component definitions.

## Scope

Mongo Config contains the following configuration responsibilities:

- Build the single application-wide `MongoCustomConversions` bean.
- Persist `LocalDate` values at UTC midnight and read them back in UTC.
- Persist `BigDecimal` values as MongoDB Decimal128.
- Create the `MappingMongoConverter` with map-key dot replacement and Mongo auditing.
- Enable synchronous Mongo repositories in either tenant-isolated or non-isolated mode.
- Supply a tenant-aware Mongo template when tenant isolation is enabled.
- Enable Spring Retry infrastructure.
- Create, update, and remove operational MongoDB indexes during application startup.
- Enforce selected uniqueness and retention policies at the database layer.

## Architecture Overview

Mongo Config is activated by Spring configuration conditions. Mongo infrastructure is enabled first, then repository mode is selected from the tenant-isolation flag. Index initialization runs after the application context refresh and before the web server begins accepting traffic.

```mermaid
flowchart TD
    App["OpenFrame Service"] --> Props["Spring MongoDB Properties"]
    Props --> Infra["Mongo Infra Config"]
    Infra --> Conversions["Mongo Custom Conversions"]
    Infra --> Mapping["Mapping Mongo Converter"]
    Conversions --> Mapping
    Mapping --> Template["Mongo Template"]
    Props --> Mode{"Tenant Isolation Enabled?"}
    Mode -->|"No"| Standard["Mongo Sync Config"]
    Mode -->|"Yes"| Tenant["Tenant Aware Sync Config"]
    Tenant --> TenantTemplate["Tenant Aware Mongo Template"]
    Standard --> Repositories["Standard Mongo Repositories"]
    Tenant --> Repositories
    Template --> Repositories
    Infra --> Indexes["Mongo Index Config"]
    Indexes --> Database[("MongoDB")]
    Repositories --> Database
```

## Configuration Activation

### Mongo Infrastructure

`MongoInfraConfig` is conditional on `spring.data.mongodb.enabled=true`. It is ordered before Spring Boot's `DataMongoAutoConfiguration`, enables Mongo auditing, and imports `MongoCustomConversionsConfig`. Its converter bean receives the shared `MongoCustomConversions` instance instead of constructing an independent conversion registry.

Source: [MongoInfraConfig](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/config/MongoInfraConfig.java)

### Repository Mode

Repository activation requires MongoDB to be enabled. The tenant-isolation flag determines which configuration is active:

| MongoDB enabled | Tenant isolation enabled | Configuration | Behavior |
|---|---|---|---|
| `false` | Any value | Neither repository configuration | Mongo repositories are not enabled by this module. |
| `true` | `false` or missing | `MongoSyncConfig` | Enables repositories while excluding repository types marked `TenantAwareRepository`. |
| `true` | `true` | `TenantAwareSyncConfig` | Enables the complete repository package with tenant-aware repository support. |

The two repository configurations use mutually exclusive conditional expressions, so a service does not activate both repository modes at once.

Sources: [MongoSyncConfig](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/config/MongoSyncConfig.java) and [TenantAwareSyncConfig](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/config/TenantAwareSyncConfig.java)

## Conversion Pipeline

`MongoCustomConversionsConfig` owns the only `MongoCustomConversions` bean. It configures the adapter in this order:

1. Set `BigDecimalRepresentation.DECIMAL128`.
2. Register the UTC `LocalDate` converters.
3. Apply every ordered `MongoConversionsContributor` bean.

This design prevents Spring's single-bean ambiguity and gives service applications an extension point without replacing the shared conversion registry.

### UTC LocalDate Conversion

`LocalDateUtcMongoConverters` converts a `LocalDate` to a `java.util.Date` at midnight UTC. Reading performs the inverse conversion using UTC. This avoids host-time-zone-dependent values and ensures that pods in different time zones encode the same logical date identically.

This is important for exact-date comparisons and deduplication. A local-date value written at system-default midnight can represent a different UTC instant on another pod, which can cause date-based queries to miss an existing document.

### BigDecimal Conversion

`BigDecimal` values are written as MongoDB Decimal128 rather than strings. Existing data may contain both string and Decimal128 representations during a migration or rollout; both can be read as `BigDecimal`, but aggregation and comparison queries over mixed representations may require data normalization first.

### Conversion Extension Point

A service that needs additional conversions should publish a `MongoConversionsContributor` bean:

```java
@Bean
MongoConversionsContributor customConversions() {
    return adapter -> adapter.registerConverter(MyConverter.INSTANCE);
}
```

The service must not declare a second `MongoCustomConversions` bean. The contributor is applied by the module's single shared configuration.

Sources: [MongoCustomConversionsConfig](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/config/MongoCustomConversionsConfig.java), [MongoConversionsContributor](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/config/MongoConversionsContributor.java), and [LocalDateUtcMongoConverters](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/config/LocalDateUtcMongoConverters.java)

## Mapping And Tenant Isolation

`MongoInfraConfig` creates a `MappingMongoConverter` using the application's `MongoDatabaseFactory`, `MongoMappingContext`, and shared conversions. It also configures `__dot__` as the replacement for dots in map keys, allowing map keys that MongoDB cannot otherwise store directly.

When `openframe.tenant-isolation.enabled=true`, `TenantIsolationAutoConfiguration` contributes a primary `TenantAwareMongoTemplate` bean named `mongoTemplate`. The template receives a lazily injected `TenantIdProvider`, so tenant identity is resolved when a query executes rather than during early context construction. Because the tenant-aware template is a `MongoOperations` implementation and uses the default bean name, Spring Boot's ordinary Mongo template backs off and repositories use the tenant-aware implementation.

```mermaid
sequenceDiagram
    participant Service as "OpenFrame Service"
    participant Context as "Spring Context"
    participant Provider as "Tenant ID Provider"
    participant Template as "Tenant Aware Mongo Template"
    participant Mongo as "MongoDB"

    Service->>Context: Enable MongoDB and tenant isolation
    Context->>Template: Construct primary mongoTemplate bean
    Context->>Provider: Keep provider resolution lazy
    Service->>Template: Execute repository query
    Template->>Provider: Resolve current tenant
    Provider-->>Template: Return tenant identifier
    Template->>Mongo: Execute tenant-scoped operation
    Mongo-->>Template: Return documents
    Template-->>Service: Return mapped result
```

Source: [TenantIsolationAutoConfiguration](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/config/TenantIsolationAutoConfiguration.java)

## Index Lifecycle

`MongoIndexConfig` implements `SmartLifecycle`. Its phase is `0`, and `start()` invokes `initIndexes()` before marking the component as running. This makes index setup occur after context refresh but before normal web traffic. `stop()` clears the running state.

The index initializer is intentionally idempotent for named indexes. It also handles schema evolution by dropping known stale indexes and changing TTL duration with MongoDB's `collMod` command when an existing index has the expected name but a different retention period.

### Created And Maintained Indexes

| Collection or document | Index behavior | Operational purpose |
|---|---|---|
| `sso_identities` | Unique ascending `(provider, subject)` | Enforces one SSO account per user. |
| `oauth2_authorizations` | Sparse ascending `retiredRefreshTokens.value` | Speeds lookup of retired refresh tokens. |
| `application_events` | `(userId ASC, timestamp DESC)` | Supports user event history queries. |
| `application_events` | `(type ASC, metadata.tags ASC)` | Supports event type and tag filtering. |
| `AuditEvent` | TTL on `occurredAt`, seven days | Removes old audit events automatically. |
| `DeviceOsUpdateHistoryEntry` | TTL on `installedAt` | Retains OS update history for the configured duration. |
| `OsUpdateDevice` | Partial TTL on `installedAt` for `INSTALLED` records | Expires only completed OS update device records. |
| `scripts` | Partial unique `(tenantId, name)` for `ACTIVE` and `ARCHIVED` | Allows names to be reused after soft deletion. |
| `script_schedules` | Partial unique `(tenantId, name)` for `ACTIVE` and `ARCHIVED` | Applies the same soft-delete name reuse rule to schedules. |
| `knowledge_base_items` | Collated parent/type/name ordering index | Supports case-insensitive folder listing within a parent. |
| `knowledge_base_items` | Collated type/name ordering index | Supports whole-knowledge-base folder listing. |

The scripts and script-schedules partial indexes use an explicit `$in` status filter. They do not use `$ne`, because MongoDB partial indexes reject the expression form that would be rewritten as `$not`.

### Removed Legacy Indexes

Startup cleanup attempts to remove obsolete indexes from:

- `tags`: `name`, `key_org_idx`, and `key_org_entity_idx`.
- `device_software`: `tenant_title` and `tenant_vuln`.
- `software`: `installations_machine`.

A missing index is treated as a normal state and logged at debug level.

Source: [MongoIndexConfig](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/config/MongoIndexConfig.java)

## Retry Support

`RetryConfiguration` enables Spring Retry through `@EnableRetry`. Retry behavior is consumed by retry-enabled services and listeners elsewhere in the library. Mongo Config supplies the retry infrastructure; it does not define the retry policies for individual operations.

Source: [RetryConfiguration](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/config/RetryConfiguration.java)

## Startup And Request Flow

```mermaid
flowchart LR
    Refresh["Application Context Refresh"] --> Infra["Enable Mongo Infrastructure"]
    Infra --> Conversion["Build Shared Conversions"]
    Infra --> Mapping["Build Mapping Converter"]
    Refresh --> RepositoryMode["Select Repository Mode"]
    RepositoryMode --> Standard["Standard Repositories"]
    RepositoryMode --> Isolated["Tenant-Aware Repositories"]
    Refresh --> Lifecycle["Mongo Index Lifecycle Starts"]
    Lifecycle --> Ensure["Ensure and Migrate Indexes"]
    Ensure --> Ready["Service Ready"]
    Standard --> Ready
    Isolated --> Ready
    Ready --> Request["Repository Request"]
    Request --> Convert["Map Domain Values"]
    Convert --> Store[("MongoDB")]
```

## Operational Considerations

- Set `spring.data.mongodb.enabled=true` before expecting Mongo infrastructure or repositories to be created.
- Set `openframe.tenant-isolation.enabled=true` when repository operations must use the tenant-aware template. The flag changes both repository activation and the primary Mongo operations bean.
- Keep only one `MongoCustomConversions` bean in an application. Add application-specific converters through `MongoConversionsContributor`.
- Ensure the MongoDB identity used by the service can create and modify indexes. Startup index initialization is part of service readiness.
- Treat TTL indexes as asynchronous expiration policies. MongoDB removes expired documents through its TTL monitor rather than synchronously at the expiration instant.
- Review mixed string and Decimal128 data before using numeric comparison or aggregation operators on migrated fields.
- Keep the list of non-deleted `ScriptStatus` values synchronized with the partial unique index filter when adding new script states.
- Preserve the explicit index names when changing definitions. They are used to make redeployments idempotent and to identify indexes for controlled updates.

## Component Reference

| Component | Responsibility |
|---|---|
| `LocalDateUtcMongoConverters` | UTC-safe `LocalDate` to Mongo `Date` conversion. |
| `MongoConversionsContributor` | Functional extension point for the shared conversion adapter. |
| `MongoCustomConversionsConfig` | Creates the sole shared conversions bean and registers standard conversions. |
| `MongoIndexConfig` | Ensures required indexes, adjusts TTL settings, and removes stale indexes. |
| `MongoInfraConfig` | Enables auditing and creates the configured mapping converter. |
| `MongoSyncConfig` | Enables non-tenant-aware repositories when isolation is disabled. |
| `RetryConfiguration` | Enables Spring Retry infrastructure. |
| `TenantAwareSyncConfig` | Enables repositories when tenant isolation is enabled. |
| `TenantIsolationAutoConfiguration` | Supplies the primary tenant-aware Mongo template. |

## Dependency Context

OpenFrame OSS Tenant consumes `openframe-data-mongo-sync` through the OpenFrame OSS Library at pinned version `7.0.11`. Mongo Config is therefore a shared runtime foundation for the tenant service's Mongo-backed API, management, authorization, and related service modules. The module itself does not define HTTP routes; it supplies persistence infrastructure used by those higher-level services.

The source implementation is maintained in [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib), not in the OpenFrame OSS Tenant repository.
