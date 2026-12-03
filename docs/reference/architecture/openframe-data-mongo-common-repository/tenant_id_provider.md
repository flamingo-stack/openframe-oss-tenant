# Tenant Id Provider

The Tenant Id Provider module supplies the tenant identifier used by the MongoDB data layer when no application-specific provider has been registered. It is implemented by `DefaultTenantIdProvider`, a Spring service from the upstream OpenFrame OSS Library artifact `com.openframe.oss:openframe-data-mongo-common` at version `7.0.11`.

The implementation is intentionally small: it reads `TENANT_ID` from Spring configuration and returns that value through the `TenantIdProvider` contract. If the property is not configured, it uses `oss` as the default tenant identifier.

## Module Context

Tenant Id Provider belongs to the `openframe-data-mongo-common` library rather than to an application service in this repository. The tenant repository consumes that library at runtime. The provider gives shared persistence code a stable tenant-resolution abstraction without forcing every application to define its own implementation.

The implementation source is available in the upstream library:

- [DefaultTenantIdProvider.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-common/src/main/java/com/openframe/data/service/DefaultTenantIdProvider.java)

## Responsibilities

The module has four responsibilities:

1. Register a default provider as a Spring service.
2. Read the `TENANT_ID` configuration property.
3. Use `oss` when `TENANT_ID` is not supplied.
4. Allow an application-specific `TenantIdProvider` bean to replace the default.

It does not connect to MongoDB, validate tenant identifiers, persist tenant state, or expose an HTTP endpoint. Those concerns remain in the consuming data and application layers.

## Architecture Overview

The provider sits between Spring configuration and consumers of the `TenantIdProvider` abstraction. The upstream library supplies the implementation, while the tenant service supplies the runtime configuration.

```mermaid
flowchart LR
    Config["Spring Configuration"] -->|"TENANT_ID"| Provider["Default Tenant Id Provider"]
    Provider -->|"implements"| Contract["Tenant Id Provider Contract"]
    Contract --> Consumers["MongoDB Data Layer Consumers"]
    Override["Application Specific Provider"] -.->|"replaces when present"| Provider
```

### Ownership and Runtime Location

- **Implementation:** `com.openframe.data.service.DefaultTenantIdProvider`
- **Upstream module:** `openframe-data-mongo-common`
- **Consumed artifact:** `com.openframe.oss:openframe-data-mongo-common:7.0.11`
- **Framework:** Spring Boot dependency injection and configuration
- **Configuration key:** `TENANT_ID`
- **Fallback value:** `oss`

## Core Component

### Default Tenant Id Provider

`DefaultTenantIdProvider` implements the `TenantIdProvider` interface and exposes one operation, `getTenantId()`.

At construction and dependency-injection time, Spring resolves the field annotated with `@Value("${TENANT_ID:oss}")`. A call to `getTenantId()` then returns the resolved field value without additional transformation or lookup.

The class has these Spring annotations:

- `@Service` registers the class as a Spring-managed service.
- `@ConditionalOnMissingBean` makes it a fallback implementation. Spring creates it only when another `TenantIdProvider` bean is not available, while excluding this class from the condition's candidate set.
- `@Slf4j` adds a logger through Lombok. The current implementation does not log while resolving the tenant ID.

## Configuration Resolution

The configuration expression `${TENANT_ID:oss}` has two parts:

| Element | Meaning |
|---|---|
| `TENANT_ID` | Spring property or environment-backed configuration key to resolve. |
| `oss` | Default value used when the key is absent. |

The value is stored in the provider and returned as-is. There is no trimming, normalization, validation, or conversion to another type in this component.

A deployment can therefore provide a tenant identifier through the application's normal Spring configuration mechanisms. For example, an environment-based deployment can set the variable before starting the service:

```bash
export TENANT_ID=customer-a
```

When the setting is omitted, the provider returns `oss`:

```text
TENANT_ID absent -> oss
TENANT_ID=customer-a -> customer-a
```

The exact behavior of an explicitly supplied empty value depends on how the surrounding Spring environment resolves that property. This class itself does not reject or replace empty values.

## Bean Selection and Override Behavior

The provider is designed for shared-library defaults. `@ConditionalOnMissingBean(value = TenantIdProvider.class, ignored = DefaultTenantIdProvider.class)` expresses the following policy:

1. Look for an application-provided bean implementing `TenantIdProvider`.
2. If one exists, use that provider.
3. If none exists, register `DefaultTenantIdProvider`.
4. Do not treat the default provider itself as an application override.

This allows a tenant-aware application to supply a provider backed by request context, an authenticated principal, a service configuration object, or another tenant-selection mechanism without modifying the upstream library.

