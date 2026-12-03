# Osupdate Services

## Purpose

The Osupdate Services module is the operating-system update domain layer used by the OpenFrame client. It turns device reports into durable, tenant-scoped update data, preserves important state across incomplete or out-of-order reports, classifies updates for reporting, and publishes install history to the event-log stream.

The implementation is supplied by the pinned `com.openframe.oss:openframe-client-core` library, version `7.0.11`, from [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib). The source files documented here are consumed by the tenant's OpenFrame client service.

## Scope and Responsibilities

The module contains eight Spring-managed components:

- **Device Os State Service** stores the newest device operating-system state and maintains reboot-pending continuity.
- **Device Os Pending Update Service** reconciles the device's complete pending-update report with stored records and tracks the latest failed installation.
- **Device Os Update History Service** deduplicates installation history and applies the retention boundary.
- **Device Os Update History Log Service** emits durable, known-outcome history events to the event-log publisher.
- **Os Update Device Service** projects pending and installed information into per-device update records and status values.
- **Os Update Classifier** applies Windows category and update-type rules to produce a normalized classification.
- **Os Update Service** creates the tenant's update catalog and refreshes incomplete metadata from later reports.
- **Stored Os Update Refresher** fills missing catalog fields and reapplies current classification rules.

The module does not execute operating-system updates. It consumes already-collected device state, pending updates, and history, then prepares data for APIs, reporting, and downstream event processing.

## Architecture Overview

```mermaid
flowchart LR
    report["Device OS report"] --> state["Device Os State Service"]
    report --> pending["Device Os Pending Update Service"]
    report --> history["Device Os Update History Service"]
    report --> catalog["Os Update Service"]
    state --> projection["Os Update Device Service"]
    pending --> projection
    history --> projection
    catalog --> projection
    history --> log["Device Os Update History Log Service"]
    log --> events["Event Logs Publisher"]
    state --> metrics["Device OS Report Metrics"]
    pending --> metrics
    history --> metrics
    catalog --> metrics
```

## Report Processing Model

A device report is treated as a snapshot for pending updates and as a repeated, deduplicated view for history. The services deliberately use different persistence policies:

1. **State ordering** rejects a report whose `receivedAt` is older than the stored state.
2. **Pending updates** are replaced as a complete set. Missing identifiers are deleted, existing identifiers retain their original discovery time, and new or changed records are saved.
3. **History** is filtered by `DeviceOsUpdateHistoryEntry.RETENTION` and keyed by `entryKey`, so repeated reports do not create duplicates.
4. **Device projections** combine pending records with the latest retained successful outcome and preserve an installed record when a later report has a shorter history.
5. **Catalog updates** are tenant- and platform-scoped by identifier. A later report may fill missing category IDs or update type and can trigger reclassification.

```mermaid
sequenceDiagram
    participant Agent as "Client Agent"
    participant Services as "Osupdate Services"
    participant Stores as "OS Update Repositories"
    participant Events as "Event Logs Publisher"
    participant Metrics as "Device OS Report Metrics"

    Agent->>Services: Report state, pending updates, history, and catalog entries
    Services->>Stores: Reject stale state or save newest state
    Services->>Stores: Reconcile pending snapshot
    Services->>Stores: Save retained history missing by entry key
    Services->>Stores: Rebuild device update projections
    Services->>Stores: Save or refresh catalog metadata
    Services->>Events: Publish known history outcomes
    Services->>Metrics: Record writes, drops, and publications
```

## State and Reboot Continuity

[Device Os State Service](osupdate-services/device_os_state/device_os_state.md) uses the report's `receivedAt` timestamp as the ordering key. The first report is saved. A later or equal report replaces the stored document using its existing identifier and version; an older report is ignored so it cannot overwrite newer information.

When `rebootPending` is `YES`, `rebootPendingSince` is initialized from the report time and then retained across subsequent reports. When the device reports that a reboot is no longer pending, the timestamp is cleared. Repository versioning protects the replacement from concurrent writes; a failed optimistic save can cause the report to be delivered again rather than silently overwriting a newer state.

## Pending Updates and History

