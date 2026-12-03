# Jackson Compatibility

The Jackson Compatibility module preserves the relevant Jackson 2 deserialization and serialization behavior while the platform uses Jackson 3 APIs. It is provided by the `com.openframe.oss:openframe-core` library at version `7.0.11` and is consumed by the OpenFrame OSS Tenant services through the library's Spring Boot auto-configuration and helper APIs.

The module has two complementary responsibilities:

- Configure Spring-managed JSON mappers and HTTP clients with compatibility settings.
- Restore Jackson 2-style constructor selection for classes that have both a no-argument constructor and an argument-bearing constructor.

The module is a child of [OpenFrame Core](openframe-core.md). Its implementation is supplied by the [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/tree/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-core).

## Purpose And Scope

Jackson 3 can make different binding decisions from Jackson 2. Those differences are significant for existing OpenFrame payloads because deserialization can affect primitive null handling, property ordering, enum representation, constructor selection, field initializers, and builder defaults.

Jackson Compatibility centralizes the compatibility policy instead of requiring each service or HTTP client to configure its own mapper. It supports three execution contexts:

1. Spring-managed `JsonMapper` instances through auto-configuration.
2. `WebClient` instances through a codec customizer.
3. `RestClient` instances through an HTTP message-converter customizer.

It also exposes a plain `JsonMapper` factory for code that cannot use the Spring-managed mapper.

## Architecture Overview

```mermaid
flowchart TD
    App["OpenFrame Service"] --> Auto["Jackson2CompatibilityAutoConfiguration"]
    App --> Web["WebClient Codec Configuration"]
    App --> Rest["RestClient Converter Configuration"]
    App --> Plain["Standalone JsonMapper Factory"]
    Auto --> Apply["Jackson2Compatibility.apply"]
    Web --> Plain
    Rest --> Plain
    Plain --> Apply
    Apply --> Settings["Jackson 2 Compatibility Settings"]
    Apply --> Introspector["PreferNoArgsConstructorIntrospector"]
    Settings --> Mapper["Configured JsonMapper"]
    Introspector --> Mapper
```

`Jackson2CompatibilityAutoConfiguration` is the Spring integration boundary. It contributes a `JsonMapperBuilderCustomizer` bean with the highest precedence, while `Jackson2Compatibility` contains the reusable mapper policy. `PreferNoArgsConstructorIntrospector` supplies the constructor-selection rule used by that policy.

## Main Components

### Jackson2CompatibilityAutoConfiguration

Source: [Jackson2CompatibilityAutoConfiguration.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-core/src/main/java/com/openframe/core/jackson/Jackson2CompatibilityAutoConfiguration.java)

`Jackson2CompatibilityAutoConfiguration` is annotated with `@AutoConfiguration` and exposes one bean:

- `jackson2CompatibleReadsCustomizer()` returns a `JsonMapperBuilderCustomizer`.
- The customizer delegates to `Jackson2Compatibility.apply`.
- `@Order(Ordered.HIGHEST_PRECEDENCE)` applies the compatibility settings before Spring Boot's own customizer.

The ordering is intentional. Spring Boot's explicit `spring.jackson.deserialization.fail-on-null-for-primitives` configuration must be able to win over the compatibility default when an application provides that setting.

### Jackson2Compatibility

`Jackson2Compatibility` is the policy and factory class used by the auto-configuration and by clients that need explicit mapper setup. Its `apply` method mutates and returns the supplied mapper builder, allowing it to be used in builder chains.

The class also provides these integration methods:

- `jsonMapper()` creates a standalone `JsonMapper` with the compatibility policy.
- `webClientCodecs(ClientCodecConfigurer)` installs compatibility-aware Jackson JSON encoder and decoder instances into WebClient's default codecs.
- `restClientConverters(HttpMessageConverters.ClientBuilder)` registers the normal converter defaults and replaces the JSON converter with a compatibility-aware converter.

Source implementation: [Jackson2Compatibility.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-core/src/main/java/com/openframe/core/jackson/Jackson2Compatibility.java)

