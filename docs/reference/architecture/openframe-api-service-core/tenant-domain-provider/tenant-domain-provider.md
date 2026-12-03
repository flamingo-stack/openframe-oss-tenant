# Tenant Domain Provider

The Tenant Domain Provider module supplies the API service with the tenant domain associated with the current HTTP request. It is implemented by `GatewayTenantDomainProvider`, a Spring component from the OpenFrame OSS Library's `openframe-api-service-core` artifact.

The provider reads the `X-Tenant-Domain` header that the shared gateway adds after resolving the request host to a tenant domain. It returns an empty result when no servlet request is available or when the header is absent, allowing the broader tenant-domain resolution flow to apply its fallback behavior.

## Purpose and Scope

The Tenant Domain Provider has one focused responsibility:

- Inspect the current Spring request context.
- Confirm that the context represents a servlet request.
- Read the gateway-injected `X-Tenant-Domain` header.
- Return the value as an `Optional<String>`.
- Return `Optional.empty()` when execution is outside an HTTP request or the header is not present.

The module does not resolve a tenant from a database, parse the request host, authenticate the caller, or validate tenant access. Those responsibilities belong to surrounding API and tenant-domain services.

## Library and Runtime Context

This implementation is supplied by the OpenFrame OSS Library and runs inside this repository's `openframe-api` service. The consumed Maven artifact is `com.openframe.oss:openframe-api-service-core`, pinned by this repository at version `7.0.11`.

The implementation source is maintained in the library repository:

[GatewayTenantDomainProvider source](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/tenant/GatewayTenantDomainProvider.java)

## Architecture Overview

`GatewayTenantDomainProvider` implements the `RequestTenantDomainProvider` contract and is registered as a Spring `@Component`. Consumers can therefore depend on the abstraction while Spring supplies this request-aware implementation at runtime.

```mermaid
flowchart LR
    Gateway["Shared Gateway"] -->|"X-Tenant-Domain"| Request["Current HTTP Request"]
    Request --> Context["Spring RequestContextHolder"]
    Context --> Provider["GatewayTenantDomainProvider"]
    Provider --> Contract["RequestTenantDomainProvider"]
    Contract --> TenantFlow["Tenant Domain Resolution Flow"]
    TenantFlow --> Fallback["Tenant Record Fallback"]
```

### Component Responsibilities

| Component | Responsibility |
| --- | --- |
| Shared gateway | Resolves the inbound host to a tenant domain and stamps the request with `X-Tenant-Domain`. |
| Spring request context | Makes request attributes available to code executing during the HTTP request. |
| `GatewayTenantDomainProvider` | Reads the header only when the request context is servlet-based. |
| `RequestTenantDomainProvider` | Defines the provider contract used by tenant-aware API code. |
| Tenant domain resolution flow | Uses the provider result and applies fallback behavior when no gateway value is available. |

## Request Processing Flow

The provider is deliberately passive: it consumes a value established by the gateway rather than independently interpreting the host name.

```mermaid
flowchart TD
    Start["Provider Called"] --> Attributes["Read Request Attributes"]
    Attributes --> ServletCheck{"Servlet Request?"}
    ServletCheck -->|"No"| EmptyOutside["Return Optional.empty()"]
    ServletCheck -->|"Yes"| Header["Read X-Tenant-Domain Header"]
    Header --> HeaderValue{"Header Present?"}
    HeaderValue -->|"No"| EmptyHeader["Return Optional.empty()"]
    HeaderValue -->|"Yes"| Domain["Return Tenant Domain"]
    EmptyOutside --> Fallback["Caller Applies Tenant Record Fallback"]
    EmptyHeader --> Fallback
```

## Component Interaction

The implementation uses three Spring Web request APIs:

1. `RequestContextHolder.getRequestAttributes()` obtains attributes bound to the current execution thread.
2. An `instanceof ServletRequestAttributes` check ensures that the attributes represent an HTTP servlet request.
3. `ServletRequestAttributes.getRequest().getHeader(...)` reads the gateway header.

