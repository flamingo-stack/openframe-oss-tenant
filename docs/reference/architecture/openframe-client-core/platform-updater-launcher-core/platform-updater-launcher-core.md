# Platform Updater Launcher Core

## Overview

The Platform Updater Launcher Core module defines the cross-platform contract for starting the OpenFrame client updater. It is implemented in the Rust `openframe_agent_lib` artifact supplied by OpenFrame OSS Library and consumed by the OpenFrame client.

The module is intentionally small: it owns the platform-neutral launch inputs and the result handle used by the caller to observe a launched updater. Operating-system-specific process creation is delegated to the Linux, macOS, and Windows launcher modules selected at compile time.

Source implementation: [Platform Updater Launcher Core in OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/platform/updater_launcher/mod.rs).

## Responsibilities

Platform Updater Launcher Core has four primary responsibilities:

- Define `UpdaterParams`, the complete set of inputs required by an updater process.
- Define `LaunchedUpdater`, the platform-independent return value from a launch operation.
- Select and re-export the correct `launch_updater` implementation for the target operating system.
- Provide an optional asynchronous exit watcher without forcing every platform to support process observation.

The module does not itself implement update downloading, binary replacement, rollback policy, service control, or update-state persistence. Those concerns are represented by paths and flags in `UpdaterParams` and are performed by the updater process or by neighboring update services.

## Position in the Client Architecture

The module sits at the boundary between the running client and a separately launched updater. The client prepares update context, invokes the platform-specific `launch_updater` function through the common module interface, and then continues or transitions toward shutdown while the updater performs the privileged or disruptive work.

```mermaid
flowchart LR
    Client["OpenFrame Client"] --> UpdateService["Client Update Orchestration"]
    UpdateService --> Launcher["Platform Updater Launcher Core"]
    Launcher --> Linux["Linux Launcher"]
    Launcher --> MacOS["macOS Launcher"]
    Launcher --> Windows["Windows Launcher"]
    Linux --> Updater["Updater Process"]
    MacOS --> Updater
    Windows --> Updater
    Updater --> Target["Target Client Binary"]
    Updater --> State["Update State and Recovery Files"]
```

The platform launcher modules are selected through conditional compilation. Only the implementation matching the build target is compiled and re-exported as `launch_updater`.

## Public Data Structures

### `UpdaterParams`

`UpdaterParams` is a public Rust struct containing the launch context. Its fields describe both the process to update and the files needed to coordinate safe completion and recovery.

| Field | Type | Role |
| --- | --- | --- |
| `binary_path` | `PathBuf` | Identifies the currently running client binary or its installation location for updater coordination. |
| `target_exe` | `PathBuf` | Identifies the executable that the update operation targets. |
| `service_name` | `String` | Supplies the platform service identity when service coordination is required. |
| `update_state_path` | `String` | Points to persisted update state shared between the client and updater. |
| `target_version` | `String` | Carries the version the updater is expected to install. |
| `boot_marker_path` | `PathBuf` | Identifies the boot marker used to record or validate a post-update startup. |
| `lkg_path` | `PathBuf` | Identifies the last-known-good information used by recovery or rollback logic. |
| `transcript_path` | `PathBuf` | Identifies the updater transcript or diagnostic output location. |
| `rollback_only` | `bool` | Requests rollback-only behavior instead of a normal update path. |

The struct contains paths rather than open file handles or platform-specific objects. This keeps the launch contract serializable at the conceptual level and lets each platform implementation interpret installation, service, and process details according to its operating-system conventions.

### `LaunchedUpdater`

`LaunchedUpdater` is the launch result returned to the caller. It contains one field:

- `exit_watch`: an optional Tokio `JoinHandle` whose output is `Option<ExitStatus>`.

When present, the handle can be awaited to observe the updater's exit status while the client process remains alive. The nested `Option` distinguishes a completed process from a failure to obtain its exit status. The outer `Option` represents platforms or launch paths where the child cannot be watched by the current process.

