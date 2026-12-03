# Auth Client

The Auth Client module is the OpenFrame client’s asynchronous OAuth token client. It exchanges either client credentials or a persisted refresh token for an `AgentTokenResponse`, using a configured HTTP client and authorization-server base URL. Each token request also reports the HTTP status to the deactivation service so gateway availability and client suspension state can be updated consistently.

The implementation is supplied by the OpenFrame OSS Library and runs as part of this repository’s OpenFrame client. Its source is [`auth_client.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/clients/auth_client.rs).

## Purpose and Scope

Auth Client provides the narrow authentication boundary used by higher-level client services:

- Construct a reusable authentication client with a base URL, HTTP transport, and deactivation dependency.
- Request tokens with the OAuth `client_credentials` grant.
- Request replacement tokens with the OAuth `refresh_token` grant.
- Decode successful responses into `AgentTokenResponse`.
- Notify `DeactivationService` of every received HTTP status before interpreting the response.
- Convert transport, HTTP, and JSON failures into contextual asynchronous errors.

The module does not persist credentials, schedule refreshes, register an agent, or attach bearer tokens to unrelated requests. Those responsibilities belong to surrounding client services and the configured HTTP transport.

## Position in the Client Architecture

Auth Client sits between the client’s authentication services and the tenant authorization endpoint. The HTTP client is injected rather than constructed internally, which keeps connection, timeout, machine-identity header, proxy, and TLS behavior centralized in the client bootstrap path.

```mermaid
flowchart LR
    AuthService["Agent authentication service"] --> AuthClient["Auth Client"]
    TokenRefresh["Token refresh run manager"] --> AuthClient
    AuthClient --> HttpClient["Configured reqwest client"]
    HttpClient --> AuthEndpoint["Tenant authorization endpoint"]
    AuthClient --> Deactivation["Deactivation service"]
    AuthClient --> TokenModel["Agent token response"]
```

The module is part of the `openframe-client-core` library in the OpenFrame OSS Library. In this repository, that library is consumed as the pinned Cargo artifact `openframe_agent_lib` version `v0.0.5`.

## Core Components

### `AuthClient`

`AuthClient` is a cloneable value containing three private dependencies:

| Field | Role |
| --- | --- |
| `http_client` | Executes HTTP requests and supplies transport-level configuration. |
| `base_url` | Provides the tenant server origin used to build the token URL. |
| `deactivation` | Receives gateway status updates after each token request. |

The type is constructed with `AuthClient::new(base_url, http_client, deactivation)`. Construction performs no network access and does not validate or normalize the base URL.

### `new`

`new` stores the provided base URL, `reqwest::Client`, and shared `DeactivationService` in a new `AuthClient`. The deactivation service is held through `Arc`, allowing the same status-reporting state to be shared with other client components.

### `authenticate_with_secret`

`authenticate_with_secret(client_id, client_secret)` requests an access token using the OAuth client-credentials flow.

The method:

1. Builds the URL by appending `/clients/oauth/token` to `base_url`.
2. Sets `Content-Type` to `application/x-www-form-urlencoded`.
3. Sends a form containing:
   - `grant_type=client_credentials`
   - the supplied `client_id`
   - the supplied `client_secret`
4. Awaits the HTTP response.
5. Reports the response status through `DeactivationService::on_gateway_status`.
6. Rejects non-success statuses and includes the response body in the error.
7. Deserializes a successful response as `AgentTokenResponse`.

This flow is appropriate for initial authentication when the client has registration credentials but does not yet have a usable refresh token.

### `authenticate_with_refresh_token`

`authenticate_with_refresh_token(refresh_token)` requests a replacement token using the OAuth refresh-token flow.

The method:

1. Builds the same `/clients/oauth/token` URL.
2. Sets `Content-Type` to `application/x-www-form-urlencoded`.
3. Sends a form containing:
   - `grant_type=refresh_token`
   - the supplied `refresh_token`
4. Awaits the HTTP response.
5. Reports the response status through `DeactivationService::on_gateway_status`.
6. Rejects non-success statuses with an HTTP-status error.
7. Deserializes a successful response as `AgentTokenResponse`.

Unlike the client-credentials path, the refresh-token error does not include the response body. Callers should therefore use surrounding logs and request context when diagnosing refresh failures.

## Request Contract

Both operations issue a `POST` request to the same relative endpoint:

```text
{base_url}/clients/oauth/token
```

The request body is URL-encoded form data rather than JSON. The module explicitly sets the corresponding content type before sending the request.

| Operation | Grant type | Form fields |
| --- | --- | --- |
| `authenticate_with_secret` | `client_credentials` | `grant_type`, `client_id`, `client_secret` |
| `authenticate_with_refresh_token` | `refresh_token` | `grant_type`, `refresh_token` |

The code does not add an `Authorization` header for either operation. Credentials are submitted as form fields to the token endpoint.

## Response Model

Successful responses are decoded into `AgentTokenResponse`, supplied by the OpenFrame client model layer:

| Field | Type | Meaning |
| --- | --- | --- |
| `access_token` | `String` | Token used by subsequent authenticated client requests. |
| `refresh_token` | `String` | Token used to obtain a later access-token replacement. |
| `token_type` | `String` | Token scheme returned by the authorization server. |
| `expires_in` | `Option<i64>` | Optional lifetime of the access token, normally expressed in seconds. |

The JSON decoder requires the response shape to match the model. A successful HTTP status with invalid or incomplete JSON is still returned as an error.

## Authentication Flow

The two grant paths share transport and response handling but differ in their credential source. Initial authentication uses client credentials; subsequent authentication uses the refresh token returned by an earlier successful exchange.

```mermaid
sequenceDiagram
    participant Service as Client authentication service
    participant Auth as Auth Client
    participant Server as Authorization server
    participant State as Deactivation service

    Service->>Auth: authenticate with credentials or refresh token
    Auth->>Server: POST /clients/oauth/token with form data
    Server-->>Auth: HTTP status and token response
    Auth->>State: on_gateway_status(status)
    alt Successful response
        Auth-->>Service: AgentTokenResponse
    else Non-success response
        Auth-->>Service: Contextual error
    end
```

## Status and Deactivation Integration

Status reporting is intentionally performed for both success and failure responses. After the HTTP request resolves, each authentication method obtains the response status and calls `on_gateway_status(status)` before checking `status.is_success()`.

This ordering gives the deactivation subsystem visibility into authorization-server reachability and response status even when authentication fails. The Auth Client itself does not decide whether the client is suspended, request a retry, or uninstall the client; it delegates those state transitions to `DeactivationService`.

Transport failures are different: if the request cannot produce an HTTP response, there is no response status to report. The method returns a contextual error from the failed send operation.

## Error Behavior

Auth Client exposes `anyhow::Result<AgentTokenResponse>` for both authentication methods. Failures fall into three categories:

1. **Request construction or transport failure**
   - The request cannot be sent or the HTTP operation fails before a response is available.
   - The client returns an error with context indicating that the token request could not be sent.

2. **Non-success HTTP response**
   - The response status is reported to the deactivation service first.
   - `authenticate_with_secret` returns an error containing the status and response body.
   - `authenticate_with_refresh_token` returns an error containing the HTTP status.

3. **Response deserialization failure**
   - The server returns a success status, but the body cannot be decoded as `AgentTokenResponse`.
   - The client returns a contextual parsing error.

Callers should treat all errors as authentication failures unless they need to distinguish transport, HTTP, and decoding causes for retry or diagnostics.

## Dependency and Data Flow

```mermaid
flowchart TD
    Input["Credentials or refresh token"] --> Form["URL-encoded form data"]
    Base["Configured base URL"] --> Endpoint["Token endpoint URL"]
    Form --> Request["POST token request"]
    Endpoint --> Request
    Http["Injected HTTP client"] --> Request
    Request --> Response["HTTP response"]
    Response --> Status["Response status"]
    Status --> Deactivation["Deactivation status update"]
    Response --> Check{{"Success status?"}}
    Check -->|"Yes"| Json["Deserialize JSON"]
    Check -->|"No"| Error["Return authentication error"]
    Json --> Token["AgentTokenResponse"]
```

The injected HTTP client is compatible with the client factory’s responsibilities. The factory configures shared transport characteristics such as request timeout, machine-identity headers, certificate acceptance, proxy bypass, and connection-pool behavior. Auth Client relies on that configuration and does not duplicate it.

## Lifecycle and Usage Expectations

Auth Client is normally created during client startup and retained by the service that owns authentication. Its methods are asynchronous and borrow the client receiver, so the same instance can be cloned and used by asynchronous tasks when the surrounding service coordinates token updates.

A typical lifecycle is:

1. Construct the configured HTTP client.
2. Construct or obtain the shared deactivation service.
3. Construct `AuthClient` with the tenant base URL and those dependencies.
4. Use `authenticate_with_secret` for initial client authentication.
5. Store or pass the returned token data to the client configuration layer.
6. Use `authenticate_with_refresh_token` for later token renewal.
7. Propagate failures to the authentication or refresh coordinator.

Credential persistence and token scheduling are outside this module. In particular, callers should avoid logging client secrets, refresh tokens, or complete token responses.

## Security Considerations

- Treat `client_secret` and `refresh_token` as sensitive values and keep them out of logs and error messages.
- Use a trusted `base_url`; `new` does not validate the URL or prevent an unintended token endpoint.
- Preserve the configured TLS policy from the injected HTTP client. Auth Client does not override certificate behavior.
- Ensure token responses are handled in memory according to the surrounding client’s persistence policy.
- Consider the different error detail levels when exposing errors to operators: the client-credentials path includes the response body, while the refresh path exposes only the HTTP status.
- Do not infer authentication success solely from an HTTP success status; JSON decoding must also succeed.

## Operational Failure Modes

| Failure | Observable behavior | Operational implication |
| --- | --- | --- |
| DNS, connection, timeout, or TLS failure | Contextual send error; no response status is available | Investigate transport configuration and endpoint reachability. |
| Authorization server returns a non-success status | Status is reported to deactivation and an authentication error is returned | The client may become subject to deactivation policy; inspect server status and credentials. |
| Malformed success response | Status is reported, then JSON parsing fails | Check authorization-server response compatibility and deployment versions. |
| Expired or invalid refresh token | Refresh request returns a non-success status | The caller may need to return to an initial-registration or credential-based flow. |

## Implementation Boundaries

Auth Client deliberately keeps its responsibilities small:

- **Included:** token endpoint construction, form encoding, HTTP execution, status notification, and response decoding.
- **Excluded:** agent registration, token persistence, token refresh scheduling, bearer-token injection into other requests, deactivation policy, and user-facing recovery.

This separation allows authentication policy and lifecycle orchestration to evolve without changing the low-level token exchange contract.

## Source Reference

- [Auth Client implementation in OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/clients/auth_client.rs)
