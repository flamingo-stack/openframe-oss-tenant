# Services Package Manager Update Gate Core

The Services Package Manager Update Gate Core module determines whether a package-manager operation can proceed without conflicting with an application that is currently running. It is part of the OpenFrame client package-management subsystem and is supplied by the `openframe_agent_lib` artifact from OpenFrame OSS Library, pinned by this repository to version `7.0.11`.

The module separates the operation into two phases:

1. Resolve a package reference into an application identity.
2. Compare that identity with a fresh process snapshot and return a clear or blocked decision.

The slow, platform-specific resolution work is intentionally independent from the fast decision step. This makes the gate deterministic once the identity and process snapshot have been collected.

## Module Scope

The module is implemented in `clients/openframe-client/src/services/package_manager/update_gate/mod.rs` in OpenFrame OSS Library. The source is available at [Services Package Manager Update Gate Core source](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/package_manager/update_gate/mod.rs).

Its responsibilities are:

- Represent the application identity associated with a package.
- Resolve supported package-manager references.
- Capture running processes without blocking the asynchronous runtime.
- Identify processes that hold an application installation open.
- Fail closed when the installation or process state cannot be determined.
- Return process details that callers can use for diagnostics or status reporting.

It does not install, update, stop, or restart packages. Those operations belong to the surrounding package-manager update flow. The gate only supplies the precondition decision.

## Architecture Overview

The module sits between package references, platform-specific resolvers, and process inspection. The update flow can obtain a `PackageRef`, resolve it, take a snapshot, and then call `check`.

```mermaid
flowchart LR
    PackageRef["Package Reference"] --> Resolve["resolve"]
    Resolve --> Identity["App Identity"]
    Snapshot["Process Snapshot"] --> Processes["Running Processes"]
    Identity --> Check["check"]
    Processes --> Check
    Check --> Decision["Gate Decision"]
    Decision --> UpdateFlow["Package Update Flow"]
    Resolve -->|"platform-specific lookup"| Platform["Brew or Winget Resolver"]
    Snapshot -->|"blocking system inspection"| Worker["Blocking Worker Task"]
```

The module has one unconditional decision implementation and two conditionally compiled resolver modules:

- `decide` evaluates an already-resolved identity against process data.
- `brew` is compiled on macOS and resolves Homebrew casks.
- `winget` is compiled on Windows and resolves WinGet packages.

The source also imports the package reference model, the process-snapshot model, and the package-manager update-gate decision function from the same client library.

## Core Domain Model

### App Identity

`AppIdentity` describes what the package manager says the package represents:

- `NoApp` identifies a package that installs no application process. Homebrew formulas use this variant and pass the gate immediately.
- `App` contains an installation directory and a `MainImages` value. It represents an application whose executable images must be checked before an update proceeds.

`MainImages` controls how precisely the process scan can identify an application:

- `Derived(Vec<String>)` contains executable file names discovered directly under the macOS application bundle's `Contents/MacOS` directory. Matching is case-insensitive.
- `Unknown` means that executable names could not be derived. In this mode, any eligible non-service process under the installation directory is treated as a holder.

### Process Holder

`Holder` is the diagnostic representation of a process that prevents an update. It contains:

| Field | Meaning |
| --- | --- |
| `pid` | Operating-system process identifier. |
| `image` | Executable path for the process. |
| `session` | Optional Windows session identifier; unavailable on non-Windows platforms or when it cannot be read. |

### Gate Decision

`GateDecision` has two outcomes:

- `Clear`: no eligible application process was found, or the package represents no application.
- `Blocked(BlockReason)`: the update must not proceed.

`BlockReason` distinguishes two classes of blocked result:

- `Running { holders }`: one or more matching application processes were found.
- `Undetermined(reason)`: the gate could not establish a safe answer.

The `Undetermined` error values are deliberately represented as a blocking reason. The gate therefore follows a fail-closed policy:

| Reason | Meaning |
| --- | --- |
| `NotInstalled` | The package manager could not establish that the package is installed. |
| `ManagerUnsupported` | The package-manager type is not handled by this gate. |
| `NoInstallLocation` | The package's installation directory could not be determined. |
| `Resolver(message)` | Platform-specific identity resolution failed. |
| `Snapshot(message)` | The process snapshot could not be collected or its worker task failed. |

