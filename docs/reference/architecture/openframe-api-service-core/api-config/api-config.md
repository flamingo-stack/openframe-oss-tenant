# Api Config

## Purpose

The Api Config module is the Spring configuration layer for the API service supplied by `com.openframe.oss:openframe-api-service-core`. In this repository, the service runs as `openframe-api` and consumes the OpenFrame OSS Library release line at version `7.0.11`.

The module assembles application-wide infrastructure rather than exposing business operations directly. It configures password hashing, HTTP clients, authentication argument resolution, GraphQL scalar coercion, OAuth client bootstrap data, and the gateway-backed security policy used by the API service.

The implementation is maintained in the OpenFrame OSS Library. Each source reference below points to the exact library revision represented by the supplied components.

## Architecture Overview

Api Config participates in application startup and request execution through Spring-managed beans and DGS GraphQL components.

```mermaid
flowchart LR
    Boot["Spring Application Startup"] --> Beans["Api Config Beans"]
    Beans --> Password["BCrypt Password Encoder"]
    Beans --> Rest["RestTemplate"]
    Beans --> OAuth["OAuth Client Initializer"]
    Beans --> Security["Gateway Authentication Security"]
    Request["REST or GraphQL Request"] --> Security
    Security --> Principal["Authenticated Principal"]
    Request --> Scalars["GraphQL Scalar Coercion"]
    Scalars --> GraphQL["GraphQL Data Fetchers"]
    Principal --> Resolver["Authentication Argument Resolvers"]
    Resolver --> GraphQL
    OAuth --> OAuthStore["OAuth Client Repository"]
    OAuthStore --> Audit["Audited Method Runner"]
```

### Configuration Boundaries

- **Spring application context:** `ApiApplicationConfig`, `RestTemplateConfig`, `AuthenticationConfig`, and `SecurityConfig` register or import runtime infrastructure.
- **GraphQL execution:** `DateScalarConfig`, `InstantScalarConfig`, `JsonScalarConfig`, and `LongScalarConfig` define DGS scalars. `DgsAuthPrincipalArgumentResolver` adapts the authenticated request into a GraphQL method argument.
- **Persistent initialization:** `DataInitializer` reconciles the configured default OAuth client with the data store during application startup.
- **Security integration:** `SecurityConfig` imports `GatewayAuthSecurityConfig`, allowing gateway authentication behavior to be applied to this service without duplicating the policy locally.

## Component Reference

| Component | Responsibility | Lifecycle or execution point |
| --- | --- | --- |
| `ApiApplicationConfig` | Registers a BCrypt `PasswordEncoder`. | Spring context initialization |
| `AuthenticationConfig` | Registers the MVC `AuthPrincipalArgumentResolver`. | Spring MVC setup |
| `DataInitializer` | Creates or updates the default OAuth client from configuration properties and audits changes. | Application startup |
| `DateScalarConfig` | Serializes and parses `LocalDate` values as `yyyy-MM-dd`. | GraphQL request and response coercion |
| `DgsAuthPrincipalArgumentResolver` | Resolves `@AuthenticationPrincipal AuthPrincipal` parameters for DGS data fetchers. | GraphQL data-fetcher invocation |
| `InstantScalarConfig` | Serializes and parses Java `Instant` values using the standard ISO representation. | GraphQL request and response coercion |
| `JsonScalarConfig` | Passes JSON-shaped values through for output and variable input, while rejecting inline JSON literals. | GraphQL request and response coercion |
| `LongScalarConfig` | Supports 64-bit values, including numeric and string input forms. | GraphQL request and response coercion |
| `RestTemplateConfig` | Registers a default Spring `RestTemplate`. | Spring context initialization |
| `SecurityConfig` | Imports the shared gateway authentication security configuration. | Spring context initialization |

## Startup Configuration

### Application Beans

`ApiApplicationConfig` exposes a BCrypt-based `PasswordEncoder`. Components that hash or verify user credentials can depend on the Spring abstraction rather than constructing an encoder themselves. The configuration class uses constructor-generation and logging annotations, but the only explicit application bean is the password encoder.

`RestTemplateConfig` exposes a default `RestTemplate` for synchronous outbound HTTP calls. No custom interceptors, message converters, error handler, timeout policy, or authentication behavior is added in this module, so callers receive Spring's standard client behavior unless another configuration layer customizes it.

