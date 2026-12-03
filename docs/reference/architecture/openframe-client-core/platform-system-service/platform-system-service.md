# Platform System Service

The Platform System Service module provides the OpenFrame client with a cross-platform abstraction for controlling its operating-system service. It coordinates service start, stop, verification, restart suspension, recovery, and removal across Windows Service Control Manager (SCM), macOS `launchctl`, and Linux `systemctl`.

The implementation is supplied by the `openframe_agent_lib` artifact from OpenFrame OSS Library and is run by this repository's `clients/openframe-client`. The dependency is pinned to version `v0.0.5` for the Rust artifact in the repository ecosystem. The authoritative implementation is [system_service.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/platform/system_service.rs).

## Purpose and Scope

Platform System Service isolates operating-system service-management details from higher-level installation, update, restart, and uninstall workflows. Its responsibilities are to:

- Start a service and confirm that it becomes operational.
- Stop a service using the platform's native service manager.
- Bound and classify potentially blocking Windows SCM calls.
- Retry transient start failures without retrying known permanent failures.
- Prevent Windows failure actions from restarting a service during a controlled stop.
- Escalate a wedged Windows service from a normal stop to process termination and, when explicitly permitted, deletion.
- Determine whether a service exists, is stopped, is running, or is safe to overwrite during installation.
- Restore failure actions left behind by an interrupted Windows stop.

The module does not register or configure a service. Service registration and lifecycle orchestration are handled by the surrounding client service layers; this module supplies the low-level control and safety checks those layers call.

## Architectural Position

Platform System Service sits below the client service and installation workflows. It consumes platform-specific service-manager APIs and shared retry and timing configuration, while coordinating with process termination utilities when a Windows service cannot be stopped normally.

```mermaid
flowchart TD
    Lifecycle["Client lifecycle workflows"] --> ServiceCore["Service control callers"]
    ServiceCore --> SystemService["Platform System Service"]
    SystemService --> Windows["Windows SCM"]
    SystemService --> MacOS["macOS launchctl"]
    SystemService --> Linux["Linux systemctl"]
    SystemService --> ProcessKill["Windows process termination"]
    SystemService --> ServiceConfig["Service stop configuration"]
    SystemService --> FailureStore["Windows saved failure actions"]
```

## Platform Implementations

The public functions are compiled for all supported platforms, but their behavior is selected at compile time with Rust `cfg` attributes.

| Platform | Start mechanism | Stop mechanism | Status and recovery model |
| --- | --- | --- | --- |
| Windows | Windows SCM API | SCM stop, status polling, process-tree termination, and optionally SCM deletion | Timeboxed SCM calls, retries, failure-action suspension, and explicit wedge handling |
| macOS | `sudo launchctl load` against `/Library/LaunchDaemons/{service}.plist` | `sudo launchctl unload` against the same plist | Missing or already-unloaded services are treated as non-fatal in stop paths |
| Linux | `sudo systemctl start` | `sudo systemctl stop` | Command exit status and selected “not found” messages determine the result |

On macOS and Linux, `verify_service_running` and `service_clear_for_install` are intentionally lightweight no-ops. The implementation avoids blindly reissuing a start command for launchd or systemd units when the platform does not expose the Windows-specific `StopPending` failure mode addressed by this module.

## Public API

### Service Lifecycle Operations

| Component | Role |
| --- | --- |
| `start_service` | Starts a service. Unix platforms retry once after the configured delay; Windows uses SCM calls, bounded retries, and running-state confirmation. |
| `stop_service` | Stops a service. The `allow_delete` flag controls whether a wedged Windows service may be deleted as a last resort. |
| `remove_service` | Removes a service where supported. Windows stops and deletes it, while non-Windows platforms return success without a removal operation. |
| `verify_service_running` | Confirms that a newly installed Windows service reaches `RUNNING`, starting it if necessary. It is a no-op on non-Windows platforms. |
| `service_clear_for_install` | Reports whether a service is absent or stopped and therefore safe to replace. Windows returns false when status cannot be queried. |

### Restart and Failure-Action Control

| Component | Role |
| --- | --- |
| `RestartSuspension` | Owns the Windows failure-action state captured before a controlled stop. |
| `suspend_restart` | Temporarily clears Windows service failure actions so SCM does not restart a process that is being stopped. |
| `RestartSuspension::restore` | Restores the captured failure actions after the stop operation. |
| `restore_saved_failure_actions` | Recovers failure actions persisted by an interrupted stop. |

### Windows Status Queries

| Component | Role |
| --- | --- |
| `service_exists` | Synchronously checks whether SCM can open the named service. Intended for callers outside restart-sensitive paths. |
| `service_not_stopped` | Synchronously reports whether the service exists and is not in the `Stopped` state. |
| `service_running_state` | Performs a pooled, timeboxed query and returns `Some(true)` for any state other than `Stopped`, `Some(false)` for `Stopped`, or `None` when the query fails. |

## Start Flow

The start path differs substantially between Unix-like systems and Windows.

