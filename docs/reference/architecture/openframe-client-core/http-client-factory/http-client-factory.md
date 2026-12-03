# Http Client Factory

The Http Client Factory module creates the configured `reqwest` HTTP client used by the OpenFrame client agent. It centralizes four transport concerns: the request timeout, the machine identity header, TLS certificate validation behavior, and connection-pool behavior.

The module is implemented in the OpenFrame OSS Library and is consumed at runtime by the `openframe-client` component of OpenFrame OSS Tenant. The source artifact is `openframe_agent_lib` from OpenFrame OSS Library.

## Purpose

`build_agent_http_client` converts agent-level connection settings into a ready-to-use `reqwest::Client`:

- Adds the machine identifier to every request through the shared `MACHINE_ID_HEADER` header name.
- Applies the caller-provided request timeout.
- Enables or disables acceptance of invalid TLS certificates according to the caller's explicit setting.
- Disables proxy use with `no_proxy()`.
- Disables idle connection reuse per host so subsequent requests perform fresh DNS resolution.
- Returns construction errors rather than returning a partially configured client.

The factory does not perform a request, authenticate a session, refresh credentials, or construct service-specific URLs. Those responsibilities belong to the client services that use the returned HTTP client.

## Location And Ownership

| Item | Value |
| --- | --- |
| Runtime consumer | OpenFrame OSS Tenant `openframe-client` |
| Defining repository | [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib) |
| Source file | `clients/openframe-client/src/clients/http_client_factory.rs` |
| Source revision | `7a569d782b661df3a80986fb78063b66ec1c244b` |
| Artifact | `openframe_agent_lib` |
| Repository dependency version | `v0.0.5` in the tenant ecosystem metadata |
| Public function | `build_agent_http_client` |

[View the verified source file](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/clients/http_client_factory.rs).

## Architecture Overview

The module is a narrow boundary between agent configuration and the asynchronous HTTP transport library. Agent services provide policy values, while `reqwest` owns request execution and connection management.

```mermaid
flowchart LR
    Config["Agent Connection Configuration"] --> Factory["Http Client Factory"]
    Factory --> Header["Default Machine Identity Header"]
    Factory --> Timeout["Request Timeout"]
    Factory --> TLS["TLS Certificate Policy"]
    Factory --> Network["Network Connection Policy"]
    Header --> Client["Configured reqwest Client"]
    Timeout --> Client
    TLS --> Client
    Network --> Client
    Client --> Services["OpenFrame Client Services"]
```

### Component Responsibilities

| Component | Responsibility in this module |
| --- | --- |
| `build_agent_http_client` | Validates the machine identifier, builds the client, and propagates construction failures. |
| `MACHINE_ID_HEADER` | Supplies the shared header name used to identify the agent machine. |
| `HeaderMap` | Stores default headers applied to requests made by the client. |
| `HeaderValue` | Validates that the machine identifier can be represented as an HTTP header value. |
| `reqwest::Client::builder` | Applies transport settings and creates the reusable client. |
| `Duration` | Defines the maximum duration allowed for a request. |

## Public API

### `build_agent_http_client`

```rust
pub fn build_agent_http_client(
    machine_id: &str,
    timeout: Duration,
    accept_invalid_certs: bool,
) -> Result<Client>
```

#### Parameters

| Parameter | Meaning | Operational effect |
| --- | --- | --- |
| `machine_id` | Agent machine identifier | Converted to a `HeaderValue` and installed as a default request header. |
| `timeout` | Request timeout | Passed to the `reqwest` client builder and applies to requests made by the resulting client. |
| `accept_invalid_certs` | TLS validation override | Passed to `danger_accept_invalid_certs`. `true` permits invalid certificates and should be limited to environments that explicitly require it. |

#### Return Value

On success, the function returns a configured `reqwest::Client` wrapped in `anyhow::Result`.

On failure, it returns an error when either of these operations fails:

1. The machine identifier cannot be converted into a valid HTTP header value. The error is annotated with `Invalid machine ID for header`.
2. `reqwest::ClientBuilder::build` cannot construct the client.

## Client Configuration

The builder applies settings in a deliberate order:

1. Create an empty `HeaderMap`.
2. Convert `machine_id` into a `HeaderValue`.
3. Insert the value using `MACHINE_ID_HEADER`.
4. Set the request timeout.
5. Install the default headers.
6. Apply the invalid-certificate policy.
7. Disable proxy use.
8. Set the per-host idle-pool limit to zero.
9. Build and return the client.

```mermaid
flowchart TD
    Start["Receive machine_id, timeout, and TLS policy"] --> Headers["Create HeaderMap"]
    Headers --> Validate["Convert machine_id to HeaderValue"]
    Validate --> Valid{{"Header value valid?"}}
    Valid -->|"No"| HeaderError["Return annotated header error"]
    Valid -->|"Yes"| Insert["Insert MACHINE_ID_HEADER"]
    Insert --> Builder["Configure reqwest ClientBuilder"]
    Builder --> Build["Build client"]
    Build --> Built{{"Client built?"}}
    Built -->|"No"| BuildError["Return builder error"]
    Built -->|"Yes"| Done["Return configured Client"]
```

## Request Data Flow

The machine identifier is configured once as a default header. The factory therefore does not need to add the identifier separately at each call site. Every request created from the returned client inherits that default header unless a caller explicitly overrides or removes it.

