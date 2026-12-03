# Api Domain Validation

## Purpose

The Api Domain Validation module defines the extension point used to determine whether any domain in a supplied list already exists. It is part of the `openframe-api-service-core` library from the [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib), version `7.0.11`, and runs in this repository's `openframe/services/openframe-api` service.

The module intentionally separates the validation contract from its default behavior:

- `DomainExistenceValidator` defines the `anyExists` operation.
- `DefaultDomainExistenceValidator` provides the library fallback implementation.

The fallback is permissive: it returns `false` for every input and therefore does not block an operation based on domain existence. The implementation is designed to be replaced by a tenant-specific Spring bean when the running application needs real domain checks.

## Module Location and Ownership

The module's source files are owned by the OpenFrame OSS Library rather than this tenant repository:

- [DomainExistenceValidator.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/service/DomainExistenceValidator.java)
- [DefaultDomainExistenceValidator.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/service/DefaultDomainExistenceValidator.java)

The dependency is pinned by this repository to `com.openframe.oss:openframe-api-service-core:7.0.11`. The runtime service assembles this library with the tenant's application configuration and other OpenFrame services.

## Architecture Overview

The module has a deliberately small dependency surface. Consumers depend on the interface, while Spring supplies the default implementation only when no application-specific validator has been registered.

```mermaid
flowchart LR
    Consumer["API Service Consumer"] --> Contract["DomainExistenceValidator"]
    Contract --> Default["DefaultDomainExistenceValidator"]
    Default --> Decision["Returns false"]
    Override["Tenant Validator Bean"] -.-> Contract
    Override -.-> Default
```

The dotted relationship represents replacement by dependency injection. A tenant-specific bean can satisfy the same contract and take precedence over the fallback.

## Core Components

### Domain Existence Validator

`DomainExistenceValidator` is a Java interface in the `com.openframe.api.service` package. It declares one operation:

```java
boolean anyExists(List<String> domains);
```

The method accepts a list of domain names and returns whether at least one supplied domain exists according to the active implementation. The interface does not prescribe how existence is determined, how domains are normalized, or what data source is used. Those decisions belong to the implementation and its application context.

Source: [DomainExistenceValidator.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/service/DomainExistenceValidator.java).

### Default Domain Existence Validator

`DefaultDomainExistenceValidator` is a Spring component implementing `DomainExistenceValidator`. Its `anyExists` method returns `false` without inspecting the supplied list.

The class is annotated with `@ConditionalOnMissingBean` for `DomainExistenceValidator`, while excluding itself from that condition. This gives the class fallback semantics:

1. Spring sees the library's default component.
2. If the application context has no other `DomainExistenceValidator`, Spring registers the default.
3. If an application supplies another implementation, the default is not used as the active validator.

Source: [DefaultDomainExistenceValidator.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/service/DefaultDomainExistenceValidator.java).

## Runtime Behavior

### Default Decision Flow

```mermaid
flowchart TD
    Start["Validation Request"] --> Input["Receive List of Domains"]
    Input --> Bean["Resolve Active Validator"]
    Bean --> HasOverride{"Tenant Validator Available?"}
    HasOverride -->|"No"| Fallback["Use DefaultDomainExistenceValidator"]
    Fallback --> Allow["Return false"]
    HasOverride -->|"Yes"| Custom["Use Tenant Validator"]
    Custom --> Result["Return Implementation Result"]
```

With the library default active, every call returns `false`. This means the default does not reject a request because one or more domains already exist. It also means that domain uniqueness or collision protection is not provided by this fallback alone.

### Input Semantics

The current default implementation does not read the `domains` list. Consequently:

- An empty list returns `false`.
- A list containing one domain returns `false`.
- A list containing multiple domains returns `false`.
- Null handling is not explicitly defined by the interface, although the current default does not dereference the argument.

A replacement implementation may impose stricter input validation and should document whether it accepts empty lists, null values, duplicate domains, mixed casing, or fully qualified domain names.

## Extension and Override Model

The module is an application extension point rather than a complete domain database integration. To enable actual checks, an application should provide a Spring bean implementing `DomainExistenceValidator`. The replacement should:

