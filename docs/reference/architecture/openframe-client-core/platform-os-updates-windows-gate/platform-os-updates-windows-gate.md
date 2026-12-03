# Platform Os Updates Windows Gate

## Overview

The Platform Os Updates Windows Gate module determines whether Windows operating-system updates can be managed by the OpenFrame client. It evaluates a previously collected `WindowsInventory` and returns either `Manageable` or `NotManageable` with a stable, ordered list of `NotManageableReason` values.

The module is implemented by the `manageability` function in the OpenFrame OSS Library's Windows OS-update platform code. In this repository, that library code runs as part of the `openframe-client` artifact. The implementation is intentionally a decision gate: it does not install updates, change registry values, modify services, or remediate the machine.

Source implementation: [gate.rs in OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/platform/os_updates/windows/gate.rs)

## Purpose And Scope

Platform Os Updates Windows Gate protects update workflows from operating on machines whose Windows edition, build, management policy, update services, storage filters, or encryption configuration is incompatible with the client's update-management assumptions.

Its responsibilities are to:

- Classify the Windows installation into a supported update channel.
- Validate the current Windows build for that channel.
- Detect write filters that can discard update changes.
- Detect WSUS, Group Policy, MDM, and Configuration Manager control.
- Verify that the Windows Update and TrustedInstaller services are not disabled.
- Detect BitLocker pre-boot input protectors that make automated update handling unsafe.
- Preserve all applicable failure reasons instead of stopping at the first failure.

Its responsibilities do not include collecting inventory, publishing an OS-update report, scheduling an update, or applying remediation. Those concerns belong to the surrounding Windows inventory and OS-update services.

## Position In The Client Architecture

The module sits between Windows inventory collection and update authorization. The inventory reader supplies `WindowsInventory`; the gate evaluates the inventory; the resulting `Manageability` value can then be carried by the OS-update reporting and authorization flow.

```mermaid
flowchart LR
    Reader["Windows Inventory Reader"] --> Inventory["WindowsInventory"]
    Inventory --> Gate["Platform Os Updates Windows Gate"]
    Gate --> Decision["Manageability Decision"]
    Decision --> Report["OS Updates Report"]
    Decision --> Authorization["OS Update Authorization"]
    Gate --> Model["Windows OS Update Model"]
```

The gate is part of the `openframe-client-core` platform area and depends directly on the Windows OS-update model types, including `WindowsInventory`, `SystemFacts`, `Manageability`, `NotManageableReason`, `RegValue`, and the `Reading` wrapper used for fallible inventory fields.

## Architecture Overview

```mermaid
flowchart TD
    subgraph input["Inventory Inputs"]
        System["System Facts"]
        Filter["Write Filter Facts"]
        Management["Management Signals"]
        BitLocker["BitLocker Facts"]
    end
    subgraph gate["Manageability Evaluation"]
        Channel["Edition And Product Channel"]
        Build["Build Compatibility"]
        Policies["Policy And Management Checks"]
        Services["Update Service Checks"]
        Protection["BitLocker Protection Check"]
        Reasons["Ordered Failure Reasons"]
    end
    Result["Manageability"]
    System --> Channel
    Channel --> Build
    System --> Build
    Filter --> Policies
    Management --> Policies
    Management --> Services
    BitLocker --> Protection
    Channel --> Reasons
    Build --> Reasons
    Policies --> Reasons
    Services --> Reasons
    Protection --> Reasons
    Reasons --> Result
```

## Core Entry Point

### `manageability`

`manageability(inventory: &WindowsInventory) -> Manageability` is the public decision function.

The function creates a `BTreeSet<NotManageableReason>` and evaluates independent categories of evidence. A set is used while evaluating so that duplicate detections collapse into one reason and the final result is deterministic. When evaluation finishes:

- An empty set returns `Manageability::Manageable`.
- A non-empty set returns `Manageability::NotManageable` with the set converted into an ordered collection.

A single machine can therefore be rejected for multiple independent causes, such as an unsupported build and an active WSUS policy.

## Windows Channel Classification

The gate maps system facts to one of three internal channels: `General`, `Ltsc`, or `Server`.

| Product Type | Edition Condition | Channel | Notes |
|---|---|---|---|
| `WinNT` | One of the general editions | General | Includes Professional, Enterprise, Education, IoT Enterprise, and multi-session `ServerRdsh`. |
| `WinNT` | `EnterpriseS`, `EnterpriseSN`, or `IoTEnterpriseS` | LTSC | Long-Term Servicing Channel builds use a separate compatibility list. |
| `ServerNT` | `ServerRdsh` | General | The multi-session edition is treated as a general-client channel. |
| `ServerNT` or domain-controller product type | Edition starts with `Server`, excluding Azure Server editions | Server | Azure editions `ServerAzureEdition` and `ServerTurbine` are excluded. |
| Any other combination | No channel | Unsupported | Produces `UnsupportedEdition`. |

