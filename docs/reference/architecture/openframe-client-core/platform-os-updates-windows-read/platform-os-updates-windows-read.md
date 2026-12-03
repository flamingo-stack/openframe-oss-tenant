# Platform Os Updates Windows Read

The Platform Os Updates Windows Read module collects a point-in-time Windows Update inventory for the OpenFrame client. Its single public operation, `read_inventory`, combines Windows Update Agent data, registry and service signals, CIM-based security and write-filter facts, and derived reboot state into a `WindowsInventory` value.

The module is implemented in the OpenFrame OSS Library and runs as part of the client artifact consumed by this repository. The source implementation is available in [read.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/platform/os_updates/windows/read.rs).

## Purpose And Scope

Platform Os Updates Windows Read is an observation layer, not an update installer. It answers these questions for the current Windows host:

- Which updates are applicable?
- When did Windows Update last scan the system?
- What update history is available?
- Is a reboot required, pending, or in progress?
- Is the device subject to Windows Update, MDM, Configuration Manager, or domain policy controls?
- Are Windows Defender, BitLocker, and write-filter facts available?
- How long did the inventory read take?

The function does not decide whether the host is manageable and does not publish a report itself. The surrounding Windows update flow evaluates the returned inventory, derives manageability, and transforms the result into the client’s OS-updates message.

## Position In The Windows Update Flow

The module sits between platform-specific readers and higher-level reporting. The Windows Update Agent reader supplies update-centric facts, while machine and CIM readers supply operating-system and management signals. A later gate evaluates those signals before reporting or performing update operations.

```mermaid
flowchart LR
    Wua["Windows Update Agent Reader"] --> Read["read_inventory"]
    Machine["Windows Machine Reader"] --> Read
    Cim["CIM Security And Filter Reader"] --> Read
    Read --> Inventory["WindowsInventory"]
    Inventory --> Gate["Manageability Gate"]
    Inventory --> Report["OS Updates Report"]
    Gate --> Report
```

## Architecture Overview

`read_inventory` is intentionally an orchestration function. It does not contain the detailed logic for decoding Windows Update data, reading registry values, querying services, or interpreting CIM output. Instead, it coordinates those readers and assembles their results into the model used by the rest of the client.

### Core Responsibilities

1. Start a monotonic timer for read-duration measurement.
2. Read Windows Update Agent state.
3. Read independent reboot indicators and derive `RebootPending`.
4. Read policy, enrollment, domain, service, and Configuration Manager signals.
5. Read optional write-filter facts only when the write-filter service is installed.
6. Read system, Defender, and BitLocker facts.
7. Preserve read timestamps and source-read outcomes in `WindowsInventory`.

### Dependency Boundaries

| Dependency Area | Data Collected | Role In This Module |
| --- | --- | --- |
| Windows Update Agent reader | Applicable updates, scan dates, history, update services, WUA reboot state | Supplies update inventory and service facts |
| Machine reader | Registry values and keys, system facts, domain and MDM state, Defender facts, pending file renames | Supplies Windows configuration and host signals |
| CIM reader | BitLocker and write-filter facts | Supplies security and write-filter state |
| Windows model | `WindowsInventory`, `RebootSignals`, `RebootPending`, and `ManagementSignals` | Defines the assembled result |
| Manageability gate | Manageability status and exclusion reasons | Consumes the completed inventory downstream |

## The `read_inventory` Operation

### Signature And Result

```rust
pub fn read_inventory() -> WindowsInventory
```

The operation always returns a `WindowsInventory` value. Individual readings retain their own success or failure state through the model’s `Reading<T>` wrapper, allowing downstream code to distinguish an observed negative result from an unavailable value.

The returned inventory contains:

- `system`: Windows system facts.
- `applicable`: Applicable Windows updates.
- `last_scan`: Windows Update scan dates.
- `history`: Recent Windows Update history.
- `reboot`: Raw reboot indicators.
- `reboot_pending`: Derived reboot conclusion.
- `management`: Policy, enrollment, service, and management signals.
- `defender`: Optional Defender facts.
- `bitlocker`: Optional BitLocker facts.
- `write_filter`: Optional write-filter facts.
- `read_at`: UTC timestamp for the completed inventory.
- `read_duration_ms`: Elapsed read time in milliseconds.

## Collection Process

