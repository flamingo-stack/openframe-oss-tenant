# Api Config

## Overview

The Api Config module is the Spring configuration boundary for the OpenFrame API service. It is supplied by the `com.openframe.oss:openframe-api-service-core` artifact from the OpenFrame OSS Library at version `7.0.11` and runs in this repository's `openframe/services/openframe-api` service.

The module assembles the cross-cutting infrastructure required by the API layer:

- Spring beans for password hashing and outbound HTTP requests.
- REST and GraphQL authentication principal resolution.
- Gateway-backed security configuration.
- Startup initialization of the default OAuth client.
- GraphQL scalar coercion for dates, instants, JSON values, and 64-bit integers.

The implementation source is maintained in the [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/tree/7a569d782b661df3a80986fb78063b66ec1c244b).

## Architecture Overview

Api Config is loaded by Spring component scanning and imports the shared gateway security configuration. Its beans and components are then consumed by REST controllers, DGS GraphQL data fetchers, OAuth services, repositories, and other API-service modules.

```mermaid
flowchart LR
    Boot["Spring Boot API Service"] --> Config["Api Config"]
    Config --> Security["Gateway Security"]
    Config --> Auth["Authentication Resolvers"]
    Config --> Scalars["GraphQL Scalars"]
    Config --> Runtime["Application Beans"]
    Config --> Init["OAuth Client Initializer"]
    Runtime --> Controllers["REST Controllers"]
    Runtime --> Fetchers["DGS Data Fetchers"]
    Init --> OAuthRepo["OAuth Client Repository"]
    Init --> Audit["Audited Method Runner"]
    Security --> Gateway["Gateway Auth Security Config"]
```

## Component Responsibilities

| Component | Responsibility |
| --- | --- |
| `ApiApplicationConfig` | Registers the application-wide BCrypt `PasswordEncoder` bean. |
| `AuthenticationConfig` | Adds the MVC authentication-principal argument resolver for REST controller methods. |
| `DataInitializer` | Creates or updates the default OAuth client during application startup, with audit tracking. |
| `DateScalarConfig` | Defines the DGS `Date` scalar using the `yyyy-MM-dd` format. |
| `DgsAuthPrincipalArgumentResolver` | Resolves `@AuthenticationPrincipal AuthPrincipal` parameters for DGS GraphQL data fetchers. |
| `InstantScalarConfig` | Defines the DGS `Instant` scalar using Java `Instant` parsing and serialization. |
| `JsonScalarConfig` | Defines the DGS `JSON` scalar for pass-through values while rejecting inline JSON literals. |
| `LongScalarConfig` | Defines the DGS `Long` scalar for 64-bit values, including large file sizes. |
| `RestTemplateConfig` | Registers a default Spring `RestTemplate` bean for synchronous HTTP calls. |
| `SecurityConfig` | Imports `GatewayAuthSecurityConfig` so API security follows the gateway authentication model. |

## Application Beans and Security

### Password Encoding

`ApiApplicationConfig` exposes a `PasswordEncoder` backed by `BCryptPasswordEncoder`. Services that store or verify passwords can inject the interface rather than coupling themselves to a concrete hashing implementation. BCrypt supplies one-way password hashing with the work-factor behavior provided by Spring Security.

### REST Authentication

`AuthenticationConfig` implements `WebMvcConfigurer` and adds `AuthPrincipalArgumentResolver` to Spring MVC. REST handlers can therefore declare an `@AuthenticationPrincipal AuthPrincipal` parameter. The resolver is provided by the shared `openframe-security-core` dependency.

### GraphQL Authentication

MVC argument resolution does not automatically apply to DGS GraphQL invocation. `DgsAuthPrincipalArgumentResolver` implements the DGS `ArgumentResolver` contract for that path.

It supports a parameter only when both conditions are true:

1. The parameter has `@AuthenticationPrincipal`.
2. The parameter type is `AuthPrincipal` or a compatible type.

Resolution reads the authentication from `SecurityContextHolder`. For a `JwtAuthenticationToken`, it converts the JWT with `AuthPrincipal.fromJwt`. Unauthenticated requests and non-JWT authentication return `null`, allowing individual data fetchers to apply their own authorization or authentication checks.

