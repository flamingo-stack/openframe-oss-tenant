# Email Domain Policy

The Email Domain Policy module provides configurable protection against disposable or otherwise blocked email domains. It is implemented in the OpenFrame OSS Library's `openframe-core` artifact and consumed by services in this repository through the `com.openframe.core.email` package.

The module combines deployment-managed domain sets with an optional external disposable-domain lookup. Its external dependency is deliberately fail-open: an unavailable or malformed lookup does not prevent registration or invitation flows from continuing.

## Purpose and Scope

The Email Domain Policy module supplies the following capabilities:

- A master enable switch for the policy.
- A configurable blocked-domain set.
- A configurable allowed-domain set for deployment-specific exceptions.
- An optional external disposable-domain checker.
- A declarative HTTP client for the external checker.
- Short, independently configured connection and read timeouts.
- A no-op checker when the external lookup is disabled.
- A stable `DisposableDomainChecker` interface for callers and alternative implementations.

The supplied components do not themselves expose an HTTP endpoint or persistence layer. They provide policy configuration and disposable-domain lookup infrastructure for registration, invitation, or other email-validation services elsewhere in the platform.

## Module Location and Artifact

The implementation belongs to the `com.openframe.oss:openframe-core` library. The source files are maintained in the OpenFrame OSS Library rather than this tenant repository.

| Component | Responsibility |
| --- | --- |
| `DisposableDomainChecker` | Contract for determining whether a normalized domain is disposable. |
| `EmailDomainPolicyProperties` | Binds policy and external-check settings from application configuration. |
| `DisposableDomainClientConfig` | Creates the configured declarative HTTP client when the external check is enabled. |
| `DisposableDomainHttpClient` | Defines the external `GET` request. |
| `DisposableDomainResponse` | Maps the external response body. |
| `KickboxDisposableDomainChecker` | Performs the external lookup and fails open on any exception. |
| `NoopDisposableDomainChecker` | Disables external lookups while preserving the checker contract. |

## Architecture Overview

The policy is configuration-driven. Spring Boot binds `openframe.email-domain-policy` properties, conditionally creates one checker implementation, and supplies that checker to the application components that enforce email-domain policy.

```mermaid
flowchart LR
    Config["Application Configuration"] --> Properties["EmailDomainPolicyProperties"]
    Properties --> Policy["Email Domain Policy Consumer"]
    Properties --> Selection{{"Disposable Check Enabled?"}}
    Selection -->|"true"| ClientConfig["DisposableDomainClientConfig"]
    ClientConfig --> HttpClient["DisposableDomainHttpClient"]
    HttpClient --> Kickbox["KickboxDisposableDomainChecker"]
    Selection -->|"false"| Noop["NoopDisposableDomainChecker"]
    Kickbox --> Policy
    Noop --> Policy
```

`Email Domain Policy Consumer` represents the registration, invitation, or validation component that calls the `DisposableDomainChecker` contract. That consumer is outside the provided component set, so its concrete class and enforcement order are not specified here.

## Configuration Model

`EmailDomainPolicyProperties` is a Spring component with the prefix `openframe.email-domain-policy`. All properties have usable defaults, so the policy is active without additional configuration.

| Property | Default | Meaning |
| --- | --- | --- |
| `openframe.email-domain-policy.enabled` | `true` | Master switch for the surrounding policy. When false, the policy is intended to block nothing. |
| `openframe.email-domain-policy.blocked-domains` | Empty in the Java object; library defaults may populate it | Domains blocked by the built-in policy. The library documents a bundled `config/email-domain-policy-defaults.yml` as the source of default blocked domains. |
| `openframe.email-domain-policy.allowed-domains` | Empty | Deployment-specific exceptions that take precedence over matching blocked domains. |
| `openframe.email-domain-policy.disposable-check.enabled` | `true` | Selects the external checker when true and the no-op checker when false. |
| `openframe.email-domain-policy.disposable-check.url` | `https://open.kickbox.com/v1/disposable/` | Base URL used by the declarative client. The requested domain is appended as the path. |
| `openframe.email-domain-policy.disposable-check.timeout-ms` | `1500` | Connect and read timeout, in milliseconds, for the external lookup. |

The property class uses a `LinkedHashSet` for both domain collections. This preserves insertion order while preventing duplicate entries in the bound configuration.

### Configuration Example

The following example illustrates the property shape. The actual blocked-domain contents are deployment-specific.

```yaml
openframe:
  email-domain-policy:
    enabled: true
    blocked-domains:
      - example-disposable.test
    allowed-domains:
      - exception.example.com
    disposable-check:
      enabled: true
      url: https://open.kickbox.com/v1/disposable/
      timeout-ms: 1500
```

Use the master `enabled` property when the complete email-domain policy should be disabled. Use `disposable-check.enabled` when the built-in domain policy should remain active but external lookups should not be made.

## Component Responsibilities

### Disposable Domain Checker Contract

`DisposableDomainChecker` accepts a lowercase domain without the local part of the email address. Its contract is intentionally narrow:

- Return `true` only when the domain is positively known to be disposable.
- Return `false` when it is not known to be disposable.
- Implementations must fail open when the lookup cannot be completed.

This contract keeps callers independent from the external provider and allows a deployment to replace the default checker without changing the calling code.

Source: [DisposableDomainChecker.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-core/src/main/java/com/openframe/core/email/DisposableDomainChecker.java)

### Email Domain Policy Properties

`EmailDomainPolicyProperties` binds the master policy switch, domain sets, and nested disposable-check settings. It is registered as a Spring component and uses `@ConfigurationProperties` for type-safe configuration binding.

The class documents two important precedence concepts:

1. The built-in blocked-domain set supplies the baseline policy.
2. The allowed-domain set supplies per-deployment carve-outs for domains that would otherwise be blocked.

The provided class does not normalize, compare, or enforce the sets itself. Those operations belong to the policy consumer.

Source: [EmailDomainPolicyProperties.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-core/src/main/java/com/openframe/core/email/EmailDomainPolicyProperties.java)

### External Client Configuration

`DisposableDomainClientConfig` is active when `openframe.email-domain-policy.disposable-check.enabled` is true or absent. It performs the following setup:

1. Reads the configured timeout.
2. Applies that value as both the connect timeout and read timeout.
3. Creates a Spring `RestClient` with the configured base URL.
4. Applies the library's Jackson-compatible message converters.
5. Adapts the REST client to Spring's HTTP service proxy mechanism.
6. Creates a `DisposableDomainHttpClient` bean.

The timeout is applied to each phase independently. This is important because the lookup runs inline with registration or invitation processing and must not stall those flows indefinitely.

Source: [DisposableDomainClientConfig.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-core/src/main/java/com/openframe/core/email/DisposableDomainClientConfig.java)

### Declarative HTTP Client

`DisposableDomainHttpClient` defines one request:

- HTTP method: `GET`
- Relative path: `/{domain}`
- Accept header: `application/json`
- Base URL: `openframe.email-domain-policy.disposable-check.url`
- Response type: `DisposableDomainResponse`

With the default base URL and a domain such as `example.com`, the effective request path is intended to be `/v1/disposable/example.com`.

Source: [DisposableDomainHttpClient.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-core/src/main/java/com/openframe/core/email/DisposableDomainHttpClient.java)

### Response Record

`DisposableDomainResponse` is a Java record containing one boolean field, `disposable`. A response such as `{"disposable": true}` therefore maps directly to a positive disposable-domain result.

A null response is not considered positive by `KickboxDisposableDomainChecker`; it is treated as not disposable.

Source: [DisposableDomainResponse.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-core/src/main/java/com/openframe/core/email/DisposableDomainResponse.java)

### Kickbox Disposable Domain Checker

`KickboxDisposableDomainChecker` is the default external implementation of `DisposableDomainChecker`. It is created when the external check is enabled and delegates the domain lookup to `DisposableDomainHttpClient`.

The checker returns `true` only when both conditions hold:

- The client returns a non-null response.
- The response's `disposable` field is true.

It catches any exception from the client, logs a warning containing the domain, and returns `false`. Consequently, timeouts, DNS failures, non-success responses, conversion failures, and other client exceptions do not reject a registration or invitation solely because the third-party service is unavailable.

Source: [KickboxDisposableDomainChecker.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-core/src/main/java/com/openframe/core/email/KickboxDisposableDomainChecker.java)

### No-op Disposable Domain Checker

`NoopDisposableDomainChecker` is selected when the external check is explicitly disabled. It always returns `false`, which means the external service contributes no additional blocks while the built-in policy remains available to the surrounding consumer.

The two implementations use opposite `@ConditionalOnProperty` values. This makes the selection deterministic and ensures that exactly one implementation is intended to be registered for the configured state.

Source: [NoopDisposableDomainChecker.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-core/src/main/java/com/openframe/core/email/NoopDisposableDomainChecker.java)

## Request and Decision Flow

The following flow describes the behavior represented by the supplied components. The built-in blocklist and allowlist decision is shown as the surrounding consumer's responsibility because no policy-orchestrator implementation was included in the component set.

```mermaid
flowchart TD
    Start["Email Address Submitted"] --> Normalize["Extract Lowercase Domain"]
    Normalize --> Consumer["Email Domain Policy Consumer"]
    Consumer --> PolicyEnabled{{"Policy Enabled?"}}
    PolicyEnabled -->|"no"| Allow["Allow Email Domain"]
    PolicyEnabled -->|"yes"| Allowlist{{"Allowed Domain?"}}
    Allowlist -->|"yes"| Allow
    Allowlist -->|"no"| Blocklist{{"Built-in Blocked Domain?"}}
    Blocklist -->|"yes"| Block["Block Email Domain"]
    Blocklist -->|"no"| External["DisposableDomainChecker"]
    External -->|"true"| Block
    External -->|"false"| Allow
```

The exact precedence and error response presented to an end user depend on the consumer that invokes the checker. The checker itself only supplies the external disposable-domain result.

## External Lookup Sequence

