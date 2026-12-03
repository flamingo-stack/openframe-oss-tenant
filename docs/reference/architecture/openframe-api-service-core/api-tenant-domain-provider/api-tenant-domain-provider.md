# Api Tenant Domain Provider

The Api Tenant Domain Provider module supplies the tenant domain associated with the current HTTP request. It is implemented by `GatewayTenantDomainProvider`, a Spring component from the OpenFrame OSS Library and consumed by this repository's `openframe-api` service.

The provider is intentionally small: it reads the tenant domain that the shared gateway places in the `X-Tenant-Domain` request header and exposes the value through the `RequestTenantDomainProvider` contract. When no servlet request is available, or when the header is absent, it returns an empty result so downstream tenant resolution can use its fallback behavior.

## Module Scope

The Api Tenant Domain Provider module contains one core component:

| Component | Responsibility |
| --- | --- |
| `GatewayTenantDomainProvider` | Reads the gateway-injected tenant domain from the current servlet request and returns it as an optional value. |

The implementation is supplied by the `com.openframe.oss:openframe-api-service-core` artifact at version `7.0.11`. The source is maintained in the [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/tenant/GatewayTenantDomainProvider.java).

## Architectural Role

The provider is an adapter between Spring's request context and the API service's tenant-domain abstraction. It does not parse the host name, query a database, authenticate a user, or select a tenant record. Instead, the gateway performs host-to-tenant-domain resolution before forwarding the request, and this component retrieves the resulting value at the API boundary.

```mermaid
flowchart LR
    Client["HTTP Client"] --> Gateway["Shared Gateway"]
    Gateway -->|"X-Tenant-Domain"| Api["openframe-api"]
    Api --> Provider["GatewayTenantDomainProvider"]
    Provider --> Contract["RequestTenantDomainProvider"]
    Contract --> Tenant["Tenant Resolution"]
```

This separation keeps gateway-specific request handling out of tenant services while preserving a single tenant-domain contract for both request-scoped and non-request-scoped execution.

## Request Trust Boundary

The `X-Tenant-Domain` header is treated as trustworthy only because of the gateway's handling of it:

1. The gateway removes the same header from inbound client requests.
2. The gateway resolves the incoming request `Host` against its tenant-domain configuration.
3. The gateway injects the resolved `tenants.domain` value into the forwarded request.
4. `GatewayTenantDomainProvider` reads that injected value without re-resolving the host.

Consequently, the API service relies on the gateway as the authority for the forwarded header. Direct requests that bypass the gateway do not receive this trust guarantee and may produce an empty result or an untrusted locally supplied header, depending on how the service is exposed. Production routing should therefore ensure that tenant-aware API traffic enters through the shared gateway.

## Component Design

`GatewayTenantDomainProvider` is a Spring `@Component` and implements `RequestTenantDomainProvider`. Its `currentTenantDomain()` method performs two checks:

1. It obtains the current request attributes from `RequestContextHolder`.
2. It verifies that the attributes are `ServletRequestAttributes`.
3. If the current execution is not associated with a servlet request, it returns `Optional.empty()`.
4. Otherwise, it reads `X-Tenant-Domain` from the servlet request and wraps the value with `Optional.ofNullable`.

```mermaid
flowchart TD
    Start["currentTenantDomain()"] --> Attributes["Read RequestContextHolder"]
    Attributes --> ServletCheck{"Servlet request available?"}
    ServletCheck -->|"No"| Empty["Return Optional.empty()"]
    ServletCheck -->|"Yes"| Header["Read X-Tenant-Domain"]
    Header --> Present{"Header present?"}
    Present -->|"No"| Empty
    Present -->|"Yes"| Value["Return Optional.of(domain)"]
```

The method does not throw when called outside a request. This is important because the same application can execute scheduled work, message consumers, startup tasks, health probes, and local requests that do not have servlet request attributes.

## Runtime Behavior

### Request-Scoped Execution

For a request forwarded by the shared gateway, `RequestContextHolder.getRequestAttributes()` resolves to `ServletRequestAttributes`. The provider reads the gateway's `X-Tenant-Domain` header and returns the domain as a non-empty optional.

The returned value is the domain string already associated with the tenant record. No additional normalization or host parsing occurs in this module.

### Non-Request Execution

For scheduled jobs, NATS consumers, asynchronous work without propagated servlet attributes, and other background execution, the current request attributes are not servlet request attributes. The provider returns `Optional.empty()`.

The same empty result applies when a servlet request exists but does not contain `X-Tenant-Domain`, such as an actuator probe, a direct local run, or a request that bypassed the shared gateway.

### Fallback Resolution

The provider deliberately does not decide what an absent domain means. `TenantDomainService` is responsible for falling back to the tenant record when the provider returns an empty optional. This keeps request-context discovery separate from tenant persistence and fallback policy.

