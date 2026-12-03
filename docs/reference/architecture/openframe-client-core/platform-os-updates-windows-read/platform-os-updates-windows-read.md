# Platform Os Updates Windows Read

## Overview

The Platform Os Updates Windows Read module collects a point-in-time Windows operating-system update inventory for the OpenFrame client. Its single public entry point, `read_inventory`, coordinates Windows Update Agent data, registry inspection, Windows Management Instrumentation or Common Information Model checks, and system-level machine facts into one `WindowsInventory` value.

The module runs inside the Rust OpenFrame client supplied by the `openframe_agent_lib` artifact. It is an observation component: it reads update and management state, derives whether a reboot is pending, records optional security and write-filter facts, and reports how long collection took. It does not install updates, change Windows Update policy, or initiate a reboot.

Source implementation: [read.rs in OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/platform/os_updates/windows/read.rs).

## Module Position

Platform Os Updates Windows Read is a focused child of the Windows operating-system update subsystem. The surrounding subsystem supplies the data model and platform-specific readers, while higher-level reporting services can consume the resulting inventory and convert it into an operating-system update report.

```mermaid
flowchart TD
    Caller["OS Update Report Orchestrator"] --> Reader["read_inventory"]
    Reader --> Wua["Windows Update Agent Reader"]
    Reader --> Machine["Windows Machine Reader"]
    Reader --> Cim["CIM Security And Filter Reader"]
    Reader --> Model["Windows Inventory Model"]
    Wua --> Model
    Machine --> Model
    Cim --> Model
    Model --> Report["OS Update Reporting"]
```

The module tree identifies these adjacent responsibilities:

- The Windows model defines `WindowsInventory`, signal structures, and the domain types that represent update, reboot, management, security, and system facts.
- The parent Platform Os Updates module exposes the platform-neutral `read` operation that selects the operating-system-specific implementation.
- The OS updates report and report publisher services use collected update information as part of the client’s periodic reporting flow.

## Public Entry Point

### `read_inventory`

`read_inventory() -> WindowsInventory` is a synchronous, zero-argument collector. It performs the following work in a fixed sequence:

1. Starts an elapsed-time timer.
2. Reads Windows Update Agent state through `wua::read()`.
3. Builds raw reboot signals from Windows Update Agent output, registry keys, and pending file-rename entries.
4. Derives the normalized `RebootPending` state.
5. Collects Windows Update management and enrollment signals from the registry and machine helpers.
6. Reads optional write-filter facts when the Unified Write Filter service is installed.
7. Collects system, Defender, and BitLocker facts.
8. Captures the UTC read timestamp and elapsed duration.
9. Returns the complete `WindowsInventory` structure.

Because the function returns a complete model rather than a partial collection, callers can report both positive findings and the diagnostic evidence behind those findings.

## Architecture

```mermaid
flowchart LR
    Entry["read_inventory"] --> Start["Start Collection Timer"]
    Start --> Update["Read Windows Update Agent"]
    Start --> Reboot["Read Reboot Signals"]
    Start --> Manage["Read Management Signals"]
    Start --> Optional["Read Optional Platform Facts"]
    Update --> Reboot
    Update --> Manage
    Reboot --> Derive["Derive Reboot Pending"]
    Update --> Assemble["Assemble Windows Inventory"]
    Derive --> Assemble
    Manage --> Assemble
    Optional --> Assemble
    Assemble --> Stamp["Stamp UTC Time And Duration"]
    Stamp --> Result["WindowsInventory"]
```

The implementation separates collection from interpretation. Windows Update Agent data is read first because it supplies applicable updates, scan dates, update history, reboot-required state, and update-service information. Registry and machine checks then add independent evidence about policy, enrollment, service configuration, and reboot conditions. The model layer receives both raw readings and the derived reboot status.

## Data Collection Responsibilities

### Windows Update Agent Data

The call to `wua::read()` provides the Windows Update-specific portion of the inventory. The returned data is used for:

- `applicable`, the set of updates applicable to the device.
- `last_scan`, the latest scan dates.
- `history`, the update history window.
- `wua_reboot_required`, one source of reboot-required evidence.
- `update_services`, the discovered update services.

This keeps Windows Update Agent access behind the WUA reader while allowing `read_inventory` to combine its result with registry and CIM evidence.

### Reboot Evidence

The collector creates `RebootSignals` from five independent signals:

| Signal | Evidence source | Purpose |
| --- | --- | --- |
| `wua_reboot_required` | Windows Update Agent result | Reports the update agent’s reboot requirement. |
| `wu_reboot_required_key` | Windows Update registry key | Detects `WindowsUpdate\\Auto Update\\RebootRequired`. |
| `cbs_reboot_pending` | Component Based Servicing registry key | Detects servicing work waiting for a reboot. |
| `cbs_reboot_in_progress` | Component Based Servicing registry key | Detects an active servicing reboot transition. |
| `pending_file_rename_entries` | Machine-level pending rename data | Detects file operations deferred until reboot. |

