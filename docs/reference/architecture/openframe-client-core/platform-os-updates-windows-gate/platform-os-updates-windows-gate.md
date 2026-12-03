# Platform Os Updates Windows Gate

## Overview

The Platform Os Updates Windows Gate module determines whether a Windows device is eligible for OpenFrame operating-system update management. It evaluates a `WindowsInventory`, combines operating-system facts with management and security signals, and returns either `Manageable` or `NotManageable` with a deterministic list of blocking reasons.

The module is implemented by the `manageability` function in the OpenFrame OSS Library's `openframe_agent_lib` artifact. The tenant repository runs this library code through the OpenFrame client. The implementation is platform-specific and intentionally acts as a safety gate: it refuses to classify a machine as manageable when required facts are unreadable or when a conflicting management, servicing, edition, version, or encryption condition is detected.

Source implementation: [gate.rs in OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/platform/os_updates/windows/gate.rs)

## Purpose And Scope

Platform Os Updates Windows Gate is responsible for the policy decision only. It does not collect Windows inventory, modify registry values, change service start modes, disable encryption, or install updates. Those responsibilities belong to the surrounding Windows OS update inventory and reporting flow.

The gate answers one question:

> Can this inventory be safely treated as manageable by the OpenFrame OS update workflow?

A positive result requires every evaluated condition to be acceptable. Any negative signal is accumulated rather than returned immediately, allowing callers and operators to see all known reasons at once.

## Position In The Client Architecture

The module sits between Windows inventory collection and OS update reporting or execution. Its principal input is the `WindowsInventory` model, and its principal output is the `Manageability` model with zero or more `NotManageableReason` values.

```mermaid
flowchart LR
    Inventory["Windows Inventory"] --> Gate["Platform Os Updates Windows Gate"]
    Gate --> Decision["Manageability Decision"]
    Decision --> Report["OS Updates Report"]
    Decision --> Workflow["OS Update Workflow"]
    System["Windows System Facts"] --> Inventory
    Management["Management Signals"] --> Inventory
    Security["BitLocker And Write Filter Facts"] --> Inventory
```

The gate is part of the OpenFrame client core supplied by the OpenFrame OSS Library, rather than tenant-specific Java service code. The tenant consumes the library at the pinned `openframe_agent_lib` version `v0.0.5`.

## Core API

### `manageability`

```text
manageability(inventory: &WindowsInventory) -> Manageability
```

The function is pure with respect to its observable behavior: it reads the supplied inventory, does not mutate it, and returns a decision. Internally it uses a `BTreeSet` so duplicate reasons are collapsed and the final reason collection is ordered deterministically.

### Input: `WindowsInventory`

The function reads these inventory areas:

| Inventory Area | Signals Used By The Gate | Effect |
|---|---|---|
| `system` | Edition identifier, product type, current build | Establishes the Windows channel and validates the build. |
| `write_filter` | Current and next write-filter state | Blocks update management when either state is enabled. |
| `management.wu_policy` | Windows Update policy registry values | Detects group policy configuration. |
| `management.wu_au_policy` | Automatic Update policy values, including `UseWUServer` and `AUOptions` | Detects WSUS and group policy control. |
| `management.update_services` | Whether update services are managed | Detects WSUS-style service management. |
| `management.mdm_update_policies` | MDM update policy values | Blocks when MDM update policies are present. |
| `management.mdm_enrollments` | Enrollment provider and enrollment type | Blocks for non-built-in MDM enrollments. |
| `management.config_mgr_client` | Configuration Manager client presence | Blocks Configuration Manager-managed devices. |
| `management.service_start_types` | Start modes for `wuauserv` and `TrustedInstaller` | Blocks when either engine service is disabled or unreadable. |
| `bitlocker` | Protector types | Blocks when a pre-boot input protector is present. |

Each inventory reading can be successful or unreadable. The gate treats an unreadable reading conservatively and records `Unreadable`.

### Output: `Manageability`

The result has two conceptual forms:

- `Manageable`: no blocking reasons were found.
- `NotManageable { reasons }`: one or more distinct `NotManageableReason` values were found.

The result is therefore suitable both for a simple allow-or-block decision and for diagnostics or reporting that needs the complete reason set.

## Decision Algorithm

