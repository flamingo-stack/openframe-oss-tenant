# Tool Api Client

The Tool Api Client module is the authenticated HTTP adapter used by the OpenFrame client to retrieve tool assets from the Tool API. It combines a reusable Reqwest HTTP client, a configured Tool API base URL, and the agent's persisted access-token service. Its public operation returns the asset as raw bytes so callers can decide how to validate, stage, extract, or install the downloaded content.

The implementation is supplied by the OpenFrame OSS Library's `openframe_agent_lib` artifact and runs as part of this repository's OpenFrame client. The source is maintained in [the Tool Api Client implementation](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/clients/tool_api_client.rs).

## Purpose And Scope

Tool Api Client has a deliberately narrow responsibility:

- Construct a Tool API asset URL from a base URL, tool identifier, and asset path.
- Obtain the current access token from `AgentConfigurationService` immediately before the request.
- Send an authenticated HTTP `GET` request with a Bearer token.
- Convert successful responses to `bytes::Bytes` without interpreting the payload.
- Convert token, transport, response-body, and non-success HTTP outcomes into contextual `anyhow::Result` errors.

It does not install tools, write files, extract archives, select an operating-system-specific asset, refresh tokens, or publish client status. Those concerns remain with the surrounding client services and models in the OpenFrame client module tree.

## Module Position

Tool Api Client is a child of the OpenFrame client core. It is one of several focused clients under the client's `src/clients` area. Its closest runtime collaborators are:

- `AgentConfigurationService`, which supplies the access token.
- The injected Reqwest `Client`, which owns HTTP execution and its configured transport behavior.
- Tool installation and update services, which can consume the returned bytes as part of broader tool lifecycle workflows.

The last relationship is a consumer concern rather than a direct dependency visible in the supplied implementation. Tool Api Client itself only depends directly on the configuration service and Reqwest.

## Architecture Overview

The module follows dependency injection: construction receives all runtime infrastructure instead of creating an HTTP client or configuration service internally. This keeps connection policy and credential storage outside the asset-fetching operation.

```mermaid
flowchart LR
    Caller["OpenFrame Client Caller"] -->|"get_tool_asset"| ToolApiClient["Tool Api Client"]
    ToolApiClient -->|"get_access_token"| ConfigService["Agent Configuration Service"]
    ToolApiClient -->|"HTTP GET with Bearer token"| ToolApi["Tool API"]
    ToolApi -->|"Asset response bytes"| ToolApiClient
    ToolApiClient -->|"bytes::Bytes or error"| Caller
```

The implementation is part of the external OpenFrame OSS Library source tree, while the service configuration and deployment context are supplied by this repository's OpenFrame client application. The library source link above is the authoritative implementation reference.

## Core Components

### Tool Api Client

`ToolApiClient` is a cloneable client object with three private fields:

- `http_client: reqwest::Client` — the reusable HTTP transport.
- `base_url: String` — the configured root of the Tool API.
- `config_service: AgentConfigurationService` — the source of the current agent access token.

The type does not expose these fields directly. Callers interact through its constructor and asset-fetching method.

### New

`ToolApiClient::new(http_client, base_url, config_service) -> ToolApiClient` stores the supplied dependencies and returns a ready-to-use client. It performs no network request, token lookup, URL validation, or health check.

Because the HTTP client is supplied by the caller, settings such as timeouts, proxy behavior, TLS configuration, connection pooling, and other Reqwest policies are determined outside this module.

### Get Tool Asset

`ToolApiClient::get_tool_asset(tool_id, asset_path) -> Result<bytes::Bytes>` performs one authenticated asset request. The URL is assembled as follows:

```text
{base_url}/tools/agent/{tool_id}{asset_path}
```

The method passes `tool_id` and `asset_path` as provided. The implementation does not encode either value, insert a separator before `asset_path`, or normalize duplicate slashes. Callers should therefore supply values in the form expected by the Tool API, including any required leading slash in the asset path.

## Request Lifecycle

The operation retrieves credentials before constructing and sending the request. A fresh token lookup on every call means the method does not cache an access token in `ToolApiClient`; token freshness and persistence are delegated to `AgentConfigurationService`.

```mermaid
sequenceDiagram
    participant Caller as OpenFrame Client Caller
    participant Client as Tool Api Client
    participant Config as Agent Configuration Service
    participant Api as Tool API
    Caller->>Client: get_tool_asset(tool_id, asset_path)
    Client->>Config: get_access_token()
    Config-->>Client: access token or error
    Client->>Api: GET /tools/agent/{tool_id}{asset_path}
    Note over Client,Api: Authorization uses the Bearer access token
    Api-->>Client: HTTP response
    alt Successful status
        Client->>Api: Read response bytes
        Api-->>Client: Asset payload
        Client-->>Caller: bytes::Bytes
    else Non-success status
        Client->>Api: Read response text
        Api-->>Client: Error body text
        Client-->>Caller: Contextual error with status and body
    end
```

## URL Construction And Authentication

The request URL is created with string formatting and uses the path pattern `tools/agent/{tool_id}{asset_path}` beneath `base_url`. The method then adds this header:

```text
Authorization: Bearer {access_token}
```

No query parameters, request body, custom content type, or additional headers are added by the supplied implementation. The request is sent using HTTP `GET`.

