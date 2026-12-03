# Package Manager Core

Package Manager Core is the platform-neutral registry and capability layer for package-manager operations in the OpenFrame client. It identifies which package manager owns a package, reports whether supported managers and their dependencies are available, and provides the shared types used by package adoption, package updates, reporting, and update-gate decisions.

The implementation is supplied by the `openframe_agent_lib` artifact from OpenFrame OSS Library. The source for this module is [package manager core in OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/package_manager/mod.rs).

## Purpose and Scope

Package Manager Core does not install, update, or remove packages itself. Instead, it establishes the vocabulary and detection boundary used by the surrounding package-management services:

- `ManagerId` identifies the supported package-manager families: Brew, Choco, and Winget.
- `Presence` represents a three-state probe result: Present, Absent, or Unknown.
- `Dependency` identifies an auxiliary capability required by a present manager.
- `ManagerId::of` maps a package reference to its owning manager.
- `ManagerId::presence` probes whether a manager is available on the current host.
- `Dependency::manager` and `Dependency::presence` associate dependencies with their manager and probe their availability.
- `is_supported` is re-exported from the support module as the public support check for the package-manager subsystem.

The module also exposes the common manager and dependency inventories through `ManagerId::ALL` and `Dependency::ALL`.

## Position in the Client Architecture

The module sits below package-manager workflows and above operating-system-specific detection mechanisms. Package adoption and package-update runners consume its types and capability results, while the underlying probes use local filesystem, Windows Registry, PowerShell, and executor facilities.

```mermaid
flowchart TD
    PackageCommands["Package adoption and update commands"] --> PackageWorkflows["Package Manager workflows"]
    PackageWorkflows --> Core["Package Manager Core"]
    Core --> PackageRef["Package references"]
    Core --> ManagerInventory["Manager and dependency inventories"]
    Core --> PresenceProbes["Presence probes"]
    PresenceProbes --> BrewProbe["Brew filesystem probe"]
    PresenceProbes --> ChocoProbe["Choco Windows installation probe"]
    PresenceProbes --> WingetProbe["Winget PowerShell probe"]
    PresenceProbes --> DependencyProbe["Winget client module probe"]
    Core --> Reports["Package reports and update-gate decisions"]
```

## Public Model

### `ManagerId`

`ManagerId` is a serializable, ordered enumeration of supported package managers:

| Variant | Serialized value | Detection platform | Package reference form |
|---|---|---|---|
| `Brew` | `BREW` | macOS-oriented | `PackageRef::Brew` |
| `Choco` | `CHOCO` | Windows | `PackageRef::Choco` |
| `Winget` | `WINGET` | Windows | `PackageRef::Winget` |

Serialization uses uppercase names through `serde(rename_all = "UPPERCASE")`. The ordering and equality derives allow manager identifiers to be compared and used in ordered collections.

`ManagerId::ALL` is the canonical inventory and contains all three variants in the order `Brew`, `Choco`, `Winget`. Consumers should use this inventory instead of maintaining a second list.

### `Presence`

`Presence` deliberately has three states:

| State | Meaning | Typical consumer behavior |
|---|---|---|
| `Present` | The manager or dependency was positively found | The workflow may consider the capability available |
| `Absent` | The probe completed and did not find the capability | The workflow can distinguish an unavailable capability from a probe failure |
| `Unknown` | The platform is unsupported or the probe could not produce a reliable answer | The workflow should avoid treating the result as either installed or missing |

The `Unknown` state is important for cross-platform code. For example, Choco and Winget are reported as `Unknown` on non-Windows targets rather than `Absent`, because their Windows-specific installation rules cannot be evaluated there.

### `Dependency`

`Dependency` describes software that a package manager needs in addition to its primary executable. The current inventory contains one dependency:

| Dependency | Owning manager | Presence rule |
|---|---|---|
| `WingetClientModule` | `ManagerId::Winget` | The all-users `Microsoft.WinGet.Client` PowerShell module is present |

The dependency is serialized with screaming-snake-case names, so `WingetClientModule` is represented as `WINGET_CLIENT_MODULE`. `Dependency::ALL` is the canonical dependency inventory.

## Core Operations

### Mapping Packages to Managers

`ManagerId::of(package: &PackageRef) -> ManagerId` performs an exhaustive mapping from the package model to its manager:

```mermaid
flowchart LR
    Input["PackageRef"] --> Kind{{"Package kind?"}}
    Kind -->|"Brew"| Brew["ManagerId::Brew"]
    Kind -->|"Choco"| Choco["ManagerId::Choco"]
    Kind -->|"Winget"| Winget["ManagerId::Winget"]
```

This operation is a classification step, not an availability check. A package can map to a manager even when that manager is not installed on the host.

### Checking Manager Presence

`ManagerId::presence(self) -> Presence` dispatches to the manager-specific probe:

1. Brew checks whether any configured path in the private Brew path inventory exists.
2. Choco checks its Windows installation location and executable.
3. Winget executes a bounded PowerShell probe.
4. Non-native platforms return `Unknown` for Windows-only managers.

```mermaid
sequenceDiagram
    participant Workflow as Package workflow
    participant Core as Package Manager Core
    participant Probe as Platform probe
    participant Host as Host operating system
    Workflow->>Core: Request manager presence
    Core->>Probe: Select manager-specific probe
    Probe->>Host: Inspect paths, registry, or PowerShell
    Host-->>Probe: Probe result
    Probe-->>Core: Present, Absent, or Unknown
    Core-->>Workflow: Presence
```

### Checking Dependency Presence

`Dependency::manager` links a dependency back to the manager that owns it. `Dependency::presence` runs the dependency-specific probe independently of the manager probe. This separation allows a host to have Winget present while still lacking the all-users Winget client module.

## Platform Detection Details

### Brew

The Brew probe checks whether at least one path in the private `brew::PATHS` list exists. It does not execute Brew and does not inspect package metadata. The result is therefore a lightweight filesystem-based availability check.

The Brew implementation is conditionally allowed to remain unused on non-macOS builds. This keeps the shared module compilable across targets while preserving the platform-specific implementation for macOS.

### Choco

On Windows, the Choco probe:

1. Reads `ChocolateyInstall` from `HKEY_LOCAL_MACHINE\\SYSTEM\\CurrentControlSet\\Control\\Session Manager\\Environment`.
2. Falls back to the `ProgramData` environment variable, or `C:\\ProgramData` when that variable is unavailable.
3. Checks for `bin\\choco.exe` under the selected installation root.
4. Returns `Present` only when the executable exists.

On non-Windows targets, the probe returns `Unknown` without attempting a filesystem or registry interpretation.

### Winget

On Windows, the Winget probe executes a PowerShell script that:

1. Queries the `Microsoft.DesktopAppInstaller` AppX package.
2. Obtains its installation location.
3. Confirms that `winget.exe` exists in that location.
4. Exits with code `0` for presence and `1` for absence.

The probe uses user privilege and a timeout of 60 seconds. A timeout, the executor setup-failure code `85`, or any unrecognized return code produces `Unknown`. This prevents execution infrastructure failures from being misreported as a missing package manager.

On non-Windows targets, Winget presence is `Unknown`.

### Winget Client Module

The `WingetClientModule` probe is Windows-only and intentionally counts only an all-users installation. It resolves the `ProgramFiles` directory, defaulting to `C:\\Program Files`, then searches under:

```text
WindowsPowerShell\\Modules\\Microsoft.WinGet.Client
```

A dependency is considered present when at least one version directory contains `Microsoft.WinGet.Client.psd1`. A copy located only in an individual user's Documents directory does not satisfy the probe because it would not be available to every user of the client.

## Supported Workflow Relationships

Package Manager Core is shared by the following responsibilities represented in the module tree:

| Responsibility | Relationship to Package Manager Core |
|---|---|
| Package adoption | Uses manager identity, package references, and capability state while adopting an existing package installation |
| Package updates | Uses manager identity and presence information before ordering or running updates |
| Package update orders | Persists and transitions update work independently, using core classifications as input |
| Package update status | Reports outcomes such as rejected or superseded work based on workflow decisions |
| Package reports | Publishes manager and package state collected from the client |
| Package-manager state | Stores or derives manager state from the core model |
| Update gate | Decides whether an update can proceed when host or application conditions are not fully determined |
| Client command listeners | Receive package-adopt and package-update commands and hand them to the package workflows |

These relationships describe the architectural boundary. The supplied core source defines the identifiers and probes; the detailed installation, update ordering, status, and reporting behavior belongs to the surrounding modules.

## State and Decision Semantics

