# Sequence Repositories

## Overview

The Sequence Repositories module provides atomic, MongoDB-backed counters for OpenFrame. Its `getNextValue` operation increments a named sequence and returns the newly assigned integer. The module supports two deployment modes:

- **Non-isolated deployments:** `DefaultSequenceRepository` stores one counter per sequence name.
- **Tenant-isolated deployments:** `SequenceRepositoryImpl` uses tenant-aware MongoDB access so the same sequence name can have an independent counter for each tenant.

Both implementations belong to the `com.openframe.data.repository.sequence` package and implement the shared `SequenceRepository` contract supplied by the OpenFrame OSS Library's `openframe-data-mongo-sync` artifact.

The source files are maintained in the upstream library repository:

- [`DefaultSequenceRepository.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/sequence/DefaultSequenceRepository.java)
- [`SequenceRepositoryImpl.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/sequence/SequenceRepositoryImpl.java)

## Purpose and Scope

Sequence counters are useful when OpenFrame needs a monotonically increasing value for a logical sequence, such as a generated identifier or an ordered domain value. The repository hides the MongoDB query and atomic update details behind one method:

```java
int getNextValue(String sequenceName)
```

The module is deliberately small. It does not define sequence business rules, expose an HTTP endpoint, or select the active implementation at runtime. Spring Boot conditional configuration selects one repository bean based on `openframe.tenant-isolation.enabled`.

## Architecture Overview

```mermaid
flowchart TD
    Caller["OpenFrame Service"] --> Contract["SequenceRepository Contract"]
    Contract --> Decision{{"Tenant Isolation Enabled?"}}
    Decision -->|"false or missing"| Default["DefaultSequenceRepository"]
    Decision -->|"true"| Tenant["SequenceRepositoryImpl"]
    Default --> MongoTemplate["MongoTemplate"]
    Tenant --> TenantTemplate["TenantAwareMongoTemplate"]
    MongoTemplate --> Counter["TenantSequence Counter Document"]
    TenantTemplate --> Counter
    Counter --> Value["Atomic Incremented Value"]
```

The two implementations share the same persistence operation but differ in the MongoDB template used:

| Deployment mode | Implementation | Template | Counter scope |
| --- | --- | --- | --- |
| Non-isolated, single-tenant, or OSS pod | `DefaultSequenceRepository` | `MongoTemplate` | Sequence name only |
| Tenant-isolated pod | `SequenceRepositoryImpl` | `TenantAwareMongoTemplate` | Tenant and sequence name |

## Common Counter Operation

Both repositories implement the same four-step operation:

1. Build a query matching the requested sequence name.
2. Build an update that increments the `value` field by one.
3. Execute MongoDB `findAndModify` with `returnNew` and `upsert` enabled.
4. Log and return the value from the resulting `TenantSequence` document.

```mermaid
sequenceDiagram
    participant Caller as "Repository Caller"
    participant Repo as "Active Sequence Repository"
    participant Mongo as "MongoDB Template"
    participant Store as "TenantSequence Document"

    Caller->>Repo: getNextValue(sequenceName)
    Repo->>Repo: Build name query and increment update
    Repo->>Mongo: findAndModify with returnNew and upsert
    Mongo->>Store: Match or create counter and increment value
    Store-->>Mongo: Updated TenantSequence
    Mongo-->>Repo: Updated counter document
    Repo-->>Caller: New integer value
```

### Atomicity and Initialization

`findAndModify` combines lookup and update into one database operation. The `upsert` option creates the counter document when the sequence does not yet exist, while `returnNew` makes the repository return the post-increment value rather than the previous value. Consequently, the first successful call for a new sequence returns the initialized counter value produced by the increment operation.

The operation is keyed by the `name` field in the query. The persisted document type is `TenantSequence`, which supplies the `value` read by both implementations.

## Non-Isolated Repository

`DefaultSequenceRepository` is active when `openframe.tenant-isolation.enabled` is explicitly `false` or when the property is absent. It receives a standard Spring Data `MongoTemplate` through constructor injection.

Its query contains only the sequence name. Therefore, all callers in the deployment share one counter document for a given name. This is appropriate for a single-tenant or OSS deployment where tenant partitioning is not required.

```java
Query query = new Query(Criteria.where("name").is(sequenceName));
Update update = new Update().inc("value", 1);
FindAndModifyOptions options = FindAndModifyOptions.options()
        .returnNew(true)
        .upsert(true);
```

The implementation logs the resulting value at debug level using the sequence name and the newly assigned value.

## Tenant-Isolated Repository

`SequenceRepositoryImpl` is active only when `openframe.tenant-isolation.enabled` is `true`. It receives `TenantAwareMongoTemplate` rather than the standard template.

The repository still queries by sequence name, but the tenant-aware template augments the operation with tenant context. Because `TenantSequence` implements the tenant-scoped persistence contract, the template can inject tenant criteria into the query and stamp the tenant identifier when an upsert creates a document. No composite sequence key is assembled in the repository itself.

