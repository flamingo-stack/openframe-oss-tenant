# Api Tenant Domain Provider

## Overview

The Api Tenant Domain Provider module supplies the tenant domain associated with the current HTTP request. It is implemented by `GatewayTenantDomainProvider`, a Spring component from the OpenFrame OSS Library's `openframe-api-service-core` artifact. In the OpenFrame OSS Tenant service, the component runs with the `openframe-api` service.

The provider reads the `X-Tenant-Domain` request header that the shared gateway adds after resolving the inbound host. It returns the value as an `Optional<String>` when the code is executing inside a servlet request and returns an empty optional when no servlet request is available or when the header is absent.

The implementation is intentionally small and request-scoped in behavior. It does not query a database, call another service, parse the host name, or retain tenant state between requests.

## Module Identity

| Property | Value |
| --- | --- |
| Display name | Api Tenant Domain Provider |
| Java package | `com.openframe.api.tenant` |
| Implementation | `GatewayTenantDomainProvider` |
| Implemented contract | `RequestTenantDomainProvider` |
| Spring stereotype | `@Component` |
| Runtime artifact | `com.openframe.oss:openframe-api-service-core:7.0.11` |
| Consuming service | `openframe-api` |
| Gateway header | `X-Tenant-Domain` |

The implementation source is maintained in the [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/tenant/GatewayTenantDomainProvider.java).

## Responsibilities

The Api Tenant Domain Provider has four responsibilities:

1. Obtain the current request context through Spring's `RequestContextHolder`.
2. Confirm that the context represents a servlet request by checking for `ServletRequestAttributes`.
3. Read the gateway-controlled `X-Tenant-Domain` header.
4. Represent a missing request or missing header as `Optional.empty()`.

It does not establish trust by validating the header itself. The design relies on the shared gateway removing any inbound value for this header and injecting the value it resolved from the request host. Consequently, the provider treats the header as the gateway's tenant-resolution result.

## Architecture Overview

The provider sits between the servlet request context and tenant-aware API services. The gateway resolves a host to a tenant domain, stamps that result on the request, and forwards the request to `openframe-api`. Tenant-aware code asks the `RequestTenantDomainProvider` abstraction for the current domain rather than reading servlet APIs directly.

```mermaid
flowchart LR
    Client["HTTP Client"] --> Gateway["Shared Gateway"]
    Gateway -->|"Resolve Host to Tenant Domain"| Header["X-Tenant-Domain Header"]
    Header --> Api["openframe-api Service"]
    Api --> Provider["GatewayTenantDomainProvider"]
    Provider --> Contract["RequestTenantDomainProvider"]
    Contract --> TenantService["Tenant-Aware Service"]
```

The implementation is supplied by the OpenFrame OSS Library, while the surrounding service is run by OpenFrame OSS Tenant. The module therefore provides a reusable library-level adapter for tenant context rather than defining a tenant database model or a gateway route.

## Component Structure

### GatewayTenantDomainProvider

`GatewayTenantDomainProvider` is a Spring-managed component that implements `RequestTenantDomainProvider`. Its only public behavior is `currentTenantDomain()`.

The implementation uses the following control flow:

```mermaid
flowchart TD
    Start["currentTenantDomain()"] --> ReadContext["Read RequestContextHolder"]
    ReadContext --> IsServlet{{"Servlet Request Context?"}}
    IsServlet -->|"No"| EmptyNoRequest["Return Optional.empty()"]
    IsServlet -->|"Yes"| ReadHeader["Read X-Tenant-Domain Header"]
    ReadHeader --> HeaderPresent{{"Header Present?"}}
    HeaderPresent -->|"No"| EmptyNoHeader["Return Optional.empty()"]
    HeaderPresent -->|"Yes"| ReturnDomain["Return Optional.of(domain)"]
```

### RequestTenantDomainProvider

`RequestTenantDomainProvider` is the abstraction consumed by tenant-aware API logic. The supplied implementation allows that logic to obtain tenant context without depending directly on `HttpServletRequest` or on the gateway implementation.

