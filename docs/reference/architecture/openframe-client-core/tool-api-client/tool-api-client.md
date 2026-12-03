# Tool Api Client

The Tool Api Client module is the authenticated HTTP adapter used by the OpenFrame client to retrieve tool assets from the Tool API. It combines a shared `reqwest` HTTP client, a configured API base URL, and the agent configuration service that supplies the current access token.

The module is implemented in the upstream OpenFrame OSS Library and is consumed by the client runtime in this repository. Its source is available in [`tool_api_client.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/clients/tool_api_client.rs).

## Purpose and Scope

Tool Api Client has one focused responsibility: download the binary or textual contents of an asset belonging to a tool agent. It does not install, validate, persist, or execute the returned asset. Those concerns remain with the surrounding client services that request the asset and process the returned bytes.

The client provides:

- `ToolApiClient`, a cloneable request adapter.
- `new`, which injects the HTTP client, API base URL, and agent configuration service.
- `get_tool_asset`, which obtains an access token, sends an authenticated `GET` request, validates the HTTP response, and returns the response body as `bytes::Bytes`.

## Position in the Client Architecture

Tool Api Client sits between higher-level tool-management workflows and the remote Tool API. The caller supplies a tool identifier and an asset path. Authentication is delegated to the agent configuration service, while transport is delegated to the injected HTTP client.

```mermaid
flowchart LR
    Workflow["Tool workflow"] --> Client["Tool Api Client"]
    Client --> Config["Agent configuration service"]
    Config --> Token["Access token"]
    Client --> Http["Reqwest HTTP client"]
    Http --> Api["Tool API"]
    Api --> Asset["Tool asset bytes"]
    Asset --> Workflow
```

The module is part of the Rust client library artifact `openframe_agent_lib`, which this repository consumes at version `v0.0.5`. The implementation source belongs to the OpenFrame OSS Library rather than this repository, but the client runtime assembles and uses it as part of the OpenFrame client application.

## Components

### Tool Api Client

`ToolApiClient` stores three dependencies:

| Field | Type | Responsibility |
| --- | --- | --- |
| `http_client` | `reqwest::Client` | Creates and sends HTTP requests. |
| `base_url` | `String` | Identifies the Tool API origin or configured service base. |
| `config_service` | `AgentConfigurationService` | Provides the current agent access token. |

The struct derives `Clone`, allowing the adapter to be copied into asynchronous tasks or other client components when the underlying dependencies support cloning.

### Constructor

```rust
pub fn new(
    http_client: Client,
    base_url: String,
    config_service: AgentConfigurationService,
) -> Self
```

`new` performs dependency injection only. It does not make a network request, retrieve a token, or validate the base URL. Configuration and URL validity are therefore observed when `get_tool_asset` is called.

### Asset Retrieval

```rust
pub async fn get_tool_asset(
    &self,
    tool_id: String,
    asset_path: String,
) -> Result<bytes::Bytes>
```

The method constructs the request URL using the following shape:

```text
{base_url}/tools/agent/{tool_id}{asset_path}
```

It then retrieves an access token from `AgentConfigurationService`, adds it as a bearer token, performs an HTTP `GET`, and returns the successful response body without decoding or transforming it.

## Request Flow

The request path is deliberately small and sequential. Token acquisition completes before the HTTP request is sent, so a missing or unavailable token prevents an unauthenticated request from being attempted.

```mermaid
sequenceDiagram
    participant Caller as Tool workflow
    participant Client as Tool Api Client
    participant Config as Agent configuration service
    participant API as Tool API

    Caller->>Client: get_tool_asset(tool_id, asset_path)
    Client->>Client: Build asset URL
    Client->>Config: get_access_token()
    Config-->>Client: Access token or error
    Client->>API: GET asset with Bearer authorization
    API-->>Client: HTTP response
    alt Successful status
        Client->>Client: Read response bytes
        Client-->>Caller: bytes::Bytes
    else Unsuccessful status
        Client->>Client: Read response text
        Client-->>Caller: Error with status and body
    end
```

## URL Construction

The implementation uses direct string formatting:

```rust
let url = format!("{}/tools/agent/{}{}", self.base_url, tool_id, asset_path);
```

This has several operational implications:

- `base_url` should be configured without an unintended trailing slash, otherwise the generated URL may contain a double slash before `tools`.
- `asset_path` is expected to contain the path suffix required by the Tool API. Callers should provide the slash placement expected by the endpoint because the method concatenates it directly after `tool_id`.
- `tool_id` and `asset_path` are not URL-encoded by this method. Inputs containing reserved URL characters must be normalized or encoded by the caller or by the layer that obtains them.
- The endpoint path is fixed to `/tools/agent/` followed by the tool identifier and asset path.

## Authentication and Security

Authentication is applied per request:

```text
Authorization: Bearer {access_token}
```

The access token comes from `AgentConfigurationService::get_access_token`. Tool Api Client does not create, refresh, cache, redact, or persist tokens. Token lifecycle behavior belongs to the configuration and authentication services surrounding this module.

Because the request URL and authorization header are assembled at runtime, implementations embedding this client should ensure that:

- the configured base URL uses the intended HTTPS endpoint in production;
- access tokens are not written to request logs or error messages;
- tool identifiers and asset paths originate from trusted, validated inputs;
- response bodies are treated according to the asset type and trust boundary of the consuming workflow.

## Response Handling

The method distinguishes responses by HTTP status:

1. A successful status causes the response body to be read with `response.bytes()`.
2. The resulting `bytes::Bytes` value is returned unchanged.
3. A non-success status causes the response body to be read as text.
4. The method returns an error containing the status and response text.

The method does not inspect content type, content length, filename, checksum, or asset format. It also does not stream incrementally; the complete response body is materialized before the caller receives it.

```mermaid
flowchart TD
    Start["Start asset request"] --> Token["Retrieve access token"]
    Token -->|"Token available"| Build["Build asset URL"]
    Token -->|"Token unavailable"| TokenError["Return contextual error"]
    Build --> Send["Send authenticated GET"]
    Send --> Status{""HTTP success?""}
    Status -->|"Yes"| ReadBytes["Read response bytes"]
    ReadBytes --> ReturnBytes["Return bytes::Bytes"]
    Status -->|"No"| ReadText["Read response text"]
    ReadText --> ReturnHttpError["Return status and body error"]
```

## Error Semantics

Errors use `anyhow::Result`, allowing the client to attach context while preserving failures from the underlying asynchronous operations.

| Failure point | Behavior |
| --- | --- |
| Access-token retrieval fails | Returns `Failed to get access token from configuration service` with the underlying cause. |
| HTTP request fails before a response is received | Returns `Failed to get tool asset from tool API` with the underlying cause. |
| Tool API returns a non-success status | Reads the body and returns an error containing the status and body. |
| Successful response body cannot be read | Propagates the body-reading error. |

A non-success HTTP response is not returned as an empty byte sequence and is not converted into a domain-specific asset error. Callers should handle the `Result` explicitly before attempting to install or consume the asset.

## Integration Boundaries

Tool Api Client depends directly on two injected collaborators:

- **Agent configuration service:** supplies the access token used for the request. It is the authentication boundary.
- **Reqwest client:** owns HTTP transport behavior such as connection management, TLS configuration, proxy behavior, and request execution.

The module does not directly depend on a repository, database, message broker, filesystem, package manager, or operating-system adapter. This separation lets higher-level tool installation and update workflows decide what to do with the returned bytes.

```mermaid
flowchart TD
    Caller["Tool installation or update workflow"] -->|"tool_id and asset_path"| ToolClient["Tool Api Client"]
    ToolClient -->|"get_access_token"| AgentConfig["Agent configuration service"]
    AgentConfig -->|"Bearer token"| ToolClient
    ToolClient -->|"Authenticated GET"| ToolApi["Tool API endpoint"]
    ToolApi -->|"Raw response body"| ToolClient
    ToolClient -->|"bytes::Bytes or error"| Caller
    Caller --> Consumer["Asset validation, storage, or execution layer"]
```

## Operational Considerations

### Memory Use

Because successful responses are read using `response.bytes()`, the full asset is held in memory. Large tool assets should be bounded or otherwise managed by the caller and the surrounding download workflow. Tool Api Client itself does not impose an explicit size limit.

### Retry Behavior

No retry loop, backoff, or status-specific retry policy is implemented in this module. If retries are required, they must be supplied by the injected HTTP client configuration or by a higher-level service that invokes `get_tool_asset`.

### Observability

The module does not emit logs or metrics in the shown implementation. Callers that need request timing, asset-size metrics, or failure counters should instrument the surrounding workflow or configure the HTTP client accordingly. Care must be taken not to record bearer tokens or sensitive response content.

### Cancellation

The method is asynchronous and awaits both token retrieval and the HTTP request. Normal Rust future cancellation can stop the operation while it is waiting, subject to the behavior of the underlying configuration service and HTTP client.

## Usage Pattern

A higher-level workflow should treat the result as an opaque asset payload until it has performed the checks appropriate for that tool:

```rust
let client = ToolApiClient::new(http_client, tool_api_base_url, config_service);
let asset = client
    .get_tool_asset(tool_id, asset_path)
    .await?;

// Validate and persist or process `asset` in the owning workflow.
```

The example intentionally leaves validation and persistence outside Tool Api Client. Keeping those actions in the owning workflow prevents this transport adapter from making assumptions about asset formats, installation targets, or platform-specific behavior.

## Summary

Tool Api Client is a narrow, authenticated asset-download boundary for the OpenFrame client. It receives its transport and configuration dependencies through `new`, obtains a bearer token for each request, targets `/tools/agent/{tool_id}{asset_path}`, returns successful bodies as `bytes::Bytes`, and exposes contextual errors for authentication, transport, response-status, and body-reading failures. Installation, validation, retries, persistence, and execution remain responsibilities of the surrounding client services.
