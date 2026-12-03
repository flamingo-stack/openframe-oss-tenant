# Auth Client

The Auth Client module provides the OpenFrame client with asynchronous OAuth token acquisition. It supports two credential flows against the tenant authorization endpoint: an initial client-credentials exchange and a refresh-token exchange. Both flows return the shared `AgentTokenResponse` model and report the gateway response status to the client deactivation service.

The implementation belongs to the `openframe_agent_lib` client library consumed by this repository's OpenFrame client. Its source is [auth_client.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/clients/auth_client.rs).

## Purpose and Scope

Auth Client is a focused transport adapter rather than a complete authentication workflow. It is responsible for:

- Holding the authorization service base URL.
- Reusing an injected asynchronous `reqwest` HTTP client.
- Constructing the tenant token endpoint URL.
- Encoding OAuth parameters as `application/x-www-form-urlencoded` data.
- Supporting client-credentials and refresh-token grants.
- Notifying `DeactivationService` of every received gateway HTTP status.
- Converting unsuccessful responses, transport failures, and token parsing failures into `anyhow::Result` errors.

It does not persist credentials, schedule token refreshes, register an agent, or attach access tokens to later API requests. Those responsibilities belong to the surrounding client services and runtime layers.

## Module Position

Auth Client is a child of the OpenFrame client core in the upstream library. The client runtime supplies its HTTP client and deactivation service when constructing the module. Authentication services can then call the two grant-specific methods and pass the resulting token response to the configuration or session layers.

```mermaid
flowchart TD
    Runtime["OpenFrame Client Runtime"] -->|"constructs"| AuthClient["Auth Client"]
    Runtime -->|"provides"| HttpClient["reqwest HTTP Client"]
    Runtime -->|"provides"| Deactivation["Deactivation Service"]
    AuthClient -->|"returns"| TokenModel["Agent Token Response"]
    AuthClient -->|"reports HTTP status"| Deactivation
    AuthClient -->|"POST /clients/oauth/token"| Authorization["Tenant Authorization Service"]
```

## Architecture

The module is implemented as a small cloneable service object:

- `AuthClient` stores an HTTP client, a base URL, and a shared `Arc<DeactivationService>`.
- `new` performs dependency assembly without performing I/O.
- `authenticate_with_secret` implements the client-credentials grant.
- `authenticate_with_refresh_token` implements the refresh-token grant.
- `AgentTokenResponse` is the deserialization target for successful responses.

The HTTP client is injected rather than created internally. This allows the enclosing application to centralize HTTP configuration such as TLS, proxy handling, connection pooling, and timeouts. The Auth Client itself does not modify those settings.

```mermaid
classDiagram
    class AuthClient {
        -Client http_client
        -String base_url
        -Arc DeactivationService deactivation
        +new(base_url, http_client, deactivation) AuthClient
        +authenticate_with_secret(client_id, client_secret) Result~AgentTokenResponse~
        +authenticate_with_refresh_token(refresh_token) Result~AgentTokenResponse~
    }
    class AgentTokenResponse {
        <<response model>>
    }
    class DeactivationService {
        +on_gateway_status(status)
    }
    class HttpClient {
        <<reqwest Client>>
    }
    AuthClient --> HttpClient : sends requests through
    AuthClient --> DeactivationService : reports status
    AuthClient --> AgentTokenResponse : deserializes
```

## Construction and Dependencies

### `AuthClient::new`

`new(base_url, http_client, deactivation)` creates an `AuthClient` from three required dependencies:

| Input | Role |
| --- | --- |
| `base_url: String` | Authorization service origin used to build the token URL. |
| `reqwest::Client` | Reusable asynchronous HTTP transport. |
| `Arc<DeactivationService>` | Shared status observer used to update gateway or deactivation state. |

The constructor stores the values as supplied. The implementation does not normalize a trailing slash on `base_url`; callers should provide a base URL that produces the intended path when `/clients/oauth/token` is appended.

