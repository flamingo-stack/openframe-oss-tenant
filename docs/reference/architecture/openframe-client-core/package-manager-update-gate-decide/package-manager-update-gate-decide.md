# Package Manager Update Gate Decide

## Introduction

The Package Manager Update Gate Decide module makes the final process-based decision about whether an application package may be updated. It examines an application identity and a snapshot of running processes, then returns either `Clear` or `Blocked` with the processes that prevent a safe update.

The module is implemented by the Rust `decide` function in the OpenFrame OSS Library and runs as part of the OpenFrame client package-management subsystem. The tenant repository consumes the client library artifact `openframe_agent_lib` at version `v0.0.5`.

Source implementation: [Package Manager Update Gate Decide](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/package_manager/update_gate/decide.rs)

## Purpose And Scope

Package updates can replace binaries while those binaries are still executing. The Package Manager Update Gate Decide module provides a narrow safety gate:

- It ignores package identities that do not install an application.
- It identifies candidate processes below an application installation directory.
- It excludes service-managed processes.
- It excludes a process whose recorded parent image is the same image, preventing a self-parent or equivalent snapshot artifact from becoming a holder.
- It optionally restricts candidates to known main executable names.
- It returns holder metadata, including process ID, executable path, and Windows session when available.

The function does not terminate processes, retry an update, install a package, or publish a status message. Those responsibilities belong to the surrounding package-manager update flow.

## Position In The Package Manager

The module is a decision leaf below the package-manager update gate. The surrounding update-gate core supplies the application identity and the process snapshot, while package-update orchestration can use the result to continue or defer an update.

```mermaid
flowchart LR
    PackageUpdate["Package Update Orchestration"] --> GateCore["Package Update Gate Core"]
    GateCore --> Decide["Package Manager Update Gate Decide"]
    Decide --> ProcessSnapshot["Running Process Snapshot"]
    Decide --> Decision["Gate Decision"]
    Decision --> Continue["Continue Update"]
    Decision --> Defer["Defer Or Block Update"]
```

The available component contracts identify the following boundaries:

| Boundary | Relevant Types Or Functions | Role |
|---|---|---|
| Input identity | `AppIdentity`, `MainImages` | Describes whether a package owns an application and how its main images are known. |
| Process input | `RunningProcess` | Represents the process snapshot inspected by the gate. |
| Decision logic | `decide`, `is_under` | Filters candidate processes and creates the gate result. |
| Output contract | `GateDecision`, `BlockReason`, `Holder` | Communicates whether the update is clear or which processes hold it. |

## Core Data Model

### Application Identity

`AppIdentity` has two relevant variants:

- `NoApp`: the package installs nothing that runs as an application, such as a brew formula. The decision is immediately `Clear`.
- `App`: supplies `install_dir` and `main_images`. The gate performs process inspection for this variant.

`MainImages` controls how strictly executable names are matched:

- `Derived(Vec<String>)`: contains file names considered the application's main images. Names are compared case-insensitively.
- `Unknown`: the main image list could not be derived, so every otherwise eligible root, non-service process under the installation directory is treated as a holder.

### Process Snapshot

Each `RunningProcess` contains:

| Field | Meaning | Use In The Gate |
|---|---|---|
| `pid` | Process identifier | Copied into a returned `Holder`. |
| `image` | Executable path | Tested against the installation directory and optionally a main-image name. |
| `parent_image` | Parent executable path when readable | Used to exclude a process whose parent image equals its own image. |
| `is_service` | Whether the process was started by the Windows service control manager | Service processes are excluded. It is always false off Windows. |
| `session` | Windows session when available | Copied into a returned `Holder`; normally absent off Windows. |

### Decision Result

`GateDecision` is either:

- `Clear`: no eligible holder was found, so this gate does not prevent the update.
- `Blocked(BlockReason::Running { holders })`: one or more eligible processes are running.

`BlockReason::Undetermined` exists in the shared decision model for cases where the gate cannot establish a safe answer. The provided `decide` implementation does not construct that variant; its observable outcomes are `Clear` and `Blocked` with `Running` holders.