The paths checked are:

- `SOFTWARE\\Microsoft\\Windows\\CurrentVersion\\WindowsUpdate\\Auto Update\\RebootRequired`
- `SOFTWARE\\Microsoft\\Windows\\CurrentVersion\\Component Based Servicing\\RebootPending`
- `SOFTWARE\\Microsoft\\Windows\\CurrentVersion\\Component Based Servicing\\RebootInProgress`

`RebootPending::from_signals` combines these signals with the applicable-update result and produces the normalized `Yes`, `No`, or `Unknown` state. Keeping the raw signals alongside the derived state makes the inventory useful for both automation and troubleshooting.

### Management And Enrollment Signals

The `ManagementSignals` value describes how Windows Update is governed on the device. The collector reads:

- Windows Update policy values.
- Automatic Update policy values.
- Windows Update user-experience settings.
- Windows Update policy settings.
- Mobile Device Management update policies.
- MDM enrollments.
- Domain-join status.
- Entra join status.
- Configuration Manager client presence.
- Start types for the Windows Update service stack.
- Update services returned by the Windows Update Agent reader.

The registry locations used for policy and enrollment inspection are:

| Constant | Registry path | Meaning |
| --- | --- | --- |
| `WU_POLICY` | `SOFTWARE\\Policies\\Microsoft\\Windows\\WindowsUpdate` | Administrative Windows Update policy. |
| `WU_AU_POLICY` | `SOFTWARE\\Policies\\Microsoft\\Windows\\WindowsUpdate\\AU` | Automatic Update policy. |
| `WU_UX_SETTINGS` | `SOFTWARE\\Microsoft\\WindowsUpdate\\UX\\Settings` | Windows Update user-experience settings. |
| `UPDATE_POLICY_SETTINGS` | `SOFTWARE\\Microsoft\\WindowsUpdate\\UpdatePolicy\\Settings` | Update policy state and settings. |
| `MDM_UPDATE_POLICIES` | `SOFTWARE\\Microsoft\\PolicyManager\\current\\device\\Update` | Device-level MDM update policy. |
| `ENTRA_JOIN_INFO` | `SYSTEM\\CurrentControlSet\\Control\\CloudDomainJoin\\JoinInfo` | Entra join subkey detection. |
| `CONFIG_MGR_SERVICE` | `SYSTEM\\CurrentControlSet\\Services\\CcmExec` | Configuration Manager client detection. |

### Update Service Configuration

The collector asks the machine reader for start types for these five services:

- `wuauserv`
- `UsoSvc`
- `WaaSMedicSvc`
- `BITS`
- `TrustedInstaller`

These services cover the Windows Update service, update orchestration, servicing remediation, background transfer, and component installation paths. Their start types are retained as a map so downstream consumers can identify service configuration without changing it.

### Optional Write-Filter Facts

The collector first checks for the `uwfvol` service registry key. If the key is absent, `write_filter` is `None` and no CIM query is attempted. If the key is present, it calls `cim::write_filter()` and stores the resulting optional facts.

This conditional behavior avoids treating every Windows machine as a write-filter device while still collecting Unified Write Filter details when the relevant service is installed. An installed service with unavailable facts remains distinguishable from a machine where the service is not present.

### Security And System Facts

The final inventory includes these machine-level readings:

- `system`: general Windows system facts from `machine::system_facts()`.
- `defender`: optional Microsoft Defender facts from `machine::defender()`.
- `bitlocker`: optional BitLocker facts from `cim::bitlocker()`.

These readings complement update state by describing the host’s security posture and platform context. They are collected independently of the update-agent result.

## Output Model

`WindowsInventory` contains the following fields:

| Field | Type or shape | Role |
| --- | --- | --- |
| `read_at` | UTC timestamp | Time at which the inventory was finalized. |
| `read_duration_ms` | Unsigned integer | Collection duration in milliseconds. |
| `system` | Reading of `SystemFacts` | Windows system identity and platform facts. |
| `applicable` | Reading of `ApplicableSet` | Updates applicable to the machine. |
| `last_scan` | Reading of `ScanDates` | Windows Update scan timing. |
| `history` | Reading of `HistoryWindow` | Recent update installation history. |
| `reboot` | `RebootSignals` | Raw evidence for reboot detection. |
| `reboot_pending` | `RebootPending` | Normalized reboot status. |
| `management` | `ManagementSignals` | Policy, enrollment, join, and service signals. |
| `defender` | Reading of optional Defender facts | Defender state when available. |
| `bitlocker` | Reading of optional BitLocker facts | BitLocker state when available. |
| `write_filter` | Reading of optional write-filter facts | Unified Write Filter state when applicable. |

The `Reading<T>` wrapper is used throughout the model for collected values. This allows the inventory to preserve the result of individual reads in the domain representation rather than reducing the entire collection to one success or failure outcome.

