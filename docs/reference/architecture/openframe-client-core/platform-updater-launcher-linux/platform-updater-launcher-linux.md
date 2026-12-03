# Platform Updater Launcher Linux

## Introduction

The Platform Updater Launcher Linux module is the Linux-specific launch adapter for the OpenFrame client updater. It exposes `launch_updater`, accepts the shared updater parameters, records an informational log entry, and currently returns an explicit not-implemented error.

The implementation is part of the `openframe_agent_lib` client library consumed by this repository's OpenFrame client. The source of truth is [`linux.rs` in OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/platform/updater_launcher/linux.rs).

> **Current status:** Linux updater launching is a deliberate stub. The function does not start a process, invoke `systemd`, modify an executable, or return a successful `LaunchedUpdater` value. Callers must use the existing systemd service restart path instead.

## Purpose and Scope

Platform Updater Launcher Linux isolates Linux process-launch behavior behind the platform updater-launcher interface. This keeps platform selection in the shared client architecture while allowing Linux, macOS, and Windows to provide different launch mechanisms.

The current module has one public operation:

| Operation | Input | Output | Current behavior |
|---|---|---|---|
| `launch_updater` | `UpdaterParams` | `Result<LaunchedUpdater>` | Logs an informational message and returns an error stating that the Linux updater is not implemented |

The module is therefore an integration boundary rather than a functioning updater implementation at this time.

## Architecture Overview

The module sits below the shared updater-launcher contract. The shared contract supplies `UpdaterParams` and `LaunchedUpdater`; the Linux implementation is responsible for translating those parameters into an operating-system-specific launch operation.

```mermaid
flowchart LR
    UpdateService["Client Update Service"] --> LauncherContract["Updater Launcher Contract"]
    LauncherContract --> LinuxLauncher["Platform Updater Launcher Linux"]
    LinuxLauncher --> Log["Tracing Info Log"]
    LinuxLauncher --> Failure["Explicit Not Implemented Error"]
    Failure --> Systemd["Existing systemd Service Restart Path"]
```

The arrows represent the intended integration boundary and the current fallback behavior. The Linux function does not call the systemd path itself; it reports that callers should use it.

## Core Component

### `launch_updater`

Source symbol: `openframe-oss-lib.clients.openframe-client.src.platform.updater_launcher.linux::launch_updater`

Signature:

```rust
pub async fn launch_updater(_params: UpdaterParams) -> Result<LaunchedUpdater>
```

Behavior:

1. Accepts the shared `UpdaterParams` value.
2. Deliberately does not inspect or use the parameters. The underscore-prefixed argument communicates that this is intentional.
3. Writes `Launching Linux shell updater` at the informational tracing level.
4. Returns an `anyhow` error with the message `Linux updater not yet implemented. Use systemd service restart instead.`
5. Never returns a successful `LaunchedUpdater` in the current implementation.

The function is asynchronous so that it conforms to the broader launcher interface and can later perform asynchronous process or service coordination without changing its public shape.

## Request and Failure Flow

```mermaid
sequenceDiagram
    participant Caller as Client Update Caller
    participant Launcher as Linux Launcher
    participant Trace as Tracing Subscriber
    participant Systemd as systemd Service Path
    Caller->>Launcher: launch_updater(params)
    Launcher->>Trace: info, launching Linux shell updater
    Launcher-->>Caller: Err, updater not implemented
    Caller->>Systemd: Use service restart path
```

The final call is a caller-side fallback recommendation, not an invocation performed by `launch_updater`.

## Detailed Process Flow

```mermaid
flowchart TD
    Start["Receive UpdaterParams"] --> LogStep["Emit Informational Log"]
    LogStep --> Decision{{"Linux Launcher Implemented?"}}
    Decision -->|"No"| ErrorStep["Construct anyhow Error"]
    ErrorStep --> ReturnError["Return Err"]
    Decision -->|"Future"| LaunchStep["Start Linux Updater"]
    LaunchStep --> ReturnSuccess["Return LaunchedUpdater"]
```

The `Future` branch documents the intended extension point only. It is not reachable in the current code.

## Inputs and Outputs

### `UpdaterParams`