A `Holder` records the minimum evidence needed by an update coordinator or status reporter:

```text
Holder {
    pid: process identifier
    image: executable path
    session: optional operating-system session
}
```

## Decision Algorithm

The public `decide` function accepts an `AppIdentity` and a slice of `RunningProcess` values. Its behavior is deterministic for a given identity and snapshot.

```mermaid
flowchart TD
    Start["Receive Application Identity And Process Snapshot"] --> Identity{"Application Identity?"}
    Identity -->|"NoApp"| ClearNoApp["Return Clear"]
    Identity -->|"App"| FilterDir["Keep Processes Strictly Below Install Directory"]
    FilterDir --> FilterService["Exclude Service Processes"]
    FilterService --> FilterParent["Exclude Same-Image Parent Artifact"]
    FilterParent --> FilterImages{"Main Images Known?"}
    FilterImages -->|"Derived"| MatchNames["Keep Case-Insensitive Main-Image Matches"]
    FilterImages -->|"Unknown"| KeepAll["Keep Remaining Candidates"]
    MatchNames --> Collect["Create Holder Values"]
    KeepAll --> Collect
    Collect --> AnyHolders{"Any Holders?"}
    AnyHolders -->|"No"| Clear["Return Clear"]
    AnyHolders -->|"Yes"| Blocked["Return Blocked With Running Holders"]
```

### Step One: Classify The Identity

The function pattern-matches the identity. `NoApp` returns `GateDecision::Clear` without reading the process list. This avoids blocking updates for packages that do not own an executable application.

For `App`, the function extracts the installation directory and main-image policy and proceeds with filtering.

### Step Two: Require A Strict Descendant Path

The private `is_under` helper determines whether a process image lies strictly below the installation directory. It:

1. Converts both paths to lossy strings.
2. Lowercases both strings for case-insensitive comparison.
3. Removes trailing backslash and slash characters from the directory.
4. Requires a non-empty directory.
5. Requires the process path to have the directory as a prefix followed by a path separator.
6. Requires at least one character after that separator.

The strict-descendant requirement prevents the installation directory itself from being treated as an executable path and avoids prefix collisions such as treating an installation directory named `app` as the parent of `application`.

Both slash styles are accepted, which is important when paths originate from different Windows or Unix-facing APIs.

### Step Three: Exclude Service Processes

Processes with `is_service` set to true are removed. The gate is intended to identify application processes that may need to exit before replacement, not service-managed processes represented by the same installation tree.

On non-Windows platforms, the process model documents `is_service` as always false, so this filter has no effect unless the platform adapter supplies a service classification.

### Step Four: Exclude Same-Image Parent Artifacts

The parent-image filter keeps a process when either:

- `parent_image` is absent, or
- the parent image is not equal to the process image, ignoring case.

A missing parent image is not treated as evidence that the process is safe; it remains eligible. The filter only removes the specific same-image relationship, which protects against a process snapshot artifact or self-parent representation.

### Step Five: Apply Main-Image Matching

When `MainImages::Derived` is present, the function extracts the final path component from the process image using either slash separator, lowercases it, and compares it with every configured main-image name case-insensitively.

When `MainImages::Unknown` is present, no executable-name restriction is applied. Any candidate that passed the directory, service, and parent-image filters becomes a holder.

### Step Six: Build The Result

Each remaining process is mapped to a `Holder` containing `pid`, a cloned `image` path, and `session`.

- An empty holder list produces `GateDecision::Clear`.
- A non-empty holder list produces `GateDecision::Blocked(BlockReason::Running { holders })`.

The function does not deduplicate holders. If the input snapshot contains multiple eligible records for the same process, each record is represented in the output.

## Filtering Semantics

The complete eligibility rule for a process can be expressed as follows:

```text
eligible(process) =
    process.image is strictly below install_dir
    and process.is_service is false
    and (process.parent_image is absent
         or parent_image != process.image, case-insensitive)
    and (
        main_images is Unknown
        or final_image_name(process.image) matches a Derived name,
        case-insensitive
    )
```