```mermaid
sequenceDiagram
    participant Request as "API Request"
    participant Context as "Security Context"
    participant Resolver as "Principal Resolver"
    participant Handler as "REST or GraphQL Handler"

    Request->>Context: Authenticate request
    Handler->>Resolver: Resolve AuthPrincipal parameter
    Resolver->>Context: Read current Authentication
    alt JWT authentication
        Context-->>Resolver: JwtAuthenticationToken
        Resolver-->>Handler: AuthPrincipal from JWT
    else Missing or non-JWT authentication
        Context-->>Resolver: Other or absent authentication
        Resolver-->>Handler: null
    end
```

### Gateway Security

`SecurityConfig` imports `GatewayAuthSecurityConfig` from the gateway authentication library. Api Config does not duplicate gateway rules; it activates the shared security policy in the API service. This keeps authentication behavior aligned with the gateway and the rest of the OpenFrame service deployment.

### HTTP Client

`RestTemplateConfig` registers a default `RestTemplate`. API services can inject this bean for synchronous calls to external services. The configuration does not add custom interceptors, converters, timeouts, or error handlers, so those concerns remain with the caller or a more specialized configuration layer.

## OAuth Client Startup Initialization

`DataInitializer` declares a `CommandLineRunner` named `initOAuthClients`. Spring executes it after application startup. The initializer reads the following properties from the Spring `Environment`:

- `oauth.client.default.id`
- `oauth.client.default.secret`

It then looks up the client by ID through `OAuthClientRepository`.

```mermaid
flowchart TD
    Start["Application Startup"] --> Read["Read OAuth Client Properties"]
    Read --> Lookup["Find Client by Client ID"]
    Lookup --> Exists{"Client Exists?"}
    Exists -->|"No"| Create["Create Client"]
    Exists -->|"Yes"| Compare{"Secret Matches?"}
    Compare -->|"Yes"| Noop["Log Already Configured"]
    Compare -->|"No"| Update["Update Client Secret"]
    Create --> AuditCreate["Run Audited Create"]
    Update --> AuditUpdate["Run Audited Update"]
    AuditCreate --> Done["Initialization Complete"]
    AuditUpdate --> Done
    Noop --> Done
```

### Creation Behavior

When the client does not exist, the initializer creates an `OAuthClient` with:

- The configured client ID and secret.
- Grant types `password` and `refresh_token`.
- Scopes `read` and `write`.

Creation is wrapped in an `AuditCall` for `PLATFORM_OAUTH_CLIENT_REGISTER`. The audit records the client ID, grant types, and scopes, disables comparison for the creation operation, and obtains the target ID from the saved entity.

### Update Behavior

When the client exists, the initializer compares its stored secret with the configured secret. If they match, no write is performed. If they differ, the secret is updated and saved through `AuditedMethodRunner` using the same registration audit action.

This makes startup initialization idempotent for a stable configuration while still allowing a rotated secret to be applied automatically. The implementation logs the client ID and secret length, but does not log the secret value.

### Operational Considerations

The default OAuth ID and secret must be available through the service's Spring configuration before startup. The repository and audit infrastructure must also be available because initialization performs a lookup and may write to the OAuth client store. A failure in the command-line runner can affect application startup according to Spring Boot's runner failure handling.

## GraphQL Scalar Contracts

Api Config registers four DGS scalars. Each scalar supports serialization for response values, variable parsing through `parseValue`, and literal parsing through `parseLiteral` where the implementation permits it.

### Date

`DateScalarConfig` registers the `Date` scalar and maps it to `LocalDate`.

- Serialization returns `yyyy-MM-dd`.
- Variables must be strings in `yyyy-MM-dd` format.
- Inline GraphQL literals must be `StringValue` values in the same format.
- Invalid dates and unsupported input types raise GraphQL coercion exceptions.

The formatter is strict enough to reject values that cannot be parsed as a `LocalDate`, and the error messages identify the expected format.

### Instant

`InstantScalarConfig` registers the `Instant` scalar and maps it to `java.time.Instant`.