The general edition list includes `Professional`, `ProfessionalN`, `ProfessionalWorkstation`, `ProfessionalWorkstationN`, `ProfessionalEducation`, `ProfessionalEducationN`, `Enterprise`, `EnterpriseN`, `Education`, `EducationN`, `IoTEnterprise`, and `ServerRdsh`.

### Channel Decision Flow

```mermaid
flowchart TD
    Start["Read Product Type And Edition"] --> GeneralCheck{{"General Edition?"}}
    GeneralCheck -->|"Yes"| General["General Channel"]
    GeneralCheck -->|"No"| LtscCheck{{"LTSC Edition?"}}
    LtscCheck -->|"Yes"| Ltsc["LTSC Channel"]
    LtscCheck -->|"No"| ServerCheck{{"Supported Server Edition?"}}
    ServerCheck -->|"Yes"| Server["Server Channel"]
    ServerCheck -->|"No"| Unsupported["Unsupported Edition"]
```

## Build Compatibility

After channel classification, `current_build` is parsed as an unsigned 32-bit integer. A parsing failure produces `Unreadable`. A parsed build that is not supported by the selected channel produces `UnsupportedVersion`.

| Channel | Supported Builds |
|---|---|
| General | Windows 10 build `19045` or any build at least `WINDOWS_11_FIRST_BUILD`. |
| LTSC | Builds `17763` or `19044`, or any build at least `26100`. |
| Server | Builds `14393`, `17763`, or `20348`, or any build at least `26100`. |

The implementation deliberately uses exact matches for the older supported builds and a lower-bound check for newer builds. The value of `WINDOWS_11_FIRST_BUILD` is supplied by the Windows OS-update model module.

## Management And Safety Checks

### Inventory Readability

Every checked inventory field is wrapped in a `Reading<T>`. The internal `known` helper applies a common policy:

1. If the reading is an error, insert `Unreadable`.
2. If the reading is successful, return its value for further checks.
3. If the reading is an error, skip the field-specific check because no reliable value is available.

This means an unreadable field is fail-closed. The gate does not treat missing evidence as proof that the machine is manageable.

### Write Filters

If write-filter facts are available and either `current_enabled` or `next_enabled` is true, the gate adds `WriteFilter`. A write filter can cause an apparently successful update to be discarded when the system reboots.

### WSUS And Update Service Management

The gate adds `Wsus` when either of these conditions is true:

- The Windows Update automatic-update policy contains `UseWUServer` with numeric value `1`.
- Any reported update service is marked as managed.

The check is based on the parsed registry representation `RegValue::Number(1)`, not on a textual representation of the value.

### Group Policy

The gate inspects both Windows Update policy maps: `wu_policy` and `wu_au_policy`. It adds `GroupPolicy` when any present entry is not exactly the special allowed pair `AUOptions = 0`.

Consequently, a policy map containing only `AUOptions` with numeric value `0` does not by itself block manageability. Any other policy entry, or a different value for `AUOptions`, does.

### Mobile Device Management

The gate adds `Mdm` when either of the following is true:

- `mdm_update_policies` is present and non-empty.
- There is an enrollment that is not one of the four built-in enrollments:
  - `WMI_Bridge_SCCM_Server`, type `12`
  - `Local Authority`, type `28`
  - `Deploy Authority`, type `30`
  - `Cloud Authority`, type `31`

This distinction prevents the built-in enrollment records from being treated as external MDM management while still blocking unknown or organization-managed enrollments.

### Configuration Manager

When `config_mgr_client` is successfully read as `true`, the gate adds `ConfigMgr`.

### Disabled Update Services

The gate checks two engine services:

- `wuauserv`
- `TrustedInstaller`

A service is considered disabled when its start-type map does not contain a start value other than `4`, the Windows disabled start code. Missing service data therefore fails closed and adds `UpdateServiceDisabled`.

### BitLocker Pre-Boot Input

When BitLocker facts are available, the gate checks protector types `2`, `4`, `5`, and `6`. If any of those pre-boot input protector types is present, it adds `BitLockerPreBootInput`.

This check does not reject BitLocker generally. It targets configurations that require pre-boot user input and may prevent unattended operating-system update flows.

## End-To-End Decision Flow

