# Platform Os Updates Windows Read

## Overview

The Platform Os Updates Windows Read module collects a point-in-time Windows Update inventory for the OpenFrame client. Its single public operation, `read_inventory`, coordinates Windows Update Agent data, registry inspection, service inspection, CIM-based system checks, and timing metadata into a `WindowsInventory` value.

The module is an implementation component of the OpenFrame client’s Windows operating-system update reporting path. It does not install updates, schedule remediation, or change Windows Update policy. Instead, it gathers the facts needed by the surrounding operating-system update and reporting services to determine update availability, reboot state, management ownership, security posture, and write-filter status.

The implementation is supplied by the OpenFrame OSS Library artifact and runs as part of this repository’s OpenFrame client. The source is available in [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/platform/os_updates/windows/read.rs).

## Module Role

The Platform Os Updates Windows Read module is the orchestration boundary for Windows inventory collection:

- It starts one collection timer for the entire read.
- It reads Windows Update Agent state through the `wua` helper.
- It derives reboot evidence from Windows Update, Component-Based Servicing, and pending file-renames state.
- It reads update-management signals from Windows registry and service locations.
- It conditionally reads Unified Write Filter information through CIM.
- It combines the collected facts with system, Defender, and BitLocker information.
- It records the UTC read timestamp and elapsed duration.

The module therefore provides a consistent snapshot rather than a single update list. The snapshot includes both actionable update data and the environmental facts needed to interpret that data.

## Architecture Overview

```mermaid
flowchart TD
    Caller["OpenFrame Client Caller"] --> Reader["read_inventory"]
    Reader --> Wua["Windows Update Agent Reader"]
    Reader --> Machine["Machine and Registry Readers"]
    Reader --> Cim["CIM Readers"]
    Wua --> Applicable["Applicable Updates"]
    Wua --> Scan["Last Scan and History"]
    Wua --> Services["Update Services"]
    Machine --> RebootSignals["Reboot Signals"]
    Machine --> ManagementSignals["Management Signals"]
    Cim --> Security["BitLocker and Write Filter"]
    Applicable --> Inventory["WindowsInventory"]
    Scan --> Inventory
    Services --> Inventory
    RebootSignals --> Inventory
    ManagementSignals --> Inventory
    Security --> Inventory
    Machine --> System["System Facts and Defender Facts"]
    System --> Inventory
```

## Core Component

### `read_inventory`

`read_inventory` is a synchronous, zero-argument function that returns a populated `WindowsInventory` value.

Its responsibilities are intentionally ordered:

1. Capture the start time.
2. Read Windows Update Agent data once and retain the result.
3. Build reboot signals from the Windows Update Agent result and machine-level indicators.
4. Derive the aggregate `RebootPending` state from reboot signals and applicable updates.
5. Build management signals from policy keys, enrollment information, domain state, Configuration Manager presence, service start types, and update-service state.
6. Detect whether the Unified Write Filter service is installed and collect its CIM facts only when present.
7. Read the remaining system and security facts.
8. Construct the inventory with read timing metadata.

The implementation is in `openframe-oss-lib/clients/openframe-client/src/platform/os_updates/windows/read.rs`, in the pinned OpenFrame OSS Library source revision linked above.

## Inventory Composition

The returned `WindowsInventory` contains the following logical groups.

| Group | Source | Purpose |
| --- | --- | --- |
| `system` | `machine::system_facts()` | Describes the Windows system being evaluated. |
| `applicable` | `wua::read()` | Lists updates currently applicable according to Windows Update Agent. |
| `last_scan` | `wua::read()` | Reports the latest Windows Update scan information. |
| `history` | `wua::read()` | Reports Windows Update installation or operation history. |
| `reboot` | Windows Update Agent and machine checks | Preserves the individual reboot indicators. |
| `reboot_pending` | `RebootPending::from_signals` | Represents the derived reboot-required state. |
| `management` | Registry, enrollment, domain, and service checks | Describes policy and management ownership signals. |
| `defender` | `machine::defender()` | Captures Microsoft Defender-related facts. |
| `bitlocker` | `cim::bitlocker()` | Captures BitLocker-related facts. |
| `write_filter` | Optional `cim::write_filter()` | Captures Unified Write Filter facts when the service is installed. |
| `read_at` | `chrono::Utc::now()` | Records when the inventory was assembled. |
| `read_duration_ms` | `Instant::elapsed()` | Records total collection duration in milliseconds. |

