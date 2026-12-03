# History Retention And Logging

The History Retention And Logging module records operating-system update history reported by an OpenFrame client and publishes durable log events for newly discovered installs. It separates two concerns:

- **Retained operational history** is stored in the device-history repository only for a bounded period.
- **Long-lived audit logging** publishes each newly stored install to the event-log pipeline, allowing the operational collection to expire without losing the event record.

The module is implemented by `DeviceOsUpdateHistoryService` and `DeviceOsUpdateHistoryLogService` in the `openframe-client-core` library. In this repository, that library runs as part of the `openframe-client` service. The library dependency is pinned to version `7.0.11` according to the repository ecosystem metadata.

## Module Scope

The module processes history entries that arrive as part of a device operating-system update report. It does not appear to fetch update catalogs, classify updates, or reconcile pending updates. Those responsibilities belong to neighboring operating-system update services represented elsewhere in the module tree.

Its responsibilities are:

1. Discard reported installs older than the configured retention interval.
2. Look up retained entries already stored for the tenant, machine, and entry keys.
3. Persist only entries that are not already present.
4. Publish a log event for every newly stored entry whose operation and result are known.
5. Record metrics for discarded history, saved entries, and published log events.

## Architecture Overview

```mermaid
flowchart LR
    Report["Device OS Update Report"] --> HistoryService["DeviceOsUpdateHistoryService"]
    HistoryService --> Retention["Retention Filter"]
    Retention --> ExistingLookup["Stored Entry Lookup"]
    ExistingLookup --> HistoryRepository["DeviceOsUpdateHistoryRepository"]
    HistoryRepository --> Save["Save Missing Entries"]
    Save --> LogService["DeviceOsUpdateHistoryLogService"]
    LogService --> OutcomeGate["Known Outcome Filter"]
    OutcomeGate --> EventMapper["OsUpdateHistoryEvent Mapper"]
    EventMapper --> Debezium["CommonDebeziumMessage"]
    Debezium --> Publisher["EventLogsPublisher"]
    HistoryService --> Metrics["DeviceOsReportMetrics"]
    LogService --> Metrics
```

`DeviceOsUpdateHistoryService` owns retention and deduplication. `DeviceOsUpdateHistoryLogService` owns conversion to the event-log contract and publication. The two services are intentionally decoupled: storage retention can remain short while the event-log stream preserves the complete known-outcome history.

## Core Components

### DeviceOsUpdateHistoryService

`DeviceOsUpdateHistoryService` is a Spring service with constructor-injected dependencies:

- `DeviceOsUpdateHistoryRepository`, which reads and writes device update-history entries.
- `DeviceOsReportMetrics`, which records retention and persistence metrics.

Its public operations are:

- `saveMissing(Machine machine, List<DeviceOsUpdateHistoryEntry> reportedHistoryEntries)`
- `findWithinRetention(List<DeviceOsUpdateHistoryEntry> reportedHistoryEntries)`

The service returns the entries saved for the first time. That return value is the handoff used by the surrounding report-processing flow to decide which entries should be logged.

### DeviceOsUpdateHistoryLogService

`DeviceOsUpdateHistoryLogService` is a Spring service with constructor-injected dependencies:

- `EventLogsPublisher`, which publishes the log message.
- `ObjectMapper`, which converts the event object to a JSON tree.
- `DeviceOsReportMetrics`, which records successful log publication.

Its public operation is `logNewEntries(List<DeviceOsUpdateHistoryEntry> newHistoryEntries)`. Each entry is first checked for a non-null operation and result. Entries with incomplete outcome information are skipped because publishing them would require guessing whether the update succeeded.

## Retention And Deduplication

### Retention Boundary

`findWithinRetention` computes the oldest retained instant at runtime:

```java
Instant oldestRetained = Instant.now().minus(DeviceOsUpdateHistoryEntry.RETENTION);
```

An entry is retained when its `installedAt` value is strictly after that boundary. Entries exactly at the boundary are excluded because the comparison uses `isAfter`, not an inclusive comparison.

The retention duration is owned by `DeviceOsUpdateHistoryEntry.RETENTION`. The service does not define or override that duration, so changing the policy requires changing the model or its configuration source rather than this service method.