```mermaid
sequenceDiagram
    participant Caller as Tenant-aware API code
    participant Provider as GatewayTenantDomainProvider
    participant Holder as RequestContextHolder
    participant Request as Servlet request

    Caller->>Provider: currentTenantDomain()
    Provider->>Holder: getRequestAttributes()
    Holder-->>Provider: Request attributes or no context
    alt servlet request is available
        Provider->>Request: getHeader("X-Tenant-Domain")
        Request-->>Provider: Domain or null
        Provider-->>Caller: Optional domain or empty
    else no servlet request
        Provider-->>Caller: Optional.empty()
    end
```

## Trust Boundary

The `X-Tenant-Domain` header is treated as trustworthy within this flow because the shared gateway removes the header from inbound requests before injecting its own resolved value. The gateway derives that value by looking up the request `Host` against `tenants.domain`, so the provider receives the same domain string held by the tenant record.

This trust model depends on requests passing through the shared gateway. The provider itself does not prove that the gateway handled the request, and it does not sanitize or compare the header with another source.

## Non-HTTP Execution

`RequestContextHolder` may not contain servlet request attributes in several valid execution modes:

- Scheduled work.
- NATS consumers.
- Actuator probes.
- Local runs that bypass the shared gateway.

In these cases, the provider returns `Optional.empty()`. The documented surrounding behavior is for `TenantDomainService` to fall back to the tenant record rather than treating the missing request context as an application failure.

## Contract Behavior

| Situation | Provider result | Expected surrounding behavior |
| --- | --- | --- |
| Gateway-handled HTTP request with the header | `Optional` containing the header value | Use the gateway-resolved tenant domain. |
| HTTP request without the header | `Optional.empty()` | Use the tenant-domain fallback path. |
| No request context | `Optional.empty()` | Use the tenant-domain fallback path for background or local execution. |
| Non-servlet request attributes | `Optional.empty()` | Avoid servlet-specific access and use the fallback path. |

## Operational Considerations

### Gateway Ordering

The provider must run after the gateway has resolved the tenant and injected its header if request-based tenant detection is expected. A direct service call, health probe, or local request may legitimately omit the header.

### Header Name Stability

`X-Tenant-Domain` is a shared boundary value between the gateway and API service. Changes to the header name require coordinated changes in the gateway and this provider.

### Thread-Bound Request Context

The provider reads the request context associated with the current execution. Code that moves work to another thread or asynchronous executor should not assume that servlet request attributes remain available. Such work should rely on the tenant information explicitly carried into its operation or on the tenant-record fallback behavior.

### Missing Values Are Expected

An empty result is a normal outcome, not an exceptional condition. Callers should use the `Optional` contract and preserve the fallback behavior instead of assuming every invocation occurs within a gateway-managed request.

## Implementation Sketch

The implementation's behavior can be summarized as follows:

```java
@Component
public class GatewayTenantDomainProvider implements RequestTenantDomainProvider {

    static final String TENANT_DOMAIN_HEADER = "X-Tenant-Domain";

    @Override
    public Optional<String> currentTenantDomain() {
        RequestAttributes attributes = RequestContextHolder.getRequestAttributes();
        if (!(attributes instanceof ServletRequestAttributes servletAttributes)) {
            return Optional.empty();
        }
        return Optional.ofNullable(
            servletAttributes.getRequest().getHeader(TENANT_DOMAIN_HEADER)
        );
    }
}
```

The sketch highlights the key invariants: servlet-context verification precedes request access, a missing header maps to an empty optional, and no exception is required for non-HTTP execution.

## Testing and Verification Guidance

Tests or manual verification for this module should cover the observable contract rather than gateway internals:

1. Bind servlet request attributes containing `X-Tenant-Domain` and verify that the exact header value is returned.
2. Bind servlet request attributes without the header and verify `Optional.empty()`.
3. Clear the request context and verify `Optional.empty()`.
4. Provide non-servlet request attributes and verify that the provider does not attempt servlet access.
5. Verify that the caller's tenant-record fallback is used for empty results.

## Summary

Tenant Domain Provider is a small adapter at the gateway-to-API boundary. It converts a gateway-stamped HTTP header into the `RequestTenantDomainProvider` abstraction, while remaining safe for background execution and requests that bypass the gateway. Its most important design property is graceful absence: missing request context or missing gateway metadata produces an empty optional so the surrounding tenant-domain flow can select its fallback source.
