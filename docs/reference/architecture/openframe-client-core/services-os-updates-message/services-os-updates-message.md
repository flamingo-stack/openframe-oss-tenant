# Services Os Updates Message

## Overview

The Services Os Updates Message module defines the serialized report exchanged by the OpenFrame client when it publishes operating-system update information. It is implemented in the OpenFrame OSS Library and run by this repository's `openframe-client` through the `openframe_agent_lib` artifact.

The module is a data-contract layer rather than an update installer. It combines platform identity, operating-system facts, update scan status, patch status, pending-reboot information, the most recent operating-system installation, Windows-specific inventory, and an optional list of applicable updates into one message. All structures derive from Serde serialization and use camel-case property names on the wire unless an enum is explicitly configured for screaming snake case.

Source implementation: [OpenFrame OSS Library message.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/os_updates/message.rs).

## Role In The Client

The module sits between operating-system inventory collection and message publication. The surrounding operating-system update services gather local facts, construct the model defined here, and pass it to the client messaging or reporting pipeline. This module does not perform scanning, install patches, query Windows Update, or open a network connection.

At the current contract boundary, `OsPlatform` contains Windows as its supported platform. The message nevertheless keeps platform-neutral top-level fields, such as operating-system version and patch state, while placing Windows-specific information under `windows` fields.

```mermaid
flowchart LR
    Inventory["Operating-System Inventory"] --> Model["Services Os Updates Message Models"]
    Model --> Serialize["Serde Serialization"]
    Serialize --> Publish["Client Message Publisher"]
    Publish --> Backend["OpenFrame Backend"]
    Windows["Windows Update APIs"] --> Inventory
```

## Architecture

The model has one root object and two nested branches:

- `MachineOsUpdatesMessage` is the envelope and identifies when and for which platform the report was produced.
- `UpdateState` is flattened into the envelope when present. Its fields therefore appear alongside the envelope fields in serialized output rather than under a separate `state` object.
- `UpdateSet` describes the reliability of the update list and optionally carries individual updates.
- `WindowsDetails` contains operating-system installation facts, security-management signals, update services, and update history.
- `UpdateItem` and `WindowsUpdateDetails` describe one applicable or reported Windows update.

```mermaid
flowchart TD
    Message["Machine Os Updates Message"] --> Identity["Platform And Operating-System Identity"]
    Message --> Authorization["Operating-System Update Authorization"]
    Message --> State["Flattened Update State"]
    State --> Status["Patch, Scan, And Reboot Status"]
    State --> Updates["Update Set"]
    State --> Install["Last Operating-System Install"]
    State --> Windows["Windows Details"]
    Updates --> Items["Update Items"]
    Items --> Details["Windows Update Details"]
    Windows --> History["Update History"]
```

## Message Envelope

`MachineOsUpdatesMessage` is the top-level serialized structure. Its fields are:

| Field | Type | Meaning |
| --- | --- | --- |
| `reportedAt` | UTC timestamp | Time at which the client produced the report. |
| `platform` | `OsPlatform` | Operating-system platform represented by the report. The current value is Windows. |
| `architecture` | Optional `Architecture` | Hardware or operating-system architecture when it can be determined. |
| `osVersion` | Optional string | Human-readable operating-system version. |
| `osBuild` | Optional string | Operating-system build identifier. |
| `osProductName` | Optional string | Product name reported by the operating system. |
| `osUpdateAuthorization` | `OsUpdateAuthorization` | Whether special authorization is required to manage updates. The current value is `NOT_REQUIRED`. |
| `manageability` | `Manageability` | Whether the device is manageable for the relevant update operation and, when not manageable, the applicable reason. |
| Flattened update-state fields | Optional `UpdateState` | Patch, scan, update-list, installation, and Windows details. These fields are emitted at the message level when state exists. |

The envelope uses `camelCase` field names. Optional values allow collection to distinguish unavailable facts from empty or negative facts. For example, an absent `architecture` is different from a known architecture, and an absent update state is different from a known state with no applicable updates.

## Update State

`UpdateState` captures the result of the latest update assessment:

| Field | Type | Meaning |
| --- | --- | --- |
| `rebootPending` | `RebootPending` | Whether the machine requires a restart before or after update activity. |
| `patchState` | `PatchState` | Aggregate patch status. |
| `scanState` | `ScanState` | Freshness of the update scan. |
| `lastScanAt` | Optional UTC timestamp | Time of the latest known scan. |
| `updates` | `UpdateSet` | Confidence and contents of the update list. |
| `lastOsInstall` | Optional `LastOsInstall` | Most recently installed operating-system update or installation record. |
| `windows` | `WindowsDetails` | Windows inventory and update-management facts. |

### Patch State

`PatchState` communicates the aggregate conclusion of the assessment:

- `UP_TO_DATE` means no applicable updates were identified.
- `UPDATES_AVAILABLE` means one or more updates are available.
- `UNKNOWN` means the client could not establish the patch state.

### Scan State

`ScanState` communicates how current the evidence is:

- `FRESH` indicates a current scan.
- `AGING` indicates that the scan is becoming old but remains usable.
- `STALE` indicates that the scan should no longer be treated as current.
- `UNKNOWN` indicates that scan freshness is unavailable.

These two dimensions are intentionally separate. A device can have a known patch result whose scan is no longer fresh, or an unknown patch result because the scan could not be completed.

## Update List And Confidence

`UpdateSet` contains a `confidence` value and an optional `items` collection. `ListConfidence` prevents consumers from interpreting every missing or incomplete list as proof that no updates exist:

| Confidence | Interpretation |
| --- | --- |
| `CONFIRMED` | The client obtained a reliable update list. |
| `UNCONFIRMED` | The list exists but has limitations or could not be fully validated. |
| `UNREADABLE` | The update source could not be read. |
| `TOO_LARGE` | The result exceeded the supported collection or transport size. |

An `items` value of `None` is therefore meaningful in combination with `confidence`. Consumers should use the confidence value before deciding whether an empty or absent list represents an up-to-date device.

Each `UpdateItem` contains a stable `identifier`, a human-readable `displayName`, and Windows-specific metadata in `windows`.

## Windows Update Details

`WindowsUpdateDetails` describes update applicability and installation characteristics:

| Field | Type | Meaning |
| --- | --- | --- |
| `kbArticleIds` | List of strings | Microsoft Knowledge Base article identifiers. |
| `msrcSeverity` | Optional string | Microsoft Security Response Center severity when supplied. |
| `categories` | List of `UpdateCategory` | Windows update categories associated with the item. |
| `cveIds` | List of strings | CVE identifiers associated with the update. |
| `publishedAt` | Optional UTC timestamp | Publication time known to the update source. |
| `maxDownloadBytes` | Optional unsigned integer | Maximum expected download size. |
| `isDownloaded` | Boolean | Whether the update payload is already downloaded. |
| `rebootBehavior` | Optional `RebootBehavior` | Reboot behavior associated with the update. |
| `browseOnly` | Boolean | Whether the item is informational or browse-only rather than normally selected. |
| `updateType` | Optional `UpdateType` | Windows update type when available. |
| `rebootRequired` | Boolean | Whether installing the item requires a reboot. |
| `requiresExclusiveInstall` | Boolean | Whether the update must be installed without other updates. |
| `canRequestUserInput` | Boolean | Whether installation may require user interaction. |
| `eulaAccepted` | Boolean | Whether the applicable license agreement has been accepted. |
| `autoSelectOnWebSites` | Boolean | Whether the source normally selects the item automatically. |
| `isUninstallable` | Boolean | Whether the update can be removed after installation. |

The model preserves both descriptive metadata and operational constraints. This allows backend consumers to prioritize updates, explain why a reboot is needed, and avoid treating informational or interactive updates as ordinary unattended work.

## Windows Inventory And History

`WindowsDetails` provides context needed to interpret update status:

- `editionId` identifies the Windows edition.
- `displayVersion` carries the friendly release version when available.
- `installationType` and `productType` describe the installation and product classifications.
- `domainJoined` reports domain membership when it can be determined.
- `domainController` identifies domain-controller status.
- `clusterNode` identifies cluster participation.
- `defender` optionally carries Defender facts.
- `updateServices` optionally lists the update services discovered on the machine.
- `history` optionally contains recent update-history entries.

Each `HistoryEntry` records an `updateId`, `revision`, title, installation timestamp, `HistoryOperation`, `HistoryResult`, and numeric `hresult`. The operation and result enums preserve the source system's distinction between an attempted operation and its outcome, while the HRESULT keeps the original diagnostic value available for troubleshooting.

