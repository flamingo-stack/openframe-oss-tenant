# Remote Access Client

The Remote Access Client module provides the authenticated HTTP operation used by the OpenFrame client to set a device's remote-access mode override. It is implemented in the `openframe_agent_lib` client library and consumed at runtime by this repository's OpenFrame client application.

The module is intentionally small and focused: it obtains the agent access token, sends a `PUT` request to the backend device-mode endpoint, and converts the backend response into a stable `DeviceModeOutcome`. It does not perform retry scheduling itself. Instead, unexpected transport or HTTP responses are returned as errors so the caller can decide whether and when to retry.

> **Source:** [Remote Access Client implementation](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/clients/remote_access_client.rs) in OpenFrame OSS Library.

## Purpose and Responsibilities

Remote Access Client has four responsibilities:

1. Hold the HTTP client, service base URL, and agent configuration service required for a request.
2. Retrieve the current bearer access token from `AgentConfigurationService`.
3. Submit the requested `RemoteAccessMode` to the device-mode API.
4. Classify response statuses into applied, unsupported, or conflicting outcomes, while preserving retryable failures as errors.

The module does not own remote-access policy, persist the selected mode, or start a remote-access session. Those concerns belong to surrounding client services and listeners, including the remote-access mode service and the remote-access message listener represented elsewhere in the client module tree.

## Module Position

Remote Access Client is a child of the OpenFrame client core. Its immediate implementation dependencies are:

- `RemoteAccessMode`, which supplies the mode value serialized into the request body.
- `AgentConfigurationService`, which supplies the access token.
- `reqwest::Client`, which executes the HTTP request.
- `anyhow`, which adds context and represents retryable failures.
- `serde_json`, which constructs the JSON request payload.

The client library is delivered as the `openframe_agent_lib` Cargo artifact. In this repository, it is consumed by the OpenFrame client runtime rather than implemented as a separate service.

## Architecture Overview

```mermaid
flowchart LR
    Caller["Remote Access Caller"] --> Client["RemoteAccessClient"]
    Client --> Config["AgentConfigurationService"]
    Config --> Token["Bearer Access Token"]
    Client --> Http["Reqwest HTTP Client"]
    Http --> Endpoint["Device Mode Endpoint"]
    Endpoint --> Result["DeviceModeOutcome or Error"]
    Mode["RemoteAccessMode"] --> Client
```

`RemoteAccessClient` is the adapter between client-side mode requests and the server API. The caller provides a `RemoteAccessMode`; the configuration service provides credentials; and the HTTP client carries the authenticated request to the backend.

## Core Types

### `RemoteAccessClient`

`RemoteAccessClient` is a clonable request client with three fields:

| Field | Role |
| --- | --- |
| `http_client: reqwest::Client` | Sends the HTTP request. |
| `base_url: String` | Identifies the backend host or service root. |
| `config_service: AgentConfigurationService` | Provides the current access token. |

The type does not expose the endpoint path as configuration. The path is fixed by the module as `/clients/api/v1/remote-access/device-mode` and is appended to `base_url` for every operation.

### `DeviceModeOutcome`

`DeviceModeOutcome` is the normalized result for statuses that settle a device-mode request:

| Variant | Meaning |
| --- | --- |
| `Applied` | The server returned any success status, indicating that the requested mode was accepted. |
| `NotSupported` | The server returned `404 Not Found`, indicating that the endpoint or capability is not available in the target environment. |
| `OverrideExists` | The server returned `409 Conflict`, indicating that an existing override prevented the requested change. |

The enum is `Debug`, `Clone`, `Copy`, `PartialEq`, and `Eq`, which makes it suitable for logging, branching, and assertions without transferring ownership of the outcome.

## Construction

### `new`

```rust
pub fn new(
    http_client: reqwest::Client,
    base_url: String,
    config_service: AgentConfigurationService,
) -> RemoteAccessClient
```

The constructor stores the supplied dependencies without performing I/O. In particular, it does not validate the base URL or request an access token. Those operations occur only when `set_device_mode` is called.

A typical construction flow is therefore:

1. Build or obtain the shared `reqwest::Client`.
2. Determine the backend base URL from client configuration.
3. Provide the `AgentConfigurationService` used by the running agent.
4. Construct `RemoteAccessClient` and retain it in the service that coordinates remote-access mode changes.

## Setting the Device Mode

### `set_device_mode`

```rust
pub async fn set_device_mode(
    &self,
    mode: RemoteAccessMode,
) -> anyhow::Result<DeviceModeOutcome>
```

The method performs the following sequence:

1. Concatenate the configured base URL with `/clients/api/v1/remote-access/device-mode`.
2. Asynchronously request an access token from `AgentConfigurationService`.
3. Add the token as an HTTP `Authorization` header using the `Bearer` scheme.
4. Encode the requested mode as a JSON object with a `mode` property.
5. Send the request with HTTP `PUT`.
6. Classify the response status.
7. Return a `DeviceModeOutcome` for settling statuses or return an error for failures that remain retryable.

The request body has the following logical shape, where the value is the serialized representation of the supplied `RemoteAccessMode`:

```json
{
  "mode": "<serialized remote access mode>"
}
```

The exact wire value is owned by `RemoteAccessMode` serialization and its `wire_name` and `from_wire_name` behavior. Remote Access Client does not translate or validate that value itself.

### Request Flow

```mermaid
sequenceDiagram
    participant Caller as Remote Access Caller
    participant Client as RemoteAccessClient
    participant Config as AgentConfigurationService
    participant Server as Device Mode API
    Caller->>Client: set_device_mode(mode)
    Client->>Config: get_access_token()
    Config-->>Client: access token or error
    Client->>Server: PUT device-mode with bearer token and JSON mode
    Server-->>Client: HTTP response
    Client->>Client: classify status
    Client-->>Caller: DeviceModeOutcome or error
```

## HTTP Contract

The implementation uses this fixed endpoint path:

```text
PUT /clients/api/v1/remote-access/device-mode
```

The complete URL is formed as `base_url` followed by the fixed path. The method sends:

- An `Authorization` header formatted as `Bearer <token>`.
- A JSON body containing the requested mode under the `mode` key.

The client does not explicitly add a content-type header. The `reqwest` JSON request builder supplies the appropriate JSON request behavior.

## Response Classification

The private status classifier maps responses as follows:

```mermaid
flowchart TD
    Start["Receive HTTP status"] --> Success{"Success status?"}
    Success -->|"Yes"| Applied["Return Applied"]
    Success -->|"No"| Missing{"404 Not Found?"}
    Missing -->|"Yes"| Unsupported["Return NotSupported"]
    Missing -->|"No"| Conflict{"409 Conflict?"}
    Conflict -->|"Yes"| Existing["Return OverrideExists"]
    Conflict -->|"No"| Retryable["Read response body and return error"]
```

### Success Responses

Any status for which `StatusCode::is_success()` is true produces `DeviceModeOutcome::Applied`. The implementation therefore treats all successful HTTP statuses uniformly and does not depend on one particular success code.

### `404 Not Found`

`404 Not Found` produces `DeviceModeOutcome::NotSupported`. This allows callers to distinguish an unavailable capability or endpoint from an operational failure that should be retried.

### `409 Conflict`

`409 Conflict` produces `DeviceModeOutcome::OverrideExists`. The server has settled the request with a conflict, so the client does not turn this response into a transport error.

### Other HTTP Statuses

Every other status is considered unsettled by the classifier. The method reads the response body, if available, and returns an error in the form `HTTP <status> - <body>`. This includes client errors and server errors not explicitly classified by the module.

An empty body is permitted in the error path because response-body reading uses a fallback to an empty string when reading fails.

## Error and Retry Semantics

There are two broad error stages:

### Access Token Errors

If `get_access_token()` fails, the method adds the context `Failed to get access token from configuration service` and returns the error. No HTTP request is attempted.

This can represent an unavailable, invalid, or otherwise inaccessible local authentication state. The surrounding service should apply the client application's authentication and refresh policy rather than Remote Access Client attempting to recover credentials itself.

