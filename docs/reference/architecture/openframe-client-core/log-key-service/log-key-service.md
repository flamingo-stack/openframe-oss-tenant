# Log Key Service

The Log Key Service is a background component of the OpenFrame client that obtains and persists the tenant-specific key used to stream client logs. It runs from the `openframe_agent_lib` artifact in the OpenFrame OSS Library and is used by this repository's OpenFrame client.

The service coordinates four concerns:

- Detecting whether the initial configuration contains a usable log key.
- Fetching a replacement key from the tenant API with the registered agent access token.
- Persisting a changed key and removing the no-longer-needed enrollment key.
- Requesting a client restart so the log-stream component reloads the key.

The implementation is defined in the upstream library source: [Log Key Service source](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/log_key_service.rs).

## Role in the OpenFrame Client

The Log Key Service belongs to the client service layer. It is not an HTTP server and does not publish a standalone artifact from this repository. Instead, the tenant's OpenFrame client runs the implementation supplied by the pinned `openframe_agent_lib` dependency.

The service starts after device registration. If a log key is absent, it begins fetching immediately. If a key already exists, it waits until the log-stream path reports a failed connection before attempting to obtain a replacement. Once a different key is saved, the service asks the client to restart because the log stream reads its key only during startup.

```mermaid
flowchart LR
    Client["OpenFrame Client"] --> Service["Log Key Service"]
    Service --> Config["Initial Configuration Service"]
    Service --> Agent["Agent Configuration Service"]
    Service --> Api["Tenant API"]
    Service --> Restart["Restart Gate"]
    Service --> Deactivation["Deactivation Service"]
    Stream["Log Stream"] -->|"connection failure"| Service
```

## Components and Responsibilities

### `LogKeyService`

`LogKeyService` owns the background workflow and the state required to perform it:

- An HTTP client for the tenant API request.
- A base URL used to construct the log-key endpoint.
- An `InitialConfigurationService` for reading and saving the log key and clearing the initial key.
- An `AgentConfigurationService` for retrieving the current access token.
- A shared `DeactivationService` passed to the retry helper.
- Retry timing, initialized to 30 seconds initially and 10 minutes maximum.
- A `Notify` signal used to wake the workflow after a log-stream connection failure.

The service stores no separate in-memory copy of the key. The saved value in the initial configuration remains the source of truth when deciding whether the server returned a new key.

### `new`

`new` constructs the service from its runtime dependencies and applies the module's fixed retry policy:

| Setting | Value |
| --- | --- |
| Initial retry delay | 30 seconds |
| Maximum retry delay | 600 seconds, or 10 minutes |
| Connection-failure signal | A Tokio `Notify` instance |

The constructor does not fetch a key or start a task. Network activity begins only after `start` is called.

### `start`

`start` takes an `Arc<LogKeyService>` and a `RestartGate`, then spawns the asynchronous workflow. When the workflow finishes, it logs that the client is restarting and calls `drain_and_request` on the restart gate.

The workflow finishes only after a key different from the currently saved key has been persisted. Consequently, a successful `start` run represents both key acquisition and a requested client restart.

### `connect_failed`

`connect_failed` signals that a log-stream connection attempt failed. The service uses this signal in the path where a key is already present, and again between repeated fetch attempts. A rejected or expired key is explicitly treated as one possible reason for a stream connection failure.

The signal is delivered through Tokio `Notify::notify_one`, so the service is event-driven rather than continuously polling at a short interval.

## Key Acquisition Workflow

The workflow has two entry paths.

1. **No usable key is saved:** the service logs that background fetching is starting and immediately attempts the request.
2. **A key is already saved:** the service clears the initial enrollment key, waits for `connect_failed`, and then attempts the request.

After every successful request, the returned key is compared with the persisted key. An unchanged key does not complete the workflow. The service waits for the maximum retry interval and then waits for another connection-failure notification before trying again. A changed key is saved, the initial key is cleared, and the workflow returns.

```mermaid
flowchart TD
    Start["Service starts"] --> Missing{"Usable log key missing?"}
    Missing -->|"Yes"| Fetch["Fetch log key"]
    Missing -->|"No"| Clear["Clear initial enrollment key"]
    Clear --> WaitFailure["Wait for log-stream connection failure"]
    WaitFailure --> Fetch
    Fetch --> Retry["Retry through backend retry policy"]
    Retry --> Compare{"Returned key differs?"}
    Compare -->|"No"| Delay["Wait up to 10 minutes"]
    Delay --> WaitNext["Wait for connection-failure notification"]
    WaitNext --> Fetch
    Compare -->|"Yes"| Save["Save log key"]
    Save --> ClearSaved["Clear initial enrollment key"]
    ClearSaved --> Restart["Request client restart"]
```

## HTTP Request Contract

The service constructs the request URL as:

```text
{base_url}/clients/agent/log-key
```

It obtains an access token from `AgentConfigurationService` and sends it as a bearer token in the `Authorization` header. The request is a `GET` request.

A successful response must deserialize into an object with a non-empty `key` property:

```json
{
  "key": "tenant-specific-log-stream-key"
}
```

The response body is represented internally by the private `LogKeyResponse` type. It is not part of the public service API.

### Error Handling

The service treats the following conditions as failures:

- Failure to obtain the access token.
- Failure to send the HTTP request.
- Any non-success HTTP status.
- Failure to deserialize the response body.
- A successful response whose `key` value is empty.

For a non-success HTTP status, the error includes the HTTP status and at most the first 200 characters of the response body. This bounds diagnostic output while preserving a short server-provided explanation.

The fetch operation is passed to `retry_until_settled` together with the `DeactivationService` and the configured retry timing. Thus, transient backend failures are handled by the shared retry mechanism rather than by a one-shot request.

