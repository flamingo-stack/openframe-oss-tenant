# Api Domain Validation

The Api Domain Validation module defines the extension point used by the OpenFrame API service to decide whether one or more domain values already exist. It is supplied by the `openframe-api-service-core` library from the OpenFrame OSS Library and runs in this repository's `openframe-api` service.

The module is intentionally small. It contains:

- `DomainExistenceValidator`, a contract with one existence-check operation.
- `DefaultDomainExistenceValidator`, a conditional Spring component that provides permissive library behavior when no application-specific validator is registered.

The library source is maintained in the [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/tree/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core).

## Purpose And Scope

Api Domain Validation separates domain-existence policy from the API workflows that need it. Callers can depend on the `DomainExistenceValidator` interface rather than directly coupling themselves to a database query or tenant-specific rule.

The contract accepts a list of domain strings and returns whether **any** supplied domain exists. The default implementation always returns `false`. Consequently, the base library does not block a workflow merely because a domain is present. The implementation comment identifies the intended deployment behavior: the SaaS tenant can provide an overriding validator when domain existence must be enforced.

This module does not define:

- A domain repository or persistence query.
- Domain normalization, canonicalization, or validation of domain syntax.
- A REST or GraphQL endpoint.
- Tenant lookup or authorization policy.
- The application-specific replacement implementation.

## Architecture Overview

The module uses an interface-plus-default-component design. Spring discovers the default component only when the application has not supplied another `DomainExistenceValidator` bean.

```mermaid
flowchart LR
    Caller["API Workflow"] --> Contract["DomainExistenceValidator"]
    Contract --> Decision{{"Application Override?"}}
    Decision -->|"No"| Default["DefaultDomainExistenceValidator"]
    Decision -->|"Yes"| Tenant["Tenant-Specific Validator"]
    Default --> Result["anyExists returns false"]
    Tenant --> Result2["Application-Specific Existence Result"]
```

The tenant-specific validator shown in the diagram is an extension point, not a component documented or implemented by this module. The provided source only establishes that the default bean is ignored when another implementation is available.

## Components

### Domain Existence Validator

Source: [`DomainExistenceValidator.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/service/DomainExistenceValidator.java)

`DomainExistenceValidator` is the public Java contract for domain existence checks:

```java
public interface DomainExistenceValidator {
    boolean anyExists(List<String> domains);
}
```

Its single method has the following semantics:

- **Input:** a `List<String>` containing candidate domains.
- **Output:** `true` when at least one candidate exists according to the active implementation; otherwise `false`.
- **Policy ownership:** the interface does not specify how existence is determined. Persistence, tenant boundaries, normalization, and error handling remain implementation concerns.

Because the method is aggregate-oriented, callers can submit several candidates in one operation rather than making a separate policy call for each domain.

### Default Domain Existence Validator

Source: [`DefaultDomainExistenceValidator.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/service/DefaultDomainExistenceValidator.java)

`DefaultDomainExistenceValidator` implements the contract with the base library policy:

```java
@Component
@ConditionalOnMissingBean(value = DomainExistenceValidator.class, ignored = DefaultDomainExistenceValidator.class)
public class DefaultDomainExistenceValidator implements DomainExistenceValidator {
    @Override
    public boolean anyExists(List<String> domains) {
        return false;
    }
}
```

Its Spring configuration has two important effects:

1. `@Component` makes the implementation eligible for component scanning.
2. `@ConditionalOnMissingBean` makes it a fallback. It is registered only when no other `DomainExistenceValidator` bean is present, while explicitly ignoring the default class itself during the condition check.

The method does not inspect the supplied list. In the default configuration, empty lists, single-domain lists, and multi-domain lists all produce `false`. This behavior should be understood as a deliberate no-blocking default, not as evidence that the domains do not exist.

## Runtime Flow