```mermaid
flowchart TD
    Start["start_service"] --> Platform{{"Target platform?"}}
    Platform -->|"macOS"| LoadMac["Validate plist and run launchctl load"]
    Platform -->|"Linux"| StartLinux["Run systemctl start"]
    Platform -->|"Windows"| StartScm["Run bounded SCM start call"]
    LoadMac --> MacResult{{"Command succeeded?"}}
    StartLinux --> LinuxResult{{"Command succeeded?"}}
    MacResult -->|"Yes"| Started["Return success"]
    LinuxResult -->|"Yes"| Started
    MacResult -->|"No"| RetryUnix["Wait configured delay and retry once"]
    LinuxResult -->|"No"| RetryUnix
    RetryUnix --> LoadMac
    RetryUnix --> StartLinux
    StartScm --> Confirm["Poll for RUNNING"]
    Confirm --> Running{{"RUNNING confirmed?"}}
    Running -->|"Yes"| Started
    Running -->|"No"| Classify["Classify failure"]
    Classify --> Permanent["Permanent SCM error"]
    Classify --> Unresponsive["SCM unresponsive"]
    Classify --> Transient["Transient failure"]
    Transient --> Backoff["Back off and retry"]
    Backoff --> StartScm
    Permanent --> Failure["Return error"]
    Unresponsive --> Failure
```

### macOS and Linux

The Unix implementation invokes the native command through Tokio's asynchronous process API:

- macOS constructs the launch daemon plist path, checks that it exists, and runs `sudo launchctl load` or `sudo launchctl unload`.
- Linux runs `sudo systemctl start` or `sudo systemctl stop` with the supplied service name.
- Start failures are retried once using the first value from `SERVICE_START_RETRY_DELAYS_SECS`.
- Stop operations treat a missing or already-unloaded service as effectively stopped, based on the command's error output.

### Windows

Windows start is designed around the possibility that SCM calls can block or become unresponsive:

1. A call obtains a permit from a shared `TimedPermitPool`.
2. The blocking SCM operation runs off the asynchronous runtime and is subject to a timeout.
3. The service is opened with start and status access.
4. An already-running service is treated as a successful start.
5. After a successful start request, status is polled until `RUNNING` is observed or the polling budget is exhausted.
6. Transient failures use the configured backoff schedule.
7. Permanent errors, including missing executable paths, disabled services, missing services, and services marked for deletion, fail immediately.
8. A timed-out SCM operation is classified as unresponsive and is not repeatedly issued in a way that would accumulate blocked calls.

## Stop Flow and Wedge Recovery

Stopping a Windows service is a staged process. The `allow_delete` argument is a safety boundary: installation, reinstallation, and uninstall flows may pass `true` because they recreate or remove the service, while update and restore flows must pass `false` because deleting the service could leave the client unusable.

```mermaid
flowchart TD
    Stop["stop_service"] --> Suspend["Optionally suspend restart actions"]
    Suspend --> StopCall["Issue bounded SCM stop call"]
    StopCall --> StopAccepted{{"Stop accepted?"}}
    StopAccepted -->|"Yes"| PollStop["Poll until STOPPED"]
    StopAccepted -->|"Already absent or inactive"| Success["Return success"]
    StopAccepted -->|"No or SCM timeout"| ForceStop["Begin force-stop recovery"]
    PollStop --> Stopped{{"STOPPED confirmed?"}}
    Stopped -->|"Yes"| Success
    Stopped -->|"No"| ForceStop
    ForceStop --> FindPid["Use SCM PID when available"]
    FindPid --> KillTree["Terminate process tree"]
    KillTree --> Recheck["Recheck service state"]
    Recheck --> Clear{{"Stopped or missing?"}}
    Clear -->|"Yes"| Success
    Clear -->|"No"| DeleteGate{{"allow_delete?"}}
    DeleteGate -->|"No"| Failure["Return failure without deleting"]
    DeleteGate -->|"Yes"| Delete["Mark service for deletion"]
    Delete --> WaitDelete["Wait until service disappears"]
    WaitDelete --> Success
```

When SCM does not expose a process ID, the Windows recovery path queries the configured executable image path and searches for live processes whose full executable path matches it. Full-path matching avoids terminating unrelated tools that happen to use the same executable filename. The current client process is excluded from this search.

If the service remains wedged after all force-stop attempts:

- `allow_delete = false` returns an error and preserves the service registration for a later repair attempt.
- `allow_delete = true` marks the service for deletion, waits for SCM to release it, and allows a subsequent installation to recreate it.

## Restart Suspension and Recovery

Windows failure actions can automatically restart a service when its process exits. That behavior conflicts with a deliberate stop, update, or reinstall. `suspend_restart` therefore captures the service's existing failure actions, saves them under the machine-level registry location `SOFTWARE\\OpenFrameSavedFailureActions`, and temporarily replaces them with an empty action list.

The ownership model is defensive:

