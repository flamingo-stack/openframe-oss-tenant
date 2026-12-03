# Auth Client

## Overview

The Auth Client is the OpenFrame client-side OAuth token adapter. It sends credential and refresh-token requests to the tenant authorization endpoint, converts successful responses into `AgentTokenResponse` values, and reports every gateway response status to `DeactivationService`.

The module is implemented in the OpenFrame OSS Library and is consumed at runtime by this repository's OpenFrame client. The published Rust artifact is `openframe_agent_lib` version `0.0.5`. The implementation source is [`auth_client.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/clients/auth_client.rs).

## Responsibilities

The Auth Client has four focused responsibilities:

1. Store the configured API base URL, reusable HTTP client, and deactivation service.
2. Exchange a client identifier and secret for an access token using the OAuth client-credentials grant.
3. Exchange a refresh token for a new token set using the OAuth refresh-token grant.
4. Feed the HTTP status from both exchanges into the deactivation service before interpreting success or failure.

It does not persist credentials, schedule refreshes, register agents, or manage token lifecycle state. Those concerns belong to the surrounding client services that construct and invoke it.

## Position in the Client Architecture

The Auth Client is a narrow transport component between client authentication services and the tenant authorization server. Its HTTP client is supplied by the caller, allowing connection, proxy, TLS, and timeout behavior to be configured outside this module.

```mermaid
flowchart LR
    AuthService["Agent Authentication Service"] -->|"authenticate"| AuthClient["Auth Client"]
    AuthClient -->|"POST /clients/oauth/token"| AuthorizationServer["Tenant Authorization Server"]
    AuthorizationServer -->|"AgentTokenResponse JSON"| AuthClient
    AuthClient -->|"HTTP status"| Deactivation["Deactivation Service"]
    AuthClient -->|"token result or error"| AuthService
```

The surrounding client package also contains registration, remote-access, tool API, and HTTP factory components. The Auth Client is independent of those business operations, but its token result is expected to be used by the broader client runtime when authenticating or reauthenticating an agent.

## Components

### `AuthClient`

`AuthClient` is a cloneable wrapper around three dependencies:

| Field | Type | Purpose |
| --- | --- | --- |
| `http_client` | `reqwest::Client` | Sends asynchronous HTTP requests and encodes form data. |
| `base_url` | `String` | Identifies the tenant API origin used to construct the token URL. |
| `deactivation` | `Arc<DeactivationService>` | Receives the response status so gateway availability or deactivation state can be updated. |

The fields are private. Consumers interact through the constructor and the two authentication methods.

### `new`

`new(base_url, http_client, deactivation)` constructs an `AuthClient` without performing network I/O. The caller owns the configuration decisions for the base URL and HTTP client and supplies shared deactivation state through `Arc`.

Because the client is `Clone`, multiple services can retain a handle to the same configured authentication adapter while sharing the underlying HTTP client and deactivation service.

### `authenticate_with_secret`

`authenticate_with_secret(client_id, client_secret)` performs an OAuth client-credentials exchange.

The method:

1. Builds the URL by appending `/clients/oauth/token` to `base_url`.
2. Sets `Content-Type` to `application/x-www-form-urlencoded`.
3. Sends a `POST` request with these form fields:

   | Field | Value |
   | --- | --- |
   | `grant_type` | `client_credentials` |
   | `client_id` | The supplied client identifier. |
   | `client_secret` | The supplied client secret. |

4. Waits for the response and reports its HTTP status to `DeactivationService`.
5. Returns an error containing the status and response body when the status is not successful.
6. Deserializes a successful response body into `AgentTokenResponse`.

This method is intended for initial authentication or any flow that still has registration credentials rather than a usable refresh token.

### `authenticate_with_refresh_token`

`authenticate_with_refresh_token(refresh_token)` performs an OAuth refresh-token exchange.

The method follows the same URL, content type, status reporting, and JSON decoding pattern, but submits these form fields:

| Field | Value |
| --- | --- |
| `grant_type` | `refresh_token` |
| `refresh_token` | The supplied refresh token. |

For a non-success response, it returns an error containing the HTTP status. Unlike the client-secret path, it does not read or include the response body in this error. A successful response is decoded as `AgentTokenResponse`.

## Authentication Flow

```mermaid
sequenceDiagram
    participant Service as Authentication Service
    participant Client as Auth Client
    participant Server as Authorization Server
    participant State as Deactivation Service

    Service->>Client: authenticate with credentials or refresh token
    Client->>Server: POST /clients/oauth/token with form data
    Server-->>Client: HTTP response
    Client->>State: report response status
    alt successful response
        Client->>Client: deserialize AgentTokenResponse
        Client-->>Service: return token response
    else unsuccessful response
        Client->>Client: construct authentication error
        Client-->>Service: return error
    end
```

## Request Contract

### Shared Request Properties

Both authentication methods use the same request shape:

- HTTP method: `POST`
- Relative path: `/clients/oauth/token`
- Body encoding: URL-encoded form data
- Content type: `application/x-www-form-urlencoded`
- Authentication headers: no additional authorization header is added by this module

The final URL is produced by direct string formatting. Therefore, the configured `base_url` should not end with a slash unless the resulting double slash is accepted by the deployed gateway.

### Client-Credentials Request

```text
POST {base_url}/clients/oauth/token
Content-Type: application/x-www-form-urlencoded

grant_type=client_credentials&client_id={client_id}&client_secret={client_secret}
```

The actual form encoding is delegated to `reqwest`, so reserved characters in supplied credentials are encoded by the HTTP library rather than concatenated manually.

### Refresh-Token Request

```text
POST {base_url}/clients/oauth/token
Content-Type: application/x-www-form-urlencoded

grant_type=refresh_token&refresh_token={refresh_token}
```

## Response Handling

### Successful Responses

For any successful HTTP status, the response body is deserialized into `AgentTokenResponse`. The module does not inspect individual token fields or transform the response. Token persistence and access-token installation are therefore responsibilities of the caller.

The JSON parsing stage is distinct from HTTP success handling. A successful status with malformed or incompatible JSON returns a parsing error rather than a token response.

### Transport Failures

If the HTTP request cannot be sent or completed, the methods return an error with request-specific context:

- Client credentials: `Failed to send token request`
- Refresh token: `Failed to send refresh token request`

These errors are produced before a response status exists, so no status is sent to `DeactivationService` for a request that never yields an HTTP response.

### HTTP Failures

The client reports the status to `DeactivationService` before checking whether it is successful. This ordering allows the deactivation subsystem to observe both successful and unsuccessful gateway responses.

The two methods differ in diagnostic detail:

| Operation | HTTP failure detail |
| --- | --- |
| Client credentials | Includes the status and response body. |
| Refresh token | Includes the HTTP status only. |

Callers should treat both as authentication failures and avoid exposing client secrets or refresh tokens in logs. The client-secret error includes the server response body, so logging the resulting error should be considered potentially sensitive.

## State And Lifecycle Boundaries

The Auth Client itself is stateless with respect to authentication sessions. It does not:

- Cache access or refresh tokens.
- Persist credentials.
- Retry failed requests.
- Refresh tokens automatically.
- Decide whether an agent is registered.
- Trigger deactivation directly.

Its lifecycle is controlled by the caller:

1. Construct the client during client initialization.
2. Invoke the client-credentials method when initial credentials are available.
3. Invoke the refresh-token method when a stored refresh token is available.
4. Pass the returned `AgentTokenResponse` to the configuration or authentication service that owns token state.
5. Handle errors according to the broader client retry, deactivation, and shutdown policy.

## Error And Observability Behavior

The module uses `anyhow::Result` and adds context around network and JSON failures. This gives callers a single error type while preserving the stage at which an operation failed.

Observable outcomes are:

- Request could not be sent: contextual transport error.
- HTTP response is not successful: operation-specific authentication error.
- HTTP response is successful but JSON is invalid: contextual deserialization error.
- HTTP response is successful and JSON is valid: `AgentTokenResponse`.

Every received HTTP status is also sent asynchronously to `DeactivationService::on_gateway_status`. This side effect is part of the request path and occurs before the method returns either a success or HTTP-status error.

## Security Considerations

- Treat `client_secret` and `refresh_token` as secrets throughout the calling flow.
- Use an HTTPS base URL in deployed environments so credentials and tokens are protected in transit.
- Avoid logging the full error from the client-credentials flow unless the response body has been reviewed for sensitive content.
- Keep the supplied `reqwest::Client` configured with the intended certificate, proxy, timeout, and redirect policies.
- Do not assume a successful HTTP status proves that token data is usable; JSON decoding only verifies that the response matches the expected `AgentTokenResponse` shape.

## Integration Guidance

The Auth Client should be constructed with the same base URL and HTTP policy used by the rest of the OpenFrame client. Its deactivation dependency should be shared with the client service responsible for interpreting gateway health and deactivation signals.

A typical integration sequence is:

```text
1. Load initial or persisted agent configuration.
2. Construct the configured HTTP client and deactivation service.
3. Construct AuthClient with the API base URL and those dependencies.
4. Select client credentials for initial authentication or a refresh token for reauthentication.
5. Call the corresponding AuthClient method.
6. Persist or apply the returned AgentTokenResponse in the owning authentication service.
7. Route errors through the client's retry and lifecycle policy.
```

The Auth Client should remain focused on token transport. Registration, configuration persistence, token refresh scheduling, and gateway deactivation decisions should remain in their respective services rather than being added to this module.

## Source Reference

The implementation documented here is defined in the OpenFrame OSS Library source file [`clients/openframe-client/src/clients/auth_client.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/clients/auth_client.rs).