- Serialization uses `Instant.toString()`.
- Variables and inline string literals are parsed with `Instant.parse`.
- Invalid values produce coercion exceptions.
- Non-string inputs and non-string literals are rejected.

This preserves an unambiguous UTC-oriented timestamp representation suitable for API payloads and event data.

### JSON

`JsonScalarConfig` registers the `JSON` scalar as a pass-through `Object` value.

- Serialization returns the supplied value unchanged.
- Variable input is returned unchanged.
- Inline GraphQL literals are explicitly rejected with `JSON literals are not supported as arguments`.

Callers should provide JSON values through GraphQL variables rather than embedding JSON literals directly in a query.

### Long

`LongScalarConfig` registers the `Long` scalar for 64-bit numeric values that may exceed GraphQL's standard `Int` range, such as file sizes in bytes.

- Serialization accepts `Long` and other `Number` instances.
- Variables accept `Long`, other `Number` values, or numeric strings.
- Inline literals accept GraphQL `IntValue` and numeric `StringValue` values.
- Values that cannot be converted to a `long` raise coercion exceptions.

```mermaid
flowchart LR
    Input["GraphQL Input"] --> Kind{"Scalar Kind"}
    Kind --> Date["Date: LocalDate"]
    Kind --> Instant["Instant: java.time.Instant"]
    Kind --> Json["JSON: Object Pass Through"]
    Kind --> Long["Long: 64-bit Number"]
    Date --> Validate["Validate and Coerce"]
    Instant --> Validate
    Json --> Validate
    Long --> Validate
    Validate --> Resolver["Data Fetcher or Response"]
```

## Request and Startup Flows

### Authenticated API Request

1. Gateway security configuration establishes the request authentication context.
2. A REST controller or DGS data fetcher declares an authenticated principal parameter.
3. The appropriate resolver reads the current security context.
4. JWT authentication is converted to `AuthPrincipal`.
5. The handler applies endpoint-specific authorization and performs its business operation.

### GraphQL Value Flow

1. DGS identifies a field argument or result using one of the custom scalar names.
2. The matching scalar validates and converts the value.
3. The data fetcher receives a typed Java value.
4. On response, the scalar serializes the Java value back to the GraphQL representation.

### Startup Flow

1. Spring discovers the configuration classes and registers their beans.
2. The security import activates gateway authentication support.
3. The `CommandLineRunner` reads the configured OAuth client values.
4. The repository lookup determines whether to create, update, or skip.
5. Mutations execute through the audit runner.

## Dependencies and Integration Boundaries

Api Config is part of the `openframe-api-service-core` library and is consumed by the API service assembled in this repository. Its direct integration boundaries are:

- `openframe-security-core` for `AuthPrincipal` and the MVC authentication resolver.
- Gateway authentication support for `GatewayAuthSecurityConfig`.
- Spring MVC and Spring Security for request and principal handling.
- Netflix DGS and GraphQL Java for scalar and argument-resolver integration.
- Mongo-backed OAuth repositories for default client persistence.
- OpenFrame audit infrastructure for auditable OAuth client mutations.

The surrounding API service supplies controllers, data fetchers, domain services, and repositories. Api Config supplies the runtime wiring and conversion policies those components depend on; it does not define their endpoint or business behavior.

## Source Components

All components documented here come from the OpenFrame OSS Library artifact `com.openframe.oss:openframe-api-service-core:7.0.11`:

- [ApiApplicationConfig.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/config/ApiApplicationConfig.java)
- [AuthenticationConfig.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/config/AuthenticationConfig.java)
- [DataInitializer.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/config/DataInitializer.java)
- [DateScalarConfig.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/config/DateScalarConfig.java)
- [DgsAuthPrincipalArgumentResolver.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/config/DgsAuthPrincipalArgumentResolver.java)
- [InstantScalarConfig.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/config/InstantScalarConfig.java)
- [JsonScalarConfig.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/config/JsonScalarConfig.java)
- [LongScalarConfig.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/config/LongScalarConfig.java)
- [RestTemplateConfig.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/config/RestTemplateConfig.java)
- [SecurityConfig.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/config/SecurityConfig.java)