1. Accept the domain list supplied by the caller.
2. Normalize values according to the tenant's domain policy.
3. Query the authoritative tenant or organization data source.
4. Return `true` as soon as any matching domain is found, or `false` when none is found.
5. Define behavior for malformed, empty, duplicate, and null entries.
6. Avoid silently falling back to the permissive behavior when the authoritative lookup fails, unless that failure policy is explicitly intended.

A conceptual replacement flow is:

```mermaid
sequenceDiagram
    participant Caller as "API Consumer"
    participant Validator as "DomainExistenceValidator"
    participant Store as "Domain Data Store"

    Caller->>Validator: anyExists(domains)
    Validator->>Store: Query normalized domains
    Store-->>Validator: Matching domain or no match
    Validator-->>Caller: true or false
```

The actual data store and caller are not defined by the two core components supplied for this module. They are application concerns and may be provided by adjacent API services, repositories, or tenant-specific configuration.

## Integration Context

The module is consumed as part of the OpenFrame API service assembled from `openframe-api-service-core`. The surrounding library contains API configuration, controllers, data fetchers, data loaders, DTOs, relay support, and other service components. The domain validator is intentionally narrower than those areas: it supplies a reusable policy seam that other API logic can invoke without coupling itself to a particular persistence mechanism.

At runtime, the relevant integration boundary is:

```mermaid
flowchart LR
    ApiOperation["API Operation"] --> Validator["DomainExistenceValidator"]
    Validator --> Decision["Existence Decision"]
    Decision --> Continue["Continue Operation"]
    Decision --> Reject["Reject or Report Conflict"]
    DefaultPolicy["Library Default: false"] -.-> Decision
```

The default policy normally leads to `Continue Operation`. A tenant override is required if the API operation must reject an existing domain or enforce uniqueness.

## Configuration and Dependency Injection

No module-specific properties, environment variables, or external endpoints are declared in the supplied source files. Configuration is expressed through Spring's component model:

- `@Component` makes the default implementation discoverable.
- `@ConditionalOnMissingBean` prevents the default from competing with a custom `DomainExistenceValidator` bean.
- The interface is the stable injection target for consumers.

Because the source is delivered through the pinned OpenFrame OSS Library artifact, behavior changes should be evaluated against the artifact version actually consumed by this repository. The documented source snapshot is commit `7a569d782b661df3a80986fb78063b66ec1c244b`.

## Operational Considerations

### Security

The default implementation does not verify domain ownership or existence. It should not be treated as a security control, anti-abuse control, or uniqueness guarantee. Any flow that relies on domain ownership must provide an application-specific implementation backed by a trusted source.

### Availability

The default implementation has no network or database dependency and cannot fail because of an unavailable domain store. A custom implementation introduces the availability characteristics of its data source and should define timeout, retry, and failure behavior.

### Observability

The supplied components emit no logs, metrics, or traces. If domain validation is business-critical, an overriding implementation should add appropriate observability without recording sensitive domain data unnecessarily.

### Compatibility

The interface contains one method and is therefore easy to implement. Implementations should preserve the meaning of `true`: at least one input domain exists according to the implementation's authoritative policy.

## Testing Guidance

Tests for a custom implementation should cover:

- No matching domains returns `false`.
- At least one matching domain returns `true`.
- Multiple inputs short-circuit or aggregate correctly.
- Case normalization and trailing-dot handling, if supported.
- Empty input behavior.
- Null input and null entries, according to the chosen contract.
- Data-store timeout and error behavior.
- Spring context behavior when a custom bean is present.
- Spring context behavior when no custom bean is present, confirming that the default is selected.

For the library fallback itself, the essential behavioral assertion is that `anyExists` returns `false` for representative lists and does not require a data-source dependency.

## Summary

Api Domain Validation is a small but important policy boundary in the OpenFrame API stack. `DomainExistenceValidator` defines the contract, and `DefaultDomainExistenceValidator` supplies a permissive no-op fallback. The library's conditional bean registration allows tenant deployments to add real domain-existence checks without changing consumers. As delivered by `com.openframe.oss:openframe-api-service-core:7.0.11`, the default behavior is explicitly non-blocking and should be replaced whenever domain uniqueness or ownership must be enforced.
