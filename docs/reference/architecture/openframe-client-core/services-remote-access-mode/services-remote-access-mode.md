# Services Remote Access Mode

The Services Remote Access Mode module carries an installation-time remote-access preference from the OpenFrame client’s local initial configuration into the backend device record. It is a small, asynchronous coordination service: it reads a pending mode, validates the serialized value, submits the device-mode update with authenticated HTTP, retries transient failures while respecting client deactivation, and removes the pending value once the backend has reached a terminal outcome.

The implementation is supplied by the `openframe_agent_lib` artifact from OpenFrame OSS Library and runs inside this repository’s OpenFrame client. The source file is [remote_access_mode_service.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/remote_access_mode_service.rs).

## Purpose and Scope

Services Remote Access Mode bridges two configuration domains:

- **Install-time configuration:** a string stored by `InitialConfigurationService` under the pending remote-access-mode setting.
- **Backend device state:** the remote-access override updated through `RemoteAccessClient::set_device_mode`.

The service deliberately does not own the user interface, installation argument parsing, backend persistence, or authentication token storage. Those responsibilities belong to surrounding client services and the backend API. Services Remote Access Mode coordinates the handoff between them.

## Architecture Overview

```mermaid
flowchart LR
    InstallConfig["Initial Configuration"] -->|"get pending mode"| ModeParser["Remote Access Mode Parser"]
    ModeParser -->|"valid mode"| Service["Remote Access Mode Service"]
    Service -->|"set device mode"| Client["Remote Access Client"]
    Client -->|"access token"| AgentConfig["Agent Configuration Service"]
    Client -->|"authenticated request"| Backend["Backend Device API"]
    Service -->|"retry coordination"| Deactivation["Deactivation Service"]
    Service -->|"clear pending value"| InstallConfig
```

### Main Components

| Component | Responsibility in this module |
| --- | --- |
| `RemoteAccessModeService` | Owns the remote-access client, initial configuration service, deactivation handle, and retry timing. |
| `InitialConfigurationService` | Reads the pending serialized mode and clears it after validation or terminal submission. |
| `RemoteAccessMode` | Converts between the serialized wire name and the strongly typed mode enum. |
| `RemoteAccessClient` | Builds and sends the authenticated device-mode request and classifies supported backend outcomes. |
| `DeactivationService` | Is passed into the retry coordinator so retries follow client suspension or deactivation behavior. |
| `AgentConfigurationService` | Supplies the access token used by the remote-access client. |

## Remote Access Modes

The model defines four typed modes:

- `ApprovalRequired`
- `NotifyOnly`
- `SilentAccess`
- `DenyAccess`

The service does not manually map strings to enum variants. `RemoteAccessMode::from_wire_name` delegates deserialization to `serde_json`, returning `None` for an unknown value. For a valid mode, `RemoteAccessMode::wire_name` produces the serialized name used in log messages and the backend request.

This keeps the service aligned with the model’s serialization contract and prevents an unrecognized install-time value from being sent to the backend.

## Lifecycle

`RemoteAccessModeService::new` constructs the service with:

- a `RemoteAccessClient`,
- an `InitialConfigurationService`,
- a shared `Arc<DeactivationService>`, and
- retry timing with an initial delay of 30 seconds and a maximum delay of 30 minutes.

`RemoteAccessModeService::start` consumes an `Arc<Self>` and returns an optional Tokio `JoinHandle`:

- `Some(handle)` means a valid pending mode was found and application was scheduled in the background.
- `None` means there was no pending mode, the configuration could not be read, or the stored value was unknown.

The background task performs the network operation without blocking the caller that starts the client.

## Processing Flow

```mermaid
flowchart TD
    Start["Start service"] --> Read["Read pending remote-access mode"]
    Read -->|"No value"| Noop["Return no task"]
    Read -->|"Read error"| ReadError["Log error and return no task"]
    Read -->|"Value present"| Parse["Parse wire name"]
    Parse -->|"Unknown value"| Drop["Warn, clear value, return no task"]
    Parse -->|"Valid mode"| Spawn["Spawn background task"]
    Spawn --> Retry["Retry device-mode update"]
    Retry --> Outcome{{"Terminal outcome?"}}
    Outcome -->|"Applied"| Applied["Log success"]
    Outcome -->|"Not supported"| Unsupported["Warn and drop request"]
    Outcome -->|"Override exists"| Existing["Warn and preserve backend override"]
    Applied --> Clear["Clear pending local value"]
    Unsupported --> Clear
    Existing --> Clear
    Clear --> Finish["Background task completes"]
```

## Startup Behavior

The startup path is intentionally conservative:

1. The service calls `InitialConfigurationService::get_remote_access_mode`.
2. If the setting is absent, the service performs a no-op and returns `None`.
3. If reading configuration fails, it logs the error and returns `None`. The pending value is not cleared because the service did not establish what should be applied.
4. If a string is present, it is converted with `RemoteAccessMode::from_wire_name`.
5. If conversion fails, the service logs a warning, clears the invalid pending setting, and returns `None`.
6. If conversion succeeds, the service logs the requested mode and spawns the asynchronous application task.

The invalid-value branch prevents a malformed or obsolete installation setting from being retried forever. The configuration-read-error branch is different: it preserves the setting so that a later startup can try again after the local configuration problem is resolved.

## Backend Update Flow

