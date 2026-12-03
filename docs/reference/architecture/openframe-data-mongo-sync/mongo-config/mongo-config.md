# Mongo Config

## Purpose

Mongo Config is the configuration boundary for synchronous MongoDB access in the `com.openframe.oss:openframe-data-mongo-sync` library. The module is supplied by OpenFrame OSS Library version `7.0.11` and is consumed by the OpenFrame OSS Tenant services at runtime.

It establishes the MongoDB infrastructure used by Spring services, including:

- Mongo auditing and the `MappingMongoConverter`.
- One shared `MongoCustomConversions` bean.
- Deterministic UTC conversion for `LocalDate` values.
- Decimal128 persistence for `BigDecimal` values.
- Repository scanning for standard and tenant-aware deployments.
- Tenant-aware MongoDB operations when tenant isolation is enabled.
- Retry support through Spring Retry.
- Startup index creation, TTL maintenance, stale-index cleanup, and collation-aware knowledge-base indexes.

The implementation is in the OpenFrame OSS Library rather than this tenant repository. The source files are linked below to preserve the ownership boundary.

## Module Location and Ownership

| Item | Value |
|---|---|
| Library | `com.openframe.oss:openframe-data-mongo-sync` |
| Library version | `7.0.11` |
| Package | `com.openframe.data.config` |
| Runtime technology | Spring Boot, Spring Data MongoDB, MongoDB |
| Main responsibility | Assemble MongoDB infrastructure for synchronous repositories |

## Architecture Overview

The configuration is activated by Spring component scanning and property conditions. `MongoInfraConfig` creates the mapping converter and imports the single custom-conversions configuration. Repository scanning then selects either the normal or tenant-aware repository path. `MongoIndexConfig` runs during lifecycle startup to make required indexes available before the service accepts traffic.

```mermaid
flowchart TD
    App["OpenFrame Service"] --> Scan["Spring Component Scan"]
    Scan --> Infra["Mongo Infra Config"]
    Infra --> Conversions["Mongo Custom Conversions"]
    Infra --> Converter["Mapping Mongo Converter"]
    Converter --> Mongo["MongoDB"]
    Scan --> Mode{"Tenant Isolation Enabled?"}
    Mode -->|"No"| Standard["Mongo Sync Config"]
    Mode -->|"Yes"| Tenant["Tenant Aware Sync Config"]
    Standard --> Repositories["Synchronous Repositories"]
    Tenant --> TenantTemplate["Tenant Aware Mongo Template"]
    TenantTemplate --> Repositories
    Repositories --> Mongo
    Scan --> Indexes["Mongo Index Config"]
    Indexes --> Mongo
    Scan --> Retry["Retry Configuration"]
```

## Configuration Components

### Mongo Infra Config

[`MongoInfraConfig.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/config/MongoInfraConfig.java) is the infrastructure entry point when `spring.data.mongodb.enabled` is `true`.

It:

- Runs before Spring Boot's `DataMongoAutoConfiguration`.
- Enables Mongo auditing.
- Imports `MongoCustomConversionsConfig`.
- Creates a `MappingMongoConverter` using the application Mongo database factory and mapping context.
- Installs the shared custom conversions.
- Replaces dots in Mongo map keys with `__dot__`, allowing map keys that would otherwise conflict with MongoDB field-name rules.

The explicit converter bean ensures that application-specific conversion behavior is applied consistently instead of relying on separately configured service-level converters.

### Mongo Custom Conversions Config

[`MongoCustomConversionsConfig.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/config/MongoCustomConversionsConfig.java) defines the only `MongoCustomConversions` bean in the library.

The bean configures two categories of conversion:

1. `BigDecimal` values are written as MongoDB Decimal128 values.
2. `LocalDate` values use the UTC converters supplied by `LocalDateUtcMongoConverters`.

Additional services must not define another `MongoCustomConversions` bean. They should expose a `MongoConversionsContributor` bean instead. Contributors are ordered and applied to the shared adapter, avoiding bean ambiguity and preserving one conversion registry for the application context.

### Local Date UTC Mongo Converters

[`LocalDateUtcMongoConverters.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/config/LocalDateUtcMongoConverters.java) supplies a writing converter and a reading converter:

- `LocalDate` to `Date`: converts the date's start of day at `ZoneOffset.UTC`.
- `Date` to `LocalDate`: reads the instant at UTC and extracts the local date.

This avoids Spring's default system-time-zone behavior. Without the explicit UTC policy, the same logical date could be persisted as different instants by pods in different time zones. That can break exact-date matching and create duplicate or overlapping period records.

### Mongo Conversions Contributor

[`MongoConversionsContributor.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/config/MongoConversionsContributor.java) is a functional extension point. A service can implement `configure` and register that implementation as a bean. The shared conversions configuration discovers contributors through `ObjectProvider`, orders them, and applies them to the same adapter.

