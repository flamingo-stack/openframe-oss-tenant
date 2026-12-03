# Api Config

## Purpose

The Api Config module is the Spring and GraphQL configuration boundary for the OpenFrame API service. It contributes application-wide beans, authentication argument resolution, OAuth client bootstrapping, custom GraphQL scalar handling, outbound HTTP support, and gateway-backed security.

The module is supplied by the `com.openframe.oss:openframe-api-service-core` library at version `7.0.11` and runs as part of this repository's `openframe-api` service. Its source is maintained in the [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/tree/7a569d782b661df3a80986fb78063b66ec1c244b).

## Architectural Role

Api Config is initialized by Spring component scanning and configuration imports. The resulting beans and resolvers are consumed by REST controllers, GraphQL data fetchers, repository-backed services, and the API security pipeline.

```mermaid
flowchart TD
    Boot["Spring Boot startup"] --> Config["Api Config"]
    Config --> Beans["Application beans"]
    Config --> Security["Gateway-backed security"]
    Config --> Mvc["REST argument resolution"]
    Config --> Dgs["DGS argument resolution"]
    Config --> Scalars["GraphQL custom scalars"]
    Config --> Init["OAuth client initialization"]
    Beans --> Api["OpenFrame API controllers and services"]
    Security --> Api
    Mvc --> Api
    Dgs --> Fetchers["GraphQL data fetchers"]
    Scalars --> Fetchers
    Init --> OAuth[("OAuth client repository")]
```

## Configuration Components

| Component | Responsibility | Runtime effect |
|---|---|---|
| `ApiApplicationConfig` | Exposes a BCrypt password encoder | Enables consistent password hashing for API services |
| `AuthenticationConfig` | Registers the MVC authentication-principal resolver | Allows REST handlers to receive an `AuthPrincipal` parameter |
| `DataInitializer` | Creates or updates the default OAuth client during startup | Makes configured password and refresh-token client credentials available |
| `DateScalarConfig` | Defines the GraphQL `Date` scalar | Converts `LocalDate` values using `yyyy-MM-dd` |
| `DgsAuthPrincipalArgumentResolver` | Resolves authenticated JWTs for DGS methods | Allows GraphQL fetchers to declare an authenticated `AuthPrincipal` |
| `InstantScalarConfig` | Defines the GraphQL `Instant` scalar | Converts ISO-8601 instant values |
| `JsonScalarConfig` | Defines the GraphQL `JSON` scalar | Passes JSON values through while rejecting inline JSON literals |
| `LongScalarConfig` | Defines the GraphQL `Long` scalar | Supports 64-bit values such as large file sizes |
| `RestTemplateConfig` | Exposes a standard `RestTemplate` | Provides synchronous outbound HTTP support |
| `SecurityConfig` | Imports `GatewayAuthSecurityConfig` | Activates gateway-aware API security |

## Startup And Bean Registration

Spring discovers the configuration classes and components in the `com.openframe.api.config` package. The module has three main startup effects:

1. `ApiApplicationConfig` registers a `PasswordEncoder` backed by `BCryptPasswordEncoder`.
2. `RestTemplateConfig` registers a default `RestTemplate` for services that call external HTTP endpoints.
3. `DataInitializer` registers a `CommandLineRunner`, which synchronizes the default OAuth client after the application context is ready.

The security and authentication configuration extend request processing rather than creating domain data. `SecurityConfig` imports the shared gateway security configuration, while `AuthenticationConfig` and `DgsAuthPrincipalArgumentResolver` adapt the authenticated request to the invocation model used by REST and GraphQL.

## Authentication And Security

### Gateway Security

`SecurityConfig` is intentionally small: it imports `GatewayAuthSecurityConfig` from the shared security integration. This keeps token validation and gateway-specific security behavior centralized in the security library while making the API service use that policy through Spring configuration.

### REST Principal Resolution

`AuthenticationConfig` implements `WebMvcConfigurer` and adds `AuthPrincipalArgumentResolver` to the MVC resolver list. REST controller methods can therefore use Spring's `@AuthenticationPrincipal` annotation with the OpenFrame `AuthPrincipal` type.

### GraphQL Principal Resolution

GraphQL data fetchers do not use the MVC argument resolver path. `DgsAuthPrincipalArgumentResolver` implements the DGS `ArgumentResolver` contract and supports parameters that satisfy both conditions:

- The parameter has `@AuthenticationPrincipal`.
- The parameter type is assignable to `AuthPrincipal`.

At resolution time, the component reads the authentication from `SecurityContextHolder`. For a `JwtAuthenticationToken`, it converts the JWT with `AuthPrincipal.fromJwt`. For an unauthenticated request or a non-JWT authentication implementation, it returns `null`, allowing the data fetcher to apply its own authorization or presence checks.

```mermaid
flowchart LR
    Request["Authenticated request"] --> Context["Spring Security context"]
    Context --> Jwt{"JWT authentication?"}
    Jwt -->|"yes"| Principal["AuthPrincipal.fromJwt"]
    Jwt -->|"no"| Empty["null principal"]
    Principal --> Rest["REST handler or GraphQL fetcher"]
    Empty --> Rest
```

## OAuth Client Initialization

`DataInitializer` provisions the default OAuth client from application properties. It reads:

- `oauth.client.default.id`
- `oauth.client.default.secret`

The initializer queries `OAuthClientRepository` by client ID. Its behavior is idempotent:

- If no client exists, it creates one with `password` and `refresh_token` grant types and `read` and `write` scopes.
- If the client exists with the configured secret, it makes no change.
- If the client exists with a different secret, it updates the secret.