### Why Filtering Happens Before Persistence

Client reports repeat the device's historical installs. If an old entry were accepted again after the database collection had expired it, the report could reintroduce data that the retention policy intentionally removed. Filtering the incoming report before the repository lookup prevents that behavior.

### Entry Identity

Deduplication is based on `DeviceOsUpdateHistoryEntry.entryKey`. For a given report, the service:

1. Extracts the entry keys from retained entries.
2. Queries the repository by tenant ID, machine ID, and those keys.
3. Converts the returned entries to a set of stored keys.
4. Keeps only retained entries whose keys are absent from that set.
5. Saves the missing entries in one repository call.

The tenant and machine scope comes from the supplied `Machine` object. This prevents an entry with a matching key in another tenant or machine scope from suppressing the current machine's history.

## Persistence Flow

```mermaid
flowchart TD
    Start["Reported History Entries"] --> Filter["Filter by Retention"]
    Filter --> Count["Record Outside-Retention Count"]
    Count --> Empty{"Any Retained Entries?"}
    Empty -->|"No"| EmptyResult["Return Empty List"]
    Empty -->|"Yes"| Keys["Extract Entry Keys"]
    Keys --> Lookup["Find by Tenant, Machine, and Keys"]
    Lookup --> Stored["Build Stored-Key Set"]
    Stored --> Missing["Select Missing Entries"]
    Missing --> Save["Save All Missing Entries"]
    Save --> SavedMetrics["Record Saved Entries"]
    SavedMetrics --> Result["Return Saved Entries"]
```

When no entries pass retention, the service returns an empty list immediately and does not query or write through the repository. When retained entries exist but all are already stored, the repository receives an empty list from the missing-entry selection and the returned result is empty.

## Logging Flow

The logging service receives only entries saved for the first time. It does not independently query storage or perform retention filtering.

```mermaid
sequenceDiagram
    participant Processor as Report Processor
    participant History as History Service
    participant Repository as History Repository
    participant Logger as History Log Service
    participant Publisher as Event Logs Publisher

    Processor->>History: saveMissing(machine, reported entries)
    History->>Repository: find scoped entries by entry keys
    Repository-->>History: stored entries
    History->>Repository: saveAll missing entries
    Repository-->>History: saved entries
    History-->>Processor: newly saved entries
    Processor->>Logger: logNewEntries(newly saved entries)
    Logger->>Logger: discard entries with unknown operation or result
    Logger->>Publisher: publish machine ID and Debezium event
    Publisher-->>Logger: publication accepted
```

The shown components establish the storage-to-logging boundary through the list returned by `saveMissing`. The caller that sequences these methods is outside the supplied component code; therefore, this document does not assume a specific controller, scheduler, or report processor implementation.

## Event Construction

For each entry with a known operation and result, `DeviceOsUpdateHistoryLogService` creates an `OsUpdateHistoryEvent` with the following fields:

| Event field | Source |
|---|---|
| `tenantId` | History entry tenant ID |
| `machineId` | History entry machine ID |
| `entryKey` | History entry key |
| `identifier` | History entry identifier |
| `title` | History entry title |
| `operation` | Operation enum name |
| `result` | Result enum name |
| `errorCode` | History entry error code |
| `installedAt` | Installation timestamp converted to epoch milliseconds |

The event is then wrapped in a `CommonDebeziumMessage`. Its payload contains:

- `after`: the JSON tree representation of `OsUpdateHistoryEvent`.
- `op`: the literal create operation code `c`.
- `ts_ms`: the current publication timestamp in epoch milliseconds.

The publication includes a Kafka header whose message type is `OS_UPDATE_HISTORY_EVENT`. The event is published with the history entry's machine ID as the publisher key or routing identifier supplied to `EventLogsPublisher`.

```mermaid
flowchart TD
    Entry["New History Entry"] --> Complete{"Operation and Result Known?"}
    Complete -->|"No"| Skip["Skip Event"]
    Complete -->|"Yes"| DomainEvent["Build OsUpdateHistoryEvent"]
    DomainEvent --> Json["Convert Event to JSON Tree"]
    Json --> Payload["Create Debezium Payload"]
    Payload --> Message["Set Create Operation and Timestamp"]
    Message --> Headers["Add OS_UPDATE_HISTORY_EVENT Header"]
    Headers --> Publish["Publish with Machine ID"]
```