The interface is part of the OpenFrame API service-core contract. Its concrete gateway-backed implementation is `GatewayTenantDomainProvider`.

## Request Processing Flow

A normal gateway-mediated request follows this sequence:

```mermaid
sequenceDiagram
    participant Client as HTTP Client
    participant Gateway as Shared Gateway
    participant API as openframe-api
    participant Provider as Tenant Domain Provider
    participant Service as Tenant-Aware Service
    Client->>Gateway: Send request with host
    Gateway->>Gateway: Resolve host to tenant domain
    Gateway->>API: Forward request with X-Tenant-Domain
    API->>Provider: Request current tenant domain
    Provider->>Provider: Read servlet request attributes
    Provider-->>API: Return Optional containing domain
    API->>Service: Apply tenant context
    Service-->>Client: Return API response
```

The provider does not create the header. It only reads the header already present on the current servlet request. Header injection and host-to-tenant resolution are gateway responsibilities.

## Context Availability And Fallbacks

The provider supports both request-bound and non-request execution environments:

| Execution context | Result | Interpretation |
| --- | --- | --- |
| Gateway-forwarded servlet request with a header | `Optional` containing the header value | Use the gateway-resolved tenant domain |
| Servlet request without the header | `Optional.empty()` | No gateway-provided tenant context is available |
| Scheduled work | `Optional.empty()` | No current servlet request exists |
| NATS consumer | `Optional.empty()` | Message processing is not servlet-bound |
| Actuator probe or local request that bypasses the gateway | `Optional.empty()` | Gateway tenant context is unavailable |

The class-level documentation states that `TenantDomainService` falls back to the tenant record when the provider has no request-derived value. This means callers must handle an empty optional rather than assuming every execution path has an HTTP tenant header.

## Detailed Behavior

### Request Context Lookup

`RequestContextHolder.getRequestAttributes()` returns the attributes bound to the current thread. The provider checks whether the returned object is a `ServletRequestAttributes` instance. This prevents servlet-specific access when the call occurs outside an HTTP servlet request.

### Header Lookup

For a servlet request, the provider reads the exact header name stored in `TENANT_DOMAIN_HEADER`:

```java
static final String TENANT_DOMAIN_HEADER = "X-Tenant-Domain";
```

`HttpServletRequest.getHeader` returns a string or `null`. The provider converts that result with `Optional.ofNullable`, preserving absence without exposing `null` to callers.

### No Local State

The component stores no mutable fields and does not cache the tenant domain. Each invocation reads the current request context and header. This avoids carrying one request's tenant identity into another request or into background work.

## Trust Boundary

The trust model is established before this module runs:

```mermaid
flowchart TD
    Incoming["Inbound Request"] --> Strip["Gateway Removes Client X-Tenant-Domain"]
    Strip --> Resolve["Gateway Resolves Request Host"]
    Resolve --> Inject["Gateway Injects Resolved Domain"]
    Inject --> Forward["Forward to openframe-api"]
    Forward --> Provider["Provider Reads Header"]
```

The provider itself does not verify that the header matches the host, look up the tenant, or authenticate the gateway. If the service is exposed through a path that does not provide the gateway's header, the provider correctly reports no request-derived tenant domain and the higher-level fallback behavior applies.

## Dependency Relationships

The module has a narrow dependency surface:

| Dependency | Role |
| --- | --- |
| `RequestTenantDomainProvider` | Contract implemented by the provider |
| `RequestContextHolder` | Access to request attributes bound to the current execution context |
| `RequestAttributes` | Common Spring request-context type |
| `ServletRequestAttributes` | Servlet-specific request wrapper used for safe type checking |
| `HttpServletRequest` | Source of the `X-Tenant-Domain` header |
| Spring `@Component` | Registers the implementation for dependency injection |

