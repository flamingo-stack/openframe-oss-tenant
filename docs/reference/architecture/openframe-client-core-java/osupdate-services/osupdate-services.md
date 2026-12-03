# Osupdate Services

## Purpose

The Osupdate Services module is the operating-system update domain service layer used by the OpenFrame client. It turns device reports into durable tenant-scoped records, preserves report state across partial or out-of-order observations, classifies updates, and publishes an append-only history event for downstream consumers.

The module is implemented in the `com.openframe.oss:openframe-client-core` library at version `7.0.11`, which this repository consumes. The source files documented here are maintained in the [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/tree/7a569d782b661df3a80986fb78063b66ec1c244b).

## Responsibilities

Osupdate Services coordinates five related concerns:

- **Update catalog management**: stores one tenant and platform scoped description of each reported update and keeps classification current.
- **Pending update reconciliation**: treats each device report as the complete current pending-update list, while preserving the original discovery time for updates that remain pending.
- **Device operating-system state**: accepts only reports that are not older than the state already stored and tracks how long a reboot has been pending.
- **Installation history**: deduplicates reported installation history by entry key, applies retention, and publishes known outcomes to the event-log stream.
- **Device update projections**: combines state, pending updates, and successful or failed history into the device-facing status of each update.

## Architecture Overview

The services receive reports from the client RMM reporting flow and persist separate projections for catalog updates, device state, pending updates, installation history, and device update status. Metrics are emitted throughout reconciliation, and known history entries are converted into a Debezium-shaped event for the event-log publisher.

```mermaid
flowchart LR
    Report["Device OS report"] --> Catalog["OsUpdateService"]
    Report --> State["DeviceOsStateService"]
    Report --> Pending["DeviceOsPendingUpdateService"]
    Report --> History["DeviceOsUpdateHistoryService"]
    Report --> Projection["OsUpdateDeviceService"]
    Catalog --> Classifier["OsUpdateClassifier"]
    Catalog --> Refresher["StoredOsUpdateRefresher"]
    History --> HistoryLog["DeviceOsUpdateHistoryLogService"]
    State --> StateStore[("OS state repository")]
    Pending --> PendingStore[("Pending update repository")]
    History --> HistoryStore[("History repository")]
    Catalog --> UpdateStore[("OS update repository")]
    Projection --> DeviceStore[("Device update repository")]
    HistoryLog --> Events["Event logs publisher"]
    Catalog --> Metrics["OS report metrics"]
    State --> Metrics
    Pending --> Metrics
    History --> Metrics
```

## Component Responsibilities

### OsUpdateService

[OsUpdateService source](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/rmm/osupdate/OsUpdateService.java) manages the tenant-level catalog of updates.

For a non-empty report, it queries existing updates by tenant, platform, and identifier. New updates are classified and saved individually. Saving one update at a time prevents a duplicate-key race for one identifier from preventing other updates in the same report from being stored. Existing records are refreshed only when later reports provide missing category IDs or an update type. Classification is recalculated on every refresh, allowing rule changes to repair previously stored classifications.

The service uses `OsUpdateClassifier` for classification and `StoredOsUpdateRefresher` for non-destructive enrichment. It records save and reclassification metrics and treats a concurrent duplicate as a benign race.

### OsUpdateClassifier

[OsUpdateClassifier source](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/rmm/osupdate/OsUpdateClassifier.java) maps update metadata to an `OsUpdateClassification`.

The classifier applies ordered rules:

1. Non-Windows updates become `OTHER`.
2. Windows driver updates become `DRIVER`.
3. The Windows upgrade category becomes `OS_VERSION`.
4. Browse-only updates become `PREVIEW`.
5. The security category becomes `SECURITY`.
6. Critical, rollup, update, or service-pack categories become `QUALITY`.
7. Unmatched updates become `OTHER`.

Category IDs are normalized to lowercase before comparison, and null category lists or entries are safely ignored. The first matching rule wins, so an update carrying multiple categories is classified according to this precedence.

