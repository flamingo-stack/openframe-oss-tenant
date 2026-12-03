# Platform Os Updates Windows Model

The Platform Os Updates Windows Model module defines the typed inventory model used by the Windows operating-system update pipeline in the OpenFrame client. It represents Windows system facts, applicable updates, update history, reboot evidence, management signals, security posture, and write-filter state in serializable Rust data structures.

The module is implemented in the OpenFrame OSS Library and consumed at runtime by this repository's `openframe-client` through the `openframe_agent_lib` artifact. The source version represented here is [model.rs in OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/platform/os_updates/windows/model.rs).

## Purpose and Scope

Platform Os Updates Windows Model is a data and classification layer rather than an inventory reader. It provides the structures that a Windows reader can populate and the downstream reporting and policy code can serialize, inspect, and classify.

Its responsibilities are to:

- Represent a complete Windows update inventory through `WindowsInventory`.
- Preserve partial-read failures with the generic `Reading<T>` and `ReadError` types.
- Model applicable Windows updates and classify definition updates and operating-system upgrades.
- Normalize Windows registry architecture and Windows Update numeric codes into typed enums.
- Combine Windows Update Agent, registry, component-based servicing, and pending-file evidence into a reboot status.
- Capture Windows Update policy, MDM, domain, Entra, Configuration Manager, service, Defender, BitLocker, and write-filter signals.
- Express whether the device is manageable and, when it is not, retain explicit reasons.

The module does not itself query Windows Update, the registry, services, BitLocker, Defender, or management providers. Those acquisition operations belong to the surrounding Windows update reader and gate components. This module defines the stable model and the pure classification helpers used after acquisition.

## Architectural Position

The module sits between platform-specific Windows inventory collection and the client services that publish operating-system update information. The reader supplies raw observations, this model normalizes them, and the reporting path consumes the resulting inventory.

```mermaid
flowchart LR
    Reader["Windows Inventory Reader"] --> Model["Platform Os Updates Windows Model"]
    Registry["Windows Registry"] --> Reader
    Wua["Windows Update Agent"] --> Reader
    Services["Windows Services"] --> Reader
    Security["Defender and BitLocker"] --> Reader
    Model --> Gate["Windows Manageability Gate"]
    Model --> Report["Operating-System Update Report"]
    Report --> Publisher["Operating-System Update Publisher"]
```

The model is part of the `openframe-client-core` client library supplied by OpenFrame OSS Library. In this repository, the relevant runtime boundary is the client process that gathers Windows state and publishes an operating-system update message to the OpenFrame platform.

## Inventory Composition

`WindowsInventory` is the top-level serialized document. Its fields deliberately distinguish between observations that may fail independently and signals that are always represented as a structured value.

| Field | Type | Meaning |
| --- | --- | --- |
| `readAt` | timestamp | UTC time at which collection completed or was recorded. |
| `readDurationMs` | unsigned integer | Duration of the inventory read in milliseconds. |
| `system` | `Reading<SystemFacts>` | Windows identity, version, architecture, and machine-role facts. |
| `applicable` | `Reading<ApplicableSet>` | Updates currently returned by the Windows Update search. |
| `lastScan` | `Reading<ScanDates>` | Last successful search and installation timestamps. |
| `history` | `Reading<HistoryWindow>` | A bounded view of update installation and removal history. |
| `reboot` | `RebootSignals` | Individual reboot evidence sources, each with its own read result. |
| `rebootPending` | `RebootPending` | Consolidated `YES`, `NO`, or `UNKNOWN` result. |
| `management` | `ManagementSignals` | Policy, enrollment, domain, service, and management-provider evidence. |
| `defender` | `Reading<Option<DefenderFacts>>` | Defender facts when available, absent when not applicable, or failed when unreadable. |
| `bitlocker` | `Reading<Option<BitLockerFacts>>` | BitLocker facts when available. |
| `writeFilter` | `Reading<Option<WriteFilterFacts>>` | Embedded write-filter state when available. |

### Partial Reads and Errors

`Reading<T>` is an alias for `Result<T, ReadError>`. A `ReadError` contains:

- `step`, a static identifier for the collection step that failed.
- `hresult`, an optional Windows HRESULT associated with the failure.
- `message`, a human-readable explanation.

