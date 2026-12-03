# Catalog Classification And Refresh

## Overview

The Catalog Classification And Refresh module maintains the operating-system update catalog and its per-device projections for the OpenFrame client. It is implemented in the `com.openframe.oss:openframe-client-core` library and runs as part of the OpenFrame client service.

The module has two closely related responsibilities:

- Classifying catalog updates into operational categories such as security, quality, preview, driver, and operating-system version updates.
- Reconciling catalog and device-update data as reports arrive from clients, while preserving information that earlier reports or successful installations established.

The implementation is intentionally tolerant of incomplete and out-of-order reports. A later report can enrich a stored catalog entry, but an incomplete report does not erase existing classification inputs or installation history.

## Module Boundaries

The module contains four Spring-managed components:

| Component | Responsibility |
| --- | --- |
| `OsUpdateClassifier` | Applies the ordered Windows classification rules and returns an `OsUpdateClassification`. |
| `StoredOsUpdateRefresher` | Enriches an existing catalog update with missing category IDs or update type, then recalculates its classification. |
| `OsUpdateService` | Persists newly reported catalog updates and updates previously stored entries. |
| `OsUpdateDeviceService` | Rebuilds the stored per-device update projection from pending updates and installation history. |

The components use the update documents and repositories supplied by the OpenFrame data modules. The source implementation is in the OpenFrame OSS Library:

- [`OsUpdateClassifier`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/rmm/osupdate/OsUpdateClassifier.java)
- [`OsUpdateService`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/rmm/osupdate/OsUpdateService.java)
- [`StoredOsUpdateRefresher`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/rmm/osupdate/StoredOsUpdateRefresher.java)
- [`OsUpdateDeviceService`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/rmm/osupdate/OsUpdateDeviceService.java)

## Architecture Overview

The catalog path handles tenant-scoped update definitions. The device path combines the current pending-update list with retained installation history to produce the device's current update state.

```mermaid
flowchart LR
    Report["Client OS Update Report"] --> Catalog["OsUpdateService"]
    Catalog --> Classifier["OsUpdateClassifier"]
    Catalog --> Refresher["StoredOsUpdateRefresher"]
    Catalog --> CatalogRepository["OsUpdateRepository"]
    Catalog --> Metrics["DeviceOsReportMetrics"]
    Refresher --> Classifier
    DeviceReport["Device Pending Updates and History"] --> DeviceService["OsUpdateDeviceService"]
    DeviceService --> HistoryService["DeviceOsUpdateHistoryService"]
    DeviceService --> DeviceRepository["OsUpdateDeviceRepository"]
    Classifier --> CatalogModel["OsUpdate Classification"]
    DeviceService --> DeviceModel["OsUpdateDevice Projection"]
```

### Runtime Collaboration

`OsUpdateService` owns catalog persistence and delegates the rules for classification and enrichment. `OsUpdateDeviceService` does not classify catalog entries; instead, it derives device-specific status from pending update records and history entries. This separation prevents a catalog update's global classification from being confused with its installation state on one particular machine.

## Catalog Classification

### Classification Rules

`OsUpdateClassifier` only applies the Windows category rules to Windows updates. Rules are evaluated in order, and the first matching rule wins:

1. Non-Windows updates become `OTHER`.
2. Driver updates become `DRIVER`.
3. An update containing the Windows upgrades category becomes `OS_VERSION`.
4. An update marked browse-only becomes `PREVIEW`.
5. An update containing the Windows security category becomes `SECURITY`.
6. An update containing one of the quality categories becomes `QUALITY`.
7. Updates that match none of the preceding rules become `OTHER`.

A driver or preview update may also carry security or quality categories. The ordered checks deliberately give the driver and preview classifications precedence over those later categories. The upgrades category also takes precedence over preview, security, and quality.

```mermaid
flowchart TD
    Start["Reported OsUpdate"] --> Platform{"Windows platform?"}
    Platform -->|"No"| Other["OTHER"]
    Platform -->|"Yes"| Driver{"Update type is DRIVER?"}
    Driver -->|"Yes"| DriverClass["DRIVER"]
    Driver -->|"No"| Upgrade{"Contains upgrades category?"}
    Upgrade -->|"Yes"| Version["OS_VERSION"]
    Upgrade -->|"No"| Preview{"Browse-only?"}
    Preview -->|"Yes"| PreviewClass["PREVIEW"]
    Preview -->|"No"| Security{"Contains security category?"}
    Security -->|"Yes"| SecurityClass["SECURITY"]
    Security -->|"No"| Quality{"Contains quality category?"}
    Quality -->|"Yes"| QualityClass["QUALITY"]
    Quality -->|"No"| OtherClass["OTHER"]
```

