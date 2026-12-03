# Package Manager Update Gate Decide

## Overview

The Package Manager Update Gate Decide module determines whether a package update may proceed while an application installed in a package-managed directory is running. It is a Rust decision function in the OpenFrame client library, supplied by the `openframe_agent_lib` artifact and executed by the client package-manager services.

The module is intentionally narrow: it does not stop processes, install packages, or publish status. Instead, it converts an application identity and a process snapshot into a `GateDecision` that the surrounding package-update gate can enforce.

Source implementation: [decide.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/package_manager/update_gate/decide.rs).

## Purpose and Scope

The Package Manager Update Gate Decide module protects application updates from replacing files that are actively in use. It answers one question:

> Are there qualifying user application processes below the package install directory that should block the update?

The decision is based on:

- The application identity, including its installation directory and known executable names.
- A snapshot of currently running processes.
- Whether each candidate is a service process.
- The candidate's parent image, when available.
- The process image path and session information.

The function does not infer an update policy, wait for processes to exit, terminate processes, or produce an undetermined result. Those responsibilities belong to the update-gate coordinator and package-update workflow around it.

## Position in the OpenFrame Client

This module is part of the package-manager update-gate path in the OpenFrame client library. The tenant repository consumes the library's `openframe_agent_lib` artifact at version `v0.0.5`; the implementation described here runs inside client processes rather than as a service endpoint in this repository.

The related package-manager responsibilities are separated as follows:

- **Package Manager Update Gate Core** defines `AppIdentity`, `GateDecision`, `BlockReason`, `Holder`, and the gate-level orchestration types.
- **Platform Process Snapshot** supplies `RunningProcess` values representing observed processes.
- **Package Manager Update Gate Decide** applies the process-selection rules and creates the final clear-or-blocked result.
- **Package Manager Package Update** manages update execution and restart signals after a gate decision is available.
- **Package Manager Package Update Status** reports rejected or superseded operations to the rest of the client workflow.

```mermaid
flowchart LR
    Identity["Application Identity"] --> Decide["Package Manager Update Gate Decide"]
    Snapshot["Running Process Snapshot"] --> Decide
    Decide --> Decision["Gate Decision"]
    Decision --> UpdateGate["Update Gate Coordinator"]
    UpdateGate --> PackageUpdate["Package Update Workflow"]
    Decision --> Status["Package Update Status"]
```

## Public API

### `decide`

```rust
pub fn decide(identity: &AppIdentity, processes: &[RunningProcess]) -> GateDecision
```

The function accepts borrowed inputs and returns an owned decision. It never mutates the supplied identity or process snapshot.

### Inputs

#### `AppIdentity::NoApp`

This variant represents a package, such as a package-manager formula, that does not install an application expected to run from an application directory. The function immediately returns `GateDecision::Clear`.

#### `AppIdentity::App`

This variant supplies:

- `install_dir`: the directory under which application images are expected to run.
- `main_images`: either a derived list of recognized executable names or `Unknown` when the main image cannot be identified reliably.

#### `RunningProcess`

Each process provides:

- `pid`: the process identifier copied into a blocking holder.
- `image`: the executable path used for directory and image-name matching.
- `parent_image`: an optional parent executable path.
- `is_service`: whether the process was started by the Windows service control manager.
- `session`: the Windows session identifier when available.

### Outputs

The result is one of two top-level variants:

- `GateDecision::Clear`: no qualifying process was found.
- `GateDecision::Blocked(BlockReason::Running { holders })`: one or more qualifying processes were found. Each `Holder` records the process ID, executable image, and optional session.

The broader gate model also defines `BlockReason::Undetermined`, but this function does not construct that variant. Missing parent-image data is treated as acceptable for candidate evaluation, and an unknown main-image set means that all otherwise qualifying images are considered.

## Decision Algorithm

The algorithm performs the following stages:

1. Destructure only `AppIdentity::App`. `NoApp` is immediately clear.
2. Keep processes whose image path is strictly below `install_dir`.
3. Exclude processes marked as services.
4. Exclude a process when its parent image is present and is the same image path, ignoring case. This prevents a self-parenting or equivalent process record from becoming a holder.
5. If main image names are derived, keep only processes whose executable basename matches one of those names, ignoring case. If main images are unknown, retain every process that passed the earlier filters.
6. Convert the remaining processes to `Holder` values.
7. Return `Clear` when the holder list is empty; otherwise return `Blocked(Running { holders })`.

```mermaid
flowchart TD
    Start["Start with identity and process snapshot"] --> AppCheck{"Application identity?"}
    AppCheck -->|"NoApp"| Clear["Return Clear"]
    AppCheck -->|"App"| PathCheck["Keep images strictly below install directory"]
    PathCheck --> ServiceCheck["Exclude service processes"]
    ServiceCheck --> ParentCheck["Exclude same-image parent records"]
    ParentCheck --> ImageCheck{"Main image names known?"}
    ImageCheck -->|"Derived"| NameCheck["Match executable basename"]
    ImageCheck -->|"Unknown"| Build["Build holders"]
    NameCheck --> Build
    Build --> HolderCheck{"Any holders?"}
    HolderCheck -->|"No"| Clear
    HolderCheck -->|"Yes"| Blocked["Return Blocked Running"]
```

## Path Matching Semantics

The private `is_under` helper implements the directory relationship used by `decide`.

Its behavior is deliberately stricter than a simple string prefix:

- Both paths are converted to lossy strings and lowercased, making comparison case-insensitive.
- Trailing backslash and forward-slash characters are removed from the directory string.
- An empty directory string never matches.
- The candidate path must have the directory as a prefix.
- The remaining suffix must contain at least one character after a path separator.
- The first suffix character must be either a backslash or a forward slash.

Consequently, a process image located exactly at the install directory is not considered below it, and a similarly named sibling directory is not accepted as a child. Both Windows and Unix-style separators are recognized.

```text
Install directory: C:\\Apps\\Example
Accepted image:   C:\\Apps\\Example\\bin\\example.exe
Rejected image:   C:\\Apps\\Example
Rejected image:   C:\\Apps\\Example-old\\example.exe
```

## Candidate Process Rules

### Install-directory containment

Only executable images strictly below the application install directory can block the update. Processes elsewhere on the machine are irrelevant to this decision.

### Service exclusion

Processes marked with `is_service` are excluded. The field identifies processes started by the Windows service control manager and is always false on non-Windows platforms. This prevents a service-hosted process from being treated as a user application holder by this function.

### Parent-image safeguard

When `parent_image` is absent, the process remains eligible. The source comment explains that the parent may have exited or its image may not be readable.

When `parent_image` is present, the function compares its string form with the process image string using a case-insensitive comparison. A process is excluded only when those values are equal. This is a narrow data-quality safeguard rather than a general process-tree traversal.

### Main-image filtering

For `MainImages::Derived(names)`, the function extracts the final path component from the process image using either slash character. It lowercases that basename and compares it with each configured name, also case-insensitively.

For `MainImages::Unknown`, no executable-name filtering is applied. Any non-service process under the install directory that passes the parent-image safeguard becomes a holder. This conservative behavior favors blocking when the application image cannot be identified.

## Data Flow and Result Construction

```mermaid
sequenceDiagram
    participant Runner as Package Update Runner
    participant Gate as Update Gate
    participant Decide as Decide Function
    participant Snapshot as Process Snapshot
    Runner->>Gate: Request package update
    Gate->>Snapshot: Read running processes
    Snapshot-->>Gate: RunningProcess values
    Gate->>Decide: Pass AppIdentity and snapshot
    Decide->>Decide: Filter paths, services, parents, and images
    Decide-->>Gate: Clear or Blocked with holders
    Gate-->>Runner: Continue or defer update
```

The final `Holder` values preserve the information needed by a caller to explain or coordinate the block:

| Field | Source | Purpose |
| --- | --- | --- |
| `pid` | `RunningProcess.pid` | Identifies the running process. |
| `image` | `RunningProcess.image` | Identifies the executable that caused the block. |
| `session` | `RunningProcess.session` | Preserves the Windows session when available. |

## Behavioral Cases

| Input condition | Result | Rationale |
| --- | --- | --- |
| Identity is `NoApp` | `Clear` | No application process is expected from the package. |
| App identity with no processes | `Clear` | There are no possible holders. |
| Processes exist only outside the install directory | `Clear` | Directory containment is required. |
| Matching process is a service | `Clear` for that process | Service processes are excluded. |
| Parent image is absent | Process remains eligible | Missing parent information is allowed. |
| Parent image equals process image ignoring case | Process is excluded | Prevents a self-parenting record from blocking. |
| Derived names do not contain the executable basename | Process is excluded | Known main images are required. |
| Main images are unknown | Process remains eligible after other filters | The module uses conservative blocking. |
| One or more holders remain | `Blocked(Running { holders })` | The update has active application users below its install directory. |

## Interaction with Update Operations

This module only decides. A caller must determine what to do with the result. A typical integration is:

```mermaid
flowchart LR
    Request["Package Update Request"] --> Snapshot["Capture Process Snapshot"]
    Snapshot --> Decide["Evaluate Update Gate"]
    Decide --> Clear["Clear"]
    Decide --> Running["Blocked: Running Holders"]
    Clear --> Install["Proceed with Package Installation"]
    Running --> Wait["Wait, notify, or retry"]
    Wait --> Snapshot
```

The decision should be treated as a point-in-time observation. A clear result does not reserve the install directory or guarantee that a process cannot start immediately afterward. Likewise, a blocked result does not terminate or otherwise alter the listed processes.

## Platform Considerations

- Path comparison supports both backslash and forward-slash separators and ignores case.
- Service exclusion is meaningful primarily on Windows because `RunningProcess::is_service` is always false off Windows.
- Session values may be unavailable on non-Windows platforms and are preserved as `None`.
- Parent-image information can be unavailable; absence does not cause an undetermined decision.
- Process snapshots can become stale after they are captured, so callers should coordinate any subsequent installation or retry behavior.

## Testing and Maintenance Notes

The source file includes a test module through `decide_tests.rs`. Changes to the decision logic should preserve coverage for at least these boundaries:

- `NoApp` versus `App` identities.
- Exact install-directory paths versus descendants.
- Sibling directories that share a textual prefix.
- Both path separator styles.
- Case-insensitive directory and executable matching.
- Service and non-service processes.
- Missing and self-equal parent images.
- Derived and unknown main-image sets.
- Empty holder lists and multiple-holder results.

When changing `Holder` or `GateDecision`, review the Package Manager Update Gate Core contract as well as callers that display, retry, or persist package-update status. When changing process fields, review the Platform Process Snapshot producer and all platform-specific snapshot implementations.

## Source and Version Context

The implementation is maintained in the OpenFrame OSS Library and is consumed here through the OpenFrame client artifact. The referenced source commit is `7a569d782b661df3a80986fb78063b66ec1c244b`. The tenant ecosystem records the Rust dependency as `openframe_agent_lib` version `v0.0.5`.
