# Sequence Repositories

## Purpose

The Sequence Repositories module provides MongoDB-backed, monotonic counters for named sequences. It is supplied by the `com.openframe.oss:openframe-data-mongo-sync` artifact from OpenFrame OSS Library, pinned by this repository at version `7.0.11`.

The module exposes one repository contract through two Spring repository implementations. Spring activates exactly one implementation according to `openframe.tenant-isolation.enabled`:

- `DefaultSequenceRepository` is active when tenant isolation is disabled or the property is absent. It stores one counter per sequence name.
- `SequenceRepositoryImpl` is active when tenant isolation is enabled. It delegates tenant scoping and tenant stamping to `TenantAwareMongoTemplate`.

Both implementations use an atomic MongoDB `findAndModify` operation with increment and upsert semantics, then return the newly stored counter value.

## Module Location and Source

The implementation is assembled into this service from the OpenFrame OSS Library dependency:

- [DefaultSequenceRepository](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/sequence/DefaultSequenceRepository.java)
- [SequenceRepositoryImpl](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/sequence/SequenceRepositoryImpl.java)


Detailed implementation documentation is available in [Sequence Repositories Details](sequence-repositories/sequence-repositories.md).

## Architecture Overview

```mermaid
flowchart TD
    Caller["Application caller"] --> Contract["SequenceRepository contract"]
    Contract --> Selection{{"Tenant isolation enabled?"}}
    Selection -->|"false or missing"| Default["DefaultSequenceRepository"]
    Selection -->|"true"| Tenant["SequenceRepositoryImpl"]
    Default --> Mongo["MongoTemplate"]
    Tenant --> TenantMongo["TenantAwareMongoTemplate"]
    Mongo --> Counter["TenantSequence counter document"]
    TenantMongo --> Counter
    Counter --> Value["Incremented sequence value"]
```

The conditional repository beans share the same public operation, `getNextValue(sequenceName)`, but differ in the MongoDB template used to execute it. This keeps counter allocation consistent for callers while changing the persistence scope for tenant deployments.

## Runtime Behavior

### Non-Tenant Deployments

When `openframe.tenant-isolation.enabled` is `false`, or when the property is not configured, Spring registers `DefaultSequenceRepository`. The query matches the counter document by `name` only. The implementation increments `value`, creates the document when necessary, and returns the updated value.

This mode is intended for single-tenant or OSS pods. A sequence name therefore identifies one counter within the deployment's MongoDB data set.

### Tenant Deployments

When `openframe.tenant-isolation.enabled` is `true`, Spring registers `SequenceRepositoryImpl`. It submits the same logical query through `TenantAwareMongoTemplate`. That template automatically adds tenant scope because `TenantSequence` implements the tenant-scoped document contract, and its tenant-stamping callback supplies tenant metadata when an upsert creates a document.

A sequence name is therefore resolved within the active tenant context rather than across all tenants.

## Counter Allocation Flow

```mermaid
sequenceDiagram
    participant Caller as "Application caller"
    participant Repo as "Selected repository"
    participant Mongo as "MongoDB template"
    participant Store as "TenantSequence document"

    Caller->>Repo: getNextValue(sequenceName)
    Repo->>Mongo: findAndModify name, increment value, upsert
    Mongo->>Store: Match or create counter document
    Store-->>Mongo: Return updated document
    Mongo-->>Repo: TenantSequence with new value
    Repo-->>Caller: Return integer value
```

The `returnNew(true)` option ensures that the returned value is the post-increment value. The `upsert(true)` option allows the first request for a sequence name to create its counter document without a separate initialization step.

## Configuration and Selection

The implementations are mutually exclusive through Spring Boot conditional properties:

| Property state | Active implementation | Scope |
| --- | --- | --- |
| `openframe.tenant-isolation.enabled=false` | `DefaultSequenceRepository` | Sequence name only |
| Property absent | `DefaultSequenceRepository` | Sequence name only |
| `openframe.tenant-isolation.enabled=true` | `SequenceRepositoryImpl` | Active tenant plus sequence name |

The module itself does not define a separate HTTP endpoint. It is a persistence capability consumed by services that need stable numeric sequence values.

## Data and Concurrency Semantics

Each operation builds a query for the requested sequence name and applies an atomic increment to the `value` field. MongoDB performs the match, increment, and optional insert as one `findAndModify` operation. This avoids a read-then-write race between concurrent callers.

The repository logs the sequence name and resulting value at debug level after the operation completes. The implementations expect MongoDB to return a `TenantSequence`; a failure to obtain that result propagates through the repository call rather than being converted into a fallback value.

## Integration Boundary

Sequence Repositories depends on the following library-provided abstractions:

- `SequenceRepository`, the shared repository contract implemented by both beans.
- `TenantSequence`, the MongoDB document representing a named counter and its current value.
- `TenantAwareMongoTemplate`, the tenant-aware persistence adapter used only in tenant-isolated deployments.
- Spring Data MongoDB query, update, and find-and-modify APIs.

The service consumes this functionality through the pinned OpenFrame OSS Library artifact. No downstream consumer is recorded in the available repository graph; that graph has partial coverage, so this absence is not proof that no external consumer exists.

## Operational Considerations

- Keep the tenant-isolation property aligned with the deployment's data model. Switching modes changes the scope used to resolve sequence counters.
- Use stable sequence names. The name is the logical key used to locate each counter.
- Ensure MongoDB connectivity and write permissions are available before invoking the repository.
- Treat returned values as allocated counter values. Callers should not assume that values can be reused after a failed operation or abandoned workflow.
- Verify the tenant context before allocating a value in tenant-isolated mode.
- Keep debug logging considerations in mind because successful calls log the sequence name and resulting value.

## Extension Guidelines

When changing this module, preserve the `SequenceRepository` contract and the complementary conditional-property behavior. Counter allocation should remain a single MongoDB `findAndModify` operation with post-increment return semantics and upsert support. Changes to `TenantSequence`, tenant stamping, or MongoDB template behavior should be tested in both non-tenant and tenant-isolated modes.

## Summary

Sequence Repositories provides a stable counter API over two persistence strategies. `DefaultSequenceRepository` maintains deployment-wide counters for non-isolated pods, while `SequenceRepositoryImpl` maintains independent counters within the active tenant context. Both use MongoDB atomic increment-and-upsert behavior, allowing callers to allocate numeric sequence values without coupling themselves to storage-scope details.
