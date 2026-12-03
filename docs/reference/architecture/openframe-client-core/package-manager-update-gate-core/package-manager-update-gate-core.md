# Package Manager Update Gate Core

## Overview

The Package Manager Update Gate Core module is the conservative decision layer used before a package-manager update is applied to an installed application. It resolves a package reference into an application identity, captures a fresh process snapshot, and returns either a clear-to-update verdict or a blocking reason.

The module is implemented in the OpenFrame client library and consumed by the client service at runtime. Its source is [`services/package_manager/update_gate/mod.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/package_manager/update_gate/mod.rs). The implementation is part of the `openframe_agent_lib` Cargo artifact consumed by the OpenFrame client.

The gate is intentionally fail-closed: if the package cannot be resolved, the process snapshot cannot be obtained, or the package manager is outside the supported gate integrations, the result is `Blocked` rather than `Clear`.

## Responsibilities

Package Manager Update Gate Core has five primary responsibilities:

1. Represent the resolved identity of a package installation.
2. Resolve supported package references into an application identity.
3. Capture running processes without blocking the asynchronous caller.
4. Compare the resolved installation with running process images.
5. Return a stable, inspectable update decision and blocking reason.

It does not install packages, terminate processes, or choose an update order. Those concerns belong to the surrounding package-manager update workflow and its command handlers.

## Architecture Overview

The module separates slow or platform-specific discovery from the deterministic decision step. Resolution and process discovery can run independently; `check` combines their results and delegates successful inputs to the decision implementation.

```mermaid
flowchart LR
    PackageRef["Package Reference"] --> Resolve["resolve"]
    Resolve --> Identity["App Identity"]
    ProcessSource["Operating System Process Table"] --> Snapshot["snapshot"]
    Snapshot --> Processes["Running Processes"]
    Identity --> Check["check"]
    Processes --> Check
    Check --> Decision["Gate Decision"]
    Decision --> Clear["Clear"]
    Decision --> Blocked["Blocked"]
```

## Core Data Model

### Package References

The input package type has three variants:

- `Winget { id }` identifies a Windows package by its winget identifier.
- `Brew { kind, name }` identifies a Homebrew formula or cask.
- `Choco { id }` identifies a Chocolatey package.

The gate does not currently resolve every package-manager variant. In the supplied implementation, Homebrew formulas are treated as packages with no application process to gate, Windows winget packages are resolved on Windows, and Homebrew casks are resolved on macOS. Unsupported combinations produce `Undetermined::ManagerUnsupported`.

### Application Identity

`AppIdentity` describes what the package manager and operating system indicate about the installation:

- `NoApp` means the package installs nothing that runs as an application. A Homebrew formula follows this path and is immediately clear.
- `App { install_dir, main_images }` identifies an application installation directory and the executable names that are considered its main images.

`MainImages` has two forms:

- `Derived(Vec<String>)` contains file names discovered directly under `Contents/MacOS` for an application bundle. Matching is case-insensitive.
- `Unknown` means no main image could be derived. In this case, any qualifying process under the installation directory is treated as a holder.

The `app_bundle` helper constructs an application identity by reading `Contents/MacOS`, retaining regular files, and sorting the resulting names. It does not include executables from nested helper bundles in the derived list.

### Process Snapshot

Each `RunningProcess` contains:

- The process identifier.
- The executable image path.
- The parent executable image when it can be read.
- Whether Windows Service Control Manager started the process.
- The Windows session identifier when available.

The snapshot implementation refreshes executable paths and parent relationships from the operating system process table. It marks a process as a service on Windows when its parent executable is `services.exe`. Service status is always false off Windows, where parent relationships are not treated as service indicators.

### Gate Decisions

`GateDecision` has two outcomes:

- `Clear` indicates that no qualifying process currently holds the installation.
- `Blocked(BlockReason)` indicates that the update must not proceed.

A blocked decision has one of two reasons:

- `Running { holders }` lists processes holding the application, including their process IDs, image paths, and optional sessions.
- `Undetermined(reason)` records why the gate could not establish a safe answer.

## Resolution Flow

The asynchronous `resolve` function maps a `PackageRef` to an `AppIdentity`:

```mermaid
flowchart TD
    Start["Package Reference"] --> Kind{{"Supported Gate Variant?"}}
    Kind -->|"Homebrew formula"| NoApp["AppIdentity::NoApp"]
    Kind -->|"Windows winget"| Winget["Resolve with Windows Resolver"]
    Kind -->|"macOS Homebrew cask"| Brew["Resolve with macOS Resolver"]
    Kind -->|"Other variant"| Unsupported["ManagerUnsupported"]
    Winget --> App["AppIdentity::App"]
    Brew --> App
    NoApp --> Clear["Clear During Decision"]
    Unsupported --> Held["Blocked as Undetermined"]
```

The platform-specific branches are compiled conditionally. The Windows winget resolver is available only on Windows, and the Homebrew cask resolver is available only on macOS. A package reference that reaches a branch unavailable on the current target is treated as unsupported rather than guessed.

The module defines a 120-second resolution timeout constant for the gate subsystem. The supplied core file establishes that limit for the surrounding resolver implementation; the platform-specific resolver behavior is not duplicated here.

## Process-Matching Algorithm

The decision step evaluates an already-resolved identity against a fresh process list.

### No-App Packages

`AppIdentity::NoApp` returns `Clear` without looking for application holders. This is appropriate for a formula or other package that does not install an application process.

### Application Packages

For `AppIdentity::App`, a process becomes a holder only when all of the following conditions are true:

1. Its executable image is under the resolved installation directory.
2. It is not a service process.
3. Its parent image is absent or is not the same image as the process itself, compared case-insensitively.
4. If main images were derived, the executable file name matches one of those names case-insensitively.
5. If main images are unknown, the process is accepted after the preceding checks.

The parent-image comparison prevents a process from being counted when it is represented as its own parent image. Missing parent information does not disqualify a process, because the snapshot may be unable to read a parent that has already exited or whose executable path is unavailable.

```mermaid
flowchart TD
    Process["Running Process"] --> Under["Image Under Install Directory?"]
    Under -->|"No"| Ignore["Ignore"]
    Under -->|"Yes"| Service["Started as Service?"]
    Service -->|"Yes"| Ignore
    Service -->|"No"| SelfParent["Parent Image Equals Process Image?"]
    SelfParent -->|"Yes"| Ignore
    SelfParent -->|"No"| Names["Main Images Known?"]
    Names -->|"Yes"| Match["Image Name Matches Main Image?"]
    Names -->|"No"| Holder["Record Holder"]
    Match -->|"No"| Ignore
    Match -->|"Yes"| Holder
```

If no holders remain after filtering, the decision is `Clear`. Otherwise, the decision is `Blocked(BlockReason::Running)` and includes every holder that passed the filters.

## End-To-End Decision Flow

`check` is the boundary between discovery and policy. It accepts the result of identity resolution and the result of process discovery rather than performing either operation itself.

```mermaid
sequenceDiagram
    participant Workflow as Update Workflow
    participant Resolver as Identity Resolver
    participant Snapshotter as Process Snapshotter
    participant Gate as Gate Core
    participant Decision as Decision Logic
    Workflow->>Resolver: Resolve package reference
    Workflow->>Snapshotter: Capture current processes
    Resolver-->>Gate: Identity result
    Snapshotter-->>Gate: Process result
    Gate->>Gate: Check both results
    alt Either discovery result failed
        Gate-->>Workflow: Blocked with Undetermined reason
    else Both results succeeded
        Gate->>Decision: Evaluate identity and processes
        Decision-->>Gate: Clear or Running holders
        Gate-->>Workflow: Return gate decision
    end
```

The failure path is deliberately conservative. If either result is an error, `check` clones that error into `BlockReason::Undetermined` and does not attempt partial matching with the other result.

## Error Semantics

`Undetermined` distinguishes operational uncertainty from an application that is actively running:

- `NotInstalled` means the package is not installed.
- `ManagerUnsupported` means the package-manager and package kind are not supported by this gate.
- `NoInstallLocation` means a usable installation directory could not be found.
- `Resolver(String)` contains a platform resolver failure.
- `Snapshot(String)` contains a failure while obtaining the process snapshot, including failure to join the blocking task.

All of these reasons block the update. Callers can use the variant to decide whether to retry, report a configuration issue, or present a process-related explanation.

## Asynchronous Execution

Process enumeration is synchronous at the operating-system API boundary, while the public `snapshot` function is asynchronous. It uses Tokio's blocking-task facility to keep process enumeration off the asynchronous runtime worker. A task-join failure is converted to `Undetermined::Snapshot`.

This design gives the surrounding update workflow an asynchronous interface without making the process scan itself asynchronous or exposing platform-specific process-table details.

## Integration With Package Updates

Within the OpenFrame client, this module sits between package-update request handling and package installation. The surrounding package-manager update components provide the package reference and update lifecycle, while Package Manager Update Gate Core answers whether the target application is safe to replace at the time of evaluation.

The gate's output is particularly useful for:

- Preventing updates while an application executable is running.
- Reporting the exact process holders that caused a block.
- Treating unresolved installations and incomplete process data as safe-to-stop conditions rather than silently proceeding.
- Supporting different package-manager and operating-system resolution strategies behind one common decision API.

The gate does not itself publish status, persist update state, stop tools, or restart services. Those responsibilities remain with the client update, package-manager, reporting, and process-control services that orchestrate the larger workflow.

## Platform Behavior

### Windows

Windows winget package identities are resolved through the platform-specific winget implementation. Process records may include Windows sessions and service-process detection. Processes started by Service Control Manager are excluded from application-holder results.

### macOS

Homebrew casks are resolved through the platform-specific Homebrew implementation. Application bundles are represented through `Contents/MacOS`, and main executable names are matched without regard to case. Homebrew formulas are represented as `NoApp` and therefore do not block on running application images.

### Other Platforms

The supplied resolver branches do not define a supported package-manager path for other platforms. Such inputs produce an undetermined, blocked result unless another platform-specific implementation is added.

## Invariants And Safety Properties

The module maintains several useful invariants:

- A successful gate check never returns `Blocked(Undetermined(_))`; uncertainty is produced only when discovery fails.
- A package without an application identity is clear by definition.
- A running service process is not treated as an application holder.
- Derived main-image matching is case-insensitive and uses the executable file name rather than the complete path.
- Unknown main images broaden detection rather than weakening it.
- An empty `Contents/MacOS` directory produces `MainImages::Unknown`, so the gate remains conservative.
- Holder details preserve the process ID, image path, and session information needed for diagnostics.

## Extension Points

New package-manager support should resolve into the existing `AppIdentity` model rather than introducing a separate decision path. A resolver should report `NotInstalled`, `NoInstallLocation`, or `Resolver` when it cannot produce a reliable identity.

If a platform needs a different application-layout rule, it should still provide either a precise `Derived` image list or `Unknown`. Returning `Unknown` is safer than returning an incomplete list because it causes any qualifying process under the installation directory to block the update.

Changes to holder filtering should preserve the fail-closed behavior and should be evaluated against at least these cases:

- No-app packages.
- An application with no derived main images.
- A matching main executable.
- An unrelated executable under the same installation directory.
- A service process under the installation directory.
- A process with no readable parent image.
- A self-referential parent image.
- Resolution failure.
- Process snapshot failure.

## Summary

Package Manager Update Gate Core provides a small, deterministic safety boundary for package updates. Platform-specific resolvers identify the installation, the process snapshotter captures current execution state, and the decision logic applies conservative matching rules. The resulting `Clear` or `Blocked` decision gives the package-update workflow enough information to proceed safely or explain why an update must wait.