```mermaid
sequenceDiagram
    participant Caller
    participant Reader as "read_inventory"
    participant Wua as "Windows Update Agent"
    participant Machine as "Machine Reader"
    participant Cim as "CIM Reader"
    participant Model as "Inventory Model"

    Caller->>Reader: Invoke inventory read
    Reader->>Wua: Read applicable updates, scans, history, and services
    Wua-->>Reader: Return Windows Update facts
    Reader->>Machine: Read reboot keys and pending file renames
    Machine-->>Reader: Return reboot signals
    Reader->>Model: Derive reboot pending state
    Reader->>Machine: Read policy and management signals
    Machine-->>Reader: Return registry, enrollment, domain, and service data
    Reader->>Machine: Read system and Defender facts
    Machine-->>Reader: Return host facts
    Reader->>Cim: Read BitLocker facts
    Cim-->>Reader: Return optional security facts
    Reader->>Cim: Read write-filter facts when installed
    Cim-->>Reader: Return optional filter facts
    Reader->>Model: Assemble WindowsInventory
    Model-->>Caller: Return completed inventory
```

### Step One: Read Windows Update Agent Data

The first read invokes the Windows Update Agent integration. Its result supplies four primary inventory fields:

- Applicable updates.
- Last-scan dates.
- Update history.
- Update-service details.

The same result also supplies the WUA-level `reboot_required` signal. The function stores these values without converting them into a broader management decision.

### Step Two: Collect Reboot Signals

The function builds `RebootSignals` from multiple independent indicators:

| Signal | Windows Source | Meaning |
| --- | --- | --- |
| `wua_reboot_required` | Windows Update Agent | WUA reports that a restart is required |
| `wu_reboot_required_key` | Windows Update reboot-required registry key | Windows Update has persisted a restart marker |
| `cbs_reboot_pending` | Component-Based Servicing registry key | Component servicing has a restart pending |
| `cbs_reboot_in_progress` | Component-Based Servicing registry key | Component servicing is in a restart-related transition |
| `pending_file_rename_entries` | Pending file-rename registry data | Files are waiting for replacement during restart |

Those raw signals, together with applicable updates, are passed to `RebootPending::from_signals`. The derived value is one of `Yes`, `No`, or `Unknown`. This preserves uncertainty when the available evidence is incomplete instead of treating an unreadable signal as a definitive negative.

```mermaid
flowchart TD
    WuaSignal["WUA Reboot Required"] --> Signals["RebootSignals"]
    WuKey["Windows Update Reboot Key"] --> Signals
    CbsPending["CBS Reboot Pending Key"] --> Signals
    CbsProgress["CBS Reboot In Progress Key"] --> Signals
    Rename["Pending File Rename Entries"] --> Signals
    Applicable["Applicable Updates"] --> Derive["Derive RebootPending"]
    Signals --> Derive
    Derive --> Result["Yes, No, Or Unknown"]
```

### Step Three: Collect Management Signals

The function reads the registry and host state used to determine whether Windows Update is externally managed. `ManagementSignals` includes:

- Windows Update policy values.
- Automatic Update policy values.
- Windows Update user-experience settings.
- Update policy settings.
- MDM update policies.
- MDM enrollments.
- Domain-joined state.
- Entra-joined state.
- Configuration Manager client presence.
- Start types for the Windows Update engine services.
- Detailed update-service state from the Windows Update Agent reader.

The registry locations are explicit in the implementation:

| Signal Group | Registry Location Or Service Set |
| --- | --- |
| Windows Update policy | `SOFTWARE\\Policies\\Microsoft\\Windows\\WindowsUpdate` |
| Automatic Update policy | `SOFTWARE\\Policies\\Microsoft\\Windows\\WindowsUpdate\\AU` |
| Windows Update UX settings | `SOFTWARE\\Microsoft\\WindowsUpdate\\UX\\Settings` |
| Update policy settings | `SOFTWARE\\Microsoft\\WindowsUpdate\\UpdatePolicy\\Settings` |
| MDM update policies | `SOFTWARE\\Microsoft\\PolicyManager\\current\\device\\Update` |
| Entra join information | `SYSTEM\\CurrentControlSet\\Control\\CloudDomainJoin\\JoinInfo` |
| Configuration Manager service | `SYSTEM\\CurrentControlSet\\Services\\CcmExec` |
| Update engine services | `wuauserv`, `UsoSvc`, `WaaSMedicSvc`, `BITS`, and `TrustedInstaller` |

This function records evidence; the manageability gate interprets it. For example, the gate can classify a host as not manageable when it detects WSUS, Group Policy, MDM, Configuration Manager, disabled update services, unsupported Windows versions, active write filters, or certain BitLocker pre-boot configurations.

### Step Four: Read Optional Write-Filter Facts

The write-filter service registry key is checked before invoking the CIM write-filter query. The behavior is deliberately conditional:

```mermaid
flowchart TD
    ServiceKey["Write Filter Service Key"] --> Installed{{"Installed?"}}
    Installed -->|"No"| Absent["Store No Write Filter Facts"]
    Installed -->|"Yes"| Query["Query CIM Write Filter"]
    Query --> QueryResult{{"Query Succeeds?"}}
    QueryResult -->|"Yes"| Facts["Store Write Filter Facts"]
    QueryResult -->|"No"| Unknown["Preserve Unavailable Reading"]
```

If the service is absent, the inventory stores `None`. If it is present, the CIM query may return facts or an unavailable reading. This avoids querying a provider that cannot apply to the host while retaining diagnostic information when a present provider cannot be read.

### Step Five: Read System And Security Facts

The final collection stage reads:

- System facts from the machine reader.
- Defender facts from the machine reader.
- BitLocker facts from CIM.

Defender and BitLocker are optional readings because their availability can vary by Windows edition, configuration, permissions, and provider state. Their presence in the inventory gives the manageability gate and reporting layers the evidence they need without making the inventory read fail as a whole.

### Step Six: Finalize Timing Metadata

After all reads complete, the function records:

- `read_at` using the current UTC time.
- `read_duration_ms` using the elapsed monotonic timer value converted to milliseconds.

The duration measures the complete orchestration path, including Windows Update Agent, registry, machine, and CIM reads.

## Data Model Relationships

```mermaid
classDiagram
    class WindowsInventory {
        read_at
        read_duration_ms
        system
        applicable
        last_scan
        history
        reboot
        reboot_pending
        management
        defender
        bitlocker
        write_filter
    }
    class RebootSignals {
        wua_reboot_required
        wu_reboot_required_key
        cbs_reboot_pending
        cbs_reboot_in_progress
        pending_file_rename_entries
    }
    class RebootPending {
        Yes
        No
        Unknown
    }
    class ManagementSignals {
        policy_values
        mdm_enrollments
        join_state
        config_mgr_client
        service_start_types
        update_services
    }
    WindowsInventory --> RebootSignals
    WindowsInventory --> RebootPending
    WindowsInventory --> ManagementSignals
```

## Downstream Interpretation

### Manageability Evaluation

The surrounding Windows update module evaluates the completed inventory through the manageability gate. The gate uses known readings only, accumulates applicable `NotManageableReason` values, and returns either `Manageable` or `NotManageable` with an ordered reason set.

This separation is important:

- Platform Os Updates Windows Read reports what the machine says.
- The manageability gate decides whether the machine can be managed by the OpenFrame update workflow.
- The report layer converts the inventory and decision into a transport message.

### OS Updates Reporting

The report layer consumes the inventory and manageability result. It uses system facts for platform, architecture, version, build, and product name. It includes update state only when the host is manageable and system facts are available. Therefore, a complete inventory read does not necessarily produce an actionable update state: manageability and system-fact availability remain separate conditions.

## Error And Uncertainty Semantics

The module is designed for partial observability:

- Individual reads are represented through `Reading<T>` rather than forcing the entire inventory to fail.
- Optional Windows features such as Defender, BitLocker, and write filters may be absent.
- Reboot state can be `Unknown` when available signals do not support a reliable conclusion.
- The write-filter query is attempted only when its service key indicates that the feature is installed.
- Management evaluation can account for unknown readings when determining whether a host is safe to manage.

Consumers should not interpret `None`, an unavailable reading, or `Unknown` as equivalent to a confirmed negative.

## Operational Considerations

- **Permissions:** Registry, service, Windows Update Agent, and CIM access may vary by execution context. The inventory model is designed to retain unavailable readings for downstream diagnostics.
- **Performance:** `read_duration_ms` provides a direct measure of the collection cost and can identify slow Windows Update Agent or CIM operations.
- **Consistency:** The inventory is a point-in-time snapshot, but its constituent providers may expose data generated at different moments during the read.
- **Platform scope:** This module is Windows-specific and is reached through the platform OS-update dispatch path. Other operating systems use their own platform readers.
- **Safety:** The function reads state only. It does not install updates, change registry policy, alter services, or initiate a reboot.

## Testing Boundary

The source file declares a colocated test module at `read_tests.rs`. Tests for this module should focus on orchestration-visible behavior, including:

- Construction of all inventory sections from reader results.
- Derivation and preservation of reboot signals.
- Conditional write-filter querying.
- Propagation of unavailable optional readings.
- Population of read timestamp and duration metadata.

Detailed provider behavior belongs with the Windows Update Agent, machine, CIM, and model tests rather than being duplicated in orchestration tests.

## Summary

Platform Os Updates Windows Read provides the canonical Windows Update observation snapshot for the OpenFrame client. By combining update data with reboot, policy, enrollment, service, security, and write-filter signals, it gives higher layers enough evidence to distinguish an update-ready host from one that is externally managed, unsupported, blocked, or only partially observable.
