# Pending Update Reconciliation

## Overview

The Pending Update Reconciliation module maintains the persisted list of operating-system updates that a device currently reports as pending. It is implemented by `DeviceOsPendingUpdateService` in the OpenFrame Client Core library and is used by the tenant's OpenFrame client service.

The service treats each device report as a complete snapshot rather than as an incremental change list:

- Updates absent from the new report are removed from persistence.
- Updates already known by identifier retain their database identity and original discovery timestamp.
- New or materially changed updates are written back.
- The latest reported install result is used to retain or clear the pending update's last-failure timestamp.
- Write counts are emitted through device OS reporting metrics.

The implementation source is in the [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/rmm/osupdate/DeviceOsPendingUpdateService.java). The tenant consumes the corresponding client-core artifact at version `7.0.11`.

## Module Role

Pending Update Reconciliation sits inside the client-side RMM operating-system update flow. A device supplies its current pending updates and install history. The service reconciles that snapshot with the device's stored records, preserving continuity for updates that remain pending while removing stale records.

```mermaid
flowchart LR
    DeviceReport["Device OS Update Report"] --> Reconciler["DeviceOsPendingUpdateService"]
    InstallHistory["Reported Install History"] --> Reconciler
    Reconciler --> PendingRepository["DeviceOsPendingUpdateRepository"]
    Reconciler --> ReportMetrics["DeviceOsReportMetrics"]
    PendingRepository --> PendingState["Persisted Pending Update State"]
```

## Responsibilities And Boundaries

### Responsibilities

`DeviceOsPendingUpdateService` has two public responsibilities:

1. `replacePendingUpdates` reconciles a complete device report with the stored state.
2. `listPendingUpdates` returns the currently stored pending updates for a device.

The reconciliation logic is deliberately scoped to pending-update state. It does not discover updates, classify catalog entries, execute installations, or retain historical records. Those concerns belong to neighboring operating-system update services in the broader client-core module.

### Boundaries

The service depends on two collaborators:

- `DeviceOsPendingUpdateRepository` reads, deletes, and saves pending-update documents.
- `DeviceOsReportMetrics` records the number of additions, changes, and removals produced by reconciliation.

The service receives a `Machine`, a list of reported pending updates, and a list of reported update-history entries. It does not fetch those inputs itself.

## Core Components

| Component | Role |
| --- | --- |
| `DeviceOsPendingUpdateService` | Spring service that computes and applies the reconciliation result. |
| `DeviceOsPendingUpdateRepository` | Stores and retrieves pending updates by tenant and machine. |
| `DeviceOsReportMetrics` | Records reconciliation write counts. |
| `DeviceOsPendingUpdate` | Represents one persisted pending update, keyed by its identifier. |
| `DeviceOsUpdateHistoryEntry` | Supplies the most recent install result and timestamp for an update. |
| `OsUpdateInstallResult` | Classifies install outcomes, including `FAILED` and `ABORTED`. |
| `OsUpdateOperation` | Limits history entries considered by this service to `INSTALL` operations. |
| `Machine` | Provides the tenant and machine identifiers used for repository access. |

## Architecture And Data Ownership

The repository query scopes state to both tenant and machine. Within that scope, the update identifier is the reconciliation key. The service owns the transition rules, while the repository owns durable storage.

```mermaid
flowchart TD
    Machine["Machine: tenantId and machineId"] --> Scope["Repository Scope"]
    Report["Reported Pending Updates"] --> IdentifierMap["Identifier-Based Reconciliation"]
    Stored["Stored Pending Updates"] --> IdentifierMap
    History["Reported Install History"] --> Latest["Latest INSTALL Entry Per Identifier"]
    Latest --> IdentifierMap
    Scope --> Stored
    IdentifierMap --> Deletes["Updates No Longer Reported"]
    IdentifierMap --> Writes["New Or Changed Updates"]
    IdentifierMap --> Result["Current Pending Updates"]
    Deletes --> Repository["Pending Update Repository"]
    Writes --> Repository
    Repository --> Metrics["OS Report Metrics"]
```

## Reconciliation Algorithm

### 1. Select The Latest Install History

The service first filters history entries to `OsUpdateOperation.INSTALL`. It groups the remaining entries by update identifier and keeps the maximum entry according to a comparator:

1. Later `installedAt` values win.
2. If timestamps are equal, a non-failed result wins over a failed result.

Failed outcomes are exactly `FAILED` and `ABORTED`. Other results are treated as successful for the purpose of clearing `lastInstallFailedAt` when that result is newer than the stored failure.

This tie-breaker prevents a failure and another result recorded at the same instant from leaving the failure as the selected latest outcome.

### 2. Load Stored State

The service loads all pending updates for the machine with the repository query ordered by:

1. `discoveredAt` descending.
2. `identifier` ascending.

The tenant identifier and machine identifier come from the supplied `Machine` object.

### 3. Find Updates No Longer Reported

The service builds a set of identifiers from the incoming report. Every stored update whose identifier is absent from that set is classified as no longer reported and scheduled for deletion.

This makes the device report authoritative: an empty report removes all previously stored pending updates for that device.

### 4. Continue Existing Updates And Add New Ones

For every reported update, the service looks up the stored update with the same identifier and applies the following rules:

- For a new identifier, the reported object remains new and keeps its reported fields.
- For an existing identifier, the stored database identifier is copied onto the reported object.
- For an existing identifier, the stored `discoveredAt` timestamp is copied onto the reported object.
- For both new and existing identifiers, `lastInstallFailedAt` is recalculated from the latest install history and any stored failure timestamp.

The use of the stored ID and discovery timestamp preserves the identity and age of an update across repeated device reports.

### 5. Detect New Or Changed Records

The reconciled list is compared with the stored list by identifier. A record is written when it does not equal the stored record for that identifier. Unchanged records are not included in `saveAll`.

The service counts changed records as the size of this write set minus the number of records whose ID is `null`. Consequently:

- A record with a `null` ID is counted as added.
- A record with an existing ID is counted as changed.
- Deletions are counted separately from additions and changes.

### 6. Apply Writes And Return Current State

The service deletes stale records, saves new or changed records, records metrics, and returns the complete reconciled list. The return value represents the device's current pending updates as calculated from the report, not merely the subset that was written.

```mermaid
flowchart TD
    Start["Complete Device Report"] --> History["Build Latest INSTALL Map"]
    History --> Load["Load Stored Device Updates"]
    Load --> Remove["Find Missing Identifiers"]
    Load --> Continue["Continue Or Create Reported Updates"]
    Continue --> Failure["Reconcile Last Install Failure"]
    Failure --> Diff["Compare By Identifier"]
    Remove --> Apply["Delete Stale Records"]
    Diff --> Apply
    Apply --> Save["Save New Or Changed Records"]
    Save --> Measure["Record Added, Changed, And Removed Counts"]
    Measure --> Return["Return Current Pending Updates"]
```

## Failure Timestamp Semantics

`lastInstallFailedAt` is managed conservatively because a device may report a shorter history than it reported previously.

The decision process is:

1. If there is no newer install entry, preserve the stored failure timestamp.
2. If a newer install entry is failed, set the timestamp to that entry's `installedAt`.
3. If a newer install entry is not failed, clear the failure timestamp.
4. If no stored failure exists, any latest install entry is considered later and determines the initial value.

The comparison uses `isBefore`, so an install entry at exactly the stored failure timestamp is considered sufficiently recent. This allows a same-time non-failed result to clear the failure, consistent with the latest-history tie-breaker.

```mermaid
flowchart TD
    Input["Latest INSTALL Entry"] --> Exists{"Entry Is Present?"}
    Exists -->|"No"| Preserve["Preserve Stored Failure Timestamp"]
    Exists -->|"Yes"| Later{"Entry Is At Or After Stored Failure?"}
    Later -->|"No"| Preserve
    Later -->|"Yes"| Failed{"Result Is FAILED Or ABORTED?"}
    Failed -->|"Yes"| SetFailure["Set Timestamp To installedAt"]
    Failed -->|"No"| ClearFailure["Clear Failure Timestamp"]
```

## Component Interaction

The service performs repository and metric interactions in a fixed sequence. It does not call the repository once per reported update; instead, it loads the device's current state, computes collection-level differences, then performs bulk delete and save operations.

