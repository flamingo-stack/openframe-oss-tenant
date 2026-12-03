# Services Package Manager Core

## Introduction

The Services Package Manager Core module defines the platform-neutral vocabulary and detection primitives used by the OpenFrame Client's package-management services. It identifies the package manager associated with a package reference, reports whether a manager is available, and checks for manager-specific prerequisites that the backend may need to bootstrap.

The module is implemented in the upstream `openframe_agent_lib` client library and runs as part of the OpenFrame Client Core consumed by OpenFrame OSS Tenant. The tenant pins the upstream Rust artifact at version `v0.0.5` according to the repository's dependency metadata.

Source implementation: [package manager module](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/package_manager/mod.rs).

## Responsibilities

Services Package Manager Core is intentionally small, but it establishes contracts used by the package adoption and update workflows:

- Defines the supported manager identities: Brew, Choco, and Winget.
- Maps a `PackageRef` to its corresponding `ManagerId`.
- Defines a tri-state `Presence` result so an unavailable probe is not confused with a confirmed absence.
- Detects manager presence using operating-system-specific mechanisms.
- Defines manager prerequisites through `Dependency`.
- Associates each prerequisite with the manager that owns it.
- Exposes the supported-manager predicate from the package-management support module.
- Hosts the package-management submodules for adoption, package updates, reporting, state, status outbox processing, and update gating.

The module does not install a manager, execute package updates, or persist package state itself. Those responsibilities belong to the package-management services layered around these primitives.

## Module Structure

The Rust module declares the following package-management areas:

```text
package_manager
├── adopt
├── brew
├── package_update
├── report_publisher
├── report_run_manager
├── state
├── status_outbox
├── support
└── update_gate
```

`adopt`, `package_update`, reporting, and update-gate code use the core types defined here. The `brew` implementation is compiled as an internal module and is permitted to be unused on non-macOS targets. The `state`, `status_outbox`, and `support` modules remain internal implementation details, while `is_supported` is re-exported as part of the package-manager service boundary.

## Architecture Overview

The module sits between package models and higher-level package-management workflows. Package references provide the manager identity, the core performs capability and prerequisite detection, and specialized services use the result to decide whether adoption, update, or reporting work can proceed.

```mermaid
flowchart LR
    PackageRef["Package Reference"] --> ManagerId["Manager Identity"]
    ManagerId --> Presence["Manager Presence Probe"]
    Presence --> Workflow["Adoption and Update Workflows"]
    Dependency["Manager Dependency"] --> DependencyPresence["Dependency Presence Probe"]
    DependencyPresence --> Workflow
    Workflow --> Reports["Package Manager Reports"]
    Workflow --> Gate["Update Gate"]
```

## Core Types

### ManagerId

`ManagerId` is a serializable, ordered enumeration of supported package managers:

- `Brew` represents Homebrew.
- `Choco` represents Chocolatey.
- `Winget` represents Windows Package Manager.

Serialization uses uppercase names. The type also exposes `ManagerId::ALL`, a static slice containing all supported managers in the order Brew, Choco, and Winget.

`ManagerId::of(package)` derives the manager from a `PackageRef`:

| Package reference variant | Manager identity |
| --- | --- |
| `PackageRef::Brew` | `ManagerId::Brew` |
| `PackageRef::Choco` | `ManagerId::Choco` |
| `PackageRef::Winget` | `ManagerId::Winget` |

This mapping keeps manager selection centralized. Callers do not need to duplicate pattern matching over package-reference variants.

### Presence

`Presence` is a tri-state result:

| Value | Meaning |
| --- | --- |
| `Present` | The manager or dependency was positively detected. |
| `Absent` | The probe completed and did not find the manager or dependency. |
| `Unknown` | The platform does not support the probe, or the probe could not establish a reliable result. |

The `Unknown` state is important for cross-platform behavior. For example, Chocolatey and Winget are reported as `Unknown` on non-Windows targets rather than `Absent`, because those platforms cannot make a meaningful native presence determination.

