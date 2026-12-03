# Http Client Factory

The Http Client Factory module creates the shared HTTP client used by the OpenFrame client agent. Its single public operation, `build_agent_http_client`, centralizes request timeout, machine identity headers, TLS certificate behavior, proxy bypass, and connection-pool policy.

The module is implemented in the `openframe_agent_lib` client code supplied by the OpenFrame OSS Library. In this repository, it is consumed as part of the OpenFrame client runtime rather than implemented locally.

## Purpose and Scope

The Http Client Factory provides a consistent `reqwest::Client` configuration for agent-to-server HTTP requests. It is responsible for construction-time transport policy, not for request-specific payloads, authentication flows, retries, or response decoding.

Its responsibilities are:

- Attach the agent machine identifier to every request through the shared `MACHINE_ID_HEADER` header name.
- Reject malformed machine identifiers before the client is returned.
- Apply a caller-provided request timeout.
- Allow callers to explicitly choose whether invalid TLS certificates are accepted.
- Disable proxy use for the constructed client.
- Disable idle connection reuse so requests perform fresh DNS resolution instead of relying on an idle per-host connection.
- Return construction failures using `anyhow::Result` with context for invalid header values.

## Position in the Client Runtime

The module is a low-level transport factory below higher-level client modules such as authentication, registration, remote access, and tool API clients. Those clients can use the returned `reqwest::Client` to communicate with OpenFrame services while inheriting the same machine identity and transport behavior.

```mermaid
flowchart TD
    AgentServices["OpenFrame Client Services"] --> ClientModules["Authentication, Registration, Remote Access, and Tool API Clients"]
    ClientModules --> Factory["Http Client Factory"]
    Factory --> Reqwest["reqwest HTTP Client"]
    Reqwest --> OpenFrame["OpenFrame Server Endpoints"]
    Factory --> Identity["Machine ID Header"]
    Factory --> Transport["Timeout, TLS, Proxy, and Pool Policy"]
```

The factory is part of the `openframe-client-core` client library supplied by the upstream OpenFrame OSS Library. The consuming application receives the behavior through the pinned `openframe_agent_lib` dependency.

## Public API

### `build_agent_http_client`

```rust
pub fn build_agent_http_client(
    machine_id: &str,
    timeout: Duration,
    accept_invalid_certs: bool,
) -> Result<Client>
```

| Parameter | Type | Meaning |
|---|---|---|
| `machine_id` | `&str` | Value inserted into the shared machine identity header on every request. |
| `timeout` | `Duration` | Total request timeout configured on the `reqwest` client. |
| `accept_invalid_certs` | `bool` | Whether the underlying TLS configuration accepts invalid certificates. |

The function returns a configured `reqwest::Client` on success. It returns an error when the machine identifier cannot be represented as a valid HTTP header value or when `reqwest` cannot build the client.

## Construction Flow

The function performs configuration in a deliberate order:

1. Create an empty `HeaderMap`.
2. Convert `machine_id` to a `HeaderValue`.
3. Add that value under `MACHINE_ID_HEADER`.
4. Create a `reqwest::ClientBuilder`.
5. Set the timeout and default headers.
6. Apply the invalid-certificate flag.
7. Disable proxy handling.
8. Set the maximum number of idle connections per host to zero.
9. Build and return the client.

```mermaid
sequenceDiagram
    participant Caller as Client Module
    participant Factory as Http Client Factory
    participant Headers as Header Map
    participant Builder as reqwest Client Builder
    participant Server as OpenFrame Server
    Caller->>Factory: build_agent_http_client(machine_id, timeout, TLS flag)
    Factory->>Headers: Convert machine ID to HeaderValue
    alt Machine ID is invalid
        Headers-->>Factory: Header conversion error
        Factory-->>Caller: Err with invalid header context
    else Machine ID is valid
        Headers-->>Factory: Header map with machine identity
        Factory->>Builder: Apply timeout and default headers
        Factory->>Builder: Apply TLS, proxy, and pool policy
        Builder-->>Factory: Built HTTP client
        Factory-->>Caller: Ok(Client)
        Caller->>Server: Send request with default machine header
        Server-->>Caller: Return HTTP response
    end
```

## Transport Configuration

### Default Machine Identity Header

The factory inserts the machine identifier into the header named by `MACHINE_ID_HEADER`. Because the header map is configured as the client's default headers, every request sent through the returned client receives that identity unless a request-specific header changes the behavior according to `reqwest` header semantics.

Header conversion is fallible. Values that contain characters forbidden in HTTP header values cause the factory to return an error instead of creating a client with an invalid default header.

### Request Timeout

The supplied `Duration` is passed directly to `reqwest::ClientBuilder::timeout`. This gives each request a bounded lifetime at the HTTP client layer. The factory does not choose a default timeout and does not implement retries or backoff, so callers are responsible for selecting a duration appropriate to the operation.

### Invalid TLS Certificates

The `accept_invalid_certs` flag is passed to `danger_accept_invalid_certs`:

- `false` preserves normal certificate validation.
- `true` permits invalid server certificates.

Accepting invalid certificates weakens server identity verification and should be limited to environments where that behavior is explicitly required, such as controlled local deployments with a private or self-signed certificate. The factory does not infer this setting from the environment; the caller must opt into it.

### Proxy Bypass

