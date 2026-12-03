# Platform Os Updates

The Platform Os Updates module provides the OpenFrame client with a platform-aware operating-system update inventory. Its public entry point, `read`, deliberately separates platform selection from Windows-specific collection: Windows hosts return an inventory and a manageability decision, while non-Windows hosts return no result.

The implementation is supplied by the `openframe_agent_lib` artifact from OpenFrame OSS Library, pinned by this repository to version `v0.0.5` for the Cargo dependency. The source file is [platform/os_updates/mod.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/platform/os_updates/mod.rs).

## Purpose and Scope

Platform Os Updates is an inventory boundary rather than an update installer. It gathers operating-system update state and determines whether automated update management is appropriate for a Windows machine. The result is designed for higher-level reporting and service workflows, including the client’s OS update report path.

The module has three responsibilities:

- Select the supported platform implementation at compile time.
- Read Windows update, reboot, policy, security, and system facts into `WindowsInventory`.
- Classify the inventory as `Manageable` or `NotManageable` with explicit exclusion reasons.

It does not itself publish a report, schedule a scan, install an update, or mutate Windows configuration.

## Module Architecture

```mermaid
flowchart TD
    Caller["OpenFrame Client Caller"] --> Read["platform::os_updates::read"]
    Read --> Platform{"Windows Target?"}
    Platform -->|"Yes"| Inventory["windows::read_inventory"]
    Inventory --> Facts["WindowsInventory"]
    Facts --> Gate["windows::manageability"]
    Gate --> Decision["Manageability"]
    Platform -->|"No"| Empty["None"]
    Facts --> Result["Some inventory and decision"]
    Decision --> Result
```

The `read` function is the module’s only core component. On Windows, it calls `windows::read_inventory`, passes the returned inventory to `windows::manageability`, and returns both values. On every other target, conditional compilation selects an implementation that returns `None` without attempting platform-specific access.

## Public Entry Point

### `read`

`read` returns an optional pair:

- `Some((WindowsInventory, Manageability))` on Windows.
- `None` on non-Windows targets.

The optional result is an explicit capability signal. A caller must distinguish “this platform does not provide this inventory” from a Windows inventory whose individual readings are unavailable or incomplete.

The function performs no caching. Each Windows call creates a fresh inventory, records the UTC read time, and measures collection duration in milliseconds.

## Windows Inventory Collection

The Windows reader assembles a `WindowsInventory` from several independent sources. Most source-backed fields use a reading wrapper so that an unavailable or failed observation can be represented without discarding the rest of the inventory.

```mermaid
flowchart LR
    Reader["read_inventory"] --> Wua["Windows Update Agent"]
    Reader --> Registry["Windows Registry"]
    Reader --> Machine["Machine and Service Probes"]
    Reader --> Cim["CIM Security Probes"]
    Wua --> Applicable["Applicable Updates"]
    Wua --> Scan["Scan Dates"]
    Wua --> History["Update History"]
    Wua --> Services["Update Services"]
    Registry --> Reboot["Reboot Signals"]
    Registry --> Policies["Management Policies"]
    Machine --> System["System Facts"]
    Machine --> Enrollment["Join and Enrollment State"]
    Cim --> Security["Defender, BitLocker, and Write Filter"]
    Applicable --> Inventory["WindowsInventory"]
    Scan --> Inventory
    History --> Inventory
    Reboot --> Inventory
    Policies --> Inventory
    Services --> Inventory
    System --> Inventory
    Enrollment --> Inventory
    Security --> Inventory
```

### Inventory Fields

`WindowsInventory` contains the following groups of information:

| Group | Contents | Operational Use |
| --- | --- | --- |
| Read metadata | UTC timestamp and collection duration | Freshness and diagnostics |
| System | `SystemFacts` | Edition and build compatibility checks |
| Applicable updates | `ApplicableSet` and `WindowsUpdate` items | Pending update visibility |
| Scan state | `ScanDates` | Last scan and scan freshness |
| History | `HistoryWindow` and `HistoryEntry` values | Recent installation and failure context |
| Reboot state | Raw `RebootSignals` and derived `RebootPending` | Determines whether a restart is pending or in progress |
| Management | `ManagementSignals` | Detects WSUS, policy, MDM, ConfigMgr, and service control |
| Defender | Optional `DefenderFacts` | Security posture context |
| BitLocker | Optional `BitLockerFacts` | Detects pre-boot interaction that affects unattended updates |
| Write filter | Optional `WriteFilterFacts` | Detects systems where writes may not persist |

`ApplicableSet` records whether update search succeeded, how long the search took, and the updates returned. This allows consumers to distinguish an empty update list from a failed search.

## Reboot Detection

The reader combines Windows Update Agent state with machine-level indicators. It captures:

- Whether Windows Update Agent reports a reboot requirement.
- Windows Update and Component-Based Servicing reboot-required keys.
- Component-Based Servicing reboot-in-progress state.
- Pending file rename entries.

These raw signals are converted into `RebootPending`, preserving a derived operational state while retaining the underlying evidence in `WindowsInventory.reboot`.

## Management Signals

`ManagementSignals` represents the controls that can prevent the client from safely managing updates directly. It includes Windows Update policy values, automatic-update policy values, user-experience settings, update policy settings, MDM policy values, MDM enrollments, domain and Entra join state, Configuration Manager presence, service start types, and update service metadata.

The manageability gate uses these readings conservatively. Unknown readings can contribute an `Unreadable` outcome rather than being treated as proof that the machine is safe to manage.

## Manageability Decision