The Windows Update Agent read is reused for applicable updates, scan metadata, history, reboot evidence, and update-service information. This keeps those fields tied to the same underlying WUA read rather than performing separate, potentially inconsistent reads.

## Reboot Detection

The module preserves several independent signals in `RebootSignals`:

- `wua_reboot_required`: the Windows Update Agent’s reboot-required result.
- `wu_reboot_required_key`: whether the Windows Update reboot-required registry key exists.
- `cbs_reboot_pending`: whether Component-Based Servicing reports a pending reboot.
- `cbs_reboot_in_progress`: whether Component-Based Servicing reports a reboot in progress.
- `pending_file_rename_entries`: pending file-rename operations reported by the machine reader.

These values are collected from the following Windows locations or machine-level sources:

| Signal | Location or source |
| --- | --- |
| Windows Update reboot requirement | `SOFTWARE\\Microsoft\\Windows\\CurrentVersion\\WindowsUpdate\\Auto Update\\RebootRequired` |
| Component-Based Servicing pending reboot | `SOFTWARE\\Microsoft\\Windows\\CurrentVersion\\Component Based Servicing\\RebootPending` |
| Component-Based Servicing reboot in progress | `SOFTWARE\\Microsoft\\Windows\\CurrentVersion\\Component Based Servicing\\RebootInProgress` |
| Pending file renames | `machine::pending_file_rename_entries()` |

`RebootPending::from_signals` then derives the higher-level reboot state using the collected signals and the applicable-update set. This separates evidence collection from interpretation: callers can use the aggregate state while diagnostics can still inspect the individual indicators.

## Management Detection

The `ManagementSignals` value combines policy, enrollment, directory, and service evidence. The module reads registry values from these paths:

- `SOFTWARE\\Policies\\Microsoft\\Windows\\WindowsUpdate`
- `SOFTWARE\\Policies\\Microsoft\\Windows\\WindowsUpdate\\AU`
- `SOFTWARE\\Microsoft\\WindowsUpdate\\UX\\Settings`
- `SOFTWARE\\Microsoft\\WindowsUpdate\\UpdatePolicy\\Settings`
- `SOFTWARE\\Microsoft\\PolicyManager\\current\\device\\Update`

It also collects:

- MDM enrollment records from `machine::mdm_enrollments()`.
- Domain-join state from `machine::domain_joined()`.
- Entra join evidence by checking for subkeys under `SYSTEM\\CurrentControlSet\\Control\\CloudDomainJoin\\JoinInfo`.
- Configuration Manager client presence by checking `SYSTEM\\CurrentControlSet\\Services\\CcmExec`.
- Start types for the update stack services.
- Update-service facts returned by the WUA reader.

The update stack examined by the module is:

```text
wuauserv
UsoSvc
WaaSMedicSvc
BITS
TrustedInstaller
```

These signals allow downstream logic to distinguish a normal standalone Windows Update configuration from systems controlled by policy, MDM, domain or Entra membership, Configuration Manager, or altered update-service configuration.

## Write Filter Collection

Unified Write Filter collection is conditional. The module first checks whether the `uwfvol` service key exists:

```text
SYSTEM\\CurrentControlSet\\Services\\uwfvol
```

The behavior is:

```mermaid
flowchart TD
    Start["Start inventory read"] --> Check["Check UWF service key"]
    Check -->|"Installed"| Read["Read UWF facts through CIM"]
    Check -->|"Not installed"| Empty["Set write_filter to None"]
    Read --> Result["Include optional write-filter facts"]
    Empty --> Result
```

This avoids an unnecessary CIM query when the service is absent and preserves the distinction between “not installed” and a populated write-filter inventory. The code performs the CIM read only after the installation check succeeds.

## End-to-End Collection Flow

