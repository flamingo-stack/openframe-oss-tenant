# Osupdate Parsers

The Osupdate Parsers module converts operating-system update reports received from an OpenFrame client into normalized domain records. It belongs to the `openframe-client-core` artifact in the OpenFrame OSS Library and runs inside this repository's OpenFrame client service.

The module is intentionally tolerant of agent and platform variation. It preserves tenant and device context, handles Windows-specific and macOS-specific payload shapes, removes duplicate report entries, normalizes enum values, and treats unknown enum values as non-fatal observations rather than processing failures.

## Source and Runtime Context

The implementation is supplied by the OpenFrame OSS Library artifact `com.openframe.oss:openframe-client-core`. The repository consumes that library at version `7.0.11`. The source files documented here are:

- [DeviceOsPendingUpdateParser](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/rmm/osupdate/parser/DeviceOsPendingUpdateParser.java)
- [DeviceOsStateParser](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/rmm/osupdate/parser/DeviceOsStateParser.java)
- [DeviceOsUpdateHistoryParser](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/rmm/osupdate/parser/DeviceOsUpdateHistoryParser.java)
- [OsUpdateParser](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/rmm/osupdate/parser/OsUpdateParser.java)
- [ReportedEnumParser](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/rmm/osupdate/parser/ReportedEnumParser.java)
- [ReportedPendingUpdatesParser](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/rmm/osupdate/parser/ReportedPendingUpdatesParser.java)
- [ReportingDevice](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/rmm/osupdate/parser/ReportingDevice.java)

The parsers consume `MachineOsUpdatesMessage` values from the client's RMM reporting channel and produce OS-update document types from the shared data model. Downstream OS-update services persist and process those normalized documents; this module itself does not perform persistence, scheduling, delivery, or update installation.

## Detailed Sub-Module Documentation

- [Report Context and Enum Normalization](report-context-and-enum-normalization.md) covers the shared report context and forward-compatible enum conversion.
- [Pending and Update Parsing](pending-and-update-parsing.md) covers readability gating, pending-update normalization, and update metadata extraction.
- [State and History Parsing](state-and-history-parsing.md) covers machine state snapshots and Windows installation-history normalization.

## Architecture Overview

```mermaid
flowchart LR
    Agent["Client OS update report"] --> Message["MachineOsUpdatesMessage"]
    Message --> PendingGate["ReportedPendingUpdatesParser"]
    Message --> UpdateParser["OsUpdateParser"]
    Message --> StateParser["DeviceOsStateParser"]
    Message --> HistoryParser["DeviceOsUpdateHistoryParser"]
    Context["ReportingDevice context"] --> PendingParser["DeviceOsPendingUpdateParser"]
    Context --> UpdateParser
    Context --> StateParser
    Context --> HistoryParser
    PendingGate --> PendingParser
    PendingParser --> PendingDoc["DeviceOsPendingUpdate records"]
    UpdateParser --> UpdateDoc["OsUpdate records"]
    StateParser --> StateDoc["DeviceOsState record"]
    HistoryParser --> HistoryDoc["DeviceOsUpdateHistoryEntry records"]
    EnumParser["ReportedEnumParser"] --> PendingParser
    EnumParser --> UpdateParser
    EnumParser --> StateParser
    EnumParser --> HistoryParser
    EnumMetrics["Device OS report metrics"] --> EnumParser
```

All seven classes are Spring components except `ReportingDevice`, which is a small value object used to carry report ownership and timing metadata. Constructor injection is generated through Lombok's `@RequiredArgsConstructor` for parser dependencies.

## Responsibilities by Component

### Reporting Device

`ReportingDevice` is the shared parsing context. It contains:

- `tenantId`, which identifies the tenant receiving the report.
- `machineId`, which identifies the reporting machine.
- `organizationId`, which associates the machine with an organization.
- `platform`, which records the normalized operating-system platform.
- `receivedAt`, which records when the service received the report.

The parser classes copy this context into generated documents. This ensures that records derived from nested update items remain attributable even when the source item contains only update-specific fields.

### Reported Enum Parser

`ReportedEnumParser` provides the module's compatibility boundary for string-valued enums. It:

1. Returns `null` for blank or missing values.
2. Trims the value.
3. Converts it to upper case using `Locale.ROOT`.
4. Replaces spaces and hyphens with underscores.
5. Resolves the normalized name with `Enum.valueOf`.
6. Logs an unknown value at debug level and records an unknown-value metric.
7. Returns `null` when the agent reports a value not yet recognized by the backend.

This behavior is deliberate: an agent can ship a new enum value before the backend is upgraded. Unknown values therefore reduce field completeness but do not reject the complete OS update report.

### Reported Pending Updates Parser

`ReportedPendingUpdatesParser` determines whether a pending-update list is trustworthy and returns a de-duplicated list of update items.

A list is readable only when:

- the update set exists,
- its item list exists, and
- its reported confidence resolves to `CONFIRMED`.

An absent or unreadable list produces an empty result. A readable empty list means that the device reported that no updates apply, while an absent list means that the device could not provide a reliable list. Once readable, items with blank identifiers or null entries are discarded, and the first item for each identifier is retained in insertion order.

### Os Update Parser

`OsUpdateParser` converts update items into `OsUpdate` records. Every record receives the platform, identifier, display name, display version, and first-seen timestamp from the report context.

For Windows items, it additionally maps:

- Knowledge-base article identifiers.
- Microsoft severity.
- Category names and category identifiers.
- Update type.
- CVE identifiers.
- Publication time.
- Maximum download size.
- Reboot behavior.
- Browse-only status.

Null collections become empty lists. Null Windows details are supported: this is the expected macOS shape, where the item supplies a name and version but Windows-specific metadata remains unset.

### Device OS Pending Update Parser

`DeviceOsPendingUpdateParser` converts each reported pending item into a `DeviceOsPendingUpdate` record. It copies device context and the item's identifier, then records the report receipt time as `discoveredAt`.

Windows-specific fields are extracted when Windows details are present:

- Downloaded state.
- Reboot-required state.

The macOS presence value is converted through `ReportedEnumParser` into `MacosUpdatePresence`. Missing platform-specific sections remain null rather than causing a parsing error.

### Device OS State Parser

`DeviceOsStateParser` converts the report's machine-level status into a single `DeviceOsState` record. It copies operating-system identity and report timestamps, including:

- OS version.
- OS build.
- OS product name.
- Scan state and last scan time.
- Pending-update list confidence.
- Patch state.
- Reboot-pending state.
- Update authorization.
- Reported and received timestamps.

Nested values are handled defensively. Missing update-set data produces a null pending-list confidence. Missing manageability data produces a null manageability object. When manageability exists but its reasons list is absent, the parser uses an empty list. A last-install object is retained only when its installation timestamp exists; otherwise it is treated as absent.

### Device OS Update History Parser

`DeviceOsUpdateHistoryParser` parses Windows installation history. macOS history is not represented by the input model, so a null Windows section or null history list produces an empty result.

A history entry is accepted only when it has a non-blank update identifier and an installation timestamp. For accepted entries, the parser:

- Builds an identifier in `UpdateID:RevisionNumber` form when a revision is present.
- Normalizes the operation through `ReportedEnumParser`.
- Maps the install result.
- Converts a non-zero HRESULT to an unsigned, eight-digit hexadecimal string such as `0x80070005`.
- Creates an entry key from identifier, installation epoch milliseconds, and normalized operation.
- Retains the first entry for each entry key in insertion order.

The entry key makes repeated mentions of the same installation idempotent while still allowing separate operations or installation times for the same update identifier.

## End-to-End Data Flow

```mermaid
sequenceDiagram
    participant Agent as "OpenFrame client agent"
    participant Report as "OS update report handler"
    participant Gate as "ReportedPendingUpdatesParser"
    participant Parsers as "OS update parsers"
    participant Services as "OS update services"

    Agent->>Report: Send MachineOsUpdatesMessage
    Report->>Report: Build ReportingDevice context
    Report->>Gate: Check update-set readability
    Gate-->>Report: Confirmed items, or empty list
    Report->>Parsers: Parse state, updates, pending items, and history
    Parsers->>Parsers: Normalize enums and platform-specific fields
    Parsers->>Parsers: Filter invalid entries and remove duplicates
    Parsers-->>Report: Normalized OS update documents
    Report->>Services: Hand documents to OS update processing
```

## Platform Differences

| Concern | Windows | macOS |
|---|---|---|
| Update metadata | Rich metadata including categories, severity, CVEs, size, and reboot behavior | Usually name and version only in the update item |
| Pending-update status | Downloaded and reboot-required flags may be reported | Presence is represented through the macOS presence field |
| Update history | Windows history entries are parsed and de-duplicated | No history block is expected from the parser input |
| HRESULT | Non-zero values are rendered as unsigned hexadecimal error codes | Not applicable |
| Missing nested sections | Treated as absent fields | Treated as expected platform variation |

## Invariants and Error Handling

- Parser methods do not throw for unknown enum values; unknown values become null and increment a metric.
- Missing nested sections are handled as absent data rather than malformed reports.
- Pending update items require a non-blank identifier before they are returned.
- History items require both an identifier and an installation timestamp.
- De-duplication preserves the first occurrence and the source ordering of distinct records.
- Collection fields that are naturally list-shaped are normalized to empty lists where the domain model expects a collection.
- Report ownership and receipt timing come from `ReportingDevice`, not from individual update items.

## Operational Observability

Unknown enum values are recorded through the device OS report metrics component injected into `ReportedEnumParser`. This metric is the primary signal that the agent and backend have diverged in their supported enum vocabularies. Debug logs include the target enum type and the original reported value, which helps identify rollout or compatibility issues without failing report ingestion.

## Scope and Boundaries

The Osupdate Parsers module is a pure transformation layer. It does not:

- Query operating-system update providers.
- Install, approve, or schedule updates.
- Persist update state or history.
- Publish messages to NATS or other transports.
- Decide whether a device is eligible for an operation.

Those responsibilities belong to the surrounding OS-update services, reporting pipeline, persistence components, and message-processing layers. The module's contract is to turn an agent report into stable, attributable, and forward-compatible domain values.

## Maintenance Guidance

When adding a new reported enum value, update the corresponding domain enum and retain the tolerant behavior in `ReportedEnumParser`. When changing the agent payload, preserve null handling for platform-specific sections and add deduplication rules if a new collection can repeat entries. Changes to entry-key construction should be reviewed carefully because the key controls history idempotency. Changes to `ReportingDevice` propagation should also be treated as data-integrity changes because tenant, organization, machine, platform, and receipt-time fields are copied into every derived document.