```mermaid
flowchart TD
    Start["Spring starts application"] --> Check{{"Custom Tenant Id Provider present?"}}
    Check -->|"Yes"| Custom["Register application provider"]
    Check -->|"No"| Default["Register Default Tenant Id Provider"]
    Custom --> Resolve["Resolve tenant ID through contract"]
    Default --> Resolve
    Resolve --> Data["Use tenant ID in data-layer operations"]
```

## Request And Data Flow

The component does not participate in request handling directly. Its role in a typical flow is configuration resolution followed by synchronous access by a data-layer consumer.

```mermaid
sequenceDiagram
    participant Spring as Spring Container
    participant Provider as Default Tenant Id Provider
    participant Consumer as Data Layer Consumer
    participant Config as Application Configuration

    Spring->>Config: Resolve TENANT_ID
    Config-->>Spring: Configured value or oss
    Spring->>Provider: Inject resolved tenant ID
    Consumer->>Provider: Call getTenantId()
    Provider-->>Consumer: Return tenant identifier
    Consumer->>Consumer: Apply tenant identifier to data operation
```

The final data-operation behavior is owned by the consumer. The provider only returns the identifier; it does not decide how the identifier is applied to a query, collection, database, or request.

## Lifecycle

```mermaid
stateDiagram-v2
    [*] --> ConfigurationResolution
    ConfigurationResolution --> CustomProviderSelected: Custom provider exists
    ConfigurationResolution --> DefaultProviderCreated: No custom provider
    DefaultProviderCreated --> Ready
    CustomProviderSelected --> Ready
    Ready --> TenantIdRequested: Consumer calls getTenantId()
    TenantIdRequested --> Ready: Return configured value
```

The default implementation is effectively stateless after configuration injection. Repeated calls return the same injected string for the lifetime of the bean. Runtime changes to the external environment are not polled by this class.

## Integration Guidance

### Use the Default Provider

Use the default behavior when the deployment has one static tenant context or when the `oss` fallback is appropriate. Configure `TENANT_ID` through the service's standard Spring configuration or environment management.

### Supply a Custom Provider

Provide a custom `TenantIdProvider` bean when tenant selection varies by request, authenticated organization, execution context, or another runtime signal. The custom bean must implement the same contract and be visible to the Spring application context. The conditional registration then prevents the default provider from being selected.

A custom provider should also define behavior for missing, malformed, or unauthenticated tenant context. The default implementation does not provide those safeguards.

## Operational Considerations

### Configuration Consistency

All components that rely on the shared provider should use the same resolved tenant convention. A mismatch between application configuration and data-layer expectations can route operations to an unintended tenant context.

### Default Tenant Risk

The fallback value `oss` is convenient for the default OpenFrame OSS deployment but may be unsafe for a multi-tenant production deployment if `TENANT_ID` is accidentally omitted. Production configuration should explicitly set and verify the tenant identifier.

### Observability

Although Lombok supplies a logger, the current implementation does not emit configuration or lookup logs. Avoid logging tenant identifiers casually if they are considered sensitive in the deployment. If operational visibility is required, add it at a boundary that can apply the organization's logging and privacy policy.

### Validation Boundary

Because this provider returns the configured string as-is, validation belongs either in a custom provider or in the consuming layer. Consumers should not assume that this class has normalized case, whitespace, format, or allowed characters.

## Testing Considerations

Tests for this module should focus on the provider's small contract and Spring selection behavior:

- Verify that `getTenantId()` returns a configured value.
- Verify that an absent `TENANT_ID` resolves to `oss`.
- Verify that a custom `TenantIdProvider` prevents the default bean from being selected.
- Verify that consumers receive the same value on repeated calls.
- Define and test the expected behavior for empty or invalid configuration at the chosen validation boundary.

## Dependencies And Boundaries

The implementation depends on:

- Spring's `@Service` component registration.
- Spring Boot's conditional bean configuration.
- Spring's `@Value` property resolution.
- Lombok's logging annotation.
- The `TenantIdProvider` interface supplied by the upstream data library.

It has no direct dependency on a database driver, network client, controller, scheduler, or tenant repository. This narrow boundary makes it suitable as a replaceable policy component in applications that share the MongoDB data infrastructure.

## Summary

Tenant Id Provider is the default tenant-resolution adapter for the shared OpenFrame MongoDB data layer. `DefaultTenantIdProvider` reads `TENANT_ID`, falls back to `oss`, and exposes the result through `TenantIdProvider`. Spring's conditional registration allows applications with more specific tenant-selection needs to replace the default without changing the shared library implementation.