### OAuth Client Reconciliation

`DataInitializer` declares a `CommandLineRunner` named `initOAuthClients`. At startup it reads the following environment-backed Spring properties:

- `oauth.client.default.id`
- `oauth.client.default.secret`

The initializer looks up the configured client ID through `OAuthClientRepository` and takes one of three paths:

1. If the client does not exist, it creates an `OAuthClient` with password and refresh-token grant types and `read` and `write` scopes.
2. If the client exists with the same secret, it leaves the record unchanged.
3. If the client exists with a different secret, it updates the secret.

Creation and updates run through `AuditedMethodRunner` using `PLATFORM_OAUTH_CLIENT_REGISTER`. New records include audit metadata for the client ID, grant types, and scopes. Updates include the client ID and preserve the existing record identity. This makes startup reconciliation observable and prevents ordinary restarts from generating unnecessary writes when the configured values already match.

The secret itself is not logged. The initializer logs only the client ID and the length of the configured secret at debug level. Operators should still treat the client ID and startup configuration as sensitive deployment data.

```mermaid
flowchart TD
    Start["Application Starts"] --> Read["Read OAuth Client ID and Secret"]
    Read --> Lookup["Find Client by ID"]
    Lookup --> Exists{"Client Exists?"}
    Exists -->|"No"| Create["Create Client with Grants and Scopes"]
    Exists -->|"Yes"| Compare["Compare Stored and Configured Secret"]
    Compare --> Same{"Secret Matches?"}
    Same -->|"Yes"| Noop["Log and Continue"]
    Same -->|"No"| Update["Update Secret"]
    Create --> Audit["Run Through Audited Method Runner"]
    Update --> Audit
    Audit --> Save["Persist OAuth Client"]
    Noop --> Ready["API Ready"]
    Save --> Ready
```

## Authentication and Security

### MVC Principal Resolution

`AuthenticationConfig` implements `WebMvcConfigurer` and adds `AuthPrincipalArgumentResolver` to Spring MVC's argument resolver list. This enables REST controllers to declare an authenticated `AuthPrincipal` with Spring Security's `@AuthenticationPrincipal` annotation.

### GraphQL Principal Resolution

REST MVC argument resolution does not automatically apply to DGS GraphQL data fetchers. `DgsAuthPrincipalArgumentResolver` fills that gap by implementing the DGS `ArgumentResolver` contract. It supports parameters that have `@AuthenticationPrincipal` and whose type is assignable to `AuthPrincipal`.

During resolution it reads the current value from `SecurityContextHolder`. When the authentication is a `JwtAuthenticationToken`, the resolver converts the JWT into an `AuthPrincipal` with `AuthPrincipal.fromJwt`. For unauthenticated requests or non-JWT authentication, it returns `null`, allowing the data fetcher to apply its own authorization or authentication guard.

### Gateway Security Import

`SecurityConfig` imports `GatewayAuthSecurityConfig`. The API service therefore delegates gateway authentication policy to the shared security configuration rather than maintaining a second local policy. The configuration class intentionally contains no separate filter-chain or authorization rules.

```mermaid
sequenceDiagram
    participant Client
    participant Gateway
    participant API as "API Service"
    participant Context as "Security Context"
    participant Resolver as "Principal Resolver"
    participant Fetcher as "REST Controller or GraphQL Fetcher"

    Client->>Gateway: Send authenticated request
    Gateway->>API: Forward request with JWT context
    API->>Context: Establish authentication
    Fetcher->>Resolver: Request AuthPrincipal argument
    Resolver->>Context: Read current authentication
    Context-->>Resolver: JwtAuthenticationToken or no principal
    Resolver-->>Fetcher: AuthPrincipal or null
    Fetcher-->>Client: Return protected operation result
```

## GraphQL Scalar Configuration

The scalar components are DGS `@DgsScalar` Spring components. Each scalar implements GraphQL's `Coercing` contract, covering serialization of resolver results, parsing of variable values, and parsing of inline GraphQL literals where supported.

### Date

