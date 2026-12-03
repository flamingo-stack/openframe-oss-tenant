# Jackson Compatibility

## Overview

The Jackson Compatibility module preserves important Jackson 2 deserialization behavior while the OpenFrame platform runs on Jackson 3. It is supplied by the `com.openframe.oss:openframe-core` library and is consumed by this repository through the pinned `7.0.11` library dependency.

The module has two cooperating parts:

- `Jackson2CompatibilityAutoConfiguration` exposes the compatibility customization to Spring Boot's managed `JsonMapper`.
- `PreferNoArgsConstructorIntrospector` restores Jackson 2 constructor selection for ordinary classes that have both a no-argument constructor and one or more argument-bearing constructors.

The implementation is intentionally focused on reads. It lets existing payloads continue to deserialize without unexpectedly bypassing field initializers, builder defaults, or setter-based population.

## Module Context

Jackson Compatibility is part of the upstream OpenFrame Core library rather than a tenant-local source module. The tenant receives it transitively from `com.openframe.oss:openframe-core` at version `7.0.11`.

```mermaid
flowchart LR
    TenantApps["OpenFrame Tenant Applications"] -->|"Spring Boot auto-configuration"| CoreLibrary["OpenFrame Core Library"]
    CoreLibrary -->|"provides"| Compatibility["Jackson Compatibility"]
    Compatibility -->|"customizes"| JsonMapper["Spring-managed JsonMapper"]
    JsonMapper -->|"deserializes"| Payloads["API and partner payloads"]
```

### Source Components

| Component | Responsibility | Source |
| --- | --- | --- |
| `Jackson2CompatibilityAutoConfiguration` | Registers the high-priority `JsonMapperBuilderCustomizer` bean that applies Jackson 2-compatible read behavior. | [Jackson2CompatibilityAutoConfiguration.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-core/src/main/java/com/openframe/core/jackson/Jackson2CompatibilityAutoConfiguration.java) |
| `PreferNoArgsConstructorIntrospector` | Prevents Jackson 3 from selecting an implicit argument-bearing constructor when a no-argument constructor is available, while preserving explicit creator choices. | [PreferNoArgsConstructorIntrospector.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-core/src/main/java/com/openframe/core/jackson/PreferNoArgsConstructorIntrospector.java) |
| `Jackson2Compatibility` | Applies the compatibility policy to the mapper builder. Its implementation is referenced by the auto-configuration and is maintained in the same upstream package. | [Jackson2Compatibility.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-core/src/main/java/com/openframe/core/jackson/Jackson2Compatibility.java) |

## Architecture

The auto-configuration is the Spring integration boundary. At application startup, Spring Boot discovers the `@AutoConfiguration` class, creates its customizer bean, and invokes the method reference to `Jackson2Compatibility.apply`. The compatibility policy then modifies the builder used to create the application `JsonMapper`.

```mermaid
flowchart TD
    Boot["Spring Boot startup"] --> Discover["Discover auto-configuration"]
    Discover --> AutoConfig["Jackson2CompatibilityAutoConfiguration"]
    AutoConfig --> Customizer["jackson2CompatibleReadsCustomizer"]
    Customizer --> Apply["Jackson2Compatibility.apply"]
    Apply --> Builder["JsonMapper builder"]
    Builder --> Mapper["Configured JsonMapper"]
    Mapper --> Introspector["PreferNoArgsConstructorIntrospector"]
    Mapper --> Read["Jackson 2-compatible reads"]
```

### Component Responsibilities

#### Jackson2CompatibilityAutoConfiguration

This class is a Spring Boot `@AutoConfiguration`. Its `jackson2CompatibleReadsCustomizer` method returns a `JsonMapperBuilderCustomizer` whose implementation is the method reference `Jackson2Compatibility::apply`.

The bean is annotated with `@Order(Ordered.HIGHEST_PRECEDENCE)`. This ordering is significant: the compatibility customizer runs before Spring Boot's own Jackson customizer, so an explicit value of `spring.jackson.deserialization.fail-on-null-for-primitives` can remain the final application-level decision.

#### PreferNoArgsConstructorIntrospector