```mermaid
sequenceDiagram
    participant Gateway as Shared Gateway
    participant Api as openframe-api
    participant Provider as GatewayTenantDomainProvider
    participant Service as TenantDomainService

    Gateway->>Api: Forward request with X-Tenant-Domain
    Api->>Provider: currentTenantDomain()
    Provider-->>Api: Optional containing tenant domain
    Api->>Service: Resolve tenant using domain
    Service-->>Api: Tenant record

    Note over Provider,Service: Without a servlet request or header, the provider returns an empty optional and the service uses its tenant-record fallback.
```

## Dependencies And Collaborators

The component has a narrow dependency surface:

| Dependency | Role |
| --- | --- |
| `RequestTenantDomainProvider` | Application-level contract implemented by the provider. |
| `RequestContextHolder` | Spring access point for the request attributes bound to the current execution. |
| `ServletRequestAttributes` | Servlet-specific request wrapper used to obtain the HTTP request. |
| `HttpServletRequest` | Source of the `X-Tenant-Domain` header. |
| `TenantDomainService` | Downstream fallback owner when the provider returns no domain. |

The provider has no direct dependency on a tenant repository, gateway client, database, cache, or network service. Its result is derived entirely from the current execution context.

## Data Flow And Contract

The data flow is intentionally one-way:

```mermaid
flowchart TD
    Host["Incoming Host"] --> GatewayLookup["Gateway tenant lookup"]
    GatewayLookup --> Stamp["Gateway stamps X-Tenant-Domain"]
    Stamp --> Request["Forwarded HTTP request"]
    Request --> Context["Spring servlet request context"]
    Context --> Read["GatewayTenantDomainProvider reads header"]
    Read --> Optional["Optional tenant domain"]
    Optional --> Resolution["Tenant-domain resolution"]
```

The method's effective contract is:

| Condition | Result |
| --- | --- |
| Current attributes are not servlet request attributes | `Optional.empty()` |
| Servlet request exists without `X-Tenant-Domain` | `Optional.empty()` |
| Servlet request contains `X-Tenant-Domain` | An optional containing the header value |

The implementation preserves the header value as received. Whitespace trimming, validation, canonicalization, and tenant-record verification belong to other layers if required by the surrounding service contract.

## Security Considerations

The gateway-header model provides a clear trust boundary but depends on deployment topology:

- The gateway must strip any client-supplied `X-Tenant-Domain` header before adding its resolved value.
- The API service should not expose a tenant-aware route directly to untrusted clients if direct header injection is possible.
- Internal callers that bypass the gateway should use the supported tenant-resolution fallback rather than assuming the header exists.
- Tests and local development should distinguish gateway-forwarded requests from direct requests so header trust is not accidentally generalized.
- The provider itself does not authenticate the caller or authorize access to the selected tenant; those responsibilities remain with the API security and authorization layers.

## Operational Scenarios

| Scenario | Provider behavior | Expected downstream behavior |
| --- | --- | --- |
| Normal gateway-routed API request | Returns the stamped tenant domain | Resolve the request against that tenant |
| Actuator or health probe | Usually returns empty | Use probe-specific behavior without tenant context |
| Local direct API request | Returns the header if present, otherwise empty | Use local configuration or tenant-record fallback |
| Scheduled task | Returns empty | Resolve from explicit task context or persisted tenant data |
| NATS consumer | Returns empty | Use message-provided or persisted tenant context |
| Malformed or unexpected header | Returns the raw header value | Validation and rejection must occur downstream if required |

## Testing Guidance

Tests for the module should focus on the request-context boundary rather than infrastructure integration:

1. Bind servlet request attributes containing `X-Tenant-Domain` and verify that the returned optional contains the exact value.
2. Bind servlet request attributes without the header and verify an empty optional.
3. Clear request attributes and verify that background execution returns an empty optional without throwing.
4. Use non-servlet request attributes and verify that they are treated as request-less for this provider.
5. Verify fallback behavior at the tenant-domain service boundary for an empty provider result.
6. Verify gateway behavior separately to ensure client-supplied tenant headers are removed and replaced with the gateway-resolved value.

The provider's small surface makes it suitable for deterministic unit tests using mocked or manually bound Spring request attributes.

## Limitations And Extension Points

The module intentionally does not provide:

- Host-to-domain lookup
- Tenant persistence access
- Header validation or canonicalization
- Authentication or authorization
- Request-context propagation into asynchronous work
- Tenant context extraction from NATS messages or scheduled-job metadata

If background execution needs tenant context, it should supply that context through an execution-specific mechanism rather than relying on `RequestContextHolder`. If gateway behavior changes, the header constant and trust assumptions must be updated together with the gateway configuration and any integration tests.

## Summary

Api Tenant Domain Provider is the request-context adapter used by `openframe-api` to obtain a gateway-resolved tenant domain. It reads `X-Tenant-Domain` only when a servlet request is available, returns an optional result for safe use across request and background execution, and leaves tenant fallback and validation to the surrounding service layers. The runtime implementation comes from the OpenFrame OSS Library's `openframe-api-service-core` artifact version `7.0.11`.
