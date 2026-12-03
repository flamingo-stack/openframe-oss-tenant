# Openframe Core

## Purpose

Openframe Core is the shared Java foundation supplied by the OpenFrame OSS Library and consumed by the OpenFrame OSS Tenant services. The tenant consumes `com.openframe.oss:openframe-core` at version `7.0.11`. It provides small, dependency-conscious building blocks rather than a standalone application: email-domain policy integration, Jackson compatibility, asset URL resolution, connection-termination classification, text normalization, email validation, and portable tool-argument validation.

The implementation documented here is sourced from the OpenFrame OSS Library. The tenant repository assembles it into its service applications; it does not reimplement these classes.

## Architectural Role

Openframe Core sits below the tenant-facing services and alongside the data, security, API, gateway, client, and stream libraries. Its interfaces are deliberately narrow so higher-level modules can provide deployment-specific behavior without importing heavier infrastructure.

```mermaid
flowchart LR
    TenantApps["OpenFrame Tenant Services"] --> Core["Openframe Core"]
    Core --> Email["Email Policy"]
    Core --> Jackson["Jackson Compatibility"]
    Core --> Utilities["Shared Utilities"]
    Core --> Validation["Validation"]
    Core -.-> Assets["Asset URL Provider"]
    Api["API and Domain Services"] --> Core
    Client["Client and Agent Services"] --> Core
    Gateway["Gateway and Stream Services"] --> Core
```

The module is published by the OpenFrame OSS Library and consumed at runtime by services such as the API, authorization server, client, external API, gateway, management, and stream applications. The repository's delivery configuration packages those applications as separate service images.

## Component Areas

### Email Domain Policy

The email package defines a fail-open secondary check for disposable domains. `DisposableDomainChecker` is the extension point used by registration or invitation policy code. Its contract accepts a lowercase domain and returns `true` only when the domain is positively identified as disposable. Lookup failures must be treated as `false`, so an unavailable external provider cannot prevent registration or invitation.

`EmailDomainPolicyProperties` binds configuration under `openframe.email-domain-policy`. It supplies:

- `enabled`, the master switch for domain blocking.
- `blockedDomains`, the deployment-managed blocklist.
- `allowedDomains`, per-deployment exceptions.
- `disposableCheck.enabled`, which selects external lookup or the no-op implementation.
- `disposableCheck.url`, the external lookup base URL.
- `disposableCheck.timeoutMs`, the connection and read timeout, defaulting to 1500 milliseconds.

When the external check is enabled, `DisposableDomainClientConfig` creates a Spring declarative HTTP client with identical connect and read timeouts. `DisposableDomainHttpClient` performs a `GET` request with the domain appended to the configured base URL and maps the JSON response to `DisposableDomainResponse`. `KickboxDisposableDomainChecker` returns the response's `disposable` value and logs failures while allowing the request to proceed. When disabled, `NoopDisposableDomainChecker` returns `false` for every domain, leaving only the built-in policy in effect.

```mermaid
flowchart TD
    Policy["Email Domain Policy"] --> Normalize["Lowercase Domain"]
    Normalize --> Builtin["Built-In Blocklist"]
    Builtin --> Decision{{"Blocked?"}}
    Decision -->|"yes"| Reject["Reject Domain"]
    Decision -->|"no"| External{{"External Check Enabled?"}}
    External -->|"no"| Allow["Allow Domain"]
    External -->|"yes"| Client["Disposable Domain HTTP Client"]
    Client --> Result["Disposable Domain Response"]
    Result -->|"disposable"| Reject
    Result -->|"not disposable"| Allow
    Client -.->|"failure or timeout"| Allow
```

For detailed component responsibilities and flow, see [Email Policy](email-policy.md). This area is implemented in the upstream sources for [DisposableDomainChecker](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-core/src/main/java/com/openframe/core/email/DisposableDomainChecker.java), [EmailDomainPolicyProperties](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-core/src/main/java/com/openframe/core/email/EmailDomainPolicyProperties.java), and the related client and checker classes in the same upstream package.

### Jackson Compatibility

