# Platform Detached Process

The Platform Detached Process module provides the platform-specific process-launching primitive used by the OpenFrame client when a client subcommand must continue running after the client service is stopped by its service manager. It exposes one public operation, `spawn_detached`, and selects the appropriate implementation at compile time for macOS and Windows.

The implementation belongs to the OpenFrame OSS Library's Rust OpenFrame client source and is consumed at runtime by this repository's OpenFrame client applications through the `openframe_agent_lib` artifact. The source file is [detached_process.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/platform/detached_process.rs).

## Purpose

A normal child process can remain associated with the service that created it. When the service manager stops that service, the child may also be signaled or terminated. Platform Detached Process avoids that coupling for supported operating systems:

- On macOS, the child enters a new process session with `setsid` so launchd cannot stop it as part of the client service's session.
- On Windows, the child is created with `CREATE_NO_WINDOW` and `DETACHED_PROCESS`, allowing it to continue after the Service Control Manager stops the client service.
- On other operating systems, the operation fails explicitly because no detached-process strategy is implemented.

The function returns the spawned `Child`, allowing the caller to retain the process handle and observe or manage the child according to the caller's lifecycle policy.

## Module Position

Platform Detached Process is a focused leaf module within the OpenFrame client platform layer. It does not implement service installation, update orchestration, uninstall behavior, or command routing. Those higher-level concerns decide when a detached subcommand is needed and provide the executable path and subcommand. This module only performs the platform-specific spawn operation.

```mermaid
flowchart LR
    Caller["OpenFrame Client Caller"] --> Spawn["spawn_detached"]
    Spawn --> Mac["macOS Implementation"]
    Spawn --> Win["Windows Implementation"]
    Spawn --> Unsupported["Unsupported Platform Error"]
    Mac --> Child["Detached Child Process"]
    Win --> Child
```

The module is part of the `openframe-client-core` area of the module tree. Its implementation is supplied by the OpenFrame OSS Library, pinned by this repository through the `openframe_agent_lib` Cargo dependency. The tenant repository packages and deploys the resulting OpenFrame client service, while this module supplies the cross-platform process boundary used by that service.

## Public API

### `spawn_detached`

```rust
pub fn spawn_detached(install_path: &Path, subcommand: &str) -> anyhow::Result<std::process::Child>
```

| Input | Meaning |
| --- | --- |
| `install_path` | Path to the executable that should be launched. |
| `subcommand` | One argument passed to the executable. |

| Result | Meaning |
| --- | --- |
| `Ok(Child)` | The operating-system process was spawned successfully. |
| `Err` | The process could not be spawned, or detached client subcommands are unsupported on the target platform. |

The function constructs the command as `<install_path> <subcommand>`. The subcommand is passed as one argument rather than being interpreted as a shell command. This avoids shell parsing and keeps the launch contract narrow: the caller supplies an executable path and a single subcommand value.

## Compile-Time Dispatch

`spawn_detached` uses conditional compilation rather than runtime operating-system detection. Only the implementation for the target platform is compiled into the client binary.

```mermaid
flowchart TD
    Start["spawn_detached called"] --> Target{"Target operating system?"}
    Target -->|"macOS"| Mac["spawn_detached_macos"]
    Target -->|"Windows"| Win["spawn_detached_windows"]
    Target -->|"Other"| Fail["Return unsupported-platform error"]
    Mac --> Result["Return Child or spawn error"]
    Win --> Result
```

This design keeps platform-specific process APIs out of unsupported builds and makes the unsupported behavior explicit. It also means adding another supported platform requires a new implementation and an update to the compile-time dispatch condition.

## macOS Behavior

The macOS implementation creates the executable with `std::process::Command`, passes the subcommand, and redirects standard input, output, and error to null handles. Before spawning, it registers a `pre_exec` hook that calls `libc::setsid()`.

`setsid` creates a new session for the child process. The purpose is to prevent launchd from treating the child as part of the service session when it stops the `com.openframe.client` service. The implementation does not create a launchd job or plist for the detached child.

```mermaid
sequenceDiagram
    participant Service as Client Service
    participant Spawn as Detached Process Module
    participant Launchd as launchd
    participant Child as Detached Child
    Service->>Spawn: Request executable and subcommand
    Spawn->>Child: Create process with null standard streams
    Spawn->>Child: Run setsid before exec
    Child-->>Spawn: Return Child handle
    Launchd->>Service: Stop client service
    Note over Child: New session allows the child to outlive the service stop
```

If `setsid` fails, the pre-execution hook returns the operating-system error and the child is not considered successfully detached. If process creation fails, the error is enriched with the subcommand that could not be started.

## Windows Behavior

The Windows implementation creates the executable with `std::process::Command` and passes two Windows creation flags:

- `CREATE_NO_WINDOW` prevents creation of a console window for the detached process.
- `DETACHED_PROCESS` starts the child independently of the parent's console and service process group.

The child inherits the service account context, documented in the source as `LocalSystem`. Consequently, the child has the same service-level identity and permissions as the process that launches it. Detachment changes process lifetime and console association, not authorization.

```mermaid
flowchart TD
    Service["Windows Client Service"] --> Spawn["spawn_detached_windows"]
    Spawn --> Flags["CREATE_NO_WINDOW plus DETACHED_PROCESS"]
    Flags --> Child["Detached Child under service identity"]
    Scm["Service Control Manager"] --> Service
    Scm -.->|"Stops service"| Child
```

