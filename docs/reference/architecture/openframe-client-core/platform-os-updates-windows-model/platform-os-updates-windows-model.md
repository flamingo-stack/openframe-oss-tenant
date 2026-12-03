# Platform Os Updates Windows Model

The Platform Os Updates Windows Model module defines the serialized data contract and classification logic used to describe Windows Update inventory. It is implemented in the OpenFrame OSS Library's Rust client and consumed at runtime by this repository through the `openframe_agent_lib` artifact.

The module does not perform the Windows inventory read itself. Instead, it provides the types and deterministic helpers that represent results collected by the Windows update reader, classify updates, combine reboot evidence, and report whether the device can be managed.

**Source:** [Platform Os Updates Windows Model implementation](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/platform/os_updates/windows/model.rs)

## Purpose And Scope

Platform Os Updates Windows Model covers five related concerns:

1. **Inventory representation** — `WindowsInventory` groups system facts, applicable updates, scan dates, update history, reboot evidence, management signals, and optional security or storage facts.
2. **Windows Update normalization** — numeric Windows Update Agent codes become typed enums such as `UpdateType`, `RebootBehavior`, `HistoryOperation`, and `HistoryResult`.
3. **Update classification** — `WindowsUpdate::is_definition` and `WindowsUpdate::is_upgrade` identify special update classes from category IDs and KB identifiers.
4. **Reboot assessment** — `RebootPending::from_signals` combines operating-system signals and applicable-update metadata while preserving uncertainty when reads fail.
5. **Manageability reporting** — `Manageability` and `NotManageableReason` represent a successful or blocked Windows update-management assessment.

The companion Windows read and gate modules are separate concerns: the reader gathers the facts, while the gate interprets manageability. Platform Os Updates Windows Model is the shared model layer between those operations and the reporting or publishing services that consume their output.

## Architectural Position

The model sits between platform-specific collection code and higher-level operating-system update services. Collection code can construct typed values from registry, Windows Update Agent, service, domain, and security queries. Higher layers can serialize the resulting structures without depending on Windows API details.

```mermaid
flowchart LR
    Reader["Windows Inventory Reader"] --> Model["Platform Os Updates Windows Model"]
    Registry["Registry And Service Queries"] --> Reader
    Wua["Windows Update Agent Queries"] --> Reader
    Model --> Gate["Windows Manageability Gate"]
    Model --> Report["OS Updates Report And Publisher"]
    Model --> Json["Serialized Inventory Contract"]
    Gate --> Report
```

The implementation is published by the OpenFrame OSS Library as part of `openframe_agent_lib` version `v0.0.5`; this repository runs the client that assembles and uses that library.

## Inventory Structure

`WindowsInventory` is the top-level serialized record. All fields use camelCase JSON names through Serde. Most independently collected sections use `Reading<T>`, which is an alias for `Result<T, ReadError>`.

| Field | Type | Meaning |
| --- | --- | --- |
| `read_at` | `DateTime<Utc>` | UTC time at which the inventory read was recorded. |
| `read_duration_ms` | `u64` | Total inventory-read duration in milliseconds. |
| `system` | `Reading<SystemFacts>` | Windows identity, version, architecture, and installation facts. |
| `applicable` | `Reading<ApplicableSet>` | Updates currently returned by the applicability search. |
| `last_scan` | `Reading<ScanDates>` | Last successful search and installation timestamps. |
| `history` | `Reading<HistoryWindow>` | A bounded view of update installation and removal history. |
| `reboot` | `RebootSignals` | Individual reboot indicators and their read outcomes. |
| `reboot_pending` | `RebootPending` | Consolidated `YES`, `NO`, or `UNKNOWN` result. |
| `management` | `ManagementSignals` | Policy, enrollment, domain, management-agent, and service evidence. |
| `defender` | `Reading<Option<DefenderFacts>>` | Microsoft Defender facts when available and applicable. |
| `bitlocker` | `Reading<Option<BitLockerFacts>>` | BitLocker facts when available and applicable. |
| `write_filter` | `Reading<Option<WriteFilterFacts>>` | Write-filter state when available and applicable. |