## Persistence and Key Transition

The service uses `InitialConfigurationService` for key state transitions:

1. Read the saved log key.
2. Compare it with the server response.
3. If the values differ, save the new log key.
4. Clear the initial enrollment key.
5. Return control to `start`, which requests a restart.

The initial enrollment key is removed for a registered device because it is no longer needed once the tenant log-stream key is available. Failure to clear that key is logged as a warning and does not prevent the newly fetched log key from being used.

If saving the new key fails, the service logs the error, waits, and continues the acquisition loop. It does not request a restart until persistence succeeds.

## State and Event Model

The service has no explicit public state enum. Its effective states are derived from configuration and notifications:

| State | Condition | Next action |
| --- | --- | --- |
| Initial | `start` has been called | Inspect the saved log key |
| Waiting for stream failure | A non-empty key already exists | Wait for `connect_failed` |
| Fetching | A fetch attempt is active | Request the key with the agent token |
| Retry waiting | Fetch failed or the returned key is unchanged | Follow retry timing and wait for the next trigger |
| Persisting | A different key was returned | Save the key and clear the initial key |
| Restart requested | The new key was saved | Drain and request a client restart |

```mermaid
stateDiagram-v2
    [*] --> Inspecting
    Inspecting --> WaitingForFailure: key already exists
    Inspecting --> Fetching: key is missing
    WaitingForFailure --> Fetching: connect_failed
    Fetching --> Persisting: different non-empty key
    Fetching --> RetryWaiting: request or response failure
    Fetching --> RetryWaiting: saved key unchanged
    RetryWaiting --> WaitingForFailure: retry delay elapsed
    RetryWaiting --> Fetching: retry path continues
    Persisting --> RestartRequested: save succeeds
    Persisting --> RetryWaiting: save fails
    RestartRequested --> [*]
```

## Dependency Relationships

The service depends on the following client-layer collaborators:

- **Initial Configuration Service:** reads the current log key, saves a replacement, and clears the initial enrollment key.
- **Agent Configuration Service:** supplies the registered agent access token.
- **Deactivation Service:** participates in the shared backend retry policy.
- **Log Stream:** reports failed connection attempts through `connect_failed`.
- **Restart Gate:** receives the restart request after a successful key transition.
- **Tenant API:** returns the tenant-specific log-stream key.

The service uses `reqwest::Client` for HTTP, Tokio for task scheduling, sleeping, and notification, `serde` for response deserialization, `anyhow` for contextual errors, and `tracing` for informational, warning, and error logs.

```mermaid
flowchart TD
    Config["Initial Configuration Service"] --> Service["Log Key Service"]
    Agent["Agent Configuration Service"] --> Service
    Deactivation["Deactivation Service"] --> Service
    Stream["Log Stream"] -->|"connect_failed"| Service
    Service -->|"GET with bearer token"| Tenant["Tenant API"]
    Service -->|"save changed key"| Config
    Service -->|"drain and request"| Gate["Restart Gate"]
```

## Security Considerations

The access token is sent only as an `Authorization: Bearer` header to the configured tenant API URL. The returned log key is persisted through the initial configuration service and should therefore be protected by that service's storage and permissions policies.

The service deliberately removes the initial enrollment key after registration or after a successful key transition. This reduces the amount of obsolete enrollment material retained on disk. Operators should treat both the access token and the persisted log key as credentials and avoid exposing request headers or configuration files in diagnostics.

Error reporting limits non-success response bodies to 200 characters, but server responses may still contain sensitive information. Log collection and log forwarding policies should account for that possibility.

## Operational Behavior

### Startup

The service is intended to start after the device has registered and has access to agent credentials. Starting it before registration can prevent token acquisition or produce repeated retry activity because the agent access token is not available.

### Reconnection

When the existing key is rejected or otherwise cannot establish the log stream, the stream component should call `connect_failed`. The Log Key Service then fetches the server's current key. If the server still returns the same key, the service does not restart the client unnecessarily.

### Restart Semantics

The log-stream component reads its key only at client startup. For that reason, saving a new key is not sufficient by itself. The service requests a restart only after the changed key has been persisted successfully, ensuring that the next client process can read the new value.

### Failure Diagnosis

Useful signals when diagnosing the service include:

- `Log key missing in config, starting background fetch` indicates the missing-key path.
- `Server still returns the saved log key` indicates that the server response did not change local state.
- `Failed to save log key` indicates a local persistence failure.
- `Failed to clear the initial key` indicates cleanup failure after registration or key rotation.
- `Restarting the client to stream logs with the new log key` indicates a completed key transition and restart request.
- `Failed to fetch log key` or an HTTP status error indicates an API, authentication, network, or response-contract problem.

## Testing Boundary

The source file includes a test module in `log_key_service_tests.rs`. The provided component listing identifies the service implementation and its public constructor, start method, and connection-failure signal. Behavioral tests should preserve the following invariants:

- A missing key triggers fetching without waiting for a stream failure.
- An existing key causes the service to wait for `connect_failed`.
- An unchanged server key does not request a restart.
- A changed key is persisted before a restart is requested.
- Empty server keys are rejected.
- Non-success responses include bounded response-body diagnostics.
- Initial-key cleanup failures do not discard a successfully saved log key.

## Source and Version Context

The implementation is supplied by the OpenFrame OSS Library's `openframe_agent_lib` artifact. The repository ecosystem records that this tenant consumes `openframe_agent_lib` version `v0.0.5` and consumes the related OpenFrame OSS Library Maven artifacts at version `7.0.11`. The source link above points to the exact upstream revision represented by the provided component code.
