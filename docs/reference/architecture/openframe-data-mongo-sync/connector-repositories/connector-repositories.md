# Connector Repositories

## Overview

The Connector Repositories module provides MongoDB persistence interfaces for connector operational state in OpenFrame. It is part of the `openframe-data-mongo-sync` artifact from the [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib), which this repository consumes at version `7.0.11`.

The module contains four Spring Data MongoDB repositories. Together, they store and query connector alerts, backfill jobs, processing checkpoints, and connector recreation events. The repositories are interfaces rather than handwritten data-access classes: Spring Data derives the query implementations from method names and supplies the standard CRUD operations inherited from `MongoRepository`.

## Module Scope

The module is located in the upstream package `com.openframe.data.repository.connector` and is assembled into the tenant service through the `com.openframe.oss:openframe-data-mongo-sync` dependency.

| Repository | Document Type | Primary Responsibility |
| --- | --- | --- |
| `ConnectorAlertRepository` | `ConnectorAlert` | Find unresolved connector errors and test whether matching alerts exist |
| `ConnectorBackfillRepository` | `ConnectorBackfill` | Find backfill work by status, connector base name, and creation time |
| `ConnectorCheckpointRepository` | `ConnectorCheckpoint` | Persist and retrieve connector processing checkpoints |
| `ConnectorRecreationEventRepository` | `ConnectorRecreationEvent` | Count recent recreation events and remove events older than a cutoff |

All four interfaces are annotated with `@Repository`, making them eligible for Spring component scanning and dependency injection.

## Architecture Overview

The module is a persistence boundary between connector services and MongoDB. Connector-facing application services depend on repository interfaces, while Spring Data MongoDB provides runtime implementations and maps the repository methods to queries over the corresponding connector documents.

```mermaid
flowchart LR
    Services["Connector Services"] --> Repositories["Connector Repository Interfaces"]
    Repositories --> SpringData["Spring Data MongoDB"]
    SpringData --> MongoDB[("MongoDB")]
    Repositories --> Alert["ConnectorAlert"]
    Repositories --> Backfill["ConnectorBackfill"]
    Repositories --> Checkpoint["ConnectorCheckpoint"]
    Repositories --> Recreation["ConnectorRecreationEvent"]
```

The repository interfaces are supplied by the upstream library, while the tenant deployment provides the MongoDB runtime configuration through the broader OpenFrame service configuration. This module does not define controllers, message handlers, scheduling, document schemas, or connection configuration.

## Repository Responsibilities

### Connector Alert Repository

Source: [ConnectorAlertRepository.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/connector/ConnectorAlertRepository.java)

`ConnectorAlertRepository` extends `MongoRepository<ConnectorAlert, String>`. In addition to standard CRUD operations, it provides focused queries for unresolved alerts:

- `findByConnectorNameAndErrorTypeInAndResolvedFalse` returns unresolved alerts for one connector whose error type belongs to a supplied collection.
- `existsByConnectorNameAndErrorTypeInAndResolvedFalse` checks whether at least one unresolved alert exists for a connector and a collection of error types.
- `existsByConnectorNameAndErrorTypeAndResolvedFalse` performs the same existence check for one error type.
- `findByResolvedFalse` returns every unresolved connector alert.

The `resolvedFalse` predicates make the unresolved state part of every specialized lookup. This supports alert deduplication, unresolved-error checks, and operational views without requiring callers to load all alerts and filter them in application code.

```mermaid
flowchart TD
    AlertService["Connector Alert Consumer"] --> AlertRepo["ConnectorAlertRepository"]
    AlertRepo --> AlertDocument["ConnectorAlert documents"]
```

### Connector Backfill Repository

Source: [ConnectorBackfillRepository.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/connector/ConnectorBackfillRepository.java)

`ConnectorBackfillRepository` extends `MongoRepository<ConnectorBackfill, String>` and exposes status- and time-oriented queries:

- `findByStatus` returns all backfill records in one `ConnectorBackfillStatus` state.
- `findByBaseNameAndStatusInAndCreatedAtAfter` narrows records to a connector base name, a collection of statuses, and a lower creation-time boundary.

The second query is useful for locating recent backfill activity for a connector while excluding records outside the requested status set. Its `createdAtAfter` predicate expresses a time window relative to the supplied `Instant`.

```mermaid
flowchart TD
    BackfillService["Backfill Consumer"] --> BackfillRepo["ConnectorBackfillRepository"]
    BackfillRepo --> BackfillStatus["Status Filter"]
    BackfillRepo --> BackfillWindow["Base Name and Creation Time Filter"]
    BackfillStatus --> BackfillDocument["ConnectorBackfill documents"]
    BackfillWindow --> BackfillDocument
```

### Connector Checkpoint Repository

Source: [ConnectorCheckpointRepository.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/connector/ConnectorCheckpointRepository.java)

`ConnectorCheckpointRepository` extends `MongoRepository<ConnectorCheckpoint, String>` without declaring additional finder methods. It therefore provides the standard Spring Data operations for checkpoint documents, including save, lookup by identifier, existence checks, deletion, and collection retrieval.

The intentionally minimal interface keeps checkpoint access centered on the document identifier and the generic repository contract. Checkpoint-specific selection or update behavior, if required, belongs to callers or to the document and service layers rather than to additional methods in this interface.

### Connector Recreation Event Repository

Source: [ConnectorRecreationEventRepository.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/connector/ConnectorRecreationEventRepository.java)

