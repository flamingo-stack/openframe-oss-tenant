# Platform Os Updates

The Platform Os Updates module provides the platform boundary for operating-system update inventory. It exposes one cross-platform entry point, `read`, that collects Windows update facts when the client runs on Windows and returns no inventory on other operating systems.

The implementation is part of the OpenFrame OSS Library's Rust client artifact, `openframe_agent_lib`, which is consumed by the OpenFrame client in this repository. The module is therefore a library-backed capability of the client rather than an independently deployed service.

## Purpose And Scope

Platform Os Updates answers two related questions:

1. What operating-system update state can be observed on the machine?
2. Is that machine suitable for the update-management workflows supported by the client?

On Windows, the module reads a `WindowsInventory` value and evaluates it into a `Manageability` result. On non-Windows targets, the public function returns `None`, allowing callers to treat unsupported platforms as having no Windows update inventory instead of attempting platform-specific operations.

The module does not install updates itself. Update execution, scheduling, reporting, and message publication are handled by higher-level client services, including the OS updates reporting services and the package-manager update services listed in the client module tree.

## Ownership And Source

The implementation is supplied by the OpenFrame OSS Library at version `7.0.11` through the `openframe_agent_lib` client artifact. The source file containing the public entry point is available at [the OpenFrame OSS Library os updates module](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/platform/os_updates/mod.rs).

The Windows inventory reader and manageability gate are sibling components under the same library module. Their behavior is summarized here because `read` delegates directly to them.

## Architecture Overview

```mermaid
flowchart TD
    ClientCaller["OpenFrame Client Caller"] --> OsUpdatesRead["Platform Os Updates read"]
    OsUpdatesRead --> PlatformCheck{"Windows Target?"}
    PlatformCheck -->|"Yes"| InventoryReader["Windows Inventory Reader"]
    PlatformCheck -->|"No"| NoInventory["No Inventory"]
    InventoryReader --> WindowsInventory["Windows Inventory"]
    WindowsInventory --> ManageabilityGate["Manageability Gate"]
    ManageabilityGate --> ManageabilityResult["Manageability Result"]
    WindowsInventory --> CallerResult["Inventory And Manageability"]
    ManageabilityResult --> CallerResult
    NoInventory --> EmptyResult["None"]
```

### Public Entry Point

`openframe-oss-lib.clients.openframe-client.src.platform.os_updates.mod::read` has the platform-specific behavior below:

- On Windows, it calls `windows::read_inventory()`.
- It passes the resulting inventory to `windows::manageability()`.
- It returns both values as `Some((WindowsInventory, Manageability))`.
- On non-Windows targets, it returns `None` without invoking Windows readers.

This compile-time branching keeps Windows registry, Windows Update Agent, and CIM access out of non-Windows builds and prevents callers from confusing an unsupported platform with an empty Windows inventory.

## Windows Inventory Collection

The Windows reader constructs a `WindowsInventory` snapshot. Each snapshot records both the facts collected and the timing metadata needed to interpret the result:

| Area | Collected information | Role in the snapshot |
| --- | --- | --- |
| System | `SystemFacts` | Windows edition, build, and related system identity used by the manageability gate |
| Applicable updates | `ApplicableSet` | Updates currently applicable to the machine and input to reboot-pending evaluation |
| Scan state | `ScanDates` | Last-known update scan timing |
| Update history | `HistoryWindow` | Recent update installation and operation history |
| Reboot state | `RebootSignals` and `RebootPending` | Direct and derived indicators that a restart is required or in progress |
| Management | `ManagementSignals` | Policy, enrollment, service, domain, and management-agent signals |
| Defender | Optional `DefenderFacts` | Security-product state when available |
| BitLocker | Optional `BitLockerFacts` | Encryption and pre-boot protector facts |
| Write filter | Optional `WriteFilterFacts` | Embedded or write-filter state when the related service is present |
| Timing | `read_at` and `read_duration_ms` | Snapshot timestamp and collection duration |

The reader gathers update-agent data first, then combines it with machine-level signals. Reboot state is derived from update-agent status, registry keys, pending file-rename entries, and applicable updates. Management signals include Windows Update policy keys, automatic-update policy keys, user-experience settings, update policy settings, mobile-device-management policies and enrollments, domain and Entra join state, Configuration Manager presence, service start types, and update-service ownership.

The optional write-filter probe is conditional: the reader checks whether the write-filter service is installed and queries write-filter facts only when it is present. Defender, BitLocker, and write-filter failures remain represented as optional or readable values so the resulting inventory can preserve uncertainty rather than silently fabricating facts.

## Manageability Evaluation

The manageability gate converts inventory facts into either `Manageability::Manageable` or `Manageability::NotManageable` with a deduplicated list of `NotManageableReason` values.

The gate evaluates the following conditions:

- **Windows support:** the edition must map to a supported update channel and the current build must be parseable and supported.
- **Write filters:** an enabled current or next-boot write filter makes the machine not manageable.
- **WSUS or managed update services:** an explicit `UseWUServer` setting or a managed update service indicates that another update authority controls the machine.
- **Group Policy:** update policy values other than the permitted default indicate centrally imposed update behavior.
- **MDM:** non-empty update policies or a non-built-in enrollment indicate mobile-device management control.
- **Configuration Manager:** the presence of the Configuration Manager client blocks direct management.
- **Disabled update services:** an engine service with an unsuitable start type prevents reliable update control.
- **BitLocker pre-boot input:** a pre-boot input protector can make unattended update and restart workflows unsafe or unsupported.