### Dependency

`Dependency` describes software that a present manager may still require. The current dependency set contains one value:

- `WingetClientModule`, serialized as `WINGET_CLIENT_MODULE`.

`Dependency::ALL` provides the complete dependency list. `Dependency::manager()` associates the dependency with `ManagerId::Winget`, and `Dependency::presence()` checks whether the dependency is available.

The distinction between a manager and its dependency allows higher-level services to report or remediate an incomplete package-management environment instead of treating the manager itself as missing.

## Manager Detection

### Brew Detection

The Brew probe checks the paths listed by the internal `brew::PATHS` collection. If any configured path exists, the result is `Presence::Present`; otherwise it is `Presence::Absent`.

The code does not invoke Brew to perform a command-line check. It uses filesystem existence checks, which makes the probe lightweight and avoids requiring a package-management operation merely to determine availability.

### Chocolatey Detection

Chocolatey detection is implemented only on Windows. The probe:

1. Reads `ChocolateyInstall` from the machine-level Windows environment registry key.
2. Falls back to the `ProgramData` environment variable, or `C:\ProgramData` when that variable is unavailable.
3. Checks for `bin\choco.exe` beneath the resolved Chocolatey installation directory.
4. Returns `Present` when the executable exists and `Absent` otherwise.

On non-Windows targets, the probe returns `Unknown` without attempting filesystem or registry detection.

### Winget Detection

Winget detection is implemented only on Windows through a PowerShell probe. The script locates the `Microsoft.DesktopAppInstaller` AppX package, obtains its installation directory, and checks for `winget.exe` in that directory.

The probe runs through the platform executor with these constraints:

- Shell: PowerShell.
- Privilege: user.
- Timeout: `PRESENCE_PROBE_TIMEOUT_SECS`, set to 60 seconds.
- No arguments or additional environment variables.

The result-code mapping is:

| Probe result | `Presence` value |
| --- | --- |
| Exit code `0` | `Present` |
| Exit code `1` | `Absent` |
| Timeout | `Unknown` |
| Setup-failure exit code `85` | `Unknown` |
| Any other exit code | `Unknown` |

On non-Windows targets, Winget presence is always `Unknown`.

## Dependency Detection

`WingetClientModule` requires an all-users installation of the `Microsoft.WinGet.Client` PowerShell module. On Windows, the probe resolves the `ProgramFiles` directory, defaulting to `C:\Program Files`, and searches under:

```text
WindowsPowerShell\Modules\Microsoft.WinGet.Client
```

A dependency is considered present only when at least one version directory contains `Microsoft.WinGet.Client.psd1`. A copy in an individual user's Documents directory does not satisfy this check because the client needs the module available to all users.

On non-Windows targets, dependency presence is `Unknown`.

```mermaid
flowchart TD
    Start["Check Dependency"] --> Platform{{"Windows?"}}
    Platform -->|"No"| Unknown["Return Unknown"]
    Platform -->|"Yes"| ModulePath["Resolve Program Files Module Path"]
    ModulePath --> Manifest{{"Find Module Manifest?"}}
    Manifest -->|"Yes"| Present["Return Present"]
    Manifest -->|"No"| Absent["Return Absent"]
```

## Detection Flow

A typical caller first determines the manager from the package reference, then probes the manager and any dependencies associated with it.

```mermaid
sequenceDiagram
    participant Service as Package Service
    participant Ref as Package Reference
    participant Core as Package Manager Core
    participant OS as Operating System
    Service->>Core: ManagerId::of(package)
    Core->>Ref: Match package variant
    Ref-->>Core: Manager identity
    Service->>Core: manager.presence()
    Core->>OS: Run platform-specific presence probe
    OS-->>Core: Probe result
    Core-->>Service: Present, Absent, or Unknown
    Service->>Core: dependency.presence()
    Core->>OS: Check prerequisite
    OS-->>Core: Dependency result
    Core-->>Service: Dependency presence
```