```mermaid
sequenceDiagram
    participant Consumer as Policy Consumer
    participant Checker as Disposable Domain Checker
    participant Client as HTTP Service Proxy
    participant Provider as Disposable Domain Provider
    Consumer->>Checker: isDisposable(lowercase domain)
    Checker->>Client: check(domain)
    Client->>Provider: GET /{domain}
    Provider-->>Client: JSON disposable result
    Client-->>Checker: DisposableDomainResponse
    Checker-->>Consumer: true or false
```

If the provider call fails, the checker logs the failure and returns `false` instead of propagating the exception:

```mermaid
sequenceDiagram
    participant Consumer as Policy Consumer
    participant Checker as Kickbox Checker
    participant Client as HTTP Service Proxy
    participant Provider as Disposable Domain Provider
    Consumer->>Checker: isDisposable(lowercase domain)
    Checker->>Client: check(domain)
    Client->>Provider: GET /{domain}
    Provider-->>Client: Timeout or invalid response
    Client-->>Checker: Exception
    Checker-->>Consumer: false, allow external lookup failure
```

## Conditional Bean Selection

The external-check flag affects both client creation and checker implementation selection.

| `disposable-check.enabled` | Client configuration | Checker bean | Behavior |
| --- | --- | --- | --- |
| `true` or absent | `DisposableDomainClientConfig` is active | `KickboxDisposableDomainChecker` | Performs the external lookup and fails open. |
| `false` | Client configuration is inactive | `NoopDisposableDomainChecker` | Performs no external request and always returns false. |

The property is intentionally default-on. Deployments that cannot or do not want to contact the provider should explicitly set it to false rather than relying on an unavailable service.

## Failure and Resilience Behavior

The module is designed to avoid making a third-party dependency part of the availability path for registration or invitation:

- Connection and read operations are each capped by `timeout-ms`.
- A null response is treated as not disposable.
- Any exception is caught by the default checker.
- Failed lookups are logged as warnings.
- Failed lookups return `false` and therefore fail open.
- Disabling the external check removes the HTTP client bean and uses the no-op implementation.

This design favors availability over aggressive blocking. The built-in blocked-domain policy remains the mechanism for deterministic local enforcement; the external lookup only adds a positive block when the provider explicitly reports that a domain is disposable.

## Integration Guidance

A component integrating this module should:

1. Normalize the email address and pass only its lowercase domain to `DisposableDomainChecker`.
2. Keep built-in blocked and allowed-domain evaluation in the policy layer.
3. Treat `true` from the checker as an additional disposable-domain signal.
4. Treat `false` as either a negative result or an unavailable external lookup, because the contract intentionally does not distinguish those cases.
5. Avoid adding a second provider call around the checker; timeout and failure handling are already centralized.
6. Override the external URL and timeout only through the `openframe.email-domain-policy.disposable-check` configuration.

The contract does not authorize callers to pass a full email address, mixed-case domain, or local-part value. Callers should perform normalization before invocation.

## Operational Considerations

### Configuration Ownership

The library supplies working defaults, including a default provider URL and timeout. A deployment may override the blocked and allowed sets in its own configuration. The property documentation also identifies a bundled `config/email-domain-policy-defaults.yml` as the source of library-provided blocked-domain defaults.

### Provider Availability

Provider outages are expected to be survivable. Operators should monitor warning logs for repeated disposable-domain check failures, but should not expect those failures to stop registration or invitation flows.

### Privacy and Logging

The checker logs the domain associated with a failed lookup. Deployments should consider domain values operational data when setting log retention, forwarding, or redaction policies.

### Timeout Tuning

The default `1500` millisecond timeout limits user-facing latency, but the suitable value depends on network conditions and the deployment's availability requirements. Increasing it increases the maximum time an inline policy consumer may spend waiting on the provider.

## Extension Points

The `DisposableDomainChecker` interface is the primary extension point. A custom implementation can replace the default external strategy while preserving the calling contract, provided it follows the fail-open requirement and returns true only for positively identified disposable domains.

The HTTP client and response record are also isolated from the checker contract. This keeps provider-specific transport and payload handling behind `DisposableDomainChecker` and allows a different implementation to use another provider or a local data source.

## Source References

All implementation references in this document point to the OpenFrame OSS Library revision supplied with the module components:

- [Email Domain Policy Properties](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-core/src/main/java/com/openframe/core/email/EmailDomainPolicyProperties.java)
- [Disposable Domain Checker](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-core/src/main/java/com/openframe/core/email/DisposableDomainChecker.java)
- [Disposable Domain Client Configuration](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-core/src/main/java/com/openframe/core/email/DisposableDomainClientConfig.java)
- [Disposable Domain HTTP Client](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-core/src/main/java/com/openframe/core/email/DisposableDomainHttpClient.java)
- [Disposable Domain Response](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-core/src/main/java/com/openframe/core/email/DisposableDomainResponse.java)
- [Kickbox Disposable Domain Checker](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-core/src/main/java/com/openframe/core/email/KickboxDisposableDomainChecker.java)
- [No-op Disposable Domain Checker](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-core/src/main/java/com/openframe/core/email/NoopDisposableDomainChecker.java)