```java
Query query = new Query(Criteria.where("name").is(sequenceName));
Update update = new Update().inc("value", 1);
FindAndModifyOptions options = FindAndModifyOptions.options()
        .returnNew(true)
        .upsert(true);
```

This preserves the same repository API while ensuring that identical sequence names in different tenants advance independently.

## Configuration and Bean Selection

Spring selects the active implementation using `@ConditionalOnProperty`:

| Property value | Active bean | Result |
| --- | --- | --- |
| `false` | `DefaultSequenceRepository` | Global counter per sequence name |
| Missing | `DefaultSequenceRepository` | Global counter per sequence name because `matchIfMissing` is enabled |
| `true` | `SequenceRepositoryImpl` | Tenant-scoped counter per sequence name |

Only one implementation should be active for a given application context. The property must therefore be configured consistently with the deployment's tenant model. Changing the setting changes the scope in which counters are resolved and should be treated as a persistence and migration decision, not merely a bean wiring change.

## Component Responsibilities

### DefaultSequenceRepository

- Implements the common `SequenceRepository` contract.
- Applies when tenant isolation is disabled or not configured.
- Uses `MongoTemplate` for direct MongoDB access.
- Matches counters by sequence name only.
- Atomically increments and returns the counter value.

### SequenceRepositoryImpl

- Implements the common `SequenceRepository` contract.
- Applies only when tenant isolation is enabled.
- Uses `TenantAwareMongoTemplate` for tenant-aware access.
- Delegates tenant filtering and tenant stamping to the tenant-aware data layer.
- Atomically increments and returns the counter value.

### TenantSequence

`TenantSequence` is the persistence model consumed by both repository implementations. The repositories rely on its `name` and `value` fields and, in tenant-isolated mode, its tenant-scoped behavior. The model and tenant-aware infrastructure are provided by the upstream OpenFrame OSS Library data layer.

## Data Flow

```mermaid
flowchart LR
    Request["Sequence Request"] --> Name["Sequence Name"]
    Name --> Query["Mongo Query by name"]
    Query --> Scope{{"Persistence Scope"}}
    Scope -->|"Global"| Global["MongoTemplate query"]
    Scope -->|"Tenant"| Scoped["TenantAwareMongoTemplate query"]
    Global --> Modify["findAndModify increment value"]
    Scoped --> Modify
    Modify --> Upsert{{"Counter Exists?"}}
    Upsert -->|"yes"| Existing["Increment Existing Document"]
    Upsert -->|"no"| Created["Upsert Counter Document"]
    Existing --> Result["Return New Value"]
    Created --> Result
```

## Operational Considerations

### Monotonicity

For a given persistence scope and sequence name, each successful operation advances the stored value by one. The repository does not provide a reset operation, decrement operation, or allocation of ranges.

### Scope Changes

A deployment must not switch between global and tenant-scoped behavior without understanding the existing counter data. The same sequence name can resolve to different documents before and after the change. Coordinate such changes with the data migration and tenant-isolation strategy.

### Concurrency

The use of MongoDB `findAndModify` makes the read-and-increment operation a single database operation, which is the key concurrency guarantee of this module. Callers should use the returned value rather than attempting to calculate a value locally.

### Logging

Both implementations emit a debug message containing the sequence name and resulting value. The log does not change persistence behavior and is intended for troubleshooting counter allocation.

## Dependencies

The module is supplied at runtime through the OpenFrame OSS Library dependency:

- **Artifact:** `com.openframe.oss:openframe-data-mongo-sync`
- **Pinned library version consumed by this repository:** `7.0.11`
- **Upstream source repository:** [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib)

The implementation directly uses Spring Data MongoDB types including `MongoTemplate`, `TenantAwareMongoTemplate`, `Query`, `Criteria`, `Update`, and `FindAndModifyOptions`. Lombok supplies constructor generation and logging annotations.

## Extension and Maintenance Guidance

Changes to this module should preserve the `SequenceRepository` contract so callers remain independent of deployment mode. When modifying persistence behavior:

1. Check both implementations for equivalent semantics.
2. Preserve atomic increment, `returnNew`, and `upsert` behavior unless a migration explicitly requires otherwise.
3. Verify tenant scoping through `TenantAwareMongoTemplate` rather than duplicating tenant criteria in the repository.
4. Confirm the `openframe.tenant-isolation.enabled` behavior for missing, `false`, and `true` values.
5. Test first-use initialization, repeated increments, concurrent calls, and identical sequence names across tenants.

## Summary

Sequence Repositories offers one stable counter API across two persistence scopes. `DefaultSequenceRepository` provides a deployment-wide counter for non-isolated installations, while `SequenceRepositoryImpl` delegates tenant filtering and tenant stamping to the tenant-aware MongoDB layer. Spring property-based conditions select the correct implementation, and MongoDB's atomic `findAndModify` operation provides safe initialization and increment semantics.