## Interaction With Package Workflows

### Adoption

The package adoption workflow can use `ManagerId`, `Presence`, and `Dependency` to determine whether a package manager is available before attempting to adopt an existing installation. A missing manager should be distinguishable from an inconclusive probe so that the workflow can choose an appropriate status or remediation path.

### Updates

The package update workflow relies on the same manager identity and capability information before submitting or running update orders. The core module does not define update ordering or restart behavior; it supplies the environment facts that those services use when making decisions.

### Reporting

Package manager reporting can enumerate `ManagerId::ALL`, probe each manager, and publish a normalized view of the machine's package-management capabilities. The tri-state result preserves uncertainty in reports instead of converting unsupported-platform probes into false negatives.

### Update Gating

The update-gate area can use manager and dependency availability as one input to a broader decision. The core types are deliberately independent of gate policy: they report facts, while the gate decides whether an operation is allowed, blocked, or undetermined.

## Platform Behavior Matrix

| Capability | Windows | macOS | Other targets |
| --- | --- | --- | --- |
| Brew presence | Filesystem probe | Filesystem probe | Filesystem probe against configured paths |
| Chocolatey presence | Registry and executable probe | `Unknown` | `Unknown` |
| Winget presence | PowerShell and AppX probe | `Unknown` | `Unknown` |
| Winget Client module | All-users filesystem probe | `Unknown` | `Unknown` |

The Brew row describes the implementation mechanism rather than an assertion that Brew is available on every target. The result depends on whether one of the configured Brew paths exists.

## Error And Uncertainty Semantics

The core API intentionally returns values instead of raising errors for presence checks. This produces predictable behavior for capability discovery:

- `Present` means the probe found the expected installation evidence.
- `Absent` means the probe completed successfully but found no evidence.
- `Unknown` means the result cannot be trusted as either present or absent.

In particular, a Winget timeout is not treated as absence. This prevents transient executor or environment failures from triggering an incorrect bootstrap or a misleading diagnostic.

## Extensibility Considerations

Adding a new package manager requires coordinated changes in several places:

1. Add a variant to `ManagerId` and include it in `ManagerId::ALL`.
2. Extend `ManagerId::of` for the corresponding `PackageRef` variant.
3. Implement a platform-appropriate presence probe.
4. Add any manager-specific prerequisites to `Dependency` and `Dependency::ALL`.
5. Associate each prerequisite with its owning manager.
6. Update package adoption, update, reporting, and gate logic that enumerates managers or dependencies.
7. Add platform-specific tests for positive, negative, unsupported, and indeterminate probe outcomes.

The tri-state contract should be preserved for new probes. Unsupported platforms and probe failures should remain distinguishable from confirmed absence.

## Testing Focus

The source file includes a test module through `mod_tests.rs`. Tests for this module should validate both stable mappings and platform-specific behavior:

- Every `PackageRef` variant maps to the correct `ManagerId`.
- `ManagerId::ALL` contains every supported manager exactly once.
- `Dependency::manager()` associates `WingetClientModule` with Winget.
- Brew path detection handles present and absent paths.
- Chocolatey detection handles registry configuration, fallback paths, and missing executables on Windows.
- Winget maps exit codes, timeout, and setup failure to the documented `Presence` values.
- Non-native platform probes return `Unknown`.
- The all-users Winget Client module check requires the expected manifest file.

## Summary

Services Package Manager Core is the capability and identity layer for package management in the OpenFrame Client. It centralizes manager selection, platform-aware presence checks, and prerequisite detection while leaving adoption, update execution, persistence, reporting, and policy decisions to neighboring services. Its most important contract is the distinction between `Present`, `Absent`, and `Unknown`, which allows higher-level workflows to make safe decisions across Windows, macOS, and other targets.
