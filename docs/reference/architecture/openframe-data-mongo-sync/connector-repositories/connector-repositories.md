# Connector Repositories

## Overview

The Connector Repositories module provides MongoDB persistence interfaces for connector health, synchronization progress, and lifecycle recovery data. It is supplied by the OpenFrame OSS Library through the `com.openframe.oss:openframe-data-mongo-sync` artifact, pinned by OpenFrame OSS Tenant at version `7.0.11`.

The module contains four Spring Data MongoDB repositories. Each repository is an interface annotated with `@Repository` and extends `MongoRepository`, so standard CRUD operations are available in addition to the connector-specific query methods documented below.

The repository interfaces operate on connector documents from the companion `openframe-data-mongo-common` artifact. They do not implement business workflows themselves; application services call them to find unresolved alerts, inspect backfill state, persist checkpoints, and retain or clean up connector recreation events.

## Architecture Overview

```mermaid
flowchart LR
    Services["Connector Services"] --> Repositories["Connector Repositories"]
    Repositories --> Mongo["MongoDB"]
    Repositories --> AlertDoc["Connector Alert Documents"]
    Repositories --> BackfillDoc["Connector Backfill Documents"]
    Repositories --> CheckpointDoc["Connector Checkpoint Documents"]
    Repositories --> RecreationDoc["Connector Recreation Event Documents"]
    AlertDoc --> Mongo
    BackfillDoc --> Mongo
    CheckpointDoc --> Mongo
    RecreationDoc --> Mongo
```

The module is part of the synchronous MongoDB data-access layer. Its document types and status or error enums are defined outside this module, while query derivation and persistence integration are provided by Spring Data MongoDB.

## Repository Responsibilities

| Repository | Document | Primary responsibility |
| --- | --- | --- |
| `ConnectorAlertRepository` | `ConnectorAlert` | Detect and retrieve unresolved connector alerts, optionally filtered by connector name and error type. |
| `ConnectorBackfillRepository` | `ConnectorBackfill` | Track backfill records by status and locate recent records for a base connector name. |
| `ConnectorCheckpointRepository` | `ConnectorCheckpoint` | Persist and retrieve connector checkpoints using standard MongoDB repository operations. |
| `ConnectorRecreationEventRepository` | `ConnectorRecreationEvent` | Count recent recreation events and remove events older than a retention cutoff. |

## Data Flow

```mermaid
flowchart TD
    Start["Connector Operation"] --> AlertCheck["Check unresolved alerts"]
    AlertCheck --> BackfillCheck["Read backfill status"]
    BackfillCheck --> Checkpoint["Read or write checkpoint"]
    Checkpoint --> Recreation["Record or count recreation event"]
    Recreation --> Cleanup["Delete expired recreation events"]
    Cleanup --> End["Persistence state available"]
```

The sequence is conceptual rather than a mandated call order. A consuming service may use only the repository relevant to its operation.

## Connector Alert Repository

Source: [ConnectorAlertRepository.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/connector/ConnectorAlertRepository.java)

`ConnectorAlertRepository` extends `MongoRepository<ConnectorAlert, String>`. In addition to standard CRUD methods, it exposes queries for unresolved alerts:

- `findByConnectorNameAndErrorTypeInAndResolvedFalse(String connectorName, Collection<ConnectorAlertType> errorTypes)` returns unresolved alerts for one connector whose error type belongs to the supplied collection.
- `existsByConnectorNameAndErrorTypeInAndResolvedFalse(String connectorName, Collection<ConnectorAlertType> errorTypes)` provides an efficient existence check for any matching unresolved alert.
- `existsByConnectorNameAndErrorTypeAndResolvedFalse(String connectorName, ConnectorAlertType errorType)` checks one connector and one error type.
- `findByResolvedFalse()` returns every unresolved connector alert.

The `ResolvedFalse` suffix makes the unresolved-state constraint part of each derived MongoDB query. The repository therefore supports both targeted checks, such as deciding whether a connector remains unhealthy, and broad scans, such as processing all outstanding alerts.

## Connector Backfill Repository

Source: [ConnectorBackfillRepository.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/connector/ConnectorBackfillRepository.java)

`ConnectorBackfillRepository` extends `MongoRepository<ConnectorBackfill, String>` and uses `ConnectorBackfillStatus` to model backfill state:

- `findByStatus(ConnectorBackfillStatus status)` returns all backfills in one status.
- `findByBaseNameAndStatusInAndCreatedAtAfter(String baseName, Collection<ConnectorBackfillStatus> statuses, Instant createdAfter)` finds backfills for a base connector name when their status is in a supplied set and their creation time is newer than the cutoff.

The second query combines identity, lifecycle state, and recency. This supports coordination logic that needs to distinguish active or recoverable recent work from older backfill records.

## Connector Checkpoint Repository

Source: [ConnectorCheckpointRepository.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/connector/ConnectorCheckpointRepository.java)

`ConnectorCheckpointRepository` extends `MongoRepository<ConnectorCheckpoint, String>` without adding derived query methods. Its responsibility is to provide the standard persistence contract for checkpoint documents:

- create or save a checkpoint through inherited repository operations;
- retrieve a checkpoint by its MongoDB identifier through inherited operations;
- update or delete a checkpoint through inherited operations;
- list checkpoints when a consuming service needs a broader view.

Because no custom finder is declared, checkpoint lookup semantics are determined by the document identifier and the standard `MongoRepository` contract.

## Connector Recreation Event Repository

Source: [ConnectorRecreationEventRepository.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/connector/ConnectorRecreationEventRepository.java)

`ConnectorRecreationEventRepository` extends `MongoRepository<ConnectorRecreationEvent, String>` and adds lifecycle and retention operations:

- `countByBaseNameAndCreatedAtAfter(String baseName, Instant cutoff)` counts recreation events for a base connector created after a cutoff.
- `deleteByCreatedAtBefore(Instant cutoff)` removes recreation events older than the cutoff and returns the number of deleted records.

Together, these methods support rate or recurrence checks for connector recreation and bounded event retention.

## Query Semantics

Spring Data derives the MongoDB queries from method names. The important predicates in this module are:

| Derived fragment | Meaning |
| --- | --- |
| `ConnectorName` | Match the connector name field. |
| `BaseName` | Match the base connector name field. |
| `ErrorTypeIn` | Match any error type in a collection. |
| `StatusIn` | Match any backfill status in a collection. |
| `ResolvedFalse` | Restrict results to unresolved alerts. |
| `CreatedAtAfter` | Restrict results to timestamps after the supplied `Instant`. |
| `CreatedAtBefore` | Restrict deletion to timestamps before the supplied `Instant`. |

The method parameters use `Instant` for time boundaries, which keeps cutoff comparisons explicit and timezone-independent at the API boundary.

## Integration Boundaries

```mermaid
flowchart LR
    Common["openframe-data-mongo-common"] --> Documents["Connector Documents and Enums"]
    Documents --> Repositories["Connector Repositories"]
    Spring["Spring Data MongoDB"] --> Repositories
    Repositories --> Persistence["MongoDB Persistence"]
    Persistence --> Tenant["OpenFrame OSS Tenant Services"]
```

- **Document model:** `ConnectorAlert`, `ConnectorBackfill`, `ConnectorCheckpoint`, and `ConnectorRecreationEvent`, plus their status or error enums, come from the OpenFrame OSS Library's shared MongoDB model layer.
- **Persistence framework:** Spring Data MongoDB supplies repository implementation, CRUD behavior, and derived-query translation at runtime.
- **Application services:** Tenant services consume these interfaces through dependency injection. The repository layer does not prescribe how alerts are resolved, backfills are scheduled, checkpoints are interpreted, or recreation events are acted upon.

## Operational Considerations

- Use the alert existence methods when only a yes-or-no result is needed, rather than loading complete alert documents.
- Pass a deliberately chosen status collection and time cutoff to the recent backfill query; those parameters define the recovery or deduplication window.
- Treat checkpoint persistence as the durable boundary for connector progress. The repository itself does not define checkpoint conflict handling beyond inherited MongoDB repository behavior.
- Apply a retention policy to recreation events by calling `deleteByCreatedAtBefore` with an explicit cutoff.
- Ensure MongoDB indexes and document mappings are configured by the surrounding OpenFrame data layer. Index declarations are not present in the four repository interfaces.

## Source and Version Context

All four interfaces are implemented in the OpenFrame OSS Library and consumed here through the pinned `com.openframe.oss:openframe-data-mongo-sync:7.0.11` dependency. The source links above point to the exact upstream revision represented by the supplied component definitions.