The Windows gate returns one of two decisions:

```mermaid
flowchart TD
    Start["WindowsInventory"] --> Known["Validate known system and policy readings"]
    Known --> Reasons["Collect exclusion reasons"]
    Reasons --> EmptyReasons{"Reasons empty?"}
    EmptyReasons -->|"Yes"| Manageable["Manageable"]
    EmptyReasons -->|"No"| NotManageable["NotManageable with reasons"]
```

### `Manageable`

`Manageable` means the gate found no configured exclusion or unsupported condition in the available evidence. It does not mean that an update installation has occurred or that every inventory probe succeeded.

### `NotManageable`

`NotManageable` carries a list of `NotManageableReason` values. The gate can identify conditions such as:

- Unsupported Windows edition.
- Unsupported Windows version or an unreadable build.
- An enabled write filter.
- WSUS control.
- Group Policy control.
- MDM control.
- Configuration Manager presence.
- Disabled update services.
- BitLocker pre-boot input requirements.

The reasons are collected in an ordered set before being returned, preventing duplicate explanations when multiple signals identify the same management constraint.

## Manageability Rules

The current gate applies the following decision rules:

1. **System compatibility**: A known system must map to a supported Windows update channel and a supported build. Missing or malformed system values are treated as unreadable, while unsupported editions and builds receive distinct reasons.
2. **Write protection**: An active or next-boot-enabled write filter makes the host not manageable because update changes may not persist.
3. **WSUS detection**: An automatic-update policy selecting a WSUS server, or an update service marked as managed, produces a WSUS reason.
4. **Group Policy detection**: Non-default Windows Update policy values produce a Group Policy reason.
5. **MDM detection**: Non-empty MDM update policies or a non-built-in MDM enrollment produce an MDM reason.
6. **Configuration Manager detection**: Presence of the Configuration Manager client produces a ConfigMgr reason.
7. **Service availability**: Engine services that are disabled produce an update-service-disabled reason.
8. **BitLocker interaction**: Pre-boot input protectors produce a BitLocker pre-boot-input reason because unattended update workflows may require user interaction.
9. **Final classification**: No reasons yields `Manageable`; one or more reasons yields `NotManageable` with all collected reasons.

## Data Flow Through the Client

Platform Os Updates is normally a lower-level producer for the client’s OS update reporting flow. The module returns typed local data; a higher-level service can transform it into a transport message and publish it through the client’s normal reporting mechanisms.

```mermaid
sequenceDiagram
    participant Run as OS Update Report Run
    participant Read as Platform Os Updates
    participant Win as Windows Reader
    participant Gate as Manageability Gate
    participant Publish as Report Publisher
    Run->>Read: read()
    alt Windows target
        Read->>Win: read_inventory()
        Win-->>Read: WindowsInventory
        Read->>Gate: manageability(inventory)
        Gate-->>Read: Manageability
        Read-->>Run: Some(inventory, decision)
        Run->>Publish: transform and publish report
    else Non-Windows target
        Read-->>Run: None
    end
```

The source file establishes only the platform boundary and return shape. Report scheduling, message serialization, transport subjects, and publication policy belong to the higher-level client services and are intentionally outside this module.

## Platform Behavior

### Windows

Windows builds compile the reader and gate into the public entry point. A call performs a complete inventory read, derives manageability, and returns both values even when individual probes report unavailable data.

### Non-Windows Platforms

Non-Windows builds compile a small fallback implementation that returns `None`. This avoids invoking Windows Update Agent, registry, service, or CIM APIs on unsupported operating systems and gives callers a stable way to detect that OS update inventory is unavailable.

## Error and Freshness Considerations

The module favors partial, typed observations over an all-or-nothing read. Consumers should:

- Check the outer `Option` before interpreting the result.
- Inspect reading success or failure for each inventory area.
- Use `ApplicableSet.search_succeeded` when interpreting the update list.
- Use `read_at` and `read_duration_ms` to assess freshness and collection cost.
- Treat `NotManageable` reasons as an eligibility decision, not as an installation failure.
- Preserve the raw signals when diagnosing why a gate decision was made.

Because `read` performs a live collection, callers that run it periodically should own scheduling, concurrency control, and publication retry behavior.

## Relationship to Adjacent Client Capabilities

Platform Os Updates supplies the platform facts used by the client’s OS update reporting and service layers. Related responsibilities are separated as follows:

- The Windows reader owns OS-specific observation.
- The manageability gate owns eligibility classification.
- OS update message and report components own transport-facing representation.
- The report run manager owns scheduling.
- Platform update and package-management components own client or software update execution, not this inventory read.

This separation keeps inventory collection side-effect-limited and makes the non-Windows behavior explicit.

## Operational Guidance

When diagnosing an OS update report:

1. Confirm the client is running a Windows build before expecting a non-empty result.
2. Check the inventory timestamp and collection duration.
3. Confirm that the Windows Update search succeeded before interpreting applicable updates.
4. Review reboot signals and derived reboot state.
5. Inspect management signals and every `NotManageable` reason.
6. Check write-filter, BitLocker, and update-service facts when the machine appears technically healthy but remains ineligible.
7. Compare repeated reads to identify transient probe failures versus stable policy or hardware conditions.

## Source And Version

The documented implementation comes from OpenFrame OSS Library at commit `7a569d782b661df3a80986fb78063b66ec1c244b`, in `clients/openframe-client/src/platform/os_updates/mod.rs`. In this repository’s ecosystem, the client consumes the `openframe_agent_lib` Cargo artifact at version `v0.0.5`.
