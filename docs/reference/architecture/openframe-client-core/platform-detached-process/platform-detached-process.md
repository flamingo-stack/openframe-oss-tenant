# Platform Detached Process

## Overview

The Platform Detached Process module provides one narrowly scoped process-launching capability for the OpenFrame client: `spawn_detached`. It starts the installed client executable with a subcommand in a way that allows the child process to continue after the client service manager stops the parent `com.openframe.client` service.

The implementation is part of the `openframe_agent_lib` artifact in the OpenFrame OSS Library and is consumed by this repository's OpenFrame client. The source of truth for the implementation is [`detached_process.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/platform/detached_process.rs).

The module is intentionally platform-specific:

- macOS creates a new process session with `setsid`.
- Windows creates a detached process without a console window.
- Other platforms return an explicit unsupported-platform error.

## Purpose and Scope

A service cannot safely replace, uninstall, or otherwise stop itself while the operation is still running inside that service process. Platform Detached Process separates such a follow-up operation into a child process whose lifetime is not tied to the service manager's stop signal for the parent service.

The module is responsible for:

1. Accepting the installed executable path and one subcommand.
2. Applying the correct operating-system process-creation strategy.
3. Detaching standard input, output, and error streams where required.
4. Returning the spawned [`Child`](https://doc.rust-lang.org/std/process/struct.Child.html) handle to the caller.
5. Reporting spawn failures with contextual error messages.

The module does not interpret subcommands, validate their business meaning, manage the child's completion, or implement the operation performed by the child. Those responsibilities remain with the executable and the service that invokes this helper.

## Position in the Client Architecture

Platform Detached Process is a low-level platform adapter in the OpenFrame client. It sits below higher-level lifecycle features such as update, uninstall, and service-management flows. The supplied module tree identifies related platform concerns, including binary replacement, updater launching, uninstall handling, and system-service management, but the provided source does not expose the callers of `spawn_detached`. Therefore, this document describes those areas as integration points rather than asserting a specific call graph.

```mermaid
flowchart LR
    Lifecycle["Client lifecycle operation"] --> Launcher["spawn_detached"]
    Launcher --> Selector["Compile-time platform selection"]
    Selector --> MacOS["macOS session detachment"]
    Selector --> Windows["Windows detached process"]
    Selector --> Unsupported["Unsupported-platform error"]
    MacOS --> Child["Detached client child"]
    Windows --> Child
```

## Public API

### `spawn_detached`

```rust
pub fn spawn_detached(install_path: &Path, subcommand: &str) -> Result<Child>
```

| Parameter | Description |
| --- | --- |
| `install_path` | Path to the installed OpenFrame client executable that should be launched. |
| `subcommand` | One argument passed to the executable. The helper does not parse or validate it. |
| Return value | An `anyhow::Result` containing the standard-library `Child` process handle, or an error. |

The function always launches the executable with exactly one argument: the supplied `subcommand`. It does not invoke a shell, construct a command string, or expand shell syntax. Consequently, the executable path and subcommand are passed as structured process arguments rather than being interpreted by a command shell.

## Platform Behavior

### macOS

On macOS, the implementation constructs a process with the following behavior:

- The installed executable is launched directly.
- The subcommand is passed as the first argument.
- Standard input, standard output, and standard error are connected to `Stdio::null()`.
- A `pre_exec` hook calls `libc::setsid()` in the child immediately before `exec`.
- The child becomes the leader of a new session, separating it from the service session.

The `setsid` call is made through the Unix `CommandExt::pre_exec` hook. The source marks this section `unsafe` because `pre_exec` runs after `fork` and before `exec`. The implementation documents that `setsid` is async-signal-safe and checks its return value. If `setsid` fails, the child launch fails with the operating-system error.

This arrangement is designed so that launchd stopping the parent service does not signal the detached child as part of the service's session.

### Windows

On Windows, the implementation launches the executable with two creation flags:

- `CREATE_NO_WINDOW`, preventing a console window from being created.
- `DETACHED_PROCESS`, detaching the child from the parent's console and service process context.

The child inherits the `LocalSystem` identity of the service. The implementation does not create a new Windows service, scheduled task, or user-session process. The child is launched directly with the executable path and subcommand.

This arrangement is designed so that the child can continue after the Windows Service Control Manager stops the parent service.

### Other Platforms

For targets other than macOS and Windows, the function does not attempt a fallback implementation. It discards the arguments and returns the error:

```text
detached client subcommands are not supported on this platform
```

This compile-time rejection makes unsupported behavior explicit instead of silently starting a normally attached child process.

## Process Lifecycle

The parent receives a `Child` handle after the operating-system spawn call succeeds. The helper itself does not wait for the child, read its output, or convert its exit status into a domain result.

```mermaid
sequenceDiagram
    participant Parent as Client service
    participant Helper as Platform Detached Process
    participant OS as Operating system
    participant Child as Detached client child
    Parent->>Helper: spawn_detached(install_path, subcommand)
    Helper->>OS: Create executable with subcommand
    OS-->>Helper: Child handle or spawn error
    Helper-->>Parent: Result<Child>
    Parent->>Parent: Continue shutdown or lifecycle transition
    Child->>Child: Execute subcommand independently
```

The important lifecycle boundary is between the successful return from `spawn_detached` and the parent service's subsequent stop. Detachment protects the child from the specific parent-service stop behavior implemented by launchd or the Windows Service Control Manager; it does not guarantee that the child will survive every external termination mechanism, host shutdown, resource limit, or operating-system policy.

## Error Handling

There are two broad failure categories:

1. **Unsupported target**: compilation selects the fallback branch and returns an `anyhow` error immediately.
2. **Spawn or detachment failure**: the platform-specific process creation path returns an error enriched with context.

The macOS and Windows branches add the message pattern:

```text
Failed to spawn detached `<subcommand>` process
```

The contextual error preserves the underlying operating-system failure, so callers can inspect or log both the high-level operation and the lower-level cause. A successful process creation does not mean that the subcommand succeeded; it only means that the operating system accepted the child process request.

## Data Flow and Resource Ownership

```mermaid
flowchart TD
    Input["Executable path and subcommand"] --> Command["Build structured process command"]
    Command --> Platform{{"Supported platform?"}}
    Platform -->|"macOS"| Session["Create new session with setsid"]
    Platform -->|"Windows"| Flags["Apply detached creation flags"]
    Platform -->|"Other"| Error["Return unsupported error"]
    Session --> Spawn["Spawn child"]
    Flags --> Spawn
    Spawn --> Result["Return Child handle"]
```

Ownership and I/O behavior are deliberately simple:

- The caller owns the returned `Child` handle and decides whether to wait, poll, or drop it.
- On macOS, all three standard streams are explicitly null. This prevents the detached child from retaining service-owned stream endpoints.
- On Windows, the creation flags provide detachment and suppress a console window. The source does not configure explicit `Stdio` values in that branch.
- The helper does not retain global state, persist process identifiers, or create a registry of detached children.

## Integration Considerations

### Self-Update and Replacement

A client update may need to replace or relaunch the executable that is currently serving the request. Platform Detached Process is suitable for the handoff portion of that workflow because the follow-up command can run after the parent service begins stopping. Binary replacement, update staging, cleanup, and version-state management are outside this module.

### Uninstall and Cleanup

An uninstall operation may need to remove files associated with the currently running client. A detached subcommand can perform cleanup after the service has stopped, but the helper does not decide which files to remove or when cleanup is complete. Callers should establish their own ordering and failure-reporting policy.

### Service Management

The helper is complementary to service-management code. It does not stop or start a service itself. Its platform behavior is specifically intended to prevent the child from being terminated merely because the parent service is being stopped.

### Caller Responsibilities

A caller using this API should:

- Resolve and validate the intended installed executable path before spawning.
- Pass a known subcommand rather than user-controlled shell syntax.
- Handle an immediate spawn error distinctly from a later child exit failure.
- Decide how to observe or record the returned child process.
- Ensure the child command can operate with the available identity, permissions, environment, and working directory.
- Avoid assuming that detachment provides persistence across host shutdown or forced termination.

## Security and Reliability Notes

The implementation launches the executable directly rather than through a shell. This avoids shell parsing and reduces command-injection exposure from shell metacharacters. It does not, however, make an untrusted executable path safe: callers must control or validate `install_path`.

The Windows implementation inherits the service's `LocalSystem` identity. Any caller that starts a subcommand through this path must treat the operation as highly privileged and ensure that the subcommand validates its own inputs and protects any files it modifies.

The macOS implementation uses an unsafe `pre_exec` block with a small, narrowly defined operation. It performs only the `setsid` call and returns the OS error if that call fails. Changes to this block should preserve the restrictions that apply between `fork` and `exec`.

Because standard output and error are not used as the result channel for the detached macOS child, operational diagnostics should be provided through the child command's own logging or durable status mechanism. The `Child` handle alone reports process state, not the semantic outcome of the requested subcommand.

## Testing and Diagnostics Strategy

Tests and diagnostics around this module should cover the platform contract without depending on a particular higher-level lifecycle feature:

- Verify that supported targets receive the executable path and subcommand as separate process arguments.
- Verify that a missing executable produces a contextual spawn error.
- Verify that macOS detachment creates a separate session when running on macOS.
- Verify that Windows creation flags suppress a console and request a detached process when running on Windows.
- Verify that unsupported targets return the documented error instead of spawning an attached process.
- Verify that callers distinguish process creation success from the child's eventual exit status.

Platform-specific assertions should remain conditional so that a test suite does not claim macOS or Windows process semantics on another operating system.

## Operational Summary

Platform Detached Process is a small boundary with a significant lifecycle responsibility. It turns a client executable and a subcommand into a child process that can outlive the parent service's normal stop sequence on macOS and Windows. Its contract is intentionally limited: choose the platform strategy, create the child, return the handle, and surface launch failures. Update, uninstall, service control, command semantics, and result persistence belong to the higher-level client components that invoke it.