### Category Identifier Handling

Windows category identifiers can arrive in either case. The classifier normalizes every non-null category identifier with the root locale before comparing it with the known Microsoft identifiers. A null category list is treated as empty, and null entries inside a list are ignored.

The known categories are:

| Classification | Category identifier behavior |
| --- | --- |
| `SECURITY` | Matches the Windows Security Updates category. |
| `OS_VERSION` | Matches the Windows Upgrades category. |
| `QUALITY` | Matches Critical Updates, Update Rollups, Updates, or Service Packs. |
| `DRIVER` | Comes from the update type rather than a category identifier. |
| `PREVIEW` | Comes from the browse-only flag. |

## Catalog Persistence And Refresh

### New Catalog Entries

`OsUpdateService.saveReported` returns immediately for an empty report. For a non-empty report, it assumes the report contains updates for one tenant and one platform. It loads existing entries by tenant, platform, and update identifier, then processes each reported update:

- If no stored entry exists, the service classifies the reported update and attempts to save it.
- If another report stores the same update concurrently, the resulting `DuplicateKeyException` is handled as an expected race. The service logs at debug level and continues processing the remaining updates.
- A successful new save records the platform-specific saved-update metric.

New entries therefore receive a classification before persistence, while one concurrent writer cannot prevent unrelated updates in the same report from being handled.

### Existing Catalog Entries

When an update already exists, `StoredOsUpdateRefresher` applies only non-destructive enrichment:

- Category IDs are copied from the report only when the stored entry has no category IDs and the report has at least one.
- Update type is copied only when the stored entry has no update type and the report supplies one.
- Empty or absent reported values never replace stored values.
- Classification is recalculated after enrichment, even when no field was filled in.

The service saves each changed stored entry once per report. Changes include newly filled classification inputs and a classification result that differs from the previous stored value. Successful batch persistence records a reclassified-update metric for every refreshed entry.

```mermaid
sequenceDiagram
    participant Client as Client Report
    participant Service as OsUpdateService
    participant Repo as OsUpdateRepository
    participant Refresh as StoredOsUpdateRefresher
    participant Classifier as OsUpdateClassifier
    participant Metrics as DeviceOsReportMetrics
    Client->>Service: saveReported(updates)
    Service->>Repo: Find by tenant, platform, and identifiers
    alt Update is new
        Service->>Classifier: classify(update)
        Classifier-->>Service: Classification
        Service->>Repo: Save update
        Repo-->>Service: Saved or duplicate key
        Service->>Metrics: Record saved update
    else Update already exists
        Service->>Refresh: refresh(stored, reported)
        Refresh->>Classifier: Reclassify stored update
        Classifier-->>Refresh: Classification
        Refresh-->>Service: Changed or unchanged
        Service->>Repo: Save changed entries
        Service->>Metrics: Record reclassified updates
    end
```

## Device Update Projection

`OsUpdateDeviceService.replaceOsUpdateDevices` maintains the update view for one machine. It reads the machine identity, current device OS state, pending updates, and reported history, then compares the resulting projection with the stored device records.

### Inputs And Retention

The service uses the following inputs:

- `Machine` supplies tenant, machine, and organization identity.
- `DeviceOsState` supplies platform and manageability state.
- Pending updates supply current discovery, failure, reboot, and pending status information.
- History entries supply successful installations, uninstalls, install timestamps, and error codes.
- `DeviceOsUpdateHistoryService` restricts the history used for retained successful-install information to the configured retention window.

If the device is not manageable, pending updates are excluded from the pending projection. This means an unmanageable device has no pending portion in the generated lists and counts.

### Merging By Identifier

The service indexes stored records, pending updates, and relevant history by update identifier. It considers the union of:

- Previously stored device-update identifiers.
- Currently pending identifiers.
- Identifiers with a retained successful history entry.

For each identifier, a device record is created only when the update is currently pending or has a retained installed timestamp. Records no longer in that set are deleted. New or changed records are saved in a batch.

