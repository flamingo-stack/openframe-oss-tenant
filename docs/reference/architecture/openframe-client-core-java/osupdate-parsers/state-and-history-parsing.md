# State And History Parsing

## Overview

The State And History Parsing module converts operating-system update reports received by the OpenFrame client into backend-facing state and history documents. It is implemented by two Spring components in the `com.openframe.oss:openframe-client-core` library and runs as part of the OpenFrame Client service in this repository.

The module has two complementary responsibilities:

- `DeviceOsStateParser` creates one current operating-system state document from a machine update message.
- `DeviceOsUpdateHistoryParser` creates an ordered, de-duplicated list of Windows update history entries.

Both parsers attach tenant, organization, and machine identity from `ReportingDevice`. Reported string values are converted to domain enums through `ReportedEnumParser`, keeping wire-format normalization in one shared parser component.

## Module Position

The State And History Parsing module is a child of the OpenFrame Client Java OS update parser area. It consumes the client’s machine OS update message and produces data documents used by downstream OS update processing and persistence.

The implementation is supplied by the OpenFrame OSS Library at version `7.0.11`, through the `com.openframe.oss:openframe-client-core` artifact. The source files are maintained in the library repository:

- [`DeviceOsStateParser.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/rmm/osupdate/parser/DeviceOsStateParser.java)
- [`DeviceOsUpdateHistoryParser.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/rmm/osupdate/parser/DeviceOsUpdateHistoryParser.java)

## Architecture Overview

```mermaid
flowchart LR
    Message["Machine OS Updates Message"] --> StateParser["Device OS State Parser"]
    Message --> HistoryParser["Device OS Update History Parser"]
    ReportingDevice["Reporting Device Context"] --> StateParser
    ReportingDevice --> HistoryParser
    EnumParser["Reported Enum Parser"] --> StateParser
    EnumParser --> HistoryParser
    StateParser --> StateDocument["Device OS State"]
    HistoryParser --> HistoryDocuments["Device OS Update History Entries"]
```

### Component Responsibilities

| Component | Responsibility | Output |
| --- | --- | --- |
| `DeviceOsStateParser` | Maps current OS, scan, patch, reboot, manageability, authorization, and installation information | `DeviceOsState` |
| `DeviceOsUpdateHistoryParser` | Validates, normalizes, de-duplicates, and maps reported Windows history entries | `List<DeviceOsUpdateHistoryEntry>` |
| `ReportingDevice` | Supplies tenant, organization, machine, platform, and receive-time context | Shared identity and ingestion metadata |
| `ReportedEnumParser` | Converts reported strings into supported domain enum values | Typed enum fields or parser-defined null behavior |
| `MachineOsUpdatesMessage` | Provides the machine-reported OS update payload | Current state, Windows details, and history inputs |

## State Parsing

`DeviceOsStateParser.parse` combines two sources of information:

1. `ReportingDevice` supplies ownership and ingestion context.
2. `MachineOsUpdatesMessage` supplies the machine’s current OS update state.

The parser uses the builder for `DeviceOsState` and copies the following values:

- Tenant, machine, organization, and platform identity from `ReportingDevice`.
- OS version, build, and product name from the message.
- Scan state, patch state, reboot-pending state, and update authorization after enum conversion.
- Last scan timestamp and report timestamp from the message.
- Receive timestamp from `ReportingDevice`.
- Pending-update confidence from the message’s update set.
- Manageability state and reasons from the message’s manageability block.
- Last OS installation details when an installation timestamp is present.

### State Mapping Flow

```mermaid
flowchart TD
    Input["Machine OS Updates Message"] --> Base["Copy OS Identity and Timestamps"]
    Input --> Scan["Parse Scan State"]
    Input --> Patch["Parse Patch State"]
    Input --> Reboot["Parse Reboot Pending"]
    Input --> Confidence["Parse Update List Confidence"]
    Input --> Manageability["Parse Manageability"]
    Input --> Authorization["Parse Update Authorization"]
    Input --> Install["Parse Last OS Install"]
    Context["Reporting Device"] --> Identity["Copy Tenant, Machine, Organization, Platform"]
    Context --> Received["Copy Received Timestamp"]
    Identity --> Build["Build Device OS State"]
    Received --> Build
    Base --> Build
    Scan --> Build
    Patch --> Build
    Reboot --> Build
    Confidence --> Build
    Manageability --> Build
    Authorization --> Build
    Install --> Build
    Build --> Output["Device OS State"]
```

### Nullable Nested Blocks

The parser deliberately preserves the absence of optional nested report blocks:

- If the update set is absent, pending-update confidence is `null`.
- If the manageability block is absent, manageability is `null`.
- If manageability reasons are absent, the parser uses an empty list rather than a null list.
- If the last-install block is absent, or its `installedAt` value is absent, last OS installation is `null`.

The last-install parser requires an installation timestamp before creating a `LastOsInstall` document. When present, it copies the identifier, display name, display version, and installation timestamp without further transformation.

## History Parsing

`DeviceOsUpdateHistoryParser.parse` handles the Windows-specific history portion of the report. The implementation documents that macOS does not provide a history block through this payload shape.

The parser returns an empty immutable list when either of these conditions is true:

- The Windows details object is absent.
- The Windows history list is absent.

For a present history list, each item must be identifiable before it is converted. An item is accepted only when:

- The item itself is non-null.
- `updateId` is non-blank.
- `installedAt` is present.

Unidentified items are ignored rather than producing incomplete history documents.

### History Processing Flow

