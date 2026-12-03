# Openframe Core

Openframe Core is the shared, framework-level library used by OpenFrame services in the OpenFrame OSS Tenant deployment. It provides small, reusable building blocks rather than a standalone endpoint surface: email-domain policy integration, Jackson compatibility behavior, asset URL extension points, disconnect classification, text normalization, email validation, and tool-argument validation.

The module is supplied by the OpenFrame OSS Library as Maven artifact `com.openframe.oss:openframe-core`, pinned by this repository to version `7.0.11`. The source implementations documented here are maintained in the library repository.

## Purpose and Scope

Openframe Core standardizes behavior that must be consistent across services without forcing those services to depend on a larger feature module. Its responsibilities are:

- Apply an optional, fail-open disposable-email-domain check during registration and invitation flows.
- Preserve selected Jackson 2 deserialization behavior while services migrate to Jackson 3.
- Provide an injection point for resolving tenant-aware asset URLs.
- Distinguish normal remote disconnects from server-side failures in reactive network code.
- Convert rich notification text into stable plain-text excerpts.
- Normalize strings and validate email values.
- Express portable tool-argument predicates and generate normalization-aware regular expressions.

The module deliberately does not own tenant persistence, HTTP controllers, message consumers, or service-specific workflows. Those concerns are assembled by dependent modules such as the API, authorization, client, gateway, and data modules.

## Architecture Overview

Openframe Core is organized around independent utility and integration seams. Spring-managed components are limited to configuration, policy properties, and the optional disposable-domain checker. The remaining types are interfaces, records, validators, or stateless utility classes.

```mermaid
flowchart LR
    Services["OpenFrame Services"] --> Core["Openframe Core"]
    Core --> Email["Email Domain Policy"]
    Core --> Jackson["Jackson Compatibility"]
    Core --> Extension["Asset URL Extension"]
    Core --> Utilities["Shared Utilities"]
    Email --> External["Disposable Domain API"]
    Services --> Assets["Deployment Asset URL Provider"]
    Assets -.-> Extension
    Utilities --> Text["Text and String Helpers"]
    Utilities --> Validation["Email and Tool Validation"]
    Utilities --> Disconnect["Disconnect Classification"]
```

## Component Areas

### Email Domain Policy Integration

The email package defines a fail-open secondary lookup for domains that are not already handled by a built-in blocklist.

- `DisposableDomainChecker` is the narrow policy interface. Implementations receive a lowercase domain without the local part and return `true` only when the domain is positively known to be disposable. Failures must be treated as `false`.
- `EmailDomainPolicyProperties` binds `openframe.email-domain-policy`. It controls the master policy switch, blocked domains, allowed-domain carve-outs, and the external disposable-domain check.
- `DisposableDomainClientConfig` creates the declarative HTTP client when the external check is enabled. Both connection and read timeouts use the configured timeout ceiling.
- `DisposableDomainHttpClient` maps a domain lookup to a `GET` request under the configured base URL and expects a JSON response.
- `DisposableDomainResponse` models the response body as a single `disposable` boolean.
- `KickboxDisposableDomainChecker` is the enabled implementation. It delegates to the HTTP client and logs failures while allowing the registration or invitation flow to continue.
- `NoopDisposableDomainChecker` is the disabled implementation. It always returns `false`, leaving only the built-in blocklist in effect.

The two checker implementations are selected by opposite `ConditionalOnProperty` values, so the external and no-op implementations are mutually exclusive.

```mermaid
flowchart TD
    Request["Registration or Invitation"] --> Policy["Email Domain Policy"]
    Policy --> Builtin["Built-in Blocked Domains"]
    Builtin --> Allowlist["Allowed Domain Override"]
    Allowlist --> ExternalCheck{{"External Check Enabled?"}}
    ExternalCheck -->|"yes"| Client["Disposable Domain HTTP Client"]
    ExternalCheck -->|"no"| Noop["No-op Checker"]
    Client --> Result["Disposable Domain Response"]
    Noop --> Result
    Result --> Decision["Fail-Open Policy Decision"]
```

#### Email Policy Configuration

The default behavior is enabled. The relevant properties are:

| Property | Default | Meaning |
| --- | --- | --- |
| `openframe.email-domain-policy.enabled` | `true` | Enables the overall policy. Set to `false` to allow all domains for a deployment. |
| `openframe.email-domain-policy.blocked-domains` | Bundled defaults | Domains blocked by the local policy. A deployment can replace the set. |
| `openframe.email-domain-policy.allowed-domains` | Empty set | Per-deployment exceptions to the blocked-domain set. |
| `openframe.email-domain-policy.disposable-check.enabled` | `true` | Selects the external checker or the no-op checker. |
| `openframe.email-domain-policy.disposable-check.url` | `https://open.kickbox.com/v1/disposable/` | Base URL to which the domain is appended. |
| `openframe.email-domain-policy.disposable-check.timeout-ms` | `1500` | Connection and read timeout for the inline lookup. |

