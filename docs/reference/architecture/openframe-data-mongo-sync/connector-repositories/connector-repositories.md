# Connector Repositories

The Connector Repositories module provides the MongoDB persistence boundary for connector operational state in OpenFrame. It is supplied at runtime by the `com.openframe.oss:openframe-data-mongo-sync` library from OpenFrame OSS Library, pinned by this repository to version `7.0.11`.

The module contains four Spring Data MongoDB repository interfaces. Together, they persist connector alerts, backfill jobs, processing checkpoints, and connector recreation events. The interfaces rely on Spring Data's repository method-name query derivation, so the method names describe the filters translated into MongoDB operations.

## Module Scope

Connector Repositories is a persistence-only module. It does not define connector documents, business services, schedulers, controllers, message handlers, or database connection configuration. Those concerns are supplied by adjacent OpenFrame data and service modules. This module exposes typed repository contracts for those consumers.

The repository interfaces are registered as Spring components through the `@Repository` annotation and all extend `MongoRepository` with a string document identifier. This provides standard CRUD operations in addition to the connector-specific query methods documented below.

## Architecture Overview

```mermaid
flowchart LR
    Consumers["Connector Services"] --> Repositories["Connector Repositories"]
    Repositories --> SpringData["Spring Data MongoDB"]
    SpringData --> MongoDB["MongoDB"]
    Repositories --> Alerts["Connector Alert Document"]
    Repositories --> Backfills["Connector Backfill Document"]
    Repositories --> Checkpoints["Connector Checkpoint Document"]
    Repositories --> Recreation["Connector Recreation Event Document"]
```

At runtime, a connector-facing service injects one or more repository interfaces. Spring Data creates the implementations, maps each repository to its document type, and executes derived queries against MongoDB. The module therefore separates persistence access from connector orchestration and error-recovery logic.

## Repository Interfaces

### Connector Alert Repository

`ConnectorAlertRepository` persists `ConnectorAlert` documents with string identifiers. It supports unresolved-alert lookup at both connector and error-type granularity:

- `findByConnectorNameAndErrorTypeInAndResolvedFalse` returns all unresolved alerts for a connector whose error type is in a supplied collection.
- `existsByConnectorNameAndErrorTypeInAndResolvedFalse` checks whether any matching unresolved alert exists for a connector and a collection of error types.
- `existsByConnectorNameAndErrorTypeAndResolvedFalse` checks for one unresolved error type.
- `findByResolvedFalse` returns every unresolved connector alert.

These methods support alert deduplication, health checks, and unresolved-error processing without requiring callers to construct MongoDB queries manually. The `errorTypes` arguments use the connector domain's `ConnectorAlertType` values.

Source: [ConnectorAlertRepository](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/connector/ConnectorAlertRepository.java)

### Connector Backfill Repository

`ConnectorBackfillRepository` persists `ConnectorBackfill` documents and queries backfill work by lifecycle state and recency:

- `findByStatus` returns backfills in one `ConnectorBackfillStatus` state.
- `findByBaseNameAndStatusInAndCreatedAtAfter` returns recent backfills for a connector base name whose status belongs to a supplied collection.

The second method combines connector identity, multiple allowable states, and an `Instant` cutoff. This supports detection of active or recently created backfill work while avoiding unbounded historical scans.

Source: [ConnectorBackfillRepository](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/connector/ConnectorBackfillRepository.java)

### Connector Checkpoint Repository

`ConnectorCheckpointRepository` persists `ConnectorCheckpoint` documents and inherits the complete standard `MongoRepository` contract. It declares no additional derived queries.

Consumers use the inherited operations to create, retrieve, update, and delete checkpoint records. Checkpoints provide the persistence anchor for connector progress, while the orchestration code determines when a checkpoint should be read or advanced.

Source: [ConnectorCheckpointRepository](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/connector/ConnectorCheckpointRepository.java)

### Connector Recreation Event Repository

`ConnectorRecreationEventRepository` persists `ConnectorRecreationEvent` documents and provides aggregate and retention operations:

- `countByBaseNameAndCreatedAtAfter` counts recreation events for a connector base name after a supplied cutoff.
- `deleteByCreatedAtBefore` deletes events older than a supplied cutoff and returns the number of deleted records.