`UpdaterParams` is defined by the shared updater-launcher module. The Linux implementation currently treats it as an opaque contract value and does not read any fields. Consequently, changing parameter contents does not change current Linux behavior.

When a real Linux launcher is implemented, the parameters will likely provide the information needed to identify the updater, its staging data, and its launch context. Those details should be confirmed from the shared type definition before they are relied upon or documented as configuration requirements.

### `LaunchedUpdater`

`LaunchedUpdater` is the shared success type for platform launcher implementations. The current Linux function never constructs or returns it. A future implementation should return it only after the updater launch operation has been accepted by the operating system and any required handoff state has been established.

### Error behavior

The function returns an `anyhow::Error` rather than panicking. The error is deterministic and identifies both the missing capability and the supported operational alternative: restarting through systemd.

Callers should treat this result as an unsupported launch operation, not as evidence that an updater process was started and then failed.

## Runtime Dependencies

| Dependency | Role |
|---|---|
| `anyhow` | Creates the returned application error |
| `tracing` | Emits the informational launch message |
| Shared updater-launcher module | Defines `UpdaterParams` and `LaunchedUpdater` |
| systemd service management | Operational fallback named by the error message; not called by this function |

The module has no direct filesystem, subprocess, network, or service-manager operations in its current implementation.

## Integration With Client Updates

The launcher is a platform-specific endpoint in the client update flow. A higher-level update service can select the Linux implementation when the client is running on Linux, but it must account for the fact that this endpoint currently returns an error for every call.

```mermaid
flowchart LR
    UpdateRequest["Client Update Request"] --> UpdateCoordinator["Update Coordinator"]
    UpdateCoordinator --> PlatformSelect["Select Linux Launcher"]
    PlatformSelect --> LaunchCall["Call launch_updater"]
    LaunchCall --> Unsupported["Receive Unsupported Error"]
    Unsupported --> Restart["Restart Through systemd"]
    Restart --> Resume["Resume Client Update Lifecycle"]
```

The final two steps are operational responsibilities outside this module. This module only exposes the failure that tells the caller which alternative to use.

## Observability

The only emitted event is an informational tracing message:

```text
Launching Linux shell updater
```

The log is useful for distinguishing an attempted Linux launcher call from a failure that occurred before the launcher was reached. The returned error provides the actionable reason for the outcome.

No metrics, structured fields, process identifiers, exit codes, or service-manager status are produced by this module.

## Security and Reliability Considerations

- No command is currently executed, so this implementation does not introduce shell injection or argument-escaping risk.
- No updater binary is selected, copied, replaced, or executed.
- No privileges are requested or changed.
- The explicit error prevents callers from assuming that an update has been launched.
- Because every invocation fails, production update orchestration must provide and monitor the systemd fallback.
- A future implementation should preserve the existing error-oriented contract for launch failures and should avoid reporting success before the updater handoff is reliable.

## Testing Considerations

Tests for the current behavior should verify:

1. `launch_updater` can be awaited with a valid `UpdaterParams` value.
2. The result is always an error in the current implementation.
3. The error identifies Linux updater support as not implemented.
4. The error recommends the systemd service restart path.
5. No successful `LaunchedUpdater` value is produced.

Logging assertions should be used only if the test harness intentionally captures tracing output. The primary behavioral contract is the returned error.

## Implementation Roadmap

A complete Linux implementation should, at minimum:

1. Define the supported systemd handoff model for the updater.
2. Resolve the service or updater entry point from `UpdaterParams`.
3. Validate required paths and permissions before attempting the handoff.
4. Invoke systemd through a safely parameterized mechanism rather than an interpolated shell command.
5. Capture the service-manager result and map failures into actionable `anyhow` errors.
6. Construct `LaunchedUpdater` only after the handoff succeeds.
7. Add tests for missing services, permission failures, unavailable systemd, and successful launch coordination.
8. Add observability for the selected service, operation result, and failure category without logging secrets.

Until those steps are implemented, the supported Linux operational path remains the systemd service restart path referenced by the current error.

## Source Reference

- [Platform Updater Launcher Linux source](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/platform/updater_launcher/linux.rs)