```mermaid
sequenceDiagram
    participant Workflow as "API Workflow"
    participant Validator as "DomainExistenceValidator"
    participant Default as "Default Validator"
    participant Custom as "Tenant Validator"

    Workflow->>Validator: anyExists(domains)
    alt Custom bean is registered
        Validator->>Custom: Evaluate candidate domains
        Custom-->>Workflow: Return policy result
    else No custom bean is registered
        Validator->>Default: anyExists(domains)
        Default-->>Workflow: Return false
    end
```

At runtime, callers should depend on the interface. Spring's bean selection determines whether the call reaches the permissive fallback or an application-provided implementation.

## Spring Bean Selection

The selection model can be summarized as follows:

| Application State | Active Implementation | Resulting Policy |
| --- | --- | --- |
| No custom `DomainExistenceValidator` bean exists | `DefaultDomainExistenceValidator` | Always returns `false` |
| A custom `DomainExistenceValidator` bean exists | Custom implementation | Defined by the custom implementation |
| The only candidate is the default implementation | `DefaultDomainExistenceValidator` | The conditional remains eligible because the default is ignored by its own condition |

The conditional annotation is important for tenant deployments. It avoids requiring the library to know how a particular application stores or scopes domains, while still providing a valid bean for installations that do not need existence enforcement.

## Integration Guidance

### For Callers

Callers should inject `DomainExistenceValidator` rather than instantiate `DefaultDomainExistenceValidator` directly. This preserves the application override mechanism and keeps API workflows independent of the selected existence policy.

A caller should treat the boolean as an aggregate decision:

- `true` means at least one supplied domain exists according to the active policy.
- `false` means no supplied domain was reported as existing, or the active default policy intentionally does not enforce existence.

The boolean alone does not distinguish between those two cases. Callers that need diagnostics, conflict details, or per-domain results require a richer contract outside this module.

### For Tenant Overrides

An application that needs domain existence enforcement should provide another Spring bean implementing `DomainExistenceValidator`. The replacement should define the behavior for domain normalization, tenant scoping, data access failures, and empty input according to the application's policy.

The provided module does not verify that a custom implementation exists, and it does not prescribe a repository or data source. Those decisions belong to the consuming application.

### For Testing

Tests of API workflows should normally inject a test double for `DomainExistenceValidator` so that both policy branches can be exercised:

- A stub returning `false` verifies the non-blocking path.
- A stub returning `true` verifies the path taken when a domain conflict is detected.
- A custom Spring context test verifies that the default bean backs off when an application implementation is present.

No test component was included in the supplied module tree, so test file locations and existing test conventions are not asserted here.

## Dependency And Ownership Boundaries

The module belongs to the `openframe-api-service-core` library artifact, version `7.0.11` in this repository's dependency graph. That library is consumed by the tenant's `openframe-api` service. The module itself is policy infrastructure: it provides the contract and fallback, while application-specific persistence and tenant rules remain outside the supplied components.

```mermaid
flowchart TD
    Library["openframe-api-service-core"] --> Module["Api Domain Validation"]
    Module --> Service["openframe-api Service"]
    Service --> Override["Optional Application Validator"]
    Module --> Fallback["Permissive Default"]
```

## Operational Considerations

- **Default behavior is permissive:** enabling the library without an override does not block based on domain existence.
- **Bean replacement is configuration-driven:** the active policy depends on the Spring application context.
- **No persistence dependency is required by the fallback:** the default implementation performs no I/O.
- **The input list is not interpreted by the fallback:** callers should not infer domain validity or non-existence from its `false` result.
- **Override behavior should be explicit:** deployments that require uniqueness or conflict prevention should register and test an application-specific implementation.

## Summary

Api Domain Validation is a narrow Spring extension point in the OpenFrame API service. `DomainExistenceValidator` defines the aggregate existence-check contract, while `DefaultDomainExistenceValidator` supplies a conditional, always-`false` fallback. This lets the shared API library remain usable without tenant-specific persistence knowledge and lets a SaaS deployment add its own domain policy without changing API callers.
