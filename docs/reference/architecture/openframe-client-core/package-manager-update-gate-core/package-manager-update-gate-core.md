# Package Manager Update Gate Core

## Overview

The Package Manager Update Gate Core module decides whether a package-managed application can be updated safely while processes may still be using its installed files. It is implemented in the OpenFrame client library and consumed by this repository's OpenFrame client runtime.

The module separates the operation into three stages:

1. **Resolve** a package reference into an application identity.
2. **Snapshot** currently running processes.
3. **Check** both results and return either a clear verdict or a conservative block reason.

A package is blocked whenever the module cannot establish that an update is safe. This fail-closed behavior protects running applications from replacement or removal while they are active and avoids treating incomplete discovery as proof of safety.

The implementation source is maintained in the [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/package_manager/update_gate/mod.rs).

## Role in the OpenFrame Client

Package update handling is part of the client-side package manager service. The gate is the decision boundary between an incoming package update request and the code that can begin package installation. It does not install packages, terminate processes, or publish update status itself. Instead, it provides a typed verdict and enough process identity information for higher-level update orchestration to report or act on the result.

The module also bridges platform-specific package-manager discovery with platform-independent process inspection:

```mermaid
flowchart LR
    PackageRef["Package Reference"] --> Resolve["Resolve Application Identity"]
    Resolve --> Identity["App Identity"]
    ProcessSnapshot["Process Snapshot"] --> Check["Check Gate"]
    Identity --> Check
    Check --> Decision["Gate Decision"]
    Decision --> UpdateFlow["Package Update Flow"]
```

## Public Model

### `AppIdentity`

`AppIdentity` describes what the package manager and operating system identify as the installed target.

- `NoApp` represents a package that installs no application process, such as a Homebrew formula.
- `App` contains the installation directory and a `MainImages` value describing executable image names that are considered the application's primary processes.

The installation directory is represented as a `PathBuf`, allowing platform resolvers to preserve native path semantics.

### `MainImages`

`MainImages` controls how an application process is recognized beneath its installation directory.

- `Derived(Vec<String>)` contains file names discovered directly below a macOS application bundle's `Contents/MacOS` directory. Names are sorted before they are stored and are matched case-insensitively according to the type's documentation.
- `Unknown` means that the module could not derive reliable main image names. In this case, the gate uses the broader rule described by the type: a root, non-service process under the installation directory is considered a holder.

The distinction is important: a derived list narrows matching to the application's main images, while `Unknown` deliberately widens matching to avoid a false clear decision.

### `Holder`

`Holder` identifies a process that prevents a safe update. It records:

- `pid`: the operating-system process identifier.
- `image`: the process image path.
- `session`: an optional session identifier, when the platform can provide one.

A `Running` block reason returns all relevant holders rather than only the first match, allowing callers to produce useful diagnostics.

### `GateDecision`

`GateDecision` has two outcomes:

- `Clear`: the resolved identity and process snapshot indicate that no relevant process is holding the package.
- `Blocked(BlockReason)`: the update must not proceed under the current evidence.

### `BlockReason`

`BlockReason` distinguishes an observed conflict from an inability to prove safety:

- `Running { holders }` means matching processes were found.
- `Undetermined(reason)` means identity resolution or process inspection failed, or the package manager or installation state was not supported.

### `Undetermined`

`Undetermined` is an error enum used as a conservative block reason. Its variants identify the failure boundary:

| Variant | Meaning |
| --- | --- |
| `NotInstalled` | The package manager reports that the package is not installed. |
| `ManagerUnsupported` | The package reference is not supported by this gate on the current build or platform. |
| `NoInstallLocation` | The installed location could not be determined. |
| `Resolver(String)` | Platform-specific identity resolution failed. |
| `Snapshot(String)` | Process snapshot collection failed. |

These errors are not converted into `Clear`. They are wrapped in `BlockReason::Undetermined` by `check`.

## Core Operations

### `resolve`