The external call is intentionally bounded and fail-open. A timeout, DNS failure, non-success response, malformed response, or other exception cannot by itself reject a user.

### Jackson Compatibility

`Jackson2CompatibilityAutoConfiguration` registers a high-precedence `JsonMapperBuilderCustomizer`. It applies the shared Jackson 2 compatibility policy to the Spring-managed mapper before Spring Boot's own customizer. This preserves established payload-reading behavior while allowing an explicit `spring.jackson.deserialization.fail-on-null-for-primitives` setting to take precedence later.

`PreferNoArgsConstructorIntrospector` restores an important Jackson 2 constructor-selection rule. For a class that has a no-argument constructor, a non-explicit parameterized constructor is disabled so Jackson can use the no-argument constructor and setters. This preserves field initializers and builder defaults for properties absent from older JSON documents.

The introspector does not override explicit `JsonCreator` annotations, records, or classes without a no-argument constructor. This keeps intentional Jackson 3 creator selection intact.

```mermaid
flowchart LR
    Payload["Incoming JSON"] --> Mapper["Spring JsonMapper"]
    Mapper --> Compatibility["Jackson 2 Compatibility Customizer"]
    Compatibility --> Introspector["Prefer No-Args Constructor Introspector"]
    Introspector --> Explicit["Explicit Creator or Record"]
    Introspector --> NoArgs["No-Args Constructor and Setters"]
    Explicit --> Object["Deserialized Object"]
    NoArgs --> Object
```

### Asset URL Extension Point

`AssetsBaseUrlProvider` is an interface for deployments that need to resolve download assets dynamically, for example from a tenant domain. Openframe Core intentionally provides no implementation. A downstream module can contribute a bean without depending on the NATS messaging module that consumes the resolved URL.

When an implementation returns a non-blank URL, the downstream download-link resolver can use it for the `{assetsBaseUrl}` placeholder. A blank or null result defers to the `openframe.assets.base-url` property. This keeps the core library independent of a particular persistence or messaging binder.

### Connection-Disconnect Classification

`ClientDisconnectClassifier` identifies expected remote-close conditions while traversing an unwrapped cause chain. It recognizes Reactor Netty aborted and premature-close exceptions, closed channels, and selected `IOException` messages such as `broken pipe`, `connection reset`, and `prematurely closed`.

The classifier tracks throwable identity to avoid loops in malformed cause chains. A null error or an unrelated exception returns `false`. Services can use this distinction to avoid treating a client navigation, agent reconnect, or load-balancer timeout as an application fault.

### Plain-Text and String Utilities

`PlainText` provides deterministic notification text processing:

- `sanitize` removes common HTML and Markdown markup, collapses whitespace, and returns null for empty output.
- `sanitizeAndExcerpt` combines sanitization with character-based truncation.
- `excerpt` preserves Unicode code-point boundaries, backs off when a limit cuts through a word, removes trailing punctuation, and adds an ellipsis.
- `excerptToBytes` applies the same style of truncation using a UTF-8 byte budget.

The markup removal order is significant because it mirrors the web client's notification cleanup behavior. It handles HTML tags, Markdown images and links, emphasis, code spans, headings, blockquotes, and list markers.

`Strings.lowerTrimmed` returns a trimmed, lower-case value using `Locale.ROOT`, or null when the input has no text. This is suitable for canonicalizing domains and other case-insensitive identifiers.

### Email Validation

`ValidEmailValidator` implements Jakarta Bean Validation for the `ValidEmail` constraint. During initialization it compiles the regular expression supplied by the annotation. Validation rejects null values and accepts only complete matches against that expression. The validator intentionally delegates the exact syntax policy to the annotation rather than embedding a second email grammar in the core library.

### Tool-Argument Validation

The tool validation package supports validation shared by tool-agent and service code without coupling the rules to a model SDK.

- `ToolArgumentValueKind` enumerates portable predicates: non-null, has text, non-trim-empty, non-trim-blank, and pattern.
- `ToolArgumentValuePatterns` evaluates string operands against those predicates and caches compiled regular expressions. It also defines the `ENVIRONMENT_ENTRY` pattern for `NAME=value` entries.
- `ToolArgumentNormalizationPatterns` generates regular expressions that accept normalized variants. `uppercaseEnum` creates trim-tolerant, case-aware alternatives for enum values. `lowercaseClasses` expands supported character classes into lower-case-normalized alternatives and returns empty when an expression is outside the supported form.

The pattern generator is deliberately conservative: it accepts anchored expressions of a supported shape and uses `Locale.ROOT` when projecting case variants. This allows callers to normalize user or agent input without changing the original model metadata.