```mermaid
classDiagram
    class UpdaterParams {
        +PathBuf binary_path
        +PathBuf target_exe
        +String service_name
        +String update_state_path
        +String target_version
        +PathBuf boot_marker_path
        +PathBuf lkg_path
        +PathBuf transcript_path
        +bool rollback_only
    }

    class LaunchedUpdater {
        +Option~JoinHandle~Option~ExitStatus~~~ exit_watch
    }

    class PlatformLauncher {
        +launch_updater(UpdaterParams) LaunchedUpdater
    }

    PlatformLauncher ..> UpdaterParams : consumes
    PlatformLauncher ..> LaunchedUpdater : returns
```

## Launch Contract

The module exposes `launch_updater` by re-exporting one implementation according to the compilation target:

```rust
#[cfg(windows)]
pub use windows::launch_updater;

#[cfg(target_os = "macos")]
pub use macos::launch_updater;

#[cfg(target_os = "linux")]
pub use linux::launch_updater;
```

This gives callers one logical API while preserving platform-specific process-launch behavior. Callers do not need to import a platform module directly or branch on the operating system at the call site.

The available target mappings are:

| Build target | Selected implementation | Public entry point |
| --- | --- | --- |
| Windows | `platform-updater-launcher-windows` | `launch_updater` |
| macOS | `platform-updater-launcher-macos` | `launch_updater` |
| Linux | `platform-updater-launcher-linux` | `launch_updater` |

The source file does not provide a fallback implementation for other targets. Builds for unsupported targets therefore cannot obtain a launcher from this module unless another supported configuration is added.

## End-to-End Process Flow

The following flow describes the contract visible from this module. The details of process creation and updater behavior belong to the selected platform implementation and the updater executable.

```mermaid
sequenceDiagram
    participant Client as OpenFrame Client
    participant Core as Launcher Core
    participant Platform as Platform Launcher
    participant Updater as Updater Process
    participant Watcher as Exit Watcher

    Client->>Client: Prepare update paths and version
    Client->>Core: Build UpdaterParams
    Core->>Platform: Dispatch launch_updater
    Platform->>Updater: Start updater with launch context
    Platform-->>Core: Return LaunchedUpdater
    Core-->>Client: Return optional exit_watch
    Client->>Watcher: Await watcher when available
    Updater->>Updater: Apply update or rollback
    Updater-->>Watcher: Publish process exit status
```

## Update and Recovery Context

The parameter set shows that the launcher participates in a coordinated update lifecycle rather than a simple executable spawn:

1. The client identifies the target executable and target version.
2. The client supplies an update-state location so the updater and subsequent client boot can share progress information.
3. Boot-marker and last-known-good paths support post-update validation and recovery.
4. The transcript path provides a durable place for updater diagnostics.
5. `rollback_only` allows the same launch contract to initiate recovery without introducing a second launcher API.
6. The optional exit watcher lets a still-running client react to updater completion when the operating system permits observation.

The launcher itself should be treated as an orchestration boundary. It passes context to the updater; it does not establish the semantic meaning of each state file or execute the update algorithm in the module shown here.

## Failure and Observation Semantics

`LaunchedUpdater::exit_watch` has deliberately conservative semantics:

- `Some(handle)` means the launch path provides an asynchronous observation task.
- The task resolving to `Some(exit_status)` means the updater process exit status was obtained.
- The task resolving to `None` means waiting or status retrieval failed.
- `None` for `exit_watch` means the process cannot be watched through this interface, even if launch succeeded.

Consumers should not assume that an absent watcher means the updater failed. They should use the update-state, boot-marker, last-known-good, and transcript mechanisms supplied in `UpdaterParams` for durable recovery decisions.

## Concurrency Model