### PreferNoArgsConstructorIntrospector

Source: [PreferNoArgsConstructorIntrospector.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-core/src/main/java/com/openframe/core/jackson/PreferNoArgsConstructorIntrospector.java)

`PreferNoArgsConstructorIntrospector` extends Jackson's `JacksonAnnotationIntrospector` and overrides creator detection for constructors.

Its decision order is:

1. Preserve an explicit creator decision returned by the parent introspector.
2. Leave no-argument constructors unchanged.
3. Leave records unchanged.
4. Leave classes without a no-argument constructor to Jackson's normal detection.
5. For an argument-bearing constructor on a non-record class that also has a no-argument constructor, return `JsonCreator.Mode.DISABLED`.

This makes Jackson prefer the no-argument constructor followed by setter or property binding. That preserves field initializers and `@Builder.Default` values when a property is absent from JSON. The behavior is particularly important for older stored payloads that predate a field, such as a chat-history `type` value.

## Compatibility Settings

The `apply` method configures the following behavior:

| Setting | Compatibility effect | Why It Matters |
| --- | --- | --- |
| `FAIL_ON_NULL_FOR_PRIMITIVES` | Disabled | A JSON `null` for a primitive does not fail deserialization solely because the target is primitive. |
| `SORT_PROPERTIES_ALPHABETICALLY` | Disabled | Mapper output does not impose alphabetical property ordering through this feature. |
| `WRITE_ENUMS_USING_TO_STRING` | Disabled | Enum serialization does not switch to `toString()` values through this feature. |
| `READ_ENUMS_USING_TO_STRING` | Disabled | Enum deserialization does not use `toString()` values through this feature. |
| Creator visibility | Set to `Visibility.ANY` | Constructors that are otherwise not visible can participate in creator detection, subject to the introspector's rules. |
| Annotation introspector | Set to `PreferNoArgsConstructorIntrospector` | Restores the Jackson 2 no-argument-constructor preference described above. |

These settings are applied to the supplied mapper builder and therefore affect the mapper created from that builder. The class does not define application-specific DTOs or payload schemas.

## Deserialization Decision Flow

```mermaid
flowchart TD
    Json["Incoming JSON"] --> Inspect["Inspect Candidate Constructor"]
    Inspect --> Explicit{{"Explicit JsonCreator?"}}
    Explicit -->|"Yes"| Respect["Respect Explicit Creator"]
    Explicit -->|"No"| NoArgs{{"Candidate Has No Arguments?"}}
    NoArgs -->|"Yes"| Jackson["Use Jackson Detection"]
    NoArgs -->|"No"| Record{{"Declaring Type Is Record?"}}
    Record -->|"Yes"| Jackson
    Record -->|"No"| Default{{"Type Has No-Args Constructor?"}}
    Default -->|"No"| Jackson
    Default -->|"Yes"| Disable["Disable Argument Constructor"]
    Disable --> Setter["Bind Through No-Args Constructor And Setters"]
    Respect --> Result["Construct Object"]
    Jackson --> Result
    Setter --> Result
```

The introspector only disables the competing argument-bearing constructor under the narrow conditions described above. It does not override explicit `@JsonCreator` declarations, record semantics, or classes that have no no-argument constructor.

## HTTP Client Integration

### WebClient

`webClientCodecs` creates the standalone compatibility mapper and installs it as both:

- The default `JacksonJsonDecoder` for JSON responses.
- The default `JacksonJsonEncoder` for JSON requests.

This keeps request and response processing aligned with the Spring-managed mapper policy while using WebFlux's codec mechanism.

### RestClient

`restClientConverters` first calls `registerDefaults()` because configuring the client starts with an empty converter list. It then replaces only the JSON converter with `JacksonJsonHttpMessageConverter(jsonMapper())`.

Consequently, standard converters for byte arrays, strings, resources, forms, and other non-JSON content remain registered. The compatibility policy is limited to JSON conversion rather than replacing the complete converter set.

