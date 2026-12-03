# Os Updates Message

## Overview

The Os Updates Message module defines the serialized operating-system update inventory reported by the OpenFrame client. It is a Rust data-contract module in the upstream `openframe-oss-lib` artifact and is executed by this repository's OpenFrame client.

The module does not discover updates, install patches, or publish messages by itself. Instead, it provides the strongly typed payload assembled by the operating-system update reporting flow. Its model covers:

- The reporting timestamp and operating-system identity.
- Platform and update-authorization metadata.
- Patch, scan, and reboot state.
- The available-update list and confidence of that list.
- The most recently installed operating-system update.
- Windows-specific inventory, update metadata, and update history.

The source is maintained in the [OpenFrame OSS Library `message.rs` implementation](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/os_updates/message.rs).

## Module Context

The module belongs to the `openframe-client-core` service tree under the operating-system update reporting area. The surrounding client components are responsible for collecting inventory and scheduling or publishing reports; this module supplies the transport-ready representation consumed by those flows.

At runtime, the model is part of the client-side reporting path:

```mermaid
flowchart LR
    Collector["OS Update Collector"] --> Builder["Message Builder"]
    Builder --> Contract["Os Updates Message"]
    Contract --> Serializer["Serde Serializer"]
    Serializer --> Publisher["OS Updates Report Publisher"]
    Publisher --> Transport["Client Messaging Transport"]
```

The supplied code imports Windows update-domain types such as `Architecture`, `Manageability`, `RebootPending`, `UpdateCategory`, `UpdateService`, `UpdateType`, `DefenderFacts`, `HistoryOperation`, and `HistoryResult`. Those types provide the platform-specific values embedded in this contract.

## Responsibilities

### Payload Definition

`MachineOsUpdatesMessage` is the top-level payload. It combines common machine data with an optional flattened `UpdateState`. The shape is intentionally suitable for serialization as one document rather than as a nested state envelope.

### Platform Extension

`OsPlatform` currently identifies Windows. The model is structured so additional platforms could be added as enum variants without changing the role of the top-level message.

### Update State Representation

`UpdateState` represents the current update condition, scan freshness, pending reboot state, update inventory, last operating-system installation, and Windows-specific details.

### Serialization Contract

All structures derive `Serialize`. Struct fields use camel-case JSON names, while enum values use screaming snake case. Consumers should treat these names as an interoperability contract rather than relying on Rust field or variant spelling.

## Architecture And Relationships

```mermaid
flowchart TD
    Message["MachineOsUpdatesMessage"] --> Identity["Machine Identity Fields"]
    Message --> Authorization["Os Update Authorization"]
    Message --> State["Flattened Update State"]
    State --> Condition["Patch And Scan Condition"]
    State --> Inventory["Update Set"]
    State --> Install["Last OS Install"]
    State --> Windows["Windows Details"]
    Inventory --> Item["Update Item"]
    Item --> UpdateDetails["Windows Update Details"]
    Windows --> History["History Entry List"]
```

The principal relationship is composition:

- `MachineOsUpdatesMessage` owns the common report envelope.
- `UpdateState` owns update condition and inventory data.
- `UpdateSet` owns list confidence and optional `UpdateItem` values.
- `UpdateItem` owns a platform-specific `WindowsUpdateDetails` value.
- `WindowsDetails` owns host-level Windows facts and optional history.
- `HistoryEntry` records individual historical update operations.

## Top-Level Message

### `MachineOsUpdatesMessage`

`MachineOsUpdatesMessage` contains the following fields:

| Field | Type | Meaning |
| --- | --- | --- |
| `reportedAt` | `DateTime<Utc>` | UTC time at which the report was produced. |
| `platform` | `OsPlatform` | Operating-system family represented by the report. |
| `architecture` | `Option<Architecture>` | Machine architecture when available. |
| `osVersion` | `Option<String>` | Operating-system version when available. |
| `osBuild` | `Option<String>` | Operating-system build identifier when available. |
| `osProductName` | `Option<String>` | Product name when available. |
| `osUpdateAuthorization` | `OsUpdateAuthorization` | Whether authorization is needed before update processing. |
| `manageability` | `Manageability` | Whether the machine can be managed for update purposes. |
| flattened update state | `Option<UpdateState>` | Current update state, emitted at the top level when present. |