`Jackson2CompatibilityAutoConfiguration` registers a highest-precedence `JsonMapperBuilderCustomizer`. It applies the library's Jackson 2 compatibility behavior before Spring Boot's own customizers, while allowing an explicit `spring.jackson.deserialization.fail-on-null-for-primitives` setting to win later.

`PreferNoArgsConstructorIntrospector` restores an important Jackson 2 binding behavior. For ordinary classes that have a no-argument constructor, it disables selection of an alternative argument-bearing constructor. This preserves field initializers and builder defaults when JSON omits a property. Records, explicitly annotated creators, and classes without a no-argument constructor remain under Jackson's normal creator selection.

The compatibility layer is infrastructure rather than an application endpoint. It affects Spring-managed JSON mapping across services that include the library, including payloads exchanged by API, client, gateway, and stream components. See [Jackson Compatibility](jackson-compatibility.md) for the creator-selection and auto-configuration details.

### Asset URL Resolution

`AssetsBaseUrlProvider` is a narrow interface for resolving the base URL substituted into asset download-link templates. Openframe Core intentionally provides no implementation. A downstream deployment may provide a bean, for example to derive a tenant-specific URL; a blank or null result defers to the `openframe.assets.base-url` property in the component that resolves download links.

Keeping this interface in Openframe Core prevents implementors from depending on the NATS messaging module and its Spring Cloud Stream binder. This preserves binder isolation for services using another messaging technology.

### Connection Termination Classification

`ClientDisconnectClassifier` distinguishes expected remote disconnects from server faults. It unwraps Reactor errors, walks the cause chain without revisiting the same throwable, and recognizes:

- Reactor Netty `AbortedException`.
- `ClosedChannelException`, including stackless channel-close variants.
- Reactor Netty `PrematureCloseException`.
- I/O exceptions whose messages contain indicators such as `broken pipe`, `connection reset`, `prematurely closed`, or `connection has been closed`.

Callers can use the result to avoid noisy error reporting when a browser, agent, load balancer, or remote session closes a connection normally. Unknown exceptions return `false`.

### Text Utilities

`Strings.lowerTrimmed` returns a trimmed, root-locale lowercase value, or null when the input has no text. It is suitable for canonicalizing domains and other identifiers where whitespace and locale-sensitive case conversion must not leak into comparisons.

`PlainText` converts rich notification content into a single-line representation. Its sanitization sequence removes HTML tags, preserves Markdown image alt text, preserves Markdown link text, removes emphasis markers and code delimiters, removes headings, blockquote markers, and list markers, then collapses whitespace. It returns null for empty results.

The class also provides two excerpt strategies:

- `excerpt` limits Java characters while avoiding a split surrogate pair, backing off to a word boundary when appropriate, and appending a Unicode ellipsis.
- `excerptToBytes` applies a UTF-8 byte budget and also appends an ellipsis when truncation is required.

Trailing whitespace and selected punctuation are removed before the ellipsis so notification titles and push text remain clean.

### Email Validation

`ValidEmailValidator` implements the Jakarta Validation contract for the `ValidEmail` annotation. The annotation supplies the regular expression; initialization compiles it once, and validation rejects null values or values that do not match the complete pattern. The validator intentionally delegates the exact format policy to the annotation rather than embedding a second email grammar in the shared library.

### Tool Argument Validation

The tool validation package provides model-independent predicates and regex helpers for tool command arguments.

`ToolArgumentValueKind` names portable predicates: non-null, has text, not trim-empty, not trim-blank, and pattern. `ToolArgumentValuePatterns.isMatchingValue` applies the text predicates and caches compiled regular expressions in a concurrent map. Non-string values do not match the text predicates. The class also exposes `ENVIRONMENT_ENTRY`, a pattern for environment entries containing a non-leading-equals key and an equals separator.

`ToolArgumentNormalizationPatterns` derives regexes that model normalization behavior without depending on a model SDK. `uppercaseEnum` accepts configured enum words with surrounding control or whitespace padding and accounts for Unicode characters that normalize to the same ASCII representation. `lowercaseClasses` expands supported positive character classes into case-normalized alternatives and returns an empty result for unsupported expressions.

