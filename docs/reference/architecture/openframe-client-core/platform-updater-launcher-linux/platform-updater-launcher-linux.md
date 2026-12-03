# Platform Updater Launcher Linux

## Overview

The Platform Updater Launcher Linux module is the Linux-specific launch adapter for the OpenFrame client updater. It belongs to the `openframe-client-core` platform layer and is supplied at runtime by the `openframe_agent_lib` artifact from OpenFrame OSS Library.

The module currently provides a deliberate, explicit fallback rather than a working updater process launcher. Its `launch_updater` function records that a Linux shell updater was requested and then returns an error explaining that Linux updater support is not implemented. The intended future integration point is a `systemd`-based updater and service restart flow.

Source implementation: [Linux updater launcher](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/platform/updater_launcher/linux.rs).

## Module Position

The launcher is one implementation of the platform updater launcher abstraction:

```mermaid
flowchart TD
    UpdateService["OpenFrame Client Update Service"] --> LauncherCore["Platform Updater Launcher Core"]
    LauncherCore --> LinuxLauncher["Platform Updater Launcher Linux"]
    LauncherCore --> MacLauncher["Platform Updater Launcher macOS"]
    LauncherCore --> WindowsLauncher["Platform Updater Launcher Windows"]
    LinuxLauncher --> AgentLib["openframe_agent_lib"]
    AgentLib --> Tenant["OpenFrame OSS Tenant Client"]
```

The current module is therefore an operating-system adapter, not the complete update workflow. Version validation, downgrade protection, update-state bookkeeping, staging, and post-launch recovery are owned by surrounding client services. The Linux adapter is responsible only for the platform-specific launch step represented by `launch_updater`.

## Core API

### `launch_updater`

```rust
pub async fn launch_updater(_params: UpdaterParams) -> Result<LaunchedUpdater>
```

The function has three observable behaviors:

1. It accepts the platform-neutral `UpdaterParams` value.
2. It logs `Launching Linux shell updater` at the `info` level.
3. It returns an `anyhow` error with the message `Linux updater not yet implemented. Use systemd service restart instead.`

Because the function returns an error on every invocation in the current implementation, it never returns a `LaunchedUpdater` value and does not spawn a child process, replace a binary, update a service, or monitor updater exit status.

The leading underscore in `_params` is significant: it documents that the Linux implementation currently does not consume any of the supplied update parameters.

## Input Contract

`launch_updater` receives `UpdaterParams`, which describes the update operation that a future launcher must execute:

| Field | Type | Intended Role |
| --- | --- | --- |
| `binary_path` | `PathBuf` | Path to the updater or staged update binary. |
| `target_exe` | `PathBuf` | Executable that should be updated or replaced. |
| `service_name` | `String` | Service identity used for service coordination, expected to be important for `systemd`. |
| `update_state_path` | `String` | Location of persisted update-state information. |
| `target_version` | `String` | Version the updater should install. |
| `boot_marker_path` | `PathBuf` | Marker used to track boot or update-attempt state. |
| `lkg_path` | `PathBuf` | Last-known-good information used by update recovery. |
| `transcript_path` | `PathBuf` | Location for updater execution diagnostics. |
| `rollback_only` | `bool` | Indicates that the operation should perform rollback behavior instead of a normal update. |

These fields establish the interface expected by a future Linux implementation, but the current function intentionally ignores them.

## Return Contract

The platform-neutral return type is `LaunchedUpdater`:

```rust
pub struct LaunchedUpdater {
    pub exit_watch: Option<JoinHandle<Option<ExitStatus>>>,
}
```

`exit_watch` is designed to let the caller observe an updater process while the client remains alive. Its documented meanings are:

- `Some(handle)`: the updater can be watched asynchronously.
- `Some(handle)` resolving to `Some(status)`: the process exited with an operating-system status.
- `Some(handle)` resolving to `None`: waiting for the process failed.
- `None`: the platform cannot provide an exit watcher.

The Linux implementation never reaches this contract successfully today. Callers must handle the returned error before attempting to use `exit_watch`.

## Current Execution Flow

```mermaid
sequenceDiagram
    participant Service as Update Service
    participant Launcher as Linux Launcher
    participant Log as Tracing Logger
    Service->>Launcher: launch_updater(UpdaterParams)
    Launcher->>Log: info("Launching Linux shell updater")
    Launcher-->>Service: Err(anyhow!("Linux updater not yet implemented..."))
    Service->>Service: Handle failed launch and retain update recovery behavior
```