The `state` field uses `serde(flatten)`. Consequently, fields such as `patchState`, `scanState`, and `updates` appear beside `reportedAt` rather than under an `state` object. When the optional state is absent, those fields are omitted.

### `OsPlatform`

`OsPlatform` currently has one serializable variant:

- `WINDOWS`: identifies a Windows host.

### `OsUpdateAuthorization`

`OsUpdateAuthorization` currently has one variant:

- `NOT_REQUIRED`: indicates that the client does not require a separate authorization step for the represented update state.

These enums are deliberately explicit even when they currently contain one value. They preserve a stable extension point for future platforms and authorization policies.

## Update State

### `UpdateState`

`UpdateState` groups the current state of update assessment:

| Field | Type | Meaning |
| --- | --- | --- |
| `rebootPending` | `RebootPending` | Whether the operating system is waiting for a reboot. |
| `patchState` | `PatchState` | Whether updates are available, absent, or unknown. |
| `scanState` | `ScanState` | Freshness of the update scan. |
| `lastScanAt` | `Option<DateTime<Utc>>` | Time of the last known update scan. |
| `updates` | `UpdateSet` | Available-update inventory and its confidence. |
| `lastOsInstall` | `Option<LastOsInstall>` | Most recent operating-system update installation. |
| `windows` | `WindowsDetails` | Windows host facts and update history. |

### `PatchState`

`PatchState` communicates the high-level patch condition:

- `UP_TO_DATE`: no applicable updates are reported.
- `UPDATES_AVAILABLE`: one or more applicable updates are reported.
- `UNKNOWN`: the client cannot establish the patch condition.

### `ScanState`

`ScanState` communicates the age or availability of update-scan data:

- `FRESH`: scan data is recent enough for normal use.
- `AGING`: scan data exists but is becoming old.
- `STALE`: scan data is too old to be treated as current.
- `UNKNOWN`: scan freshness cannot be determined.

The timestamps and state enum should be interpreted together. A missing `lastScanAt` does not independently establish a scan state; the explicit `scanState` is authoritative.

## Update Inventory

### `UpdateSet`

`UpdateSet` separates the existence of a list from confidence in that list:

| Field | Type | Meaning |
| --- | --- | --- |
| `confidence` | `ListConfidence` | Why the list should or should not be trusted. |
| `items` | `Option<Vec<UpdateItem>>` | Available update entries when a list can be represented. |

### `ListConfidence`

The confidence values distinguish operationally important cases:

- `CONFIRMED`: the update list was read successfully and is considered reliable.
- `UNCONFIRMED`: a list was obtained, but its completeness or reliability is uncertain.
- `UNREADABLE`: the update source could not be read.
- `TOO_LARGE`: the source contained more entries than the client could safely include.

Consumers should not treat an absent `items` value as equivalent to an empty list. The confidence value explains whether no entries were found, the list was unavailable, or the list was intentionally not included.

### `UpdateItem`

Each `UpdateItem` contains:

- `identifier`: stable update identifier.
- `displayName`: human-readable update name.
- `windows`: Windows-specific update metadata.

### `WindowsUpdateDetails`

`WindowsUpdateDetails` describes applicability, severity, installation behavior, and update metadata:

| Field | Type | Meaning |
| --- | --- | --- |
| `kbArticleIds` | `Vec<String>` | Microsoft Knowledge Base article identifiers. |
| `msrcSeverity` | `Option<String>` | Microsoft Security Response Center severity when available. |
| `categories` | `Vec<UpdateCategory>` | Update categories. |
| `cveIds` | `Vec<String>` | Associated CVE identifiers. |
| `publishedAt` | `Option<DateTime<Utc>>` | Publication time when available. |
| `maxDownloadBytes` | `Option<u64>` | Maximum download size when known. |
| `isDownloaded` | `bool` | Whether the update payload is already downloaded. |
| `rebootBehavior` | `Option<RebootBehavior>` | Expected reboot behavior. |
| `browseOnly` | `bool` | Whether the update is browse-only. |
| `updateType` | `Option<UpdateType>` | Windows update type when known. |
| `rebootRequired` | `bool` | Whether installation requires a reboot. |
| `requiresExclusiveInstall` | `bool` | Whether installation requires exclusive installation conditions. |
| `canRequestUserInput` | `bool` | Whether installation may require user interaction. |
| `eulaAccepted` | `bool` | Whether the update's license terms are accepted. |
| `autoSelectOnWebSites` | `bool` | Whether Windows Update sites automatically select it. |
| `isUninstallable` | `bool` | Whether the update can be uninstalled. |

Boolean fields are non-optional because the contract expects the collector to make an explicit determination. Unknown values are represented by the optional fields rather than by invented defaults.

## Installation And History

### `LastOsInstall`

`LastOsInstall` identifies the most recent operating-system installation event:

- `identifier`: update identifier.
- `displayName`: display name of the installed update.
- `installedAt`: UTC installation time.

The entire value is optional in `UpdateState`, allowing hosts with no readable installation record to report the rest of their update state.

### `HistoryEntry`

`HistoryEntry` records an update-history event:

| Field | Type | Meaning |
| --- | --- | --- |
| `updateId` | `String` | Windows update identifier. |
| `revision` | `i32` | Update revision number. |
| `title` | `String` | History entry title. |
| `installedAt` | `DateTime<Utc>` | Time associated with the history operation. |
| `operation` | `HistoryOperation` | Operation performed by the update system. |
| `resultCode` | `HistoryResult` | High-level result of the operation. |
| `hresult` | `i32` | Native Windows HRESULT result code. |

`HistoryEntry` is stored in the optional `history` field of `WindowsDetails`. Its presence depends on whether the Windows update history source is available and readable.

## Windows Host Details

### `WindowsDetails`

`WindowsDetails` adds host-level facts needed to interpret Windows update data:

| Field | Type | Meaning |
| --- | --- | --- |
| `editionId` | `String` | Windows edition identifier. |
| `displayVersion` | `Option<String>` | User-facing Windows display version. |
| `installationType` | `String` | Installation type. |
| `productType` | `String` | Windows product type. |
| `domainJoined` | `Option<bool>` | Whether domain-join status is known and positive or negative. |
| `domainController` | `bool` | Whether the machine is a domain controller. |
| `clusterNode` | `bool` | Whether the machine is a cluster node. |
| `defender` | `Option<DefenderFacts>` | Microsoft Defender facts when available. |
| `updateServices` | `Option<Vec<UpdateService>>` | Windows update services detected on the host. |
| `history` | `Option<Vec<HistoryEntry>>` | Historical update operations when readable. |

The optional fields distinguish unavailable Windows information from a known negative state. For example, `domainJoined: false` differs from an omitted `domainJoined` value.

## Serialization Rules

The module applies two naming policies:

1. Struct fields serialize in camel case, such as `reportedAt`, `patchState`, and `kbArticleIds`.
2. Enum variants serialize in screaming snake case, such as `UPDATES_AVAILABLE` and `CONFIRMED`.

A representative serialized shape is:

```json
{
  "reportedAt": "2025-01-15T12:00:00Z",
  "platform": "WINDOWS",
  "architecture": "X64",
  "osVersion": "10.0",
  "osBuild": "22631",
  "osProductName": "Windows",
  "osUpdateAuthorization": "NOT_REQUIRED",
  "manageability": "MANAGEABLE",
  "rebootPending": "NOT_PENDING",
  "patchState": "UPDATES_AVAILABLE",
  "scanState": "FRESH",
  "lastScanAt": "2025-01-15T11:55:00Z",
  "updates": {
    "confidence": "CONFIRMED",
    "items": []
  },
  "lastOsInstall": null,
  "windows": {
    "editionId": "Professional",
    "displayVersion": "23H2",
    "installationType": "Client",
    "productType": "Workstation",
    "domainJoined": false,
    "domainController": false,
    "clusterNode": false,
    "defender": null,
    "updateServices": [],
    "history": []
  }
}
```