The type derives `Clone`. Cloning duplicates the lightweight handle and URL while retaining the underlying shared HTTP client and deactivation service semantics supplied by their types.

## Authentication Operations

### Client Credentials Authentication

`authenticate_with_secret(client_id, client_secret)` performs an OAuth client-credentials request.

Request details:

- Method: `POST`
- Path suffix: `/clients/oauth/token`
- Content type: `application/x-www-form-urlencoded`
- `grant_type`: `client_credentials`
- `client_id`: supplied by the caller
- `client_secret`: supplied by the caller

The form is sent through `reqwest`'s form encoder. Credentials are therefore transmitted as request form fields over the configured HTTP transport; the module does not log them or place them in URL query parameters.

On a successful HTTP response, the body is deserialized into `AgentTokenResponse`. A successful status alone is not sufficient: malformed JSON produces a parsing error.

### Refresh-Token Authentication

`authenticate_with_refresh_token(refresh_token)` performs an OAuth refresh-token request.

Request details:

- Method: `POST`
- Path suffix: `/clients/oauth/token`
- Content type: `application/x-www-form-urlencoded`
- `grant_type`: `refresh_token`
- `refresh_token`: supplied by the caller

As with the client-credentials flow, the response body must deserialize into `AgentTokenResponse`. The refresh token is kept in the form body and is not added to the URL.

## Request and Response Flow

Both operations follow the same transport sequence. The grant-specific form fields are the only material difference.

```mermaid
sequenceDiagram
    participant Caller as Authentication Caller
    participant Client as Auth Client
    participant Http as HTTP Client
    participant Gateway as Tenant Authorization Service
    participant Deactivation as Deactivation Service

    Caller->>Client: authenticate with credentials
    Client->>Client: Build base URL plus /clients/oauth/token
    Client->>Http: POST form encoded token request
    Http->>Gateway: Send token request
    Gateway-->>Http: HTTP status and response body
    Http-->>Client: Response
    Client->>Deactivation: on_gateway_status(status)
    alt HTTP status is unsuccessful
        Client-->>Caller: Error with status and, for secret flow, body
    else HTTP status is successful
        Client->>Client: Deserialize AgentTokenResponse
        alt Response body is invalid
            Client-->>Caller: Parse error
        else Response body is valid
            Client-->>Caller: AgentTokenResponse
        end
    end
```

## Error Handling

The methods return `anyhow::Result<AgentTokenResponse>`, so callers receive either a decoded token response or an error with contextual information.

| Failure point | Behavior |
| --- | --- |
| Request transmission for secret authentication | Returns `Failed to send token request` with the underlying error as context. |
| Request transmission for refresh authentication | Returns `Failed to send refresh token request` with the underlying error as context. |
| Any non-success status in secret authentication | Calls `on_gateway_status`, then returns an error containing the status and response body. |
| Any non-success status in refresh authentication | Calls `on_gateway_status`, then returns an error containing the HTTP status. |
| Invalid successful response body for secret authentication | Returns `Failed to parse token response`. |
| Invalid successful response body for refresh authentication | Returns `Failed to parse refresh token response`. |

The status notification occurs immediately after a response is received and before success or failure handling. Consequently, non-success authentication responses are visible to `DeactivationService` as well as to the method caller.

The two non-success branches intentionally expose different amounts of response information. The secret flow includes the response body in its error, while the refresh flow reports only the status. Callers and maintainers should preserve this distinction when changing diagnostics because token endpoints can return sensitive or operationally significant payloads.

## Data and Security Boundaries

Auth Client handles three sensitive credential categories: client identifiers, client secrets, and refresh tokens. The implementation has several useful boundaries:

- Credentials are passed into methods rather than stored as fields on `AuthClient`.
- Credentials are encoded in the form body instead of query parameters.
- The module does not explicitly log request forms or credentials.
- Access-token response data is returned to the caller as `AgentTokenResponse` and is not persisted by this module.
- HTTP and TLS behavior is delegated to the injected `reqwest::Client`.

