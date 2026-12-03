# Openframe Core

Openframe Core is the shared foundation library used by the OpenFrame services in this repository. It is consumed from the OpenFrame OSS Library as Maven artifact `com.openframe.oss:openframe-core`, pinned by this repository at version `7.0.11`. The module provides small, dependency-conscious building blocks rather than an application entry point: email-domain policy integration, Jackson compatibility, asset URL indirection, connection-disconnect classification, text normalization, email validation, and portable tool-argument validation.

The implementation documented here runs inside tenant services that assemble the library. The source files are maintained in the [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib) repository.

## Purpose and Scope

Openframe Core standardizes behavior that must remain consistent across API, gateway, management, authorization, stream, and client-facing services:

- **Registration safety:** configurable blocked and allowed email domains, with an optional fail-open disposable-domain lookup.
- **Payload compatibility:** Jackson customization that preserves important Jackson 2 deserialization behavior during the Jackson 3 transition.
- **Service integration:** a provider contract for resolving tenant-aware asset URLs without forcing messaging dependencies onto persistence modules.
- **Reactive fault classification:** recognition of expected client disconnects so request cancellation is not reported as a server failure.
- **User-facing text:** deterministic Markdown and HTML stripping, whitespace collapsing, and character- or byte-safe excerpts.
- **Validation primitives:** reusable email validation and tool-argument predicates and regex normalization helpers.

Openframe Core does not define controllers, persistence repositories, message consumers, or service application classes. Those concerns are supplied by the higher-level service modules that consume it.

## Architecture Overview

The module is organized as independent capability areas. Spring-managed features are activated through component scanning or auto-configuration, while utility and validation classes can be used directly.

```mermaid
flowchart LR
    Apps["OpenFrame Services"] --> Core["Openframe Core"]
    Core --> Email["Email Domain Policy"]
    Core --> Jackson["Jackson Compatibility"]
    Core --> Service["Shared Service Contracts"]
    Core --> Utilities["Text and Network Utilities"]
    Core --> Validation["Validation Primitives"]
    Email --> External["Disposable Domain Provider"]
    Service --> Assets["Asset URL Resolver"]
    Jackson --> Payloads["Service Payloads"]
```

The library is deliberately lower in the dependency graph than the application modules. For example, `AssetsBaseUrlProvider` lives here so a persistence or tenant module can supply a dynamic URL without depending on the NATS messaging module that consumes the contract.

## Capability Areas

### Email Domain Policy

The email capability defines a `DisposableDomainChecker` contract, configurable policy properties, a declarative HTTP client, and mutually exclusive enabled and disabled implementations. The default external checker calls the configured disposable-domain endpoint with bounded connect and read timeouts. Failures are logged and treated as non-disposable, ensuring a third-party outage does not block registration or invitation.

For configuration, bean selection, request behavior, and failure semantics, see [Email Domain Policy](email_domain_policy/email_domain_policy.md).

### Jackson Compatibility

The Jackson capability installs a highest-precedence Spring Boot customizer and provides a constructor introspector that favors a no-argument constructor for ordinary classes when appropriate. This preserves field initializers and setter-based defaults that older payloads may rely on, while leaving records, explicit creators, and classes without no-argument constructors to normal Jackson behavior.

See [Jackson Compatibility](jackson_compatibility/jackson_compatibility.md) for the auto-configuration and deserialization rules.

### Shared Service Contracts

`AssetsBaseUrlProvider` is an optional extension point for deployments that need tenant-aware asset links. Implementations return a base URL or blank/null to defer to the `openframe.assets.base-url` property. The contract keeps URL resolution independent from the messaging stack.

See [Shared Service Contracts](shared_service_contracts/shared_service_contracts.md) for the provider contract and fallback behavior.

### Text and String Utilities

`PlainText` converts notification-oriented content into one-line text by removing supported HTML and Markdown constructs, then offers Unicode-safe character and UTF-8 byte excerpts. `Strings.lowerTrimmed` centralizes trimming and locale-root lowercasing. `ClientDisconnectClassifier` walks wrapped causes and recognizes common Reactor Netty and I/O disconnect signals.

See [Text and String Utilities](text_and_string_utilities/text_and_string_utilities.md) for normalization order, excerpt boundaries, and disconnect classification.

### Validation Primitives

The validation capability contains the Jakarta Bean Validation implementation for `@ValidEmail` and portable tool-argument rules. Tool values support text predicates and cached regular expressions. Pattern helpers generate expressions that accept case variants and surrounding control or whitespace padding while preserving the intended tool contract.

See [Validation Primitives](validation_primitives/validation_primitives.md) for supported predicates and pattern transformation behavior.

## Runtime Integration

The tenant repository publishes and packages multiple services that consume the OpenFrame OSS Library at version `7.0.11`. Openframe Core is therefore a shared runtime dependency rather than a standalone process. Typical integration points are:

1. Spring Boot discovers the email-domain components and Jackson auto-configuration when the corresponding library package is on the classpath.
2. Registration or invitation flows invoke the email policy through the `DisposableDomainChecker` abstraction.
3. HTTP and message payloads are deserialized through the customized Jackson mapper.
4. Notification, push, and API-facing code uses `PlainText` to produce bounded display text.
5. Tool execution code uses the validation primitives to interpret agent-provided arguments consistently.
6. Reactive endpoints use `ClientDisconnectClassifier` to distinguish expected peer closure from actionable faults.

```mermaid
sequenceDiagram
    participant Flow as "Registration or Invitation Flow"
    participant Policy as "Disposable Domain Checker"
    participant Client as "External Domain API"
    participant Mapper as "Jackson Mapper"

    Flow->>Policy: Check normalized email domain
    Policy->>Client: GET configured domain path
    Client-->>Policy: Disposable response or failure
    Policy-->>Flow: Disposable or fail-open result
    Flow->>Mapper: Deserialize service payloads
    Mapper-->>Flow: Jackson-compatible object
```

## Configuration Considerations

The email policy is enabled by default. Deployments can disable the complete policy with `openframe.email-domain-policy.enabled`, replace the blocked or allowed domain sets, or disable the external disposable-domain check with `openframe.email-domain-policy.disposable-check.enabled`. The external call defaults to a 1,500 millisecond timeout and uses the configured URL as its base.

Asset URL resolution is intentionally optional. A deployment-provided `AssetsBaseUrlProvider` takes precedence when it returns a nonblank value; otherwise the downstream resolver uses `openframe.assets.base-url`.

## Dependency and Ownership Notes

- Source ownership for the components in this module belongs to the OpenFrame OSS Library, not this tenant repository.
- The tenant repository consumes `com.openframe.oss:openframe-core:7.0.11` as part of its service assembly.
- No application endpoint is introduced by Openframe Core itself.
- External disposable-domain checks are advisory and fail open by design.

## Source Components

The detailed child pages document the components supplied by the OpenFrame OSS Library:

- Email policy: `DisposableDomainChecker`, `DisposableDomainClientConfig`, `DisposableDomainHttpClient`, `DisposableDomainResponse`, `EmailDomainPolicyProperties`, `KickboxDisposableDomainChecker`, and `NoopDisposableDomainChecker`.
- Jackson compatibility: `Jackson2CompatibilityAutoConfiguration` and `PreferNoArgsConstructorIntrospector`.
- Shared services: `AssetsBaseUrlProvider`.
- Utilities: `ClientDisconnectClassifier`, `PlainText`, and `Strings`.
- Validation: `ValidEmailValidator`, `ToolArgumentNormalizationPatterns`, `ToolArgumentValueKind`, and `ToolArgumentValuePatterns`.
