# Tool Api Client

The Tool Api Client module provides the OpenFrame client with a small authenticated HTTP adapter for retrieving tool assets. It combines a reusable Reqwest HTTP client, a configured tool API base URL, and the Agent Configuration Service that supplies the current access token.

The implementation is part of the `openframe_agent_lib` client library consumed by the OpenFrame client. The source file is maintained in [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/clients/tool_api_client.rs).

## Purpose and Scope

Tool Api Client is responsible for one focused operation:

- Constructing a tool-asset URL from a configured base URL, a tool identifier, and an asset path.
- Obtaining an access token from the Agent Configuration Service.
- Sending an authenticated HTTP `GET` request to the tool API.
- Returning successful response content as raw byte data.
- Converting token, transport, response-reading, and non-success HTTP conditions into contextual errors.

The module does not install, execute, validate, or persist tool assets. Those responsibilities belong to the surrounding OpenFrame client services and platform tooling.

## Architecture Overview

`ToolApiClient` is an edge adapter between client-side tool workflows and the remote tool API. Its dependencies are injected at construction time, which keeps HTTP transport and credential retrieval outside the module's own lifecycle management.

```mermaid
flowchart LR
    Workflow["OpenFrame Client Tool Workflow"] --> Client["Tool Api Client"]
    Client --> Config["Agent Configuration Service"]
    Config --> Token["Access Token"]
    Client --> Http["Reqwest HTTP Client"]
    Http --> Api["Tool API"]
    Api --> Asset["Tool Asset Bytes"]
    Asset --> Client
```

### Main Components

| Component | Responsibility |
| --- | --- |
| `ToolApiClient` | Stores the HTTP client, API base URL, and configuration service used for asset retrieval. |
| `new` | Creates a `ToolApiClient` from injected dependencies. |
| `get_tool_asset` | Builds the request URL, obtains a bearer token, performs the request, validates the status, and returns the response body. |
| `AgentConfigurationService` | Supplies the access token used for authorization. |
| Reqwest `Client` | Performs the asynchronous HTTP request. |

## Data Flow

The asset retrieval path is sequential and asynchronous. Token acquisition occurs before the HTTP request, so the remote API is not contacted when the configuration service cannot provide a token.

```mermaid
sequenceDiagram
    participant Caller as Tool Workflow
    participant Client as Tool Api Client
    participant Config as Agent Configuration Service
    participant Api as Tool API

    Caller->>Client: get_tool_asset(tool_id, asset_path)
    Client->>Client: Build base URL plus tool route and asset path
    Client->>Config: get_access_token()
    Config-->>Client: Access token or error
    Client->>Api: GET /tools/agent/{tool_id}{asset_path}
    Note over Client,Api: Authorization uses a Bearer token
    Api-->>Client: HTTP response
    Client->>Client: Check success status
    Client-->>Caller: Asset bytes or contextual error
```

## API Surface

### `ToolApiClient`

`ToolApiClient` is a cloneable Rust structure with three private fields:

- `http_client: reqwest::Client`: the HTTP transport used for requests.
- `base_url: String`: the root URL of the tool API.
- `config_service: AgentConfigurationService`: the token provider.

The fields are intentionally private. Callers interact through the constructor and asset retrieval method rather than modifying transport or authentication state directly.

### `new`

```rust
pub fn new(
    http_client: Client,
    base_url: String,
    config_service: AgentConfigurationService,
) -> Self
```

The constructor stores the supplied dependencies without performing network activity or validating the base URL. Configuration and URL validation therefore remain the responsibility of the caller or the services that assemble the OpenFrame client.

### `get_tool_asset`

```rust
pub async fn get_tool_asset(
    &self,
    tool_id: String,
    asset_path: String,
) -> anyhow::Result<bytes::Bytes>
```

The method accepts owned strings for the tool identifier and asset path and returns the response body as `bytes::Bytes`.

#### URL Construction

The request URL is assembled as follows:

```text
{base_url}/tools/agent/{tool_id}{asset_path}
```

The implementation concatenates `asset_path` directly after `tool_id`. Callers should provide the path in the form expected by the tool API, including any required leading slash or route suffix. The method does not normalize, encode, or otherwise transform either input.

#### Authentication

Before sending the request, the method calls `AgentConfigurationService::get_access_token`. The resulting token is placed in the HTTP `Authorization` header using the `Bearer` scheme:

```text
Authorization: Bearer <access token>
```

The token is not written to the response body or returned to the caller by this module.

#### Successful Response

Any HTTP response whose status satisfies Reqwest's `is_success()` check is treated as successful. The response body is consumed with `response.bytes()` and returned unchanged as `bytes::Bytes`. This preserves binary content and avoids imposing a text or JSON representation on tool assets.

#### Failed Response

For a non-success HTTP status, the method reads the response body as text and returns an error containing:

- The HTTP status.
- The response body text, when it can be read.

This gives callers and logs diagnostic information from the tool API while keeping the failure in the normal `anyhow::Result` flow.

## Request Processing Flow

```mermaid
flowchart TD
    Start["Receive tool ID and asset path"] --> Build["Build tool asset URL"]
    Build --> Token["Request access token"]
    Token --> TokenCheck{{"Token available?"}}
    TokenCheck -->|"No"| TokenError["Return contextual token error"]
    TokenCheck -->|"Yes"| Send["Send authenticated HTTP GET"]
    Send --> TransportCheck{{"Request completed?"}}
    TransportCheck -->|"No"| TransportError["Return contextual transport error"]
    TransportCheck -->|"Yes"| StatusCheck{{"HTTP status successful?"}}
    StatusCheck -->|"No"| ReadErrorBody["Read response text"]
    ReadErrorBody --> ApiError["Return status and body error"]
    StatusCheck -->|"Yes"| ReadBytes["Read response bytes"]
    ReadBytes --> Result["Return asset bytes"]
```

## Error Handling

Errors are enriched at the point where they occur:

| Failure point | Behavior |
| --- | --- |
| Access-token retrieval | Adds `Failed to get access token from configuration service` and returns the underlying failure. |
| HTTP request execution | Adds `Failed to get tool asset from tool API` and returns the underlying transport failure. |
| Non-success HTTP status | Reads the response text and returns an error containing the status and body. |
| Error-body reading | Adds `Failed to read response text` if the body cannot be read. |
| Successful-body reading | Propagates the byte-reading error if the successful response body cannot be consumed. |

Because the method returns `anyhow::Result`, callers can apply their own retry, logging, user-facing reporting, or installation-specific handling without the client adapter defining policy.

## Integration Boundaries

Tool Api Client sits below higher-level tool lifecycle code. A typical integration sequence is:

1. A tool workflow identifies the required tool and asset path.
2. The workflow calls `get_tool_asset`.
3. Tool Api Client obtains the current token from the Agent Configuration Service.
4. The remote tool API returns the asset.
5. The workflow decides where to store the bytes and how to continue installation or update processing.

This separation keeps remote retrieval independent from local filesystem operations, platform-specific extraction, process management, and tool state persistence.

```mermaid
flowchart LR
    Lifecycle["Tool Installation or Update Workflow"] --> Retrieval["Tool Api Client"]
    Retrieval --> Remote["Remote Tool API"]
    Remote --> Retrieval
    Retrieval --> Storage["Caller-Owned Asset Handling"]
    Storage --> Platform["Platform Installation Logic"]
```

## Configuration and Runtime Considerations

- **Base URL:** The constructor receives the complete API base URL. The client does not add a scheme, validate the host, or trim trailing separators.
- **Route shape:** The method always uses `/tools/agent/` followed by the supplied tool identifier and asset path.
- **Credentials:** Authentication is resolved for each asset request through the configuration service, allowing the service to provide the current token rather than requiring the client to cache one independently.
- **Transport:** The Reqwest client is injected and reused, allowing its caller to control shared transport behavior such as connection pooling and client-level configuration.
- **Payload type:** Successful content is returned as bytes, making the method suitable for binary archives, executables, packages, and other non-text assets.
- **Concurrency:** The method takes `&self` and is asynchronous. A cloneable client can therefore be shared across asynchronous workflows when the injected dependencies support that usage.

## Security Considerations

The module applies bearer-token authentication to every request generated by `get_tool_asset`. The access token comes from the configuration service rather than from a method argument, reducing the chance that callers pass inconsistent credentials for individual requests.

The implementation includes the remote error body in non-success errors. Higher-level callers should treat that body as untrusted remote input and avoid exposing it directly in user interfaces or logs without suitable redaction and length controls.

The URL is built by direct string concatenation. Callers should treat `tool_id` and `asset_path` as controlled route data and validate or constrain them before invocation if they can originate from untrusted input.

## Testing and Verification Guidance

Tests for integrations around Tool Api Client should cover:

1. Construction with a configured HTTP client, base URL, and Agent Configuration Service.
2. URL formation for asset paths with and without a leading slash, according to the caller's route contract.
3. Presence of the `Authorization` header with the `Bearer` scheme.
4. Successful binary responses being returned without text decoding or modification.
5. Token retrieval failures being returned with the token-service context.
6. Transport failures being returned with the tool-API context.
7. Non-success responses including both status and response text.
8. Failures while reading an error body or successful body being propagated.

A mock HTTP endpoint and a test configuration service are appropriate for isolating this adapter from the production tool API and credential store.

## Source Reference

The implementation documented here is defined by these components in OpenFrame OSS Library:

- `ToolApiClient`
- `new`
- `get_tool_asset`

See the verified source file in [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/clients/tool_api_client.rs).
