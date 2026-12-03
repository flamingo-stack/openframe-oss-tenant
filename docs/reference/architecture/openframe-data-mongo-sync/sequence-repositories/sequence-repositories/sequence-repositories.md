# Sequence Repositories

## Implementation Scope

The Sequence Repositories sub-module contains the two Spring repository implementations that provide the `SequenceRepository` contract for MongoDB-backed counters. Both implementations expose `getNextValue(sequenceName)` and use an atomic `findAndModify` operation with an increment and upsert.

The source is supplied by the OpenFrame OSS Library artifact `com.openframe.oss:openframe-data-mongo-sync` at version `7.0.11`.

## Default Sequence Repository

`DefaultSequenceRepository` is a Spring `@Repository` enabled when `openframe.tenant-isolation.enabled` is `false` or absent. It receives a standard Spring Data `MongoTemplate` through constructor injection.

For each call, it creates a query matching `TenantSequence.name`, increments `TenantSequence.value` by one, and configures `FindAndModifyOptions` to return the updated document and upsert when no document exists. The counter is therefore keyed only by sequence name, which is appropriate for single-tenant or OSS pods without tenant isolation.

Source: [DefaultSequenceRepository.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/sequence/DefaultSequenceRepository.java)

## Tenant-Aware Sequence Repository

`SequenceRepositoryImpl` is a Spring `@Repository` enabled only when `openframe.tenant-isolation.enabled` is `true`. It receives `TenantAwareMongoTemplate` and performs the same logical counter operation as the default implementation.

The tenant-aware template injects the active tenant into the query because `TenantSequence` implements the tenant-scoped document contract. A tenant-stamping callback adds tenant metadata when an upsert creates a new counter document. No composite sequence key is required in the repository code: tenant scope is supplied by the persistence infrastructure.

Source: [SequenceRepositoryImpl.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/sequence/SequenceRepositoryImpl.java)

## Bean Selection

```mermaid
flowchart TD
    Property["openframe.tenant-isolation.enabled"] --> Decision{{"Tenant isolation enabled?"}}
    Decision -->|"false or missing"| Default["DefaultSequenceRepository"]
    Decision -->|"true"| Scoped["SequenceRepositoryImpl"]
    Default --> Standard["MongoTemplate"]
    Scoped --> Aware["TenantAwareMongoTemplate"]
```

The conditional annotations make the implementations alternatives rather than concurrent beans for the same deployment mode. Callers can depend on the shared repository abstraction without selecting a concrete implementation themselves.

## Shared Counter Algorithm

```mermaid
sequenceDiagram
    participant Caller as "Repository caller"
    participant Impl as "Active implementation"
    participant Mongo as "MongoDB template"
    participant Document as "TenantSequence"

    Caller->>Impl: getNextValue(sequenceName)
    Impl->>Mongo: Query name and increment value
    Mongo->>Document: findAndModify with upsert
    Document-->>Mongo: Updated counter document
    Mongo-->>Impl: Return new value
    Impl-->>Caller: Integer sequence value
```

The `returnNew(true)` option returns the value after incrementing. The `upsert(true)` option creates the initial counter atomically. This avoids a separate read and write, reducing the risk of duplicate values under concurrent calls.

## Logging and Failure Behavior

Both implementations log the sequence name and resulting value at debug level after MongoDB returns the updated `TenantSequence`. They do not define a fallback value. MongoDB or template failures therefore remain visible to the caller through the repository operation.

## Responsibilities and Boundaries

- The repositories allocate numeric values; they do not define sequence names or business workflows.
- `TenantSequence` owns the persisted counter representation.
- Spring Data MongoDB owns query execution and atomic update behavior.
- `TenantAwareMongoTemplate` owns tenant query scoping and tenant stamping in isolated deployments.
- The shared `SequenceRepository` contract hides the persistence-mode choice from consumers.

## Change Considerations

Changes should preserve the single-operation increment-and-upsert behavior, post-increment return semantics, and mutually exclusive property conditions. Changes involving tenant stamping or the tenant-aware template should be validated separately from non-tenant behavior because the two implementations use different persistence boundaries.