This class extends Jackson's `JacksonAnnotationIntrospector` and overrides `findCreatorAnnotation`. It first delegates to the parent introspector. That preserves Jackson's normal handling whenever an explicit creator decision already exists.

For an argument-bearing constructor without an explicit creator annotation, it checks the declaring class. The constructor is disabled as a creator when all of the following are true:

1. The class is not a record.
2. The class declares a no-argument constructor.
3. The constructor being examined has one or more parameters.

When those conditions hold, Jackson can use the no-argument constructor followed by setter or property population, matching the relevant Jackson 2 behavior.

## Constructor Selection Behavior

The constructor introspector is deliberately conservative. It does not replace Jackson's creator detection globally; it only suppresses an otherwise implicit argument-bearing constructor in the specific case where a no-argument constructor exists.

```mermaid
flowchart TD
    Start["Inspect candidate constructor"] --> Explicit{{"Explicit creator annotation?"}}
    Explicit -->|"Yes"| Preserve["Preserve explicit Jackson decision"]
    Explicit -->|"No"| NoArgsCandidate{{"Candidate has zero parameters?"}}
    NoArgsCandidate -->|"Yes"| DefaultDetection["Use normal Jackson detection"]
    NoArgsCandidate -->|"No"| Record{{"Declaring type is a record?"}}
    Record -->|"Yes"| DefaultDetection
    Record -->|"No"| HasNoArgs{{"Declaring type has a no-args constructor?"}}
    HasNoArgs -->|"No"| DefaultDetection
    HasNoArgs -->|"Yes"| Disable["Disable implicit argument-bearing creator"]
    Disable --> SetterPath["Use no-args construction and property population"]
```

### Preserved Cases

The following cases remain under Jackson's normal creator rules:

- Explicit `@JsonCreator` decisions.
- No-argument constructors considered directly.
- Java records.
- Classes that do not declare a no-argument constructor.

This avoids changing record semantics and avoids overriding an application's explicit constructor contract.

### Compatibility Rationale

Jackson 3 can select an argument-bearing constructor when parameter names are available, including when the code is compiled with `-parameters`. That path can skip field initializers and Lombok `@Builder.Default` values when a property is absent from JSON.

The Jackson 2-compatible path instead constructs the object through its no-argument constructor and then applies available properties. As a result, defaults established during construction remain available when older or partial payloads omit newly introduced fields.

```mermaid
sequenceDiagram
    participant Payload as JSON payload
    participant Mapper as Configured JsonMapper
    participant Introspector as Constructor introspector
    participant Model as Target model

    Payload->>Mapper: Deserialize payload
    Mapper->>Introspector: Inspect constructors
    Introspector-->>Mapper: Prefer no-args path when applicable
    Mapper->>Model: Invoke no-args constructor
    Model-->>Mapper: Field initializers and defaults are established
    Mapper->>Model: Apply properties present in JSON
    Model-->>Mapper: Fully populated object
    Mapper-->>Payload: Return deserialized value
```

## Configuration Precedence

The compatibility customizer is ordered at `Ordered.HIGHEST_PRECEDENCE`. This establishes the compatibility baseline before Spring Boot's own customizer runs.

The documented precedence intent is:

1. Jackson Compatibility applies the Jackson 2-compatible read behavior.
2. Spring Boot's Jackson customizer runs afterward.
3. An explicitly configured `spring.jackson.deserialization.fail-on-null-for-primitives` value wins over the compatibility baseline.

This means the module is not a replacement for application configuration. It supplies safe compatibility defaults while leaving the named Spring Boot setting authoritative when an operator or application explicitly sets it.

```mermaid
flowchart LR
    CompatibilityDefaults["Compatibility defaults"] -->|"highest precedence"| BootCustomizer["Spring Boot Jackson customizer"]
    ExplicitProperty["Explicit fail-on-null-for-primitives property"] -->|"final configured choice"| JsonMapper["Final JsonMapper"]
    BootCustomizer --> JsonMapper
```

## Runtime Data Flow

Jackson Compatibility affects deserialization at the shared mapper boundary. It does not define an endpoint, persistence store, message topic, or transport of its own. Any tenant service that uses the Spring-managed mapper can benefit from the policy when it reads API, event, configuration, or partner data.

