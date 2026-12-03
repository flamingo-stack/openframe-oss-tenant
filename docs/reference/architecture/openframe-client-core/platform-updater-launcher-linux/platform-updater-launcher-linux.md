# Platform Updater Launcher Linux

## Overview

The Platform Updater Launcher Linux module is the Linux-specific adapter for starting the OpenFrame client updater. It exposes one asynchronous operation, `launch_updater`, which accepts updater parameters and returns either a `LaunchedUpdater` value or an error.

The current implementation is an explicit placeholder. It records an informational log entry and returns an error stating that the Linux updater is not implemented and that a systemd service restart should be used instead. It does not start a process, invoke systemd, modify the installed binary, or report a successful launch.

The module is implemented in the OpenFrame OSS Library and is consumed at runtime by the OpenFrame client packaged by OpenFrame OSS Tenant. Source: [linux.rs in OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/platform/updater_launcher/linux.rs).

## Purpose and Scope

Platform Updater Launcher Linux isolates Linux-specific updater-launch behavior from the platform-independent update orchestration code. Its intended responsibility is narrow:

- Accept the updater request represented by `UpdaterParams`.
- Start or hand off execution to the Linux updater mechanism.
- Return a `LaunchedUpdater` describing the launched update operation.
- Surface launch failures through the function result.

Only the function boundary exists today. The implementation currently provides failure signaling rather than updater execution.

## Module Position

The launcher belongs to the platform updater subsystem of the Rust OpenFrame client. The surrounding updater design contains a platform-independent launcher contract and platform-specific implementations for Linux, macOS, and Windows. The Linux implementation is therefore selected by platform-specific compilation or dispatch outside this file, while the common updater types are defined by the updater launcher core.

```mermaid
flowchart LR
    UpdateService["OpenFrame Client Update Service"] --> UpdaterCore["Platform Updater Launcher Core"]
    UpdaterCore --> LinuxLauncher["Platform Updater Launcher Linux"]
    UpdaterCore --> MacLauncher["Platform Updater Launcher macOS"]
    UpdaterCore --> WindowsLauncher["Platform Updater Launcher Windows"]
    LinuxLauncher --> LinuxResult["Error: Linux updater not implemented"]
```

The module is part of the `openframe_agent_lib` implementation supplied by OpenFrame OSS Library. OpenFrame OSS Tenant consumes that client library as part of its client service rather than reimplementing the launcher in the tenant repository.

## Public API

### `launch_updater`

```rust
pub async fn launch_updater(_params: UpdaterParams) -> Result<LaunchedUpdater>
```

`launch_updater` has the following contract as implemented:

| Aspect | Behavior |
| --- | --- |
| Input | Takes `UpdaterParams` by value. The parameter is currently unused. |
| Execution model | Asynchronous Rust function. |
| Logging | Emits the informational message `Launching Linux shell updater`. |
| Success | No success path exists in the current implementation. |
| Failure | Returns an `anyhow` error explaining that the Linux updater is not implemented. |
| Side effects | Logging only. No process, file, binary, or service side effect occurs. |

The leading underscore on `_params` makes the unused input intentional at compile time. It also makes clear that the current stub does not inspect update paths, versions, arguments, or restart settings.

## Current Control Flow

The function has a single execution path after entry: log the attempted launch, construct an error, and return it.

```mermaid
flowchart TD
    Start["Caller invokes launch_updater"] --> Receive["Receive UpdaterParams"]
    Receive --> Log["Write informational launch log"]
    Log --> BuildError["Build anyhow error"]
    BuildError --> ReturnError["Return Err to caller"]
```

The returned error text is:

```text
Linux updater not yet implemented. Use systemd service restart instead.
```

This message is both an operational indication and a statement of the current fallback. It does not mean that this function performs the service restart; the caller or deployment mechanism must arrange that independently.

## Component Relationships

The module uses three external concepts:

1. **`UpdaterParams`** — the common input type for platform updater launchers. The Linux implementation receives it but does not currently consume it.
2. **`LaunchedUpdater`** — the common successful-result type. The current Linux implementation never constructs one.
3. **`anyhow::Result` and `anyhow!`** — error transport and construction used to return a descriptive failure.

It also uses `tracing::info` for observability. No HTTP client, filesystem abstraction, process executor, service manager, or binary writer is called from this implementation.