`resolve` maps a `PackageRef` to an `AppIdentity`.

The supported cases are platform- and package-kind-specific:

- A Homebrew formula resolves immediately to `AppIdentity::NoApp` because it does not install an application bundle that the gate needs to protect.
- On Windows, a Winget reference is delegated to the Windows resolver.
- On macOS, a Homebrew cask reference is delegated to the Homebrew resolver.
- Any other combination returns `ManagerUnsupported`.

The platform resolver is asynchronous and is responsible for discovering the installation location and application identity. The module defines a 120-second resolution budget constant for this subsystem; the platform-specific resolver implementation determines how that budget is applied.

```mermaid
flowchart TD
    Ref["Package Reference"] --> Kind{"Supported Package Kind?"}
    Kind -->|"Homebrew Formula"| Formula["NoApp"]
    Kind -->|"Windows Winget"| Winget["Windows Resolver"]
    Kind -->|"macOS Homebrew Cask"| Brew["Homebrew Resolver"]
    Kind -->|"Other"| Unsupported["ManagerUnsupported"]
    Winget --> App["App Identity"]
    Brew --> App
```

### `app_bundle`

`app_bundle` constructs an `AppIdentity::App` for a bundle installation directory. It reads the directory at `Contents/MacOS`, retains regular files, converts their names to strings, and sorts the result.

If the directory cannot be read or contains no regular files, the function uses `MainImages::Unknown`. This preserves the application installation directory while switching the later process decision to the conservative unknown-identity rule.

Nested helper bundles do not match this discovery step because only files directly under the target bundle's `Contents/MacOS` directory are considered.

### `snapshot`

`snapshot` collects a process list through the platform process-snapshot implementation. Because process enumeration is blocking work, it runs through Tokio's blocking-task facility and returns the resulting `Vec<RunningProcess>` asynchronously.

Task-join failures are converted into `Undetermined::Snapshot`. A failed snapshot therefore blocks an update instead of allowing the update to proceed without process evidence.

### `check`

`check` combines two results that were obtained independently:

- an identity result, normally produced by `resolve`; and
- a process result, normally produced by `snapshot`.

If both are successful, `check` delegates the actual matching policy to the internal `decide` function. If either result is an error, it returns `GateDecision::Blocked(BlockReason::Undetermined(...))` using the available error.

The operation is intentionally suitable for resolving identity once, then applying that identity to a fresh process snapshot. This keeps the slower package-manager lookup separate from the time-sensitive process check.

```mermaid
flowchart TD
    IdentityResult["Identity Result"] --> Inputs{"Both Results Successful?"}
    ProcessResult["Process Result"] --> Inputs
    Inputs -->|"No"| Conservative["Blocked: Undetermined"]
    Inputs -->|"Yes"| Decide["Internal Decision Policy"]
    Decide --> Running{"Relevant Holder Found?"}
    Running -->|"Yes"| Blocked["Blocked: Running"]
    Running -->|"No"| Clear["Clear"]
```

## Decision Semantics

The gate follows a conservative decision contract:

1. A package must first be understood well enough to produce an identity.
2. The current process set must be available.
3. The identity and process set are evaluated together.
4. Any matching holder produces `Blocked::Running`.
5. Any discovery or inspection uncertainty produces `Blocked::Undetermined`.
6. Only the absence of matching holders in successful inputs produces `Clear`.

This makes `Clear` a positive statement: the module has enough evidence that no relevant process is using the package. It is not merely the absence of an error.

### App and Formula Behavior

A formula that installs no application resolves to `NoApp`. The decision layer can therefore treat it differently from an application bundle, without inventing executable image names. Application bundles use their derived main images when available and the unknown-image fallback when discovery is incomplete.

### Process Matching Context

The `RunningProcess` values come from the shared platform process snapshot facility. The gate's returned `Holder` values preserve the process identifier, executable path, and optional session so higher layers can explain why an update was blocked. The exact matching policy is encapsulated by the internal `decide` function and is not duplicated in this module's public API.