The resulting gate is conservative when executable discovery is incomplete: `MainImages::Unknown` broadens the set of processes that can block an update rather than allowing a potentially active application to be missed.

## Representative Outcomes

| Input Situation | Result | Reason |
|---|---|---|
| Package identity is `NoApp` | `Clear` | No application executable needs protection. |
| Application directory has no eligible processes | `Clear` | No holder was found after filtering. |
| Known main image is running below the directory | `Blocked(Running)` | The process is a recognized application holder. |
| Unrelated executable is below the directory and main images are derived | `Clear` | The executable name does not match a known main image. |
| Main images are unknown and an eligible executable is below the directory | `Blocked(Running)` | Unknown image metadata causes a conservative block. |
| Eligible process is service-managed | `Clear` for that process | Service processes are excluded from holder selection. |
| Process image shares only a textual prefix with the directory | `Clear` for that process | A separator is required after the directory prefix. |
| Process image equals the installation directory | `Clear` for that process | The relationship must be strictly below the directory. |

## Interaction With Update Execution

The decision is a gate, not an update executor. A typical surrounding flow is:

```mermaid
sequenceDiagram
    participant Run as Package Update Run Manager
    participant Gate as Update Gate Core
    participant Decide as Package Manager Update Gate Decide
    participant OS as Process Snapshot Provider
    participant Status as Package Update Status Reporter
    Run->>Gate: Evaluate package update safety
    Gate->>OS: Read running process snapshot
    OS-->>Gate: Return process records
    Gate->>Decide: Pass application identity and snapshot
    Decide-->>Gate: Return gate decision
    alt gate is clear
        Gate-->>Run: Permit update execution
    else gate is blocked
        Gate->>Status: Report running holders
        Status-->>Run: Defer or reject according to update policy
    end
```

The exact retry, waiting, or user-notification policy is outside this module. The surrounding package-update components include run management, order tracking, and status reporting; they consume the decision contract rather than changing the filtering rules described here.

## Platform Considerations

### Windows

The process snapshot can provide service classification and a Windows session number. Service processes are excluded, while session information is retained in blocked results so callers can identify where an application is running.

Windows paths may use backslashes, drive letters, or case variations. The case-insensitive comparison and dual-separator handling in `is_under` and main-image extraction address those representations.

### Unix-Like Systems

The process model documents `is_service` and `session` as unavailable or non-applicable in normal non-Windows operation. The path checks still apply, and parent-image information is not assumed to be meaningful beyond the values supplied by the process snapshot provider.

## Error And Uncertainty Behavior

The function has no `Result` return type and does not emit errors. Unavailable process metadata is handled locally:

- Missing `parent_image` keeps the process eligible.
- Missing session information is preserved as `None` in the holder.
- Unknown main-image discovery broadens matching and may block on any eligible process.
- Non-application identity avoids process inspection altogether.

This design favors preventing an unsafe replacement over maximizing update throughput when application ownership cannot be determined precisely.

## Testing And Maintenance Notes

The implementation declares a sibling test module through `decide_tests.rs`. Tests should preserve the behavioral invariants below:

- `NoApp` is always clear.
- Directory membership is strict and separator-aware.
- Directory and executable comparisons are case-insensitive.
- Both slash separators are accepted.
- Service processes do not become holders.
- Same-image parent records do not become holders.
- Unknown main images match any remaining process.
- Derived main images match only the final executable name.
- Holder output preserves process ID, image path, and session.

Changes to path normalization, process snapshot semantics, or application identity derivation can change update safety. Such changes should be reviewed together with the Package Manager Update Gate Core and the package-update orchestration that interprets `GateDecision`.

## Summary

The Package Manager Update Gate Decide module is a small, conservative safety boundary for application package updates. It converts an application identity and process snapshot into an explicit gate result by selecting non-service, root-like processes under the installation directory and, when possible, restricting them to known main executable names. A clear result permits the surrounding update flow to proceed, while a blocked result carries enough process metadata for deferral, reporting, or remediation by higher-level components.