```mermaid
flowchart TD
    Start["Receive Windows Inventory"] --> System["Evaluate System Facts"]
    System --> Channel{"Supported Channel?"}
    Channel -->|"No"| UnsupportedEdition["Add Unsupported Edition"]
    Channel -->|"Yes"| Build["Parse Current Build"]
    Build --> BuildValid{"Build Supported?"}
    BuildValid -->|"No Or Unreadable"| BuildReason["Add Version Or Readability Reason"]
    BuildValid -->|"Yes"| Signals["Evaluate Management And Security Signals"]
    UnsupportedEdition --> Signals
    BuildReason --> Signals
    Signals --> Reasons{"Any Reasons?"}
    Reasons -->|"No"| Manageable["Return Manageable"]
    Reasons -->|"Yes"| Blocked["Return Not Manageable With Reasons"]
```

The implementation does not short-circuit after the first failure. For example, a device can simultaneously be blocked by an unsupported build, an MDM policy, and a disabled Windows Update service. All applicable reasons are returned.

## Windows Channel Classification

The gate classifies the system using `product_type` and `edition_id`:

| Channel | Accepted Product Type And Editions | Supported Builds |
|---|---|---|
| General | `WinNT` with Professional, Enterprise, Education, IoT Enterprise, or the listed variants; also `ServerNT` with `ServerRdsh` | Windows 10 build `19045` or any build at or above the Windows 11 first supported build. |
| LTSC | `WinNT` with `EnterpriseS`, `EnterpriseSN`, or `IoTEnterpriseS` | Builds `17763` and `19044`, or any build at or above `26100`. |
| Server | `ServerNT` or the domain-controller product type with a non-Azure Server edition | Builds `14393`, `17763`, and `20348`, or any build at or above `26100`. |

The following cases do not produce a channel and result in `UnsupportedEdition`:

- An unrecognized product type.
- An edition outside the approved general, LTSC, or server lists.
- Azure Server editions `ServerAzureEdition` and `ServerTurbine`.
- A server product that does not satisfy the server edition constraints.

The current build is parsed as an unsigned 32-bit integer. A non-numeric build produces `Unreadable`. A numeric build outside the channel's supported set produces `UnsupportedVersion`.

## Management And Servicing Gates

### Write Filters

If either the current write filter or the next-boot write filter is enabled, the gate adds `WriteFilter`. This prevents update management from proceeding when changes may be redirected or discarded by the operating-system write filter.

### WSUS And Windows Update Policy

The gate adds `Wsus` when either of these conditions is true:

- The automatic-update policy contains `UseWUServer` with numeric value `1`.
- Any reported update service is marked as managed.

The gate separately evaluates Windows Update and automatic-update policy values for `GroupPolicy`. Any policy entry is treated as group policy except the explicit neutral form where the name is `AUOptions` and the numeric value is `0`.

An unreadable policy reading contributes `Unreadable`; the gate does not assume that an unreadable policy is absent.

### MDM And Configuration Manager

The gate adds `Mdm` when either:

- The MDM update policy map is present and non-empty.
- There is an enrollment that is not one of the built-in enrollments identified by the provider and enrollment type pair.

The built-in enrollment pairs are:

| Provider ID | Enrollment Type |
|---|---:|
| `WMI_Bridge_SCCM_Server` | `12` |
| `Local Authority` | `28` |
| `Deploy Authority` | `30` |
| `Cloud Authority` | `31` |

A true `config_mgr_client` signal adds `ConfigMgr`. This is independent of the MDM checks, so a device can report both reasons.

### Update Engine Services

The gate checks the start types for two Windows services:

- `wuauserv`
- `TrustedInstaller`

A service is considered acceptable only when its start value is present and is not `4`, the Windows disabled start value. A missing service entry, a missing start value, or an explicitly disabled service adds `UpdateServiceDisabled`.

### BitLocker Pre-Boot Input

The gate adds `BitLockerPreBootInput` when BitLocker protector types include any of `2`, `4`, `5`, or `6`. These protector types indicate pre-boot input requirements that the update workflow treats as unsafe for unattended update management.

## Reading And Failure Semantics

The internal `known` helper centralizes error handling for inventory readings:

1. If a reading is an error, insert `Unreadable` into the reason set.
2. Return the successful value when available.
3. Return no value for an unreadable reading so the associated check cannot make a positive assumption from missing data.

This creates fail-closed behavior. A device is manageable only when all required evidence is readable and no blocking condition is present.

```mermaid
flowchart TD
    Reading["Read Inventory Signal"] --> Valid{"Reading Successful?"}
    Valid -->|"No"| Unreadable["Add Unreadable"]
    Valid -->|"Yes"| Check["Evaluate Signal"]
    Unreadable --> Continue["Continue Other Checks"]
    Check --> Continue
    Continue --> Final["Aggregate Reasons"]
```