## Resolution Flow

`resolve` maps a `PackageRef` to an `AppIdentity`:

- `Brew { kind: Formula, ... }` returns `AppIdentity::NoApp` without a platform lookup.
- On Windows, `Winget { id }` is delegated to the Windows resolver.
- On macOS, `Brew { kind: Cask, name }` is delegated to the Homebrew resolver.
- Other combinations return `Undetermined::ManagerUnsupported`.

The package reference model also contains `Choco { id }`, but this gate does not resolve Chocolatey references. A caller must treat that result as undetermined rather than interpreting it as a clear update.

```mermaid
flowchart TD
    Start["Package Reference"] --> Kind{{"Supported Package Type?"}}
    Kind -->|"Brew formula"| NoApp["AppIdentity::NoApp"]
    Kind -->|"Windows Winget"| Winget["Windows Resolver"]
    Kind -->|"macOS Brew cask"| Brew["macOS Resolver"]
    Kind -->|"Anything else"| Unsupported["ManagerUnsupported"]
    Winget --> Identity["Resolved App Identity"]
    Brew --> Identity
```

### Application Bundle Discovery

`app_bundle(install_dir)` constructs an application identity for a bundle-style installation. It reads files immediately below `install_dir/Contents/MacOS`, keeps entries whose file type can be read as a regular file, converts their names to strings, and sorts them.

If at least one executable is found, the result uses `MainImages::Derived`. If the directory cannot be read or contains no qualifying files, the result uses `MainImages::Unknown`. Nested helper bundles do not match because only the direct `Contents/MacOS` directory is inspected.

This function does not validate that the input path is a complete or currently installed application bundle. It records the path and the best executable identity that can be derived from it.

## Process Snapshot

`snapshot()` obtains process information by running the synchronous process collector inside `tokio::task::spawn_blocking`. The public function is asynchronous so callers can use it in the update service without blocking Tokio worker threads.

The underlying collector refreshes executable paths and creates a `RunningProcess` for each process whose executable path is readable. Each record includes:

- The process identifier.
- The executable path.
- The executable path of the parent, when the parent is still visible and readable.
- A Windows service flag when the process was started by `services.exe`.
- An optional Windows session identifier.

A failure to join the blocking task is converted to `Undetermined::Snapshot`. The snapshot result is therefore either a complete vector of process records or a reason that causes the gate to block.

## Decision Algorithm

`check(identity, processes)` is the public boundary for the fast decision phase. It accepts results rather than only successful values so that an earlier resolution or snapshot failure is preserved as a blocking outcome.

Its behavior is:

1. If identity resolution failed, return `Blocked(Undetermined(...))`.
2. If process collection failed, return `Blocked(Undetermined(...))`.
3. If both succeeded, pass the identity and process list to the decision function.
4. Return `Clear` for `NoApp`.
5. For an application identity, collect matching holders and return `Running` when the collection is non-empty.
6. Return `Clear` when no matching holders remain.

```mermaid
flowchart TD
    Inputs["Identity Result and Process Result"] --> Errors{{"Either Result Failed?"}}
    Errors -->|"Yes"| Unknown["Blocked: Undetermined"]
    Errors -->|"No"| IdentityKind{{"Identity Is NoApp?"}}
    IdentityKind -->|"Yes"| Clear["Clear"]
    IdentityKind -->|"No"| Filter["Filter Eligible Processes"]
    Filter --> Holders{{"Matching Holders Found?"}}
    Holders -->|"Yes"| Running["Blocked: Running"]
    Holders -->|"No"| Clear
```

### Holder Matching

For an `App` identity, a process is considered a holder only when all applicable filters pass:

1. Its executable path is under the installation directory.
2. It is not marked as a Windows service.
3. It is not a self-referential child whose parent executable path is the same as its own path, compared case-insensitively.
4. When `MainImages::Derived` is available, the executable's file name matches one of the derived names, also case-insensitively.
5. When `MainImages::Unknown` is used, any process that passes the earlier filters qualifies.

