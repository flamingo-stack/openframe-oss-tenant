# Log Key Service

The Log Key Service is the OpenFrame client background service responsible for obtaining and persisting the per-tenant key used by the client’s log stream. It belongs to the `openframe-client-core` service layer and is implemented by the `openframe_agent_lib` library from the OpenFrame OSS Library.

The service handles two recovery cases:

- The initial configuration does not contain a log key.
- The log stream cannot connect, which can indicate that the saved key is rejected or stale.

After a different key is saved, the service requests a client restart because the log-stream component reads its key only during startup.

## Source And Runtime Context

The implementation is maintained in the OpenFrame OSS Library:

- Source file: [`log_key_service.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/log_key_service.rs)
- Library context: `openframe_agent_lib`
- Consuming runtime: OpenFrame client
- Service namespace: `openframe-oss-lib.clients.openframe-client.src.services.log_key_service`

The service is constructed after the client has the dependencies needed to authenticate an agent, read and write initial configuration, observe deactivation state, and coordinate a restart.

## Responsibilities

The Log Key Service has five primary responsibilities:

1. Determine whether a log key is missing from initial configuration.
2. Wait for a log-stream connection failure when an existing key is already present.
3. Fetch a replacement key from the tenant API using the agent access token.
4. Persist only keys that differ from the currently saved key.
5. Clear the enrollment or initial key and request a client restart after successful replacement.

It does not stream log records itself. Log collection, parsing, batching, and NATS delivery remain responsibilities of the surrounding logging services. The Log Key Service supplies the credential that allows that stream to connect.

## Architecture Overview

The service coordinates configuration, authentication, HTTP transport, connection-failure signaling, deactivation-aware retries, and restart control.

```mermaid
flowchart LR
    ClientRuntime["OpenFrame Client Runtime"] --> LogKeyService["Log Key Service"]
    LogKeyService --> InitialConfig["Initial Configuration Service"]
    LogKeyService --> AgentConfig["Agent Configuration Service"]
    LogKeyService --> Deactivation["Deactivation Service"]
    LogKeyService --> HttpClient["HTTP Client"]
    HttpClient --> TenantApi["Tenant API"]
    LogStream["Log Stream"] -->|"connection failure"| LogKeyService
    LogKeyService --> RestartGate["Restart Gate"]
    RestartGate --> ClientRuntime
```

### Component Roles

| Component | Role in the Log Key Service flow |
|---|---|
| `LogKeyService` | Owns the asynchronous fetch loop, change detection, persistence, and restart trigger. |
| `InitialConfigurationService` | Reads the saved log key, saves a replacement key, and removes the initial enrollment key. |
| `AgentConfigurationService` | Supplies the current agent access token for authenticated API requests. |
| `DeactivationService` | Controls whether backend retry attempts should continue while the device is deactivated. |
| `reqwest::Client` | Sends the authenticated HTTP GET request to the tenant API. |
| `Notify` | Bridges log-stream connection failures to the background fetch loop without polling. |
| `RestartGate` | Drains and requests a coordinated client restart after a new key is persisted. |
| Log stream | Calls `connect_failed` when it cannot establish or maintain a connection. |

## Public API

### `LogKeyService::new`

`new` builds a service with the runtime dependencies and the fixed retry policy. The constructor stores:

- An HTTP client.
- The tenant API base URL.
- An `InitialConfigurationService`.
- An `AgentConfigurationService`.
- A shared `DeactivationService`.
- A `Notify` signal for log-stream connection failures.

The retry timing is initialized to an initial delay of 30 seconds and a maximum delay of 600 seconds. The timing is stored on the instance so the execution path uses one consistent policy.

### `LogKeyService::connect_failed`

`connect_failed` records that a log-stream connection attempt failed by notifying one waiter on the service’s `Notify` instance. The method is intentionally lightweight and does not perform network or file-system work.

A rejected or stale key is documented as one possible cause of a connection failure. The signal therefore causes the service to re-fetch a key rather than assuming that every failure is an authentication failure.

### `LogKeyService::start`

`start` consumes an `Arc<LogKeyService>` and a `RestartGate`, then spawns the service loop on Tokio. When the loop returns, a new key has been saved and the service:

1. Logs that the client is being restarted to use the new key.
2. Calls `drain_and_request` on the restart gate.

Because the method spawns the task, startup is non-blocking for the caller.

## Key Acquisition Flow

The initial branch depends on whether a key is already available.

```mermaid
flowchart TD
    Start["Service starts"] --> HasKey{{"Initial key present?"}}
    HasKey -->|"No"| Fetch["Fetch log key"]
    HasKey -->|"Yes"| RemoveInitial["Clear enrollment key"]
    RemoveInitial --> WaitFailure["Wait for log-stream connection failure"]
    WaitFailure --> Fetch
    Fetch --> Retry["Retry until settled with deactivation awareness"]
    Retry --> Compare["Compare fetched key with saved key"]
    Compare -->|"Different"| Save["Save new log key"]
    Compare -->|"Same"| WaitBackoff["Wait up to 600 seconds"]
    WaitBackoff --> WaitFailure
    Save --> RemoveInitialAfterSave["Clear enrollment key"]
    RemoveInitialAfterSave --> Restart["Request client restart"]
```

### Missing-Key Startup

`is_key_missing` reads the initial configuration and considers the key missing when the configuration contains an empty string. If the configuration lookup fails, the method returns `false`, which avoids treating an unreadable configuration as an affirmative missing-key state.

When the key is missing, `run` logs that it is starting a background fetch immediately. The service then enters the retry and persistence loop.

### Existing-Key Startup

When a non-empty key exists, the service first calls `drop_initial_key`. This removes the enrollment key because a registered device no longer needs to retain it on disk. It then waits for `connect_failed` before fetching again.

This prevents the service from repeatedly replacing a working key during normal operation. A fetch is triggered only when the log stream reports a connection failure.

## Tenant API Request

The fetch operation builds the request URL by appending `/clients/agent/log-key` to the configured base URL. It obtains an access token asynchronously and sends a GET request with a bearer authorization header.

```mermaid
sequenceDiagram
    participant Service as Log Key Service
    participant Config as Agent Configuration Service
    participant API as Tenant API
    participant Parser as Response Parser
    Service->>Config: Request access token
    Config-->>Service: Return agent access token
    Service->>API: GET /clients/agent/log-key with bearer token
    API-->>Service: HTTP response
    alt HTTP status is successful
        Service->>Parser: Decode response JSON
        Parser-->>Service: Log key response
        Service->>Service: Validate non-empty key
    else HTTP status is unsuccessful
        Service->>Service: Read and truncate error body
        Service-->>Service: Return HTTP error
    end
```

### Response Contract

The response is deserialized into a private `LogKeyResponse` structure with one field:

- `key`: the per-tenant log-stream key.

A successful HTTP response with an empty `key` is still rejected. This ensures that an empty credential is never persisted as a valid replacement.

### Error Handling

The fetch operation returns an error when:

- The access token cannot be obtained.
- The HTTP request cannot be sent.
- The server returns a non-success status.
- The response body cannot be decoded as the expected JSON shape.
- The server returns an empty key.

For non-success responses, the service includes the HTTP status and at most 200 characters of the response body in the error. This provides useful diagnostics while limiting potentially large error payloads.

## Retry And Deactivation Behavior

The service delegates retry scheduling to `retry_until_settled`, passing the shared `DeactivationService` and the following timing policy:

| Setting | Value |
|---|---:|
| Initial retry delay | 30 seconds |
| Maximum retry delay | 600 seconds |
| Post-comparison wait | 600 seconds |

This creates two layers of waiting:

1. `retry_until_settled` handles transient failures while fetching the key and incorporates deactivation state.
2. The service loop waits for the maximum delay and then waits for another connection-failure notification when the server continues returning the saved key or saving fails.

The service therefore avoids a tight loop when the backend returns the same key, the configuration cannot be saved, or the stream has not produced another failure signal.

## Persistence And Key Rotation

`store_if_changed` compares the fetched key with the value currently stored in initial configuration.

- If the values match, it returns `Ok(false)` and leaves configuration unchanged.
- If the values differ, it saves the new key, logs success, clears the initial key, and returns `Ok(true)`.
- If reading or saving configuration fails, it returns the configuration error to the caller.

The loop exits only after a changed key has been saved. This is the condition that allows `start` to request a restart.

```mermaid
stateDiagram-v2
    [*] --> WaitingForTrigger
    WaitingForTrigger --> Fetching: Missing key or connection failure
    Fetching --> Comparing: Key fetched
    Fetching --> Fetching: Transient fetch failure
    Comparing --> WaitingForTrigger: Saved key unchanged
    Comparing --> Persisting: Key differs
    Persisting --> RestartRequested: Save succeeds
    Persisting --> WaitingForTrigger: Save fails
    RestartRequested --> [*]
```

### Initial-Key Cleanup

`drop_initial_key` calls `clear_initial_key` and logs a warning if cleanup fails. Cleanup failure does not stop key acquisition or prevent a restart. The initial key is treated as no longer necessary after registration, but failure to remove it is handled as a recoverable cleanup problem.

The cleanup is attempted in two situations:

- Before waiting for a connection failure when an existing log key is present.
- After a replacement log key has been persisted.

## Restart Coordination

The log stream reads its key only when the client starts. Saving a new key is therefore not sufficient to activate it in the current process.

The restart sequence is:

1. The log stream reports a connection failure through `connect_failed`.
2. The service obtains a new key.
3. The service persists the key and removes the initial key.
4. The service loop returns.
5. The spawned task calls `RestartGate::drain_and_request`.
6. The client restarts and the log stream reads the newly saved key during startup.

The restart gate provides coordination with other restart requests, rather than directly terminating or replacing the process from inside the Log Key Service.

## Failure Scenarios

| Scenario | Service behavior |
|---|---|
| No saved log key | Start fetching in the background immediately. |
| Existing key and healthy stream | Remove the initial key, then wait for a connection-failure notification. |
| Stream connection failure | Wake the fetch loop and request a key from the tenant API. |
| Access-token failure | Return the error to the retry mechanism. |
| Network request failure | Retry according to the deactivation-aware policy. |
| Non-success HTTP response | Include status and up to 200 response-body characters in the error, then retry. |
| Empty response key | Reject the response and retry. |
| Same key returned | Do not write configuration or restart immediately. Wait and await another failure signal. |
| Configuration save failure | Log the error, wait, and retry after another failure signal. |
| Initial-key cleanup failure | Log a warning and continue the main flow. |
| New key saved | Exit the worker and request a coordinated client restart. |

## Concurrency Model

The service is designed for Tokio’s asynchronous runtime:

- `start` creates one background task.
- `connect_failed` uses Tokio `Notify` to wake the task without blocking the reporting caller.
- Token acquisition and HTTP requests are asynchronous.
- Retry and backoff delays use Tokio timers.
- The service is shared through `Arc`, allowing the log stream and the background worker to reference the same service instance.

The implementation has one logical fetch loop. The `Notify` signal is used as an event boundary between log-stream failures and key refresh attempts, while the retry helper handles repeated backend failures within a fetch operation.

## Configuration And Security Considerations

The service uses three distinct credential concepts:

- **Initial key**: an enrollment-time credential that is cleared once the device has a usable log key.
- **Agent access token**: the bearer credential used to authenticate the log-key request.
- **Log key**: the per-tenant credential persisted for the log stream.

The implementation does not place the access token or log key in ordinary informational messages. Error logging includes HTTP status and a bounded response body, so operators should still treat backend error bodies as potentially sensitive diagnostic data.

The base URL is supplied by the caller and is combined with the fixed log-key path. URL construction assumes the base URL does not end with a path separator that would create an unwanted double separator.

## Integration Boundaries

The Log Key Service sits between the following client subsystems:

- **Initial configuration**: persistent storage for the log key and initial key.
- **Agent authentication**: access-token retrieval.
- **Log streaming**: connection-failure notification and consumption of the saved key at startup.
- **Deactivation handling**: retry cancellation or suspension policy for backend calls.
- **Client lifecycle**: coordinated restart after key rotation.

It is not responsible for log parsing, source offsets, log rotation, metrics, batching, or NATS publication. Those concerns remain separate so key rotation can be retried independently from log processing.

## Operational Lifecycle

A typical healthy lifecycle is:

1. The client registers and receives or loads its initial configuration.
2. The Log Key Service starts.
3. If no log key exists, it fetches one immediately. Otherwise, it waits for a stream failure.
4. The client’s log stream attempts to connect using the saved key.
5. If the stream rejects the key, it signals `connect_failed`.
6. The service fetches the current tenant key and compares it with the saved value.
7. If the key changed, the service persists it and requests a restart.
8. The restarted client initializes the log stream with the new key.

If the tenant continues returning the same key, the service does not restart unnecessarily. If the backend or local configuration is unavailable, the retry and wait behavior limits repeated work while preserving eventual recovery.

## Testing Focus

The implementation declares a test module in `log_key_service_tests.rs`. Tests for this service should preserve the following behavioral contracts:

- A missing key triggers an immediate fetch path.
- An existing key waits for a connection-failure notification.
- The request uses the configured endpoint and bearer token.
- Non-success responses include bounded error content.
- Empty response keys are rejected.
- An unchanged key does not trigger a restart.
- A changed key is persisted and causes the worker to request a restart.
- Initial-key cleanup failures are warnings rather than fatal service failures.
- Fetch and persistence failures do not create a busy loop.

## Summary

The Log Key Service provides resilient credential rotation for the OpenFrame client’s log stream. It combines event-driven wake-up, authenticated tenant API access, deactivation-aware retry behavior, safe key comparison, persistent storage, cleanup of obsolete enrollment credentials, and coordinated restart handling. Its central invariant is that the client restarts only after a non-empty log key different from the saved value has been successfully persisted.