The three-valued presence result supports conservative decision-making:

```mermaid
stateDiagram-v2
    [*] --> Unknown
    Unknown --> Present: Probe confirms capability
    Unknown --> Absent: Probe completes without capability
    Present --> Present: Recheck succeeds
    Present --> Unknown: Probe times out or is indeterminate
    Absent --> Present: Manager or dependency becomes available
    Absent --> Unknown: Probe becomes indeterminate
```

A workflow should not collapse `Unknown` into `Absent`. Doing so could trigger unnecessary dependency installation, reject a valid operation on an unsupported platform, or hide a transient executor failure.

## Serialization and Compatibility

`ManagerId` and `Dependency` are serializable for use in reports, messages, and persisted workflow data. Their wire formats are intentionally stable and uppercase:

```json
{
  "manager": "WINGET",
  "dependency": "WINGET_CLIENT_MODULE",
  "presence": "Present"
}
```

The example illustrates the manager and dependency naming conventions. `Presence` itself does not derive `Serialize` in this module, so any serialized presence representation is controlled by the model or reporting layer that contains it. Consumers should therefore use the owning message contract rather than assuming the illustrative field names are a complete wire schema.

## Error Handling and Safety

Package Manager Core favors explicit uncertainty over optimistic assumptions:

- Unsupported platforms return `Unknown` for platform-specific managers and dependencies.
- PowerShell timeouts return `Unknown` rather than `Absent`.
- Executor setup failures return `Unknown`.
- Unrecognized Winget exit codes return `Unknown`.
- Choco falls back to a conventional installation path only when the registry value is missing or blank.
- The Winget client-module check requires an all-users installation to avoid reporting a capability that is unavailable to other users.

The probes are observational. They do not install managers, modify the Registry, change environment variables, or alter package state.

## Operational Flow

The following flow shows how a package operation can use the core layer without making the core responsible for the operation itself:

```mermaid
flowchart TD
    Command["Package command"] --> Reference["Parse PackageRef"]
    Reference --> Identify["ManagerId::of"]
    Identify --> Probe["ManagerId::presence"]
    Probe --> Decision{{"Presence result?"}}
    Decision -->|"Present"| Dependency["Check required dependencies"]
    Decision -->|"Absent"| Reject["Defer or reject according to workflow policy"]
    Decision -->|"Unknown"| Indeterminate["Preserve indeterminate state"]
    Dependency --> Execute["Package workflow executes manager-specific action"]
    Execute --> Report["Report result"]
```

## Testing Considerations

Tests for this module should cover both classification and platform semantics:

- Every `PackageRef` variant maps to the expected `ManagerId`.
- `ManagerId::ALL` contains each supported manager exactly once.
- `Dependency::ALL` contains every declared dependency exactly once.
- Choco and Winget return `Unknown` on non-Windows builds.
- Brew presence follows the configured path inventory.
- Choco recognizes the registry-provided installation root and its fallback.
- Winget distinguishes present, absent, timeout, setup failure, and unexpected exit status.
- The Winget client module requires the module manifest in an all-users location.
- Serialization remains uppercase for manager and dependency identifiers.

Because the implementation uses target-specific compilation, platform-specific tests should run on the corresponding operating system or use narrowly scoped probe abstractions in higher-level tests.

## Extension Guidelines

When adding a package manager or dependency:

1. Add a new `ManagerId` variant and update `ManagerId::ALL`.
2. Extend `ManagerId::of` for the corresponding `PackageRef` variant.
3. Add a presence branch with platform-specific compilation where necessary.
4. Return `Unknown` when the current platform cannot evaluate the probe reliably.
5. Add dependencies to `Dependency`, `Dependency::ALL`, `Dependency::manager`, and `Dependency::presence`.
6. Preserve the existing uppercase serialization conventions.
7. Add tests for positive, negative, unsupported-platform, and indeterminate outcomes.
8. Keep installation and update side effects in the package workflow modules rather than in the core detection layer.

## Summary

Package Manager Core provides the stable capability vocabulary for the OpenFrame client's package-management system. It maps package references to Brew, Choco, or Winget, detects manager and dependency presence with platform-aware probes, and preserves uncertainty when detection is unsupported or unreliable. Package adoption, update execution, reporting, and update-gate services build their policies on this layer while retaining responsibility for side effects and workflow state.