```mermaid
sequenceDiagram
    participant Service as OpenFrame Service
    participant Factory as Jackson2Compatibility
    participant Client as HTTP Client
    participant Mapper as Configured JsonMapper
    Service->>Factory: Configure WebClient or RestClient
    Factory->>Mapper: Create compatibility mapper
    Factory->>Client: Install JSON encoder, decoder, or converter
    Client->>Mapper: Serialize request or deserialize response
    Mapper-->>Service: Compatibility-preserving payload
```

## Spring Boot Integration Lifecycle

```mermaid
flowchart LR
    Start["Application Starts"] --> Discover["Discover Auto-Configuration"]
    Discover --> Bean["Create JsonMapperBuilderCustomizer"]
    Bean --> Order["Apply With Highest Precedence"]
    Order --> Apply["Apply Compatibility Policy"]
    Apply --> Boot["Apply Remaining Spring Boot Customizers"]
    Boot --> Ready["Spring-Managed JsonMapper Ready"]
```

The compatibility customizer runs early. This establishes Jackson 2-compatible defaults while preserving the ability for the application's explicit Spring configuration to take precedence where Spring Boot processes that configuration afterward.

## Dependency And Runtime Boundaries

The module is part of the `openframe-core` library rather than a tenant-owned implementation. The tenant consumes the library at pinned version `7.0.11`. At runtime, the module is assembled into services that use the library's Spring Boot integration, WebClient codecs, or RestClient converters.

```mermaid
flowchart LR
    Tenant["OpenFrame OSS Tenant"] --> Core["openframe-core 7.0.11"]
    Core --> Auto["Spring Boot Auto-Configuration"]
    Core --> WebFlux["WebClient JSON Codecs"]
    Core --> Rest["RestClient JSON Converter"]
    Auto --> Policy["Jackson2 Compatibility Policy"]
    WebFlux --> Policy
    Rest --> Policy
```

The module does not own transport endpoints, persistence, message topics, or domain models. It is a cross-cutting serialization boundary used by those higher-level services.

## Operational Considerations

### Configuration Precedence

The auto-configuration is ordered before Spring Boot's own JSON customizer. Applications should use the normal `spring.jackson` configuration when they need to override a compatibility default, especially the primitive-null behavior explicitly called out by the implementation.

### Mapper Consistency

Code that uses a Spring-managed mapper receives the policy automatically. Code that constructs a mapper independently should use `Jackson2Compatibility.jsonMapper()` or apply `Jackson2Compatibility.apply` to its builder so that HTTP and application payloads do not follow different constructor or enum rules.

### Missing Properties And Defaults

When a legacy payload omits a property, no-argument construction allows the class's field initializer or builder default to remain in place before setter-based binding. Introducing a new argument-bearing constructor should therefore be evaluated together with this introspector's selection rules.

### Explicit Creators And Records

Explicit `@JsonCreator` declarations and Java records are intentionally excluded from the no-argument preference. Changes to either should be tested against the intended Jackson creator behavior rather than assuming the compatibility rule will alter it.

## Testing Guidance

Tests for code using this module should cover both compatibility policy and integration boundaries:

- A primitive property receiving JSON `null`.
- Enum values whose serialized form differs between `name()` and `toString()`.
- A class with both no-argument and argument-bearing constructors where JSON omits a defaulted property.
- A class with an explicit `@JsonCreator`.
- A record and a class without a no-argument constructor.
- WebClient request and response JSON conversion.
- RestClient JSON conversion while retaining non-JSON default converters.
- An application-level `spring.jackson` override for primitive null handling.

These tests should verify observable serialization and deserialization behavior, not implementation details such as the internal order of introspector calls.

## Summary

Jackson Compatibility provides a single compatibility policy for Jackson 3-based OpenFrame services. Spring Boot receives the policy through an ordered auto-configuration, standalone code can obtain a configured mapper, and HTTP clients can install matching JSON codecs or converters. The custom annotation introspector is deliberately conservative: it restores Jackson 2's no-argument-constructor preference only where doing so protects existing defaults without overriding explicit creators, records, or classes that cannot use a no-argument constructor.
