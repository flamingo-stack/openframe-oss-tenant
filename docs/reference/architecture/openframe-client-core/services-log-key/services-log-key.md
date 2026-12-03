# Services Log Key

## Overview

The Services Log Key module manages acquisition and rotation of the per-tenant key used by the OpenFrame client to stream logs. It runs as a background Tokio task after device registration, obtains the key with the agent access token, persists it through the initial-configuration service, removes the no-longer-needed enrollment key, and requests a client restart so the log-stream component can read the new key at startup.

The module is implemented in the upstream `openframe_agent_lib` client library and is executed by this repository's OpenFrame client. The pinned Cargo dependency is `openframe_agent_lib` version `v0.0.5`. The implementation source is [log_key_service.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/log_key_service.rs).

## Module Position

Services Log Key is one of the client services under `openframe-client-core`. It coordinates several existing client capabilities rather than owning transport, token storage, configuration persistence, or log streaming itself.

```mermaid
flowchart LR
    Stream["Log Stream"] -->|"connection failure"| Service["Services Log Key"]
    Service -->|"access token"| AgentConfig["Agent Configuration Service"]
    Service -->|"read and save key"| InitialConfig["Initial Configuration Service"]
    Service -->|"retry policy and deactivation"| Deactivation["Deactivation Service"]
    Service -->|"HTTP GET"| Backend["Agent Backend"]
    Service -->|"restart request"| RestartGate["Restart Gate"]
    RestartGate --> Client["OpenFrame Client"]
```

## Responsibilities

The module has five primary responsibilities:

1. Detect whether a log key is available in initial configuration.
2. Wait for a log-stream connection failure when an existing key needs to be replaced.
3. Fetch a key from the agent backend using the current bearer access token.
4. Save only a changed, non-empty key and discard the initial enrollment key.
5. Restart the client after a new key is persisted, because the log stream reads its key only during startup.

It does not parse log records, rotate log files, publish log batches, or establish the log-stream connection. Those concerns remain with the surrounding logging and streaming services in the client library.

## Core Components

| Component | Role |
|---|---|
| `LogKeyService` | Holds the HTTP client, backend URL, configuration services, deactivation state, retry timing, and connection-failure notification. |
| `new` | Constructs a service with the supplied HTTP client, base URL, configuration services, deactivation service, and default retry timing. |
| `start` | Spawns the asynchronous workflow and requests a restart after the workflow obtains and saves a new key. |
| `connect_failed` | Wakes the workflow after a log-stream connection attempt fails. |
| `run` | Selects the initial-fetch or recovery path, retries backend calls, compares keys, and waits for another failure when the server still returns the saved key. |
| `fetch_log_key` | Calls the backend endpoint and validates the HTTP response and JSON payload. |
| `store_if_changed` | Persists a changed key and returns whether the client must restart. |
| `drop_initial_key` | Clears the enrollment key from persistent configuration after registration or key replacement. |

## Construction And State

`new` stores the injected dependencies and initializes two pieces of local control state:

- `timing` is initialized with a retry delay of 30 seconds and a maximum delay of 600 seconds.
- `connect_failed` is a Tokio `Notify` used to coordinate with the log-stream connection lifecycle.

The service does not cache the fetched key in memory. The initial-configuration service is the source of truth for the saved key, which allows the log stream and the key-fetch workflow to observe the same persisted configuration.

```mermaid
classDiagram
    class LogKeyService {
        +Client http_client
        +String base_url
        +InitialConfigurationService initial_config_service
        +AgentConfigurationService agent_config_service
        +DeactivationService deactivation
        +RetryTiming timing
        +Notify connect_failed
        +new(...)
        +connect_failed()
        +start(RestartGate)
    }
    class InitialConfigurationService {
        +get_log_key()
        +save_log_key(key)
        +clear_initial_key()
    }
    class AgentConfigurationService {
        +get_access_token()
    }
    class DeactivationService {
        +retry state
    }
    LogKeyService --> InitialConfigurationService
    LogKeyService --> AgentConfigurationService
    LogKeyService --> DeactivationService
```

## Startup And Key Acquisition

`start` takes ownership of an `Arc<LogKeyService>` and a `RestartGate`, then creates a Tokio task. The task runs the acquisition workflow and, once that workflow returns, drains pending restart requests and requests a client restart.

The workflow has two entry paths:

- **No saved log key:** it immediately begins background fetching.
- **Saved log key:** it clears the initial enrollment key, then waits for `connect_failed`. This prevents unnecessary replacement requests while the existing key is still usable.

The service therefore supports both first-time configuration and recovery from a rejected or unusable log-stream key.

```mermaid
flowchart TD
    Start["start"] --> Spawn["Spawn background task"]
    Spawn --> Check["Check saved log key"]
    Check -->|"missing"| Fetch["Fetch log key"]
    Check -->|"present"| Clear["Clear initial enrollment key"]
    Clear --> Wait["Wait for stream connection failure"]
    Wait --> Fetch
    Fetch --> Retry["Retry until settled"]
    Retry --> Compare["Compare fetched key with saved key"]
    Compare -->|"changed"| Save["Save new key"]
    Save --> Restart["Request client restart"]
    Compare -->|"unchanged"| Delay["Wait up to 600 seconds"]
    Delay --> Wait
```

## Backend Request

`fetch_log_key` builds the request URL by appending `/clients/agent/log-key` to the configured `base_url`. It obtains an access token from `AgentConfigurationService`, then sends an authenticated HTTP `GET` request with an `Authorization` header in bearer-token form.

A successful response must contain JSON with a non-empty `key` field:

```json
{
  "key": "tenant-log-stream-key"
}
```

The implementation rejects the request when any of the following occurs:

- The token cannot be obtained.
- The HTTP request cannot be sent.
- The response status is not successful.
- The response body cannot be decoded as the expected JSON structure.
- The server returns an empty key.

For an unsuccessful HTTP status, the service includes the status and at most 200 characters of the response body in the error. This bounds diagnostic output while retaining a short server explanation for troubleshooting.

## Retry And Recovery Behavior

Backend calls are wrapped by `retry_until_settled` with the module's retry timing and deactivation service. The configured timing starts at 30 seconds and is capped at 600 seconds. The deactivation service participates in this shared retry policy, so retry behavior can account for client deactivation state rather than continuously polling without coordination.

After a successful fetch:

1. The fetched key is compared with the persisted key.
2. An unchanged key is not written again.
3. The service waits for the maximum retry interval and then waits for another connection-failure notification before trying again.
4. A changed key is persisted and the workflow returns.
5. Returning from the workflow causes `start` to request a client restart.

This design handles a server that continues returning the currently saved key after a connection failure without causing a restart loop or repeated writes.

## Persistence And Key Hygiene

`store_if_changed` reads the current persisted key before writing. It saves the fetched value only when it differs, then calls `drop_initial_key` and reports success to the caller.

`drop_initial_key` removes the initial enrollment key from disk. The implementation treats that key as unnecessary after registration and logs a warning if cleanup fails, but it does not fail the key acquisition workflow solely because cleanup could not be completed.

The service also attempts this cleanup when it starts with an existing log key. This makes cleanup idempotent across normal startup and recovery paths.

## Restart Coordination

The log stream reads its key only when it starts. Saving a new key is therefore insufficient by itself. `start` deliberately couples successful persistence to a restart request through `RestartGate`.

```mermaid
sequenceDiagram
    participant Stream as Log Stream
    participant Service as Services Log Key
    participant Backend as Agent Backend
    participant Config as Initial Configuration
    participant Gate as Restart Gate
    participant Client as OpenFrame Client

    Stream-->>Service: Connection attempt failed
    Service->>Service: Notify waiting workflow
    Service->>Backend: GET /clients/agent/log-key with bearer token
    Backend-->>Service: JSON key
    Service->>Config: Read saved key
    alt Key changed
        Service->>Config: Save new key
        Service->>Config: Clear initial enrollment key
        Service->>Gate: Drain and request restart
        Gate->>Client: Restart client
        Client->>Stream: Start with persisted key
    else Key unchanged
        Service->>Service: Wait for retry interval
        Service->>Stream: Wait for another failure notification
    end
```

## Failure Modes And Observability

The module uses structured tracing at the following points:

- `info`: a missing key starts background fetching.
- `info`: a fetched key is saved.
- `info`: the server still returns the saved key.
- `info`: the client is restarting to use the new key.
- `warn`: clearing the initial enrollment key fails.
- `error`: saving the fetched key fails.

HTTP failures include a bounded response-body excerpt. Empty response keys are rejected explicitly, avoiding persistence of a value that cannot support log streaming.

A failed persistence operation does not terminate the workflow. The service logs the error, waits, and continues the recovery cycle. A failure to clear the enrollment key is also non-fatal. Token acquisition and request failures are delegated to the retry wrapper so transient backend or authentication conditions can settle before the workflow tries again.

## Concurrency Model

The service is designed for one long-lived background task:

- `Arc` permits the task and the log-stream integration to share the service.
- Tokio `Notify` provides event-driven wakeups instead of a tight polling loop.
- `RestartGate` serializes restart intent with other client restart requests.
- Configuration reads and writes are performed through the injected configuration service rather than through a second in-memory copy.

Callers should invoke `connect_failed` whenever the log-stream connection attempt fails for a reason that may be resolved by obtaining a new key. The notification is a wakeup signal, not a durable queue, so the service should be started before the relevant connection-failure lifecycle is relied upon.

## Integration Contract

The surrounding client must provide:

- A configured backend `base_url` whose agent endpoint is reachable.
- An `AgentConfigurationService` capable of returning a current access token.
- An `InitialConfigurationService` capable of reading and atomically persisting the log key.
- A shared `DeactivationService` for retry coordination.
- A `RestartGate` that can request a client restart.
- A log-stream component that reads the persisted key during startup and calls `connect_failed` on failed connection attempts.

The module's direct endpoint contract is limited to `GET /clients/agent/log-key` relative to `base_url`, an authenticated request, and a response containing a non-empty `key` string. No additional routes or response fields are required by the implementation.

## Testing Considerations

Tests for this module should cover:

1. Missing configuration starts a fetch without waiting for a connection failure.
2. An existing key waits until `connect_failed` is notified.
3. The request uses the current bearer access token.
4. Successful JSON with a non-empty key is accepted.
5. Non-success HTTP responses include status and a body excerpt capped at 200 characters.
6. Empty keys are rejected.
7. An unchanged key is not rewritten and does not request a restart.
8. A changed key is saved and causes the workflow to return.
9. The initial enrollment key is cleared after a key is available.
10. Persistence and cleanup errors are logged without silently treating an unsuccessful save as a successful rotation.
11. Retry timing is bounded by the 600-second maximum.
12. Completion requests a restart through `RestartGate`.

The upstream source declares its test module beside the implementation in `log_key_service_tests.rs`; consult the [implementation source](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/log_key_service.rs) for the exact test location and current implementation details.

## Operational Summary

Services Log Key is a small coordination service with an important lifecycle role. It keeps the log stream supplied with a valid tenant-specific key while avoiding needless network traffic, duplicate persistence, and restart churn. Its key invariant is that a restart is requested only after a different, non-empty key has been saved, allowing the next client startup to initialize the log stream with the updated credential.
