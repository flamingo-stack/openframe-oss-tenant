# Api Domain Validation

## Overview

The Api Domain Validation module defines the extension point used to decide whether any domain in a supplied collection already exists. It is part of the `com.openframe.oss:openframe-api-service-core` library and is run by this repository's `openframe/services/openframe-api` service.

The module intentionally separates the validation contract from its default behavior:

- `DomainExistenceValidator` defines the service-facing contract.
- `DefaultDomainExistenceValidator` supplies a permissive Spring component when no replacement bean is configured.

The default implementation returns `false` for every input collection. This means the library does not block a flow merely because a domain might already exist. A tenant-specific application can provide another implementation when domain existence must be enforced.

## Module Position

Api Domain Validation is a focused service-layer module under the upstream OpenFrame API service core. It has no persistence, transport, or domain lookup implementation of its own. Its responsibility is to provide a replaceable policy boundary for API behavior.

```mermaid
flowchart LR
    ApiService["OpenFrame API Service"] --> ApiCore["API Service Core"]
    ApiCore --> Contract["Domain Existence Validator"]
    Contract --> Default["Default Domain Existence Validator"]
    Tenant["Tenant Application Override"] -.->|"replaces default bean"| Contract
    Default --> Decision["anyExists returns false"]
```

## Components

### Domain Existence Validator

`DomainExistenceValidator` is a Java interface with one operation:

```java
boolean anyExists(List<String> domains)
```

The operation accepts a list of domain strings and returns whether at least one supplied domain exists according to the active application policy. The interface does not define how existence is checked, which data source is consulted, or how an empty or malformed list should be interpreted. Those decisions belong to the active implementation.

Source: [DomainExistenceValidator.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/service/DomainExistenceValidator.java)

### Default Domain Existence Validator

`DefaultDomainExistenceValidator` is a Spring `@Component` implementing `DomainExistenceValidator`. Its `anyExists` method always returns `false`.

The class is guarded by `@ConditionalOnMissingBean`. Spring creates it only when no other `DomainExistenceValidator` is available, while explicitly ignoring the default class itself during the condition check. This makes the class a safe library fallback rather than an application-specific domain policy.

Source: [DefaultDomainExistenceValidator.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/service/DefaultDomainExistenceValidator.java)

## Runtime Behavior

The bean selection and validation flow are designed to work as follows:

```mermaid
flowchart TD
    Start["API flow needs domain validation"] --> BeanCheck{"Custom validator bean available?"}
    BeanCheck -->|"yes"| Custom["Use application-specific validator"]
    BeanCheck -->|"no"| Fallback["Create default validator bean"]
    Custom --> Evaluate["Call anyExists(domains)"]
    Fallback --> Evaluate
    Evaluate --> Result{"Any domain exists?"}
    Result -->|"true"| Block["Caller applies existence policy"]
    Result -->|"false"| Continue["Caller continues without existence block"]
```

### Default Decision Path

When the default bean is active, the decision is deterministic:

1. The caller supplies a list of domains.
2. Spring resolves `DefaultDomainExistenceValidator` as the fallback implementation.
3. The caller invokes `anyExists`.
4. The method returns `false` without querying a repository, service, network endpoint, or configuration source.
5. The caller receives no existence-based blocking signal from this validator.

The input list is not inspected by the default implementation. Consequently, the default behavior is the same for empty lists, populated lists, and lists containing repeated or otherwise unrecognized values.

## Spring Configuration And Override Model

The module relies on Spring component scanning and conditional bean registration rather than explicit configuration properties.

```mermaid
sequenceDiagram
    participant App as "API Application"
    participant Spring as "Spring Container"
    participant Validator as "Domain Validator"

    App->>Spring: Start application context
    Spring->>Spring: Search for DomainExistenceValidator bean
    alt Custom bean exists
        Spring->>Validator: Register custom implementation
    else No custom bean exists
        Spring->>Validator: Register default implementation
    end
    App->>Validator: Call anyExists(domains)
    Validator-->>App: Return policy decision
```

To customize the policy, an application should provide a Spring bean implementing `DomainExistenceValidator`. The conditional default then becomes inactive. The supplied component list does not identify a concrete tenant override, so this documentation treats the override as an extension mechanism rather than an existing implementation in this module.

## Responsibilities And Boundaries

| Concern | Owned by this module | Not owned by this module |
| --- | --- | --- |
| Define the validation contract | Yes | — |
| Provide a permissive fallback | Yes | — |
| Register the fallback with Spring | Yes | — |
| Query a database or external API | No | Active application implementation |
| Normalize or verify domain names | No | Active application implementation |
| Decide how callers react to `true` or `false` | No | Calling API flow |
| Store domain records | No | Persistence and domain modules |

## Integration Guidance

### Consuming The Contract

Code that needs domain-existence policy should depend on `DomainExistenceValidator`, not directly on `DefaultDomainExistenceValidator`. This preserves the replacement behavior and allows the running application to select the appropriate policy through Spring.

### Providing A Custom Policy

A custom implementation should:

- Implement `DomainExistenceValidator`.
- Be registered as a Spring bean.
- Define the meaning of existence for the application's domain model.
- Handle the supplied collection consistently with the caller's requirements.
- Keep data access and error handling inside the implementation rather than changing the shared contract.

The exact registration style and lookup source are application concerns and are not defined by the two components in this module.

## Failure And Edge-Case Considerations

The default implementation has no failure path because it performs no external work and does not inspect the input. A replacement implementation may introduce failures from data access, invalid input, unavailable dependencies, or policy-specific checks. Callers should therefore define how validator errors are surfaced or recovered from when replacing the fallback.

The interface does not document nullability, ordering, duplicate handling, normalization, or exception semantics. These behaviors should be made explicit by any application-specific implementation and its tests.

## Dependency And Delivery Context

The module is delivered as part of the upstream Maven artifact `com.openframe.oss:openframe-api-service-core`, pinned by this repository at version `7.0.11`. At runtime, the artifact is assembled into the OpenFrame API service. This module itself does not publish an independent artifact or introduce a separate delivery process.

## Summary

Api Domain Validation is a small but important policy seam in the OpenFrame API service. Its interface gives callers a stable way to ask whether any supplied domain exists, while its conditional default keeps the shared library permissive. Applications that require enforcement can replace the default Spring bean without modifying the library contract or the callers that depend on it.
