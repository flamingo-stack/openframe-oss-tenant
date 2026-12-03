# Sequence Repositories

## Overview

The Sequence Repositories module provides MongoDB-backed, monotonically increasing counters for sequence names. It is part of the `com.openframe.oss:openframe-data-mongo-sync` library, consumed by OpenFrame OSS Tenant at version `7.0.11`.

The module exposes one repository contract through two conditionally activated implementations:

- [DefaultSequenceRepository](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/sequence/DefaultSequenceRepository.java) handles deployments without tenant isolation.
- [SequenceRepositoryImpl](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/sequence/SequenceRepositoryImpl.java) handles tenant-isolated deployments.

Both implementations atomically increment a `TenantSequence` document and return the new integer value. The active implementation is selected by the `openframe.tenant-isolation.enabled` property.

## Purpose and Scope

Sequence Repositories centralizes counter allocation for operations that need stable, incrementing identifiers. Its responsibilities are deliberately narrow:

1. Find the counter document for a sequence name.
2. Increment its `value` atomically with MongoDB `findAndModify`.
3. Create the document when it does not exist by using an upsert.
4. Return the newly incremented value.
5. Apply the correct tenant boundary for the deployment mode.

The module does not define business-specific sequence names, expose an HTTP endpoint, or manage counter resets. Callers use the shared `SequenceRepository` abstraction supplied by the library.

## Architecture Overview

The repository implementations share the same persistence algorithm but differ in the MongoDB template they use. The default implementation queries a shared counter namespace. The tenant implementation delegates tenant scoping and tenant stamping to infrastructure owned by the library.

```mermaid
flowchart LR
    Caller["Sequence Consumer"] --> Contract["SequenceRepository"]
    Contract --> Decision{"Tenant Isolation Enabled?"}
    Decision -->|"false or missing"| Default["DefaultSequenceRepository"]
    Decision -->|"true"| Tenant["SequenceRepositoryImpl"]
    Default --> Mongo["MongoDB"]
    Tenant --> Scoped["TenantAwareMongoTemplate"]
    Scoped --> Mongo
    Mongo --> Counter["TenantSequence Counter"]
```

### Runtime Selection

Spring registers both classes as repositories, but each class is guarded by `@ConditionalOnProperty`:

| Implementation | Template | Activation condition | Counter scope |
| --- | --- | --- | --- |
| `DefaultSequenceRepository` | `MongoTemplate` | `openframe.tenant-isolation.enabled=false`, or the property is absent | One counter document per sequence name across the deployment |
| `SequenceRepositoryImpl` | `TenantAwareMongoTemplate` | `openframe.tenant-isolation.enabled=true` | Counter scoped to the current tenant |

The default implementation uses `matchIfMissing = true`, making non-isolated behavior the fallback when no tenant-isolation property is configured. The tenant implementation has no fallback activation condition and is only available when isolation is explicitly enabled.

## Counter Allocation Flow

Both implementations construct the same logical query and update:

- Query criterion: `name` equals the requested sequence name.
- Update: increment `value` by one.
- Options: return the updated document and upsert if no document exists.

```mermaid
sequenceDiagram
    participant Consumer as "Sequence Consumer"
    participant Repository as "Active Repository"
    participant Template as "Mongo Template"
    participant Database as "MongoDB"

    Consumer->>Repository: getNextValue(sequenceName)
    Repository->>Repository: Build name query and increment update
    Repository->>Template: findAndModify with returnNew and upsert
    Template->>Database: Atomically find or create and increment counter
    Database-->>Template: Updated TenantSequence
    Template-->>Repository: Counter document with new value
    Repository-->>Consumer: Return value
```

### Initial Allocation

When a sequence name has no matching document, `findAndModify` uses `upsert(true)` to create it while applying the increment. The returned document is requested with `returnNew(true)`, so the caller receives the post-increment value rather than the previous value.

### Subsequent Allocation

For an existing sequence, MongoDB increments the stored `value` and returns the updated `TenantSequence`. Because the operation is performed through `findAndModify`, allocation is a single database operation rather than a separate read and write.

## Default Sequence Repository

`DefaultSequenceRepository` is the implementation for single-tenant or OSS deployments where tenant isolation is disabled. It injects a standard Spring Data `MongoTemplate` and queries the counter by sequence name alone.

Its behavior is defined in the external library source:

- [DefaultSequenceRepository.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/sequence/DefaultSequenceRepository.java)

The implementation is appropriate when all records belong to one logical tenant or when the deployment intentionally uses a shared sequence namespace. In this mode, two callers requesting the same sequence name participate in the same counter regardless of tenant context.

## Tenant-Aware Sequence Repository

`SequenceRepositoryImpl` is the implementation for tenant pods. It uses `TenantAwareMongoTemplate`, which adds the current tenant boundary to the query and stamps the tenant identifier on an upserted document.

Its behavior is defined in the external library source:

- [SequenceRepositoryImpl.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/sequence/SequenceRepositoryImpl.java)

The repository does not add a tenant identifier to the `Query` explicitly. Instead, it relies on the tenant-aware persistence infrastructure and the fact that `TenantSequence` implements the library's tenant-scoped model contract. This keeps sequence allocation code identical at the repository level while preserving isolation at the data-access boundary.

```mermaid
flowchart TD
    Request["Tenant Request"] --> Repository["SequenceRepositoryImpl"]
    Repository --> Query["Query by sequence name"]
    Query --> Scope["TenantAwareMongoTemplate injects tenant scope"]
    Scope --> Existing["Find tenant counter"]
    Scope --> Upsert["Upsert tenant-stamped counter"]
    Existing --> Increment["Increment value"]
    Upsert --> Increment
    Increment --> Result["Return new value"]
```

## Data and Consistency Model

The module operates on `TenantSequence` documents supplied by the external library. The visible repository code establishes the following persistence semantics:

- `name` identifies the logical sequence within the applicable scope.
- `value` stores the current integer counter.
- `findAndModify` combines lookup and update.
- `inc("value", 1)` advances the counter by exactly one per successful allocation.
- `returnNew(true)` returns the incremented value.
- `upsert(true)` initializes missing counters without a separate creation step.

The tenant-aware implementation adds the following infrastructure behavior:

- The query is automatically constrained to the active tenant.
- An upserted `TenantSequence` receives the tenant identifier through tenant stamping.
- Different tenants can use the same sequence name without sharing a counter.

The repository logs the sequence name and resulting value at debug level after a successful operation. The supplied implementation does not define retry logic, error translation, or explicit transaction boundaries.

## Configuration Contract

The only implementation-selection property shown by the module is:

```yaml
openframe:
  tenant-isolation:
    enabled: false
```

Use `false` for the shared, non-tenant-scoped implementation. Use `true` for tenant-aware allocation. If the property is omitted, `DefaultSequenceRepository` is eligible because its condition specifies `matchIfMissing = true`.

Configuration resolution and tenant-context propagation are provided by the surrounding MongoDB infrastructure in `openframe-data-mongo-sync`; they are not implemented by the two repository classes themselves.

## Integration Boundaries

Sequence Repositories sits at the persistence boundary of the OpenFrame platform:

- **Consumers:** application and service components that need an incrementing value depend on the `SequenceRepository` contract rather than selecting an implementation directly.
- **Persistence:** MongoDB stores `TenantSequence` documents.
- **Template selection:** Spring dependency injection supplies either `MongoTemplate` or `TenantAwareMongoTemplate` based on the active conditional repository.
- **Library ownership:** both concrete implementations come from `OpenFrame OSS Library`, artifact `com.openframe.oss:openframe-data-mongo-sync`, pinned by this repository to `7.0.11`.

No HTTP routes, messaging topics, command-line interface, or external delivery behavior are defined in the provided components.

## Operational Considerations

### Isolation Safety

Tenant deployments must enable `openframe.tenant-isolation.enabled=true` so that the tenant-aware implementation is selected. A missing property intentionally selects the non-isolated implementation, which is suitable for single-tenant deployments but should be reviewed carefully in a multi-tenant environment.

### Atomicity

Counter allocation relies on MongoDB's atomic `findAndModify` operation. Callers should treat the returned value as allocated once the operation succeeds. The repository does not provide a rollback operation for values already incremented.

### Observability

Successful increments are logged at debug level with the sequence name and new value. Monitoring or audit requirements beyond this log statement must be implemented by the caller or surrounding infrastructure.

### Failure Handling

The repository code does not catch persistence exceptions. MongoDB or template failures propagate to the caller, allowing the owning service layer to apply its own retry, timeout, or error policy.

## Component Reference

| Component | Responsibility | Source |
| --- | --- | --- |
| `DefaultSequenceRepository` | Allocates shared counters using `MongoTemplate` when tenant isolation is disabled or absent | [OpenFrame OSS Library source](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/sequence/DefaultSequenceRepository.java) |
| `SequenceRepositoryImpl` | Allocates tenant-scoped counters using `TenantAwareMongoTemplate` when tenant isolation is enabled | [OpenFrame OSS Library source](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/sequence/SequenceRepositoryImpl.java) |
| `SequenceRepository` | Shared abstraction used by both implementations | Supplied by the external library and not included in the provided core components |
| `TenantSequence` | Persistent counter document containing the sequence name and value | Supplied by the external library and not included in the provided core components |

## Summary

Sequence Repositories offers one counter-allocation contract with deployment-specific persistence behavior. Non-isolated deployments use a shared MongoDB counter keyed by sequence name, while tenant-isolated deployments use the tenant-aware MongoDB template to keep identical sequence names independent across tenants. Both paths use an atomic, upsert-capable `findAndModify` operation and return the newly allocated value.
