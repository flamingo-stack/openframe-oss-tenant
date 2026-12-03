# Remote Access Client

The Remote Access Client module is the HTTP adapter that applies a device-specific remote-access mode override. It belongs to the OpenFrame client runtime and is implemented in the `openframe_agent_lib` artifact consumed by OpenFrame OSS Tenant.

The module has a deliberately small responsibility: obtain the agent access token, send the requested [`RemoteAccessMode`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/models/remote_access_mode.rs) to the backend, and convert the HTTP response into a stable `DeviceModeOutcome`. Transport failures and non-settling HTTP statuses are returned as errors so the caller can retry them.

## Source And Ownership

The implementation is supplied by OpenFrame OSS Library and runs as part of the OpenFrame client in this repository.

- **Artifact:** `openframe_agent_lib`
- **Pinned upstream version:** `v0.0.5`
- **Implementation:** [`remote_access_client.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/clients/remote_access_client.rs)
- **Endpoint path:** `/clients/api/v1/remote-access/device-mode`
- **HTTP method:** `PUT`
- **Authentication:** bearer access token supplied by `AgentConfigurationService`

## Responsibilities

The Remote Access Client performs four operations:

1. Construct the device-mode URL by concatenating the configured base URL with the fixed endpoint path.
2. Retrieve the current access token from `AgentConfigurationService`.
3. Send the requested mode as a JSON object in an authenticated `PUT` request.
4. Classify the HTTP status as an applied change, an unsupported capability, an existing override, or a retryable failure.

It does not select the device mode, persist configuration, refresh tokens, or implement retry scheduling. Those concerns remain with the caller and the surrounding client services.

## Architecture Overview

The module sits between higher-level client services and the remote OpenFrame API. Its collaborators are injected into `RemoteAccessClient`, which keeps HTTP construction and response classification independent from configuration storage and service orchestration.

```mermaid
flowchart LR
    Caller["Client Service"] -->|"set_device_mode(mode)"| RemoteAccessClient["RemoteAccessClient"]
    RemoteAccessClient -->|"get_access_token()"| ConfigService["AgentConfigurationService"]
    ConfigService -->|"Bearer token"| RemoteAccessClient
    RemoteAccessClient -->|"PUT /clients/api/v1/remote-access/device-mode"| Backend["OpenFrame API"]
    Backend -->|"HTTP status"| RemoteAccessClient
    RemoteAccessClient -->|"DeviceModeOutcome or error"| Caller
```

## Core Types

### `RemoteAccessClient`

`RemoteAccessClient` is a cloneable client object with three fields:

| Field | Type | Role |
| --- | --- | --- |
| `http_client` | `reqwest::Client` | Sends the HTTP request. |
| `base_url` | `String` | Supplies the API origin or configured service base URL. |
| `config_service` | `AgentConfigurationService` | Provides the access token used for authentication. |

The type does not expose the endpoint path as configuration. The path is a module constant, which ensures all calls use the same backend route.

### `DeviceModeOutcome`

`DeviceModeOutcome` is a copyable, comparable result enum describing statuses that settle the request:

| Variant | Meaning | Caller Action |
| --- | --- | --- |
| `Applied` | The backend returned any successful HTTP status. | Treat the override as applied. |
| `NotSupported` | The backend returned `404 Not Found`. | Treat the capability as unavailable on that backend. |
| `OverrideExists` | The backend returned `409 Conflict`. | Treat the request as settled with an existing override. |

The enum intentionally does not represent transport failures or other HTTP failures. Those cases use `anyhow::Result` errors.

### `RemoteAccessMode`

The requested mode is supplied by the `RemoteAccessMode` model. The client serializes it inside a JSON object with a single `mode` property. The model's wire representation is therefore responsible for the value placed in the request body; this module only transports it.

## Public API

### `new`

```rust
pub fn new(
    http_client: reqwest::Client,
    base_url: String,
    config_service: AgentConfigurationService,
) -> Self
```

The constructor stores the injected HTTP client, base URL, and configuration service without performing I/O. Token retrieval and network activity begin only when `set_device_mode` is called.

### `set_device_mode`

```rust
pub async fn set_device_mode(
    &self,
    mode: RemoteAccessMode,
) -> anyhow::Result<DeviceModeOutcome>
```

`set_device_mode` is asynchronous and follows this order:

1. Build the URL from `base_url` and `DEVICE_MODE_PATH`.
2. Await `config_service.get_access_token()`.
3. Add an `Authorization` header in the form `Bearer <token>`.
4. Encode the request body as `{ "mode": <serialized mode> }`.
5. Send the `PUT` request.
6. Classify the response status.
7. If the status does not settle the call, read the response body and return an error containing the HTTP status and body text.

The method's documented retry contract is important: an `Err` means the call is worth retrying. A successful result, including `NotSupported` and `OverrideExists`, is a settled outcome rather than a transient failure.

## Request Contract

For a configured base URL of `https://service.example`, the client targets the following route. The host is illustrative; the module itself receives the base URL from its caller.

```text
PUT /clients/api/v1/remote-access/device-mode
Authorization: Bearer <access token>
Content-Type: application/json

{"mode": <serialized remote access mode>}
```

The implementation delegates JSON serialization to `reqwest` and `serde_json`. It does not manually validate the mode, add query parameters, or attach additional request metadata.

## Response Classification

The private `classify` function maps response statuses as follows:

```mermaid
flowchart TD
    Response["HTTP response"] --> Success{{"2xx success?"}}
    Success -->|"Yes"| Applied["Applied"]
    Success -->|"No"| Missing{{"404 Not Found?"}}
    Missing -->|"Yes"| Unsupported["NotSupported"]
    Missing -->|"No"| Conflict{{"409 Conflict?"}}
    Conflict -->|"Yes"| Existing["OverrideExists"]
    Conflict -->|"No"| Retryable["Return error for retry"]
```

The classification rules are intentionally narrow:

- Any status for which `StatusCode::is_success()` is true settles as `Applied`.
- `404 Not Found` settles as `NotSupported`.
- `409 Conflict` settles as `OverrideExists`.
- Every other status returns `None` from classification and is converted into an error after the response body is read.

Consequently, authentication failures, authorization failures, rate limits, server errors, redirects that are not handled as successful responses, and other unexpected statuses are not silently converted into an outcome.

## End-To-End Flow

```mermaid
sequenceDiagram
    participant Caller as Client Service
    participant Client as RemoteAccessClient
    participant Config as AgentConfigurationService
    participant Api as OpenFrame API

    Caller->>Client: set_device_mode(mode)
    Client->>Config: get_access_token()
    Config-->>Client: access token or error
    alt token retrieval fails
        Client-->>Caller: Err with configuration context
    else token retrieved
        Client->>Api: PUT device-mode with bearer token and JSON mode
        Api-->>Client: HTTP response
        alt successful status
            Client-->>Caller: Applied
        else 404 Not Found
            Client-->>Caller: NotSupported
        else 409 Conflict
            Client-->>Caller: OverrideExists
        else any other status
            Client->>Api: Read response body
            Client-->>Caller: Err with status and body
        end
    end
```

## Error And Retry Semantics

There are three error boundaries:

### Access Token Retrieval

If `get_access_token` fails, the client adds the context `Failed to get access token from configuration service` and returns the resulting error. No HTTP request is attempted.

### Request Transport

If the `reqwest` request cannot be sent or awaited, the client adds the context `Failed to call the device-mode endpoint` and returns the resulting error. This includes failures represented by the HTTP client's request future.

### Unsettled HTTP Status

If the response status is not successful, `404`, or `409`, the client attempts to read the response body. It then returns an error formatted with the status and body. If the body cannot be read, the body portion falls back to an empty string.

Callers should retry only errors, not settled `DeviceModeOutcome` values. The module does not impose a backoff, retry count, or idempotency policy.

## Integration Boundaries

The Remote Access Client depends on these surrounding OpenFrame client concerns:

- **Agent configuration:** `AgentConfigurationService` supplies the access token. Token persistence, refresh, and credential recovery are outside this module.
- **Remote-access model:** `RemoteAccessMode` supplies the domain value serialized into the request.
- **HTTP transport:** `reqwest::Client` controls connection behavior, TLS, proxy handling, and lower-level request execution.
- **Backend endpoint:** The OpenFrame API owns device-mode validation and override semantics. The client only interprets the documented status categories.
- **Caller retry loop:** A higher-level service must decide when and how to retry an `Err`.

## Operational Considerations

- The base URL must already be normalized for concatenation with the fixed path. The module does not add or remove a trailing slash.
- The access token is read for each call rather than cached in `RemoteAccessClient`.
- The client does not log the token or request body.
- The full response body for an unexpected status is included in the returned error when it can be read. Callers should apply their normal error logging and redaction policies.
- A `404` is not treated as a failed network operation. It is an explicit `NotSupported` outcome.
- A `409` is not retried by this module. It is represented as `OverrideExists`.

## Testing Surface

The source file includes a dedicated test module through `remote_access_client_tests.rs`. The implementation's most important test cases are the status-classification boundaries and the error paths:

- Any successful status produces `DeviceModeOutcome::Applied`.
- `404 Not Found` produces `DeviceModeOutcome::NotSupported`.
- `409 Conflict` produces `DeviceModeOutcome::OverrideExists`.
- Other statuses produce an error containing the status and available response body.
- Token retrieval failure prevents the request from being sent and preserves configuration context.
- Request transport failure preserves endpoint-call context.

## Summary

Remote Access Client is a focused, asynchronous HTTP boundary for device remote-access overrides. Its stable outcome enum separates settled backend decisions from retryable failures, while injected configuration and transport collaborators keep authentication and network policy outside the module. The result is a small client that can be composed into the broader OpenFrame client lifecycle without duplicating token management, mode modeling, or retry orchestration.