No operating-system command is invoked. In particular, the current implementation does not call `systemctl`, does not create a detached process, does not restart the configured service, and does not write update state.

## Relationship to Client Update Processing

The surrounding update service performs policy and bookkeeping before it reaches a platform launcher. The supplied update-service implementation shows that it:

- validates and canonicalizes the requested version;
- skips requests for the already-running version;
- applies a last-known-good downgrade guard when downgrades are disabled;
- records an updating status;
- executes the update operation;
- marks failures and clears stale update state when execution fails; and
- returns `UpdateLaunch::Launched` only when the update execution path succeeds.

The Linux launcher is the platform boundary within that execution path. Its unconditional error causes the update attempt to fail until a Linux launch strategy is implemented or the caller provides an alternate service-restart mechanism.

```mermaid
flowchart TD
    Request["Client Update Request"] --> Validate["Validate Target Version"]
    Validate --> Guard["Apply Version And Recovery Guards"]
    Guard --> State["Record Updating State"]
    State --> Launch["Invoke Linux Launcher"]
    Launch --> Decision{{"Launcher Implemented?"}}
    Decision -->|"No"| Failure["Return Launch Error"]
    Decision -->|"Yes"| Watch["Return LaunchedUpdater"]
    Failure --> Cleanup["Mark Failure And Clear Stale State"]
    Watch --> Monitor["Monitor Update Or Service Restart"]
```

## Intended Linux Design

The source comment identifies `systemd` as the intended implementation mechanism. A completed implementation would need to define, and test, at least the following responsibilities:

1. Resolve how `service_name` maps to the managed Linux service.
2. Transfer the update parameters to a safe updater process or service action.
3. Coordinate stopping or restarting the client so the target executable is not in use.
4. Preserve update-state, boot-marker, last-known-good, and transcript semantics.
5. Return a `LaunchedUpdater` with an appropriate exit watcher when process monitoring is possible.
6. Report failures without leaving the client in an ambiguous update state.

These are design requirements inferred from the platform-neutral API and surrounding update model. They are not implemented by the current module.

## Dependency And Boundary View

```mermaid
flowchart LR
    Params["UpdaterParams"] --> Linux["launch_updater"]
    Linux --> Tracing["tracing::info"]
    Linux --> Error["anyhow::Error"]
    Linux -.-> Systemd["systemd Service Restart, Planned"]
    Linux -.-> Process["Updater Process, Not Spawned"]
    Linux -.-> Watch["LaunchedUpdater, Not Returned"]
```

The implemented dependencies are intentionally small:

- `anyhow` supplies the `Result` error and the constructed failure.
- `tracing` supplies the informational launch log.
- The parent updater-launcher module supplies `UpdaterParams` and `LaunchedUpdater`.
- `systemd` is a stated future integration target, not a dependency used by this source file.

## Failure Semantics

The error is deterministic and immediate. It is not a transient network, permission, filesystem, or child-process failure. Retrying the same call without changing the implementation will produce the same result.

Operationally, consumers should treat this as an unsupported-platform-launch condition rather than as evidence that the requested version is invalid. The update service remains responsible for setting failure status, clearing incomplete state where appropriate, and allowing its higher-level delivery mechanism to retry according to its own policy.

## Observability

The only event emitted by this module is an informational log before the error is returned:

```text
Launching Linux shell updater
```

The module does not currently emit a success event, process identifier, service status, exit code, transcript entry, or update-state transition. Those signals must come from surrounding services until the Linux launcher is implemented.

## Testing Considerations

Tests for the current behavior should verify that:

- `launch_updater` is asynchronous and can be called with a complete `UpdaterParams` value;
- the result is always an error;
- the error identifies Linux updater support as not implemented and points to `systemd` service restart as the current alternative; and
- no child process or service command is started as a side effect.

When implementation begins, additional tests should cover service-name handling, privilege requirements, executable replacement coordination, rollback-only updates, state-file preservation, restart failures, and exit-watch behavior.

## Limitations And Operational Guidance

- Linux updater launching is not implemented in the current artifact.
- The module does not itself restart a `systemd` service despite naming `systemd` in its error message.
- `UpdaterParams` values are currently accepted for interface compatibility only.
- A successful `LaunchedUpdater` cannot currently be obtained from this function.
- Any deployment that requires client self-update on Linux must provide an external service-restart/update strategy or defer the update until support is available.

## Source And Version Context

This module is assembled from OpenFrame OSS Library's `openframe_agent_lib` client implementation. OpenFrame OSS Tenant consumes the corresponding client library at the repository's pinned library version, while the source definition linked above is the authoritative implementation reference for this module.
