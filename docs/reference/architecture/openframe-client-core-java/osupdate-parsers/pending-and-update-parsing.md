# Pending And Update Parsing

The Pending And Update Parsing module converts operating-system update reports into normalized OpenFrame records. It is implemented in the `openframe-client-core` library and runs as part of the tenant repository's OpenFrame client service. The module performs three related tasks:

1. Determines whether a reported pending-update list is trustworthy enough to consume.
2. Removes duplicate or malformed pending-update entries while preserving report order.
3. Projects each accepted entry into both update metadata and device-specific pending-state records.

The implementation is intentionally conservative: an absent, null, or unconfirmed update list produces no parsed updates, while platform-specific fields are populated only when the corresponding platform payload is present.

## Module Location And Ownership

The module belongs to the `osupdate-parsers` area of `openframe-client-core` and contains three Spring components:

| Component | Responsibility |
| --- | --- |
| `ReportedPendingUpdatesParser` | Checks list readability and deduplicates reported update items. |
| `OsUpdateParser` | Converts a normalized update item into an `OsUpdate` document. |
| `DeviceOsPendingUpdateParser` | Converts the same item into a device-specific pending-update document. |

The source components are supplied by the OpenFrame OSS Library artifact `com.openframe.oss:openframe-client-core`, version `7.0.11` in this service's dependency graph. The implementation is maintained in the library repository rather than in the tenant repository:

- [`ReportedPendingUpdatesParser.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/rmm/osupdate/parser/ReportedPendingUpdatesParser.java)
- [`OsUpdateParser.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/rmm/osupdate/parser/OsUpdateParser.java)
- [`DeviceOsPendingUpdateParser.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/rmm/osupdate/parser/DeviceOsPendingUpdateParser.java)

## Architecture Overview

The parsers form a staged pipeline. `ReportedPendingUpdatesParser` is the admission and normalization stage. The two downstream parsers consume its normalized list independently, allowing update catalog data and device state data to be persisted or processed by separate workflows.

```mermaid
flowchart LR
    Report["Machine OS Updates Report"] --> Read["Readability Check"]
    Read -->|"Confirmed list"| Dedupe["Identifier Deduplication"]
    Read -->|"Absent or unconfirmed"| Empty["Empty Result"]
    Dedupe --> Items["Normalized Update Items"]
    Items --> Update["OsUpdateParser"]
    Items --> Pending["DeviceOsPendingUpdateParser"]
    Update --> Catalog["OsUpdate Records"]
    Pending --> Device["Device Pending Update Records"]
```

All three classes are Spring components and use constructor injection through Lombok's `@RequiredArgsConstructor`. They do not perform I/O, persistence, scheduling, or message publication themselves. Their role is deterministic transformation of an input report into domain objects.

## Input Model And Reporting Context

The input report is represented by `MachineOsUpdatesMessage.UpdateSet`. Its relevant semantics are:

- `items` contains reported update entries.
- `confidence` indicates whether the reporting device successfully inspected its update inventory.
- Each `UpdateItem` supplies an `identifier`, display name, display version, and optional Windows or macOS details.

The downstream parsers also receive a `ReportingDevice` context. The context supplies the identity and timing fields needed to associate parsed records with the report, including tenant, machine, organization, platform, and report-received time. The parsers do not derive these values from an update item.

```mermaid
classDiagram
    class UpdateSet {
        items
        confidence
    }
    class UpdateItem {
        identifier
        displayName
        displayVersion
        windows
        macos
    }
    class ReportingDevice {
        tenantId
        machineId
        organizationId
        platform
        receivedAt
    }
    class OsUpdate {
        identifier
        displayName
        displayVersion
        platform
        firstSeenAt
    }
    class DeviceOsPendingUpdate {
        identifier
        platform
        discoveredAt
        downloaded
        rebootRequired
        macosPresence
    }
    UpdateSet "1" --> "0..*" UpdateItem : contains
    ReportingDevice "1" --> "0..*" OsUpdate : contextualizes
    ReportingDevice "1" --> "0..*" DeviceOsPendingUpdate : contextualizes
    UpdateItem --> OsUpdate : normalized into
    UpdateItem --> DeviceOsPendingUpdate : normalized into
```

## Readability And Deduplication

`ReportedPendingUpdatesParser.isReadable` applies two gates:

1. The update set and its item list must both be non-null.
2. The reported confidence must parse to `OsUpdateListConfidence.CONFIRMED`.

A confirmed empty list is meaningful: it indicates that the device read its update source and found no applicable updates. By contrast, a missing list or a non-confirmed confidence value means that the client could not provide a reliable inventory. Both cases are represented to callers as an empty parsed list, but only the confirmed empty list is semantically a successful empty inventory.

`parse` calls `isReadable` first. For a readable list, it:

- Ignores null items.
- Ignores items with a null, empty, or whitespace-only identifier.
- Uses a `LinkedHashMap` keyed by identifier.
- Keeps the first item for each identifier with `putIfAbsent`.
- Returns an immutable list created with `List.copyOf`.

The ordered map is significant. It removes duplicate reports without reordering the first occurrence, giving downstream processing stable input order while preventing duplicate records for one update identifier.

```mermaid
flowchart TD
    Start["Update Set"] --> Valid["Set and Items Present?"]
    Valid -->|"No"| Reject["Return Empty List"]
    Valid -->|"Yes"| Confidence["Confidence Is Confirmed?"]
    Confidence -->|"No"| Reject
    Confidence -->|"Yes"| Iterate["Inspect Items in Report Order"]
    Iterate --> ItemValid["Non-null Item With Identifier?"]
    ItemValid -->|"No"| Iterate
    ItemValid -->|"Yes"| Seen["Identifier Already Seen?"]
    Seen -->|"Yes"| Iterate
    Seen -->|"No"| Keep["Keep First Item"]
    Keep --> Iterate
    Iterate --> Result["Immutable Normalized List"]
```

## Update Metadata Parsing

`OsUpdateParser.parse` maps every normalized item to an `OsUpdate` record. Common fields are always populated from the item and reporting context:

- Tenant and platform come from `ReportingDevice`.
- Identifier, display name, and display version come from `UpdateItem`.
- `firstSeenAt` is the report's received time.

The parser then branches on the optional Windows payload:

- If no Windows payload exists, it returns the common record with platform-independent fields and empty platform-specific detail.
- If Windows data exists, it copies knowledge-base article IDs, CVE IDs, publication time, maximum download size, browse-only status, and reboot behavior.
- Windows severity and update type are converted through `ReportedEnumParser`.
- Windows categories are filtered for null entries and projected twice: once to category names and once to category IDs.
- Null lists are converted to empty lists by `orEmpty`.

The implementation therefore supports macOS-style items that provide a name and version without pretending that Windows-specific metadata is available. The parser does not reject such items; it creates a valid, partially populated `OsUpdate` record.

## Device Pending-State Parsing

`DeviceOsPendingUpdateParser.parse` maps each normalized item to a `DeviceOsPendingUpdate` record. Its identity and timing fields are taken from the reporting context:

- `tenantId`, `machineId`, and `organizationId` identify the device's ownership and scope.
- `platform` identifies the operating-system family.
- `discoveredAt` is the report's received time.
- `identifier` links the pending-state record to the reported update.

Platform-specific state is extracted without cross-platform assumptions:

- From Windows, `isDownloaded` becomes `downloaded` and `rebootRequired` becomes `rebootRequired`.
- From macOS, `presence` is converted to `MacosUpdatePresence` through `ReportedEnumParser`.
- Missing Windows or macOS payloads result in null platform-specific values rather than fabricated defaults.

This creates a compact device-state projection alongside the richer update catalog projection produced by `OsUpdateParser`.

## End-to-End Processing Flow

The expected caller flow is to evaluate and normalize the report once, then pass the resulting list to both projection parsers. The parsers assume that the list supplied to them is non-null; the admission parser's empty-list result provides the safe boundary for unreadable reports.

```mermaid
sequenceDiagram
    participant Report as Report Processor
    participant Gate as Reported Pending Updates Parser
    participant Updates as OS Update Parser
    participant State as Device Pending Update Parser
    Report->>Gate: Check and normalize UpdateSet
    Gate-->>Report: Ordered unique UpdateItem list
    Report->>Updates: Parse ReportingDevice and items
    Updates-->>Report: OsUpdate records
    Report->>State: Parse ReportingDevice and items
    State-->>Report: DeviceOsPendingUpdate records
```

For an unreadable report, the normalized list is empty and both downstream parsers return empty lists. For a readable report with no items, the same downstream result represents a confirmed absence of applicable updates. Consumers that need to distinguish those operational meanings should retain the readability result or the original confidence alongside the parsed records.

## Error And Null Handling

The module favors omission and empty collections over exceptions for incomplete report payloads:

| Condition | Behavior |
| --- | --- |
| Null update set | Not readable; return an empty normalized list. |
| Null item list | Not readable; return an empty normalized list. |
| Unrecognized or non-confirmed confidence | Not readable; return an empty normalized list. |
| Null item | Skip the item. |
| Blank item identifier | Skip the item. |
| Duplicate identifier | Keep the first occurrence. |
| Missing Windows payload | Build common update data; leave Windows fields empty or null. |
| Missing macOS payload | Leave macOS presence unset. |
| Null Windows category list | Use empty category and category-ID lists. |
| Null Windows category entry or value | Exclude it from the corresponding list. |
| Null Windows string-list fields | Convert them to empty lists. |

This behavior keeps malformed or incomplete device reports from interrupting the broader report-processing flow while preserving the distinction between missing platform data and explicit values.

## Invariants And Maintenance Notes

The following invariants are important when changing the module:

- Readability must continue to require confirmed confidence; an absent list must not be interpreted as an empty inventory.
- Identifier deduplication must remain stable and first-write-wins unless downstream record identity semantics change.
- `OsUpdate` and `DeviceOsPendingUpdate` must continue to use the same normalized item list so their records remain correlatable by identifier.
- Platform-specific fields should remain nullable when the source platform payload is absent.
- Enum conversion should continue through `ReportedEnumParser` so reported wire values are normalized consistently.
- Collection outputs should remain safe for callers by returning empty lists rather than null lists.
- The parsers should remain side-effect free; persistence and publication belong to the surrounding service workflow.

Because the source implementation is provided by the OpenFrame OSS Library, changes to these classes should be evaluated against the library version consumed by the tenant service. A version change may affect the input message model, domain document fields, enum values, or the behavior of the surrounding OS-update processing pipeline.

## Summary

Pending And Update Parsing is the normalization boundary between device-reported operating-system update data and OpenFrame's domain records. It validates report confidence, removes unusable and duplicate entries, preserves report order, and produces two complementary projections: update metadata for catalog-oriented use and device-specific state for pending-update tracking. Its conservative null handling and explicit platform branching make incomplete cross-platform reports safe to process without losing the identity and timing context needed by downstream services.
