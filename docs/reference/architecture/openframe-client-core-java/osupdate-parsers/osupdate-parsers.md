# Osupdate Parsers

## Purpose

The Osupdate Parsers module converts machine operating-system update reports into normalized OpenFrame data objects. It runs inside the `openframe-client` service and is supplied by the `com.openframe.oss:openframe-client-core` library from OpenFrame OSS Library.

The module accepts `MachineOsUpdatesMessage` payloads received from an agent, applies platform-aware parsing rules, normalizes reported enum values, removes duplicate records, and attaches device identity and report timing metadata. It does not persist records or publish messages itself; those responsibilities belong to the surrounding OS update services.

## Module Position

The Osupdate Parsers module is a leaf module under the OpenFrame client OS update service area. Its inputs are agent reports and its outputs are document-model objects consumed by OS update services such as state, pending-update, and history handling.

```mermaid
flowchart LR
    Agent["Agent OS update report"] --> Message["MachineOsUpdatesMessage"]
    Message --> Pending["Reported Pending Updates Parser"]
    Message --> Update["OS Update Parser"]
    Message --> State["Device OS State Parser"]
    Message --> History["Device OS Update History Parser"]
    Context["Reporting Device"] --> Pending
    Context --> Update
    Context --> State
    Context --> History
    Enum["Reported Enum Parser"] --> Pending
    Enum --> Update
    Enum --> State
    Enum --> History
    Pending --> PendingDocs["DeviceOsPendingUpdate documents"]
    Update --> UpdateDocs["OsUpdate documents"]
    State --> StateDocs["DeviceOsState document"]
    History --> HistoryDocs["DeviceOsUpdateHistoryEntry documents"]
```

## Processing Flow

1. A caller receives a `MachineOsUpdatesMessage` and constructs a `ReportingDevice` containing tenant, machine, organization, platform, and receipt-time metadata.
2. `ReportedPendingUpdatesParser` checks whether the update list is readable and retains one item per identifier.
3. The item parsers translate common identity fields and platform-specific update fields into document objects.
4. `ReportedEnumParser` maps agent strings to backend enums. Unknown or absent values become `null`, while unknown-value metrics are recorded.
5. The surrounding OS update services persist, classify, refresh, or publish the resulting documents.

## Core Components

### Reporting Device

`ReportingDevice` is the parsing context. It is an immutable Lombok value object with builder support and carries `tenantId`, `machineId`, `organizationId`, `platform`, and `receivedAt`. Every document parser uses this context to preserve ownership and ingestion timing consistently.

Source: [ReportingDevice.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/rmm/osupdate/parser/ReportingDevice.java)

### Reported Enum Parser

`ReportedEnumParser` provides tolerant enum conversion for all other parsers:

- Blank values return `null`.
- Values are trimmed, uppercased with `Locale.ROOT`, and converted from spaces and hyphens to underscores.
- An unknown value is logged at debug level and recorded through `DeviceOsReportMetrics`.
- Unknown agent values are not treated as parse failures, allowing newer agents to report values before the backend is upgraded.

This behavior is important for forward compatibility. Callers must therefore distinguish an intentionally absent value from an unrecognized value when interpreting a parsed document.

Source: [ReportedEnumParser.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/rmm/osupdate/parser/ReportedEnumParser.java)

### Reported Pending Updates Parser

`ReportedPendingUpdatesParser` determines whether the agent supplied a trustworthy pending-update list. An update set is readable only when it exists, has an item list, and reports `CONFIRMED` confidence. Missing, null, or non-confirmed lists produce an empty result from `parse`.

When readable, the parser filters null items and items without identifiers, then deduplicates by identifier while preserving first-seen order with a `LinkedHashMap`. An empty but confirmed list consequently means that no updates apply, whereas an absent or unconfirmed list means the device could not provide a usable list.

Source: [ReportedPendingUpdatesParser.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/rmm/osupdate/parser/ReportedPendingUpdatesParser.java)

### OS Update Parser

`OsUpdateParser` maps each update item to an `OsUpdate` document. Common fields include the identifier, display name, display version, platform, and first-seen timestamp derived from `ReportingDevice.receivedAt`.

For Windows items, it additionally maps:

- KB article identifiers and CVE identifiers
- Microsoft severity
- Category names and category identifiers
- Update type
- Publication time and maximum download size
- Reboot behavior and browse-only status

For macOS items, the parser keeps the common name and version fields and leaves Windows-specific fields empty. Null category and identifier lists become empty lists, and null category elements or values are omitted.