```mermaid
flowchart LR
    Params["UpdaterParams"] --> Launcher["launch_updater"]
    Launcher --> Tracing["tracing::info"]
    Launcher --> ErrorFactory["anyhow!"]
    ErrorFactory --> Result["Result<LaunchedUpdater>"]
    Result --> Caller["Update Orchestration Caller"]
```

## Runtime Behavior

A caller that invokes the function should treat the result as an unsupported-operation failure on Linux. The behavior is deterministic:

1. The function is entered with updater parameters.
2. An informational message is emitted.
3. No updater process or service command is started.
4. An error is returned immediately.
5. The caller receives no `LaunchedUpdater` value and must apply its own fallback or report the update as failed.

There is no retry loop, timeout, lock acquisition, privilege escalation, update-state transition, or cleanup in this module.

## Systemd Handoff

The source comment identifies systemd as the intended Linux integration point. The current code does not call `systemctl`, communicate with a systemd API, or create a transient unit. The phrase “Use systemd service restart instead” should therefore be interpreted as an operational requirement for the current release, not as an implemented code path.

A future implementation could use the existing common updater parameters to coordinate a safe service restart, but the exact unit name, command arguments, privilege requirements, restart policy, and post-restart confirmation are not defined by this file. Those details must be established in the surrounding service and deployment contracts before implementation.

## Failure Semantics

The failure is returned as an `anyhow::Error`, allowing callers to add context or propagate it through their existing update error handling. Because the error is generated before any update work begins, it represents an unsupported launcher capability rather than a partial update.

Operationally, callers should distinguish this condition from failures such as:

- An updater binary that cannot be executed.
- A service restart that times out.
- A staged update that fails validation.
- A post-restart health check failure.

None of those conditions can currently originate in this module because no corresponding operation is attempted.

## Observability

The module emits one informational event before returning the error:

```text
Launching Linux shell updater
```

This event confirms that the Linux launcher was selected and invoked. It does not confirm that an updater was launched. Monitoring should pair this event with the returned error or the caller’s update outcome to avoid treating the log message as a successful update start.

## Platform Comparison

The module tree contains separate launcher implementations for macOS and Windows, plus the shared updater launcher core. Those platform modules define the comparison boundary for future Linux work, but their implementation details are outside this module’s verified source. The Linux-specific guarantee is limited to the behavior documented here: logging followed by an explicit unsupported-operation error.

```mermaid
classDiagram
    class UpdaterParams
    class LaunchedUpdater
    class LinuxLauncher {
        +launch_updater(params) Result~LaunchedUpdater~
    }
    LinuxLauncher ..> UpdaterParams : accepts
    LinuxLauncher ..> LaunchedUpdater : intended result
```

## Implementation Considerations

Any implementation that replaces the stub should preserve the existing public function boundary and define the following behaviors explicitly:

- **Service identity:** identify which systemd unit owns the running OpenFrame client.
- **Privilege model:** determine whether the launcher runs as the service account, through a privileged helper, or through another controlled mechanism.
- **Update handoff:** define how staged binaries and update metadata are passed to the restarted service.
- **Concurrency:** prevent overlapping update launches and coordinate with any existing update lock.
- **Failure reporting:** distinguish command rejection, timeout, service failure, and post-restart failure.
- **State recovery:** ensure the update state records whether the restart was requested and whether the new process became healthy.
- **Observability:** retain the launch event and add structured success or failure context without claiming success before confirmation.

These are design requirements for future work, not behaviors currently provided by `launch_updater`.

## Testing Guidance

Tests for the current implementation should verify:

- `launch_updater` returns an error on Linux.
- The error identifies that the Linux updater is not implemented.
- The function does not require a valid updater parameter configuration to reach its current result.
- No updater process or systemd command is invoked as a side effect.

When systemd support is implemented, tests should additionally cover command construction, permission failures, service restart outcomes, timeout handling, concurrent launch protection, and confirmation that the new client process is healthy.

## Summary

Platform Updater Launcher Linux is the Linux platform adapter for OpenFrame client self-updates. Its API is asynchronous and compatible with the shared updater launcher contract, but its current implementation is intentionally incomplete: it logs an attempted launch and returns an explicit error directing operations toward a systemd service restart. Until the Linux launcher is implemented, callers must not interpret a call to `launch_updater` as a successful update start.