### StoredOsUpdateRefresher

[StoredOsUpdateRefresher source](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/rmm/osupdate/StoredOsUpdateRefresher.java) enriches an existing catalog record without replacing useful data with empty values.

It fills category IDs only when the stored record lacks them and the report supplies them. It fills the update type only when the stored type is absent. It then reclassifies the stored update using the current classifier and reports whether either metadata or classification changed.

### DeviceOsPendingUpdateService

[DeviceOsPendingUpdateService source](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/rmm/osupdate/DeviceOsPendingUpdateService.java) reconciles the complete pending-update list for one machine.

The algorithm is:

1. Select the latest install history entry per identifier.
2. Load the currently stored pending updates.
3. Delete stored entries absent from the new report.
4. Continue matching stored entries by identifier, preserving their database ID and `discoveredAt` timestamp.
5. Derive `lastInstallFailedAt` from the latest install result, retaining a stored failure when the report contains shorter history.
6. Save only new or changed entries.
7. Record added, changed, and removed counts.

A failed or aborted install establishes a failure timestamp. A later install result clears it unless the later result is itself failed. When failure and another result have the same timestamp, the non-failure result wins the latest-entry comparison.

## Device State and Projection

### DeviceOsStateService

[DeviceOsStateService source](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/rmm/osupdate/DeviceOsStateService.java) maintains the latest operating-system state for a machine.

Reports are ordered by `receivedAt`. An older report is rejected, while an equal-or-newer report replaces the stored document using its existing database ID and version. Optimistic versioning ensures that a concurrent replacement causes delivery to retry rather than overwrite a newer state.

When reboot is pending, `rebootPendingSince` is preserved across reports. It is initialized from the first pending report and cleared as soon as a report says that reboot is no longer pending. First-report and interval metrics distinguish initial state creation from later updates.

### OsUpdateDeviceService

[OsUpdateDeviceService source](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/rmm/osupdate/OsUpdateDeviceService.java) builds the per-device update projection.

It combines:

- Stored device update projections.
- The current device OS state.
- Pending updates, unless the device is marked not manageable.
- Successful history within retention.
- The latest install history, used to recover failure error codes.

An update remains represented when it is pending or has a retained successful installation. Its status is derived as follows:

| Condition | Status |
| --- | --- |
| No pending record | `INSTALLED` |
| Pending and a previous install failure exists | `FAILED` |
| Pending and reboot is required | `RESTART_PENDING` |
| Pending without failure or reboot requirement | `NOT_INSTALLED` |

The projection preserves a stored installation timestamp when a later report omits the relevant history. This protects against reports that contain a shorter history than an earlier report. Conversely, a later successful uninstall can remove the stored installation timestamp.

```mermaid
flowchart TD
    State["Device OS state"] --> Combine["Combine by update identifier"]
    Pending["Pending updates"] --> Combine
    History["Retained update history"] --> Combine
    Stored["Stored device projections"] --> Combine
    Combine --> Presence{"Pending or installed?"}
    Presence -->|"no"| Remove["Remove projection"]
    Presence -->|"yes"| Failure{"Pending install failed?"}
    Failure -->|"yes"| Failed["FAILED"]
    Failure -->|"no"| Reboot{"Reboot required?"}
    Reboot -->|"yes"| Restart["RESTART_PENDING"]
    Reboot -->|"no"| NotInstalled["NOT_INSTALLED"]
    Combine --> Installed["Installed timestamp"]
    Installed --> Result["Save changed projection"]
    Failed --> Result
    Restart --> Result
    NotInstalled --> Result
```

## Installation History

### DeviceOsUpdateHistoryService

[DeviceOsUpdateHistoryService source](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/rmm/osupdate/DeviceOsUpdateHistoryService.java) stores missing history entries within the domain retention period.

