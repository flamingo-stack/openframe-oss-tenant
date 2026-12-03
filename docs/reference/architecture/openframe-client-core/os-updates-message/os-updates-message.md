# Os Updates Message

## Overview

The Os Updates Message module defines the serialized message contract used by the OpenFrame client to report operating-system update inventory and update health. It is implemented in the `openframe_agent_lib` artifact and executed by this repository's OpenFrame client.

The module is a data-model layer rather than an update installer. It combines platform identity, operating-system metadata, update state, available update details, the most recent operating-system installation, and Windows-specific inventory into one timestamped payload. The current implementation supports Windows through the `OsPlatform::Windows` variant.

Source implementation: [message.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/os_updates/message.rs)

## Module Responsibilities

The Os Updates Message module is responsible for:

- Defining the top-level `MachineOsUpdatesMessage` payload.
- Representing whether patches are current, available, or unknown through `PatchState`.
- Describing the freshness of the operating-system update scan through `ScanState`.
- Communicating the confidence and availability of the update list through `ListConfidence` and `UpdateSet`.
- Carrying update-specific metadata such as KB articles, severity, CVEs, download size, and reboot requirements.
- Carrying Windows host facts, including edition, installation type, domain status, Defender facts, update services, and update history.
- Providing a stable JSON representation through Serde naming conventions.

It does not perform Windows Update scans, decide when an update should be installed, download packages, or reboot the machine. Those activities belong to the platform update readers, report generation, and publishing services that assemble and transmit this model.

## Architectural Position

The module sits at the boundary between platform-specific update collection and client-to-server reporting. Windows inventory types are imported from the platform OS-updates model, while this module adds the transport-oriented envelope and serialization shape.

```mermaid
flowchart LR
    Collector["Windows Update Collector"] --> Model["Os Updates Message"]
    Platform["Windows Platform Models"] --> Model
    Model --> Report["Os Updates Report"]
    Report --> Publisher["Os Updates Report Publisher"]
    Publisher --> Transport["Client Message Transport"]
```

The source file is part of the upstream OpenFrame OSS Library. In this repository, the corresponding client consumes the upstream `openframe_agent_lib` artifact. The repository's ecosystem metadata pins the Maven OpenFrame OSS Library dependencies to version `7.0.11` and identifies `openframe_agent_lib` as the client-side Rust dependency at version `v0.0.5`; the source link above identifies the exact implementation revision represented by this documentation input.

## Payload Structure

`MachineOsUpdatesMessage` is the root object. Its fields are divided into identity and state sections:

| Field | Type | Meaning |
| --- | --- | --- |
| `reportedAt` | UTC timestamp | Time at which the client produced the report. |
| `platform` | `OsPlatform` | Operating-system platform represented by the message. |
| `architecture` | Optional `Architecture` | Detected machine architecture when available. |
| `osVersion` | Optional string | Operating-system version. |
| `osBuild` | Optional string | Operating-system build identifier. |
| `osProductName` | Optional string | Product name reported by the operating system. |
| `osUpdateAuthorization` | `OsUpdateAuthorization` | Whether additional authorization is required for OS update operations. |
| `manageability` | `Manageability` | Whether the host is considered manageable for update operations. |
| State fields | Optional `UpdateState` | Update state fields flattened into the root JSON object when present. |

The `state` field is annotated with Serde `flatten`. Consequently, the fields of `UpdateState` are not nested under a `state` property in serialized JSON. They appear alongside the root identity fields when update state is available.

```mermaid
flowchart TD
    Root["Machine Os Updates Message"] --> Identity["Platform And OS Identity"]
    Root --> Authorization["Authorization And Manageability"]
    Root --> State["Flattened Update State"]
    State --> Patch["Patch State"]
    State --> Scan["Scan State"]
    State --> Updates["Update Set"]
    State --> Install["Last OS Install"]
    State --> Windows["Windows Details"]
```

## Serialization Contract