If Windows process creation fails, the implementation returns an error enriched with the subcommand that could not be started.

## Process Flow

The common operation is intentionally small and has no internal retry loop, persistence, polling, or output capture.

```mermaid
flowchart TD
    Request["Caller supplies install path and subcommand"] --> Dispatch["Compile-time platform dispatch"]
    Dispatch --> Validate["Build executable invocation"]
    Validate --> Supported{"Supported platform?"}
    Supported -->|"No"| Unsupported["Return unsupported-platform error"]
    Supported -->|"macOS"| Session["Create new process session"]
    Supported -->|"Windows"| Detached["Apply detached creation flags"]
    Session --> Spawn["Spawn child"]
    Detached --> Spawn
    Spawn --> Success["Return Child handle"]
    Spawn --> Failure["Return contextual spawn error"]
```

The module does not validate that `install_path` exists before invoking the operating system. A missing path, invalid executable, insufficient permission, or other creation failure is reported by the underlying spawn operation.

## Integration Boundaries

Platform Detached Process fits between higher-level client workflows and the operating system:

| Layer | Responsibility |
| --- | --- |
| Client service or update and uninstall workflow | Decides that work must survive service shutdown and chooses the executable and subcommand. |
| Platform Detached Process | Applies the supported operating system's detachment mechanism and starts the child. |
| Operating system | Creates the process, applies session or creation flags, and enforces the inherited identity and permissions. |
| Detached child | Executes the requested subcommand independently of the originating service's stop event. |

The module is complementary to the client service and updater components in the module tree. It does not replace service management, updater launch policy, or cleanup coordination. Those components remain responsible for ensuring that the detached command is safe to run, idempotent where necessary, and able to complete without the parent service.

## Error Handling

There are three principal failure classes:

1. **Unsupported target**: Builds for targets other than macOS and Windows return an `anyhow` error stating that detached client subcommands are not supported.
2. **Pre-execution failure on macOS**: A failure from `setsid` prevents the child from being created successfully.
3. **Process creation failure**: The operating system rejects the executable launch. Both supported implementations add context identifying the subcommand.

The function does not convert failures into a success result, silently fall back to an attached process, or retry. Callers must decide whether to report, retry, or apply an alternative workflow.

## Lifecycle Semantics

A successful return means that the operating system accepted the child process creation request and that the caller received a `Child` handle. It does not mean that the subcommand completed successfully.

Callers should account for the following semantics:

- The parent service may stop immediately after receiving the handle.
- Standard input, output, and error are disconnected from the caller on macOS. The Windows implementation does not configure standard streams in this function, so callers should not depend on interactive console behavior for a service-launched child.
- The child inherits the executable invocation's environment unless the caller or operating-system process creation behavior changes it elsewhere.
- Detachment does not guarantee completion if the operating system terminates the process for unrelated reasons, such as shutdown, resource pressure, or policy enforcement.
- The returned handle can be used by the caller for platform-appropriate status or wait handling, but this module does not wait on it.

## Security And Operational Considerations

Because the function launches a path supplied by its caller, callers should establish the trust boundary before invoking it:

- Resolve the executable path from a trusted installation or update location.
- Avoid treating the subcommand as arbitrary shell text. The API passes it as a single argument, so callers should preserve that property and avoid embedding shell syntax in a subcommand.
- Ensure the executable and its containing directory have the intended ownership and permissions.
- Remember that Windows children inherit the service identity, which can be highly privileged.
- Ensure detached operations have their own logging and failure reporting because macOS standard streams are redirected to null.
- Coordinate detached operations with update, uninstall, and service-restart state so that a child does not operate on files being replaced or removed by another workflow.

## Platform Support Matrix

| Target | Supported | Detachment mechanism | Standard stream behavior | Service-manager relationship |
| --- | --- | --- | --- | --- |
| macOS | Yes | `setsid` in a `pre_exec` hook | Standard input, output, and error are null | Child is placed in a new session so it can outlive launchd stopping the client service |
| Windows | Yes | `CREATE_NO_WINDOW` and `DETACHED_PROCESS` | No interactive console is created | Child is detached from the Service Control Manager stop of the client service |
| Other targets | No | None | Not applicable | Returns an explicit unsupported-platform error |

## Testing And Diagnostics

Testing should focus on observable process-launch behavior rather than implementation details:

- Verify that a supported platform can launch a known executable with exactly one subcommand argument.
- Verify that the returned `Child` represents the launched process and that its exit status can be observed by the caller.
- On macOS, verify that the child has a separate session and that standard streams are not connected to the service's streams.
- On Windows, verify that no console window is created and that the process survives the service stop scenario used by the deployment environment.
- Verify that an invalid executable path produces a contextual error.
- Verify that unsupported targets return the documented error instead of attempting an attached launch.

When diagnosing a detached operation, inspect the caller's logs and the child process's own log destination. A successful `spawn_detached` return only confirms process creation, not successful command execution.

## Design Summary

Platform Detached Process is deliberately a narrow operating-system adapter:

- **One public entry point**: `spawn_detached`.
- **One argument boundary**: an executable path plus one subcommand argument.
- **Compile-time platform selection**: macOS and Windows implementations are isolated from unsupported targets.
- **Explicit failure**: unsupported platforms and spawn failures are returned to the caller.
- **No orchestration**: retries, completion tracking, logging destinations, and cleanup remain outside the module.

This separation lets the OpenFrame client service reuse one stable launch contract while preserving the process-lifetime rules required by each supported service manager.