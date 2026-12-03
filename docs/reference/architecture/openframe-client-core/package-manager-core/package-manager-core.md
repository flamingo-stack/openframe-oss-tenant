# Package Manager Core

Package Manager Core is the platform-neutral foundation for package-manager discovery in the OpenFrame client. It identifies the package manager associated with a package reference, reports whether supported managers and manager dependencies are present, and exposes the shared identifiers used by package adoption, package updates, reporting, and update-gating workflows.

The implementation is supplied by the `openframe_agent_lib` artifact from OpenFrame OSS Library. In this repository, it runs as part of the OpenFrame client rather than as an independently deployed service.

Source: [Package Manager Core implementation](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/package_manager/mod.rs)

## Purpose And Scope

Package Manager Core centralizes three decisions:

1. **Manager classification** — `ManagerId::of` maps a `PackageRef` to Brew, Chocolatey, or WinGet.
2. **Manager presence** — `ManagerId::presence` probes whether the selected package manager is available on the host.
3. **Dependency presence** — `Dependency::presence` checks prerequisites that a present manager may still require, currently the all-users WinGet client PowerShell module.

It also defines the shared `Presence` result, the complete manager list, the complete dependency list, and the timeout used by the asynchronous WinGet probe. Package installation, adoption, update ordering, status publication, and report scheduling are implemented by the surrounding package-manager services and consume these primitives.

## Architectural Position

The module is the common boundary between package identity and host capability checks. A package reference enters through the client service layer, is classified into a manager, and is then checked against platform-specific installation evidence. Downstream workflows can make a consistent decision without duplicating operating-system detection logic.

```mermaid
flowchart LR
    PackageRef["Package Reference"] --> Classifier["ManagerId::of"]
    Classifier --> Manager["ManagerId"]
    Manager --> Presence["ManagerId::presence"]
    Manager --> Dependency["Dependency::manager"]
    Dependency --> DependencyPresence["Dependency::presence"]
    Presence --> Result["Presence Result"]
    DependencyPresence --> Result
    Result --> Adopt["Package Adoption"]
    Result --> Update["Package Updates"]
    Result --> Report["Package Reports"]
    Result --> Gate["Update Gate"]
```

## Module Structure

The source file declares the package-manager subsystem and re-exports the support predicate:

- `adopt` handles package adoption workflows.
- `package_update` coordinates package update runs.
- `report_publisher` and `report_run_manager` publish and schedule package-manager reports.
- `state`, `status_outbox`, and `support` provide internal state, status delivery, and support checks.
- `update_gate` evaluates whether package-related updates may proceed.
- `brew` supplies Brew-specific probing and is compiled as dead-code-tolerant on non-macOS targets.

Package Manager Core itself contains the shared types and manager/dependency probes. It does not own the complete lifecycle of package operations.

## Core Types

### ManagerId

`ManagerId` is a serializable, ordered identifier for the supported package managers:

| Variant | Wire representation | Primary platform | Detection strategy |
|---|---|---|---|
| `Brew` | `BREW` | macOS | Checks known Brew paths for an existing installation. |
| `Choco` | `CHOCO` | Windows | Checks the Chocolatey installation root and `bin\\choco.exe`. |
| `Winget` | `WINGET` | Windows | Runs a PowerShell probe for the Microsoft Desktop App Installer package and `winget.exe`. |

The `ALL` constant provides the deterministic set `[Brew, Choco, Winget]`. The enum derives ordering and serialization, allowing it to be used in sorted collections and external reports.

### Presence

`Presence` distinguishes three states:

| State | Meaning |
|---|---|
| `Present` | The probe found sufficient evidence that the manager or dependency is installed. |
| `Absent` | The probe completed and found no qualifying installation. |
| `Unknown` | The platform does not support the probe, or the probe could not establish a reliable answer. |

`Unknown` is intentionally different from `Absent`. For example, Chocolatey on a non-Windows host and WinGet on a non-Windows host are unknown rather than absent. A timed-out or setup-failed WinGet probe is also unknown, preventing a transient execution problem from being treated as proof that WinGet is not installed.

### Dependency

`Dependency` describes a prerequisite that the backend can bootstrap when missing. The current set contains `WingetClientModule`, serialized as `WINGET_CLIENT_MODULE`.

`Dependency::manager` associates the dependency with `ManagerId::Winget`. Its presence check requires an all-users installation of the `Microsoft.WinGet.Client` PowerShell module. A module found only in an individual user's Documents directory does not qualify because other users and service contexts would not reliably be able to use it.

## Manager Classification Flow

`ManagerId::of` performs a total match over the package-reference variants:

```mermaid
flowchart TD
    Start["PackageRef"] --> Kind{{"Package Kind?"}}
    Kind -->|"Brew"| Brew["ManagerId::Brew"]
    Kind -->|"Choco"| Choco["ManagerId::Choco"]
    Kind -->|"Winget"| Winget["ManagerId::Winget"]
    Brew --> Classified["Classified Manager"]
    Choco --> Classified
    Winget --> Classified
```

This mapping keeps package-manager selection explicit. Callers do not need to inspect package-reference internals or infer a manager from a package name.

## Presence Detection

### Brew

The Brew probe checks the paths supplied by the internal Brew module. If any known path exists, the result is `Present`; otherwise it is `Absent`. The check is filesystem-based and does not execute a command, so it is asynchronous only because the common manager interface is asynchronous.

### Chocolatey

On Windows, the probe reads `ChocolateyInstall` from the machine-level environment registry. If that value is unavailable or blank, it falls back to the `ProgramData`-based Chocolatey directory. Presence requires `bin\\choco.exe` beneath the selected root.