## End-to-End Process Flow

```mermaid
sequenceDiagram
    participant Handler as Package Update Handler
    participant Gate as Package Manager Update Gate Core
    participant Resolver as Platform Resolver
    participant OS as Operating System
    participant Decision as Decision Policy

    Handler->>Gate: resolve(package)
    Gate->>Resolver: Resolve installation identity
    Resolver->>OS: Inspect package installation
    OS-->>Resolver: Installation metadata
    Resolver-->>Gate: AppIdentity or Undetermined
    Handler->>Gate: snapshot()
    Gate->>OS: Enumerate running processes
    OS-->>Gate: Process list or snapshot error
    Handler->>Gate: check(identity, processes)
    Gate->>Decision: Evaluate identity against snapshot
    Decision-->>Gate: Clear or Blocked
    Gate-->>Handler: GateDecision
```

## Error and Safety Handling

The module treats uncertainty as a first-class result rather than hiding it in logs or collapsing it into a generic boolean. This has several operational consequences:

- Unsupported package-manager inputs are visible as `ManagerUnsupported`.
- Missing installation metadata is distinguishable from a process conflict.
- Resolver failures retain their source message through `Resolver(String)`.
- Process enumeration failures retain their source message through `Snapshot(String)`.
- Callers can report active holders separately from environmental or discovery failures.
- No update is cleared solely because a resolver or snapshot operation failed.

The design is especially important for update operations that replace executables, application bundles, or service files. A false `Clear` can cause a running process to keep deleted files open, launch an inconsistent mixture of old and new binaries, or make a subsequent restart unreliable. The conservative block behavior avoids presenting those situations as safe.

## Relationship to Package Update Orchestration

The Package Manager Update Gate Core module is a focused policy component within the broader client package-management flow:

- Package references and update messages identify the requested package.
- Package update orchestration obtains the identity and process snapshot.
- This module returns the typed gate decision.
- Higher-level update code can proceed, wait, retry, or report a status based on that decision.
- Status reporting and package installation remain outside this module.

The separation allows platform-specific resolution and process inspection to evolve without changing the public decision model. It also makes the gate straightforward to test: successful identities and snapshots can be supplied directly to `check`, while resolver and snapshot failures can be represented as `Undetermined` values.

## API Inventory

| Component | Responsibility |
| --- | --- |
| `AppIdentity` | Describes whether a package has an application and where it is installed. |
| `MainImages` | Describes derived or unknown application executable names. |
| `Holder` | Identifies a process that may prevent an update. |
| `GateDecision` | Represents a clear or blocked update verdict. |
| `BlockReason` | Distinguishes active holders from uncertainty. |
| `Undetermined` | Classifies resolution and snapshot failures. |
| `app_bundle` | Builds an application identity from a bundle directory. |
| `resolve` | Resolves supported package references using platform-specific logic. |
| `snapshot` | Collects a blocking process snapshot asynchronously. |
| `check` | Combines identity and process results into a gate decision. |

## Maintenance Considerations

When changing this module, preserve the following invariants:

- Keep unsupported package-manager combinations explicit.
- Do not turn resolver or snapshot errors into `Clear`.
- Preserve the distinction between an observed running holder and an undetermined state.
- Keep application-bundle image discovery limited to the documented directory.
- Retain enough holder metadata for diagnostics.
- Treat changes to `AppIdentity`, `BlockReason`, and `Undetermined` as compatibility-sensitive because update orchestration may pattern-match on them.
- Keep platform-specific behavior behind platform-specific resolver modules so the core decision contract remains portable.

## Summary

The Package Manager Update Gate Core module provides a small, typed safety boundary for package updates. It resolves supported package references, captures a current process snapshot, and applies a fail-closed decision policy. `Clear` is returned only when both inputs are reliable and no relevant process is found; every observed conflict or unresolved condition produces a structured blocked result that callers can explain and handle.