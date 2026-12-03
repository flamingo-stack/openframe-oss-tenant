# Remote Access Client

The Remote Access Client module provides the authenticated HTTP boundary used by the OpenFrame client to set a device's remote-access mode override. It translates the device-mode endpoint's settled HTTP responses into a small Rust outcome type and treats authentication, transport, and unrecognized HTTP failures as retryable errors.

The implementation is part of the `openframe_agent_lib` client library consumed by this repository's OpenFrame client. The source of truth is [`remote_access_client.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/clients/remote_access_client.rs).

## Purpose And Scope

Remote Access Client has four responsibilities:

- Construct the device-mode endpoint URL from a configured service base URL.
- Obtain the current access token from `AgentConfigurationService`.
- Send an authenticated `PUT` request containing the requested `RemoteAccessMode`.
- Classify the HTTP response as applied, unsupported, conflicting, or retryable.

It does not persist the selected mode, manage token refresh, subscribe to messages, or implement remote-access policy. Those concerns belong to the surrounding client services and models. The client is deliberately a narrow transport adapter.

## Module Position

Remote Access Client belongs to the Rust `openframe-client-core` client library. The library is published by the OpenFrame OSS Library as the `openframe_agent_lib` Cargo artifact and is consumed at runtime by this repository's OpenFrame client.

The surrounding client tree also contains a Remote Access Mode model and a Remote Access Mode Service. Remote Access Client depends directly on the model and on the agent configuration service at the code level; orchestration and scheduling remain outside this module.

```mermaid
flowchart LR
    Caller["Remote Access Orchestration"] --> Client["Remote Access Client"]
    Client --> Config["Agent Configuration Service"]
    Client --> Mode["Remote Access Mode"]
    Client --> Http["Reqwest HTTP Client"]
    Http --> Endpoint["Device Mode Endpoint"]
    Endpoint --> Client
```

## Core Types And Operations

### Remote Access Client

`RemoteAccessClient` is a clonable client object with three pieces of state:

- `http_client`: a configured `reqwest::Client` used for the request.
- `base_url`: the service origin or base URL to which the endpoint path is appended.
- `config_service`: an `AgentConfigurationService` used to retrieve the access token.

The constructor `RemoteAccessClient::new` stores these dependencies without performing network or configuration I/O. This makes request execution explicit and keeps dependency setup separate from the operation itself.

### Device Mode Outcome

`DeviceModeOutcome` represents responses that the backend has settled, even when the requested override was not applied:

| Outcome | Backend response classification | Meaning |
| --- | --- | --- |
| `Applied` | Any successful HTTP status | The device-mode request was accepted as successful. |
| `NotSupported` | `404 Not Found` | The backend does not expose or support this device-mode operation. |
| `OverrideExists` | `409 Conflict` | A conflicting device-mode override already exists. |

The enum is `Copy`, `Clone`, `Eq`, and `PartialEq`, so callers can compare and pass outcomes without ownership complexity.

### Set Device Mode

`RemoteAccessClient::set_device_mode(mode)` is asynchronous and returns `Result<DeviceModeOutcome>`.

Its behavior is:

1. Append `/clients/api/v1/remote-access/device-mode` to `base_url`.
2. Request an access token from `AgentConfigurationService`.
3. Send an HTTP `PUT` request with an `Authorization` header using the `Bearer` scheme.
4. Serialize the requested mode as a JSON object with a `mode` property.
5. Classify the response status.
6. Return a settled `DeviceModeOutcome`, or return an error for a condition worth retrying.

The method's documented retry contract is important: an `Err` means that the caller may retry the call. A settled outcome is not converted into an error merely because it represents `NotSupported` or `OverrideExists`.

## HTTP Contract

The module defines the endpoint path as the private constant `/clients/api/v1/remote-access/device-mode`. The complete URL is formed by direct concatenation of `base_url` and this path, so the caller is responsible for providing a compatible base URL.

### Request

The request has the following shape:

- Method: `PUT`
- Path: `/clients/api/v1/remote-access/device-mode`
- Header: `Authorization: Bearer <access-token>`
- Body: JSON containing the requested mode

```json
{
  "mode": "<serialized remote access mode>"
}
```

The exact wire value is supplied by the `RemoteAccessMode` model's serialization implementation. This module does not transform or validate the mode before serialization.

### Response Classification

The private `classify` function applies the following precedence:

```mermaid
flowchart TD
    Start["HTTP Response"] --> Success{"Successful status?"}
    Success -->|"Yes"| Applied["Applied"]
    Success -->|"No"| Missing{"Status is 404?"}
    Missing -->|"Yes"| Unsupported["Not Supported"]
    Missing -->|"No"| Conflict{"Status is 409?"}
    Conflict -->|"Yes"| Existing["Override Exists"]
    Conflict -->|"No"| Retry["Return Error, Caller May Retry"]
```

