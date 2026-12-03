# Platform Updater Launcher Core

## Introduction

The Platform Updater Launcher Core module defines the platform-neutral contract for starting an OpenFrame client updater. It supplies the parameter object consumed by platform-specific launchers and the handle returned to the caller after an updater process has been started.

The implementation is part of the `openframe_agent_lib` artifact supplied by OpenFrame OSS Library and is used by the OpenFrame client. The module itself does not contain operating-system process-launching logic. Instead, conditional compilation selects the Linux, macOS, or Windows implementation of `launch_updater`.

Source file: [OpenFrame OSS Library `updater_launcher/mod.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/platform/updater_launcher/mod.rs)

## Purpose and Scope

Platform Updater Launcher Core coordinates the boundary between the client update service and a detached or separately managed updater process. Its responsibilities are to:

- Describe all paths, identifiers, and update metadata needed by an updater.
- Represent whether an update should run normally or only perform rollback behavior.
- Expose a common `launch_updater` function while selecting the implementation for the target operating system.
- Return an optional asynchronous exit watcher when the launched process can be observed by the current client process.

The module does not define update downloading, binary replacement, rollback policy, boot validation, or cleanup behavior. Those concerns are supplied by adjacent client modules such as the client-update service, update-state service, last-known-good service, binary writer, and platform-specific launcher implementations.

## Architectural Position

The launcher is a narrow adapter between update orchestration and platform process management. The client prepares an `UpdaterParams` value, invokes the platform-selected launcher, and receives a `LaunchedUpdater` value. The updater then uses the supplied paths and metadata to perform the update outside the main client process.

```mermaid
flowchart LR
    ClientUpdate["Client Update Service"] --> Params["UpdaterParams"]
    Params --> Launcher["Platform Updater Launcher"]
    Launcher --> Linux["Linux Launcher"]
    Launcher --> MacOS["macOS Launcher"]
    Launcher --> Windows["Windows Launcher"]
    Linux --> Process["Updater Process"]
    MacOS --> Process
    Windows --> Process
    Process --> Watch["Optional Exit Watcher"]
```

The concrete launcher implementation is selected at compile time:

- `target_os = "linux"` selects the Linux implementation.
- `target_os = "macos"` selects the macOS implementation.
- `windows` selects the Windows implementation.

Because the platform modules are conditionally compiled, only the implementation appropriate to the target build is included and re-exported.

## Core Data Structures

### `UpdaterParams`

`UpdaterParams` is the launch contract. It contains the executable, service, state, and recovery information required by the updater.

| Field | Type | Role |
| --- | --- | --- |
| `binary_path` | `PathBuf` | Path associated with the currently running client binary or the binary involved in the update operation. |
| `target_exe` | `PathBuf` | Target executable that the updater is expected to install, replace, or otherwise process. |
| `service_name` | `String` | Service identifier used when coordinating the client process with the operating-system service manager. |
| `update_state_path` | `String` | Location of persisted update state used to communicate progress or recovery status. |
| `target_version` | `String` | Version the update operation is attempting to install. |
| `boot_marker_path` | `PathBuf` | Location of the boot marker used to record or validate startup after an update. |
| `lkg_path` | `PathBuf` | Last-known-good state or artifact location used by recovery and rollback logic. |
| `transcript_path` | `PathBuf` | Location for update execution or recovery transcript data. |
| `rollback_only` | `bool` | Indicates that the launcher should request rollback-only behavior rather than a normal update. |

The structure has public fields and no constructor in the supplied core file. Callers therefore assemble it directly and must provide internally consistent paths and metadata.

### `LaunchedUpdater`

`LaunchedUpdater` describes the result of launching the updater:

```rust
pub struct LaunchedUpdater {
    pub exit_watch: Option<JoinHandle<Option<ExitStatus>>>,
}
```

The `exit_watch` field has three layers of meaning:

1. `Some(handle)` means the launcher created an asynchronous task that can observe the updater while the current client process remains alive.
2. `Some(handle)` resolving to `Some(status)` means the updater exited and supplied an operating-system exit status.
3. `Some(handle)` resolving to `None` means the wait operation itself failed.
4. `None` means the updater cannot be watched from the current process, or the platform launcher intentionally does not provide a watcher.

The outer `Option` therefore distinguishes watchability from the inner result of waiting for a process exit.

## Launch Contract

The module re-exports one platform-specific function:

```rust
pub use <platform>::launch_updater;
```

The exact function signature is defined by the selected platform module, which is not included in the supplied core component. The shared contract is nevertheless visible through `UpdaterParams` and `LaunchedUpdater`: callers provide update context and receive a launch result that may include an asynchronous exit watcher.

A typical call sequence is:

```mermaid
sequenceDiagram
    participant Client as Client Update Service
    participant Core as Platform Updater Launcher Core
    participant OS as Operating System Launcher
    participant Updater as Updater Process
    Client->>Core: Build UpdaterParams
    Core->>OS: Call launch_updater
    OS->>Updater: Start updater with update context
    OS-->>Core: Return LaunchedUpdater
    Core-->>Client: Return optional exit watcher
    Updater-->>OS: Exit with status
    OS-->>Client: Watch task resolves when observable
```

The sequence is intentionally asynchronous: launching returns control to the client while the updater can continue independently. The client may observe completion when a watcher is available, but it must also support the absence of a watcher.

## Update and Recovery Data Flow

The parameters connect update execution with persistence and recovery services. The launcher does not interpret these values; it transports them to the platform-specific updater boundary.

```mermaid
flowchart TD
    State["Update State Service"] --> Context["UpdaterParams"]
    Version["Target Version"] --> Context
    Paths["Binary and Recovery Paths"] --> Context
    Service["Service Identity"] --> Context
    Mode{{"Rollback Only?"}} --> Context
    Context --> Launch["launch_updater"]
    Launch --> Update["Updater Process"]
    Update --> StateFile["Persisted Update State"]
    Update --> Marker["Boot Marker"]
    Update --> Lkg["Last-Known-Good Data"]
    Update --> Transcript["Update Transcript"]
```

The recovery-related fields indicate that the updater participates in a broader recovery protocol:

- Update state can communicate incomplete, active, or completed work across process boundaries.
- The boot marker can be used to distinguish a successful post-update start from an attempted start.
- Last-known-good data provides a recovery target when the new executable cannot start correctly.
- The transcript path provides durable diagnostic context for update and rollback operations.
- `rollback_only` allows a recovery invocation without requesting another forward update.

The supplied core file does not specify file formats, state values, retry intervals, or rollback decision rules. Those details belong to the update-state, last-known-good, and platform updater implementations.

## Platform Selection

The module uses Rust conditional compilation rather than runtime platform detection:

```rust
#[cfg(windows)]
mod windows;
#[cfg(windows)]
pub use windows::launch_updater;

#[cfg(target_os = "macos")]
mod macos;
#[cfg(target_os = "macos")]
pub use macos::launch_updater;

#[cfg(target_os = "linux")]
mod linux;
#[cfg(target_os = "linux")]
pub use linux::launch_updater;
```

This design provides a stable import location for callers while allowing each operating system to implement its own process and service-management requirements. Platform-specific behavior may differ in how it starts the updater, detaches it, handles service shutdown, and determines whether an exit watcher is possible.

## Lifecycle and Ownership

`UpdaterParams` owns its path and string values. This makes the launch context self-contained and suitable for transfer into an asynchronous task or a child-process setup routine.

`LaunchedUpdater` owns an optional Tokio `JoinHandle`. The handle represents the client-side task that waits for process termination when observation is supported. Consumers should treat the watcher as optional and should handle both of these cases:

- A watcher is available and eventually resolves with an exit status or a wait failure.
- No watcher is available, so completion must be inferred through other update-state or startup mechanisms.

The core module does not prescribe whether the caller must await, abort, or detach the returned task. That policy is owned by the caller and the selected platform implementation.

## Error and Failure Semantics

The core types expose failure possibilities without defining a single error enum:

- The launch function may fail before returning a `LaunchedUpdater`; the concrete error type is defined by the platform module.
- A returned watcher may resolve to `None` when waiting for process termination fails.
- No watcher may be returned when the updater cannot be observed by the current process.
- The updater itself may exit with a non-success `ExitStatus`; interpreting that status is outside this core module.
- Invalid paths, unavailable services, locked executables, insufficient permissions, or platform process restrictions are handled by the platform-specific launcher and the surrounding update services.

Operationally, durable update state and boot markers are important because process exit observation is not guaranteed on every platform or launch mode.

## Relationship to Adjacent Client Modules

The module tree places Platform Updater Launcher Core alongside several components that normally participate in a client update:

- **Platform Updater Launcher Linux**, **Platform Updater Launcher macOS**, and **Platform Updater Launcher Windows** provide the target-specific `launch_updater` implementations.
- **Client Update Service** prepares and applies client updates and is the likely orchestration boundary for launching an updater.
- **Update State Service** persists state needed across process restarts.
- **Last-Known-Good Service** supplies recovery markers and transcript paths.
- **Binary Writer** performs executable replacement operations.
- **Update Cleanup Service** removes temporary update artifacts after completion.
- **Tool Run Manager** coordinates running tools and client-update-pending state.
- **System Service** and **Service Adapter** support service lifecycle operations around installation and restart.

These names are module-tree relationships rather than additional source claims from the supplied file. The launcher core remains deliberately small: it defines the data exchanged with those concerns and selects the platform implementation.

## Design Characteristics

### Stable Caller API

Callers use the same module-level launcher name regardless of target operating system. Platform selection is hidden behind conditional compilation.

### Explicit Recovery Context

Recovery paths and rollback mode are explicit fields rather than implicit global state. This makes the updater invocation auditable and allows a separate process to continue the operation after the client exits.

### Optional Observability

The optional exit watcher accurately models platform differences. A caller cannot assume that the parent process can always wait for the updater.

### Minimal Core Responsibilities

The core module does not duplicate platform logic or update policy. It serves as a typed boundary between update orchestration and operating-system-specific process launching.

## Maintenance Guidance

When changing this module:

1. Preserve field meaning and update all platform launchers if `UpdaterParams` changes.
2. Keep the distinction between an unavailable watcher and a failed wait operation.
3. Review callers that construct `UpdaterParams` whenever fields are added, removed, or renamed.
4. Verify Linux, macOS, and Windows builds because conditional compilation can hide platform-specific breakage.
5. Keep persistence and recovery semantics documented in the modules that own update state, boot markers, and last-known-good data.
6. Treat paths and service identifiers as security-sensitive inputs and preserve the validation performed by platform-specific launchers.

## Summary

Platform Updater Launcher Core is the cross-platform contract for starting OpenFrame client updater processes. `UpdaterParams` carries executable, service, version, persistence, recovery, and rollback context. `LaunchedUpdater` reports whether asynchronous process-exit observation is available. Conditional compilation then re-exports the Linux, macOS, or Windows launcher behind a common client-facing boundary.