`ConnectorRecreationEventRepository` extends `MongoRepository<ConnectorRecreationEvent, String>` and adds two time-based maintenance operations:

- `countByBaseNameAndCreatedAtAfter` counts recreation events for a connector base name created after a supplied cutoff.
- `deleteByCreatedAtBefore` deletes events created before a supplied cutoff and returns the number of deleted records.

These methods support rate or recurrence checks for connector recreation and retention cleanup of old event records.

```mermaid
flowchart TD
    RecreationService["Connector Recreation Consumer"] --> RecreationRepo["ConnectorRecreationEventRepository"]
    RecreationRepo --> RecentEvents["Count Recent Events"]
    RecreationRepo --> OldEvents["Delete Expired Events"]
    RecentEvents --> RecreationDocument["ConnectorRecreationEvent documents"]
    OldEvents --> RecreationDocument
```

## Query Semantics

Spring Data derives each specialized query from the repository method name. The main predicates are:

| Method Fragment | Meaning |
| --- | --- |
| `ConnectorName` | Match a connector by its name |
| `BaseName` | Match a connector family or base name |
| `ErrorType` | Match one alert error type |
| `ErrorTypeIn` | Match any error type in a supplied collection |
| `Status` | Match one backfill status |
| `StatusIn` | Match any status in a supplied collection |
| `ResolvedFalse` | Restrict alert results to unresolved records |
| `CreatedAtAfter` | Keep records newer than the supplied instant |
| `CreatedAtBefore` | Keep records older than the supplied instant |
| `countBy` | Return a matching-record count rather than documents |
| `existsBy` | Return whether at least one matching record exists |
| `deleteBy` | Delete matching records and return the deletion result |

The `In` predicates accept collections, allowing callers to express a set of acceptable error types or statuses without issuing separate repository calls. The `After` and `Before` predicates use `Instant`, keeping time comparisons explicit and timezone-independent at the repository boundary.

## Runtime Interaction Flow

A typical connector workflow combines the repositories for operational decisions and persistence:

```mermaid
sequenceDiagram
    participant Connector as "Connector Service"
    participant Alert as "Alert Repository"
    participant Backfill as "Backfill Repository"
    participant Checkpoint as "Checkpoint Repository"
    participant Event as "Recreation Event Repository"
    participant Mongo as "MongoDB"

    Connector->>Alert: Check unresolved connector errors
    Alert->>Mongo: Query ConnectorAlert documents
    Mongo-->>Alert: Matching alerts or existence result
    Connector->>Backfill: Find eligible backfill records
    Backfill->>Mongo: Query status and creation time
    Mongo-->>Backfill: Matching backfill documents
    Connector->>Checkpoint: Read or save processing checkpoint
    Checkpoint->>Mongo: Execute standard repository operation
    Mongo-->>Checkpoint: Checkpoint result
    Connector->>Event: Count recent or delete old events
    Event->>Mongo: Execute time-based operation
    Mongo-->>Event: Count or deletion result
```

The sequence is illustrative of the repository responsibilities represented by the available interfaces. It does not imply that one concrete service must call all four repositories in a single transaction.

## Persistence and Consistency Considerations

- **Document ownership:** Each repository is typed to one connector document class, which keeps persistence operations separated by document purpose.
- **Identifier contract:** All four repositories use `String` as the MongoDB identifier type through `MongoRepository<Document, String>`.
- **State-aware reads:** Alert and backfill queries expose domain state through `resolved` and `status` predicates instead of leaving those filters to callers.
- **Time-aware retention:** Recreation-event queries use `Instant` for recent-event counting and historical cleanup.
- **Bulk maintenance:** `deleteByCreatedAtBefore` performs a repository-level deletion and returns the number of affected records, enabling maintenance code to report cleanup results.
- **Framework-managed implementation:** No manual MongoDB template or query implementation is present in these interfaces. Runtime behavior depends on Spring Data MongoDB repository discovery and query derivation.

## Boundaries and Dependencies

The module depends on the following upstream types and framework capabilities:

- Connector documents: `ConnectorAlert`, `ConnectorBackfill`, `ConnectorCheckpoint`, and `ConnectorRecreationEvent`.
- Connector enums: `ConnectorAlertType` and `ConnectorBackfillStatus`.
- Spring Data MongoDB: `MongoRepository` and repository query derivation.
- Spring Framework component scanning: `@Repository`.

The source files are maintained in the [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib), not in this repository. In the tenant service, the module is consumed through `com.openframe.oss:openframe-data-mongo-sync` at version `7.0.11`.

## Extension Guidance

When adding a repository method, preserve the existing conventions:

1. Start with the document property names used by the connector document.
2. Use Spring Data method-name derivation for straightforward equality, collection, existence, count, and time predicates.
3. Keep status and lifecycle filters in the repository method when they are essential to correctness.
4. Use `Instant` for persisted time comparisons.
5. Prefer a focused finder or existence query over loading a broad result set solely to filter it in application code.
6. Add a custom repository implementation only when the required query cannot be expressed safely and clearly through the standard repository contract.

## Source Index

- [ConnectorAlertRepository.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/connector/ConnectorAlertRepository.java)
- [ConnectorBackfillRepository.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/connector/ConnectorBackfillRepository.java)
- [ConnectorCheckpointRepository.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/connector/ConnectorCheckpointRepository.java)
- [ConnectorRecreationEventRepository.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/connector/ConnectorRecreationEventRepository.java)