## End-To-End Collection Flow

```mermaid
sequenceDiagram
    participant Caller as "OS Update Reporter"
    participant Reader as "Windows Inventory Reader"
    participant Wua as "Windows Update Agent"
    participant Machine as "Machine Helpers"
    participant Cim as "CIM Provider"
    participant Model as "Inventory Model"

    Caller->>Reader: "read_inventory()"
    Reader->>Reader: "Start timer"
    Reader->>Wua: "read()"
    Wua-->>Reader: "Applicable updates, scans, history, services"
    Reader->>Machine: "Read reboot registry keys and pending renames"
    Machine-->>Reader: "RebootSignals"
    Reader->>Reader: "Derive RebootPending"
    Reader->>Machine: "Read policy, enrollment, joins, services, system, Defender"
    Machine-->>Reader: "Management and host readings"
    Reader->>Cim: "Read BitLocker and conditional write-filter facts"
    Cim-->>Reader: "Optional security and filter readings"
    Reader->>Model: "Assemble WindowsInventory"
    Model-->>Caller: "Inventory with timestamp and duration"
```

## Operational Characteristics

### Read-Only Behavior

All operations in this module are reads. Registry access checks keys and values, machine helpers inspect local state, WUA returns update metadata, and CIM provides platform facts. No update installation, policy mutation, service start or stop, or reboot request is performed here.

### Conditional Collection

Write-filter inspection is conditional on the presence of the `uwfvol` service key. Other optional facts are represented as optional readings in the returned model. Consumers should therefore handle unavailable or absent platform data without assuming that every Windows host exposes every signal.

### Timing And Observability

The timer starts before the first WUA read and ends immediately before the result is returned. `read_duration_ms` measures the whole collection path, including WUA access, registry checks, CIM queries, model derivation, and assembly. `read_at` records the UTC completion time, allowing report consumers to distinguish stale inventory from a recent read.

## Failure And Interpretation Considerations

The implementation delegates individual read behavior to WUA, machine, and CIM helpers. As a result, consumers should interpret each `Reading<T>` and optional value according to the model’s reading semantics rather than treating the entire `WindowsInventory` as a single binary health result.

The raw reboot fields should be retained when presenting `reboot_pending`. A derived `Unknown` state is meaningful: it indicates that the available signals do not support a confident yes-or-no conclusion. Similarly, an absent write-filter value indicates that the write-filter path was not applicable or did not produce a fact, and should not automatically be interpreted as a disabled security control.

## Relationship To The Wider Client

The module is part of the Rust client’s platform layer and is consumed by the operating-system update reporting path. A typical higher-level flow is:

```mermaid
flowchart TD
    Scheduler["OS Update Report Run Manager"] --> Report["OS Update Report Service"]
    Report --> Platform["Platform OS Update Reader"]
    Platform --> Windows["Platform Os Updates Windows Read"]
    Windows --> Inventory["WindowsInventory"]
    Inventory --> Message["OS Updates Message"]
    Message --> Publisher["OS Updates Report Publisher"]
    Publisher --> Backend["OpenFrame Backend"]
```

This module does not define the transport message or backend persistence contract. It supplies the Windows-specific evidence that the reporting layer maps into those contracts. The separation keeps Windows registry and CIM details out of platform-neutral scheduling and publishing code.

## Testing Surface

The source file includes a test module through `read_tests.rs`. The test placement indicates that the collector’s behavior is validated alongside its implementation, including the assembly of Windows inventory data and platform-specific signal handling. Tests for registry, WUA, and CIM helpers may be located in their respective sibling implementation modules.

When extending this module, tests should cover at least:

- A machine with no reboot indicators.
- A machine with each reboot evidence source enabled.
- Conflicting reboot signals and the resulting normalized state.
- Presence and absence of the Configuration Manager and Unified Write Filter service keys.
- Collection of all Windows Update policy paths.
- Missing optional Defender, BitLocker, or write-filter facts.
- Accurate population of `read_at` and a non-negative collection duration.

## Extension Guidance

Changes should preserve the distinction between raw evidence and derived conclusions. Add a raw field when a new Windows signal must remain diagnosable, and update the model’s derivation logic when that signal changes a normalized state such as `RebootPending`.

New registry paths should be defined as named constants near the existing paths. New service checks should be added to the service list only when their meaning is understood by downstream consumers. Optional platform probes should remain conditional where possible so unsupported Windows configurations do not incur unnecessary queries or produce misleading results.

## Summary

Platform Os Updates Windows Read is the Windows inventory assembly point for the OpenFrame client. `read_inventory` combines WUA results, registry-backed policy and reboot evidence, machine facts, and optional CIM security data into a timestamped `WindowsInventory`. Its design favors read-only collection, explicit raw signals, normalized reboot interpretation, and preservation of per-source reading status for reliable operating-system update reporting.