On non-Windows targets, the result is `Unknown` because Chocolatey is not probed there.

### WinGet

On Windows, the probe executes a PowerShell script as the current user. The script locates the `Microsoft.DesktopAppInstaller` AppX package and verifies that its installation directory contains `winget.exe`.

The probe uses:

- `Privilege::User`, avoiding an elevation requirement for discovery.
- A timeout of `PRESENCE_PROBE_TIMEOUT_SECS`, currently 60 seconds.
- Return code `0` for `Present`.
- Return code `1` for `Absent`.
- Any other return code for `Unknown`.
- A timeout or setup-failure return code `85` for `Unknown`.

On non-Windows targets, WinGet is `Unknown`.

### Dependency Detection

The WinGet client module probe is Windows-only. It resolves the machine `ProgramFiles` directory, inspects `WindowsPowerShell\\Modules\\Microsoft.WinGet.Client`, and searches version directories for `Microsoft.WinGet.Client.psd1`. The dependency is present only when that manifest file is found.

```mermaid
flowchart TD
    Probe["Presence Probe"] --> Platform{{"Supported Platform?"}}
    Platform -->|"No"| Unknown["Presence::Unknown"]
    Platform -->|"Yes"| Evidence["Inspect Filesystem or Run Probe"]
    Evidence --> Outcome{{"Reliable Evidence?"}}
    Outcome -->|"Installed"| Present["Presence::Present"]
    Outcome -->|"Not Installed"| Absent["Presence::Absent"]
    Outcome -->|"Timed Out or Failed"| Unknown
```

## Public API Reference

| Symbol | Role |
|---|---|
| `ManagerId` | Supported package-manager identifier. |
| `ManagerId::ALL` | Ordered list of all supported managers. |
| `ManagerId::of` | Converts a `PackageRef` to its manager identifier. |
| `ManagerId::presence` | Asynchronously probes manager availability. |
| `Presence` | Tri-state detection result. |
| `Dependency` | Supported manager prerequisite identifier. |
| `Dependency::ALL` | List of known dependencies. |
| `Dependency::manager` | Maps a dependency to its owning manager. |
| `Dependency::presence` | Probes dependency availability. |
| `is_supported` | Re-exported support check for package-manager capability. |
| `PRESENCE_PROBE_TIMEOUT_SECS` | WinGet probe timeout, set to 60 seconds. |

## Interaction With Package Workflows

Package Manager Core is used as a capability layer rather than as an installation engine. A typical workflow is:

1. A package update or adoption request supplies a `PackageRef`.
2. The manager is selected with `ManagerId::of`.
3. The manager presence is checked.
4. Any manager-specific dependencies are checked through `Dependency`.
5. The surrounding workflow either proceeds, requests backend bootstrapping, reports an unavailable capability, or preserves an indeterminate result for later handling.
6. The package-manager reporting and status layers publish the resulting state.

```mermaid
sequenceDiagram
    participant Workflow as Package Workflow
    participant Core as Package Manager Core
    participant Host as Host Platform
    participant Reporter as Report or Status Layer
    Workflow->>Core: Classify PackageRef
    Core-->>Workflow: ManagerId
    Workflow->>Core: Check manager presence
    Core->>Host: Inspect paths or run platform probe
    Host-->>Core: Detection evidence
    Core-->>Workflow: Presence
    Workflow->>Core: Check required dependencies
    Core->>Host: Inspect dependency installation
    Host-->>Core: Dependency evidence
    Core-->>Workflow: Dependency Presence
    Workflow->>Reporter: Publish outcome or defer action
```

## Platform And Reliability Considerations

- **Tri-state results preserve uncertainty.** Callers should not collapse `Unknown` into `Absent`; doing so could trigger unnecessary remediation or incorrectly deny a supported operation.
- **Detection is intentionally conservative.** Chocolatey requires its executable, WinGet requires the AppX installation and executable, and the WinGet client module requires an all-users manifest.
- **Platform compilation controls behavior.** Windows-only registry, PowerShell, and filesystem logic is excluded from non-Windows builds. Non-applicable managers return `Unknown` rather than pretending to be missing.
- **The WinGet check can block for up to 60 seconds.** Callers should invoke it from an asynchronous task or workflow that can tolerate the probe timeout.
- **Manager identifiers are serialized in uppercase.** Consumers of reports and messages should use the serialized values rather than Rust variant spelling.
- **The manager list is explicit.** Adding a new package manager requires updating `ManagerId`, `ManagerId::of`, `ManagerId::ALL`, presence detection, serialization expectations, and any dependent workflow or reporting logic.

## Testing Considerations

The source includes a colocated test module in `mod_tests.rs`. Tests for this module should validate both classification and detection semantics:

- Every `PackageRef` variant maps to the expected `ManagerId`.
- `ManagerId::ALL` and `Dependency::ALL` remain complete and stable.
- Serialization uses the required uppercase forms.
- Unsupported platforms produce `Unknown` where specified.
- Missing manager executables produce `Absent`.
- A successful WinGet probe produces `Present`, while timeout, setup failure, and unexpected return codes produce `Unknown`.
- The dependency check does not accept a per-user copy when the all-users module is absent.

## Operational Summary

Package Manager Core provides a small, stable contract for package-manager capability detection across the OpenFrame client. Its key design choice is the distinction between absence and uncertainty. That distinction allows package adoption, package updates, reporting, and update gates to react safely to platform differences and probe failures while sharing one source of truth for manager identity and prerequisite ownership.
