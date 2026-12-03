# Platform Os Updates Windows Gate

The Platform Os Updates Windows Gate module determines whether Windows operating-system updates can be managed safely by the OpenFrame client. It evaluates a Windows inventory, applies edition and build support rules, and checks management, storage, update-service, and BitLocker signals. The result is either `Manageable` or `NotManageable` with a deterministic list of reasons.

The implementation is provided by the `openframe_agent_lib` client library in OpenFrame OSS Library and runs as part of this repository's OpenFrame client. The source implementation is available in [gate.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/platform/os_updates/windows/gate.rs).

## Module Position

Platform Os Updates Windows Gate is a focused decision module beneath the Windows operating-system update platform code. It does not read the registry, query Windows services, or collect inventory itself. Those responsibilities belong to the Windows inventory-reading path. The gate consumes the resulting `WindowsInventory` value and produces a policy decision for downstream reporting or update orchestration.

```mermaid
flowchart LR
    InventoryReader["Windows Inventory Reader"] --> Gate["Platform Os Updates Windows Gate"]
    Gate --> Decision["Manageability Decision"]
    Decision --> Report["OS Updates Report"]
    Decision --> Orchestrator["Update Orchestration"]
    WindowsModel["Windows Update Model"] --> Gate
```

The module is part of the pinned OpenFrame OSS Library dependency used by this repository. The dependency relationship is:

```mermaid
flowchart TD
    Tenant["OpenFrame OSS Tenant"] --> Client["OpenFrame Client"]
    Client --> Library["OpenFrame OSS Library"]
    Library --> Gate["Windows Gate Implementation"]
    Gate --> Model["Windows Inventory Model"]
```

## Responsibilities

The `manageability` function is the public entry point. Its responsibilities are:

- Validate that the Windows edition and product type belong to a supported update channel.
- Validate that the current Windows build is supported for that channel.
- Reject systems with active or pending write filters.
- Reject systems controlled by WSUS, non-default Group Policy, MDM, or Configuration Manager.
- Reject systems where the Windows update engine services are disabled or unreadable.
- Reject systems whose BitLocker configuration requires pre-boot input protectors.
- Preserve unreadable inventory fields as an explicit `Unreadable` reason rather than treating missing data as safe.
- Return stable, deduplicated reasons in sorted order.

It deliberately does not install updates, change registry values, modify services, suspend BitLocker, or select individual update packages.

## Core Interface

### Input: Windows Inventory

The gate accepts a reference to `WindowsInventory`. The inventory aggregates both update state and manageability signals:

| Area | Relevant Fields | Gate Usage |
| --- | --- | --- |
| System identity | `system` | Determines update channel and supported build. |
| Write protection | `write_filter` | Blocks management when current or next boot write filtering is enabled. |
| Windows Update policy | `management.wu_policy`, `management.wu_au_policy` | Detects Group Policy and WSUS configuration. |
| Update services | `management.update_services`, `management.service_start_types` | Detects managed services and disabled engine services. |
| MDM | `management.mdm_update_policies`, `management.mdm_enrollments` | Detects non-built-in MDM control. |
| Configuration Manager | `management.config_mgr_client` | Detects ConfigMgr control. |
| Disk encryption | `bitlocker` | Detects pre-boot input protectors. |

Other inventory sections, including applicable updates, scan dates, update history, reboot signals, Defender facts, and timestamps, are carried through the inventory but are not directly used by this gate.

### Output: Manageability

The result is one of two variants:

- `Manageable`: no blocking reason was found.
- `NotManageable { reasons }`: one or more `NotManageableReason` values explain why management is unsafe or unsupported.

The reason set is accumulated in a `BTreeSet`, so duplicate findings collapse and the final vector has deterministic ordering. This is useful for stable reports, tests, and reconciliation logic.

## Decision Pipeline

The decision process is additive: every independently observable problem is collected before the final result is returned. An unreadable field contributes `Unreadable` and does not produce a potentially unsafe positive decision from that field.

```mermaid
flowchart TD
    Start["Windows Inventory"] --> System["Evaluate System Facts"]
    System --> Channel["Resolve Update Channel"]
    Channel --> Build["Check Supported Build"]
    Build --> Filter["Check Write Filter"]
    Filter --> Policy["Check Windows Update Policies"]
    Policy --> Mdm["Check MDM Signals"]
    Mdm --> ConfigMgr["Check ConfigMgr"]
    ConfigMgr --> Services["Check Update Services"]
    Services --> BitLocker["Check BitLocker Protectors"]
    BitLocker --> Reasons["Collect Unique Reasons"]
    Reasons --> Result["Return Manageability"]
```