This pattern is particularly important because the service applications scan `com.openframe.data`; defining a second conversion configuration can result in duplicate or ambiguous registration.

### Mongo Sync Config

[`MongoSyncConfig.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/config/MongoSyncConfig.java) enables standard synchronous repository scanning when both of these conditions hold:

- `spring.data.mongodb.enabled` is `true`.
- `openframe.tenant-isolation.enabled` is `false` or absent.

It scans `com.openframe.data.repository` and excludes repositories marked with `TenantAwareRepository`. This prevents tenant-specific repository fragments from being activated in a non-isolated deployment.

### Tenant Aware Sync Config

[`TenantAwareSyncConfig.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/config/TenantAwareSyncConfig.java) enables repository scanning when both MongoDB and tenant isolation are enabled.

Unlike `MongoSyncConfig`, it scans the complete repository package, including tenant-aware repositories. The two configurations are mutually exclusive through their property expressions, so a service activates one repository mode rather than both.

### Tenant Isolation Auto Configuration

[`TenantIsolationAutoConfiguration.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/config/TenantIsolationAutoConfiguration.java) supplies the `mongoTemplate` bean for tenant-isolation mode.

The bean is:

- Created only when `openframe.tenant-isolation.enabled` is `true`.
- Marked `@Primary` so tenant-aware operations win over the default template.
- Constructed with the Mongo database factory, the shared converter, and a lazily resolved `TenantIdProvider`.
- Named `mongoTemplate` so Spring Data repositories resolve it as their Mongo operations implementation.

The lazy provider injection avoids construction-order problems while still enforcing tenant selection when a query executes.

### Mongo Index Config

[`MongoIndexConfig.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/config/MongoIndexConfig.java) implements `SmartLifecycle`. Its phase is `0`, allowing the application context to refresh before index initialization while keeping index setup ahead of normal traffic handling.

On start, it performs the following work:

| Area | Behavior |
|---|---|
| SSO identities | Ensures a unique `(provider, subject)` index to enforce one SSO account per user. |
| OAuth authorizations | Ensures a sparse index for retired refresh-token lookup. |
| Application events | Adds indexes for user and timestamp, and for event type and metadata tags. |
| Audit events | Adds a seven-day TTL index on `occurredAt`. |
| OS update history | Adds a retention TTL index. |
| OS update devices | Expires only installed rows through a partial TTL index. |
| Legacy schema | Attempts to remove stale tag, device-software, and software indexes. Missing indexes are ignored. |
| Scripts | Ensures tenant/name uniqueness for active and archived scripts while allowing deleted names to be reused. |
| Script schedules | Applies the same partial-unique semantics to schedules. |
| Knowledge-base folders | Adds collation-aware indexes for parent-level and whole-knowledge-base listing. |

TTL indexes are handled specially. If an index already exists with a changed retention period, the configuration uses MongoDB `collMod` rather than recreating the index, avoiding an `IndexOptionsConflict` failure.

The index configuration is also deliberately idempotent: named indexes match the names and options used by document annotations where applicable, so startup initialization does not create conflicting duplicates.

### Retry Configuration