### Transport and Unclassified HTTP Errors

If the request cannot be sent, the method adds the context `Failed to call the device-mode endpoint` and returns the error. If the server responds with a status that `classify` does not settle, the method returns an HTTP error including the response body when it can be read.

The method documentation explicitly defines an `Err` as a call worth retrying. The module does not contain a retry loop, delay, backoff, or maximum-attempt policy. Retrying must be coordinated by the caller, likely alongside the client services responsible for remote-access mode changes and connection health.

## Dependency Interaction

```mermaid
flowchart TD
    ModeService["Remote Access Mode Service"] --> Client["RemoteAccessClient"]
    Listener["Remote Access Message Listener"] --> ModeService
    Client --> Config["AgentConfigurationService"]
    Config --> StoredAuth["Persisted Agent Credentials"]
    Client --> Http["Reqwest Client"]
    Http --> Gateway["OpenFrame Backend"]
    Gateway --> Outcome["Applied, Not Supported, or Conflict"]
    Outcome --> ModeService
```

The module tree identifies a `remote-access-mode-service` and a `listener-remote-access` component alongside this client. Their presence establishes the surrounding integration points: incoming remote-access events can be handled by the listener, while mode changes can be coordinated by the service. The supplied implementation defines the outbound HTTP boundary but does not specify the listener message schema or service scheduling behavior.

## Operational Considerations

- **Base URL:** The caller must provide a usable base URL. The constructor does not normalize trailing slashes, so callers should provide a base URL compatible with direct concatenation to the fixed path.
- **Authentication:** A current access token must be available through `AgentConfigurationService` before the request is sent.
- **Mode serialization:** The backend receives the serialized `RemoteAccessMode`; callers should use supported enum values rather than constructing ad hoc wire strings.
- **Conflict handling:** `OverrideExists` is a deliberate result, not a request transport failure. Callers should apply product policy for an already-existing override.
- **Unsupported deployments:** `NotSupported` allows a caller to disable or skip the feature without treating an absent endpoint as a transient outage.
- **Retries:** Only `Err` results are described as retryable by this module. No retry behavior should be inferred for `NotSupported` or `OverrideExists`.
- **Observability:** The client itself does not emit metrics or logs. Callers should record outcome variants and contextual errors using the broader client logging and metrics facilities.

## Behavioral Summary

| Input or event | Result |
| --- | --- |
| Access token retrieval succeeds and the server returns any 2xx status | `Ok(DeviceModeOutcome::Applied)` |
| Server returns `404 Not Found` | `Ok(DeviceModeOutcome::NotSupported)` |
| Server returns `409 Conflict` | `Ok(DeviceModeOutcome::OverrideExists)` |
| Access token retrieval fails | Contextual `Err` before the request is sent |
| HTTP request cannot be sent | Contextual `Err` |
| Server returns another status | `Err` containing status and response body when available |

## Design Boundaries

Remote Access Client is an API adapter, not a complete remote-access workflow. The following behaviors are intentionally outside its implementation boundary:

- Selecting the requested mode based on policy or feature flags.
- Persisting the selected mode locally.
- Refreshing an expired token.
- Retrying failed calls.
- Listening for remote-access commands.
- Opening or managing an interactive remote-access session.
- Translating backend conflict semantics into user-facing messages.

Keeping these responsibilities outside the adapter allows the HTTP contract and response classification to remain deterministic while higher-level services handle lifecycle, policy, and recovery.

## Testing Focus

The source file includes a dedicated test module at `remote_access_client_tests.rs`. Tests for this module should preserve the following contract:

1. The URL combines the configured base URL with the fixed device-mode path.
2. The request uses `PUT` and includes a bearer token.
3. The JSON payload contains the requested mode.
4. Any successful status maps to `Applied`.
5. `404` maps to `NotSupported`.
6. `409` maps to `OverrideExists`.
7. Other statuses produce errors containing the status and available response body.
8. Token and request failures retain their contextual error messages.

These cases cover the public behavior without coupling callers to the private `classify` function.