`LastOsInstall` is a compact summary containing the installed item's identifier, display name, and installation timestamp. It complements, rather than replaces, the potentially larger history list.

## Serialization Contract

All structures derive `Serialize`. Struct fields use camel-case names, such as `reportedAt`, `patchState`, and `kbArticleIds`. Enum variants use screaming snake case, such as `UP_TO_DATE`, `UPDATES_AVAILABLE`, `FRESH`, and `NOT_REQUIRED`.

The state field on `MachineOsUpdatesMessage` uses Serde flattening. Conceptually, a message is organized as follows:

```json
{
  "reportedAt": "2026-01-01T12:00:00Z",
  "platform": "WINDOWS",
  "architecture": "X64",
  "osVersion": "10.0",
  "osBuild": "example-build",
  "osProductName": "Example Windows",
  "osUpdateAuthorization": "NOT_REQUIRED",
  "manageability": "MANAGEABLE",
  "patchState": "UPDATES_AVAILABLE",
  "scanState": "FRESH",
  "lastScanAt": "2026-01-01T11:55:00Z",
  "updates": {
    "confidence": "CONFIRMED",
    "items": []
  },
  "lastOsInstall": null,
  "windows": {
    "editionId": "Professional",
    "displayVersion": "Example",
    "installationType": "CLIENT",
    "productType": "WORKSTATION",
    "domainJoined": false,
    "domainController": false,
    "clusterNode": false,
    "defender": null,
    "updateServices": [],
    "history": []
  }
}
```

The values in this example illustrate the wire shape only. They are not defaults established by this module, and the concrete enum vocabulary for imported Windows types is defined by the platform operating-system update model.

## Reporting Flow

The normal reporting flow separates collection, model assembly, and publication. The message module owns the middle step and provides the stable schema consumed by the other steps.

```mermaid
sequenceDiagram
    participant Reader as "Operating-System Reader"
    participant Builder as "Message Builder"
    participant Serializer as "Serde Serializer"
    participant Publisher as "Update Report Publisher"
    Reader->>Builder: "Collect Windows facts and update results"
    Builder->>Builder: "Assemble envelope and optional update state"
    Builder->>Serializer: "Serialize camel-case message"
    Serializer-->>Publisher: "Serialized update report"
    Publisher->>Publisher: "Publish through client messaging pipeline"
```

## Design Considerations

### Optionality And Uncertainty

Optional fields and confidence states are part of the contract's semantics. A missing value can mean that a platform API did not expose the fact, that collection failed, or that the fact does not apply. Consumers should not silently convert missing values into negative assertions.

### Platform Extension

The top-level platform enum currently supports Windows. Adding another platform would require a deliberate schema change and a corresponding platform-specific detail model. Windows-only properties should remain under Windows-specific structures rather than being added to the common envelope.

### Size And Transport Safety

Update lists can become large, which is why `ListConfidence::TooLarge` exists. Producers can report that the list was not safely retained without pretending that no updates were available. Consumers should preserve this distinction in dashboards, compliance logic, and remediation decisions.

### Separation Of Concerns

The module contains serializable types only. Authorization decisions, manageability evaluation, Windows API access, scan scheduling, update installation, retries, and publication belong to surrounding client services. Keeping those responsibilities outside the message model makes the serialized contract reusable for periodic reports and other client workflows.

## Dependencies And Ownership

The implementation directly imports:

- Chrono for UTC timestamps.
- Serde for serialization.
- Windows operating-system update types from the client platform update model, including architecture, Defender facts, history operation and result, manageability, reboot behavior, reboot state, update categories, update services, and update types.

At runtime, this module is supplied by the OpenFrame OSS Library artifact `openframe_agent_lib`, pinned in this repository's ecosystem metadata at version `v0.0.5`. The corresponding client package is consumed by the OpenFrame client service published from this repository.

## Maintenance Guidance

When changing this contract:

1. Preserve the distinction between unknown, unavailable, empty, and negative values.
2. Treat field and enum serialization names as an external API.
3. Update producers and consumers together when adding or renaming fields.
4. Consider payload growth before expanding `UpdateItem` or history data.
5. Keep platform-specific fields inside platform-specific structures.
6. Validate compatibility with the OpenFrame backend update-report ingestion path.

The authoritative implementation and source-level definitions remain in the linked OpenFrame OSS Library file.