```mermaid
sequenceDiagram
    participant Caller as OpenFrame Client Caller
    participant Reader as read_inventory
    participant Wua as Windows Update Agent
    participant Machine as Machine Readers
    participant Cim as CIM Readers
    Caller->>Reader: Request Windows inventory
    Reader->>Wua: Read update state
    Wua-->>Reader: Applicable updates, scan, history, services
    Reader->>Machine: Read reboot indicators
    Machine-->>Reader: Registry keys and pending rename entries
    Reader->>Reader: Derive reboot pending state
    Reader->>Machine: Read management and system facts
    Machine-->>Reader: Policies, enrollment, joins, services, system facts
    Reader->>Cim: Read BitLocker facts
    Cim-->>Reader: BitLocker inventory
    Reader->>Machine: Check write-filter service
    alt write filter installed
        Reader->>Cim: Read write-filter facts
        Cim-->>Reader: Optional write-filter inventory
    else write filter absent
        Reader->>Reader: Preserve an empty optional value
    end
    Reader-->>Caller: Return WindowsInventory
```

## Dependencies and Boundaries

The module depends on sibling implementation areas in the OpenFrame OSS Library:

- `wua` supplies Windows Update Agent inventory, including applicable updates, scan data, history, reboot status, and update services.
- `machine` supplies registry values, registry-key existence, subkey checks, MDM enrollment, domain state, service start types, pending file renames, system facts, and Defender facts.
- `cim` supplies BitLocker and Unified Write Filter facts.
- `model` defines `WindowsInventory`, `ManagementSignals`, `RebootSignals`, and the derived `RebootPending` type.

The Platform Os Updates Windows Read module does not own the Windows Update data model or the reporting message format. Those concerns belong to the surrounding Windows model and operating-system update reporting layers. This module’s boundary is collection and assembly.

## Data Freshness and Timing

Each invocation records two timing fields:

- `read_at` is generated immediately before returning the inventory and identifies the UTC time associated with the assembled result.
- `read_duration_ms` measures elapsed wall-clock time from the beginning of collection through inventory construction.

The duration includes WUA, registry, machine, and CIM reads performed by `read_inventory`. Consumers can use it to identify slow host-level inventory collection without needing to instrument each individual helper.

## Operational Considerations

### Windows Access Requirements

The implementation reads protected registry areas, Windows services, Windows Update state, and CIM-backed security information. The effective availability and quality of fields therefore depend on the permissions and operating context of the OpenFrame client. The module records facts returned by its helpers; it does not elevate privileges itself.

### Partial Host State

Some fields are inherently optional or evidence-based. In particular, write-filter facts are absent when the Unified Write Filter service is not installed. Management and reboot conclusions should be interpreted from their component signals rather than from a single registry key.

### Collection Cost

The module performs several host inspections and a WUA read during one call. The recorded duration provides an operational measurement for this combined collection path. Callers that publish periodic operating-system reports should control invocation frequency at the surrounding run-manager or publisher layer.

## Testing Guidance

The source declares a colocated test module at `read_tests.rs`. Tests for this module should focus on observable inventory assembly and the boundaries between evidence and derived state:

- WUA results populate applicable updates, scan metadata, history, reboot evidence, and update services.
- Reboot registry keys and pending file-renames evidence are transferred into `RebootSignals`.
- `RebootPending::from_signals` receives both reboot evidence and applicable updates.
- Management policy paths and update service names are read as a coherent set.
- The write-filter CIM reader is invoked only when the `uwfvol` service key is present.
- Timing metadata is populated for every completed inventory.

Tests should avoid assuming that a particular Windows host has a given policy, enrollment, service, or security configuration unless those host facts are explicitly controlled by the test fixture.

## Failure Analysis

When an inventory appears incomplete or unexpected, inspect the result in this order:

1. Confirm that the WUA portion contains applicable updates, scan data, history, and service facts.
2. Compare the individual `RebootSignals` values with the derived `RebootPending` result.
3. Inspect the policy maps and enrollment fields in `ManagementSignals`.
4. Check whether the Configuration Manager, Entra, domain, or update-service indicators explain the management state.
5. Determine whether `write_filter` is absent because the service is not installed or because the underlying CIM fact is unavailable.
6. Use `read_at` and `read_duration_ms` to correlate the snapshot with the reporting cycle and identify unusually slow reads.

## Summary

The Platform Os Updates Windows Read module is the Windows inventory assembly point for the OpenFrame client. `read_inventory` performs one coordinated read across Windows Update Agent, registry and machine state, Windows services, and CIM. It returns a timestamped `WindowsInventory` that combines applicable updates and history with reboot, management, Defender, BitLocker, and write-filter facts. Its design keeps collection separate from interpretation and remediation, making the resulting snapshot suitable for downstream operating-system update reporting and policy decisions.