## Runtime Interaction Flows

### Disposable-Domain Lookup

```mermaid
sequenceDiagram
    participant Caller as "Registration or Invitation"
    participant Checker as "Disposable Domain Checker"
    participant HTTP as "Disposable Domain HTTP Client"
    participant API as "External Domain API"

    Caller->>Checker: Check normalized domain
    Checker->>HTTP: Request domain status
    HTTP->>API: GET domain path
    API-->>HTTP: JSON disposable flag
    HTTP-->>Checker: Disposable domain response
    Checker-->>Caller: Block only on positive result
    API-->>Checker: Timeout or failure
    Checker-->>Caller: Treat failure as not disposable
```

### Text Excerpt Processing

```mermaid
flowchart TD
    Input["Rich Text"] --> Markup["Strip HTML and Markdown"]
    Markup --> Whitespace["Collapse Whitespace"]
    Whitespace --> Budget{{"Exceeds Budget?"}}
    Budget -->|"no"| Output["Plain Text"]
    Budget -->|"yes"| Cut["Code-Point or UTF-8 Safe Cut"]
    Cut --> Boundary["Back Off to Word Boundary"]
    Boundary --> Punctuation["Remove Trailing Punctuation"]
    Punctuation --> Output
```

## Integration Boundaries

Openframe Core is consumed by the OpenFrame OSS Tenant services through the OpenFrame OSS Library dependency. It is particularly relevant to:

- API and authorization services, which can apply email-domain policy during user or tenant onboarding.
- Client and gateway services, which can use shared disconnect classification and tool-argument validation.
- Data and messaging modules, which can provide or consume the asset URL extension point.
- All Spring services that deserialize shared payloads and need consistent Jackson behavior.

The module does not publish REST routes or message topics. Any route, persistence behavior, or event contract belongs to the consuming service or to another library module.

## Failure and Safety Properties

- Disposable-domain checking fails open and is bounded by a short timeout.
- Disabling the external checker does not disable the local blocked-domain policy.
- Jackson compatibility avoids overriding explicit creator configuration.
- Disconnect detection follows causes safely and does not classify arbitrary exceptions as client disconnects.
- Text truncation avoids splitting Unicode surrogate pairs and supports byte limits for transport-sensitive fields.
- Tool regexes are cached after compilation, while unsupported normalization expressions are rejected rather than silently rewritten.

## Source Components

The implementations are provided by the OpenFrame OSS Library. The following links point to the exact source files represented by this documentation:

- [DisposableDomainChecker](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-core/src/main/java/com/openframe/core/email/DisposableDomainChecker.java)
- [DisposableDomainClientConfig](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-core/src/main/java/com/openframe/core/email/DisposableDomainClientConfig.java)
- [DisposableDomainHttpClient](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-core/src/main/java/com/openframe/core/email/DisposableDomainHttpClient.java)
- [DisposableDomainResponse](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-core/src/main/java/com/openframe/core/email/DisposableDomainResponse.java)
- [EmailDomainPolicyProperties](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-core/src/main/java/com/openframe/core/email/EmailDomainPolicyProperties.java)
- [KickboxDisposableDomainChecker](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-core/src/main/java/com/openframe/core/email/KickboxDisposableDomainChecker.java)
- [NoopDisposableDomainChecker](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-core/src/main/java/com/openframe/core/email/NoopDisposableDomainChecker.java)
- [Jackson2CompatibilityAutoConfiguration](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-core/src/main/java/com/openframe/core/jackson/Jackson2CompatibilityAutoConfiguration.java)
- [PreferNoArgsConstructorIntrospector](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-core/src/main/java/com/openframe/core/jackson/PreferNoArgsConstructorIntrospector.java)
- [AssetsBaseUrlProvider](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-core/src/main/java/com/openframe/core/service/AssetsBaseUrlProvider.java)
- [ClientDisconnectClassifier](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-core/src/main/java/com/openframe/core/util/ClientDisconnectClassifier.java)
- [PlainText](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-core/src/main/java/com/openframe/core/util/PlainText.java)
- [Strings](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-core/src/main/java/com/openframe/core/util/Strings.java)
- [ValidEmailValidator](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-core/src/main/java/com/openframe/core/validation/ValidEmailValidator.java)
- [ToolArgumentNormalizationPatterns](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-core/src/main/java/com/openframe/core/validation/tool/ToolArgumentNormalizationPatterns.java)
- [ToolArgumentValueKind](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-core/src/main/java/com/openframe/core/validation/tool/ToolArgumentValueKind.java)
- [ToolArgumentValuePatterns](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-core/src/main/java/com/openframe/core/validation/tool/ToolArgumentValuePatterns.java)