It filters entries by `installedAt`, records how many reports fell outside retention, queries existing entries by tenant, machine, and entry key, and saves only missing entries. Repeated device reports are therefore idempotent. Entries older than retention are deliberately not reintroduced when the client repeats its historical report.

### DeviceOsUpdateHistoryLogService

[DeviceOsUpdateHistoryLogService source](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/rmm/osupdate/DeviceOsUpdateHistoryLogService.java) preserves known installation outcomes in the event-log stream after stored history can expire.

Only entries with both an operation and result are published. The service maps the entry to an `OsUpdateHistoryEvent`, wraps it in a create-style Debezium payload, adds the OS update history message type header, publishes it using the machine ID, and records a publication metric. Unknown operation or result values are skipped because the service cannot safely infer success or failure.

```mermaid
sequenceDiagram
    participant Device as "Device report"
    participant History as "History service"
    participant Store as "History repository"
    participant Log as "History log service"
    participant Events as "Event logs publisher"

    Device->>History: Report history entries
    History->>History: Filter by retention
    History->>Store: Find existing entry keys
    Store-->>History: Stored keys
    History->>Store: Save missing entries
    History-->>Log: Newly saved entries
    Log->>Log: Keep known operation and result
    Log->>Events: Publish OS update history event
```

## Reconciliation Invariants

The implementation relies on several invariants that are important when changing the module:

- **Tenant and machine scope**: repository lookups always use the reporting tenant and machine identifiers.
- **Identifier identity**: pending updates and device projections are reconciled by update identifier, while history entries are deduplicated by entry key.
- **Monotonic state**: OS state is never replaced by an older `receivedAt` value.
- **Stable discovery time**: an update that remains pending keeps its original `discoveredAt` value.
- **Partial-history tolerance**: missing older history in a later report does not erase a stored failure or installation state.
- **Retention boundary**: history outside the configured retention window is not stored again.
- **Non-destructive enrichment**: empty or missing later metadata does not erase populated catalog fields.
- **Concurrency tolerance**: duplicate catalog writes and optimistic state-version conflicts are handled as expected concurrent-report conditions.

## Metrics and Observability

All persistence-oriented services receive `DeviceOsReportMetrics`. The module records, among other events:

- First OS state reports and report intervals.
- Pending updates added, changed, and removed.
- History entries outside retention and newly saved entries.
- History log events published.
- New catalog updates and reclassified updates.

These metrics provide visibility into report freshness, reconciliation churn, retention behavior, and event-log delivery without changing the persisted domain model.

## Integration Context

In the consuming OpenFrame client service, Osupdate Services sits beside the broader RMM services and is fed by the client report/listener flow. Its repository abstractions persist Mongo-style device and update documents, while the event-log publisher forwards durable history events to the platform messaging path.

The module does not expose HTTP endpoints itself. API-facing access to the resulting device update data is provided by higher-level application services and controllers outside this module. For deployment and service wiring, refer to the consuming application configuration rather than assuming an endpoint owned by Osupdate Services.

## Source Components

All eight documented components come from the OpenFrame OSS Library artifact `com.openframe.oss:openframe-client-core` version `7.0.11`:

- [DeviceOsPendingUpdateService](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/rmm/osupdate/DeviceOsPendingUpdateService.java)
- [DeviceOsStateService](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/rmm/osupdate/DeviceOsStateService.java)
- [DeviceOsUpdateHistoryLogService](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/rmm/osupdate/DeviceOsUpdateHistoryLogService.java)
- [DeviceOsUpdateHistoryService](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/rmm/osupdate/DeviceOsUpdateHistoryService.java)
- [OsUpdateClassifier](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/rmm/osupdate/OsUpdateClassifier.java)
- [OsUpdateDeviceService](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/rmm/osupdate/OsUpdateDeviceService.java)
- [OsUpdateService](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/rmm/osupdate/OsUpdateService.java)
- [StoredOsUpdateRefresher](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/rmm/osupdate/StoredOsUpdateRefresher.java)