Successful means any status for which `StatusCode::is_success()` returns true, rather than one specific success code. `404 Not Found` and `409 Conflict` are explicitly settled outcomes. Every other status is treated as retryable and results in an error containing the HTTP status and response body when the body can be read.

## Request Flow

The following sequence shows the complete operation and the boundary between configuration, transport, and response interpretation.

```mermaid
sequenceDiagram
    participant Caller as Orchestrator
    participant Client as Remote Access Client
    participant Config as Agent Configuration Service
    participant Server as Device Mode Endpoint
    Caller->>Client: set_device_mode(mode)
    Client->>Config: get_access_token()
    Config-->>Client: access token or error
    Client->>Server: PUT device-mode with bearer token and JSON mode
    Server-->>Client: HTTP status and optional body
    Client->>Client: classify status
    Client-->>Caller: DeviceModeOutcome or retryable error
```

If token retrieval fails, the method adds the context `Failed to get access token from configuration service` and returns the error. If the HTTP request cannot be sent, it adds the context `Failed to call the device-mode endpoint`. For an unclassified status, it reads the response body when possible and reports `HTTP <status> - <body>`.

## Error And Retry Semantics

There are three broad failure categories:

### Configuration Failure

The access token is fetched before the request is created. Any failure from `get_access_token` is returned with contextual information. No device-mode request is sent in this case.

### Transport Failure

Failures from `reqwest` while sending the request are returned with endpoint-call context. These include failures that prevent a response from being received.

### Unclassified HTTP Status

Statuses other than successful statuses, `404`, and `409` are errors. The response body is read opportunistically; failure to read it does not replace the original status error because an empty body is accepted as a fallback.

Callers should therefore retry errors according to their broader scheduling and backoff policy, while handling `DeviceModeOutcome` as a completed protocol exchange. The module itself does not implement retries, delays, deduplication, or idempotency guards.

## Dependency Relationships

### Agent Configuration Service

The client requires `AgentConfigurationService` to obtain an access token for every invocation. Token caching, persistence, refresh, and corruption handling are outside this module. Fetching the token per operation ensures that the request uses the configuration service's current token state.

### Remote Access Mode Model

`RemoteAccessMode` is the domain value supplied to `set_device_mode`. Remote Access Client passes it to `serde_json::json!`, leaving wire-name conversion to the model's serialization behavior.

### Reqwest And HTTP Status

`reqwest::Client` performs the request and `reqwest::StatusCode` supplies the status predicates used by the classifier. The client does not configure a new HTTP client internally; it uses the instance injected through `new`, allowing TLS, proxy, timeout, and connection settings to be established by the caller.

## Lifecycle And Ownership

`RemoteAccessClient` owns its URL string and cloned request/configuration handles. Construction is synchronous and side-effect free. Each call to `set_device_mode` is asynchronous and independent from the previous call from this module's perspective.

The type is `Clone`, which allows surrounding services to retain or pass a client handle where their orchestration model requires it. Cloning does not change the endpoint contract or create a separate policy state.

## Operational Considerations

- Ensure `base_url` is configured with the expected scheme and host before constructing the client.
- Ensure the injected HTTP client has the TLS, proxy, timeout, and certificate settings required by the deployment.
- Treat `NotSupported` as a capability result, not as a transport failure.
- Treat `OverrideExists` as a settled conflict result; whether it is actionable is determined by the caller's policy.
- Log or surface returned errors with care because unclassified response bodies are included in the error text.
- Do not assume that only one success status is accepted; all HTTP 2xx statuses settle as `Applied`.

## Testing Surface

The source file declares a dedicated test module through `remote_access_client_tests.rs`. The visible production implementation makes the principal test boundaries clear:

- URL construction and the fixed device-mode path.
- Bearer authorization and JSON request formation.
- Access-token retrieval failures.
- Successful status classification.
- `404` classification as `NotSupported`.
- `409` classification as `OverrideExists`.
- Other statuses becoming errors with response details.
- Request transport failures becoming contextual errors.

The classifier is private, so behavior is best verified through the public `set_device_mode` operation rather than by treating status classification as a public API.

## Summary

Remote Access Client is a focused, asynchronous adapter for the device remote-access mode endpoint. It combines a caller-provided HTTP client with the current agent access token, sends the requested mode, and exposes a stable outcome contract for applied, unsupported, and conflicting responses. All configuration, transport, and unrecognized-status failures remain errors so higher-level OpenFrame client services can decide when and how to retry.