The exit watcher uses Tokio's `JoinHandle`, so observation is asynchronous and integrated with the client's Tokio runtime. The launcher contract separates process lifetime from the caller's immediate control flow:

- Launch returns without requiring the caller to block until the updater finishes.
- The watcher can be awaited, cancelled, or managed according to the caller's lifecycle policy.
- The updater may outlive the client when the platform launcher detaches or otherwise transfers process ownership.

The module does not define cancellation, retry, timeout, or shutdown policy. Those policies belong to the caller and the selected platform implementation.

## Dependency Relationships

Platform Updater Launcher Core has a narrow direct dependency surface:

- Rust standard library types for paths and process exit statuses.
- Tokio's `JoinHandle` for asynchronous exit observation.
- One compile-time-selected platform launcher module.

At the client level, the module is related to the broader update subsystem, including the client update orchestration, update-state handling, binary writing, service management, cleanup, and last-known-good recovery components. Those components provide the context represented by the launch parameters, while this module provides the common handoff point.

```mermaid
flowchart TD
    Params["UpdaterParams"] --> Binary["Binary and Installation Context"]
    Params --> Service["Service Identity"]
    Params --> StateFiles["State, Boot Marker, LKG, Transcript"]
    Params --> Mode["Normal Update or Rollback Only"]
    Binary --> Launcher["Selected Platform Launcher"]
    Service --> Launcher
    StateFiles --> Launcher
    Mode --> Launcher
    Launcher --> Result["LaunchedUpdater"]
    Result --> Watch["Optional Async Exit Watch"]
```

## Platform Selection Behavior

Conditional compilation is the module's primary portability mechanism. The same public names are available to supported callers, but the implementation is chosen before runtime:

```mermaid
flowchart TD
    Target["Rust Build Target"] --> Decision{{"Supported Platform?"}}
    Decision -->|"Linux"| Linux["Compile Linux Launcher"]
    Decision -->|"macOS"| MacOS["Compile macOS Launcher"]
    Decision -->|"Windows"| Windows["Compile Windows Launcher"]
    Decision -->|"Other"| Unsupported["No Launcher Re-export"]
    Linux --> Api["Expose launch_updater"]
    MacOS --> Api
    Windows --> Api
```

This design avoids runtime platform detection for the launch operation and ensures that platform-specific APIs remain isolated from the shared client-facing contract.

## Operational Considerations

When integrating this module, maintainers should account for the following:

- All paths must be valid for the selected platform and accessible to the updater process.
- The service name must match the service identity used by the platform-specific service integration.
- Update-state and recovery files should be placed where both the current client and updater can access them under their respective privilege contexts.
- Transcript handling should be retained long enough to diagnose failed updates.
- A caller should handle both the presence and absence of `exit_watch`.
- A successful process launch is not equivalent to a successful update; final status must be determined from updater results and recovery state.
- Unsupported compilation targets need an explicit implementation before this module can expose `launch_updater` for them.

## Testing Considerations

Tests around this module should focus on contract and selection behavior rather than duplicating platform updater internals:

- Construct `UpdaterParams` with representative paths, versions, service names, and rollback modes.
- Verify that supported build targets expose the expected `launch_updater` symbol.
- Exercise handling of an available exit watcher and a launch result without one.
- Verify that callers do not treat a missing watcher as an update failure.
- Test recovery-oriented inputs, especially `boot_marker_path`, `lkg_path`, `update_state_path`, and `rollback_only`.
- Keep platform-specific process and permission tests in their respective launcher modules.

## Summary

Platform Updater Launcher Core is the stable, platform-neutral handoff between the OpenFrame client and its updater process. `UpdaterParams` carries executable, service, version, state, recovery, and diagnostic context. `LaunchedUpdater` returns an optional asynchronous process-exit watcher. Conditional compilation maps the shared `launch_updater` API to Linux, macOS, or Windows implementations, allowing update orchestration to remain consistent while process-launch details stay platform-specific.