```mermaid
flowchart TD
    Windows["Windows Details"] --> Present{"History Present?"}
    Present -->|"No"| Empty["Return Empty List"]
    Present -->|"Yes"| Filter["Keep Identified Entries"]
    Filter --> Identifier["Build Update Identifier"]
    Identifier --> Operation["Normalize Operation Enum"]
    Operation --> Error["Normalize HRESULT"]
    Error --> Key["Build Entry Key"]
    Key --> Deduplicate["Keep First Entry Per Key"]
    Deduplicate --> Ordered["Preserve Report Order"]
    Ordered --> Output["Return Immutable History List"]
```

### Identifier Construction

The history identifier follows the same form used for a pending Windows update:

```text
UpdateID:RevisionNumber
```

When the reported revision is absent, the identifier is only the update ID. When the revision is present, it is appended with a colon. This makes a history entry correlate with the corresponding pending-update representation where both reports describe the same update revision.

### Entry-Key Construction and De-Duplication

The parser creates an entry key from three normalized parts:

```text
identifier|installedAtEpochMilliseconds|operation
```

The operation portion uses the normalized enum name when enum parsing succeeds. If the operation cannot be converted, the original reported operation string is used instead. Consequently, differences such as `install` and `INSTALL` can resolve to the same normalized operation key when they represent the same installation.

A `LinkedHashMap` stores entries by entry key. `putIfAbsent` ensures that the first occurrence wins, while the linked map preserves the order in which unique entries appeared in the report. The final values are returned using `List.copyOf`, so callers receive an immutable list.

## Enum and Error Normalization

### Reported Enum Values

Both parsers delegate wire-value conversion to `ReportedEnumParser` rather than implementing individual string comparisons. The state parser applies this conversion to scan, patch, reboot, confidence, manageability, authorization, and history operation or result fields.

This arrangement gives the OS update parser family a consistent boundary for handling values received from different client platforms or versions. The exact behavior for an unknown reported value is owned by `ReportedEnumParser`; these parsers only provide the target enum type and the reported value.

### HRESULT Conversion

History entries convert non-success Windows HRESULT values to a fixed-width hexadecimal string:

- A missing HRESULT produces no error code.
- HRESULT `0` is treated as success and produces no error code.
- Any other value is masked to the low 32 bits.
- The result is formatted as an eight-digit hexadecimal value prefixed with `0x`.

For example, a non-zero value is represented in the form `0xXXXXXXXX`, preserving the Windows 32-bit error-code representation even when the Java value is stored in a `Long`.

## Data Contracts

### Device OS State

The state parser produces a `DeviceOsState` containing current machine-level information. Its data is a snapshot rather than a history record: it includes the latest reported OS version, scan timing, patch state, reboot state, manageability, authorization, update-list confidence, and last OS installation.

The snapshot carries both `reportedAt` and `receivedAt`. These timestamps distinguish when the client says the data was observed from when the service received the report.

### Device OS Update History Entry

Each accepted Windows history item produces a `DeviceOsUpdateHistoryEntry` with:

- Tenant, organization, and machine identity.
- A stable entry key used for duplicate suppression.
- An update identifier containing the revision when available.
- The reported title and installation timestamp.
- A normalized operation.
- A normalized installation result.
- An optional hexadecimal error code.

The history parser does not synthesize entries for rejected records and does not reorder valid records beyond removing later duplicates.

## End-to-End Interaction

```mermaid
sequenceDiagram
    participant Report as "OS Update Report"
    participant Context as "Reporting Device"
    participant State as "Device OS State Parser"
    participant History as "Device OS Update History Parser"
    participant Enum as "Reported Enum Parser"
    participant Store as "OS Update Data Consumers"

    Report->>State: Parse current OS update state
    Context->>State: Provide machine and ingestion context
    State->>Enum: Convert reported state values
    Enum-->>State: Return typed enum values
    State-->>Store: Device OS State
    Report->>History: Parse Windows history
    Context->>History: Provide tenant and machine identity
    History->>Enum: Convert operation and result values
    Enum-->>History: Return typed enum values
    History-->>Store: Unique ordered history entries
```

## Invariants and Edge Cases

- State parsing always uses the reporting context for tenant, organization, machine, platform, and receive-time fields.
- History parsing is Windows-specific and returns no records for a missing Windows history block.
- History records without an update ID or installation timestamp are excluded.
- Duplicate history records are identified by normalized update identity, installation time, and operation.
- The first occurrence of a duplicate is retained.
- The order of distinct history records follows the source report order.
- Optional nested state data remains absent when its source block is absent or incomplete.
- Missing manageability reasons become an empty list, preventing a null collection in the resulting manageability object.
- Successful or missing HRESULT values do not become error-code text.
- The parsers are Spring components and receive `ReportedEnumParser` through constructor injection generated by Lombok’s `@RequiredArgsConstructor`.

## Operational Considerations

The module is a pure transformation boundary: the shown components do not perform network calls, persistence, retries, scheduling, or update installation. Those concerns belong to the services that invoke the parsers and consume the resulting data documents.

When diagnosing an OS update report, inspect the input message and reporting context first. Then verify:

1. Whether the relevant optional block was present.
2. Whether enum values were recognized by `ReportedEnumParser`.
3. Whether a history item had both an update ID and installation timestamp.
4. Whether multiple records produced the same normalized entry key.
5. Whether a non-zero HRESULT was converted to the expected unsigned 32-bit hexadecimal form.

## Source And Ownership

The implementation belongs to the OpenFrame OSS Library rather than this tenant repository. In this deployment, the library is consumed at version `7.0.11` and the resulting OpenFrame Client functionality runs as part of the tenant service. Refer to the source files linked in [Module Position](#module-position) when changing parsing behavior or reviewing compatibility with the upstream report contract.
