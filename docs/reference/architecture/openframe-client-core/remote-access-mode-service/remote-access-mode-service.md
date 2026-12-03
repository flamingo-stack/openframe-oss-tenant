# Remote Access Mode Service

The Remote Access Mode Service is a background service in the OpenFrame client that applies an installation-time remote access preference to an enrolled device. It reads the pending `--remote-access-mode` value from initial configuration, converts the persisted wire name into a supported `RemoteAccessMode`, submits the device override through `RemoteAccessClient`, and retries the operation until the backend reports a terminal outcome.

The implementation runs in the OpenFrame client supplied by the `openframe_agent_lib` artifact from [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/remote_access_mode_service.rs). The tenant consumes that artifact at version `v0.0.5`.

## Purpose And Responsibilities

Remote Access Mode Service has a narrow lifecycle responsibility:

- Read a pending remote access mode saved during installation.
- Validate the persisted wire name against the supported `RemoteAccessMode` values.
- Submit the mode as a device-level backend override.
- Retry the submission with bounded timing while the backend call remains unsettled.
- Coordinate retry activity with `DeactivationService`.
- Clear the pending installation value after a terminal result.
- Avoid starting background work when no pending mode exists or the configuration cannot be read.

It does not define remote access policy, expose an endpoint, or select a mode independently. The installation configuration supplies the requested value, and the remote access client reports whether the backend accepted it.

## Position In The Client

Remote Access Mode Service is part of the client service layer. Its collaborators are injected into `new`, allowing the service to reuse the client’s configuration, authentication, HTTP, and deactivation infrastructure.

```mermaid
flowchart LR
    InstallConfig["Initial Configuration Service"] --> ModeService["Remote Access Mode Service"]
    ModeService --> ModeModel["Remote Access Mode"]
    ModeService --> RemoteClient["Remote Access Client"]
    ModeService --> Retry["Backend Retry Policy"]
    Retry --> Deactivation["Deactivation Service"]
    RemoteClient --> Backend["OpenFrame Backend"]
```

The module is implemented in the upstream library rather than in this tenant repository. The tenant runs it through the OpenFrame client image and the library artifact assembled into that client.

## Core Components

### Remote Access Mode Service

`RemoteAccessModeService` owns the state needed to perform the handoff from installation configuration to the backend:

- `client`: a `RemoteAccessClient` used to submit the device mode.
- `initial_config_service`: an `InitialConfigurationService` used to read and clear the pending value.
- `deactivation`: a shared `Arc<DeactivationService>` passed to the retry helper.
- `timing`: a `RetryTiming` value containing the initial and maximum retry delays.

The service is shareable through `Arc`. `start` consumes an `Arc<Self>` and returns an optional Tokio `JoinHandle`, so callers can launch the operation without blocking the client startup path.

### Remote Access Mode

`RemoteAccessMode` is the validated domain enum. The supported variants are:

- `ApprovalRequired`: remote access requires approval.
- `NotifyOnly`: remote access proceeds with notification semantics.
- `SilentAccess`: remote access proceeds without an approval prompt.
- `DenyAccess`: remote access is denied.

`from_wire_name` translates the persisted installation name to an enum value, and `wire_name` produces the backend-facing name. The service treats an unknown wire name as invalid rather than forwarding an unchecked value.

### Remote Access Client

`RemoteAccessClient` encapsulates the authenticated client used by the service. Its `set_device_mode` operation returns a `DeviceModeOutcome`:

- `Applied`: the requested mode was applied.
- `NotSupported`: the backend does not support setting the mode.
- `OverrideExists`: the device already has another mode override.

The service does not retry these terminal outcomes. It logs the result and clears the pending installation value.

### Initial Configuration Service

`InitialConfigurationService` persists installation-time state and serializes configuration writes. Remote Access Mode Service uses three operations:

- `get_remote_access_mode` reads the pending wire name.
- `clear_remote_access_mode` removes the value after processing.
- The configuration service’s write lock prevents this read-modify-write cleanup from losing concurrent configuration updates.

### Deactivation Service And Retry Timing

The service configures retry timing with an initial delay of 30 seconds and a maximum delay of 30 minutes. The `retry_until_settled` helper receives the deactivation service, timing policy, an operation description, and a closure that calls `set_device_mode`.

The deactivation dependency allows retry behavior to respect client deactivation or suspension state. The exact scheduling and suspension behavior belong to the shared retry and deactivation services; this module only supplies the dependency and operation-specific closure.

## Startup And Processing Flow

`start` performs validation synchronously and schedules the network operation only when a valid pending value exists.

```mermaid
flowchart TD
    Start["start"] --> Read["Read pending remote access mode"]
    Read --> HasValue{"Value present?"}
    HasValue -->|"No"| NoOp["Return None"]
    HasValue -->|"Read error"| ReadError["Log error and return None"]
    HasValue -->|"Yes"| Parse["Parse wire name"]
    Parse --> Known{"Known mode?"}
    Known -->|"No"| DropUnknown["Warn and clear pending value"]
    Known -->|"Yes"| Spawn["Spawn background task"]
    Spawn --> Apply["Retry set_device_mode until settled"]
    Apply --> Outcome["Handle terminal outcome"]
    Outcome --> Clear["Clear pending value"]
    Clear --> Done["Background task completes"]
```