The example illustrates the serialized naming and flattening behavior. Exact enum values for imported Windows-domain types are defined by their respective upstream types and should not be inferred from this example.

## Data Flow And Operational Semantics

```mermaid
sequenceDiagram
    participant Scheduler as OS Update Report Scheduler
    participant Reader as Platform Update Reader
    participant Model as Os Updates Message
    participant Publisher as OS Updates Report Publisher
    participant Server as OpenFrame Server
    Scheduler->>Reader: Request update inventory
    Reader-->>Model: Provide platform facts and update state
    Model->>Model: Serialize camelCase fields and enum values
    Model-->>Publisher: Return report payload
    Publisher->>Server: Publish serialized report
    Server-->>Publisher: Acknowledge delivery
```

The contract supports degraded reporting. A client can report a usable top-level message even when some data sources are unavailable by using optional fields and explicit uncertainty states:

- Unknown patch state uses `PatchState::Unknown`.
- Unknown scan freshness uses `ScanState::Unknown`.
- An unreadable or oversized update list is represented by `ListConfidence`.
- Missing timestamps, Defender facts, services, and history use `Option`.
- Platform-specific update details remain grouped under `windows` so their meaning is not confused with common fields.

## Invariants And Consumer Guidance

- `reportedAt` and installation or history timestamps are UTC values.
- `platform` identifies the interpretation of platform-specific fields.
- `windows` is required inside `UpdateState` because the current supported platform is Windows.
- `updates.confidence` must be evaluated before using `updates.items` for compliance decisions.
- `items: []` means an explicitly represented empty list, while `items: null` means no list was included.
- Optional metadata must remain optional at API boundaries; consumers should not substitute fabricated values for missing collector data.
- `rebootPending` and per-update `rebootRequired` answer different questions: the former describes current machine state, while the latter describes an individual update's installation consequence.
- `lastOsInstall` identifies the latest operating-system installation record, whereas `history` may contain multiple operations and results.

## Error And Degradation Model

This module contains no error-returning functions and no I/O. Error handling occurs in the readers and reporting services that construct it. The data model communicates degradation through typed values rather than exceptions:

| Condition | Contract representation |
| --- | --- |
| Update scan cannot establish a state | `scanState: UNKNOWN` |
| Patch status cannot be determined | `patchState: UNKNOWN` |
| Update source cannot be read | `updates.confidence: UNREADABLE` |
| Update source is too large to include | `updates.confidence: TOO_LARGE` |
| A metadata source is unavailable | Corresponding `Option` is absent |
| No historical installation is available | `lastOsInstall: null` |

This approach allows the report publisher to transmit partial but honest information and allows server-side consumers to distinguish unavailable data from a clean result.

## Extension Considerations

When extending the module:

1. Preserve the existing JSON naming policies unless a versioned contract explicitly requires a change.
2. Prefer adding optional fields for data that may not be available on every supported operating system.
3. Add explicit enum variants for new states rather than overloading `UNKNOWN` when consumers need to distinguish them.
4. Keep platform-specific fields grouped in platform-specific structures.
5. Update the corresponding reader, report construction, and consumer contracts together.
6. Treat changes to flattened `UpdateState` fields as top-level wire-format changes because they alter the serialized message shape.

## Source And Ownership

The implementation documented here is supplied by the upstream `openframe-oss-lib` artifact, version `v0.0.5` for the Rust client library in this repository's dependency graph. The source file is the authoritative reference for field types, derives, serde attributes, and imported Windows-domain types.
