# Platform System Service

The Platform System Service module provides the OpenFrame client with a platform-aware abstraction for controlling its operating-system service. It coordinates service start, stop, verification, removal, restart suppression, and recovery from interrupted service operations.

The implementation is supplied by the `openframe_agent_lib` artifact in OpenFrame OSS Library and is run by the OpenFrame client in this repository. The source of truth for this module is [`system_service.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/platform/system_service.rs).

## Purpose And Scope

Platform System Service isolates operating-system service-manager behavior from higher-level installation, update, restart, and uninstall workflows. Its public operations are intentionally small:

- Start a service and confirm that it becomes usable.
- Stop a service without leaving a running or transitional process behind.
- Determine whether a service exists, is stopped, or is running.
- Decide whether an installation target is clear for replacement.
- Remove a service when an uninstall or reinstall requires recreation.
- Temporarily suppress Windows failure actions while a service is being stopped.
- Restore failure actions after normal completion or after an interrupted stop.

The module is asynchronous for operations that may invoke an operating-system service manager. On Windows, potentially blocking Service Control Manager calls are moved off the async runtime and bounded by a shared permit pool and timeouts. On macOS and Linux, service control delegates to `launchctl` and `systemctl` through `sudo`.

## Architectural Position

Platform System Service sits below client lifecycle services and platform-specific installation adapters. The surrounding client code supplies a service name and decides why an operation is being performed. This module decides how that operation is translated for the host operating system.

```mermaid
flowchart TD
    Lifecycle["Client Lifecycle Workflow"] --> ServiceCore["Platform System Service"]
    ServiceCore --> Windows["Windows Service Control Manager"]
    ServiceCore --> MacOS["macOS launchctl"]
    ServiceCore --> Linux["Linux systemctl"]
    ServiceCore --> ProcessKill["Windows Process Termination"]
    ServiceCore --> Persistence["Saved Windows Failure Actions"]
    Config["Service Stop Configuration"] --> ServiceCore
```

The module is part of the `openframe-client-core` area of the OpenFrame OSS Library. In this repository, that library is consumed at version `7.0.11` through the `openframe_agent_lib` client artifact. The module does not expose an HTTP endpoint or a database contract. Its externally visible effects are operating-system service-manager calls, process termination when necessary, registry persistence on Windows, and structured logs.

## Public API

### Service Lifecycle Operations

| Operation | Behavior | Platform Notes |
| --- | --- | --- |
| `start_service` | Starts a named service and reports failure if it cannot be confirmed running. | Uses `launchctl load` on macOS, `systemctl start` on Linux, and the Service Control Manager on Windows. |
| `stop_service` | Requests a stop and escalates if the service does not stop. | Windows supports force termination and optional deletion. macOS and Linux treat missing services as already stopped. |
| `verify_service_running` | Confirms that a newly installed service is running, starting it when needed. | Active only on Windows. It is a no-op on macOS and Linux. |
| `service_clear_for_install` | Reports whether it is safe to install or reinstall over the service name. | Windows requires the service to be absent or stopped. Non-Windows platforms return `true`. |
| `remove_service` | Removes the named service. | Implemented for Windows. It is a no-op elsewhere. |

### State And Recovery Operations

| Operation | Behavior |
| --- | --- |
| `service_exists` | Synchronously checks whether Windows can open the named service. |
| `service_not_stopped` | Synchronously reports whether a Windows service is in a state other than `Stopped`. |
| `service_running_state` | Performs a pooled, time-bounded Windows status query and returns `Some(true)`, `Some(false)`, or `None` when the state cannot be queried. |
| `suspend_restart` | Temporarily clears Windows failure actions that could automatically restart a process during a stop. |
| `RestartSuspension::restore` | Restores the failure actions captured by `suspend_restart`. |
| `restore_saved_failure_actions` | Repairs failure actions left in the saved registry store after a client interruption. |

The synchronous Windows checks are intended for paths that are already outside a restart-sensitive async workflow. Lifecycle operations that can encounter a wedged Service Control Manager use the timed asynchronous variants internally.

## Platform Behavior

### Windows

Windows is the most defensive implementation because Service Control Manager calls can block, services can remain in `StopPending`, and configured failure actions can restart a process while it is being replaced.

The module uses a shared `TimedPermitPool` to limit concurrent SCM calls. Each call runs off the async runtime and has a timeout. This prevents an unresponsive SCM from indefinitely occupying async tasks and limits the number of parked worker threads.

Starting a Windows service follows this sequence:

1. Connect to SCM and open the service with start and status-query access.
2. Issue the start request. An already-running result is treated as success.
3. Poll status until SCM reports `Running`.
4. Retry transient failures using the configured backoff schedule.
5. Fail immediately for permanent errors such as a missing executable, a disabled service, a missing service, or a service marked for deletion.
6. Stop retrying when SCM itself is unresponsive, because issuing more calls could consume additional pool capacity.

Stopping first sends a normal stop request and polls until the service is `Stopped` or missing. If the request fails, the service remains transitional, or status polling detects an unresponsive SCM, the module escalates to force-stop behavior.

Force-stop behavior attempts to terminate the service process tree. When SCM reports a process identifier, that identifier is used directly. During `StopPending`, SCM may hide the process identifier, so the module instead reads the configured executable path and terminates processes whose full executable path matches it. Matching the complete path avoids terminating an unrelated process with the same executable filename.

Deletion is deliberately guarded by the `allow_delete` parameter. Install, reinstall, and uninstall workflows may allow deletion because they will recreate the service. Update and restore workflows must not allow deletion because deleting the service without re-registration would permanently break the client installation.

### macOS

Starting a macOS service constructs `/Library/LaunchDaemons/<service-name>.plist`, verifies that the plist exists, and invokes `sudo launchctl load`. A failed first attempt is retried after the first configured delay.

Stopping invokes `sudo launchctl unload`. A missing plist, an unloaded service, or a “Could not find specified service” response is treated as an already-stopped condition. Other command failures are returned to the caller.

The restart-suspension API has no operational effect on macOS because the Windows failure-action problem does not apply to launchd in this implementation.

### Linux

Starting invokes `sudo systemctl start <service-name>` and retries once according to the configured delay schedule when the first attempt fails.

Stopping invokes `sudo systemctl stop <service-name>`. “Not loaded” and “not found” responses are treated as an already-stopped condition. Other failures are returned.

As with macOS, verification, removal, and Windows restart-action persistence are not performed by this module on Linux.

## Start And Verification Flow

```mermaid
flowchart TD
    Request["Start Service"] --> Platform["Select Host Platform"]
    Platform --> UnixStart["Run launchctl or systemctl"]
    Platform --> WindowsStart["Run Timed SCM Start"]
    UnixStart --> UnixResult{{"Command Succeeded?"}}
    UnixResult -->|"yes"| Started["Started"]
    UnixResult -->|"no"| Retry["Wait Configured Delay"]
    Retry --> UnixStart
    WindowsStart --> WindowsResult{{"SCM Result"}}
    WindowsResult -->|"permanent error"| Failed["Fail Without Retry"]
    WindowsResult -->|"transient error"| RetryWindows["Back Off"]
    RetryWindows --> WindowsStart
    WindowsResult -->|"start accepted"| Poll["Poll Service Status"]
    Poll --> Running{{"RUNNING?"}}
    Running -->|"yes"| Started
    Running -->|"no"| RetryWindows
```

`verify_service_running` adds an installation safety check on Windows. It first performs a timed status query. If the service is already `Running`, it returns immediately. Otherwise, it invokes the Windows start path and adds context indicating that the service failed to reach `RUNNING` after installation. This prevents an installer that returned successfully while leaving the service stopped from being reported as healthy.

## Stop And Recovery Flow

```mermaid
sequenceDiagram
    participant Caller as Lifecycle Caller
    participant Module as Platform System Service
    participant SCM as Windows SCM
    participant Process as Service Process
    Caller->>Module: suspend_restart(service)
    Module->>SCM: Save and clear failure actions
    Caller->>Module: stop_service(service, allow_delete)
    Module->>SCM: Request stop
    SCM-->>Module: Stop result
    Module->>SCM: Poll status
    alt Service reaches STOPPED
        SCM-->>Module: STOPPED
        Module-->>Caller: Success
    else Stop is wedged
        Module->>Process: Terminate process tree or matching executable
        Module->>SCM: Recheck status
        alt Service is clear
            Module-->>Caller: Success
        else Deletion is allowed
            Module->>SCM: Mark service for deletion
            Module->>SCM: Wait for service disappearance
            Module-->>Caller: Success or deletion error
        else Deletion is not allowed
            Module-->>Caller: Force-stop error
        end
    end
    Caller->>Module: restore()
    Module->>SCM: Restore saved failure actions
```

The caller can use `suspend_restart` around a stop operation. On Windows, the module saves the original failure-action configuration in `HKLM\SOFTWARE\OpenFrameSavedFailureActions`, clears the actions, and returns a `RestartSuspension`. Restoring reopens the service with the required access and reconstructs the original actions. The saved copy is removed only after restoration succeeds.

If the process is interrupted after the actions are cleared, the saved registry entries remain. A later call to `restore_saved_failure_actions` enumerates those entries and attempts to restore every service. This makes recovery idempotent across client restarts. If a service was removed during the stop, missing-service and marked-for-deletion errors are treated as expected and do not prevent cleanup.

## Failure Handling And Safety Rules

### Retry Classification

The Windows start path distinguishes three classes of failure:

- **Transient:** The operation may succeed after a configured delay, including a service that did not yet reach `RUNNING`.
- **Permanent:** Retrying cannot repair the condition, including missing image paths, disabled services, missing services, and services marked for deletion.
- **SCM unresponsive:** A timed-out call may still be blocked inside SCM. The module fails rather than issuing another call that could consume another permit and parked thread.

macOS and Linux use a smaller retry policy because their service-manager commands are subprocess calls. Their start paths retry after the first failed attempt, while stop paths return meaningful “already stopped” outcomes for absent units.

### Delete Guard

The `allow_delete` argument is a safety boundary rather than a convenience flag:

- Pass `true` only when a higher-level workflow will recreate the service.
- Pass `false` for update and restore paths that must preserve the registration.
- If a service cannot be force-stopped and deletion is disallowed, return an error so the caller can retry or repair instead of silently destroying the installation.

### Resource And Runtime Isolation

The module avoids holding blocking SCM calls on the async executor. Timeouts cover status, start, stop, existence, configuration, deletion, and failure-action operations. Process-tree termination is asynchronous, and the fallback path matches executable paths exactly while skipping the current client process.

### Logging

Operations use structured `tracing` logs at `info`, `warn`, and `error` levels. Logs identify the service name, platform action, retry attempt, status-polling phase, force-stop escalation, SCM errors, and restoration outcome. Windows WinAPI errors are expanded to expose the underlying operating-system error text rather than only the generic wrapper message.

## Configuration Dependencies

The module reads service-stop constants from the client configuration service, including:

- Start retry delays.
- SCM call timeouts.
- Maximum concurrent SCM calls.
- Status-poll intervals and maximum polling attempts.
- Maximum consecutive SCM query failures.
- Maximum force-kill attempts.

The exact values are intentionally kept in configuration rather than embedded in the service-management logic. This lets the client tune responsiveness and recovery behavior without changing the platform abstraction.

## Operational Scenarios

### Fresh Installation

The installer registers the service, calls `verify_service_running`, and receives a successful result only when Windows reports `RUNNING`. If installation leaves the service stopped, the module starts it and applies the normal retry and status-confirmation policy.

### Reinstallation Over A Stopped Service

The caller stops the old service, checks `service_clear_for_install`, and may remove it before creating the replacement. A missing or stopped service is considered safe. A query failure or a service in a live transitional state is unsafe, so the caller should abort rather than overwrite the registration.

### Update Without Re-Registration

The caller should suspend restart actions if needed, stop the service with deletion disallowed, replace the executable, restore failure actions, and start or verify the service. If stopping fails, the error is preserved because deleting the registration would leave the client without a service definition.

### Interrupted Windows Stop

If the client exits after clearing failure actions, the registry-backed saved copy remains. On the next startup, `restore_saved_failure_actions` repairs the service configuration before normal lifecycle work continues.

### Uninstall

Uninstall may use removal behavior that permits deletion after force-stop attempts. The module waits for SCM to report that the service has disappeared, avoiding `ERROR_SERVICE_MARKED_FOR_DELETE` during a subsequent reinstall or cleanup operation.

## Testing Considerations

The source file declares a colocated test module in `system_service_tests.rs`. Platform-specific behavior should be tested with the corresponding conditional compilation paths, especially:

- Start retries and permanent Windows error classification.
- Timed SCM calls and pool-busy versus SCM-unresponsive outcomes.
- Stop polling, force-stop escalation, and delete guarding.
- Executable-path parsing and exact-path process matching.
- Serialization and restoration of Windows failure actions.
- Missing-service behavior on all supported operating systems.
- Idempotent restoration after an interrupted stop.

Because service-manager behavior depends on host privileges and installed service definitions, integration tests should isolate real SCM, launchd, or systemd interactions from deterministic unit tests wherever possible.

## Summary

Platform System Service is the OpenFrame client's operating-system boundary for service lifecycle management. It presents a common API while preserving platform-specific behavior: command-based control on macOS and Linux, and timeout-bounded, failure-aware SCM control on Windows. Its most important safety properties are confirmation after start, escalation after a wedged stop, guarded service deletion, exact executable-path matching, and durable restoration of Windows restart actions after interruption.