```mermaid
flowchart TD
    Inputs["Machine, OS State, Pending Updates, History"] --> Stored["Load Stored Device Updates"]
    Inputs --> Pending["Index Pending Updates"]
    Inputs --> History["Filter and Index History"]
    Stored --> Union["Union Identifiers"]
    Pending --> Union
    History --> Union
    Union --> Installed["Resolve Installed Timestamp"]
    Union --> Status["Resolve Device Status"]
    Installed --> Projection["Build OsUpdateDevice"]
    Status --> Projection
    Projection --> Diff["Compare With Stored Records"]
    Diff --> Delete["Delete No Longer Listed"]
    Diff --> Save["Save New or Changed"]
```

### Installation And History Rules

The projection preserves installation state across reports:

- A successful result is either `SUCCEEDED` or `SUCCEEDED_WITH_ERRORS`.
- When install and uninstall successes occur at the same time, the install is treated as the latest event.
- A later reported successful install can replace the stored installed timestamp.
- If a report has a shorter history and does not contain a later success or uninstall, the previously stored installation remains.
- A successful uninstall removes the installed timestamp when it is later than the stored installation.
- A failed install error code is taken from the latest matching install history entry. If that history entry is absent from a later report, the previously stored error code is retained when its failure timestamp still matches.

These rules prevent a truncated client history from accidentally removing durable state.

### Device Status Resolution

The device status is derived from the pending record:

| Condition | Resulting status |
| --- | --- |
| No pending update, but an installed timestamp exists | `INSTALLED` |
| Pending update with a latest install failure | `FAILED` |
| Pending update requiring a reboot | `RESTART_PENDING` |
| Pending update without a failure or reboot requirement | `NOT_INSTALLED` |

The service also carries forward pending discovery time, installation time, last failed-install time, and the applicable error code into the `OsUpdateDevice` record.

## Data Consistency And Concurrency

The module is designed around monotonic enrichment rather than replacement of all stored values:

- Catalog fields are filled only when stored values are absent.
- Every catalog report re-evaluates classification using the current rule set.
- A duplicate-key race during first catalog insertion is isolated to that update.
- Device projections preserve installed state when later reports omit older history.
- Device records are deleted only when they are absent from the calculated pending-or-installed set.
- Batch writes are limited to records that changed, reducing unnecessary repository work.

The result is an eventually consistent view that improves as devices provide richer metadata, without allowing sparse or shortened reports to regress established state.

## Operational Observability

`OsUpdateService` reports two catalog metrics through `DeviceOsReportMetrics`:

- A saved-update metric after a new catalog entry is persisted.
- A reclassified-update metric after an existing catalog entry changes or is refreshed.

Duplicate catalog inserts are logged at debug level with the update identifier and tenant identifier. No explicit metric or log behavior is defined in the supplied component code for device-projection deletions, saves, or status transitions.

## Failure Modes And Edge Cases

- **Empty catalog report:** no repository lookup or write is performed.
- **Null category list:** classification proceeds without category matches.
- **Null category element:** the element is ignored during normalization.
- **Mixed-case category identifier:** normalization makes it equivalent to the known lower-case identifier.
- **Non-Windows update:** category and browse-only fields do not override `OTHER`.
- **Concurrent first report:** a duplicate key is treated as another writer having won the race.
- **Incomplete later report:** missing category IDs and update type do not erase stored values.
- **Unmanageable device:** pending updates are excluded from the generated device projection.
- **Shorter history report:** prior installed state and matching stored failure details remain when no later contradictory event is present.
- **Install and uninstall at the same timestamp:** install wins when selecting the latest event.

## Extension Guidance

Changes to classification should preserve the explicit rule ordering in `OsUpdateClassifier`, because order is part of the business behavior. New category identifiers should be normalized through the same case-insensitive path and should have tests for overlap with higher-priority categories.

Changes to catalog refresh should retain the non-destructive behavior of `StoredOsUpdateRefresher`. In particular, an absent value in a later report must not clear a stored category list or update type.

Changes to device reconciliation should account for shortened histories, duplicate identifiers, simultaneous install and uninstall events, unmanageable devices, and retention filtering before changing deletion or persistence behavior.

## Source And Ownership

The module's implementation is supplied by the OpenFrame OSS Library at version `7.0.11` in this repository's dependency graph. The source links above point to the exact library revision represented by the provided components. The OpenFrame client service assembles and runs these components; persistence models and repositories are provided by the OpenFrame data layers.