## Retention And Audit Semantics

The module intentionally maintains two different lifetimes:

| Data path | Lifetime behavior | Purpose |
|---|---|---|
| Device update-history repository | Bounded by `DeviceOsUpdateHistoryEntry.RETENTION` | Supports current operational state and prevents unbounded storage |
| Event-log stream | Designed to keep every newly stored, known-outcome install | Preserves an audit-oriented record after operational history expires |

This distinction explains why the log service is called only for newly saved entries. Replaying every report into the log stream would duplicate events, while logging only entries accepted by the history service makes the event stream reflect first observation of each entry.

Unknown outcomes are excluded from the event stream. An entry must have both an operation and a result. An error code alone does not make an outcome known, and the service does not infer a result from any other field.

## Metrics

`DeviceOsReportMetrics` is used at three points:

1. **Outside-retention count**: records the difference between the reported entry count and the retained entry count.
2. **History saved**: records the entries returned by `saveAll`.
3. **History log published**: records each event after it is handed to `EventLogsPublisher`.

The supplied code does not show metric names, labels, timer behavior, or failure semantics. Consumers should therefore treat these metrics as observability hooks rather than infer a particular monitoring backend or dashboard contract.

## Dependencies And Integration Points

The module assembles functionality from the following library and application contracts:

- `DeviceOsUpdateHistoryEntry` supplies the retention duration, entry identity, timestamps, update metadata, operation, result, and optional error code.
- `DeviceOsUpdateHistoryRepository` provides scoped lookup and bulk persistence.
- `Machine` supplies tenant and machine scope for repository queries.
- `EventLogsPublisher` provides the outbound event-log boundary.
- `OsUpdateHistoryEvent` defines the event payload shape.
- `CommonDebeziumMessage` and `DebeziumMessage.Payload` provide the Debezium-style envelope.
- `KafkaHeader` and `MessageType` define the message header used to classify the event.
- `ObjectMapper` serializes the domain event into a JSON tree.
- `DeviceOsReportMetrics` records the module's operational counters.

The source components come from the upstream OpenFrame OSS Library rather than this tenant repository:

- [DeviceOsUpdateHistoryService source](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/rmm/osupdate/DeviceOsUpdateHistoryService.java)
- [DeviceOsUpdateHistoryLogService source](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/rmm/osupdate/DeviceOsUpdateHistoryLogService.java)

## Operational Invariants

The implementation preserves the following invariants:

- An entry older than the retention boundary is never written by `saveMissing`.
- A retained entry already found for the same tenant, machine, and entry key is not written again.
- A successful first-time save is the only input represented to the logging stage.
- An event is not published when either the operation or result is absent.
- Published events identify the message type as `OS_UPDATE_HISTORY_EVENT`.
- The event's installation time represents the original `installedAt` value, while the Debezium timestamp represents the time the log message is created.

## Failure And Retry Considerations

The supplied implementations do not catch exceptions or define retries. Repository and publisher failures therefore propagate according to the surrounding Spring service and report-processing flow. In particular, the shown code does not establish whether a failed publication is retried, whether a saved entry is marked for later delivery, or whether report processing is rolled back.

A deployment integrating this module should verify those behaviors in the caller and in the implementations of `DeviceOsUpdateHistoryRepository` and `EventLogsPublisher`. The separation between persistence and publication also means that a successful database write can exist before a corresponding log publication succeeds unless the surrounding application adds an outbox or retry mechanism.

## Summary

History Retention And Logging turns repeated client-reported operating-system update history into a bounded operational collection and a durable event stream. `DeviceOsUpdateHistoryService` applies the retention boundary and tenant-machine-key deduplication, while `DeviceOsUpdateHistoryLogService` emits a typed Debezium-style event for newly saved entries with known outcomes. Metrics at each stage make retention loss, persistence, and event publication observable without changing the two data lifecycles.