Source: [OsUpdateParser.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/rmm/osupdate/parser/OsUpdateParser.java)

### Device OS Pending Update Parser

`DeviceOsPendingUpdateParser` converts update items into device-scoped pending-update documents. It copies tenant, machine, organization, platform, and receipt-time metadata from `ReportingDevice`, then records the item identifier.

Windows-specific values include download completion and reboot-required flags. macOS-specific presence is converted through `ReportedEnumParser` into `MacosUpdatePresence`. A single parser can therefore handle both platform payload shapes without inventing values for fields that the platform does not report.

Source: [DeviceOsPendingUpdateParser.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/rmm/osupdate/parser/DeviceOsPendingUpdateParser.java)

### Device OS State Parser

`DeviceOsStateParser` converts the machine-level report into one `DeviceOsState` document. It preserves operating-system identity and timing fields, including OS version, build, product name, last scan time, reported time, and received time.

It also parses scan state, patch state, reboot status, authorization, pending-list confidence, and manageability. Manageability is represented as a nested object containing a normalized state and a non-null reasons list; a missing reasons list becomes an empty list. The last OS install is emitted only when an install timestamp exists, preventing incomplete install records from entering the document model.

Source: [DeviceOsStateParser.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/rmm/osupdate/parser/DeviceOsStateParser.java)

### Device OS Update History Parser

`DeviceOsUpdateHistoryParser` handles Windows history only. Null Windows details or a null history list produce an empty list. A history entry is eligible only when it has a non-blank update ID and an installation timestamp.

For each eligible entry, the parser:

- Builds an identifier from `UpdateID` and, when present, `RevisionNumber`.
- Normalizes the operation enum.
- Converts a non-zero HRESULT to an unsigned, eight-digit hexadecimal string such as `0x80070005`.
- Builds an entry key from identifier, installation epoch milliseconds, and normalized operation.
- Deduplicates repeated reports by entry key while preserving first-seen order.

A zero or absent HRESULT is represented as no error code. Operation normalization means values such as `install` and `INSTALL` identify the same logical operation.

Source: [DeviceOsUpdateHistoryParser.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/rmm/osupdate/parser/DeviceOsUpdateHistoryParser.java)

## Data Contracts and Invariants

| Area | Invariant |
| --- | --- |
| Device identity | Parsed documents inherit tenant, machine, organization, and platform context from `ReportingDevice`. |
| Timestamps | Receipt time is retained separately from agent-reported times where both exist. |
| Enum compatibility | Blank and unknown values do not fail the report; they resolve to `null` and unknown values emit a metric. |
| Pending updates | Only confirmed, identified items are returned, with one item per identifier. |
| Update lists | Missing source lists become empty lists where a collection is required. |
| Windows history | Only identified entries with installation timestamps are accepted. |
| History uniqueness | Entries are deduplicated by identifier, installation time, and normalized operation. |
| Platform differences | Windows-only detail is not synthesized for macOS reports. |

## Integration Boundaries

The parsers depend on the following contracts supplied by the OpenFrame OSS Library:

- `MachineOsUpdatesMessage` and its nested update, state, manageability, and history structures provide the agent-report input.
- `com.openframe.data.document.rmm.osupdate` types provide normalized output documents and enum types.
- `DeviceOsReportMetrics` receives unknown-enum observations.

The module itself has no persistence, network, scheduling, or message-publication behavior. Those concerns are implemented by the surrounding OS update service layer and by the client runtime that invokes these Spring components.

The library dependency is consumed by this repository at version `7.0.11` as `com.openframe.oss:openframe-client-core`.

## Operational Considerations

### Forward Compatibility

Agent and backend versions may advance independently. New enum strings are intentionally tolerated, but operators should monitor the unknown-value metric because repeated unknown values can indicate a backend compatibility gap or malformed agent data.

### Missing Versus Empty Data

Consumers should not treat every empty collection identically. For pending updates, an empty list from a confirmed update set means no applicable updates. An empty list returned for a missing or unconfirmed update set means the list was not readable and should be interpreted using the associated confidence or state fields.

### Duplicate Reports

The parsers are designed for report replay and repeated delivery. Pending updates are unique by identifier, while history entries are unique by the composite entry key. Ordering is stable because first-seen values are retained.

## Source Attribution

All seven components documented here are implemented in the OpenFrame OSS Library and run by this repository's `openframe/services/openframe-client` service. The source links point to the exact library revision identified by the component metadata.