The private application path serializes the typed mode with `wire_name`, then invokes the retry coordinator with the operation description `set remote access mode <name>`. Each attempt calls `RemoteAccessClient::set_device_mode`.

The client performs the following request preparation:

1. Builds the device-mode endpoint from its configured base URL.
2. Obtains an access token from `AgentConfigurationService`.
3. Sends an authenticated HTTP `PUT` request with a JSON body containing the mode.
4. Classifies the response into a `DeviceModeOutcome` when the status is recognized.
5. Converts an unrecognized response into an error containing the HTTP status and response body.

The retry coordinator receives the shared `DeactivationService`, so the operation participates in the client’s broader suspended or deactivated state handling. The service itself supplies a 30-second initial retry delay and a 30-minute maximum delay; the coordinator owns the exact backoff and settlement mechanics.

## Terminal Outcomes

After retries settle, the service handles the result as follows:

| Outcome | Meaning | Local action |
| --- | --- | --- |
| `Applied` | The backend accepted the requested mode for the device. | Log success, then clear the pending value. |
| `NotSupported` | The backend cannot set this kind of device-mode override. | Log a warning, discard the pending request, then clear the value. |
| `OverrideExists` | A different device override already exists. | Log a warning, preserve the backend’s existing override, then clear the value. |

All three outcomes clear the local pending value. Clearing after a terminal result makes the operation effectively one-shot and prevents repeated startup attempts from reapplying a request that the backend has already accepted, rejected as unsupported, or superseded with an existing override.

## Configuration Consistency

`InitialConfigurationService::clear_remote_access_mode` performs a serialized read-modify-write operation. It locks the configuration write mutex, loads the current configuration, sets the remote-access-mode field to `None`, and saves the result. This protects the clear operation from losing unrelated configuration updates made concurrently.

If clearing fails, the service logs the error but does not replace the backend outcome. The request has already reached a terminal state; the remaining issue is local cleanup and can be diagnosed from the error log.

## Error and Retry Semantics

There are three distinct failure classes:

1. **Configuration read failure:** logged during startup; no task is spawned and the pending value remains available for a later attempt.
2. **Unknown serialized mode:** logged as a warning; the value is cleared because it cannot be safely interpreted.
3. **Backend or transport failure:** handled by the retry coordinator until the operation settles according to its retry and deactivation policy.

A failure to clear the local setting is logged after the operation finishes. Because the clear failure is not converted into a new retry task, operators should treat it as a local persistence issue rather than as evidence that the backend update failed.

## Concurrency and Ownership

The service is held in an `Arc` and `start` takes ownership of that shared reference before moving it into a Tokio task. This gives the background operation stable access to its dependencies while allowing the startup caller to continue immediately.

The service does not expose a public method for directly applying a mode. Its public surface is intentionally limited to construction and startup, which keeps sequencing under the client bootstrap lifecycle and ensures that the pending configuration is the source of truth for this install-time operation.

## Operational Observability

The implementation emits structured tracing messages for the following events:

- failure to read the pending setting,
- unknown install-time mode being dropped,
- a valid mode beginning application,
- successful application,
- unsupported backend behavior,
- an existing backend override,
- failure to clear the pending setting.

The log message for an existing override explicitly distinguishes preserving the backend state from applying the install-time request. This is important when diagnosing why the local installation preference does not appear in the device’s effective configuration.

## Testing Considerations

The source file declares a companion test module in `remote_access_mode_service_tests.rs`. Tests for this module should preserve the observable contract rather than depend on implementation details:

- no task is returned when no pending mode exists;
- invalid mode names are cleared and do not produce a backend request;
- valid modes are dispatched asynchronously;
- backend terminal outcomes all clear the pending value;
- an existing backend override is not overwritten by local cleanup logic;
- configuration read and clear errors are logged without being confused with backend outcomes;
- retry timing and deactivation behavior are delegated to the retry coordinator.

## Boundaries and Related Responsibilities

Services Remote Access Mode is one part of the OpenFrame client’s service layer. The surrounding module tree assigns adjacent responsibilities elsewhere:

- `models-remote-access-mode` defines the mode representation and wire conversion.
- `services-initial-configuration` owns persistence of installation-time values.
- `remote-access-client` owns HTTP request construction and response classification.
- `services-agent-configuration` supplies access and registration credentials.
- `services-deactivation` participates in retry suspension and client lifecycle state.
- `services-registration-processor` and authentication services establish the client state that must exist before an authenticated device-mode request can succeed.

These are architectural boundaries, not additional behavior implemented by this module. For deployment and service startup details, refer to the client runtime configuration used by the hosting service.

## Key Design Properties

- **Safe no-op behavior:** an absent setting does not create background work.
- **Strict input validation:** unknown wire names are rejected before any network call.
- **Asynchronous startup:** applying a mode does not block client initialization.
- **Bounded retry pacing:** retries begin after 30 seconds and are capped at 30 minutes by the configured timing.
- **Backend-state preservation:** an existing backend override is never replaced by this service after the backend reports `OverrideExists`.
- **One-shot cleanup:** terminal outcomes remove the pending local request.
- **Configuration-safe cleanup:** clearing uses the initial configuration service’s serialized write path.
- **Artifact ownership:** the implementation comes from `openframe_agent_lib` in OpenFrame OSS Library, while this repository supplies the runtime context in which the client executes.