- `RestartSuspension::restore` puts the original actions back and removes the saved registry value.
- If restoration fails, the saved value remains available for a later recovery attempt.
- If the suspension object is dropped while restoration is still pending, its Windows drop implementation starts a dedicated thread so a blocking SCM call does not block or cancel the async runtime.
- `restore_saved_failure_actions` scans all saved service entries and restores each one, allowing the next client start to repair an interrupted stop.
- Unknown serialized action types are not applied, preventing the module from silently writing an incomplete failure-action configuration.
- If the service was removed during the stop, restoration is treated as unnecessary.

## Status Semantics

The module deliberately distinguishes a stopped service, a missing service, and an unqueryable service.

| Result | Meaning | Typical use |
| --- | --- | --- |
| `Some(true)` from `service_running_state` | SCM returned a state other than `Stopped` | Service is present and active or transitioning |
| `Some(false)` from `service_running_state` | SCM returned `Stopped` | Service is present but inactive |
| `None` from `service_running_state` | SCM query failed, timed out, or the service could not be opened | Do not assume the service is safe to overwrite |
| `true` from `service_clear_for_install` | Service is stopped or absent | Installation may proceed |
| `false` from `service_clear_for_install` | Service is active, transitional, or unqueryable | Installation should stop rather than overwrite the registration |

The conservative install check is important for `StopPending`: replacing a service while an old process or registration is still active can leave the client with an unusable service definition.

## Error Handling and Observability

The module uses `anyhow` for contextual errors and `tracing` for operational logs. Log messages identify the service name, platform operation, retry attempt, SCM state, and escalation stage. Important observability points include:

- Start retry and permanent-error classification.
- SCM call timeouts and permit-pool exhaustion.
- Failure-action suspension and restoration problems.
- Stop polling failures and consecutive SCM query failures.
- Process-tree termination attempts and executable-path fallback matching.
- Service deletion and confirmation that the service disappeared.

The implementation surfaces Windows API error text, including the underlying operating-system error detail for `Winapi` failures, instead of retaining only a generic wrapper message.

## Configuration Dependencies

Platform System Service reads service-stop timing and retry values from the client configuration module. The provided implementation references these categories of configuration:

- Start retry delays.
- Windows SCM query timeout.
- Windows start and stop call timeouts.
- Maximum in-flight SCM calls.
- Polling interval and maximum polling attempts.
- Maximum consecutive SCM query failures.
- Maximum force-kill attempts.

The module intentionally obtains these values from shared configuration rather than defining lifecycle timing locally. This keeps start, stop, and recovery behavior adjustable without changing the platform algorithms.

## Concurrency and Safety Design

Several design choices protect the client from service-manager edge cases:

1. **Blocking SCM isolation:** Windows SCM calls run outside the async runtime.
2. **Permit bounding:** The shared timed permit pool limits how many timed-out calls can remain parked in SCM.
3. **No unsafe repeated starts:** A successful start call is followed by status confirmation, and retries are limited to the configured schedule.
4. **Controlled deletion:** Service deletion is opt-in through `allow_delete` and is reserved for workflows that can recreate the service.
5. **Full-path process matching:** Fallback termination targets the configured executable path, not only an image name.
6. **Interrupted-stop recovery:** Failure actions are persisted before being cleared, so a process crash does not permanently remove restart behavior.
7. **Conservative installation checks:** An unqueryable service is not considered safe to replace.

## Typical Lifecycle Scenarios

### Fresh Installation

A service installation workflow can use `service_clear_for_install` before replacing an existing registration, stop the existing service with deletion permitted when required, install the new service definition, and call `verify_service_running` to confirm that the new registration is active.

### Client Update

An update workflow should suspend restart actions before stopping the service, pass `allow_delete = false` to `stop_service`, perform the binary replacement, restore failure actions, and verify the service after restart. If stopping fails, the service registration remains available for repair instead of being deleted.

### Uninstall

An uninstall workflow can stop the service, permit deletion when the service is wedged, and then remove the service registration. The Windows deletion path waits for the service to disappear so a later installation does not encounter `ERROR_SERVICE_MARKED_FOR_DELETE`.

### Interrupted Windows Stop

If a process terminates after failure actions are cleared but before normal restoration, the saved registry record remains. A later invocation of `restore_saved_failure_actions` reconstructs the original action list and removes the saved record after successful restoration.

## Maintenance Guidance

When changing this module:

- Preserve the distinction between transient SCM errors, permanent errors, and an unresponsive SCM.
- Do not broaden `allow_delete` usage into update or restore paths.
- Keep blocking Windows calls outside the async runtime and within the permit-pool limits.
- Update the stop-configuration values and tests together when changing retry or polling behavior.
- Preserve full executable-path matching in force-stop fallback logic.
- Treat failure-action persistence as recovery state, not disposable cache data.
- Test Windows-specific behavior separately from macOS and Linux command invocation because most safety logic is conditionally compiled.

## Source Reference

The implementation documented here is maintained in the OpenFrame OSS Library source file [system_service.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/platform/system_service.rs).