```mermaid
sequenceDiagram
    participant Service as OpenFrame Client Service
    participant Factory as Http Client Factory
    participant Client as reqwest Client
    participant Server as OpenFrame Server
    Service->>Factory: Provide machine_id, timeout, and TLS policy
    Factory->>Client: Build client with default header and transport policy
    Factory-->>Service: Return Client or error
    Service->>Client: Create and send request
    Client->>Server: Request with machine identity header
    Server-->>Client: HTTP response
    Client-->>Service: Response or transport error
```

## Network Behavior

### Machine Identity

The function imports `MACHINE_ID_HEADER` from the client services module instead of hard-coding a header name. This keeps the factory aligned with the rest of the OpenFrame client and avoids divergent spellings across service clients.

The machine identifier is validated by `HeaderValue::from_str`. Values that contain characters disallowed by HTTP header-value rules cause client construction to fail before any network request is attempted.

### Timeout

The caller supplies a `Duration`, so timeout selection remains outside the factory. The value is passed directly to `ClientBuilder::timeout`. Callers should choose a duration appropriate for the operation and account for the fact that this client may be shared by multiple service operations.

### TLS Certificate Validation

The `accept_invalid_certs` flag is passed directly to `danger_accept_invalid_certs`:

- `false` preserves normal certificate validation and is the secure default for production deployments.
- `true` permits invalid TLS certificates and can expose traffic to impersonation or interception. It should be used only for controlled development, local, or explicitly provisioned certificate environments.

The factory does not inspect the server URL or determine why certificate validation is being relaxed.

### Proxy And DNS Behavior

`no_proxy()` disables proxy use for requests made by this client. The factory therefore creates a direct connection path rather than honoring configured HTTP proxy settings.

`pool_max_idle_per_host(0)` disables idle connection retention per host. The source comment explains the intent: force a fresh DNS lookup on each request. This favors endpoint freshness and DNS responsiveness over connection reuse. It can increase connection setup overhead and should be considered when diagnosing latency or connection volume.

```mermaid
flowchart LR
    Request["Outgoing Request"] --> Proxy["Proxy Policy"]
    Proxy -->|"no_proxy"| Direct["Direct Host Connection"]
    Direct --> Pool["Idle Pool Limit: Zero"]
    Pool --> DNS["Fresh DNS Lookup"]
    DNS --> TLSCheck["TLS Certificate Policy"]
    TLSCheck --> Remote["Remote Endpoint"]
```

## Error Handling

The function uses `anyhow::Result` so callers can propagate a single error type through service initialization and startup flows.

### Invalid Machine Identifier

Failure occurs during `HeaderValue::from_str(machine_id)`. The error is wrapped with context so logs can distinguish malformed identity data from later client-builder failures.

This failure is deterministic for a given identifier. Retrying the factory without changing the input is not expected to help.

### Client Builder Failure

Failure can occur when `reqwest` cannot build the client from the supplied settings or environment. The builder error is returned through the same result path without additional local transformation.

This error may be environmental or dependency-specific. Callers should preserve the original error chain when logging or reporting startup failures.

## Security Considerations

- Treat `machine_id` as identity-bearing data. Do not log it unnecessarily or replace it with an unvalidated value after the client is created.
- Keep `accept_invalid_certs` disabled in production unless a documented trust model requires otherwise.
- Because `no_proxy()` bypasses proxy configuration, verify that direct egress is allowed and observable in the deployment environment.
- A zero idle connection pool causes new connection establishment more often. Ensure TLS and server-side rate limits can accommodate the selected request pattern.
- The factory configures a transport client but does not provide authentication. Authentication headers, tokens, or request signing must be supplied by the higher-level client services that issue requests.

## Integration Boundaries

The module is part of the Rust OpenFrame client library rather than one of the Java tenant services. Its closest runtime boundary is the `openframe-client` agent, which uses HTTP-based client operations alongside its broader service and messaging responsibilities.

The module should remain small and policy-oriented:

- Configuration services should decide the machine identifier, timeout, and certificate policy.
- The factory should translate those values into transport configuration.
- Domain clients should use the returned `Client` for their endpoint-specific requests.
- Authentication and response interpretation should remain in their respective client or service modules.

The supplied code-graph snapshot identifies the function definition in OpenFrame OSS Library but does not expose direct callers or tests in the visible graph. Because graph coverage is partial, that absence should not be interpreted as proof that no callers exist.

## Operational Guidance

When diagnosing failures involving this module, inspect the problem in this order:

1. Confirm that the machine identifier is present and valid as an HTTP header value.
2. Confirm that the timeout is nonzero and appropriate for the operation.
3. Check whether invalid certificates are intentionally enabled and whether the endpoint's certificate chain is expected.
4. Confirm that direct network access is available because proxy use is disabled.
5. Check DNS behavior and connection establishment, remembering that idle connections are not retained per host.
6. Preserve the complete `anyhow` error chain from client construction.

## Design Summary

Http Client Factory is intentionally a construction-only module. Its value is consistency: every agent HTTP client created through `build_agent_http_client` receives the same identity propagation, timeout handling, TLS policy, proxy policy, and DNS-refresh behavior. The function returns a fully configured `reqwest::Client` or fails before the client is used, giving higher-level services a clear initialization boundary.