This design allows one unavailable Windows subsystem to be reported without discarding the rest of the inventory. For example, a device may have valid system and applicable-update data even if Defender facts cannot be read.

All public structures use Serde serialization. Struct fields use camelCase JSON names, while enum values generally use `SCREAMING_SNAKE_CASE`. `RegValue` is untagged so registry values retain their primitive representation without an additional discriminator.

## System Facts and Operating-System Identity

`SystemFacts` describes the installed Windows product and the machine characteristics relevant to update policy:

- `productName`, `editionId`, and `compositionEditionId` identify the Windows product and edition.
- `displayVersion` and `releaseId` provide user-facing and legacy release identifiers.
- `currentBuild` and `ubr` identify the installed build and update build revision.
- `installationType` and `productType` describe the installation and product role.
- `nativeArchitecture` is an `Architecture` value when the registry architecture is recognized.
- `clusterNode` identifies a clustered installation.

`isDomainController` checks whether `productType` equals the Windows `LanmanNT` domain-controller marker.

`osName` returns the product name, with one compatibility normalization: a product name beginning with `Windows 10` is reported as Windows 11 when the parsed build is at least `22000`. If the build cannot be parsed, the original product name is retained. If `productName` is absent, the function returns no name.

`Architecture::from_registry` maps the Windows registry values `AMD64` and `ARM64` to `X86_64` and `ARM64`. Unknown values are rejected rather than guessed.

## Applicable Updates

`ApplicableSet` contains the result of an update search:

- `searchSucceeded` records whether the search completed successfully.
- `searchDurationMs` records search duration.
- `updates` contains the normalized `WindowsUpdate` entries returned by the search.

Each `WindowsUpdate` preserves identity, classification, installation behavior, and security metadata:

| Group | Fields |
| --- | --- |
| Identity | `updateId`, `revision`, `title`, `kbArticleIds` |
| Classification | `msrcSeverity`, `categories`, `updateType`, `deploymentAction` |
| Selection and interaction | `browseOnly`, `autoSelectOnWebSites`, `eulaAccepted`, `canRequestUserInput` |
| Installation | `isUninstallable`, `isDownloaded`, `maxDownloadBytes`, `requiresExclusiveInstall` |
| Restart behavior | `rebootBehavior`, `rebootRequired` |
| Timing and security | `lastDeploymentChange`, `cveIds` |

`UpdateType::from_code` maps Windows numeric update types `1` and `2` to `SOFTWARE` and `DRIVER`. `RebootBehavior::from_code` maps `0`, `1`, and `2` to `NEVER`, `ALWAYS`, and `MAY_REQUIRE`. Unknown codes become `None`, preserving forward compatibility.

### Update Classification

`WindowsUpdate::isDefinition` checks both the category identifier for definition updates and the known Defender definition and Defender platform KB identifiers. This avoids relying on only one classification source. `WindowsUpdate::isUpgrade` checks the Windows upgrade category identifier.

The model defines these known identifiers:

- Defender definitions KB `2267602`.
- Defender platform KB `4052623`.
- Malicious Software Removal Tool KB `890830`.
- Definition-update category `e0789628-ce08-4437-be74-2495b842f43b`.
- Upgrade category `3689bdc8-b205-4af4-8d4a-a63924c5e9d5`.

Category matching is case-insensitive. The malicious software removal KB is exposed as a known constant but is not used by `isDefinition` in this model implementation.

```mermaid
flowchart TD
    Update["Windows Update"] --> Category["Inspect Category Identifiers"]
    Update --> Kb["Inspect KB Article Identifiers"]
    Category --> DefinitionCategory{{"Definition Category?"}}
    Kb --> DefenderKb{{"Known Defender KB?"}}
    DefinitionCategory -->|"yes"| Definition["Definition Update"]
    DefenderKb -->|"yes"| Definition
    DefinitionCategory -->|"no"| Other["Other Update"]
    DefenderKb -->|"no"| Other
    Category --> Upgrade{{"Upgrade Category?"}}
    Upgrade -->|"yes"| FeatureUpgrade["Operating-System Upgrade"]
```

## Update History

`HistoryWindow` represents a bounded history read rather than assuming that all Windows Update history is available. It contains:

- `totalCount`, the total count reported by the update source.
- `scanned`, the number of entries examined.
- `droppedDefinitionUpdates`, the number of definition updates omitted from the returned window.
- `entries`, the retained `HistoryEntry` values.

A `HistoryEntry` stores the optional date, operation, result, HRESULT, update identity, revision, title, and originating client application identifier. `HistoryOperation::from_code` maps `1` to installation and `2` to uninstallation. `HistoryResult::from_code` maps `2`, `3`, `4`, and `5` to succeeded, succeeded with errors, failed, and aborted. Unknown numeric values remain absent.

## Reboot Determination

`RebootSignals` preserves five independent evidence sources:

- Windows Update Agent reports that a reboot is required.
- The Windows Update reboot-required registry key is present.
- Component-Based Servicing reports a reboot pending.
- Component-Based Servicing reports a reboot in progress.
- Pending file rename entries exist.

`RebootPending::fromSignals` combines the first four boolean sources with applicable-update metadata. It returns `YES` when an applicable update explicitly requires a reboot or any of the four operating-system signals is `true`. It returns `NO` only when all four operating-system signals were successfully read and all are `false`. Otherwise it returns `UNKNOWN`.

Pending file rename entries are retained as evidence but are not included in the positive or negative decision in this implementation. This distinction is important when interpreting a serialized inventory: a nonzero pending-file count does not alone produce `YES`.

```mermaid
flowchart TD
    Applicable["Applicable Updates"] --> Required{{"Update Requires Reboot?"}}
    Wua["WUA Signal"] --> Signals["Reboot Evidence"]
    WuKey["WU Registry Signal"] --> Signals
    CbsPending["CBS Pending Signal"] --> Signals
    CbsProgress["CBS In-Progress Signal"] --> Signals
    Required -->|"yes"| Yes["YES"]
    Signals --> AnyTrue{{"Any Signal True?"}}
    AnyTrue -->|"yes"| Yes
    Signals --> AllFalse{{"All Four Signals Read False?"}}
    AllFalse -->|"yes"| No["NO"]
    AllFalse -->|"no"| Unknown["UNKNOWN"]
```

## Management and Security Signals

`ManagementSignals` records the evidence needed to decide whether Windows updates can be managed by the client:

- `wuPolicy`, `wuAuPolicy`, and `wuUxSettings` contain Windows Update policy registry values.
- `updatePolicySettings` and `mdmUpdatePolicies` contain newer policy sources.
- `mdmEnrollments` lists MDM provider identifiers and optional enrollment and state codes.
- `domainJoined` and `entraJoined` identify directory-management relationships.
- `configMgrClient` identifies Configuration Manager participation.
- `serviceStartTypes` records configured start types for relevant update services.
- `updateServices` describes registered update services and their Windows Update Agent roles.

`RegValue` supports unsigned numbers, one string, a list of strings, and raw bytes. `RegValues` is a sorted map from registry-value name to value, which gives serialized registry observations deterministic key ordering.

`UpdateService` distinguishes whether a service is managed, registered with Automatic Updates, and the default Automatic Updates service. These properties allow policy code to distinguish a normal Windows Update configuration from WSUS or another managed update source.

Security and persistence facts are modeled independently:

- `DefenderFacts` contains signature and engine versions, signature update time, passive-mode state, and service start configuration.
- `BitLockerFacts` contains the mount point, protection status, and protector type codes.
- `WriteFilterFacts` records whether the write filter is currently enabled and whether it will be enabled after restart.

Each optional subsystem is represented as `Reading<Option<T>>`, allowing the result to distinguish unavailable, readable-but-not-applicable, and present states.

## Manageability Model

`Manageability` is the final manageability classification:

- `Manageable` indicates that no blocking reason was recorded.
- `NotManageable` contains one or more `NotManageableReason` values.

The reason enum identifies specific blockers:

| Reason | Interpretation |
| --- | --- |
| `UNREADABLE` | Required Windows inventory could not be read. |
| `UNSUPPORTED_EDITION` | The Windows edition is outside the supported set. |
| `UNSUPPORTED_VERSION` | The Windows version is outside the supported set. |
| `WRITE_FILTER` | A write filter can prevent update persistence. |
| `WSUS` | Windows Server Update Services policy or service configuration controls updates. |
| `GROUP_POLICY` | Group Policy controls update behavior in a conflicting way. |
| `MDM` | MDM policy or enrollment prevents direct management. |
| `CONFIG_MGR` | Configuration Manager controls update behavior. |
| `UPDATE_SERVICE_DISABLED` | A required update service is disabled. |
| `BITLOCKER_PRE_BOOT_INPUT` | BitLocker pre-boot input creates an unattended-update constraint. |

`ManagementSignals` is the evidence collection, while `Manageability` is the decision result. Keeping these separate allows diagnostics and reporting to explain why a device was classified as not manageable.

## Data Flow

```mermaid
sequenceDiagram
    participant Reader as Windows Reader
    participant Model as Platform Os Updates Windows Model
    participant Gate as Manageability Gate
    participant Report as Update Reporter

    Reader->>Model: Build system and update facts
    Reader->>Model: Preserve subsystem failures as ReadError
    Model->>Model: Classify update types and categories
    Model->>Model: Derive reboot pending state
    Model->>Gate: Provide management signals
    Gate-->>Model: Return manageability decision
    Model->>Report: Provide Windows inventory
    Report->>Report: Serialize operating-system update message
```

## Serialization and Compatibility

The model is designed for transport across the client reporting boundary:

- Struct fields serialize in camelCase, such as `readAt`, `rebootPending`, and `mdmEnrollments`.
- Enum values serialize in uppercase names such as `SOFTWARE`, `MAY_REQUIRE`, and `NOT_MANAGEABLE`.
- `Manageability` uses a tagged representation with a `state` field. A not-manageable value also carries a `reasons` array.
- Optional fields remain optional when Windows does not expose a value or when a numeric code is unknown.
- Read failures carry structured diagnostics instead of being flattened into an empty value.

The model uses `Serialize` broadly and adds `Deserialize` to `BitLockerFacts` and `WriteFilterFacts`, indicating that those facts may also be restored or consumed from serialized state in addition to being reported.

## Operational Considerations

When diagnosing a Windows update report, inspect the data in this order:

1. Check `system` to confirm that the product, build, edition, architecture, and domain-controller status were read correctly.
2. Check `applicable` and its `searchSucceeded` value before interpreting an empty update list.
3. Check `rebootPending` together with the individual `reboot` readings to distinguish `NO` from `UNKNOWN`.
4. Check `management` for policy, enrollment, directory, service, and Configuration Manager evidence.
5. Check `defender`, `bitlocker`, and `writeFilter` for security or persistence constraints.
6. Use `history.scanned` and `history.droppedDefinitionUpdates` to determine whether the returned history is complete enough for the intended view.
7. Treat unknown numeric codes and failed readings as compatibility or environment signals, not as affirmative absence.

## Relationship to Adjacent Components

The surrounding OpenFrame client components use this model in distinct roles:

- The Windows update reader collects platform observations and populates `WindowsInventory`.
- The Windows manageability gate evaluates `ManagementSignals` and related facts before allowing update operations.
- The operating-system update report converts inventory into the client message contract.
- The report publisher sends the resulting update state to the platform.

Those components are separate from this module. Platform Os Updates Windows Model should remain focused on representation, normalization, and deterministic classification rather than acquiring external state or performing update operations.

## Testing Surface

The source includes a dedicated `model_tests.rs` test module. The most important behaviors to preserve in tests are:

- Windows 10 to Windows 11 name normalization at build `22000`.
- Registry architecture conversion and rejection of unknown architecture names.
- Numeric conversion for update types, reboot behavior, history operations, and history results.
- Definition and upgrade classification by category and KB identifiers.
- Reboot aggregation for positive, negative, and indeterminate evidence.
- Serialization shape for camelCase fields, uppercase enum values, and tagged manageability states.
- Preservation of independent read failures in a partially populated inventory.

## Source and Version Context

This documentation describes the Rust source supplied by OpenFrame OSS Library at the source revision linked near the beginning of this document. In this repository, the client consumes the `openframe_agent_lib` artifact from OpenFrame OSS Library. The repository ecosystem records that the corresponding upstream library dependency is pinned to version `v0.0.5` for the Cargo client artifact.