```mermaid
sequenceDiagram
    participant Caller
    participant Service as DeviceOsPendingUpdateService
    participant Repository as PendingUpdateRepository
    participant Metrics as DeviceOsReportMetrics

    Caller->>Service: replacePendingUpdates(machine, pending, history)
    Service->>Service: Select latest INSTALL entry per identifier
    Service->>Repository: Find stored updates by tenant and machine
    Repository-->>Service: Ordered stored updates
    Service->>Service: Compute removals, continuations, and changes
    Service->>Repository: Delete updates no longer reported
    Service->>Repository: Save new or changed updates
    Service->>Metrics: Record added, changed, and removed counts
    Service-->>Caller: Return reconciled pending updates
```

## Public Operations

### Replace Pending Updates

`replacePendingUpdates` accepts:

- A `Machine` containing tenant and machine identity.
- The device's complete reported pending-update list.
- The device's reported update-history list.

It returns the reconciled pending-update list. The method mutates the reported pending-update objects while applying stored IDs, discovery timestamps, and failure timestamps, then persists only the required differences.

### List Pending Updates

`listPendingUpdates` performs the same tenant-and-machine repository lookup and returns the stored records in repository order. It does not reconcile, modify, delete, save, or emit write metrics.

## State Transition Examples

| Situation | Result |
| --- | --- |
| Stored update is missing from the report | The stored record is deleted. |
| Reported identifier is new | The reported record is added with its existing reported discovery data. |
| Reported identifier already exists | The stored ID and `discoveredAt` are retained; other reported fields can change. |
| Latest install result is `FAILED` or `ABORTED` | `lastInstallFailedAt` becomes the latest install timestamp. |
| Latest install result is successful and newer than a stored failure | `lastInstallFailedAt` is cleared. |
| History is shorter and contains no later install | The stored failure timestamp is preserved. |
| Report contains no pending updates | All previously stored pending updates for the device are removed. |
| Reported update equals its stored counterpart | It is returned but not included in the save set. |

## Invariants And Edge Cases

### Identifier-Based Identity

The update identifier is assumed to be unique within a device's pending-update collection. The service uses `Collectors.toMap` without a merge function when constructing pending-update maps, so duplicate identifiers in stored or reported pending updates are not a supported input shape.

### Complete-Report Contract

Because absence means removal, callers must provide the complete device list. Passing only newly discovered updates would incorrectly delete still-pending updates omitted from that partial list.

### Short History Preservation

The service intentionally does not clear a stored failure merely because the current history omits it. A missing history entry is not evidence of a successful installation.

### Same-Time Results

For equal installation timestamps, non-failed results are preferred when selecting the latest history entry. This is a deliberate resolution rule for a failure and another result observed at the same moment.

### Ordering

The repository controls the returned stored ordering: newest discovery timestamps first, then identifiers ascending. The reconciliation list follows the order of the reported list because it is produced by mapping that list. Consumers should therefore treat ordering as input- and repository-dependent rather than as a separate sorting guarantee of the service.

### Empty Collections

An empty history list produces no latest-install map. An empty pending-update report produces an empty reconciliation list and causes all previously stored records for the device to be classified as stale.

## Persistence And Metrics Behavior

The service uses bulk repository operations:

1. `deleteAll` receives only records no longer present in the report.
2. `saveAll` receives only new or changed records.
3. `recordPendingUpdatesWritten` receives the counts for added, changed, and removed records.

Unchanged records are deliberately excluded from both deletion and saving. This reduces unnecessary persistence work while preserving the complete current list in the method result.

## Operational Considerations

- A failed or aborted installation does not remove the update from the pending list; it records the failure timestamp while the update remains reported as pending.
- A successful later installation result clears the failure timestamp, but the update remains pending if it is still present in the current device report.
- Removal depends on the next complete report. If a device stops reporting entirely, this service alone has no timeout-based cleanup behavior.
- The implementation is a Spring `Service` with constructor injection generated by Lombok's `RequiredArgsConstructor`.
- The tenant's runtime behavior comes from the OpenFrame OSS Library client-core implementation rather than from a tenant-local reimplementation.

## Summary

Pending Update Reconciliation provides snapshot-based, identifier-aware persistence for device operating-system updates. Its central guarantees are stable identity for continuously pending updates, deletion of updates no longer reported, conservative preservation of failure evidence, deterministic latest-install selection, and observable bulk-write metrics. Together, these rules keep the stored pending-update view aligned with the device while retaining the history needed to explain failed installation attempts.