The call to `no_proxy()` disables proxy use for this client. HTTP requests therefore connect directly to their target rather than inheriting proxy configuration from the process environment or other proxy sources recognized by `reqwest`.

This is a material deployment constraint. Network access, firewall rules, and DNS must permit direct connectivity from the agent to the target service.

### Connection Pooling and DNS Freshness

The factory sets `pool_max_idle_per_host(0)`. The accompanying implementation comment explains the intent: disable idle connection pooling so each request can perform a fresh DNS lookup.

This policy favors endpoint and address freshness over connection reuse. It can help environments where service addresses change during the agent's lifetime, but it may increase connection setup overhead and latency compared with a client that reuses idle connections.

```mermaid
flowchart LR
    Request["HTTP Request"] --> Client["Configured reqwest Client"]
    Client --> Header["Add Machine ID Header"]
    Header --> Timeout["Enforce Request Timeout"]
    Timeout --> Proxy["Bypass Proxy"]
    Proxy --> DNS["Resolve Target for Request"]
    DNS --> TLS["Apply Certificate Policy"]
    TLS --> Endpoint["Connect to OpenFrame Endpoint"]
```

## Error Handling

The function has two observable failure categories:

1. **Invalid machine ID header value**: `HeaderValue::from_str` fails, and the error is enriched with the context `Invalid machine ID for header`.
2. **HTTP client construction failure**: `ClientBuilder::build` fails and is propagated through the returned `anyhow::Result`.

No network connection is attempted while constructing the client. DNS resolution, TLS negotiation, and request-level failures occur later when a caller sends a request.

## Security Considerations

- Treat `machine_id` as an identity value. It is propagated to every request and should not contain secrets or uncontrolled header syntax.
- Keep `accept_invalid_certs` disabled in production unless certificate validation is intentionally replaced by another trusted mechanism.
- Remember that `no_proxy()` bypasses organizational proxy controls, inspection, and routing. Direct connectivity should be an explicit deployment decision.
- The factory does not add authentication credentials. Authentication clients and services remain responsible for obtaining and applying access tokens or other credentials.
- The machine identifier is transmitted as a request header. Operators should account for its visibility in server access logs, diagnostics, and network observability systems.

## Component Interaction

The module has a narrow dependency surface:

| Component | Role |
|---|---|
| `anyhow` | Supplies the context-aware result and error propagation model. |
| `reqwest::Client` | Provides the reusable asynchronous HTTP client returned by the factory. |
| `reqwest::header::HeaderMap` | Stores default headers for all requests. |
| `reqwest::header::HeaderValue` | Validates and represents the machine identifier as an HTTP header value. |
| `std::time::Duration` | Represents the caller-selected request timeout. |
| `crate::services::MACHINE_ID_HEADER` | Defines the shared header name used to identify the agent machine. |

```mermaid
classDiagram
    class HttpClientFactory {
        +build_agent_http_client(machine_id, timeout, accept_invalid_certs) Result~Client~
    }
    class ClientBuilder {
        +timeout(Duration)
        +default_headers(HeaderMap)
        +danger_accept_invalid_certs(bool)
        +no_proxy()
        +pool_max_idle_per_host(usize)
        +build() Result~Client~
    }
    class Client {
        +send(Request)
    }
    class HeaderMap {
        +insert(header_name, HeaderValue)
    }
    class MachineIdentity {
        +MACHINE_ID_HEADER
        +machine_id: String
    }
    HttpClientFactory --> HeaderMap : creates
    HttpClientFactory --> ClientBuilder : configures
    ClientBuilder --> Client : builds
    HeaderMap --> MachineIdentity : contains
```

## Operational Behavior

The module does not own lifecycle management for the returned client. A caller should normally construct one client for the relevant service or operation scope and reuse it for requests that share the same transport policy. Constructing a new client for every individual request would repeat builder setup and may obscure connection and timeout behavior.

Because idle pooling is explicitly disabled, reusing the client does not imply reuse of idle per-host connections. The client remains the configuration boundary for headers, timeout, TLS behavior, and proxy policy, while connection freshness is intentionally prioritized.

## Testing and Verification Guidance

Tests for this module should verify behavior at the construction boundary and, where practical, with a local HTTP or HTTPS test server:

- A valid machine identifier produces a client successfully.
- An invalid header value returns an error containing `Invalid machine ID for header`.
- Requests sent through the client include the machine identity header.
- The configured timeout bounds a request that does not complete.
- The invalid-certificate flag distinguishes strict TLS validation from explicitly permissive behavior.
- Proxy settings do not redirect requests because proxy handling is disabled.
- Idle connection configuration remains set to zero to preserve the fresh-DNS design intent.

Tests should avoid relying on external network services. TLS tests should use controlled certificates, and timeout tests should use a deterministic server that deliberately delays its response.

## Source and Version Context

The implementation is supplied by the OpenFrame OSS Library and is published in the `openframe_agent_lib` Cargo artifact consumed by the OpenFrame client. The repository ecosystem records the upstream library dependency at version `v0.0.5`; the source file used for this module is available at the pinned upstream commit:

[Http Client Factory source](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/clients/http_client_factory.rs)

The module's behavior should be reviewed together with the caller's timeout, TLS, machine identity, and endpoint configuration. Those caller-specific choices are outside the factory itself.