Both creation and update operations execute through `AuditedMethodRunner` with the `PLATFORM_OAUTH_CLIENT_REGISTER` audit action. Creation records the resulting target ID, while updates identify the existing OAuth client. The client secret itself is not logged; startup logging reports only its length at debug level.

```mermaid
flowchart TD
    Start["Application startup"] --> Read["Read OAuth client ID and secret"]
    Read --> Lookup["Find client by client ID"]
    Lookup --> Exists{"Client exists?"}
    Exists -->|"no"| Create["Create client with password and refresh_token grants"]
    Exists -->|"yes"| Compare["Compare configured secret"]
    Compare --> Same{"Secret matches?"}
    Same -->|"yes"| Noop["Leave client unchanged"]
    Same -->|"no"| Update["Update client secret"]
    Create --> Audit["Run through audited method runner"]
    Update --> Audit
    Audit --> Ready["OAuth client ready"]
    Noop --> Ready
```

### OAuth Client Defaults

| Setting | Value |
|---|---|
| Client identifier | `oauth.client.default.id` |
| Client secret | `oauth.client.default.secret` |
| Grant types for a new client | `password`, `refresh_token` |
| Scopes for a new client | `read`, `write` |
| Audit action | `PLATFORM_OAUTH_CLIENT_REGISTER` |

The initializer assumes the configured client ID and secret are available to the application environment. Operational deployments should provide them through the service's configuration mechanism rather than hard-coding credentials in source control.

## GraphQL Scalar Conventions

The scalar components use Netflix DGS `@DgsScalar` registration and implement GraphQL Java's `Coercing` interface. Each scalar supports serialization, variable input parsing, and literal parsing unless explicitly restricted.

### Date

`DateScalarConfig` maps GraphQL `Date` values to `java.time.LocalDate`. Serialization and parsing use the exact `yyyy-MM-dd` format. Invalid strings and non-string inputs produce GraphQL coercion exceptions.

### Instant

`InstantScalarConfig` maps GraphQL `Instant` values to `java.time.Instant`. It serializes with `Instant.toString()` and parses ISO-8601 instant strings through `Instant.parse`. Invalid values are rejected with coercion exceptions.

### JSON

`JsonScalarConfig` is a pass-through scalar for values returned by data fetchers or supplied as variables. It deliberately rejects GraphQL AST literals in `parseLiteral`, so JSON arguments must be supplied through variables rather than inline literals.

### Long

`LongScalarConfig` supports 64-bit numeric values. It accepts `Long`, other `Number` implementations, and numeric strings for variables. Literal parsing accepts GraphQL integer values and numeric strings. This is useful for values such as file sizes that can exceed the GraphQL `Int` range.

```mermaid
flowchart TD
    GraphQL["GraphQL request"] --> Scalar["DGS scalar registry"]
    Scalar --> Date["Date to LocalDate"]
    Scalar --> Instant["Instant to java.time.Instant"]
    Scalar --> Json["JSON pass-through"]
    Scalar --> Long["Long to 64-bit value"]
    Date --> Fetcher["Data fetcher input or output"]
    Instant --> Fetcher
    Json --> Fetcher
    Long --> Fetcher
```

## Outbound HTTP Support

`RestTemplateConfig` exposes an uncustomized Spring `RestTemplate` bean. Services can inject this bean for synchronous HTTP calls to external APIs. The configuration does not add interceptors, custom message converters, retry behavior, or authentication headers; those concerns must be supplied by the calling service or by a more specialized configuration layer.

## Request And Data Flow

The following sequence shows how the module participates in a typical authenticated GraphQL request.

```mermaid
sequenceDiagram
    participant Client as "API client"
    participant Gateway as "Gateway security"
    participant API as "OpenFrame API"
    participant Resolver as "DGS principal resolver"
    participant Fetcher as "GraphQL data fetcher"
    participant Repository as "Domain repository"

    Client->>Gateway: Request with bearer token
    Gateway->>API: Authenticated request context
    API->>Resolver: Resolve AuthPrincipal parameter
    Resolver->>Fetcher: AuthPrincipal or null
    Fetcher->>Repository: Load authorized domain data
    Repository-->>Fetcher: Domain result
    Fetcher-->>Client: GraphQL response with custom scalar values
```

## Operational Considerations

- Keep `oauth.client.default.secret` out of logs and source control. The initializer logs only the secret length, but deployment-level logging and configuration systems should also be treated as sensitive.
- OAuth initialization is intended to be safe to run on every service startup. A changed secret causes an audited update, while an unchanged secret causes no write.
- GraphQL callers should send JSON scalar arguments as variables because inline JSON literals are intentionally unsupported.
- Date values must use `yyyy-MM-dd`; timestamps must be valid ISO-8601 instants.
- GraphQL fetchers that accept a nullable `AuthPrincipal` must explicitly handle unauthenticated requests.
- The default `RestTemplate` has no module-local resilience or security customization.

## Component Source References

The following source files are provided by the OpenFrame OSS Library and are assembled into the API service:

- [ApiApplicationConfig](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/config/ApiApplicationConfig.java)
- [AuthenticationConfig](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/config/AuthenticationConfig.java)
- [DataInitializer](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/config/DataInitializer.java)
- [DateScalarConfig](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/config/DateScalarConfig.java)
- [DgsAuthPrincipalArgumentResolver](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/config/DgsAuthPrincipalArgumentResolver.java)
- [InstantScalarConfig](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/config/InstantScalarConfig.java)
- [JsonScalarConfig](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/config/JsonScalarConfig.java)
- [LongScalarConfig](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/config/LongScalarConfig.java)
- [RestTemplateConfig](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/config/RestTemplateConfig.java)
- [SecurityConfig](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/config/SecurityConfig.java)
