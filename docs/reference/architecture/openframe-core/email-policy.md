# Email Policy

The Email Policy module provides a configurable safeguard for registration and invitation flows by identifying disposable email domains. It combines a deployment-managed blocklist with an optional external lookup. The policy is supplied by the `openframe-core` library from OpenFrame OSS Library and is consumed by this repository's OpenFrame services through the library artifact.

The design is deliberately fail-open for external dependencies: an unavailable, slow, malformed, or unsuccessful third-party response must not prevent a user from registering or receiving an invitation.

## Purpose And Scope

Email Policy is responsible for the domain-level portion of email acceptance decisions:

- Maintaining configured blocked and allowed domain sets.
- Selecting an external disposable-domain checker at startup.
- Calling a disposable-domain service when that check is enabled.
- Applying bounded connection and read timeouts to the external call.
- Treating external lookup failures as “not disposable.”
- Returning the external service's positive result as an additional block signal.

The provided components do not include the `EmailDomainPolicy` implementation or the registration and invitation callers. Consequently, this document describes the supplied policy infrastructure and its contract, without attributing an unshown decision method or caller to the module.

## Library And Ownership

The components are defined in the `com.openframe.oss:openframe-core` library from OpenFrame OSS Library. The repository ecosystem pins that library family at version `7.0.11`; the supplied source headers identify the corresponding upstream source files.

| Area | Implementation | Responsibility |
| --- | --- | --- |
| Policy contract | `DisposableDomainChecker` | Defines the fail-open-compatible domain lookup contract. |
| Configuration | `EmailDomainPolicyProperties` | Binds `openframe.email-domain-policy` settings and defaults. |
| External checker | `KickboxDisposableDomainChecker` | Calls the configured disposable-domain client and converts failures to an allow result. |
| Disabled-check fallback | `NoopDisposableDomainChecker` | Disables external lookups while preserving the built-in policy path. |
| HTTP setup | `DisposableDomainClientConfig` | Builds the declarative client and applies timeouts. |
| HTTP contract | `DisposableDomainHttpClient` | Maps a domain lookup to a JSON GET request. |
| Response model | `DisposableDomainResponse` | Represents the external service's `disposable` flag. |

Source files:

- [`DisposableDomainChecker.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-core/src/main/java/com/openframe/core/email/DisposableDomainChecker.java)
- [`EmailDomainPolicyProperties.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-core/src/main/java/com/openframe/core/email/EmailDomainPolicyProperties.java)
- [`KickboxDisposableDomainChecker.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-core/src/main/java/com/openframe/core/email/KickboxDisposableDomainChecker.java)
- [`NoopDisposableDomainChecker.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-core/src/main/java/com/openframe/core/email/NoopDisposableDomainChecker.java)
- [`DisposableDomainClientConfig.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-core/src/main/java/com/openframe/core/email/DisposableDomainClientConfig.java)
- [`DisposableDomainHttpClient.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-core/src/main/java/com/openframe/core/email/DisposableDomainHttpClient.java)
- [`DisposableDomainResponse.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-core/src/main/java/com/openframe/core/email/DisposableDomainResponse.java)

## Architecture Overview

The module has three layers: configuration, checker selection, and optional HTTP integration.

```mermaid
flowchart TD
    Properties["Email Domain Policy Properties"] --> Selection["Conditional Checker Selection"]
    Selection --> External["Kickbox Disposable Domain Checker"]
    Selection --> Noop["Noop Disposable Domain Checker"]
    External --> Client["Disposable Domain HTTP Client"]
    Client --> Config["Disposable Domain Client Configuration"]
    Config --> Service["External Disposable Domain Service"]
    Noop --> BuiltIn["Built-In Domain Policy"]
    External --> BuiltIn
    Properties --> BuiltIn
```

`EmailDomainPolicyProperties` is a Spring component bound to the `openframe.email-domain-policy` prefix. When the external check is enabled, Spring creates `KickboxDisposableDomainChecker` and the HTTP client configuration. When it is disabled, Spring creates `NoopDisposableDomainChecker` instead. The two implementations use opposite property conditions so exactly one checker is active for the configured state.

## Configuration Model

All settings are under `openframe.email-domain-policy`.

| Property | Default | Description |
| --- | --- | --- |
| `enabled` | `true` | Master policy switch. When false, the policy is intended to block nothing. The final policy application is outside the supplied components. |
| `blocked-domains` | Empty in the Java object | Domains blocked by the built-in policy. The library supplies defaults from its bundled `config/email-domain-policy-defaults.yml`; a deployment can override the complete set. |
| `allowed-domains` | Empty in the Java object | Per-deployment exceptions for domains that would otherwise be in `blocked-domains`. |
| `disposable-check.enabled` | `true` | Enables the external checker. When false, the no-op checker is selected. |
| `disposable-check.url` | `https://open.kickbox.com/v1/disposable/` | Base URL to which the requested domain is appended. |
| `disposable-check.timeout-ms` | `1500` | Maximum connect and read timeout applied to the HTTP request. |

The Java property name `blockedDomains` is represented by Spring Boot's relaxed binding as `blocked-domains` in YAML or properties configuration. The same convention applies to `allowedDomains` and `timeoutMs`.

A representative YAML configuration is:

```yaml
openframe:
  email-domain-policy:
    enabled: true
    blocked-domains:
      - example-disposable.test
    allowed-domains:
      - approved.example
    disposable-check:
      enabled: true
      url: https://open.kickbox.com/v1/disposable/
      timeout-ms: 1500
```

The example shows configuration shape only. The supplied source does not define whether `example-disposable.test` is present in the library's bundled defaults or how a consuming service exposes its final email decision.

## Checker Selection

Checker selection is property-driven and happens through Spring conditional component registration.

```mermaid
flowchart TD
    Start["Application Startup"] --> Enabled{"External Check Enabled?"}
    Enabled -->|"true or missing"| Kickbox["Create Kickbox Checker"]
    Enabled -->|"false"| Noop["Create Noop Checker"]
    Kickbox --> HttpConfig["Create HTTP Client Configuration"]
    Noop --> BuiltInOnly["Use Built-In Domains Only"]
    HttpConfig --> Ready["Checker Available"]
    BuiltInOnly --> Ready
```

### External Checker

`KickboxDisposableDomainChecker` implements `DisposableDomainChecker`. It delegates to `DisposableDomainHttpClient`, then returns `true` only when a non-null response has `disposable: true`.

Any exception is logged at warning level and converted to `false`. This includes failures such as timeouts, non-successful responses, malformed response bodies, and DNS or transport errors. The external lookup can therefore add a block only when it positively identifies a disposable domain; it cannot cause a registration or invitation to fail merely because the lookup service is unavailable.

### No-Op Checker

`NoopDisposableDomainChecker` is selected when `disposable-check.enabled` is false. Its `isDisposable` method always returns `false`, so only the built-in domain policy can contribute a disposable-domain match. The no-op implementation avoids constructing the external HTTP client when the feature is disabled.

## Request And Decision Flow

The supplied contract expects a lowercase domain without the local part. The external client appends that domain to its configured base URL.

```mermaid
sequenceDiagram
    participant Caller as Registration Or Invitation Caller
    participant Checker as Disposable Domain Checker
    participant Client as HTTP Client
    participant Service as External Domain Service
    Caller->>Checker: Check lowercase domain
    alt External check disabled
        Checker-->>Caller: false
    else External check enabled
        Checker->>Client: Request domain
        Client->>Service: GET base URL plus domain
        alt Positive disposable response
            Service-->>Client: JSON disposable true
            Client-->>Checker: Disposable response
            Checker-->>Caller: true
        else Non-disposable response
            Service-->>Client: JSON disposable false
            Client-->>Checker: Non-disposable response
            Checker-->>Caller: false
        else Failure or timeout
            Service-->>Client: Error or no usable response
            Client-->>Checker: Exception
            Checker-->>Caller: false and warning log
        end
    end
```

For the default URL and a domain such as `temporary.example`, the declarative client targets the base URL plus `temporary.example`. The response model expects a JSON object with a boolean `disposable` property, such as the following:

```json
{
  "disposable": true
}
```

The HTTP client declares JSON as its accepted media type and uses Spring's HTTP service proxy support. The client interface contains the path template `/{domain}`; the base URL is supplied at runtime from configuration.

## Timeout And Failure Behavior

`DisposableDomainClientConfig` creates a Spring `RestClient` backed by `SimpleClientHttpRequestFactory`. It applies `timeout-ms` independently as both the connection timeout and the read timeout. The default is 1,500 milliseconds.

This bound is important because the lookup runs inline with registration and invitation processing. The failure behavior is:

1. A request is attempted only when the external checker is enabled.
2. A successful response with `disposable: true` returns `true`.
3. A successful response with `disposable: false` returns `false`.
4. A null response returns `false`.
5. Any thrown exception is logged and returns `false`.
6. The caller remains responsible for combining this result with the built-in blocked and allowed domain sets.

The design favors availability over strict disposable-domain detection when the external service cannot be reached.

## Policy Precedence

The supplied property model defines three policy controls:

1. `enabled` is the master switch.
2. `blocked-domains` provides the deployment-managed built-in blocklist.
3. `allowed-domains` provides deployment-specific exceptions.
4. The external disposable lookup supplies an additional positive disposable-domain signal when enabled.

The source comments state that the external check only adds blocks on top of the built-in list. They also state that allowed domains are carve-outs from `blocked-domains`. The exact final precedence algorithm is not present in the supplied components, so consuming services should treat the eventual `EmailDomainPolicy` implementation as the authority for normalization, matching, and the interaction between the master switch, allowlist, blocklist, and external result.

## Extension Points

`DisposableDomainChecker` is the module's principal extension point. Implementations receive a normalized domain and must return `true` only when the domain is positively known to be disposable. Implementations should preserve the interface contract:

- Accept a lowercase domain without the local part.
- Fail open when an external dependency cannot provide a reliable answer.
- Avoid turning transport or parsing failures into a disposable result.
- Keep latency bounded when invoked synchronously from user-facing flows.

The standard external implementation is Kickbox-oriented because its default endpoint returns the required `disposable` boolean. A different provider can be integrated by supplying another implementation and matching the response and error-handling contract.

## Operational Considerations

- Keep the timeout short enough that registration and invitation requests are not held by a third-party service.
- Disable `disposable-check` when outbound access to the configured endpoint is not available or when only the built-in list is desired.
- Review `blocked-domains` and `allowed-domains` together because the allowlist is intended to provide explicit carve-outs.
- Treat warning logs from `KickboxDisposableDomainChecker` as availability or integration signals, not as evidence that a domain is disposable.
- Protect configuration changes because replacing the blocked-domain set changes which email domains can be accepted.
- Verify the configured endpoint's response shape before changing `disposable-check.url`; the client expects a JSON object containing `disposable`.

## Testing Guidance

Tests for this module should cover the observable contracts represented by the supplied components:

- A `true` response produces `true` from the external checker.
- A `false` response produces `false`.
- A null response produces `false`.
- Exceptions from the client produce `false` and do not escape the checker.
- Disabling the external check selects the no-op implementation.
- The HTTP client uses the configured base URL and appends the supplied domain.
- The configured timeout is applied to both connection and read operations.
- Configuration binding preserves independent blocked and allowed domain sets.

Tests of the final allow or block decision should be placed around the actual `EmailDomainPolicy` implementation and its registration or invitation callers, which were not included in the supplied component set.

## Summary

Email Policy is a small, configuration-driven boundary around disposable email-domain detection. It provides a built-in policy configuration, an optional external lookup, mutually exclusive Spring checker implementations, and bounded HTTP behavior. Its most important reliability property is fail-open handling: only a positive disposable-domain response adds an external block, while service failures leave the external check inconclusive.