The access token is acquired through `AgentConfigurationService::get_access_token()`. If that lookup fails, the method returns an error with the context `Failed to get access token from configuration service` and does not send an HTTP request.

## Response Handling

The method separates status handling from body handling:

1. It sends the request and records the response status.
2. For any non-success status, it reads the response as text and returns an error containing the status and response body.
3. For a success status, it reads the response using `response.bytes()` and returns the payload unchanged.

A success is determined by Reqwest's `is_success()` status classification, which represents the HTTP 2xx range. Redirect behavior, TLS validation, timeouts, proxy behavior, and connection failures are governed by the injected Reqwest client.

The asset is returned as `bytes::Bytes`, not as JSON, text, or a filesystem path. This preserves binary content and leaves interpretation to the caller.

## Error Behavior

The method adds explicit context at the boundaries where an operational failure is most useful to diagnose:

| Failure point | Observable behavior |
| --- | --- |
| Access-token lookup | Returns an error stating that the token could not be obtained from the configuration service. |
| HTTP request construction or transport | Returns an error stating that the Tool API asset request failed. |
| Non-success HTTP status | Reads the response body as text and returns an error containing the status and body. |
| Failure reading a non-success body | Returns an error stating that the response text could not be read. |
| Failure reading a successful body | Propagates the bytes-reading error. |

The implementation does not retry, refresh the token, map status codes to domain-specific variants, or redact the response body in its error message. Callers that need retries or policy-specific handling should apply that behavior at a higher layer.

## Process Flow

```mermaid
flowchart TD
    Start["Asset request begins"] --> Token["Request access token"]
    Token -->|"Lookup fails"| TokenError["Return token lookup error"]
    Token -->|"Token available"| Build["Build Tool API asset URL"]
    Build --> Send["Send authenticated GET request"]
    Send -->|"Transport fails"| TransportError["Return request error"]
    Send --> Response["Inspect HTTP status"]
    Response -->|"Non-success"| ReadText["Read response as text"]
    ReadText -->|"Read fails"| TextError["Return response text error"]
    ReadText -->|"Read succeeds"| StatusError["Return status and body error"]
    Response -->|"Success"| ReadBytes["Read response bytes"]
    ReadBytes -->|"Read fails"| BytesError["Return bytes error"]
    ReadBytes -->|"Read succeeds"| Done["Return bytes::Bytes"]
```

## Integration Responsibilities

### Responsibilities Of Callers

Callers are responsible for:

- Supplying a base URL that points to the intended Tool API.
- Providing a tool identifier accepted by the API.
- Providing an asset path with the expected slash and path semantics.
- Deciding where and how returned bytes are stored.
- Validating file type, checksum, size, signature, or archive contents when required.
- Applying retries, backoff, cancellation, or user-facing error translation when needed.

### Responsibilities Of The Configuration Service

`AgentConfigurationService` owns access-token retrieval. Tool Api Client treats that service as an asynchronous credential provider and does not inspect token expiry or persistence details. Changes to token refresh and credential storage should therefore be made in the configuration or authentication services rather than in this module.

### Responsibilities Of The HTTP Client

The injected Reqwest client determines network-level behavior. This includes connection reuse, TLS, proxy settings, timeout policy, redirect handling, and lower-level transport errors. Tool Api Client adds only the request-specific URL and Authorization header.

## Security Considerations

The access token is placed in the HTTP Authorization header and is not included in the URL. The implementation does, however, include a non-success response body in the returned error. Higher-level logging should treat these errors as potentially sensitive because an upstream service could return diagnostic data containing implementation or tenant details.

Asset bytes are returned without verification. Consumers should not execute, install, or unpack the payload solely because the HTTP status was successful. Where the surrounding tool lifecycle requires trust validation, that validation belongs between download completion and installation.

## Operational Characteristics

- **Asynchronous:** Token retrieval, request sending, and response-body reads are asynchronous.
- **Stateless per request:** The client stores configuration references but does not retain response bytes or token state in the supplied code.
- **Binary-safe:** Successful payloads are returned as bytes.
- **Single request:** One method call performs one token lookup and one HTTP `GET`; no retry loop is present.
- **Cloneable:** `ToolApiClient` derives `Clone`, allowing the client handle to be shared according to the ownership and concurrency rules of its dependencies.

## Testing And Verification Guidance

Tests around Tool Api Client should verify behavior at the HTTP boundary without relying on a live Tool API. Useful cases include:

1. A successful response returns the exact binary payload.
2. The request method is `GET` and the URL follows the documented concatenation rule.
3. The Authorization header contains the token returned by the configuration service.
4. Token lookup failure prevents an HTTP request and preserves the contextual error.
5. Transport failure preserves the request context.
6. A non-success status includes both status and response text in the error.
7. A response-body read failure is surfaced rather than treated as an empty asset.
8. Asset paths with and without a leading slash behave according to the caller's supplied URL contract.

These tests should also make clear which behavior belongs to the injected Reqwest client, such as redirect and timeout policy, versus which behavior belongs to Tool Api Client.

## Summary

Tool Api Client is the focused download boundary between the OpenFrame client and the Tool API. Its constructor receives transport and configuration dependencies, while `get_tool_asset` obtains an access token, builds the `/tools/agent/{tool_id}{asset_path}` endpoint, performs an authenticated `GET`, and returns successful content as binary bytes. Authentication lifecycle, network policy, asset validation, persistence, and installation remain outside this module by design.