## Reason Aggregation And Determinism

Reasons are collected in a `BTreeSet<NotManageableReason>`:

- Duplicate findings are emitted once.
- Findings from independent checks are combined.
- Ordering is stable according to the reason type's ordering implementation.
- The final set is converted into the reason list carried by `NotManageable`.

This makes reports reproducible and avoids making the result depend on the order in which checks happen to execute.

## Component Relationships

The current module exposes one public decision function and relies on the Windows OS update model for its types and constants. Neighboring components in the same client feature provide the broader flow:

| Related Component | Responsibility | Relationship To This Module |
|---|---|---|
| Platform Os Updates | Reads or coordinates OS update information at the platform boundary | Supplies the surrounding OS update capability. |
| Platform Os Updates Windows Model | Defines `WindowsInventory`, `Manageability`, `NotManageableReason`, `Reading`, and Windows fact structures | Supplies the input and output types consumed by the gate. |
| Platform Os Updates Windows Read | Collects Windows update inventory | Produces the facts that are evaluated here. |
| Services Os Updates Report | Builds an OS update report | Can use the gate result when preparing device update state. |
| Services Os Updates Report Publisher | Publishes OS update reports | Transports the outcome to the service side. |
| OpenFrame Client Core Java OS Update Services | Handles server-side OS update scheduling and service integration | Consumes the broader client-reported OS update state rather than implementing this Rust decision. |

These relationships are described by module names and supplied component boundaries; this document does not assume additional local documentation files exist.

## End-To-End Data Flow

```mermaid
sequenceDiagram
    participant Collector as Windows Inventory Reader
    participant Model as Windows Update Model
    participant Gate as Platform Os Updates Windows Gate
    participant Report as OS Updates Report Flow
    participant Server as OpenFrame Services
    Collector->>Model: Build WindowsInventory
    Model->>Gate: Call manageability
    Gate->>Gate: Validate channel and build
    Gate->>Gate: Check management and security signals
    Gate-->>Report: Return Manageability
    Report->>Server: Publish OS update state
```

The gate does not contact the server and does not perform remediation. Its output is a local classification that can be included in the report generated by the surrounding OS update services.

## Operational Interpretation

### Manageable

`Manageable` means the supplied inventory passed every check. It does not mean that an update is available, that an update will succeed, or that the device has no pending reboot. It means the device is not known to be blocked by this gate.

### Not Manageable

`NotManageable` means at least one safety or compatibility constraint was detected. Operators should inspect every returned reason rather than acting only on the first item. In particular, `Unreadable` indicates an inventory or permissions problem and should not be interpreted as proof that the underlying feature is configured.

## Testing Considerations

The implementation includes a Rust test module in `gate_tests.rs` alongside `gate.rs`. Tests for this module should cover:

- Every accepted general, LTSC, and server channel.
- Rejection of unsupported editions and Azure Server editions.
- Numeric and non-numeric build values.
- Lower supported boundaries and unsupported gaps between known builds.
- Current and next write-filter states.
- WSUS markers, managed services, group policy exceptions, and MDM signals.
- Built-in versus external MDM enrollments.
- Configuration Manager presence.
- Missing and disabled engine-service start values.
- BitLocker protector types that do and do not indicate pre-boot input.
- Multiple simultaneous reasons and deterministic reason ordering.
- Unreadable readings across each inventory area.

## Limitations And Maintenance Notes

- Supported editions and build thresholds are encoded as constants in the library implementation. Windows release policy changes require a library update and corresponding tests.
- The gate depends on the semantics of `WindowsInventory` and its `Reading` wrapper. Changes to inventory collection or error representation can change manageability outcomes.
- Policy detection is intentionally conservative. New or unexpected policy values can result in `GroupPolicy`, and missing service start values can result in `UpdateServiceDisabled`.
- Azure Server editions are explicitly excluded even when their product type resembles other server installations.
- The module does not distinguish why a service start value is missing; callers receive the broader `UpdateServiceDisabled` reason and, where applicable, `Unreadable`.

## Summary

Platform Os Updates Windows Gate is the fail-closed eligibility boundary for Windows operating-system update management in the OpenFrame client. It classifies the Windows channel, validates the build, detects competing management systems, checks update engine availability, accounts for write filters and BitLocker pre-boot input, and returns a stable aggregate decision. Because the code is supplied by the OpenFrame OSS Library, changes to this behavior should be made and reviewed in that library, then consumed by the tenant at its pinned client artifact version.