[Pending Update Reconciliation](osupdate-services/pending_update_reconciliation/pending_update_reconciliation.md) treats the pending list as the device's whole current list. A pending update that remains in the report keeps its stored `discoveredAt`; a new identifier receives the reported discovery time; an identifier absent from the report is removed. Failed and aborted installs are remembered through `lastInstallFailedAt`, including when a later report contains only a shortened history.

[History Retention and Logging](osupdate-services/history_retention_and_logging/history_retention_and_logging.md) separates storage from audit logging. History entries older than the retention window are discarded before persistence, while each newly stored retained entry can be published as an `OsUpdateHistoryEvent`. Entries without both an operation and a result are not emitted because their outcome is not known.

## Device-Level Update Projection

`OsUpdateDeviceService` creates the device-facing projection from three inputs:

- the current `DeviceOsState`, including platform and manageability;
- the reconciled pending-update list; and
- retained and reported installation history.

The projection includes only updates that are pending or have a known installed timestamp. A device marked `NOT_MANAGEABLE` contributes no pending portion. Status is derived as follows:

| Condition | Projected status |
| --- | --- |
| No pending record, but a successful installation is retained | `INSTALLED` |
| Pending record with a failed or aborted latest install | `FAILED` |
| Pending record requiring a reboot | `RESTART_PENDING` |
| Pending record without a failure or reboot requirement | `NOT_INSTALLED` |

An install and uninstall at the same instant resolve in favor of the install for the installed projection. If a later report omits the successful history entry, the previously stored installation remains until the relevant retention behavior removes it.

## Catalog Classification

[Catalog Classification and Refresh](osupdate-services/catalog_classification_and_refresh/catalog_classification_and_refresh.md) applies only the documented Windows category IDs when the platform is Windows. The first matching rule wins:

1. non-Windows updates are `OTHER`;
2. driver updates are `DRIVER`;
3. the Windows upgrade category is `OS_VERSION`;
4. browse-only updates are `PREVIEW`;
5. the security category is `SECURITY`;
6. critical, rollup, update, or service-pack categories are `QUALITY`;
7. all remaining updates are `OTHER`.

Category IDs are normalized case-insensitively. A stored catalog document is authoritative for existing non-empty metadata: later reports only fill missing category IDs and update type. Classification is nevertheless recalculated from the current stored values, allowing rule changes to be reflected on subsequent reports. Concurrent first writes are handled by ignoring a duplicate-key race after another report has stored the same identifier.

## Persistence and Consistency Invariants

- All device data is addressed by tenant ID and machine ID where the repository contract supports it.
- Update catalog lookup is scoped by tenant, platform, and identifier.
- Pending and projected update records are keyed by update identifier.
- History deduplication is keyed by `entryKey`.
- A shorter device history must not erase a previously known installation or failure unless a later authoritative result supersedes it.
- Unknown history operations or results are not converted into guessed audit events.
- Metrics are recorded for first state reports, intervals, pending writes, retention drops, history saves, classifications, and history-log publications.

## Source Components

The implementation is in the OpenFrame OSS Library at version `7.0.11`:

- [DeviceOsPendingUpdateService](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/rmm/osupdate/DeviceOsPendingUpdateService.java)
- [DeviceOsStateService](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/rmm/osupdate/DeviceOsStateService.java)
- [DeviceOsUpdateHistoryLogService](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/rmm/osupdate/DeviceOsUpdateHistoryLogService.java)
- [DeviceOsUpdateHistoryService](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/rmm/osupdate/DeviceOsUpdateHistoryService.java)
- [OsUpdateClassifier](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/rmm/osupdate/OsUpdateClassifier.java)
- [OsUpdateDeviceService](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/rmm/osupdate/OsUpdateDeviceService.java)
- [OsUpdateService](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/rmm/osupdate/OsUpdateService.java)
- [StoredOsUpdateRefresher](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/rmm/osupdate/StoredOsUpdateRefresher.java)

## Delivery Context

The tenant repository publishes the `com.openframe:openframe-client` service artifact at `1.0.0-SNAPSHOT` and packages it as the `openframe-client` service image. The service consumes `com.openframe.oss:openframe-client-core:7.0.11`; the persistence implementations come from the tenant's Mongo data modules. Runtime deployment and datasource wiring are defined by the tenant platform configuration rather than by this service module.