The resulting `Holder` values preserve the process identifier, executable path, and optional session. The decision layer does not terminate processes or mutate the snapshot.

The parent-image filter avoids counting a process that appears to be its own parent, while the service filter avoids treating service-hosted processes as interactive application use on Windows. On non-Windows platforms, the process snapshot marks `is_service` as false.

## End-to-End Update Gate Flow

The surrounding package update implementation can use the module as a two-stage gate. The exact orchestration belongs to the package-manager update services, but the data contract is clear from the module API.

```mermaid
sequenceDiagram
    participant Update as Package Update Flow
    participant Gate as Update Gate Core
    participant Resolver as Platform Resolver
    participant OS as Process Snapshot
    Update->>Gate: resolve(package reference)
    Gate->>Resolver: resolve package identity
    Resolver-->>Gate: AppIdentity or Undetermined
    Update->>Gate: snapshot()
    Gate->>OS: collect executable process records
    OS-->>Gate: process vector or Snapshot error
    Update->>Gate: check(identity result, process result)
    Gate-->>Update: Clear or Blocked decision
    Update->>Update: continue or defer update
```

The recommended interpretation is conservative: only `Clear` authorizes the caller to continue. Both `Running` and `Undetermined` require the caller to defer, reject, or otherwise safely handle the update according to the package-update workflow.

## Platform Behavior

### macOS

The module supports Homebrew formulas and casks. Formulas return `NoApp`, because they do not represent an application bundle that this gate needs to protect. Casks are resolved by the macOS-specific resolver and can be represented as application bundles with derived main images.

For bundles, executable names are read from `Contents/MacOS`. If discovery fails, the gate intentionally broadens matching to any eligible process below the installation directory rather than allowing an uncertain update.

### Windows

The module supports WinGet package references through the Windows-specific resolver. Process records include service detection based on a parent executable named `services.exe`, and may include a Windows session identifier. Service processes are excluded from holder matching.

The module does not resolve Chocolatey references. Those inputs produce `ManagerUnsupported`, which becomes a blocked gate decision.

## Failure And Safety Semantics

The gate is designed to prevent an update from replacing files that may be in use. Its safety properties are:

- Resolution failure blocks rather than clears the update.
- Process-snapshot failure blocks rather than assuming that no process is running.
- Unknown executable identity blocks matching broadly within the installation directory rather than silently ignoring a possible holder.
- A successful process scan with no eligible holder is the only application path that returns `Clear`.
- A formula that is explicitly represented as `NoApp` returns `Clear` because the gate has no application process to protect.

The module does not provide retry policy, user notification, process termination, or update rescheduling. Those concerns belong to callers such as the package-manager update runner, order handling, status reporting, and command handlers in the wider OpenFrame client package.

## Public API Summary

| Component | Role |
| --- | --- |
| `AppIdentity` | Resolved package-to-application identity. |
| `MainImages` | Exact or unknown executable identity for an application. |
| `Holder` | Process details explaining a running-app block. |
| `GateDecision` | Clear or blocked verdict. |
| `BlockReason` | Running-process or undetermined explanation. |
| `Undetermined` | Reasons resolution or inspection could not establish safety. |
| `check` | Combines identity and process results into a verdict. |
| `app_bundle` | Builds an application identity from a bundle installation directory. |
| `snapshot` | Asynchronously collects running process records. |
| `resolve` | Resolves supported package references into identities. |

## Operational Considerations

When diagnosing a blocked update, inspect the decision variant first:

- For `Running`, use each `Holder`'s `pid` and `image` to identify the application process. The optional `session` can help distinguish Windows user sessions.
- For `Undetermined`, inspect the embedded reason. `ManagerUnsupported` indicates an unsupported package type, while `NoInstallLocation`, `Resolver`, and `Snapshot` indicate progressively later failures in the gate pipeline.
- For `MainImages::Unknown`, expect a broader set of possible holders because the gate cannot restrict matching to known executable names.

Because the source is consumed from OpenFrame OSS Library, changes to resolver behavior, process snapshot semantics, or the `decide` implementation should be reviewed as library changes and validated against the client package-update flow that consumes `openframe_agent_lib`.