```mermaid
flowchart TD
    ExternalData["API, event, or partner JSON"] --> ServiceBoundary["Tenant service boundary"]
    ServiceBoundary --> SharedMapper["Spring-managed JsonMapper"]
    SharedMapper --> CompatibilityPolicy["Jackson Compatibility policy"]
    CompatibilityPolicy --> ConstructorDecision["Constructor decision"]
    ConstructorDecision --> ObjectCreation["Create domain or DTO object"]
    ObjectCreation --> PropertyBinding["Bind supplied properties"]
    PropertyBinding --> ServiceLogic["Service logic receives object"]
```

## Failure and Edge-Case Semantics

Jackson Compatibility does not guarantee that every payload will deserialize. Normal Jackson validation, type coercion, missing-property rules, and application-level constraints still apply.

The compatibility behavior specifically addresses constructor selection and selected Jackson 2 read semantics. The following outcomes are expected:

- A class with a no-argument constructor and an additional argument-bearing constructor uses the no-argument route for implicit creator detection.
- A class with only argument-bearing constructors keeps Jackson's normal behavior.
- A record keeps Jackson's normal record handling.
- An explicit `@JsonCreator` remains authoritative.
- Missing properties can retain values established by field initializers or builder defaults when the no-argument route is selected.
- Explicit Spring configuration for `spring.jackson.deserialization.fail-on-null-for-primitives` takes precedence over the compatibility baseline.

## Integration Considerations

### Application Startup

The module depends on Spring Boot auto-configuration discovery. Applications must use the OpenFrame Core library version that contains the auto-configuration and its registration metadata. No application-specific component scan is described by the supplied implementation.

### Mapper Scope

The policy applies to the Spring-managed `JsonMapper` builder. Code that creates an independent mapper outside Spring's managed configuration may not receive this customizer unless it applies the same compatibility policy explicitly.

### Model Design

When changing a model involved in persisted or partner-facing JSON, consider the distinction between:

- no-argument construction followed by property binding, and
- argument-bearing creator construction.

Adding or removing constructors can change which compatibility branch applies. Explicit creator annotations and records are intentionally treated differently from ordinary mutable classes.

### Configuration Changes

If a service needs strict null handling for primitive values, configure `spring.jackson.deserialization.fail-on-null-for-primitives` explicitly. The auto-configuration is ordered so that this explicit property remains effective.

## Testing Guidance

Tests for consumers of this module should cover representative compatibility-sensitive models rather than only mapper startup. Useful scenarios include:

1. Deserialize JSON that omits a property with a field initializer.
2. Deserialize JSON that omits a Lombok `@Builder.Default` property.
3. Verify that a class with both no-argument and argument-bearing constructors uses the no-argument path.
4. Verify that an explicit `@JsonCreator` is still honored.
5. Verify that records retain normal Jackson handling.
6. Verify behavior for a class without a no-argument constructor.
7. Verify the explicit `spring.jackson.deserialization.fail-on-null-for-primitives` setting.

The code-graph snapshot identifies test references for the upstream compatibility implementation, but the supplied component set does not include those test files. Test locations and exact assertions should therefore be confirmed in the upstream library before adding links or copying test-specific details.

## Maintenance Notes

- Keep the auto-configuration and introspector behavior aligned with the Jackson version used by the OpenFrame Core library.
- Preserve delegation to the superclass before applying compatibility-specific filtering.
- Do not disable explicit creator annotations, records, or classes without no-argument constructors.
- Treat constructor changes in serialized models as compatibility-sensitive changes.
- Keep the high-priority ordering unless the precedence contract for Spring Boot's explicit Jackson properties is intentionally revised.

## Summary

Jackson Compatibility provides a narrow migration layer from Jackson 2 to Jackson 3. Spring Boot discovers the auto-configuration, the high-priority customizer applies the shared policy, and `PreferNoArgsConstructorIntrospector` restores no-argument construction for eligible ordinary classes. This preserves initialized defaults and setter-based binding for legacy or partial payloads while retaining explicit creator decisions, record behavior, and application-level null-handling configuration.