A successful optional read is distinct from a failed read: `Ok(None)` means the fact is unavailable or not applicable, while `Err(ReadError)` means the collection step failed.

### Read Errors

`ReadError` is serialized with camelCase fields:

- `step` identifies the collection stage using a static string.
- `hresult` optionally carries the Windows HRESULT associated with the failure.
- `message` provides diagnostic context.

This shape allows one inventory to preserve partial results instead of failing the entire report because a single Windows subsystem could not be queried.

## System Facts And Platform Identity

`SystemFacts` describes the installed Windows product and the machine characteristics needed by update policy logic.

| Field | Meaning |
| --- | --- |
| `product_name` | Windows product name when available. |
| `edition_id` | Registry edition identifier. |
| `composition_edition_id` | Optional composition edition identifier. |
| `display_version` | Display version such as a feature-release label. |
| `release_id` | Legacy release identifier when present. |
| `current_build` | Current Windows build represented as text. |
| `ubr` | Optional update build revision. |
| `installation_type` | Installation type reported by Windows. |
| `product_type` | Product-type identifier; `LanmanNT` identifies a domain controller. |
| `native_architecture` | Typed architecture, if the registry value is recognized. |
| `cluster_node` | Whether the machine is identified as a cluster node. |

`SystemFacts::is_domain_controller` checks whether `product_type` equals the internal `LanmanNT` marker. `SystemFacts::os_name` derives a display name from `product_name` and `current_build`. If a product name begins with `Windows 10` but the parsed build is at least `22000`, it reports the name as `Windows 11` while preserving any suffix from the original product name. If parsing or the prefix test does not succeed, it returns the original product name.

`Architecture::from_registry` maps `AMD64` to `X86_64` and `ARM64` to `ARM64`. Other registry values return no architecture rather than being guessed.

## Applicable Updates

`ApplicableSet` records the outcome and duration of the applicability search and contains a vector of `WindowsUpdate` values. `search_succeeded` describes the search operation, while the enclosing `Reading<ApplicableSet>` describes whether the model could read that result at all.

`WindowsUpdate` represents one update returned by Windows Update Agent:

- Identity: `update_id`, `revision`, and `title`.
- References: KB article IDs and CVE IDs.
- Classification: MSRC severity, categories, and optional `UpdateType`.
- Deployment: deployment action, browse-only status, website auto-selection, EULA state, user-input requirement, uninstallability, and download state.
- Installation constraints: maximum download size, reboot behavior, exclusive-install requirement, and reboot-required state.
- Timing: last deployment change.

### Update Classification

`WindowsUpdate::is_definition` returns true when either of these conditions is met:

- A category has the internal definition-update category ID.
- Any KB article ID is `2267602` for Defender definitions or `4052623` for Defender platform updates.

`WindowsUpdate::is_upgrade` returns true when a category has the internal feature-upgrade category ID. Category matching is case-insensitive. The category IDs are implementation constants and are not exposed as part of the public model.

`UpdateCategory` preserves each category's ID, display name, and kind. `UpdateType::from_code` maps Windows codes `1` and `2` to `SOFTWARE` and `DRIVER`. Unknown codes return `None`, preserving forward compatibility with values not understood by this version of the client.

```mermaid
flowchart TD
    Update["Windows Update"] --> Category["Inspect Category IDs"]
    Update --> Kb["Inspect KB Article IDs"]
    Category --> DefinitionCategory{"Definition Category?"}
    Kb --> DefenderKb{"Defender KB?"}
    DefinitionCategory -->|"yes"| Definition["Definition Update"]
    DefenderKb -->|"yes"| Definition
    DefinitionCategory -->|"no"| UpgradeCategory{"Upgrade Category?"}
    DefenderKb -->|"no"| UpgradeCategory
    UpgradeCategory -->|"yes"| Upgrade["Feature Upgrade"]
    UpgradeCategory -->|"no"| Standard["Other Applicable Update"]
```

## Scan Dates And Update History

`ScanDates` contains optional timestamps for the last successful search and the last successful installation. Missing timestamps are represented as `None`, not as fabricated dates.

`HistoryWindow` describes a bounded history read:

- `total_count` is the count reported by the source.
- `scanned` is the number of entries examined.
- `dropped_definition_updates` records definition updates omitted from the returned history.
- `entries` contains the retained `HistoryEntry` values.

Each `HistoryEntry` includes an optional date, typed operation and result, raw HRESULT, update identity, revision, title, and client application ID. `HistoryOperation::from_code` maps `1` to `INSTALL` and `2` to `UNINSTALL`. `HistoryResult::from_code` maps `2`, `3`, `4`, and `5` to `SUCCEEDED`, `SUCCEEDED_WITH_ERRORS`, `FAILED`, and `ABORTED`, respectively. Unknown values become `None` so raw source data remains available without assigning an incorrect semantic meaning.

## Reboot Assessment

`RebootSignals` retains five independent readings:

- Windows Update Agent's reboot-required state.
- The Windows Update reboot-required registry key.
- Component-Based Servicing pending state.
- Component-Based Servicing reboot-in-progress state.
- The number of pending file-rename entries.

`RebootPending::from_signals` applies the following precedence:

1. Return `YES` if any applicable update explicitly requires a reboot.
2. Return `YES` if any of the four boolean operating-system signals is successfully read as true.
3. Return `NO` only when all four boolean operating-system signals are successfully read as false.
4. Otherwise return `UNKNOWN`.

The pending file-rename count is retained as diagnostic evidence but is not itself used by this consolidation method. A failed applicable-update read cannot force `YES`; it can only prevent a definitive `NO` when other signals are unavailable.

```mermaid
flowchart TD
    Start["Reboot Assessment"] --> Applicable["Check Applicable Updates"]
    Applicable --> UpdateWait{"Update Requires Reboot?"}
    UpdateWait -->|"yes"| Yes["YES"]
    UpdateWait -->|"no"| Signals["Check Four OS Boolean Signals"]
    Signals --> TrueSignal{"Any Signal True?"}
    TrueSignal -->|"yes"| Yes
    TrueSignal -->|"no"| AllFalse{"All Signals Read False?"}
    AllFalse -->|"yes"| No["NO"]
    AllFalse -->|"no"| Unknown["UNKNOWN"]
```

## Management Signals

`ManagementSignals` aggregates evidence that determines whether Windows updates can be managed safely. It does not itself select a final decision; that decision is represented by `Manageability` and can be produced by the Windows manageability gate.

The model captures:

- Windows Update policy registry values: `wu_policy`, `wu_au_policy`, and `wu_ux_settings`.
- Modern update policy settings and MDM update policies.
- MDM enrollment records, each represented by `MdmEnrollment` with provider ID, enrollment type, and enrollment state.
- Domain-join and Entra-join status.
- Configuration Manager client presence.
- Start types for relevant services.
- Registered update services, represented by `UpdateService`.

`RegValue` is an untagged serialized value that can be a number, text, list of texts, or raw bytes. `RegValues` is a sorted `BTreeMap` from registry value name to `RegValue`, which gives deterministic key ordering during serialization.

`UpdateService` identifies a registered update service and records whether it is managed, registered with Automatic Updates, and the default Automatic Updates service. These flags allow higher-level policy evaluation to distinguish an available service from the service Windows is actually using.

## Optional Security And Storage Facts

`DefenderFacts` captures Defender signature and engine versions, the signature update timestamp, passive-mode state, and service start configuration.

`BitLockerFacts` records a mount point, numeric protection status, and protector-type codes. `WriteFilterFacts` records both the current and next write-filter states. The latter is important for update management because a write filter can prevent changes from persisting across reboot.

All three fact groups are optional at the inventory level and wrapped in `Reading<Option<T>>`. This preserves the difference between not applicable, unavailable, and failed collection.

## Manageability Model

`Manageability` is a tagged enum serialized with a `state` field:

- `MANAGEABLE` indicates that no blocking condition was found.
- `NOT_MANAGEABLE` contains a `reasons` array of `NotManageableReason` values.

The possible blocking reasons are:

| Reason | Interpretation |
| --- | --- |
| `UNREADABLE` | Required Windows update facts could not be read reliably. |
| `UNSUPPORTED_EDITION` | The Windows edition is outside the supported policy scope. |
| `UNSUPPORTED_VERSION` | The Windows version is outside the supported policy scope. |
| `WRITE_FILTER` | A write filter may prevent update changes from persisting. |
| `WSUS` | Windows Server Update Services policy or configuration blocks supported management. |
| `GROUP_POLICY` | Group Policy controls conflict with client-managed updates. |
| `MDM` | MDM policy or enrollment prevents supported management. |
| `CONFIG_MGR` | Configuration Manager controls the update lifecycle. |
| `UPDATE_SERVICE_DISABLED` | Required update services are disabled. |
| `BITLOCKER_PRE_BOOT_INPUT` | BitLocker pre-boot interaction requires conditions the updater cannot satisfy. |

The enum derives equality traits, so callers can compare complete decisions and reason sets without interpreting serialized output.

## End-To-End Data Flow

The expected runtime flow is a partial-failure-tolerant pipeline. The reader gathers independent facts, the model normalizes source codes, the gate evaluates management constraints, and the OS updates reporting path publishes the resulting contract.

```mermaid
sequenceDiagram
    participant Reader as Windows Reader
    participant Model as Platform Os Updates Windows Model
    participant Gate as Manageability Gate
    participant Report as OS Updates Reporter
    Reader->>Model: Build system, update, history, and signal values
    Model->>Model: Normalize codes and classify updates
    Model->>Model: Derive reboot pending state
    Model->>Gate: Provide management signals and inventory facts
    Gate-->>Model: Return manageable state and blocking reasons
    Model->>Report: Provide serialized Windows inventory
    Report-->>Reader: Complete reporting cycle
```

## Serialization Contract

Most structs use `#[serde(rename_all = "camelCase")]`, so Rust field names such as `read_at`, `read_duration_ms`, and `reboot_pending` serialize as `readAt`, `readDurationMs`, and `rebootPending`. Typed enums generally serialize as screaming snake case, such as `X86_64`, `MAY_REQUIRE`, `SUCCEEDED_WITH_ERRORS`, and `NOT_MANAGEABLE`.

`Manageability` is internally tagged with `state`, while `RegValue` is untagged. Consumers should therefore inspect the JSON shape according to the field type rather than expecting every enum or value variant to carry an explicit discriminator.

`BitLockerFacts` and `WriteFilterFacts` derive both `Serialize` and `Deserialize`, enabling them to be persisted or reconstructed as well as emitted. The remaining model types primarily derive `Serialize`, reflecting their role as inventory and reporting output.

## Error And Compatibility Behavior

The model favors explicit unknown values over unsafe assumptions:

- Unknown numeric codes map to `None`.
- Unknown architecture strings map to `None`.
- Failed reads remain attached to their specific inventory section.
- Missing optional Windows values remain optional.
- Reboot status becomes `UNKNOWN` unless the available evidence supports a definitive answer.
- Classification checks use stable category and KB identifiers rather than relying only on display titles.

This behavior is important for Windows versions, update providers, and policy configurations that may introduce values newer than the client understands.

## Maintenance Considerations

When extending this module:

1. Preserve the serialized naming conventions because downstream reports depend on camelCase fields and enum spellings.
2. Add explicit mappings for newly supported Windows numeric codes instead of assigning a fallback meaning.
3. Keep independent reads wrapped in `Reading<T>` when a partial inventory is preferable to total failure.
4. Update classification constants only when the corresponding Windows Update category or KB semantics are verified.
5. Preserve `UNKNOWN` reboot outcomes when evidence is incomplete; treating an unreadable signal as false can cause unsafe automation.
6. Keep manageability reasons specific so operators can distinguish policy conflicts from unsupported platforms or collection failures.

## Summary

Platform Os Updates Windows Model is the typed contract at the center of Windows update inventory. It combines system identity, applicable updates, scan and history data, reboot evidence, management controls, Defender, BitLocker, and write-filter facts into a serializable record. Its conversion and classification helpers isolate Windows-specific codes and identifiers, while its explicit error and unknown states allow the client and higher-level reporting services to operate safely across partial reads and evolving Windows environments.