The secret-flow error includes the authorization server response body. Operators should account for that behavior when configuring error logging and telemetry around callers. The Auth Client source does not itself log the returned error.

## Operational State Integration

After receiving either a token response or an HTTP error response, Auth Client calls `DeactivationService::on_gateway_status` with the response status. This makes authentication traffic part of the client's gateway-health or deactivation signal path.

The module does not decide whether the client should deactivate, retry, or uninstall. It only reports the observed status. Retry timing, credential persistence, refresh scheduling, and deactivation policy are outside the provided implementation and should remain in their respective services.

```mermaid
flowchart LR
    Start["Authentication Attempt"] --> Request["Send Token Request"]
    Request --> Status["Observe HTTP Status"]
    Status --> Notify["Notify Deactivation Service"]
    Notify --> Decision{{"HTTP Success?"}}
    Decision -->|"No"| Failure["Return Authentication Error"]
    Decision -->|"Yes"| Decode["Decode Agent Token Response"]
    Decode --> Parsed{{"Body Valid?"}}
    Parsed -->|"No"| ParseFailure["Return Parse Error"]
    Parsed -->|"Yes"| Success["Return Token Response"]
```

## API Surface

### `AuthClient`

The public type is a reusable authentication client. Its fields are private, so callers interact through the constructor and authentication methods rather than mutating transport or lifecycle state directly.

### `new`

Creates an instance from an authorization base URL, an HTTP client, and a shared deactivation service. It is synchronous and does not contact the authorization service.

### `authenticate_with_secret`

Accepts a client ID and client secret, performs the client-credentials grant, reports the HTTP status, and returns the decoded token response or an error.

### `authenticate_with_refresh_token`

Accepts a refresh token, performs the refresh-token grant, reports the HTTP status, and returns the decoded token response or an error.

## Integration Guidance

When integrating Auth Client into a larger client workflow:

1. Build the `reqwest::Client` with the application's required transport, proxy, and TLS settings.
2. Provide the same base URL convention expected by the surrounding client configuration.
3. Construct Auth Client with the shared `DeactivationService` instance.
4. Use client credentials for initial authentication when registration credentials are available.
5. Use the refresh-token method for subsequent access-token renewal when a refresh token is available.
6. Handle `anyhow::Result` failures at the service boundary and apply the caller's retry or reconfiguration policy.
7. Treat the returned `AgentTokenResponse` as sensitive authentication data and pass it only to the components that need to update client configuration or establish an authenticated session.

## Testing Considerations

Tests for this module should focus on observable request and response behavior:

- Verify the exact token path generated from a representative base URL.
- Verify the HTTP method and form content type.
- Verify the grant-specific form fields for both authentication methods.
- Verify successful JSON deserialization into `AgentTokenResponse`.
- Verify transport errors are returned with the expected context.
- Verify non-success responses call the deactivation status hook before returning an error.
- Verify the difference between secret-flow body-inclusive errors and refresh-flow status-only errors.
- Verify malformed successful bodies produce parsing errors.

The provided implementation does not expose a mock seam directly; tests may therefore need to configure the injected HTTP client or exercise the methods through the surrounding client service's test infrastructure.

## Design Constraints and Maintenance Notes

- Keep the token endpoint path aligned with the authorization service contract: `/clients/oauth/token`.
- Preserve form encoding and the `application/x-www-form-urlencoded` content type expected by the OAuth endpoint.
- Preserve status reporting for both success and failure responses because it feeds deactivation behavior.
- Avoid adding credential logging or placing credentials in URLs.
- Consider response-body sensitivity before expanding error messages in the refresh-token flow.
- Keep token persistence and refresh scheduling outside this transport adapter.

## Source and Ownership

Auth Client is implemented in the OpenFrame OSS Library and consumed at runtime by this repository's OpenFrame client. The authoritative implementation is [clients/openframe-client/src/clients/auth_client.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/clients/auth_client.rs). The module tree identifies the neighboring client, model, and service components, but no additional source bodies were provided for them here; details in this document are limited to the Auth Client implementation and its explicit interfaces.
