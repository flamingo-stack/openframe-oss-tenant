# Http Client Factory

The Http Client Factory module creates the outbound HTTP client used by the OpenFrame client agent. Its single public operation, `build_agent_http_client`, centralizes request timeout, machine identity propagation, TLS certificate behavior, proxy bypassing, and connection-pool policy.

The implementation is part of the `openframe_agent_lib` artifact from OpenFrame OSS Library. In this tenant, the artifact is consumed by the OpenFrame client runtime at version `v0.0.5`.

## Purpose And Scope

The Http Client Factory is a narrow construction boundary rather than a request-processing layer. It does not send requests, serialize domain payloads, refresh credentials, or interpret responses. Instead, it returns a configured `reqwest::Client` so the surrounding client modules can perform HTTP operations consistently.

Its responsibilities are:

- Validate and install the machine identifier as a default request header.
- Apply one request timeout to the constructed client.
- Select whether invalid TLS certificates are accepted.
- Disable proxy use for this client.
- Disable idle connection reuse so later requests perform fresh DNS resolution.
- Convert configuration and client-builder failures into `anyhow::Result` errors with context where applicable.

## Module Location And Ownership

| Item | Value |
| --- | --- |
| Source module | `openframe-oss-lib.clients.openframe-client.src.clients.http_client_factory` |
| Public operation | `build_agent_http_client` |
| Source file | `clients/openframe-client/src/clients/http_client_factory.rs` |
| Owning artifact | `openframe_agent_lib` |
| Runtime consumer | OpenFrame client |
| Source revision | `7a569d782b661df3a80986fb78063b66ec1c244b` |

The verified implementation is available in [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/clients/http_client_factory.rs).

## Architecture Overview

The factory sits between client configuration and the HTTP transport. The caller supplies values that represent agent identity, request-duration policy, and TLS policy. The factory translates those values into a reusable `reqwest::Client`.

```mermaid
flowchart LR
    Config["Agent HTTP Configuration"] --> Factory["Http Client Factory"]
    Identity["Machine Identity"] --> Factory
    Factory --> Client["Configured reqwest Client"]
    Client --> Transport["Outbound Agent Requests"]
    Header["Default Machine ID Header"] -.-> Client
    TLS["TLS Certificate Policy"] -.-> Client
    Network["Proxy and DNS Policy"] -.-> Client
```

The module is used alongside the broader OpenFrame client-core runtime. Authentication, registration, tool API, and remote-access clients may use the resulting transport, but the provided component code does not establish which of those modules call the factory directly. Their domain behavior remains outside this module.

## Public API

### `build_agent_http_client`

```rust
pub fn build_agent_http_client(
    machine_id: &str,
    timeout: Duration,
    accept_invalid_certs: bool,
) -> Result<Client>
```

The function accepts three inputs:

| Parameter | Meaning | Applied To |
| --- | --- | --- |
| `machine_id` | Agent machine identity inserted into the default headers | Every request created from the returned client |
| `timeout` | Request timeout supplied to the HTTP builder | The `reqwest::Client` timeout policy |
| `accept_invalid_certs` | Whether certificate validation errors are ignored | The client TLS policy |

On success, the function returns a fully built `reqwest::Client`. On failure, it returns an `anyhow::Error` through `anyhow::Result<Client>`.

## Construction Flow

The implementation performs construction in a deterministic sequence:

1. Create an empty `HeaderMap`.
2. Convert `machine_id` into a `HeaderValue`.
3. Insert that value under the shared `MACHINE_ID_HEADER` constant.
4. Start a `reqwest::Client::builder()`.
5. Apply the supplied timeout.
6. Install the header map as the builder's default headers.
7. Apply the requested invalid-certificate policy.
8. Disable proxy handling with `no_proxy()`.
9. Set the maximum number of idle connections per host to zero.
10. Build and return the client.

```mermaid
flowchart TD
    Start["Receive machine ID, timeout, and TLS policy"] --> Headers["Create Header Map"]
    Headers --> Convert["Convert Machine ID to Header Value"]
    Convert --> Valid{{"Header Value Valid?"}}
    Valid -->|"No"| HeaderError["Return Invalid Machine ID Error"]
    Valid -->|"Yes"| Insert["Insert Machine ID Header"]
    Insert --> Builder["Create reqwest Client Builder"]
    Builder --> Policies["Apply Timeout, TLS, Proxy, and Pool Policies"]
    Policies --> Build["Build Client"]
    Build --> Result{{"Build Successful?"}}
    Result -->|"No"| BuildError["Return Builder Error"]
    Result -->|"Yes"| Done["Return Configured Client"]
```

## Header Propagation

The machine identifier is converted with `HeaderValue::from_str`. If the value is not valid for an HTTP header, conversion fails and the function returns immediately with the context message `Invalid machine ID for header`.

When conversion succeeds, the header is installed as a default header on the client. This means callers do not need to add the machine identity separately for each request made through the returned client. The exact wire header name is defined by the shared `MACHINE_ID_HEADER` constant in the OpenFrame client services module; this factory imports and uses that constant rather than duplicating the name.

