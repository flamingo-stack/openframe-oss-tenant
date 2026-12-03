# Platform System Service

The Platform System Service module provides the OpenFrame client with a platform-neutral asynchronous interface for starting, stopping, checking, and removing the client service. Its implementation is supplied by the `openframe_agent_lib` artifact from OpenFrame OSS Library and is consumed by the OpenFrame client runtime in this repository.

The module hides the differences between macOS `launchctl`, Linux `systemd`, and Windows Service Control Manager (SCM) operations. Windows receives additional protection against wedged services, unresponsive SCM calls, restart loops, and incomplete stop or reinstall operations.

**Source:** [OpenFrame OSS Library `system_service.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/platform/system_service.rs)

## Module Role

Platform System Service is an operating-system integration layer beneath the OpenFrame client service and installation workflows. It does not define the service registration model itself. Instead, it performs lifecycle operations against a service that has already been registered by the surrounding client service and service-adapter components.

The module has four primary responsibilities:

- Start a service and confirm that it becomes usable.
- Stop a service without allowing platform restart policies to undo the stop.
- Determine whether a service exists, is stopped, or is running.
- Remove a service when an uninstall or reinstall workflow explicitly permits deletion.

The implementation is compiled conditionally by target operating system. macOS and Linux use asynchronous subprocesses, while Windows uses bounded, time-limited SCM calls and Windows-specific process recovery.

## Architecture Overview

```mermaid
flowchart LR
    ClientLifecycle["OpenFrame Client Lifecycle"] --> SystemService["Platform System Service"]
    SystemService --> PlatformDispatch["Target Platform Dispatch"]
    PlatformDispatch --> MacOS["macOS launchctl"]
    PlatformDispatch --> Linux["Linux systemctl"]
    PlatformDispatch --> Windows["Windows SCM"]
    Windows --> ProcessRecovery["Process Tree Recovery"]
    Windows --> FailureActions["Failure Action Suspension"]
    SystemService --> Logs["Tracing Logs and Errors"]
```

The client lifecycle layer supplies a service name and, for stop operations, a deletion policy. Platform System Service selects the implementation at compile time. All implementations report failures through `anyhow::Result`, while Windows status queries also expose optional or boolean state results for callers that need to distinguish an absent or unqueryable service.

## Public API Surface

The following public items form the module's operational API. Some functions are only available on Windows because their semantics depend on SCM.

| Item | Availability | Responsibility |
| --- | --- | --- |
| `start_service` | macOS, Linux, Windows | Start a service using the native service manager. |
| `stop_service` | macOS, Linux, Windows | Stop a service, optionally allowing deletion as a last resort on Windows. |
| `suspend_restart` | All targets | Temporarily suppresses Windows failure actions before a stop. It is a no-op elsewhere. |
| `RestartSuspension::restore` | All targets | Restores suspended Windows failure actions. |
| `restore_saved_failure_actions` | All targets | Repairs failure actions left suspended by an interrupted Windows stop. |
| `verify_service_running` | All targets | Confirms a newly installed Windows service is running; no-op on macOS and Linux. |
| `service_clear_for_install` | All targets | Determines whether it is safe to install or reinstall over the service. |
| `remove_service` | All targets | Removes the service on Windows; no-op on macOS and Linux. |
| `service_exists` | Windows | Synchronously checks whether SCM can open the service. |
| `service_not_stopped` | Windows | Synchronously reports whether SCM says the service is not stopped. |
| `service_running_state` | Windows | Performs a pooled, time-limited state query and returns `Some(true)`, `Some(false)`, or `None`. |

The module also contains private helpers for native commands, SCM access, retry classification, service status polling, executable-path extraction, and process termination.

## Service Start Flow

### macOS

`start_service` calls an internal one-shot start operation and retries once after the first failure. The one-shot implementation:

1. Builds `/Library/LaunchDaemons/{service_name}.plist`.
2. Fails immediately if the plist does not exist.
3. Runs `sudo launchctl load {plist_path}` asynchronously.
4. Converts a non-successful command status into an error containing the command's standard error.
5. Logs successful loading of the service.

The retry delay is taken from `SERVICE_START_RETRY_DELAYS_SECS`, which is shared with the service-stop configuration.

### Linux

Linux follows the same outer retry pattern. The one-shot operation runs `sudo systemctl start {service_name}` asynchronously, reports execution and command failures, and logs a successful start.

The module intentionally delegates unit state management to `systemd`; it does not independently poll for a running state on Linux.

### Windows

Windows starts the service through SCM on a blocking worker path managed by `TimedPermitPool`. Each attempt:

1. Connects to the local SCM.
2. Opens the named service with start and status-query access.
3. Calls the SCM start operation.
4. Treats `ERROR_SERVICE_ALREADY_RUNNING` as success.
5. Polls until the service reports `RUNNING`.
6. Retries transient failures using the configured backoff schedule.

Failures are classified into three categories:

- **Transient:** the call can be retried after a configured delay.
- **Permanent:** known error codes indicate that retrying cannot help, such as a missing executable path, disabled service, missing service, or service marked for deletion.
- **SCM unresponsive:** a timed-out call may still occupy a worker, so another SCM call is not issued merely to increase the pressure on SCM.

```mermaid
flowchart TD
    Start["Start Requested"] --> Dispatch["Select Native Service Manager"]
    Dispatch --> UnixAttempt["macOS or Linux Start Attempt"]
    Dispatch --> WindowsAttempt["Windows SCM Start Attempt"]
    UnixAttempt --> UnixSuccess{{"Command Succeeded?"}}
    UnixSuccess -->|"Yes"| Done["Return Success"]
    UnixSuccess -->|"No"| UnixRetry{{"Retry Available?"}}
    UnixRetry -->|"Yes"| UnixDelay["Wait Configured Delay"]
    UnixDelay --> UnixAttempt
    UnixRetry -->|"No"| Error["Return Error"]
    WindowsAttempt --> Running["Poll for RUNNING"]
    Running --> RunningState{{"RUNNING Confirmed?"}}
    RunningState -->|"Yes"| Done
    RunningState -->|"No"| Classify["Classify Failure"]
    Classify --> Permanent{{"Permanent or SCM Unresponsive?"}}
    Permanent -->|"Yes"| Error
    Permanent -->|"No"| WindowsRetry{{"Retry Available?"}}
    WindowsRetry -->|"Yes"| WindowsDelay["Wait Backoff"]
    WindowsDelay --> WindowsAttempt
    WindowsRetry -->|"No"| Error
```

## Service Stop Flow

`stop_service` accepts `allow_delete`, a safety-critical policy flag. The flag is ignored on macOS and Linux, but controls whether a wedged Windows service may be deleted after normal and force-stop attempts fail.

The intended policy is:

- Pass `true` only from install, reinstall, or uninstall workflows that will recreate or no longer need the service.
- Pass `false` from update and restore workflows, because deleting the service without re-registering it would leave the client unusable.

### macOS Stop

The macOS implementation runs `sudo launchctl unload` for the service plist. Missing plists, already-unloaded services, and missing-file responses are treated as non-fatal. Other command failures are returned as errors.

### Linux Stop

The Linux implementation runs `sudo systemctl stop`. Successful stops are logged. Responses indicating that the unit is not loaded or not found are treated as an already-stopped condition. Other failures are returned.

### Windows Stop

Windows first calls SCM's stop operation and polls for `STOPPED` or a missing service. If SCM cannot accept the request, the call times out, status polling is exhausted, or the service remains transitional, the module escalates to force-stop recovery.

Force-stop recovery:

1. Queries the service status with a timeout.
2. Returns successfully if the service is stopped or missing.
3. If SCM reports a process ID, terminates that process tree.
4. If SCM hides the process ID during a transitional state, reads the configured executable path and terminates processes whose full executable path matches it.
5. Repeats for `SERVICE_FORCE_KILL_MAX_ATTEMPTS`.
6. Returns an error when deletion is not allowed.
7. Deletes the wedged service only when `allow_delete` is true, then waits for SCM to report that it has disappeared.

Full executable-path matching prevents an unrelated process with the same executable name from being terminated. The current process is also excluded from the matching set.

## Restart Suspension and Recovery

Windows failure actions can automatically restart a service when its process exits. That behavior conflicts with a deliberate stop because SCM may restart the client before an installer or updater has finished replacing it.

`suspend_restart` temporarily removes the service's failure actions and returns a `RestartSuspension` guard. The original actions are serialized as JSON values under the Windows registry location represented by `SOFTWARE\\OpenFrameSavedFailureActions`, keyed by service name. The guard's `restore` method reinstates the actions and removes the saved copy after a successful restoration.

The design also handles interrupted stops:

- If a previous stop cleared actions but died before restoring them, a later suspension can recover the saved original actions.
- If the guard is dropped while restoration is still needed, a dedicated thread attempts restoration because SCM calls can block independently of the async runtime.
- `restore_saved_failure_actions` scans all saved service entries and repairs them during a later client start.
- Unknown serialized service action types are not silently reconstructed; restoration is skipped and a warning is logged.
- If the service was removed during the stop, missing-service and marked-for-deletion errors are treated as a successful cleanup condition.

```mermaid
sequenceDiagram
    participant Workflow as Client Workflow
    participant Module as Platform System Service
    participant SCM as Windows SCM
    participant Registry as Saved Actions Registry

    Workflow->>Module: suspend_restart(service)
    Module->>SCM: Read failure actions
    Module->>Registry: Save original actions
    Module->>SCM: Clear restart actions
    Workflow->>Module: stop_service(service, policy)
    Module->>SCM: Stop and poll
    alt Stop completes
        Workflow->>Module: suspension.restore()
        Module->>SCM: Restore failure actions
        Module->>Registry: Delete saved copy
    else Stop or process is wedged
        Module->>SCM: Force-stop or conditionally delete
        Module->>Registry: Retain pending copy if restore fails
    end
```

## State Queries and Installation Safety

The module exposes several different state checks because callers need different guarantees.

### Running State

`service_running_state` performs a pooled and timeboxed Windows query. It returns:

- `Some(true)` when the service state is anything other than `Stopped`.
- `Some(false)` when SCM reports `Stopped`.
- `None` when SCM cannot be queried or the service is absent.

This is intentionally different from `verify_service_running`, which attempts to start a service when it cannot confirm that it is already running.

### Clear-for-Install State

`service_clear_for_install` returns true when the service is absent or stopped. On Windows, an SCM query failure returns false because overwriting a service whose state is unknown could leave a live or wedged process behind. On macOS and Linux it returns true because the platform-specific stop and install paths do not use the Windows `StopPending` recovery model.

### Existence and Non-Stopped Checks

`service_exists` and `service_not_stopped` are synchronous Windows helpers intended for callers outside the restart-sensitive async path. They use direct SCM calls and are not timeboxed. `service_exists` reports whether the service can be queried, while `service_not_stopped` returns false for a missing or unqueryable service.

## Timeout and Concurrency Model

Windows SCM operations are blocking calls. The module prevents them from blocking async tasks indefinitely by combining:

- A shared `TimedPermitPool` that limits in-flight SCM calls.
- A per-operation timeout.
- Worker execution outside the async runtime.
- Explicit handling for permits whose underlying SCM call timed out but may still be running.
- Consecutive-query failure thresholds during start, stop, and delete confirmation.

This distinction is important: a busy pool means no new SCM call was issued and a retry may be safe, while an unresponsive SCM call may still be parked in a worker. The retry classifier preserves that distinction.

The timing and retry values are supplied by the client configuration module, including start delays, SCM query timeouts, stop-call timeouts, process polling intervals, force-kill limits, and maximum consecutive query failures.

## Error Handling and Observability

The module uses `anyhow` for contextual errors and `tracing` for operational logs.

Important log events include:

- Native service-manager commands and their target service.
- Start attempts, retry delays, permanent failures, and SCM unresponsiveness.
- Confirmation of `RUNNING` and `STOPPED` states.
- Force-kill attempts, process IDs, executable-path matches, and outcomes.
- Failure-action suspension, restoration, and deferred recovery.
- Service deletion and confirmation that SCM no longer exposes the service.

Windows SCM error details are expanded to include the underlying `io::Error` text and operating-system error code where available. This makes failures such as missing services, disabled services, or marked-for-deletion services actionable in logs.

## Platform Behavior Matrix

| Capability | macOS | Linux | Windows |
| --- | --- | --- | --- |
| Start mechanism | `sudo launchctl load` | `sudo systemctl start` | SCM start call |
| Start retry | One retry after configured delay | One retry after configured delay | Configured backoff schedule |
| Stop mechanism | `sudo launchctl unload` | `sudo systemctl stop` | SCM stop, poll, and force-stop |
| Stop confirmation | Native command result | Native command result | Status polling until `STOPPED` or missing |
| Force-kill fallback | No | No | Process tree or exact executable-path termination |
| Conditional deletion | No | No | Yes, only when `allow_delete` is true |
| Failure-action suspension | No-op | No-op | Registry-backed suspend and restore |
| Post-install running verification | No-op | No-op | Query, then start and confirm |
| Install safety check | Always clear | Always clear | Requires stopped or missing service |

## Integration With the OpenFrame Client

The module is part of the `openframe-client-core` platform layer supplied by OpenFrame OSS Library. The tenant repository consumes that library as the Cargo artifact `openframe_agent_lib` at version `v0.0.5`.

At runtime, the module supports adjacent client workflows such as:

- Service installation and reinstallation, where a stale service must be stopped or removed before registration.
- Client updates, where restart policies must not relaunch the old binary during replacement.
- Uninstallation, where a service may need to be stopped and removed.
- Recovery after a failed stop, where saved Windows failure actions must be restored.
- Post-install validation, where Windows services must reach `RUNNING` before the workflow reports success.

These workflows are consumers of the service-management behavior; the module itself remains focused on operating-system service control and does not perform registration, binary replacement, configuration persistence, or update orchestration.

## Security and Safety Considerations

- Native Unix commands are invoked with argument arrays rather than shell interpolation, so the service name is passed as an argument to `launchctl` or `systemctl`.
- Windows process recovery matches the complete executable path instead of only the process name.
- The caller must explicitly authorize destructive service deletion through `allow_delete`.
- A failed status query during an installation safety check is treated conservatively as unsafe to overwrite.
- Saved failure actions are scoped by service name in a dedicated registry area and are removed after successful restoration.
- SCM calls are bounded and concurrency-limited to reduce the impact of a hung service manager.

The module assumes that the surrounding workflow has the privileges required by `sudo`, SCM, and process termination operations. Permission failures are surfaced as command or SCM errors rather than being silently treated as success.

## Operational Failure Modes

| Failure mode | Module response |
| --- | --- |
| Service plist is absent on macOS | Start fails with a missing-plist error; stop treats the service as absent. |
| Systemd unit is absent on Linux | Stop treats `not loaded` or `not found` as already stopped; start returns the command failure. |
| Windows service is already running | Start treats `ERROR_SERVICE_ALREADY_RUNNING` as success, then confirms `RUNNING`. |
| Windows service executable is missing | Start classifies known missing-image errors as permanent and does not retry. |
| SCM call blocks | The timed pool reports an unresponsive SCM condition and avoids unsafe repeated calls. |
| Service remains `StopPending` | Windows attempts process recovery and deletes only when the caller permits recreation. |
| Failure-action restoration is interrupted | Saved registry data remains available for `restore_saved_failure_actions`. |
| Service disappears during stop or restore | Missing-service conditions are treated as a completed lifecycle state. |
| Status cannot be confirmed after a start | Windows retries transient confirmation failures, then returns a contextual error. |

## Testing Focus

The source file includes a dedicated test module at `system_service_tests.rs`. The most important behavior to test or preserve includes:

- Retry scheduling and attempt limits.
- Classification of permanent Windows start error codes.
- Differentiation between a busy permit pool and an unresponsive SCM call.
- Parsing quoted and unquoted Windows service image paths with trailing arguments.
- Recognition of stopped and missing service states.
- Serialization and reconstruction of saved failure actions.
- Idempotent handling of already-stopped, already-running, missing, and marked-for-deletion services.
- Enforcement of the `allow_delete` safety boundary.
- Exact executable-path matching during force-stop recovery.

Because most platform-specific logic is conditionally compiled, validation should cover macOS, Linux, and Windows builds where possible, with Windows integration tests exercising SCM behavior and Unix tests exercising command construction and error handling.

## Summary

Platform System Service is the OpenFrame client's defensive service-control boundary. It provides simple lifecycle operations to higher-level workflows while preserving platform-specific semantics. macOS and Linux use native service-manager commands with limited retries. Windows adds bounded SCM execution, state polling, restart-action suspension, process-tree recovery, conservative install checks, and conditional deletion for wedged services. Together, these behaviors let installation, update, recovery, and uninstall workflows manage the client service without hanging the async runtime or accidentally destroying a service that a workflow cannot recreate.
