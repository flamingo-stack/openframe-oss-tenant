# Platform Os Updates Windows Model

## Overview

The Platform Os Updates Windows Model module defines the Windows operating-system update inventory schema used by the OpenFrame client. It is implemented in the OpenFrame OSS Library and assembled into the client runtime consumed by OpenFrame OSS Tenant through the `openframe_agent_lib` artifact.

The module does not perform the Windows update scan itself. Instead, it provides the typed data model, wire-format serialization, code-to-enum conversions, classification helpers, and derived decisions needed by the Windows inventory reader and OS-update reporting services.

The model covers:

- Windows system identity and architecture.
- Applicable updates and their metadata.
- Windows Update search and installation history.
- Reboot-required detection from several independent signals.
- Windows Update management and enrollment signals.
- Microsoft Defender, BitLocker, and write-filter facts.
- Manageability classification and explicit reasons why a device cannot be managed.
- Partial-read errors that preserve the failing step and Windows error information.

## Source And Runtime Context

The implementation is provided by the OpenFrame OSS Library at version 7.0.11 for the Java-side library set and as the `openframe_agent_lib` Cargo artifact at version `v0.0.5` in the repository ecosystem. The source file documented here is [`model.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/platform/os_updates/windows/model.rs).

Within the client module tree, the model is adjacent to the Windows inventory reader and manageability gate:

- `platform-os-updates-windows-read` reads Windows state and populates `WindowsInventory`.
- `platform-os-updates-windows-gate` evaluates management signals and produces a manageability decision.
- `platform-os-updates` exposes the platform-level OS-update read operation.
- `services-os-updates-message` maps collected inventory into the client-to-platform reporting message.
- `services-os-updates-report` and `services-os-updates-report-publisher` consume the resulting report flow.

These relationships describe the supplied module tree; this document does not assume that any of those modules share this file's serialization format beyond the fields defined here.

## Architectural Role

The module is the contract boundary between Windows-specific collection and platform-neutral reporting. Windows APIs, registry reads, service inspection, and file-system checks can each fail independently. The model therefore uses `Reading<T>` for many collected sections instead of making one failed read invalidate the entire inventory.

```mermaid
flowchart LR
    Reader["Windows Inventory Reader"] --> Model["Platform Os Updates Windows Model"]
    Model --> Inventory["WindowsInventory"]
    Inventory --> Gate["Windows Manageability Gate"]
    Inventory --> Report["OS Updates Report"]
    Report --> Message["OS Updates Message"]
    Message --> Publisher["OS Updates Report Publisher"]
    Model --> Serialization["Camel-Case JSON Serialization"]
```

## Core Data Model

### Windows Inventory

`WindowsInventory` is the aggregate snapshot. It records `read_at` and `read_duration_ms`, then groups the collected data into independently readable sections:

| Field | Type | Purpose |
| --- | --- | --- |
| `system` | `Reading<SystemFacts>` | Windows identity, build, installation, product, and architecture facts. |
| `applicable` | `Reading<ApplicableSet>` | Updates currently returned by the Windows Update search. |
| `last_scan` | `Reading<ScanDates>` | Last successful search and installation timestamps. |
| `history` | `Reading<HistoryWindow>` | A bounded or filtered view of update history. |
| `reboot` | `RebootSignals` | Individual reboot indicators and their read results. |
| `reboot_pending` | `RebootPending` | Derived `YES`, `NO`, or `UNKNOWN` state. |
| `management` | `ManagementSignals` | Policy, enrollment, service, and join-state evidence. |
| `defender` | `Reading<Option<DefenderFacts>>` | Optional Microsoft Defender facts, with read failure preserved. |
| `bitlocker` | `Reading<Option<BitLockerFacts>>` | Optional BitLocker facts, with read failure preserved. |
| `write_filter` | `Reading<Option<WriteFilterFacts>>` | Optional write-filter facts, with read failure preserved. |

`Reading<T>` is an alias for `Result<T, ReadError>`. A successful optional read can therefore distinguish “not present” from “could not read.” `ReadError` contains a static `step`, an optional HRESULT, and a human-readable `message`; its serialized field names are `step`, `hresult`, and `message`.

### System Facts

`SystemFacts` captures the operating-system identity needed for update applicability and reporting:

- `product_name`, `edition_id`, and `composition_edition_id` identify the Windows product and edition.
- `display_version`, `release_id`, `current_build`, and `ubr` describe the installed release.
- `installation_type` and `product_type` distinguish installation roles.
- `native_architecture` is represented by `Architecture`.
- `cluster_node` identifies cluster participation.

`is_domain_controller` compares `product_type` with the Windows `LanmanNT` marker. `os_name` normalizes product naming for newer builds: a product name beginning with `Windows 10` and a numeric build at or above `22000` is reported as `Windows 11` while retaining the suffix. If the build cannot be parsed, the original product name is returned. If `product_name` is absent, the method returns no name.

### Applicable Updates

`ApplicableSet` records whether the search succeeded, how long it took, and the resulting `WindowsUpdate` values. Each update includes:

- Identity: `update_id`, `revision`, `title`, and Knowledge Base article IDs.
- Classification: MSRC severity, categories, and optional `UpdateType`.
- Deployment metadata: deployment action, browse-only status, web-site auto-selection, EULA state, user-input capability, and uninstallability.
- Download metadata: downloaded state and optional maximum download size.
- Installation behavior: optional `RebootBehavior`, exclusive-install requirement, and reboot-required state.
- Timing and security references: last deployment change and CVE IDs.

`UpdateType::from_code` maps Windows codes `1` and `2` to `SOFTWARE` and `DRIVER`. Unknown codes produce no value. `RebootBehavior::from_code` maps `0`, `1`, and `2` to `NEVER`, `ALWAYS`, and `MAY_REQUIRE` respectively.

### Update Classification

`WindowsUpdate::is_definition` identifies definition updates when either the Windows Update category ID is the definition-update identifier or the update contains one of the known Defender KBs:

- Defender definitions: `2267602`.
- Defender platform: `4052623`.

`WindowsUpdate::is_upgrade` checks the update category against the Windows feature-upgrade category identifier. Category matching is case-insensitive. These helpers allow consumers to separate ordinary software and driver updates from definition updates and operating-system upgrades without duplicating category logic.

`UpdateCategory` retains the category `id`, display `name`, and `kind`. Its fields serialize in camel case, while enum values such as `SOFTWARE` and `DRIVER` use screaming snake case.

## History And Scan State

`ScanDates` stores the last successful Windows Update search and installation timestamps. Both values are optional because a machine may have no successful operation or because the source did not expose a date.

`HistoryWindow` describes the history query itself:

- `total_count` is the source-reported total.
- `scanned` records how many entries were inspected.
- `dropped_definition_updates` records definition entries excluded from the reported history set.
- `entries` contains `HistoryEntry` values.

Each `HistoryEntry` contains an optional date, optional `HistoryOperation`, optional `HistoryResult`, HRESULT, update identity, revision, title, and client application ID. `HistoryOperation::from_code` recognizes install code `1` and uninstall code `2`. `HistoryResult::from_code` recognizes succeeded `2`, succeeded with errors `3`, failed `4`, and aborted `5`; unknown values remain unmapped.

```mermaid
flowchart TD
    Search["Windows Update Search"] --> Applicable["ApplicableSet"]
    Search --> Scan["ScanDates"]
    HistoryRead["Windows Update History Read"] --> History["HistoryWindow"]
    Applicable --> Classification["Definition And Upgrade Classification"]
    History --> Filter["History Filtering"]
    Classification --> Inventory["WindowsInventory"]
    Filter --> Inventory
```

## Reboot Detection

`RebootSignals` preserves five separate readings:

- Windows Update Agent says a reboot is required.
- The Windows Update reboot-required registry key is present.
- Component-Based Servicing reports a pending reboot.
- Component-Based Servicing reports a reboot in progress.
- Pending file-rename entries exist.

`RebootPending::from_signals` derives the aggregate state using conservative rules:

1. Return `YES` if any applicable update explicitly requires a reboot.
2. Return `YES` if any of the four Boolean operating-system signals reads `true`.
3. Return `NO` only when all four operating-system Boolean signals read successfully as `false`.
4. Otherwise return `UNKNOWN`.

The pending file-rename count is retained as diagnostic evidence but is not itself used by this derived decision. This prevents an unreadable signal from being silently interpreted as “no reboot pending.”

```mermaid
flowchart TD
    Signals["Reboot Signals"] --> UpdateWait["Applicable Update Requires Reboot"]
    Signals --> Agent["WUA Or Registry Signal"]
    Signals --> Cbs["CBS Pending Or In Progress"]
    Applicable["Applicable Updates"] --> UpdateWait
    UpdateWait --> Decision["Aggregate Decision"]
    Agent --> Decision
    Cbs --> Decision
    Decision --> Yes["YES"]
    Decision --> No["NO"]
    Decision --> Unknown["UNKNOWN"]
```

## Management And Manageability

`ManagementSignals` collects evidence used to determine whether Windows Update can be managed safely. The evidence includes:

- Windows Update policy, automatic-update policy, user-experience settings, and update-policy settings.
- MDM update policies and MDM enrollment records.
- Domain-joined and Entra-joined state.
- Configuration Manager client presence.
- Service start types for relevant services.
- Windows Update service registrations and automatic-update relationships.

Registry values use the untagged `RegValue` enum. A value can be a `Number`, `Text`, a vector of `Texts`, or raw `Bytes`. Registry maps are represented as `BTreeMap<String, RegValue>`, giving deterministic key ordering when serialized.

`MdmEnrollment` records the provider ID and optional enrollment type and state. `UpdateService` records a service ID and name, plus whether the service is managed, registered with Automatic Updates, or the default Automatic Updates service.

`Manageability` is a tagged serialized enum:

- `{"state":"MANAGEABLE"}` represents a manageable device.
- `{"state":"NOT_MANAGEABLE","reasons":[...]}` represents a device blocked for one or more reasons.

`NotManageableReason` supports the following serialized reasons:

| Reason | Meaning |
| --- | --- |
| `UNREADABLE` | Required management evidence could not be read. |
| `UNSUPPORTED_EDITION` | The Windows edition is outside the supported set. |
| `UNSUPPORTED_VERSION` | The Windows version is outside the supported set. |
| `WRITE_FILTER` | A write filter prevents durable update changes. |
| `WSUS` | Windows Server Update Services policy or registration controls updates. |
| `GROUP_POLICY` | Group Policy controls update behavior incompatibly. |
| `MDM` | Mobile-device management policy or enrollment blocks management. |
| `CONFIG_MGR` | Configuration Manager controls the client. |
| `UPDATE_SERVICE_DISABLED` | A required update service is disabled. |
| `BITLOCKER_PRE_BOOT_INPUT` | BitLocker pre-boot interaction prevents unattended management. |

The model only defines the result types and evidence shape. The policy that combines these signals is supplied by the Windows manageability gate.

```mermaid
flowchart LR
    Policy["Windows Update Policies"] --> Signals["ManagementSignals"]
    Enrollment["MDM And Join State"] --> Signals
    Services["Update Services And Start Types"] --> Signals
    Security["BitLocker And Write Filter Facts"] --> Signals
    Signals --> Gate["Manageability Evaluation"]
    Gate --> Manageable["Manageable"]
    Gate --> Blocked["Not Manageable With Reasons"]
```

## Security And Platform Facts

### Defender Facts

`DefenderFacts` reports optional signature and engine versions, the last signature update timestamp, passive-mode state, and service start configuration. It is wrapped in `Reading<Option<DefenderFacts>>` so a missing Defender installation is different from a failed Defender query.

### BitLocker Facts

`BitLockerFacts` records a mount point, numeric protection status, and protector-type codes. It derives both `Serialize` and `Deserialize`, allowing it to be used in persisted or exchanged representations.

### Write Filter Facts

`WriteFilterFacts` records whether the write filter is currently enabled and whether it will be enabled after the next transition. Like BitLocker facts, it supports serialization and deserialization.

## Serialization Contract

The structs use camel-case field names for the wire representation. Examples include `readAt`, `readDurationMs`, `rebootPending`, `currentBuild`, and `mdmEnrollments`. Most enums use screaming snake case, such as `X86_64`, `ARM64`, `MAY_REQUIRE`, `SUCCEEDED_WITH_ERRORS`, and `NOT_MANAGEABLE`.

The model intentionally preserves optionality and read failures:

- `Option<T>` means the source has no applicable value.
- `Reading<T>::Err` means the source operation failed and includes diagnostics.
- `Reading<Option<T>>` can distinguish absent platform capability from an unsuccessful read.
- `UNKNOWN` is used for the aggregate reboot result when available evidence is incomplete.

## Data Flow During An Inventory Read

```mermaid
sequenceDiagram
    participant Reader as Windows Inventory Reader
    participant OS as Windows APIs And Registry
    participant Model as Windows Model
    participant Gate as Manageability Gate
    participant Publisher as Report Publisher
    Reader->>OS: Read system and update facts
    OS-->>Reader: Return values or read errors
    Reader->>Model: Construct WindowsInventory
    Model->>Model: Classify definitions and upgrades
    Model->>Model: Derive reboot pending state
    Model-->>Gate: Provide management evidence
    Gate-->>Reader: Provide manageability result
    Reader-->>Publisher: Provide inventory for OS update report
```

## Failure Handling And Observability

The model is designed for diagnostic completeness rather than all-or-nothing collection. A caller can publish an inventory containing successful system facts while separately reporting that history, Defender, or registry policy reads failed. The `step` field identifies the collection stage, and `hresult` preserves the Windows-native error code when one exists.

Consumers should:

1. Check each `Reading<T>` before using its value.
2. Treat `RebootPending::UNKNOWN` as uncertainty, not as confirmation that no reboot is required.
3. Preserve `ReadError` details in reports or logs when diagnosing fleet-wide collection failures.
4. Use the classification helpers instead of matching category identifiers in multiple services.
5. Keep `NotManageableReason` values visible to operators so a blocked device can be remediated.

## Responsibilities And Boundaries

| Responsibility | Owned By This Module | Owned Elsewhere |
| --- | --- | --- |
| Define Windows inventory structures | Yes |  |
| Serialize inventory fields and enum values | Yes |  |
| Convert known numeric Windows codes | Yes |  |
| Classify definition updates and upgrades | Yes |  |
| Derive aggregate reboot state | Yes |  |
| Read Windows APIs, registry, and services | No | Windows inventory reader |
| Decide the full manageability policy | No | Windows manageability gate |
| Schedule inventory collection | No | OS update report run manager |
| Publish fleet reports | No | OS update report publisher |

## Related Module Responsibilities

The surrounding module tree separates concerns around this model. The Windows reader is responsible for obtaining raw facts, the Windows gate is responsible for policy evaluation, and the OS-update service modules are responsible for scheduling, transforming, and publishing reports. Keeping those responsibilities separate lets this module remain a stable data contract while collection and reporting implementations evolve.

## Summary

Platform Os Updates Windows Model is the typed Windows update inventory contract for the OpenFrame client. Its most important design properties are partial-read preservation through `Reading<T>`, explicit update classification, conservative reboot derivation, rich management evidence, and serialized reason codes for manageability failures. Together, these types let the client report actionable Windows update state without hiding uncertainty or platform-specific diagnostics.