```mermaid
sequenceDiagram
    participant Caller as Client Module
    participant Factory as Http Client Factory
    participant Headers as Header Map
    participant Http as reqwest Client

    Caller->>Factory: build_agent_http_client(machine_id, timeout, tls_policy)
    Factory->>Headers: Convert machine_id to HeaderValue
    alt Invalid header value
        Headers-->>Factory: Conversion error
        Factory-->>Caller: anyhow error with context
    else Valid header value
        Headers-->>Factory: Header value
        Factory->>Http: Set default machine identity header
        Http-->>Factory: Built client
        Factory-->>Caller: Configured client
    end
```

## Transport Policies

### Request Timeout

The supplied `Duration` is passed directly to `ClientBuilder::timeout`. The factory does not calculate, override, or vary the timeout by endpoint. Endpoint-specific behavior, if required, must be implemented by the caller or by a different client configuration boundary.

### TLS Certificate Validation

The `accept_invalid_certs` boolean is passed directly to `danger_accept_invalid_certs`.

- `false` preserves normal certificate validation behavior.
- `true` permits certificates that the standard validation process would reject.

Because accepting invalid certificates weakens TLS server authentication, callers should enable it only for an intentional, controlled environment such as a local or explicitly configured deployment. The factory exposes this decision but does not determine when it is appropriate.

### Proxy Bypass

Calling `no_proxy()` disables proxy use for the constructed client. Requests made through this client therefore use direct network connections rather than environment or system proxy configuration handled by the builder.

This policy is applied uniformly at construction time. The function does not expose a per-request proxy override.

### Connection Pooling And DNS Refresh

The factory sets `pool_max_idle_per_host(0)`. The source comment explains the intent: disable idle connection pooling so each request is forced to perform a fresh DNS lookup.

This policy favors endpoint re-resolution over connection reuse. It can be important when the agent communicates with infrastructure whose service address may change, but it can also increase connection setup overhead. The factory deliberately makes this trade-off centrally for all clients it creates.

## Error Behavior

The function has two observable error paths:

| Failure Point | Cause | Result |
| --- | --- | --- |
| Header conversion | `machine_id` cannot be represented as an HTTP header value | An `anyhow` error with `Invalid machine ID for header` context |
| Client construction | `reqwest` rejects the configured builder | The builder error is propagated through `anyhow::Result` |

There is no retry, fallback client, logging, or error suppression in this module. Consumers receive the construction failure and decide whether to abort initialization, report diagnostics, or retry at a higher level.

## Component Dependencies

```mermaid
flowchart TD
    Factory["build_agent_http_client"] --> Anyhow["anyhow Result and Context"]
    Factory --> Reqwest["reqwest Client Builder"]
    Factory --> Headers["reqwest HeaderMap and HeaderValue"]
    Factory --> Duration["std Duration"]
    Factory --> MachineHeader["MACHINE_ID_HEADER"]
```

The dependencies have distinct roles:

- `anyhow` supplies the result type and adds human-readable context to machine ID conversion failures.
- `reqwest` supplies the HTTP client, header types, and builder policies.
- `std::time::Duration` represents the caller-selected timeout.
- `MACHINE_ID_HEADER` supplies the shared protocol header identity used by the OpenFrame client.

## Runtime Data Flow

Once created, the client carries the default machine identity and transport policies into each request. The factory itself is not involved in subsequent request execution.

```mermaid
flowchart LR
    Caller["OpenFrame Client Caller"] --> Request["HTTP Request"]
    Request --> Defaults["Default Headers and Client Policies"]
    Defaults --> Direct["Direct Network Connection"]
    Direct --> Server["OpenFrame Service Endpoint"]
    Server --> Response["HTTP Response"]
    Response --> Caller
```

The data flow should be understood as transport-level behavior only. Authentication tokens, registration payloads, tool assets, remote-access commands, and response models belong to their respective client modules and are not assembled by this factory.

## Security Considerations

- Treat `machine_id` as protocol identity data. Invalid values are rejected instead of being silently rewritten.
- Keep certificate validation enabled unless an explicitly justified deployment requirement calls for the relaxed mode.
- Review the consequences of `no_proxy()` in networks that require outbound traffic to pass through a controlled proxy.
- Ensure that any request credentials added by callers are handled by the relevant authentication module and are not confused with the machine identity header.
- Consider the operational cost of disabled idle pooling when changing this module: fresh DNS resolution improves address agility but may increase latency and connection churn.

## Operational Guidance

When diagnosing client connectivity, inspect the values supplied to the factory and the resulting environment in this order:

1. Confirm that the machine identifier is present and valid as an HTTP header value.
2. Confirm that the timeout is appropriate for the target operation.
3. Confirm whether invalid certificate acceptance is intentionally enabled.
4. Confirm that direct connectivity is expected because proxy handling is disabled.
5. Account for fresh DNS resolution and connection establishment on each request when evaluating latency.
6. Handle the returned construction error at the client initialization boundary; this module does not provide a recovery strategy.

## Design Characteristics

The Http Client Factory is intentionally small and policy-focused:

- **Centralized:** transport defaults are applied once instead of being repeated across client implementations.
- **Explicit:** identity, timeout, and TLS behavior are passed as parameters.
- **Fail-fast:** invalid header data and builder failures prevent creation of a partially configured client.
- **Reusable:** the returned `reqwest::Client` can be shared by higher-level operations.
- **Environment-aware by policy:** proxy bypass and DNS refresh are deliberate defaults, not accidental side effects.

## Source Reference

The implementation documented here is defined in the OpenFrame OSS Library source file [http_client_factory.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/clients/http_client_factory.rs).