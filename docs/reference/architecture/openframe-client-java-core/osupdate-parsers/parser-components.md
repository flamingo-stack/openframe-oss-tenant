# Parser Components

The Parser Components module converts operating-system update reports from OpenFrame clients into normalized domain documents. It belongs to the `openframe-client-core` library and is consumed by the OpenFrame client operating-system update processing flow. The module is implemented in the `com.openframe.client.service.rmm.osupdate.parser` package and is delivered by the OpenFrame OSS Library at version `7.0.11`.

The parsers accept a reported device context and the agent's `MachineOsUpdatesMessage` payload. They preserve tenant and machine identity, normalize platform-specific fields, translate agent-provided strings into backend enums, remove duplicate report entries, and tolerate fields that are absent or newer than the backend understands.

Parser Components is a detailed companion to the [Osupdate Parsers](osupdate-parsers.md) module. Its implementation comes from the [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/tree/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core).

## Responsibilities

Parser Components has five closely related responsibilities:

- Establish the identity and timing context for a device report.
- Decide whether a pending-update list is complete enough to process.
- Convert pending updates, device state, update history, and update metadata into domain documents.
- Normalize values reported by Windows and macOS into shared representations.
- Treat unknown enum values as forward-compatible data rather than processing failures.

```mermaid
flowchart TD
    Report["Machine OS Updates Message"] --> Readability["Pending List Readability"]
    Report --> State["Device OS State Parser"]
    Report --> History["Device OS Update History Parser"]
    Readability --> Pending["Reported Pending Updates Parser"]
    Pending --> PendingDocument["Device OS Pending Update Parser"]
    Pending --> UpdateDocument["OS Update Parser"]
    State --> EnumParser["Reported Enum Parser"]
    History --> EnumParser
    PendingDocument --> EnumParser
    UpdateDocument --> EnumParser
    Context["Reporting Device"] --> State
    Context --> History
    Context --> PendingDocument
    Context --> UpdateDocument
    EnumParser --> Domain["Normalized OS Update Documents"]
    PendingDocument --> Domain
    UpdateDocument --> Domain
    State --> Domain
    History --> Domain
```

## Package And Component Inventory

All seven components are Spring-managed components except `ReportingDevice`, which is a value object created with Lombok's builder.

| Component | Role | Main output |
|---|---|---|
| `ReportingDevice` | Carries report identity and receipt metadata | Tenant, machine, organization, platform, and receipt timestamp |
| `ReportedEnumParser` | Converts agent strings to Java enum constants | Typed enum value or `null` |
| `ReportedPendingUpdatesParser` | Validates and de-duplicates the reported pending list | Readable flag and unique update items |
| `DeviceOsStateParser` | Maps the overall device update state | `DeviceOsState` |
| `DeviceOsPendingUpdateParser` | Maps per-update pending status | `List<DeviceOsPendingUpdate>` |
| `OsUpdateParser` | Maps update metadata | `List<OsUpdate>` |
| `DeviceOsUpdateHistoryParser` | Maps Windows installation history | `List<DeviceOsUpdateHistoryEntry>` |

The implementation files are maintained in the upstream library:

- [`ReportingDevice.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/rmm/osupdate/parser/ReportingDevice.java)
- [`ReportedEnumParser.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/rmm/osupdate/parser/ReportedEnumParser.java)
- [`ReportedPendingUpdatesParser.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/rmm/osupdate/parser/ReportedPendingUpdatesParser.java)
- [`DeviceOsStateParser.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/rmm/osupdate/parser/DeviceOsStateParser.java)
- [`DeviceOsPendingUpdateParser.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/rmm/osupdate/parser/DeviceOsPendingUpdateParser.java)
- [`OsUpdateParser.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/rmm/osupdate/parser/OsUpdateParser.java)
- [`DeviceOsUpdateHistoryParser.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/rmm/osupdate/parser/DeviceOsUpdateHistoryParser.java)

## Input Context And Identity Propagation

`ReportingDevice` is an immutable value object with the following fields:

- `tenantId`: identifies the tenant that owns the device.
- `machineId`: identifies the reporting machine.
- `organizationId`: associates the machine with an organization.
- `platform`: identifies the operating-system platform through `OsPlatform`.
- `receivedAt`: records when the service received the report.

Every parser that creates a persisted document copies the applicable identity fields from this context. `receivedAt` is used as the ingestion timestamp for pending updates and as the received timestamp for device state. Pending updates and update metadata use it as their first-seen or discovery time. History entries retain the installation time reported by the agent rather than replacing it with receipt time.

```mermaid
flowchart LR
    Device["Reporting Device"] --> Identity["Tenant, Machine, Organization"]
    Device --> Platform["OS Platform"]
    Device --> Receipt["Received At"]
    Identity --> StateDoc["Device OS State"]
    Identity --> PendingDoc["Pending Update Documents"]
    Identity --> UpdateDoc["OS Update Documents"]
    Identity --> HistoryDoc["History Documents"]
    Platform --> StateDoc
    Platform --> PendingDoc
    Platform --> UpdateDoc
    Receipt --> StateDoc
    Receipt --> PendingDoc
    Receipt --> UpdateDoc
```

## Enum Normalization And Forward Compatibility

`ReportedEnumParser` provides the shared conversion policy for all reported enum fields. Its normalization steps are:

1. Return `null` for a blank or missing value.
2. Trim leading and trailing whitespace.
3. Convert the value to uppercase with `Locale.ROOT`.
4. Replace spaces and hyphens with underscores.
5. Resolve the normalized name with `Enum.valueOf`.
6. If the value is not known, log at debug level, record an unknown-value metric through `DeviceOsReportMetrics`, and return `null`.

This behavior is intentional. The client agent may publish a new operating-system state before the backend library is upgraded. An unknown value therefore does not invalidate the complete report. Known fields remain available while the unrecognized enum field is represented as `null`.

```java
String constantName = reportedValue.trim()
        .toUpperCase(Locale.ROOT)
        .replace(' ', '_')
        .replace('-', '_');
```

The shared parser is used for scan state, patch state, reboot state, authorization, manageability state, update confidence, update operation, installation result, severity, update type, and reboot behavior. This keeps normalization consistent across all output documents.

## Pending Update Processing

`ReportedPendingUpdatesParser` is the gatekeeper for pending-update data. It distinguishes three cases:

- A missing update set means the agent did not provide a usable list.
- A missing item list means the list could not be read.
- A present item list with `CONFIRMED` confidence is readable, including an empty list, which means that no updates apply.

When the list is readable, the parser removes null items, rejects items without a non-blank identifier, and retains the first item for each identifier. `LinkedHashMap` preserves report order while ensuring one item per update identifier.

```mermaid
flowchart TD
    UpdateSet["Reported Update Set"] --> Present{"List Present?"}
    Present -->|"No"| Empty["Return Empty Result"]
    Present -->|"Yes"| Confidence["Parse Confidence"]
    Confidence --> Confirmed{"Confidence Confirmed?"}
    Confirmed -->|"No"| Empty
    Confirmed -->|"Yes"| Filter["Discard Null Or Unidentified Items"]
    Filter --> Deduplicate["Keep First Item Per Identifier"]
    Deduplicate --> Items["Unique Pending Update Items"]
```

`DeviceOsPendingUpdateParser` transforms each accepted item into `DeviceOsPendingUpdate`. It copies common identity and platform fields, uses the item identifier, and records `receivedAt` as `discoveredAt`. Windows-specific fields are read only when the item has a Windows block:

- `isDownloaded` becomes `downloaded`.
- `rebootRequired` becomes `rebootRequired`.

The macOS presence string is converted to `MacosUpdatePresence` through the shared enum parser. A platform-specific block that is absent produces null optional fields rather than an exception.

## OS Update Metadata Processing

`OsUpdateParser` creates one `OsUpdate` for every accepted pending item. Common fields include the identifier, display name, display version, platform, and `firstSeenAt` timestamp.

Windows supplies additional metadata:

- KB article identifiers.
- Microsoft severity.
- Category names and category identifiers.
- Update type.
- CVE identifiers.
- Publication timestamp.
- Maximum download size.
- Reboot behavior.
- Browse-only status.

Missing lists are converted to empty lists. Null category entries and category values are filtered out. A macOS item may contain only a name and version, so the parser deliberately builds a valid, partially populated document when its Windows block is absent.

```mermaid
flowchart LR
    Item["Unique Update Item"] --> Common["Identifier, Name, Version"]
    Item --> Windows{"Windows Details?"}
    Windows -->|"No"| Macos["Build Common OS Update"]
    Windows -->|"Yes"| Metadata["Parse Windows Metadata"]
    Metadata --> Lists["Normalize Lists"]
    Metadata --> Enums["Normalize Severity, Type, Reboot Behavior"]
    Common --> Macos
    Common --> Metadata
    Lists --> Output["OS Update"]
    Enums --> Output
    Macos --> Output
```

## Device OS State Processing

`DeviceOsStateParser` maps the top-level `MachineOsUpdatesMessage` into `DeviceOsState`. It preserves operating-system identity and report timing:

- `osVersion`, `osBuild`, and `osProductName` describe the installed operating system.
- `lastScanAt` records the agent's scan time.
- `reportedAt` records the timestamp supplied by the agent.
- `receivedAt` records when the reporting service received the message.

The parser translates scan state, patch state, reboot pending, and update authorization through `ReportedEnumParser`.

Nested structures are handled defensively:

- If `updates` is absent, pending-list confidence is null.
- If manageability is absent, manageability is null.
- If manageability reasons are absent, the output uses an empty list.
- If last-install data is absent, or its installation timestamp is absent, last installation is null.
- Otherwise, last installation retains its identifier, display name, display version, and installation timestamp.

## Windows Update History Processing

`DeviceOsUpdateHistoryParser` processes only the Windows history block. macOS reports do not provide an equivalent history block, so a missing Windows block returns an empty list.

A history record is considered identifiable only when it has both:

- A non-blank update identifier.
- An installation timestamp.

For valid records, the parser:

1. Builds an identifier from `updateId`, appending `:revision` when a revision is present.
2. Normalizes the operation and installation result.
3. Builds an entry key from identifier, installation epoch milliseconds, and normalized operation.
4. Converts a non-zero HRESULT to an unsigned, eight-digit hexadecimal string.
5. Keeps the first record for each entry key.

The entry key makes repeated representations of the same installation one logical history entry. A null or zero HRESULT produces no error code. Non-zero signed Java `long` values are masked with `0xFFFFFFFFL` so Windows 32-bit HRESULT values are displayed correctly.

```mermaid
flowchart TD
    Windows["Windows History"] --> Available{"History Available?"}
    Available -->|"No"| NoHistory["Return Empty History"]
    Available -->|"Yes"| Identify["Require Update ID And Install Time"]
    Identify --> Key["Build Identifier And Entry Key"]
    Key --> Result["Parse Operation And Result"]
    Result --> Error["Format Non-Zero HRESULT"]
    Error --> Unique["Keep First Entry Per Key"]
    Unique --> History["Device OS Update History"]
```

## End-To-End Processing Flow

The surrounding OS update service supplies the message and constructs `ReportingDevice`. The parser set can then be used in a staged flow:

1. Evaluate pending-list readability.
2. De-duplicate readable pending items.
3. Build update metadata and pending-status documents from the unique items.
4. Build the device state document from the complete message.
5. Build Windows history documents when a Windows history block is present.
6. Persist or publish the resulting domain documents through the parent OS update processing flow.

```mermaid
sequenceDiagram
    participant Agent as "OpenFrame Agent"
    participant Processor as "OS Update Processor"
    participant Gate as "Reported Pending Updates Parser"
    participant Parsers as "Parser Components"
    participant Store as "OS Update Storage Or Publisher"
    Agent->>Processor: "Send Machine OS Updates Message"
    Processor->>Processor: "Create Reporting Device"
    Processor->>Gate: "Check Readability And De-duplicate"
    Gate-->>Processor: "Unique Pending Items"
    Processor->>Parsers: "Parse State, Pending Items, Metadata, And History"
    Parsers-->>Processor: "Normalized Domain Documents"
    Processor->>Store: "Persist Or Publish Documents"
```

## Null, Empty, And Duplicate Data Policy

The module uses distinct representations for missing, empty, and unknown data:

| Input condition | Result |
|---|---|
| Missing enum or blank enum text | `null` enum |
| Unknown enum text | `null` enum plus debug log and metric |
| Missing pending update set | No readable pending list |
| Confirmed empty pending list | Readable list containing zero items |
| Null item in a list | Item is ignored |
| Item without an identifier | Item is ignored for pending processing |
| Duplicate pending identifier | First item is retained |
| Duplicate history entry key | First entry is retained |
| Missing Windows block on an update | Common update fields are retained |
| Missing Windows history | Empty history list |
| Missing manageability reasons | Empty reasons list |
| Zero or missing HRESULT | No error code |

This policy makes the parsers safe for mixed-platform reports and supports incremental agent and backend evolution without turning partial data into a failed report.

## Integration Boundaries

Parser Components does not define transport, scheduling, persistence, or API endpoints. Its boundary is the conversion between agent-facing message models and shared OS update document models:

- Input models come from `MachineOsUpdatesMessage` in the OpenFrame data and messaging libraries.
- Output models are OS update documents such as `DeviceOsState`, `DeviceOsPendingUpdate`, `OsUpdate`, and `DeviceOsUpdateHistoryEntry`.
- Metrics are emitted through `DeviceOsReportMetrics` when a reported enum value is unknown.
- The parent OS update processing module decides when parsing occurs and where the resulting documents go.

This separation keeps platform-specific parsing rules local while allowing the rest of the client service to work with normalized domain objects.

## Operational Considerations

- **Agent/backend version skew:** Unknown enum values are expected during rolling upgrades. Monitor the unknown-value metric rather than treating every occurrence as a parser failure.
- **Report completeness:** Use pending-list readability and confidence before interpreting an empty list as “no applicable updates.”
- **Platform differences:** Windows provides rich update metadata and history; macOS may provide only name, version, and presence information.
- **Idempotent interpretation:** De-duplication by update identifier and history entry key prevents repeated report data from producing duplicate logical records.
- **Timestamp semantics:** Preserve both agent-reported timestamps and service receipt timestamps. They answer different operational questions.
- **Library provenance:** The runtime implementation is supplied by `com.openframe.oss:openframe-client-core`, pinned by this repository to version `7.0.11`.

## Summary

Parser Components is the normalization layer for operating-system update reports. `ReportedPendingUpdatesParser` establishes whether pending data is trustworthy, `ReportedEnumParser` provides tolerant enum conversion, and the document parsers produce consistent state, pending-update, update-metadata, and installation-history records. `ReportingDevice` supplies the identity and receipt context required to associate every result with the correct tenant, organization, machine, and platform.
