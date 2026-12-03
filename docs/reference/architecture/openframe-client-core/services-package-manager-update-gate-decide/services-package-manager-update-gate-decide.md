# Services Package Manager Update Gate Decide

## Overview

The Services Package Manager Update Gate Decide module implements the decision step that determines whether an application-backed package may proceed with an update. It examines an application identity and a snapshot of running processes, then returns either a clear decision or a blocked decision containing the processes that currently hold the installation.

The module is part of the OpenFrame client package-manager update flow. It is implemented in the `openframe_agent_lib` Rust artifact from OpenFrame OSS Library and is consumed at runtime by the client packaged with OpenFrame OSS Tenant. The implementation is intentionally narrow: it does not stop processes, install packages, or publish status. It only evaluates the process snapshot and constructs a typed gate result.

Source implementation: [OpenFrame OSS Library `decide.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/package_manager/update_gate/decide.rs).

## Responsibilities

The Services Package Manager Update Gate Decide module is responsible for:

- Treating packages without an executable application as immediately clear.
- Identifying non-service processes running strictly below an application install directory.
- Excluding a process whose recorded parent image is the same image, ignoring case.
- Restricting candidates to derived main-image file names when that information is available.
- Preserving the process identifier, executable image, and operating-system session in each blocking holder.
- Returning a clear result when no qualifying process is found.
- Returning a running-process block when one or more qualifying holders remain.

It does not determine whether a package manager supports an operation, select an update source, mutate package-manager state, terminate processes, or retry a blocked update. Those concerns belong to adjacent package-manager services in the OpenFrame client library, such as package-manager update orchestration, order tracking, and status reporting.

## Position In the Update Flow

The gate decision is a pure evaluation stage between process discovery and update execution. A higher-level package-manager update flow supplies the `AppIdentity` and `RunningProcess` values, calls `decide`, and then interprets the resulting `GateDecision`.

```mermaid
flowchart LR
    Snapshot["Running process snapshot"] --> Decision["Services Package Manager Update Gate Decide"]
    Identity["Application identity"] --> Decision
    Decision --> Clear["GateDecision::Clear"]
    Decision --> Blocked["GateDecision::Blocked"]
    Clear --> Update["Continue package update"]
    Blocked --> Hold["Hold or report package update"]
```

In the wider client, the surrounding responsibilities are separated as follows:

- The process snapshot provider supplies process image, parent-image, service, and session facts.
- The update-gate core defines `AppIdentity`, `MainImages`, `GateDecision`, `BlockReason`, and `Holder`.
- This module applies the decision policy to the supplied values.
- Package-manager update orchestration can use the result to defer or reject an update.
- Package-manager status reporting can communicate a blocked or superseded operation.

## Public API

### `decide`

```rust
pub fn decide(identity: &AppIdentity, processes: &[RunningProcess]) -> GateDecision
```

`decide` accepts borrowed inputs and returns an owned `GateDecision`. The function does not modify either input or perform operating-system queries. Its behavior is deterministic for a given identity and process list.

### Inputs

#### `AppIdentity::NoApp`

`NoApp` represents an installation that does not run an application, such as a package-manager formula without an application process. The function returns `GateDecision::Clear` without examining the process list.

#### `AppIdentity::App`

The application variant contains:

- `install_dir`: the directory under which candidate executable paths must occur.
- `main_images`: either a derived list of accepted executable file names or `Unknown` when the main images could not be derived.

#### `RunningProcess`

Each process snapshot entry contains:

- `pid`: the process identifier used in the resulting holder record.
- `image`: the executable path used for directory and image-name matching.
- `parent_image`: an optional parent executable path.
- `is_service`: whether the process was started by the Windows service control manager. This is always false on non-Windows platforms.
- `session`: the operating-system session, when available.

### Output Types

`GateDecision` has two outcomes:

- `Clear`: no qualifying process prevents the update.
- `Blocked(BlockReason)`: the update must not proceed under the current snapshot.

For this module, the blocking reason produced by `decide` is `BlockReason::Running { holders }`. Each `Holder` contains the `pid`, executable `image`, and optional `session` of a qualifying process.

`BlockReason::Undetermined` exists in the gate-core model for other uncertainty-handling paths, but this function does not construct it. An unknown main-image list is handled conservatively by considering all eligible root, non-service processes below the installation directory.

## Decision Algorithm

The function applies the following sequence:

1. Match the identity.
2. Return `Clear` for `NoApp`.
3. For an application identity, inspect every process.
4. Keep only processes whose image is strictly below `install_dir`.
5. Remove service processes.
6. Remove processes whose parent image is the same as their own image, ignoring case.
7. If main images are derived, keep only processes whose executable file name matches one of those names, ignoring case.
8. Convert the remaining processes into `Holder` values.
9. Return `Clear` when the holder list is empty; otherwise return `Blocked(Running { holders })`.

```mermaid
flowchart TD
    Start["Application identity and process list"] --> Kind{"Application identity?"}
    Kind -->|"NoApp"| ClearNoApp["Return Clear"]
    Kind -->|"App"| Under["Keep images strictly below install directory"]
    Under --> Service["Remove service processes"]
    Service --> Parent["Remove same-image parent entries"]
    Parent --> Main["Apply derived main-image filter when available"]
    Main --> Holders["Build Holder values"]
    Holders --> Any{"Any holders?"}
    Any -->|"No"| Clear["Return Clear"]
    Any -->|"Yes"| Block["Return Blocked with Running holders"]
```

## Path Boundary Semantics

The private `is_under` helper implements the directory test used by `decide`:

```rust
fn is_under(path: &Path, dir: &Path) -> bool
```

Its rules are:

- Both paths are converted to strings and lowercased, so matching is case-insensitive.
- Trailing backslashes and forward slashes are removed from the directory string.
- An empty directory string never matches.
- The process path must begin with the normalized directory string.
- The remaining suffix must contain more than one character and must begin with either a backslash or a forward slash.

The final boundary checks are important. They make `/opt/app-helper` different from `/opt/app`, and they prevent the installation directory itself from being treated as a process path below that directory. Both slash styles are accepted so that snapshots and paths from Windows and Unix-like environments can be compared consistently.

## Process Eligibility Rules

### Non-Service Requirement

A process marked as a service is excluded. This avoids treating a service-managed executable as an application holder for this gate. On non-Windows systems, the process snapshot contract sets `is_service` to false, so this filter has no additional effect there.

### Same-Image Parent Requirement

A process is excluded when `parent_image` exists and its case-insensitive string representation equals the process image. This protects against a process snapshot pattern in which a process is reported as its own parent, commonly caused by incomplete or unusual process ancestry data.

If `parent_image` is absent, the process remains eligible. The absence is documented by `RunningProcess` as potentially meaning that the parent exited or that its image could not be read; the decision function does not treat that absence as evidence that the process is invalid.

### Main-Image Requirement

When `MainImages::Derived(names)` is present, the function extracts the final component of the process image using either slash separator and compares it case-insensitively with the derived names. The comparison is based on the file name, not the complete path.

When `MainImages::Unknown` is present, no executable-name restriction is applied. Any root, non-service process below the installation directory can therefore block the update. This is a conservative fallback: uncertainty about the main executable does not allow a potentially active application to be replaced.

## Data Flow And Ownership

The function borrows the identity and process slice, but the returned holders own cloned executable paths. This lets the caller retain the decision after the original process snapshot is released or replaced.

```mermaid
sequenceDiagram
    participant Manager as Package Update Manager
    participant Snapshot as Process Snapshot
    participant Gate as Gate Decision
    participant Result as Gate Decision Result
    Manager->>Snapshot: Read running processes
    Snapshot-->>Manager: RunningProcess list
    Manager->>Gate: decide identity and processes
    Gate->>Gate: Filter paths, services, parents, and image names
    Gate-->>Result: Clear or Blocked with holders
    Result-->>Manager: Continue or defer update
```

No process is killed or suspended by this module. A caller that receives `Blocked` must decide how to handle the update, typically by deferring it, reporting the holders, or coordinating a separate process-stop operation.

## Behavioral Examples

### Non-Application Package

Input identity: `AppIdentity::NoApp`.

Result: `GateDecision::Clear`, even if the process list contains running processes. The identity says that no application process needs to be protected by this gate.

### No Matching Process

Input identity: an application with an installation directory, and a process list containing only processes outside that directory or service processes.

Result: `GateDecision::Clear`.

### Matching Main Application

Input identity: an application with a derived main image named `agent.exe`.

A non-service process with image `C:\Program Files\OpenFrame\agent.exe`, a distinct parent image, and process identifier `1234` becomes a holder. The result is `Blocked(BlockReason::Running { holders })`, with the holder retaining the process identifier, image path, and session.

### Unknown Main Images

Input identity: an application with `MainImages::Unknown`.

Any non-service process beneath the install directory is considered a holder, even when its executable name is not known to be the main application. This intentionally favors safety over allowing an update when process classification is incomplete.

### Path Prefix Collision

For an installation directory such as `C:\Apps\OpenFrame`, a process at `C:\Apps\OpenFrameHelper\helper.exe` is not considered under the installation directory. The required separator after the directory prefix prevents this false match.

## Complexity And Determinism

For `n` process entries and `m` derived main-image names, the process scan is linear in `n`, with a possible name-list scan for each eligible process. The effective upper bound is `O(n * m)` when derived names are represented as a vector. Memory use is `O(h)`, where `h` is the number of qualifying holders returned to the caller.

The output preserves the order of qualifying processes from the input slice. No sorting, deduplication, or process re-query occurs in this module. If the same process appears more than once in the supplied snapshot and meets all filters, each entry is converted into a holder.

## Integration Considerations

Callers should account for the following properties when integrating this decision step:

- Pass the installation directory used by the package identity, not a broader parent directory.
- Supply a current process snapshot because the decision reflects only the supplied slice.
- Treat `Blocked` as a gate result, not as an instruction to terminate holders.
- Preserve or report holder metadata so operators can identify the process that prevented the update.
- Expect `session` to be absent on non-Windows platforms or when the operating system cannot provide it.
- Use `MainImages::Unknown` only when derivation genuinely failed; it intentionally blocks more conservatively.
- Re-evaluate after process lifecycle changes because a clear result can become stale as soon as a qualifying process starts.

The module works with the surrounding Services Package Manager Update Gate Core types and the platform process-snapshot model. Package-manager update runners, order stores, and status reporters should remain responsible for orchestration, persistence, retries, and user-visible outcomes.

## Testing Surface

The source file declares a sibling test module through `decide_tests.rs`. The key behaviors that should remain covered are:

- `NoApp` returns `Clear`.
- A process outside the installation directory is ignored.
- Directory-prefix collisions do not match.
- Both slash separators are accepted.
- Matching is case-insensitive.
- Service processes are ignored.
- Same-image parent entries are ignored.
- Missing parent images remain eligible.
- Derived main-image names filter by executable file name.
- Unknown main images accept any otherwise eligible process.
- Empty and trailing-separator installation directories follow the boundary rules.
- Holder metadata is copied correctly into the blocked result.

## Failure And Safety Model

The function has no fallible return type because it operates only on already-materialized values. Uncertainty is represented through input variants and conservative matching rather than an error result:

- Unknown application main images broaden the set of processes that can block an update.
- Missing parent-image data does not automatically block or reject the process; the process remains eligible if all other conditions match.
- An empty or unusable installation directory produces no path matches through `is_under`.

This design keeps the gate predictable and fail-safe for application replacement: a process that plausibly belongs to the installation is reported to the caller rather than silently ignored.

## Related Components In The Same Artifact

The module is most closely associated with these OpenFrame client responsibilities:

- The package-manager update runner coordinates the update lifecycle around the gate.
- The package-manager update order store tracks submitted, pending, installing, and finished operations.
- The package-manager update status reporter communicates rejected or superseded operations.
- The package-manager core defines package-manager identity and presence abstractions.
- The platform process snapshot supplies `RunningProcess` records.
- The update-gate core owns the result and input model types consumed here.

These relationships describe runtime responsibilities without duplicating the implementations of those neighboring modules.