## Windows Channel Classification

The private `channel` helper maps system facts to one of three update channels. Classification requires both the Windows product type and edition identifier to match an allowlist.

| Channel | Accepted Product Type | Accepted Editions |
| --- | --- | --- |
| General | `WinNT` | Professional variants, Enterprise variants, Education variants, `IoTEnterprise`, and `ServerRdsh`. |
| LTSC | `WinNT` | `EnterpriseS`, `EnterpriseSN`, and `IoTEnterpriseS`. |
| Server | `ServerNT`, or the domain-controller product type | Server editions except `ServerAzureEdition` and `ServerTurbine`. |

An edition that does not match these rules produces `UnsupportedEdition`. Azure server editions are intentionally excluded from the server channel.

## Supported Build Rules

After channel classification, `current_build` is parsed as an unsigned integer. A parse failure produces `Unreadable`. A parsed build is accepted according to the channel:

| Channel | Supported Builds |
| --- | --- |
| General | Windows 10 build `19045`, or Windows 11 builds at or above the library's `WINDOWS_11_FIRST_BUILD` threshold. |
| LTSC | Builds `17763` and `19044`, or builds at or above `26100`. |
| Server | Builds `14393`, `17763`, and `20348`, or builds at or above `26100`. |

A build outside the channel rule produces `UnsupportedVersion`. The gate compares the numeric build only; it does not use display version, release ID, UBR, architecture, cluster status, or installation type in this decision.

## Management And Policy Gates

### Write Filter

If the write-filter reading is available and either `current_enabled` or `next_enabled` is true, the gate adds `WriteFilter`. This protects against update work being lost or prevented by a write-protected system image.

### WSUS

The gate adds `Wsus` when either of the following is observed:

- The Windows Update automatic-update policy contains `UseWUServer` with numeric value `1`.
- At least one reported update service is marked as managed.

The policy check is deliberately value-specific for `UseWUServer`; unrelated registry values do not independently trigger the WSUS reason.

### Group Policy

The gate inspects both Windows Update policy maps. Any entry other than `AUOptions` with numeric value `0` adds `GroupPolicy`. Consequently, a policy map containing only the recognized neutral `AUOptions=0` combination does not block management, while any other configured value does.

### MDM

The gate adds `Mdm` if update-policy values are present in `mdm_update_policies`. It also examines MDM enrollments. Four built-in enrollment pairs are ignored:

- `WMI_Bridge_SCCM_Server` with enrollment type `12`
- `Local Authority` with enrollment type `28`
- `Deploy Authority` with enrollment type `30`
- `Cloud Authority` with enrollment type `31`

Any enrollment not matching one of those exact provider-and-type pairs is treated as externally managed and adds `Mdm`.

### Configuration Manager

A true `config_mgr_client` signal adds `ConfigMgr`. This check is independent of the MDM and WSUS checks, so multiple applicable management reasons can be returned together.

## Update-Service And Encryption Gates

### Update-Service Start Types

When service start types are readable, both `wuauserv` and `TrustedInstaller` must have a present start value different from `4`, the Windows disabled start value. If either service is missing, has no start value, or is explicitly disabled, the gate adds `UpdateServiceDisabled`.

This conservative behavior means incomplete service-start data cannot produce a false positive manageability result.

### BitLocker Pre-Boot Input

If BitLocker facts are available, the gate checks protector type identifiers against `2`, `4`, `5`, and `6`. If any matching pre-boot input protector is present, it adds `BitLockerPreBootInput`. The serialized reason name is `BITLOCKER_PRE_BOOT_INPUT`.

## Readability And Failure Semantics

Inventory fields use a reading wrapper that can represent a successful value or an error. The private `known` helper centralizes the failure policy:

1. If the reading is an error, insert `Unreadable`.
2. Return the value only when the reading is successful.
3. Allow the caller to continue evaluating other independent fields.

This creates a fail-closed decision for incomplete evidence while retaining as much diagnostic detail as possible. For example, an unreadable system reading contributes `Unreadable`, but a readable write filter or BitLocker reading can still contribute its own specific reason.