Unknown readings are tracked through the inventory's readable-value wrappers. When a relevant fact cannot be established, the gate can preserve an unreadable or otherwise indeterminate condition in its reason set rather than treating missing evidence as proof of manageability.

```mermaid
flowchart LR
    Inventory["Windows Inventory"] --> SystemCheck["Check Edition And Build"]
    Inventory --> PolicyCheck["Check Update Policies"]
    Inventory --> ServiceCheck["Check Update Services"]
    Inventory --> EnrollmentCheck["Check MDM And ConfigMgr"]
    Inventory --> ProtectionCheck["Check Write Filter And BitLocker"]
    SystemCheck --> Reasons["Collect Reasons"]
    PolicyCheck --> Reasons
    ServiceCheck --> Reasons
    EnrollmentCheck --> Reasons
    ProtectionCheck --> Reasons
    Reasons --> Decision{"Any Reasons?"}
    Decision -->|"No"| Manageable["Manageable"]
    Decision -->|"Yes"| NotManageable["Not Manageable With Reasons"]
```

## Data Flow

```mermaid
sequenceDiagram
    participant Caller as Client Service
    participant Read as Platform Os Updates
    participant Wua as Windows Update Reader
    participant Machine as Machine Signals
    participant Cim as CIM Providers
    participant Gate as Manageability Gate

    Caller->>Read: read()
    Read->>Wua: read update facts
    Wua-->>Read: applicable updates, scans, history, services, reboot flag
    Read->>Machine: read registry, join, enrollment, and service signals
    Machine-->>Read: management, reboot, and system facts
    Read->>Cim: read optional protection and filter facts
    Cim-->>Read: Defender, BitLocker, and write-filter facts
    Read->>Gate: manageability(inventory)
    Gate-->>Read: Manageability
    Read-->>Caller: Some inventory and manageability
```

On non-Windows targets, the sequence stops at the platform check and returns `None`. No Windows Update Agent, registry, or CIM access is attempted.

## Component Relationships

The module is a narrow adapter within the broader client architecture:

- **Platform Os Updates** owns target selection and the stable `read` return shape.
- **Windows Update inventory reading** owns collection of Windows update, policy, service, reboot, and protection facts.
- **Windows update models** define `WindowsInventory`, `Manageability`, update categories, history, reboot signals, management signals, and the supporting value types.
- **OS updates report services** consume OS update information for scheduled reporting and publication. They are responsible for service lifecycle and delivery, not for changing the platform reader's compile-time behavior.
- **OS info reporting** provides broader operating-system identity data and should not be treated as a replacement for the update inventory.
- **Package-manager update services** manage package update orders and status transitions. Their domain is distinct from the Windows platform inventory, although both can participate in the client's overall update experience.

Because the source component is supplied by the OpenFrame OSS Library, changes to Windows inventory semantics must be coordinated with the library version consumed by the OpenFrame client.

## Operational Behavior

### Snapshot Semantics

Each call creates a fresh inventory snapshot. The `read_at` timestamp identifies when collection completed, while `read_duration_ms` measures the elapsed collection time. Consumers should not assume that the snapshot remains current after the call returns.

### Unsupported Platforms

`None` is the explicit result for non-Windows targets. Consumers should branch on the optional result before attempting to display Windows update state, derive Windows-specific remediation, or publish a Windows inventory report.

### Uncertain Facts

A readable fact may contain a value, an absent value, or an error state depending on the underlying model. Consumers should preserve this distinction. In particular, an unavailable registry, service, or CIM reading should not automatically be interpreted as a clear machine-management signal.

### Manageability Is A Gate

A manageable result means that the collected conditions do not identify a supported blocking reason. It does not guarantee that every future update operation will succeed, that network access is available, or that an update is currently applicable. Callers still need to handle update-agent failures, changing policies, restart requirements, and delivery outcomes.

## Failure And Safety Considerations

The manageability gate is intentionally conservative around external management and system protection. WSUS, Group Policy, MDM, Configuration Manager, write filters, disabled update services, and pre-boot BitLocker input can all interfere with unattended update control, so these signals produce a non-manageable result.

The module reports facts and a decision; it does not remove policies, alter registry state, disable security controls, or force a reboot. Remediation belongs to higher-level workflows and must respect the machine's management authority.

## Testing Guidance

Tests for this module should cover both compile-time platform behavior and Windows decision logic:

1. Verify that non-Windows builds return `None` and do not require Windows-only providers.
2. Verify that a complete supported inventory produces `Manageable`.
3. Verify each blocking reason independently, including unsupported editions, unsupported builds, WSUS, Group Policy, MDM, Configuration Manager, disabled services, write filters, and BitLocker pre-boot input.
4. Verify that multiple detections are deduplicated and returned as a stable reason collection.
5. Verify that unreadable readings are not treated as affirmative evidence that the machine is safe to manage.
6. Verify that reboot signals distinguish direct indicators from the derived `RebootPending` result.
7. Verify that optional Defender, BitLocker, and write-filter data can be absent without invalidating the inventory shape.

## Maintenance Notes

When extending this module, keep the public platform contract small and preserve the `Option<(WindowsInventory, Manageability)>` shape unless all callers can be migrated together. New Windows signals should be added to the inventory model first, then incorporated into the manageability gate with an explicit reason and tests for known, unknown, and conflicting states.

Changes should also be reviewed against the client services that consume OS update reports, the Windows update model definitions, and the pinned OpenFrame OSS Library version. Avoid moving Windows-specific dependencies into the cross-platform entry point; target-specific code should remain behind the Windows compilation boundary.