[`RetryConfiguration.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/config/RetryConfiguration.java) enables Spring Retry for the synchronous data layer. Repository or service methods can therefore use the retry infrastructure and annotations supplied by Spring Retry, including the optimistic-locking retry path elsewhere in the library.

## Activation Modes

```mermaid
flowchart LR
    Properties["Application Properties"] --> MongoEnabled{"Mongo Enabled?"}
    MongoEnabled -->|"No"| Disabled["Mongo Configuration Inactive"]
    MongoEnabled -->|"Yes"| Isolation{"Tenant Isolation Enabled?"}
    Isolation -->|"No"| Normal["Standard Repository Scanning"]
    Isolation -->|"Yes"| Isolated["Tenant-Aware Repository Scanning"]
    Isolated --> Template["Primary Tenant-Aware Mongo Template"]
    Normal --> DefaultTemplate["Standard Mongo Template"]
    Template --> Operations["Repository Operations"]
    DefaultTemplate --> Operations
```

The relevant properties are:

```yaml
spring:
  data:
    mongodb:
      enabled: true

openframe:
  tenant-isolation:
    enabled: false
```

When `spring.data.mongodb.enabled` is false or absent, the Mongo infrastructure, repository scanning, and tenant template are not activated by these configurations. When tenant isolation is enabled, the tenant-aware path becomes the primary Mongo operations path.

## Startup and Index Lifecycle

```mermaid
sequenceDiagram
    participant App as "Application Context"
    participant Infra as "Mongo Infra Config"
    participant Conv as "Custom Conversions"
    participant Index as "Mongo Index Config"
    participant DB as "MongoDB"

    App->>Infra: Create Mongo infrastructure
    Infra->>Conv: Build one conversion registry
    Conv-->>Infra: UTC dates and Decimal128 enabled
    Infra-->>App: Register mapping converter
    App->>Index: Start lifecycle phase zero
    Index->>DB: Ensure required indexes
    Index->>DB: Update changed TTL metadata
    Index->>DB: Drop known stale indexes
    DB-->>Index: Index state available
    Index-->>App: Mark configuration running
```

`MongoIndexConfig.stop` only changes its lifecycle state. It does not remove indexes, because indexes are persistent database metadata and should survive application restarts.

## Data Conversion Flow

```mermaid
flowchart TD
    Domain["Domain Object"] --> Mapping["Mapping Mongo Converter"]
    Mapping --> DateCheck{"LocalDate Value?"}
    DateCheck -->|"Yes"| UtcWrite["Start of Day at UTC"]
    DateCheck -->|"No"| DecimalCheck{"BigDecimal Value?"}
    UtcWrite --> MongoDate["Mongo Date"]
    DecimalCheck -->|"Yes"| Decimal128["Mongo Decimal128"]
    DecimalCheck -->|"No"| DefaultMapping["Default Mapping"]
    MongoDate --> Store["MongoDB Document"]
    Decimal128 --> Store
    DefaultMapping --> Store
    Store --> Read["Read Through Converter"]
    Read --> Domain
```

## Repository and Service Boundaries

Mongo Config is infrastructure rather than a domain repository. It supports the broader synchronous Mongo module, whose repositories cover devices, users, organizations, tickets, time entries, delivery, RMM policy and software state, OS updates, notifications, OAuth, onboarding, audit records, and related projections.

The configuration itself does not define those repository interfaces. Instead, it supplies the converter, repository scanning rules, tenant routing, retry support, and indexes that those repositories rely on. Keeping those concerns centralized prevents each repository family from implementing incompatible persistence behavior.

## Operational Considerations

### Conversion Compatibility

The Decimal128 change is compatible for reads with older string-backed `BigDecimal` values, but mixed representations can affect MongoDB comparisons and aggregations. Queries using operators such as `$gt` or `$sum` may require migration or explicit conversion of legacy values before aggregation.

### Index Permissions

The application MongoDB identity must be permitted to create, alter, and drop indexes used by `MongoIndexConfig`. A restricted identity can allow the application context to start while leaving required uniqueness or retention guarantees unenforced, depending on how the database driver reports the failure.

### Tenant Isolation

Tenant isolation depends on a working `TenantIdProvider`. The tenant-aware template is intentionally primary and uses the provider at query time. Services enabling isolation should verify that the provider resolves the expected tenant before allowing repository traffic.

### Partial Index Status Lists

The script and script-schedule indexes explicitly include `ACTIVE` and `ARCHIVED`. If another non-deleted status is introduced, the partial-index filters must be updated; using a negated `DELETED` predicate is not supported for these MongoDB partial indexes.

### TTL Semantics

MongoDB TTL cleanup is asynchronous. A record becomes eligible for deletion after its retention threshold, but removal is not an immediate transactional operation. The OS update device TTL is partial by design, so pending rows remain available until they reach the installed state.

## Extension Guidance

To add a conversion:

1. Implement `MongoConversionsContributor`.
2. Register the implementation as a Spring bean.
3. Configure the supplied `MongoConverterConfigurationAdapter`.
4. Do not declare another `MongoCustomConversions` bean.

To add a required index:

1. Prefer a stable, explicit index name.
2. Make startup initialization idempotent.
3. Consider whether an existing annotation already creates the same index.
4. Handle retention changes with index metadata modification when recreation would cause a conflict.
5. Document any partial-filter status assumptions beside the index definition.

## Source References

All implementation links below point to the OpenFrame OSS Library source because Mongo Config is provided by that upstream artifact:

- [Mongo Infra Config](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/config/MongoInfraConfig.java)
- [Mongo Custom Conversions Config](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/config/MongoCustomConversionsConfig.java)
- [Local Date UTC Mongo Converters](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/config/LocalDateUtcMongoConverters.java)
- [Mongo Conversions Contributor](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/config/MongoConversionsContributor.java)
- [Mongo Index Config](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/config/MongoIndexConfig.java)
- [Mongo Sync Config](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/config/MongoSyncConfig.java)
- [Tenant Aware Sync Config](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/config/TenantAwareSyncConfig.java)
- [Tenant Isolation Auto Configuration](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/config/TenantIsolationAutoConfiguration.java)
- [Retry Configuration](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/config/RetryConfiguration.java)