```mermaid
flowchart TD
    Reading["Inventory Reading"] --> Valid{{"Reading Successful?"}}
    Valid -->|"Yes"| Value["Evaluate Value"]
    Valid -->|"No"| Unreadable["Add Unreadable"]
    Value --> Continue["Continue Other Checks"]
    Unreadable --> Continue
    Continue --> Final["Final Decision"]
```

## Reason Composition

Multiple reasons are expected and meaningful. For example, a system can simultaneously be on an unsupported build, managed by WSUS, and have a disabled update service. The returned result communicates all observed blockers rather than stopping at the first failure.

| Reason | Meaning |
| --- | --- |
| `Unreadable` | Required evidence could not be read or parsed. |
| `UnsupportedEdition` | Product type and edition do not map to a supported channel. |
| `UnsupportedVersion` | The build is outside the channel's supported build set. |
| `WriteFilter` | Current or next-boot write filtering is enabled. |
| `Wsus` | Windows Update is controlled by WSUS or a managed update service. |
| `GroupPolicy` | Non-neutral Windows Update policy values are present. |
| `Mdm` | Update policy or enrollment indicates external MDM management. |
| `ConfigMgr` | Configuration Manager client management is detected. |
| `UpdateServiceDisabled` | `wuauserv` or `TrustedInstaller` is absent, unreadable, or disabled. |
| `BitLockerPreBootInput` | BitLocker has a protector requiring pre-boot input. |

## Component Interaction

The gate sits between inventory collection and OS update reporting. The Windows reader supplies the facts, the Windows model supplies the typed structures and reason enums, and the OS updates reporting path can serialize the outcome for the client service.

```mermaid
sequenceDiagram
    participant Reader as Windows Inventory Reader
    participant Gate as Windows Gate
    participant Model as Windows Model
    participant Reporter as OS Updates Reporter
    Reader->>Model: Build WindowsInventory
    Reader->>Gate: manageability(inventory)
    Gate->>Model: Read system and management signals
    Model-->>Gate: Typed readings and facts
    Gate-->>Reader: Manageability result
    Reader->>Reporter: Include manageability in OS updates report
```

## Operational Characteristics

- **Pure decision boundary:** `manageability` receives inventory and returns a value without performing external I/O.
- **Conservative defaults:** unreadable required inputs produce a blocking reason.
- **Deterministic output:** `BTreeSet` removes duplicates and stabilizes reason ordering.
- **Channel-aware support:** general, LTSC, and server systems use different build policies.
- **Composable diagnostics:** all applicable reasons are reported together.
- **Library ownership:** the implementation and Windows model are supplied by OpenFrame OSS Library, pinned by this repository at version `7.0.11` for the Maven library dependencies and consumed by the OpenFrame client artifact.

## Testing Considerations

The source file includes a colocated test module through `gate_tests.rs`. Tests should cover the decision boundaries rather than only the happy path:

- Every supported general, LTSC, and server edition class.
- Excluded Azure server editions and unknown product types.
- Exact legacy builds and minimum threshold builds.
- Malformed build strings.
- Read failures for each major reading category.
- Current and next write-filter states.
- WSUS registry values and managed update services.
- Neutral versus blocking Group Policy values.
- Built-in versus external MDM enrollments.
- ConfigMgr detection.
- Missing and disabled update-service start types.
- Each BitLocker pre-boot protector identifier.
- Multiple simultaneous reasons and stable ordering.

## Relationship To Adjacent Functionality

The gate should be understood alongside, but not confused with, the neighboring Windows update components:

- The Windows inventory reader gathers operating-system, policy, service, enrollment, write-filter, and BitLocker facts.
- The Windows model defines `WindowsInventory`, typed readings, update channels, and result enums.
- The broader OS updates module reads platform-specific inventory.
- The OS updates message and report components transform inventory and decisions into client-facing telemetry.
- Package-manager update gates address application package operations and are a separate policy boundary.

This module only answers whether Windows OS update management is currently suitable under the observed facts; it does not determine which updates are applicable or execute an update.

## Source And Version Context

- **Implementation:** `openframe-oss-lib/clients/openframe-client/src/platform/os_updates/windows/gate.rs`
- **Library:** OpenFrame OSS Library
- **Consumed artifact:** `openframe_agent_lib`
- **Source revision:** `7a569d782b661df3a80986fb78063b66ec1c244b`
- **Repository dependency version:** `7.0.11`, as recorded for the OpenFrame OSS Library dependency
- **Public entry point:** `manageability`
