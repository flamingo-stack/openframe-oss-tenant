# Remote Access Mode Service

The Remote Access Mode Service is a background service in the OpenFrame client that applies an install-time remote-access mode to the registered device. It reads a pending mode from the local initial configuration, validates the persisted wire value, forwards the corresponding `RemoteAccessMode` to the backend through `RemoteAccessClient`, and removes the pending value after the operation reaches a terminal outcome.

The implementation is provided by the OpenFrame OSS Library and runs as part of the OpenFrame client. The service is defined in [`remote_access_mode_service.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/remote_access_mode_service.rs).

## Purpose and Scope

Remote Access Mode Service bridges installation-time configuration and device-level backend state. Its responsibilities are deliberately narrow:

- Read the pending remote-access mode from `InitialConfigurationService`.
- Treat a missing pending value as a no-op.
- Convert the persisted wire name into the typed `RemoteAccessMode` model.
- Reject and clear unknown values rather than sending invalid data.
- Submit the mode using `RemoteAccessClient::set_device_mode`.
- Retry transient backend work until it settles, using deactivation-aware retry behavior.
- Clear the pending local configuration after a terminal backend outcome.
- Return a Tokio task handle when background work is started.

The service does not select a mode, define the wire-name vocabulary, or implement the backend API. Those responsibilities belong to the initial configuration, remote-access client, and remote-access mode model components.

## Position in the Client

Remote Access Mode Service belongs to the `openframe-client-core` service layer. It is supplied with already-constructed dependencies and is started by its caller. The service does not create its own client, configuration store, or deactivation lifecycle; this keeps orchestration and dependency construction outside the service.

```mermaid
flowchart LR
    Installer["Install-time option"] --> InitialConfig["InitialConfigurationService"]
    InitialConfig --> RemoteModeService["RemoteAccessModeService"]
    RemoteModeService --> ModeModel["RemoteAccessMode"]
    RemoteModeService --> RemoteClient["RemoteAccessClient"]
    RemoteClient --> Backend["OpenFrame backend"]
    Deactivation["DeactivationService"] --> RemoteModeService
    RemoteModeService --> InitialConfig
```

## Architecture

The service is an `Arc`-managed object with four pieces of state:

| Field | Role |
| --- | --- |
| `client` | Sends the typed device-mode update through `RemoteAccessClient`. |
| `initial_config_service` | Reads and clears the pending install-time mode. |
| `deactivation` | Supplies lifecycle-aware retry coordination to the backend retry helper. |
| `timing` | Stores the retry schedule: 30 seconds initially and 30 minutes maximum. |

The constructor receives all four logical inputs. Retry timing is fixed by the service constants rather than supplied by the caller.

```mermaid
flowchart TD
    Service["RemoteAccessModeService"] --> Client["RemoteAccessClient"]
    Service --> Config["InitialConfigurationService"]
    Service --> Deactivation["DeactivationService"]
    Service --> Timing["RetryTiming"]
    Client --> Mode["RemoteAccessMode"]
    Config --> Pending["Pending wire name"]
```

## Public API

### `new`

`RemoteAccessModeService::new` constructs the service from:

- A `RemoteAccessClient`.
- An `InitialConfigurationService`.
- A shared `Arc<DeactivationService>`.

It initializes `RetryTiming` with the service defaults:

- Initial delay: 30 seconds.
- Maximum delay: 30 minutes.

The constructor does not perform I/O, validate the pending configuration, or contact the backend.

### `start`

`RemoteAccessModeService::start` consumes an `Arc<Self>` and returns `Option<JoinHandle<()>>`:

- `Some(handle)` means a valid pending mode was found and an asynchronous application task was spawned.
- `None` means there is no work to perform, the pending value could not be read, or the persisted value is not recognized.

The method performs only the initial read and validation synchronously. Backend application runs inside the spawned Tokio task.

## Startup Decision Flow

The startup path distinguishes between normal no-op behavior and configuration problems.

```mermaid
flowchart TD
    Start["start"] --> Read["Read pending remote-access mode"]
    Read --> HasValue{{"Value present?"}}
    HasValue -->|"No"| NoOp["Return None"]
    HasValue -->|"Read error"| ReadError["Log error and return None"]
    HasValue -->|"Yes"| Parse["Convert wire name to RemoteAccessMode"]
    Parse --> Known{{"Known mode?"}}
    Known -->|"No"| DropUnknown["Log warning, clear pending value, return None"]
    Known -->|"Yes"| Spawn["Spawn background apply task"]
    Spawn --> ReturnHandle["Return Some JoinHandle"]
```

### Missing value

When `get_remote_access_mode` returns `Ok(None)`, `start` returns `None` without logging an error and without spawning a task. This is the expected path for clients that were not installed with a remote-access-mode override.

### Configuration read failure

When reading the pending value returns an error, the service logs the failure and returns `None`. The implementation does not attempt to clear the value because it could not reliably determine what was stored.

### Unknown wire value

When `RemoteAccessMode::from_wire_name` cannot parse the persisted string, the service logs a warning, calls `clear_remote_access_mode`, and returns `None`. Unknown values are therefore discarded instead of being sent to the backend.

## Applying a Mode

A valid mode is applied by the private asynchronous `apply` operation. It obtains the canonical wire name from `RemoteAccessMode::wire_name`, then calls `retry_until_settled` with:

- The shared `DeactivationService`.
- The configured retry timing.
- A descriptive operation label in the form `set remote access mode <name>`.
- A closure that invokes `RemoteAccessClient::set_device_mode(mode)`.

The retry helper owns the retry loop. Remote Access Mode Service supplies the operation and interprets the final `DeviceModeOutcome`.

```mermaid
sequenceDiagram
    participant Caller
    participant Service as RemoteAccessModeService
    participant Config as InitialConfigurationService
    participant Retry as Retry helper
    participant Client as RemoteAccessClient
    participant Backend

    Caller->>Service: start()
    Service->>Config: get_remote_access_mode()
    Config-->>Service: pending wire name
    Service->>Service: from_wire_name(name)
    Service->>Retry: retry_until_settled(operation)
    Retry->>Client: set_device_mode(mode)
    Client->>Backend: Set device mode
    Backend-->>Client: DeviceModeOutcome
    Client-->>Retry: outcome
    Retry-->>Service: settled outcome
    Service->>Config: clear_remote_access_mode()
```

## Terminal Outcomes

The backend result is represented by `DeviceModeOutcome`. The service treats all three defined outcomes as settled and clears the pending local mode afterward.

| Outcome | Behavior | Pending value |
| --- | --- | --- |
| `Applied` | Logs that the mode was set on the device. | Cleared. |
| `NotSupported` | Logs that the backend cannot set the mode and drops the request. | Cleared. |
| `OverrideExists` | Logs that another device mode already exists and preserves the existing backend override. | Cleared. |

Clearing the local value after `NotSupported` and `OverrideExists` is intentional: the request has reached a terminal state and should not be replayed indefinitely on the next client start.

```mermaid
flowchart TD
    Settled["Settled DeviceModeOutcome"] --> Applied{{"Applied?"}}
    Applied -->|"Yes"| AppliedLog["Log successful application"]
    Applied -->|"No"| Supported{{"Backend supports mode?"}}
    Supported -->|"No"| UnsupportedLog["Warn and drop request"]
    Supported -->|"Existing override"| ExistingLog["Warn and keep existing override"]
    AppliedLog --> Clear["Clear pending mode"]
    UnsupportedLog --> Clear
    ExistingLog --> Clear
```

## Retry and Lifecycle Behavior

The retry schedule is configured as follows:

```rust
const RETRY_INITIAL: Duration = Duration::from_secs(30);
const RETRY_MAX: Duration = Duration::from_secs(30 * 60);
```

The service delegates retry policy to `retry_until_settled`, passing `DeactivationService` so retries can follow the client’s deactivation state. The available implementation details in this module establish the timing bounds and operation label, but not the helper’s complete backoff algorithm. Consumers should therefore treat the helper as the source of truth for retry scheduling and deactivation handling.

A failed attempt is not immediately converted into a terminal outcome by this service. The background task remains responsible for retrying until the helper reports a settled `DeviceModeOutcome`. This prevents a temporary backend or connectivity problem from losing a valid install-time request.

## Configuration Lifecycle

The pending mode has a one-way lifecycle inside this service:

```mermaid
stateDiagram-v2
    [*] --> Absent
    Absent --> Pending: Install-time mode saved
    Pending --> Applying: Valid mode found at start
    Pending --> Absent: Unknown mode is discarded
    Applying --> Absent: Backend outcome settled
    Pending --> Pending: Configuration read fails
```

The `Pending` state is retained when the configuration read itself fails because the service cannot safely inspect or remove the value. Once a valid mode is being applied, the value is cleared after the retry helper settles, regardless of whether the outcome is success, unsupported, or an existing override.

## Error and Logging Semantics

Remote Access Mode Service reports problems through structured tracing macros:

- `error!` is used when the pending value cannot be read or cannot be cleared.
- `warn!` is used for an unknown install-time value, an unsupported backend capability, or an existing backend override.
- `info!` is used when application begins and when the backend reports successful application.

Failure to clear the pending mode is logged but does not change the already-determined backend outcome. The service does not retry the clear operation in this module.

## Concurrency and Ownership

`start` takes `Arc<Self>` so the spawned task can own the service safely for its asynchronous lifetime. The task captures the service and the parsed mode, then calls `apply`. The caller receives a `JoinHandle<()>` and can use that handle according to the surrounding client lifecycle policy.

The service itself does not expose cancellation, status polling, or synchronous application. Cancellation and task supervision are responsibilities of the caller and the broader client runtime.

## Integration Boundaries

Remote Access Mode Service interacts with the following client components:

- **Initial configuration service:** persists the install-time mode and removes it after settlement.
- **Remote-access mode model:** translates between persisted wire names and typed values.
- **Remote-access client:** performs the backend device-mode request and returns `DeviceModeOutcome`.
- **Deactivation service:** coordinates retry behavior with client deactivation state.
- **Backend retry helper:** retries the request until a settled outcome is available.

These components are part of the OpenFrame client core supplied by the OpenFrame OSS Library. The service does not directly access HTTP, NATS, local files, or backend endpoints.

## Operational Scenarios

### No install-time override

The initial configuration contains no remote-access mode. `start` returns `None`, and the client continues without an additional background task.

### Valid override and temporary backend failure

The service parses the stored value, starts a task, and delegates the request to the retry helper. Temporary failures remain eligible for retry under the deactivation-aware schedule. The local value remains pending until a terminal outcome is returned.

### Unsupported backend

The backend returns `NotSupported`. The service warns, clears the pending value, and does not retry the same request on a later start.

### Existing device override

The backend reports `OverrideExists`. The service preserves the backend’s existing override, warns that the install-time request was dropped, and clears the local pending value.

### Corrupt or obsolete wire value

The stored name is not recognized by `RemoteAccessMode::from_wire_name`. The service warns, clears the invalid value, and does not spawn a task.

## Source and Version Context

Remote Access Mode Service is consumed from the `openframe_agent_lib` artifact supplied by the OpenFrame OSS Library. The documented source is pinned to commit `7a569d782b661df3a80986fb78063b66ec1c244b` in the source link above. The surrounding tenant repository consumes the OpenFrame OSS Library components at the repository’s configured library version, while this source reference identifies the exact implementation used for this documentation.

## Summary

Remote Access Mode Service is a small, asynchronous handoff service: it converts a durable install-time request into a backend device override, retries transient work with deactivation awareness, and clears the local request once the backend has settled it. Its explicit handling of missing, unknown, unsupported, and already-overridden modes makes startup behavior deterministic while avoiding repeated delivery of terminal requests.