`DateScalarConfig` maps GraphQL `Date` to Java `LocalDate`. Values must use the `yyyy-MM-dd` format. Serialization formats a `LocalDate` with the same formatter. Variable values and inline string literals are parsed and invalid formats produce GraphQL coercion exceptions. Non-string inputs are rejected.

### Instant

`InstantScalarConfig` maps GraphQL `Instant` to Java `Instant`. Output uses `Instant.toString()`, and both variable values and inline string literals are parsed with `Instant.parse`. Invalid timestamp text and non-string inputs are rejected.

### JSON

`JsonScalarConfig` is deliberately pass-through for resolver output and variable input. It does not transform the supplied object. Inline JSON literals are rejected with a `CoercingParseLiteralException`, so callers should provide JSON through variables rather than embedding arbitrary JSON syntax directly in a GraphQL document.

### Long

`LongScalarConfig` provides a 64-bit `Long` scalar for values that exceed GraphQL's normal 32-bit `Int` range, such as byte counts. Serialization accepts `Long` and other `Number` instances. Variable parsing accepts `Long`, other numeric values, and decimal strings. Inline literals accept GraphQL integer values and numeric strings. Invalid values produce coercion exceptions.

```mermaid
flowchart TD
    GraphQLRequest["GraphQL Input or Resolver Result"] --> ScalarType{"Scalar Type"}
    ScalarType --> Date["Date: LocalDate yyyy-MM-dd"]
    ScalarType --> Instant["Instant: ISO-8601 Timestamp"]
    ScalarType --> Json["JSON: Variable Pass-Through"]
    ScalarType --> Long["Long: 64-Bit Numeric Value"]
    Date --> Coerce["Validate and Convert"]
    Instant --> Coerce
    Json --> Coerce
    Long --> Coerce
    Coerce --> GraphQLValue["GraphQL Value or Coercion Error"]
```

## Runtime Behavior and Failure Modes

- **Missing OAuth properties:** `DataInitializer` expects the default client ID and secret to be supplied by the deployment configuration. A missing or invalid value can prevent correct client creation or reconciliation.
- **OAuth persistence failure:** Repository or database failures occur during startup initialization and can prevent the service from reaching a ready state, depending on Spring Boot's runner handling.
- **Authentication without a JWT:** The DGS resolver returns `null`; fetchers must not assume that a supported principal is always present.
- **Invalid dates or instants:** GraphQL rejects the input through the relevant coercion exception rather than passing malformed text to application services.
- **Inline JSON literals:** The JSON scalar explicitly rejects them. Use GraphQL variables for JSON-shaped input.
- **Unsupported scalar types:** Each typed scalar checks the runtime input or result type and raises a coercion exception when the value cannot be represented safely.
- **Outbound HTTP behavior:** The default `RestTemplate` has no module-specific resilience or timeout policy. Such requirements must be supplied by the caller or another configuration layer.

## Dependencies and Integration Points

Api Config is part of `openframe-api-service-core` from the OpenFrame OSS Library and is consumed by this repository's `openframe-api` service. Its direct integration points are:

- Spring Boot application context and Spring MVC.
- Spring Security OAuth2 resource-server authentication.
- OpenFrame shared gateway authentication configuration.
- Netflix DGS and GraphQL Java scalar and argument-resolution APIs.
- OpenFrame OAuth persistence and audit abstractions.
- Spring's synchronous `RestTemplate` client.

The module does not define REST endpoints, GraphQL data fetchers, repositories, or domain services. Those consumers use the beans and execution hooks registered here.

## Source References

All references below are to the OpenFrame OSS Library revision supplied with this module.

- [`ApiApplicationConfig.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/config/ApiApplicationConfig.java)
- [`AuthenticationConfig.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/config/AuthenticationConfig.java)
- [`DataInitializer.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/config/DataInitializer.java)
- [`DateScalarConfig.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/config/DateScalarConfig.java)
- [`DgsAuthPrincipalArgumentResolver.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/config/DgsAuthPrincipalArgumentResolver.java)
- [`InstantScalarConfig.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/config/InstantScalarConfig.java)
- [`JsonScalarConfig.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/config/JsonScalarConfig.java)
- [`LongScalarConfig.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/config/LongScalarConfig.java)
- [`RestTemplateConfig.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/config/RestTemplateConfig.java)
- [`SecurityConfig.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/config/SecurityConfig.java)
