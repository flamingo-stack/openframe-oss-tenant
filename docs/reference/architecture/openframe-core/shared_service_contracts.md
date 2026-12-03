# Shared Service Contracts

## Introduction

The Shared Service Contracts module defines the service-level extension point used to resolve the base URL for downloadable assets. It is a small contract module within `openframe-core`, containing the `AssetsBaseUrlProvider` interface and no concrete implementation.

The contract keeps URL resolution independent from messaging infrastructure. A downstream application can provide a Spring bean that derives the assets URL dynamically, while consumers that do not provide a bean can continue to use the static `openframe.assets.base-url` configuration property.

## Module Location

Shared Service Contracts is a child module of `openframe-core` in the OpenFrame OSS Library. This repository consumes the library artifact `com.openframe.oss:openframe-core` at version `7.0.11`.

The implementation source is maintained in the library repository:

- [`AssetsBaseUrlProvider.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-core/src/main/java/com/openframe/core/service/AssetsBaseUrlProvider.java)

## Purpose And Responsibilities

The module has one responsibility: define how a deployment may supply an assets base URL to the download-link resolution flow.

`AssetsBaseUrlProvider` establishes the following boundary:

- **Library responsibility:** define the stable Java interface and document its fallback behavior.
- **Downstream application responsibility:** optionally implement the interface and register the implementation as a bean.
- **Download configuration responsibility:** substitute the resolved URL into download-link templates, or use the static property when no dynamic value is available.

The interface deliberately does not perform HTTP requests, read configuration, inspect tenant state, or depend on a messaging binder.

## Architecture Overview

The contract is placed in `openframe-core`, rather than in the NATS or persistence modules, so implementors can depend on it without importing messaging infrastructure. The download-link resolver consumes the contract when an implementation is available.

```mermaid
flowchart LR
    Core["openframe-core"] --> Contract["AssetsBaseUrlProvider contract"]
    Tenant["Downstream tenant deployment"] -->|"implements and registers bean"| Contract
    Contract --> Resolver["Download link resolver"]
    Config["openframe.assets.base-url property"] -->|"fallback"| Resolver
    Resolver --> Links["Resolved download links"]
```

This arrangement prevents the contract from forcing the Spring Cloud Stream binder used by the NATS messaging module onto services that use a different binder.

## Core Contract

### Assets Base URL Provider

`AssetsBaseUrlProvider` is a Java interface in the `com.openframe.core.service` package.

```java
public interface AssetsBaseUrlProvider {

    String getAssetsBaseUrl();
}
```

The method returns the base URL used to replace the `{assetsBaseUrl}` placeholder in download-link templates.

### Return Value Semantics

The return value has three meaningful states:

| Return value | Meaning | Resolver behavior |
| --- | --- | --- |
| Non-blank URL | A deployment-specific assets base URL is available | Use the returned URL |
| Blank string | No dynamic URL is available | Fall back to `openframe.assets.base-url` |
| `null` | No dynamic URL is available | Fall back to `openframe.assets.base-url` |

A typical dynamic value is a tenant-specific URL such as `https://tenant1.openframe.build`. The contract does not prescribe a hostname format, path structure, or URL validation policy.

## Download-Link Resolution Flow

The interface participates in link construction rather than in the download operation itself. A template can contain the `{assetsBaseUrl}` placeholder. The resolver first checks for a provider-supplied value and otherwise uses the static application property.

```mermaid
flowchart TD
    Template["Download-link template"] --> Resolve["Resolve assets base URL"]
    Resolve --> Provider{"Provider returns a usable URL?"}
    Provider -->|"yes"| Dynamic["Use AssetsBaseUrlProvider value"]
    Provider -->|"no"| Static["Use openframe.assets.base-url"]
    Dynamic --> Substitute["Substitute {assetsBaseUrl}"]
    Static --> Substitute
    Substitute --> Link["Final download link"]
```

The fallback is important for deployments that do not need tenant-aware URL derivation. Those deployments can configure the property without adding a provider implementation.

## Component Interaction

The component interaction is intentionally one-way. A consumer invokes `getAssetsBaseUrl()` when it needs to resolve a download link. The provider supplies only the base URL; it does not control template substitution or link delivery.

```mermaid
sequenceDiagram
    participant Resolver as Download Link Resolver
    participant Provider as AssetsBaseUrlProvider
    participant Config as Static Configuration
    Resolver->>Provider: Request assets base URL
    Provider-->>Resolver: Return URL, blank, or null
    alt Usable provider URL
        Resolver->>Resolver: Substitute provider URL into template
    else Blank or null provider result
        Resolver->>Config: Read openframe.assets.base-url
        Config-->>Resolver: Return configured base URL
        Resolver->>Resolver: Substitute configured URL into template
    end
    Resolver-->>Resolver: Produce final download link
```

## Extension Pattern

A downstream deployment may implement the contract when the assets host depends on runtime context, such as the current tenant domain.

```java
@Component
public final class TenantAssetsBaseUrlProvider implements AssetsBaseUrlProvider {

    @Override
    public String getAssetsBaseUrl() {
        return "https://tenant1.openframe.build";
    }
}
```

The example illustrates the contract shape only. A production implementation should obtain the URL from the deployment's tenant or request context and should return a blank value or `null` when that context cannot provide a valid URL, allowing the resolver to apply its documented fallback.

## Lifecycle And Failure Behavior

The contract has no lifecycle methods and does not define checked exceptions. Its operational behavior is therefore simple:

1. The application starts with either a provider bean, the static property, or both.
2. The download-link resolver requests the provider value when constructing a link.
3. A non-blank provider value takes precedence.
4. A blank or `null` value delegates to the static property.
5. The resolved base URL is substituted into the download template.

The interface itself does not specify what happens when both the provider and the static property are unavailable. That policy belongs to the download-link resolver and its surrounding configuration. Consumers should therefore configure the static property even when a dynamic provider is normally expected, unless the resolver's deployment-specific behavior explicitly guarantees another source.

## Dependency Boundaries

Shared Service Contracts has a deliberately narrow dependency profile:

- It depends on the Java type system and contains no framework-specific interface methods.
- It does not depend on NATS, Spring Cloud Stream, MongoDB, Redis, or HTTP clients.
- It can be implemented by persistence, tenant, or application modules without importing the NATS messaging module.
- The download-link resolver remains the integration point that applies the URL to a template.

This boundary allows services using different messaging binders to share the same URL-resolution contract without inheriting an unrelated binder dependency.

## Configuration And Deployment Considerations

The static fallback property is named `openframe.assets.base-url`. Its value should be a base URL suitable for concatenation with the paths represented by the download-link templates.

When introducing a provider implementation:

- Register exactly the implementation intended for the application context.
- Return a complete base URL, including the required scheme.
- Keep tenant or request-context lookup outside the contract interface.
- Return blank or `null` when dynamic resolution is unavailable so the documented property fallback remains effective.
- Avoid placing messaging-specific logic in the provider solely to obtain the URL.

## Testing Guidance

Tests for an implementation should cover the contract's value semantics and deployment behavior:

- A provider returns the expected tenant-specific URL.
- The resolver prefers a non-blank provider result over the static property.
- A blank provider result uses `openframe.assets.base-url`.
- A `null` provider result uses `openframe.assets.base-url`.
- The resulting URL correctly replaces `{assetsBaseUrl}` in a representative download template.
- The application can start without a provider when the static property is configured.

Because the interface has only one method and no state, most behavior tests belong with the provider implementation or the download-link resolver rather than in the contract module itself.

## Summary

Shared Service Contracts provides a single, stable extension point for dynamic assets-host resolution. `AssetsBaseUrlProvider` lets downstream deployments supply tenant-aware URLs while preserving a configuration-based fallback through `openframe.assets.base-url`. Keeping this interface in `openframe-core` avoids coupling consumers to NATS messaging infrastructure and maintains a clean boundary between URL resolution, application configuration, and download-link construction.