This keeps validation rules portable between tool metadata, command handling, and service-side execution without coupling the shared module to a particular tool-agent implementation.

## Runtime Flows

### Disposable Domain Lookup

```mermaid
sequenceDiagram
    participant Registration as "Registration or Invitation"
    participant Checker as "Disposable Domain Checker"
    participant Http as "Declarative HTTP Client"
    participant Provider as "Disposable Domain Provider"

    Registration->>Checker: Check normalized domain
    Checker->>Http: Request domain
    Http->>Provider: GET domain path
    Provider-->>Http: JSON disposable flag
    Http-->>Checker: DisposableDomainResponse
    Checker-->>Registration: Block only on positive result
    Provider-->>Http: Timeout, error, or invalid response
    Http-->>Checker: Exception
    Checker-->>Registration: Treat as not disposable
```

### JSON Compatibility

```mermaid
flowchart TD
    Payload["Service Payload"] --> Mapper["Spring JsonMapper"]
    Mapper --> Customizer["Jackson Compatibility Customizer"]
    Customizer --> Introspector["Prefer No-Args Constructor Introspector"]
    Introspector --> Bound["Bound Domain Object"]
    Spring["Spring Boot Jackson Settings"] --> Mapper
```

## Configuration And Extension Points

The module's configuration is intentionally small and property-driven. The email policy binds `openframe.email-domain-policy`; its defaults make the policy active without additional deployment wiring. Set the master policy switch to false when a self-hosted deployment must not block domains. Set the disposable-check switch to false to use the no-op checker and avoid external lookups.

The main extension point is `AssetsBaseUrlProvider`. Implementations should return a complete base URL or a blank/null value when the static property should be used. Implementations of `DisposableDomainChecker` should preserve the fail-open contract: only a positive, trustworthy response should return `true`.

## Dependency And Ownership Notes

- **Artifact:** `com.openframe.oss:openframe-core`.
- **Pinned tenant version:** `7.0.11`.
- **Source repository:** [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib).
- **Primary consumers in this deployment:** the OpenFrame API, authorization server, client, config, external API, gateway, management, stream, and test service assemblies.
- **Tenant responsibility:** package and configure the library through the service applications; behavior described here is implemented upstream.

The module has no recorded downstream repository consumers in the available ecosystem snapshot. That absence is not evidence that no other consumers exist because the graph coverage is partial.

## Operational Considerations

External disposable-domain checks run inline, so the timeout must remain short enough to protect registration and invitation latency. Fail-open behavior should be monitored through the warning logs emitted by `KickboxDisposableDomainChecker`; repeated failures reduce disposable-domain detection but do not make the signup path unavailable.

Changes to `PlainText` should be coordinated with the web client's notification-markup behavior because the implementation documents that its rule order mirrors the client. Changes to Jackson creator selection should be tested against persisted documents containing fields introduced after the original object was stored. Changes to tool regex normalization should be validated with Unicode, padding, and character-class cases.

## Detailed Submodule Documentation

The generated component-level references are available in:

- [Email Policy](email-policy.md)
- [Jackson Compatibility](jackson-compatibility.md)
- [Shared Utilities](shared-utilities.md)
- [Validation](validation.md)

## Source Components

The component implementations are available in the upstream OpenFrame OSS Library at the following verified paths:

- [Email package](https://github.com/flamingo-stack/openframe-oss-lib/tree/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-core/src/main/java/com/openframe/core/email)
- [Jackson package](https://github.com/flamingo-stack/openframe-oss-lib/tree/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-core/src/main/java/com/openframe/core/jackson)
- [Service package](https://github.com/flamingo-stack/openframe-oss-lib/tree/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-core/src/main/java/com/openframe/core/service)
- [Utility package](https://github.com/flamingo-stack/openframe-oss-lib/tree/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-core/src/main/java/com/openframe/core/util)
- [Validation package](https://github.com/flamingo-stack/openframe-oss-lib/tree/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-core/src/main/java/com/openframe/core/validation)