### No Pending Value

When `get_remote_access_mode` returns `Ok(None)`, `start` returns `None`. No task is spawned and no configuration is modified. This makes the service safe to invoke during every client startup, including installations that did not request a remote access mode.

### Configuration Read Failure

When the configuration read returns an error, the service logs the failure and returns `None`. It does not clear the value because the service cannot establish whether the pending value was read safely. A subsequent startup can therefore retry the read.

### Unknown Wire Name

When the value exists but `RemoteAccessMode::from_wire_name` returns no variant, the service logs a warning, clears the invalid pending value, and returns `None`. It does not send an unknown value to the backend.

### Valid Mode

For a valid mode, `start` logs the requested wire name and spawns a Tokio task that calls the private `apply` method. The returned join handle gives the caller an explicit handle for the asynchronous operation, while the service itself owns the retry and cleanup sequence.

## Backend Interaction And Outcomes

The background task converts the enum back to its canonical wire name for logging and retry description, then invokes the injected remote access client through the retry helper.

```mermaid
sequenceDiagram
    participant Config as Initial Configuration
    participant Service as Remote Access Mode Service
    participant Retry as Retry Helper
    participant Client as Remote Access Client
    participant Backend as OpenFrame Backend

    Service->>Config: Read pending wire name
    Config-->>Service: Valid mode name
    Service->>Retry: Submit operation with retry timing
    Retry->>Client: set_device_mode(mode)
    Client->>Backend: Apply device override
    Backend-->>Client: Terminal device mode outcome
    Client-->>Retry: DeviceModeOutcome
    Retry-->>Service: Settled outcome
    Service->>Config: Clear pending wire name
```

The outcome handling is intentionally terminal:

| Outcome | Behavior |
|---|---|
| `Applied` | Log that the mode was set, then clear the pending value. |
| `NotSupported` | Warn that the backend cannot set the mode, drop the request, then clear the value. |
| `OverrideExists` | Warn that another device override is retained, drop the request, then clear the value. |

The service therefore provides at-most-one pending installation handoff. Once a backend terminal response is obtained, the installation value is removed regardless of whether the requested mode was applied.

## Retry And Deactivation Behavior

The retry policy is configured as follows:

| Setting | Value |
|---|---:|
| Initial retry delay | 30 seconds |
| Maximum retry delay | 30 minutes |
| Operation description | `set remote access mode <wire name>` |

The source code delegates the definition of unsettled failures, delay progression, and deactivation-aware waiting to `retry_until_settled`. Consequently, this module should not be documented as making a fixed number of attempts or as retrying forever at a constant interval. It supplies bounded timing and waits for the shared helper to settle the operation.

## State And Concurrency

The service has no independent durable state. Its durable handoff marker is the pending remote access mode stored by `InitialConfigurationService`.

Important concurrency characteristics are:

- The service is held behind `Arc` so the spawned task can own a reference safely.
- `start` performs the configuration lookup before spawning, avoiding unnecessary tasks.
- The network operation runs asynchronously and does not block the caller.
- Configuration cleanup is delegated to the configuration service, which serializes writes.
- Retry coordination is shared with `DeactivationService`, preventing this operation from bypassing client lifecycle controls.

## Logging And Diagnostics

The service emits structured tracing messages at three levels:

- `info`: a valid installation mode is being submitted, or the mode was applied.
- `warn`: the wire name is unknown, the backend does not support the operation, or a different override already exists.
- `error`: the pending mode cannot be read, or cleanup fails.

A cleanup failure is logged but is not returned through `start`, because the asynchronous API returns only a join handle. Operators should treat repeated startup attempts or repeated mode-submission logs as indicators that the pending configuration could not be cleared.

## Failure Handling Summary

| Failure or condition | Task spawned? | Pending value cleared? | Result |
|---|---:|---:|---|
| No pending mode | No | No | No-op |
| Configuration read error | No | No | Error logged; eligible for a later retry |
| Unknown wire name | No | Yes | Warning logged; invalid value dropped |
| Backend transient failure | Yes | Not until settled | Shared retry policy continues the operation |
| Backend reports `NotSupported` | Yes | Yes | Warning logged; request dropped |
| Backend reports `OverrideExists` | Yes | Yes | Warning logged; existing override retained |
| Backend reports `Applied` | Yes | Yes | Success logged |
| Cleanup failure | Yes | No, cleanup failed | Error logged; operation task completes |

## Integration Notes

Remote Access Mode Service should be started after initial configuration is available and while the client’s authentication and backend connectivity services are usable. The service depends on the injected `RemoteAccessClient` for authenticated backend access, so callers should construct that client with the same configuration and credentials used by the rest of the OpenFrame client.

The service is most useful immediately after installation or first registration, when the pending mode represents an explicit installer choice. It is not a general-purpose runtime policy manager: later policy changes should use the client and backend flows intended for live device overrides.

## Source Reference

The authoritative implementation is [`remote_access_mode_service.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/remote_access_mode_service.rs) in OpenFrame OSS Library.
