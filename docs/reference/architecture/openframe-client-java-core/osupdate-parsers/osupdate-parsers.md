# Osupdate Parsers

## Purpose

The Osupdate Parsers module converts operating-system update reports received from an OpenFrame client into normalized domain documents. It belongs to the `openframe-client-core` library from OpenFrame OSS and runs in this repository's `openframe/services/openframe-client` service.

The module is intentionally tolerant of agent and platform differences. It preserves common metadata for every parsed record, accepts Windows-specific detail when present, treats macOS reports as a smaller common representation, and converts unknown enum values into `null` while recording an observability metric rather than rejecting the complete report.

Source implementation: [Osupdate Parsers in OpenFrame OSS](https://github.com/flamingo-stack/openframe-oss-lib/tree/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/rmm/osupdate/parser)

## Position in the Client Reporting Pipeline

The parser components consume `MachineOsUpdatesMessage` payloads and a `ReportingDevice` context. They produce update, pending-update, state, and history documents used by the surrounding OS update services and persistence/reporting layers.

```mermaid
flowchart LR
    Agent["OpenFrame Client Agent"] --> Message["MachineOsUpdatesMessage"]
    Context["ReportingDevice context"] --> Parsers["Osupdate Parsers"]
    Message --> Parsers
    Parsers --> Updates["OsUpdate documents"]
    Parsers --> Pending["DeviceOsPendingUpdate documents"]
    Parsers --> State["DeviceOsState document"]
    Parsers --> History["DeviceOsUpdateHistoryEntry documents"]
    Parsers --> Metrics["Unknown enum metrics"]
    Updates --> Services["OS update services"]
    Pending --> Services
    State --> Services
    History --> Services
```

## Architecture Overview

The module has three functional layers:

1. **Context and normalization** — `ReportingDevice` supplies tenant, machine, organization, platform, and receipt-time metadata. `ReportedEnumParser` provides shared, forward-compatible enum conversion.
2. **Input-set interpretation** — `ReportedPendingUpdatesParser` determines whether a pending-update list is readable and removes duplicate identifiers.
3. **Document mapping** — `OsUpdateParser`, `DeviceOsPendingUpdateParser`, `DeviceOsStateParser`, and `DeviceOsUpdateHistoryParser` map message sections into domain documents.

```mermaid
flowchart TD
    Input["MachineOsUpdatesMessage"] --> PendingInput["ReportedPendingUpdatesParser"]
    Input --> UpdateParser["OsUpdateParser"]
    Input --> StateParser["DeviceOsStateParser"]
    Input --> HistoryParser["DeviceOsUpdateHistoryParser"]
    Context["ReportingDevice"] --> UpdateParser
    Context --> PendingParser["DeviceOsPendingUpdateParser"]
    Context --> StateParser
    Context --> HistoryParser
    PendingInput --> PendingParser
    Enum["ReportedEnumParser"] --> PendingInput
    Enum --> UpdateParser
    Enum --> PendingParser
    Enum --> StateParser
    Enum --> HistoryParser
    UpdateParser --> UpdateDoc["OsUpdate"]
    PendingParser --> PendingDoc["DeviceOsPendingUpdate"]
    StateParser --> StateDoc["DeviceOsState"]
    HistoryParser --> HistoryDoc["DeviceOsUpdateHistoryEntry"]
```

## Detailed Component Documentation

For the component-level contracts, normalization rules, and source mapping, see [Parser Components](osupdate-parsers/parser-components/parser-components.md).

## Components

### Reporting Device

`ReportingDevice` is an immutable Lombok value object created with a builder. It carries the identity and provenance shared by parsed records:

- `tenantId`
- `machineId`
- `organizationId`
- `platform`
- `receivedAt`

The parsers copy these values into output documents. `receivedAt` is also used as the discovery or first-seen timestamp where the target document supports it.

### Reported Enum Parser

`ReportedEnumParser` centralizes conversion from agent-provided strings to Java enum constants. It trims whitespace, uppercases using `Locale.ROOT`, and changes spaces and hyphens to underscores before calling `Enum.valueOf`.

Blank values and values unknown to the current backend both return `null`. Unknown values are logged at debug level and passed to `DeviceOsReportMetrics.recordUnknownValue`. This is a compatibility boundary: an agent can report a newly introduced value without making the entire OS update report fail.

### Reported Pending Updates Parser

`ReportedPendingUpdatesParser` interprets the pending-update set before individual update documents are created:

- A missing update set or missing item list is not readable.
- The confidence must normalize to `OsUpdateListConfidence.CONFIRMED`.
- A confirmed list may be empty, which means that no updates apply rather than that the device could not scan.
- Null items and blank identifiers are discarded.
- Duplicate identifiers are collapsed with insertion order preserved; the first item wins.

`isReadable` and `parse` deliberately separate report quality from item conversion. If the list is not confirmed, `parse` returns an empty immutable list.

### Os Update Parser

`OsUpdateParser` maps each pending update item to an `OsUpdate` document. Common fields include the identifier, display name, display version, platform, and first-seen timestamp.

Windows detail is mapped when the item contains a Windows section:

- KB article identifiers and CVE identifiers
- Microsoft severity
- category names and category identifiers
- update type
- publication time
- maximum download size
- reboot behavior
- browse-only state

Null collections become empty lists. Null or absent Windows data is valid, so macOS items retain the common identity and display fields while platform-specific fields remain unset.

### Device Os Pending Update Parser

`DeviceOsPendingUpdateParser` maps the same update items into device-scoped pending state. It records the reporting context, update identifier, and discovery time. Windows items contribute download and reboot flags; macOS items contribute the reported presence value normalized through `ReportedEnumParser` and `MacosUpdatePresence`.

The parser returns one output per supplied item. Deduplication and readability decisions belong to `ReportedPendingUpdatesParser`.

### Device Os State Parser

`DeviceOsStateParser` maps machine-level state from a complete `MachineOsUpdatesMessage`. It handles:

- OS version, build, and product name
- scan state and last scan time
- pending-list confidence
- patch state
- reboot-pending state
- manageability state and reasons
- OS update authorization
- last OS installation
- agent-reported and server-received timestamps

Nested sections are optional. Missing update confidence or manageability produces `null`; a missing manageability reason list becomes an empty list. A `LastOsInstall` object is created only when the nested section has an installation timestamp, preventing incomplete installation records.

### Device Os Update History Parser

`DeviceOsUpdateHistoryParser` handles the Windows-only history section. Missing Windows details or history returns an empty list. Entries must have a nonblank update ID and an installation timestamp to be considered identified.

For each valid entry it:

1. Builds an identifier from `updateId` and, when available, `revision` using `UpdateID:RevisionNumber`.
2. Normalizes the operation through `ReportedEnumParser`.
3. Creates a stable entry key from identifier, installation epoch milliseconds, and normalized operation.
4. Maps title, installation time, operation, install result, and error code.
5. De-duplicates repeated reports with a `LinkedHashMap`, preserving first-seen order.

HRESULT handling treats zero as success and renders nonzero values as an unsigned eight-digit hexadecimal value, such as `0x80070005`. This avoids negative Java `long` formatting for Windows 32-bit HRESULT values.

## Processing Flows

### Pending Update Flow

```mermaid
flowchart TD
    Start["Receive update set"] --> Exists{"Set and items present?"}
    Exists -->|"No"| Empty["Return no pending updates"]
    Exists -->|"Yes"| Confidence["Normalize confidence"]
    Confidence --> Confirmed{"Confidence confirmed?"}
    Confirmed -->|"No"| Empty
    Confirmed -->|"Yes"| Filter["Drop null items and blank identifiers"]
    Filter --> Unique["Keep first item per identifier"]
    Unique --> Parse["Map update and pending documents"]
```

### History Flow

```mermaid
flowchart TD
    History["Windows history"] --> Available{"History available?"}
    Available -->|"No"| NoHistory["Return empty list"]
    Available -->|"Yes"| Valid["Require update ID and installed time"]
    Valid --> Identifier["Build update identifier"]
    Identifier --> Operation["Normalize operation"]
    Operation --> Error["Format nonzero HRESULT"]
    Error --> Key["Build stable entry key"]
    Key --> Deduplicate["Keep first entry per key"]
    Deduplicate --> Result["Return immutable history list"]
```

## Data and Error Handling Contracts

| Input condition | Behavior |
|---|---|
| Blank reported enum | Return `null` |
| Unknown reported enum | Return `null`, log at debug level, record a metric |
| Missing pending update set or items | Treat the list as unreadable |
| Unconfirmed pending update confidence | Return no pending items |
| Empty confirmed pending list | Preserve the meaning “nothing applies” |
| Missing Windows update section | Keep common update fields only |
| Missing macOS section | Keep macOS-specific fields unset |
| Missing Windows history | Return an empty list |
| Invalid history entry | Ignore the entry |
| Zero HRESULT or absent HRESULT | Store no error code |
| Nonzero HRESULT | Store an unsigned eight-digit hexadecimal code |

The parsers do not throw for normal forward-compatibility cases such as unknown enum values, absent optional sections, or null collections. They use immutable list results from `Stream.toList`, `List.copyOf`, or `List.of` at their public boundaries.

## Operational Considerations

- **Forward compatibility:** New agent enum values do not invalidate an entire report. Monitor the unknown-value metric to identify backend schema lag.
- **Platform asymmetry:** Windows supplies richer update metadata and history. macOS uses the shared update identity and version fields plus macOS presence information where available.
- **Deduplication scope:** Pending updates are unique by identifier. History entries are unique by identifier, installation time, and normalized operation.
- **Timestamp provenance:** `receivedAt` represents server receipt and is distinct from agent-reported timestamps such as `reportedAt`, `lastScanAt`, and `installedAt`.
- **Persistence handoff:** The module only normalizes messages into domain documents. Storage, lifecycle decisions, and publication belong to the surrounding OS update services and repositories.

## Source Components

All seven source components are supplied by the `com.openframe.oss:openframe-client-core` artifact from OpenFrame OSS version `7.0.11` as consumed by this repository. The source links below point to the verified implementation revision used by the component headers.

- [DeviceOsPendingUpdateParser](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/rmm/osupdate/parser/DeviceOsPendingUpdateParser.java)
- [DeviceOsStateParser](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/rmm/osupdate/parser/DeviceOsStateParser.java)
- [DeviceOsUpdateHistoryParser](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/rmm/osupdate/parser/DeviceOsUpdateHistoryParser.java)
- [OsUpdateParser](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/rmm/osupdate/parser/OsUpdateParser.java)
- [ReportedEnumParser](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/rmm/osupdate/parser/ReportedEnumParser.java)
- [ReportedPendingUpdatesParser](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/rmm/osupdate/parser/ReportedPendingUpdatesParser.java)
- [ReportingDevice](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/rmm/osupdate/parser/ReportingDevice.java)