```mermaid
flowchart TD
    Begin["Begin With WindowsInventory"] --> SystemRead["Read System Facts"]
    SystemRead --> SystemKnown{{"System Facts Readable?"}}
    SystemKnown -->|"No"| UnreadableSystem["Add Unreadable"]
    SystemKnown -->|"Yes"| Edition["Classify Edition And Product Type"]
    Edition --> ChannelKnown{{"Supported Channel?"}}
    ChannelKnown -->|"No"| UnsupportedEdition["Add UnsupportedEdition"]
    ChannelKnown -->|"Yes"| ParseBuild["Parse Current Build"]
    ParseBuild --> BuildValid{{"Build Supported?"}}
    BuildValid -->|"No Or Unreadable"| BuildReason["Add Version Or Readability Reason"]
    BuildValid -->|"Yes"| Filters["Check Write Filters"]
    UnreadableSystem --> Filters
    UnsupportedEdition --> Filters
    BuildReason --> Filters
    Filters --> Policies["Check WSUS, Group Policy, MDM, And ConfigMgr"]
    Policies --> Services["Check Update Service Start Types"]
    Services --> Encryption["Check BitLocker Pre-Boot Protectors"]
    Encryption --> Empty{{"Any Reasons?"}}
    Empty -->|"No"| Manageable["Return Manageable"]
    Empty -->|"Yes"| NotManageable["Return NotManageable With Ordered Reasons"]
```

## Reason Aggregation

The following table summarizes the reasons emitted by this module.

| Reason | Trigger |
|---|---|
| `Unreadable` | Any required `Reading<T>` is an error, or `current_build` cannot be parsed. |
| `UnsupportedEdition` | Product type and edition do not map to a supported channel. |
| `UnsupportedVersion` | The parsed build is outside the channel's supported build set. |
| `WriteFilter` | The current or next write filter is enabled. |
| `Wsus` | `UseWUServer` is `1`, or an update service is externally managed. |
| `GroupPolicy` | Windows Update policy contains a non-exempt setting. |
| `Mdm` | Non-empty MDM update policy data or a non-built-in enrollment exists. |
| `ConfigMgr` | Configuration Manager client is reported as present. |
| `UpdateServiceDisabled` | `wuauserv` or `TrustedInstaller` is absent from the usable start-type data or has start type `4`. |
| `BitLockerPreBootInput` | A monitored pre-boot input protector type is present. |

Reasons are deduplicated. For example, a machine with both a managed update service and `UseWUServer = 1` receives one `Wsus` reason, not two.

## Interaction With Adjacent Components

The module's direct code dependency is the Windows OS-update model, particularly the types and constants imported from `windows::model`. The surrounding client uses related modules for different lifecycle stages:

- `platform-os-updates-windows-read` is responsible for producing the Windows inventory consumed by this gate.
- `platform-os-updates` provides the higher-level OS-update platform entry point.
- `os-updates-message` defines report and authorization payloads used when the decision is communicated beyond the client.
- `os-updates-report` and `os-updates-report-publisher` transform and publish collected OS-update state.
- `os-updates-report-run-manager` schedules recurring report collection.

These modules are named here to clarify boundaries. No local documentation links are added because their documentation files were not part of this generation run.

## Operational Characteristics

### Fail-Closed Evaluation

Unreadable evidence produces `Unreadable` and prevents the corresponding positive manageability conclusion. This is important for registry, service, enrollment, and system-fact collection because a missing value can otherwise be mistaken for an unmanaged machine.

### Deterministic Results

The `BTreeSet` makes the reason collection deterministic and removes duplicates. Consumers can safely present or serialize the returned reason list without relying on inventory traversal order.

### Pure Decision Logic

`manageability` only reads its argument and constructs a result. It has no network, filesystem, registry-write, service-control, or process-spawning side effects. This makes the gate suitable for unit testing with synthetic inventories.

## Testing Guidance

The source file declares a sibling test module in `gate_tests.rs`. Tests should cover both individual predicates and combinations of reasons, including:

- Each supported general, LTSC, and server channel.
- Unsupported editions and excluded Azure Server editions.
- Invalid build strings and unsupported builds.
- Current and next write-filter enablement.
- WSUS detection through both `UseWUServer` and managed services.
- The `AUOptions = 0` policy exemption and non-exempt policy entries.
- Built-in versus external MDM enrollments.
- Configuration Manager presence.
- Missing and disabled `wuauserv` or `TrustedInstaller` start types.
- BitLocker protector types that do and do not require pre-boot input.
- Multiple simultaneous failures and deterministic reason ordering.
- Unreadable readings for every major inventory category.

## Maintenance Considerations

When Windows support policy changes, update the constants and classification logic together:

1. Add or remove editions in the appropriate channel list.
2. Confirm the product-type and edition matching rules.
3. Update channel-specific build support.
4. Add tests for both newly supported and newly rejected cases.
5. Review whether new management signals should create a distinct `NotManageableReason` or map to an existing one.

Changes to the model's registry-value representation or `Reading<T>` error semantics must also be reviewed here because the gate relies on exact numeric matching and fail-closed readability behavior.