All structs use Serde's `camelCase` naming convention. For example, `reported_at` is serialized as `reportedAt`, `last_scan_at` as `lastScanAt`, and `kb_article_ids` as `kbArticleIds`.

All enum types in this module use `SCREAMING_SNAKE_CASE`. For example:

- `OsPlatform::Windows` becomes `WINDOWS`.
- `PatchState::UpdatesAvailable` becomes `UPDATES_AVAILABLE`.
- `ScanState::Unknown` becomes `UNKNOWN`.
- `ListConfidence::TooLarge` becomes `TOO_LARGE`.

Optional fields are represented as nullable or omitted according to the surrounding serialization configuration. The Rust model explicitly uses `Option` for data that may not be available, readable, or applicable. A consumer should therefore distinguish an absent value from an empty collection and from a negative state such as `UNKNOWN`.

## State Model

### Patch State

`PatchState` summarizes the host's patch posture:

- `UP_TO_DATE`: no applicable updates are reported.
- `UPDATES_AVAILABLE`: one or more applicable updates are reported.
- `UNKNOWN`: the client cannot determine the patch posture.

### Scan State

`ScanState` describes how current the source inventory is:

- `FRESH`: the scan is recent enough for normal use.
- `AGING`: the scan is becoming old but may still be useful.
- `STALE`: the scan is too old for strong freshness guarantees.
- `UNKNOWN`: scan freshness cannot be determined.

These dimensions are independent. A host may have a fresh scan whose patch state is unknown, or an old scan that reports updates available. Consumers should not infer one value from the other.

### List Confidence

`UpdateSet` contains a `confidence` value and an optional `items` list. `ListConfidence` qualifies how trustworthy the list is:

| Value | Interpretation |
| --- | --- |
| `CONFIRMED` | The client successfully read and assembled the update list. |
| `UNCONFIRMED` | The list may be incomplete or could not be fully validated. |
| `UNREADABLE` | The source could not be read reliably. |
| `TOO_LARGE` | The source exceeded a size or processing limit. |

`items` is optional because a useful state summary may exist even when a complete update list cannot be returned.

## Update Inventory

Each `UpdateItem` contains a stable `identifier`, a human-readable `displayName`, and a `WindowsUpdateDetails` object. Windows-specific details include:

- `kbArticleIds`: Microsoft Knowledge Base article identifiers.
- `msrcSeverity`: Microsoft Security Response Center severity, when supplied.
- `categories`: update categories.
- `cveIds`: associated Common Vulnerabilities and Exposures identifiers.
- `publishedAt`: publication timestamp, when available.
- `maxDownloadBytes`: maximum download size, when known.
- `isDownloaded`: whether the update is already downloaded.
- `rebootBehavior`: expected reboot behavior.
- `browseOnly`: whether the update is browse-only.
- `updateType`: Windows update type.
- `rebootRequired`: whether installation requires a reboot.
- `requiresExclusiveInstall`: whether the update requires an exclusive installation operation.
- `canRequestUserInput`: whether installation may require user interaction.
- `eulaAccepted`: whether the update's license agreement has been accepted.
- `autoSelectOnWebSites`: whether Windows Update web-site selection is enabled for the update.
- `isUninstallable`: whether the update can be removed after installation.

The model preserves source-system detail instead of reducing every update to a Boolean available/not-available result. This enables downstream policy, reporting, and UI layers to make decisions without re-querying the host.

```mermaid
flowchart TD
    Set["Update Set"] --> Confidence["List Confidence"]
    Set --> Items["Optional Update Items"]
    Items --> Item["Update Item"]
    Item --> Identity["Identifier And Display Name"]
    Item --> Details["Windows Update Details"]
    Details --> Security["Severity And CVE Data"]
    Details --> Install["Download And Install Flags"]
    Details --> Reboot["Reboot Requirements"]
```

## Windows Host Details

`WindowsDetails` records host-level facts that give update inventory operational context:

- `editionId`: Windows edition identifier.
- `displayVersion`: user-facing release version, when available.
- `installationType`: installation type reported by Windows.
- `productType`: Windows product type.
- `domainJoined`: optional domain-join status.
- `domainController`: whether the host is a domain controller.
- `clusterNode`: whether the host is a cluster node.
- `defender`: optional Windows Defender facts.
- `updateServices`: optional list of update services.
- `history`: optional update history entries.

`HistoryEntry` records an update identifier, revision, title, installation timestamp, operation, result code, and HRESULT. The imported `HistoryOperation` and `HistoryResult` values preserve Windows-specific history semantics without duplicating their definitions in this transport model.

`LastOsInstall` is intentionally separate from update history. It identifies the last operating-system installation using an identifier, display name, and installation timestamp. This allows consumers to distinguish a full OS installation event from ordinary update-history entries.

## Authorization And Manageability

`OsUpdateAuthorization` currently exposes `NOT_REQUIRED`, indicating that the message contract does not require a separate authorization step for the represented OS-update information or operation. The enum leaves room for additional authorization states in future versions.

`manageability` is imported from the Windows platform model and represents whether the host can be managed for OS-update purposes. It should be interpreted together with the Windows facts, reboot status, update services, and scan confidence rather than treated as a simple connectivity indicator.

## Data Flow

The normal reporting flow is conceptually:

```mermaid
sequenceDiagram
    participant Reader as Windows Inventory Reader
    participant Builder as Message Builder
    participant Report as OS Updates Report
    participant Publisher as Report Publisher
    participant Server as OpenFrame Server
    Reader->>Builder: Collect host and update facts
    Builder->>Builder: Populate MachineOsUpdatesMessage
    Builder->>Report: Provide serialized update state
    Report->>Publisher: Prepare client report
    Publisher->>Server: Publish OS update message
```

The module itself performs no I/O. Collection is performed by platform code, report construction is performed by the OS-updates reporting layer, and delivery is performed by the client transport and publishing services.

## Integration Boundaries

The surrounding client module tree identifies several related boundaries:

- The platform OS-updates readers supply Windows inventory and update facts.
- The OS-updates report layer converts collected facts into a report suitable for publication.
- The OS-updates report publisher sends that report to the OpenFrame service.
- The OS-updates report run manager schedules or coordinates periodic reporting.
- The OpenFrame client information and machine metadata services supply identity and runtime context used by broader client reporting.

Those modules are not duplicated here because this module is the shared message schema. When changing the schema, maintainers should verify the reader, report, publisher, and server-side contract together.

## Consumer Guidance

Consumers should follow these rules when processing the payload:

1. Use `platform` before interpreting platform-specific fields.
2. Treat optional OS identity and Windows detail fields as genuinely unavailable when absent.
3. Check `scanState` before presenting update inventory as current.
4. Check `updates.confidence` before treating `updates.items` as complete.
5. Use `patchState` for the summary posture and inspect individual `UpdateItem` values for remediation detail.
6. Treat `rebootPending` and each update's reboot flags as separate signals.
7. Preserve unknown enum values or reject them explicitly according to the consumer's forward-compatibility policy.
8. Avoid assuming that an empty or absent update list means the machine is up to date.

## Change Considerations

Changes to this module can affect serialized compatibility even when Rust field names remain unchanged. Before modifying it, review:

- Serde rename behavior for structs and enums.
- The effect of adding, removing, or changing `Option` fields.
- The flattened `UpdateState` layout.
- The server-side OS-update DTO and persistence model.
- Report generation and publisher behavior.
- Windows platform model compatibility for imported types.
- Payload size limits, especially for update lists and history entries.

Adding a new enum variant or field should be coordinated with all consumers. Removing or renaming a serialized field is a breaking contract change unless the receiving side explicitly supports migration.

## Summary

Os Updates Message is the transport schema for Windows operating-system update reporting in the OpenFrame client. It provides a timestamped, serializable representation of host identity, patch posture, scan freshness, update-list confidence, individual update metadata, Windows host facts, and installation history. Its primary design boundary is clear: platform readers collect facts, this module models them, reporting services package them, and publishers deliver them.