These methods support rate or frequency checks for connector recreation and bounded retention of historical recreation events. Both operations use `Instant` values, keeping time-bound behavior explicit at the repository boundary.

Source: [ConnectorRecreationEventRepository](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/connector/ConnectorRecreationEventRepository.java)

## Data Flow

```mermaid
sequenceDiagram
    participant Service as "Connector Service"
    participant Repo as "Repository Proxy"
    participant Mongo as "MongoDB"

    Service->>Repo: Request connector state
    Repo->>Mongo: Execute derived query
    Mongo-->>Repo: Return documents or aggregate result
    Repo-->>Service: Return typed result
    Service->>Repo: Save or delete connector state
    Repo->>Mongo: Execute persistence operation
    Mongo-->>Repo: Confirm operation
    Repo-->>Service: Return saved entity or count
```

The repository proxy is generated by Spring Data. The application supplies domain values such as connector names, alert types, backfill statuses, and time cutoffs; the proxy translates the method signature into a MongoDB query or write operation.

## Query Semantics

The method names encode the following predicates:

| Repository | Method pattern | Persistence behavior |
| --- | --- | --- |
| Connector Alert Repository | `...AndErrorTypeInAndResolvedFalse` | Match one connector, a set of error types, and unresolved alerts |
| Connector Alert Repository | `...AndErrorTypeAndResolvedFalse` | Match one connector, one error type, and unresolved alerts |
| Connector Alert Repository | `findByResolvedFalse` | Return all unresolved alerts |
| Connector Backfill Repository | `findByStatus` | Match one backfill status |
| Connector Backfill Repository | `...AndStatusInAndCreatedAtAfter` | Match a base name, allowed statuses, and a creation-time cutoff |
| Connector Recreation Event Repository | `countByBaseNameAndCreatedAtAfter` | Count recent events for one base name |
| Connector Recreation Event Repository | `deleteByCreatedAtBefore` | Delete events older than a retention cutoff |

The `In` suffix expects a collection and expresses set membership. The `False` suffix is a boolean equality predicate. `After` and `Before` define strict temporal comparisons against the supplied `Instant`.

## Operational Considerations

- **Unresolved alert scope:** `findByResolvedFalse` is intentionally global to the repository. Callers that process alerts should apply suitable batching or scheduling controls when the unresolved set can grow large.
- **Backfill recency:** The backfill query requires an explicit cutoff, allowing callers to define their own operational window and avoid treating old work as active.
- **Checkpoint lifecycle:** Because checkpoints have no custom query methods, checkpoint key conventions and update sequencing belong to their consuming services.
- **Event retention:** `deleteByCreatedAtBefore` is the module's explicit cleanup operation for recreation events. Retention scheduling and cutoff policy are outside the repository interface.
- **Domain types:** Repository methods accept `ConnectorAlertType` and `ConnectorBackfillStatus` rather than arbitrary strings, preserving compile-time alignment with the connector domain model.
- **MongoDB configuration:** Connection settings, converters, indexes, retry behavior, and tenant isolation are not declared here. They are provided by the surrounding MongoDB data infrastructure.

## Dependency And Ownership

Connector Repositories is implemented in OpenFrame OSS Library and consumed by OpenFrame OSS Tenant through the `com.openframe.oss:openframe-data-mongo-sync` Maven artifact. The tenant repository publishes and assembles its own service artifacts, but these four repository definitions come from the library dependency rather than from tenant-local source files.

The source definitions are versioned in the OpenFrame OSS Library repository:

- [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib)
- [ConnectorAlertRepository](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/connector/ConnectorAlertRepository.java)
- [ConnectorBackfillRepository](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/connector/ConnectorBackfillRepository.java)
- [ConnectorCheckpointRepository](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/connector/ConnectorCheckpointRepository.java)
- [ConnectorRecreationEventRepository](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/connector/ConnectorRecreationEventRepository.java)

## Summary

Connector Repositories is a narrow but important persistence boundary for connector reliability workflows. Alert queries expose unresolved health state, backfill queries expose recent work by lifecycle status, checkpoints provide generic progress persistence, and recreation-event queries support frequency checks and retention. Spring Data MongoDB supplies the implementations, while connector services remain responsible for orchestration, scheduling, domain decisions, and operational policy.