```mermaid
flowchart LR
    Provider["GatewayTenantDomainProvider"] --> Contract["RequestTenantDomainProvider"]
    Provider --> ContextHolder["RequestContextHolder"]
    ContextHolder --> Attributes["RequestAttributes"]
    Attributes --> ServletAttributes["ServletRequestAttributes"]
    ServletAttributes --> Request["HttpServletRequest"]
    Request --> Header["X-Tenant-Domain"]
```

The broader `openframe-api-service-core` module contains API configuration, controllers, data fetchers, data loaders, DTOs, relay support, domain validation, and other service components. Those areas are outside this provider's implementation boundary; this module contributes only the request-tenant lookup adapter.

## Integration Guidance

### Calling The Provider

Consumers should depend on `RequestTenantDomainProvider` rather than constructing `GatewayTenantDomainProvider` directly. The abstraction keeps tenant-aware code independent from servlet implementation details and allows the application to supply a different provider in another runtime.

Conceptually, consumers should treat the result as optional:

```java
Optional<String> tenantDomain = requestTenantDomainProvider.currentTenantDomain();
if (tenantDomain.isPresent()) {
    // Use the gateway-resolved tenant domain.
} else {
    // Apply the caller's documented non-request fallback.
}
```

The fallback branch is important for scheduled jobs, NATS consumers, actuator requests, local runs, and any request that did not pass through the shared gateway.

### Gateway Requirements

For the provider to return a domain during a normal API request, the gateway must:

1. Remove any client-supplied `X-Tenant-Domain` value.
2. Resolve the request host to the tenant domain.
3. Add its resolved value as `X-Tenant-Domain` before forwarding the request.

The provider does not define or expose an HTTP route. It is a component used by the API service after routing has already occurred.

## Operational Considerations

- **Background execution:** Do not expect a servlet request to be available in scheduled jobs or message consumers.
- **Local development:** Direct requests to the API may produce an empty result unless they are routed through a gateway that injects the header.
- **Actuator traffic:** Health and actuator probes can bypass gateway tenant resolution and therefore receive an empty optional.
- **Thread context:** The provider reads Spring's thread-bound request context at call time. Code that moves work to another thread should not assume that the original servlet context is present.
- **Tenant isolation:** Higher-level tenant resolution must define the fallback and ensure that an absent domain cannot accidentally become an unscoped tenant query.
- **Header handling:** Callers should use the exact `X-Tenant-Domain` name and should not treat a client-provided copy as authoritative.

## Testing Focus

Tests for this module should verify the observable contract rather than implementation details:

1. A servlet request containing `X-Tenant-Domain` returns the expected domain.
2. A servlet request without the header returns `Optional.empty()`.
3. No bound request attributes return `Optional.empty()`.
4. Non-servlet request attributes return `Optional.empty()`.
5. The provider does not retain a value after the request context changes or is cleared.
6. Consumers correctly execute their documented fallback when the optional is empty.

A useful test setup binds and clears request attributes around each test so that request context cannot leak between cases.

## Failure And Boundary Analysis

| Condition | Provider behavior | Responsibility after the call |
| --- | --- | --- |
| Gateway supplies a non-null header | Returns the supplied string | Tenant-aware caller uses or validates it according to its contract |
| Header is absent | Returns an empty optional | Higher-level tenant service applies fallback behavior |
| No request context | Returns an empty optional | Background-task caller supplies an appropriate tenant context or fallback |
| Request context is not servlet-based | Returns an empty optional | Non-HTTP integration handles tenant identity separately |
| Gateway is misconfigured | Usually appears as an absent or incorrect header | Gateway and deployment configuration must be corrected |

## Summary

The Api Tenant Domain Provider is a small but important tenant-context adapter. It converts the shared gateway's `X-Tenant-Domain` request metadata into the `RequestTenantDomainProvider` abstraction used by the API service. Its servlet-type guard and `Optional` return value make the behavior explicit across HTTP, background, messaging, probe, and local execution paths. Tenant resolution, header trust establishment, and fallback lookup remain responsibilities of the gateway and higher-level tenant services.
