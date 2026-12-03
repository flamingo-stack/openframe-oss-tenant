# Openframe Security Core

Openframe Security Core is the shared JWT security foundation consumed from the OpenFrame OSS Library. In OpenFrame OSS Tenant, it is supplied by the Maven artifact `com.openframe.oss:openframe-security-core` at version `7.0.11`. The module provides Spring Security bean configuration for signing and verifying JSON Web Tokens, plus a small extension contract for observing authorization failures.

The implementation is intentionally focused. It does not define login endpoints, OAuth browser flows, tenant discovery, user persistence, or gateway routing. Those responsibilities belong to the application and to adjacent security modules. Openframe Security Core supplies the cryptographic wiring that those applications can reuse.

## Responsibilities

The module has three documented responsibilities:

- Build a `JwtEncoder` backed by an RSA public/private key pair.
- Build a `JwtDecoder` backed by the corresponding RSA public key.
- Define `AccessDeniedObserver`, an interface that lets a host application react to Spring Security access-denied events without coupling the core module to a particular logging, metrics, or response-handling strategy.

The source files are maintained in the OpenFrame OSS Library:

- [`AccessDeniedObserver.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-security-core/src/main/java/com/openframe/gatewayauth/AccessDeniedObserver.java)
- [`JwtSecurityConfig.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-security-core/src/main/java/com/openframe/security/config/JwtSecurityConfig.java)
- [`KeyConfig.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-security-core/src/main/java/com/openframe/security/jwt/KeyConfig.java)

## Architecture Overview

Openframe Security Core sits below application security configuration. A host application supplies key configuration, Spring discovers `JwtSecurityConfig`, and the configuration exposes encoder and decoder beans to the application security context.

```mermaid
flowchart LR
    App["OpenFrame Service"] --> Spring["Spring Application Context"]
    Spring --> Config["JwtSecurityConfig"]
    Config --> KeySource["JwtConfig key source"]
    KeySource --> PublicKey["RSA public key"]
    KeySource --> PrivateKey["RSA private key"]
    PublicKey --> Decoder["Nimbus JwtDecoder"]
    PublicKey --> Jwk["RSA JWK"]
    PrivateKey --> Jwk
    Jwk --> Encoder["Nimbus JwtEncoder"]
    Decoder --> Validate["JWT validation"]
    Encoder --> Sign["JWT signing"]
    Spring --> Observer["AccessDeniedObserver implementations"]
    Observer --> Denied["Authorization failure handling"]
```

### Runtime Boundaries

The module establishes cryptographic primitives, but the surrounding service determines how they are used:

- A resource server or API security chain uses `JwtDecoder` to validate incoming bearer tokens.
- An authorization or internal service uses `JwtEncoder` to issue signed tokens when appropriate.
- Application-specific security handlers may implement `AccessDeniedObserver` to record or process rejected authorization decisions.
- Key loading, secret storage, rotation, token claims, issuer validation, endpoint authorization, and HTTP error responses remain outside the three supplied source files.

## Components

### `JwtSecurityConfig`

`JwtSecurityConfig` is a Spring `@Configuration` class in `com.openframe.security.config`. It exposes two beans.

#### `jwtEncoder`

The `jwtEncoder` method accepts a `JwtConfig` dependency and loads both an `RSAPublicKey` and an `RSAPrivateKey`. It combines those keys into a Nimbus `RSAKey`, wraps that key in a `JWKSet`, and creates an immutable JWK source for `NimbusJwtEncoder`.

The resulting encoder can sign JWTs with the configured RSA private key. The public key is included in the JWK representation so the signing key has a complete asymmetric identity within the encoder configuration.

#### `jwtDecoder`

The `jwtDecoder` method accepts the same key-configuration dependency and loads only the RSA public key. It constructs a `NimbusJwtDecoder` with that key.

This creates the expected asymmetric boundary: signing requires the private key, while verification requires only the public key. The decoder method does not, in the shown implementation, configure issuer, audience, clock skew, or claim-specific validators. Those controls must be supplied by the consuming Spring Security configuration if required.

### `KeyConfig`

`KeyConfig` is a Lombok `@Data` value object in `com.openframe.security.jwt` with one property, `value`. Its `toRSAPublicKey` method converts a PEM-encoded RSA public key into a Java `RSAPublicKey`:

1. Remove the `BEGIN PUBLIC KEY` and `END PUBLIC KEY` markers.
2. Remove all whitespace.
3. Base64-decode the remaining content.
4. Wrap the bytes in an X.509 `X509EncodedKeySpec`.
5. Ask the RSA `KeyFactory` to create the public key.

The method throws the underlying checked exception when the value is missing, malformed, not valid Base64, or not a valid RSA X.509 public-key encoding. Callers should therefore validate configuration at startup and provide an operationally safe failure path.

The supplied `JwtSecurityConfig` refers to a type named `JwtConfig`, while the supplied key utility is named `KeyConfig`. This documentation does not assume that the two types are interchangeable. The concrete `JwtConfig` contract, its private-key loading behavior, and its binding configuration are outside the provided component set and must be verified in the consuming application or the library source before documenting them as part of this module.

### `AccessDeniedObserver`

`AccessDeniedObserver` is a single-method interface in `com.openframe.gatewayauth`:

- `onAccessDenied(AccessDeniedException denied)` receives the Spring Security exception describing a rejected authorization decision.

The interface is an observation seam rather than a complete access-denied handler. Implementations can connect the event to logging, metrics, audit records, tracing, or gateway-specific behavior. Because the interface exposes the Spring `AccessDeniedException`, implementations can inspect the failure while the core module remains independent of a particular application response format.

## JWT Signing And Verification Flow

```mermaid
sequenceDiagram
    participant Service as "OpenFrame Service"
    participant Context as "Spring Context"
    participant Config as "JwtSecurityConfig"
    participant Keys as "JwtConfig"
    participant Encoder as "JwtEncoder"
    participant Decoder as "JwtDecoder"

    Service->>Context: Start application
    Context->>Config: Discover configuration
    Config->>Keys: Load RSA public and private keys
    Keys-->>Config: Return key pair
    Config->>Encoder: Create Nimbus encoder from RSA JWK
    Config->>Decoder: Create Nimbus decoder from public key
    Service->>Encoder: Sign JWT
    Encoder-->>Service: Return signed token
    Service->>Decoder: Verify incoming JWT
    Decoder-->>Service: Return validated claims or failure
```

## Key Material And Trust Model

The implementation uses asymmetric RSA cryptography:

- The private key is needed to produce signatures and should remain confined to trusted token-issuing processes.
- The public key is sufficient to verify signatures and can be distributed to services that validate tokens.
- The encoder uses an immutable in-memory JWK source, so key changes require rebuilding or reconfiguring the application context unless the surrounding configuration supplies a different lifecycle mechanism.
- `KeyConfig.toRSAPublicKey` expects a public key in PEM form using the generic `PUBLIC KEY` header, which corresponds to an X.509 subject-public-key encoding. It does not, as shown, parse an RSA-specific `RSA PUBLIC KEY` PEM structure.

No key rotation, JWKS endpoint, encrypted key storage, or remote key retrieval behavior is implemented in the supplied files.

## Error Handling And Security Considerations

The key conversion and bean factory methods declare `throws Exception`. Consequently, malformed key material can prevent successful bean creation and may stop the application from starting. This is generally preferable to silently running without valid token verification, but deployment diagnostics should make the configuration problem visible without exposing private key material.

When integrating the module, verify the following in the host service:

- The public and private keys belong to the same RSA key pair.
- Private-key values are not written to logs, metrics, exception messages, or generated configuration artifacts.
- Decoder validators enforce the required issuer, audience, expiration, and not-before semantics.
- Authorization failures are mapped to an appropriate HTTP response separately from observation through `AccessDeniedObserver`.
- Key rotation and rollover behavior is defined before replacing a key used by already-issued tokens.

## Integration With OpenFrame OSS Tenant

OpenFrame OSS Tenant consumes the security artifact as part of the OpenFrame OSS Library dependency set. The tenant repository packages multiple Spring services, including the API, authorization server, client, external API, gateway, management, and stream services. The service-specific security chains and endpoint controllers are not defined in this module; Openframe Security Core supplies reusable JWT infrastructure that those services can incorporate.

At deployment time, the tenant release workflow publishes service images under the tenant container registry and the tenant manifests deploy the service images. The security module itself is a Maven library dependency rather than a separately deployed process.

```mermaid
flowchart TD
    Library["OpenFrame OSS Library"] --> Artifact["openframe-security-core 7.0.11"]
    Artifact --> Api["OpenFrame API"]
    Artifact --> Auth["Authorization Server"]
    Artifact --> Gateway["OpenFrame Gateway"]
    Artifact --> Client["OpenFrame Client"]
    Artifact --> External["External API"]
    Api --> Runtime["Tenant Runtime"]
    Auth --> Runtime
    Gateway --> Runtime
    Client --> Runtime
    External --> Runtime
```

The dependency relationship above describes the tenant's library supply chain. It does not imply that every listed service instantiates both JWT beans; actual bean usage depends on each service's application configuration.

## Configuration Checklist

Before enabling the module in a service, confirm:

1. A `JwtConfig` bean is available because `JwtSecurityConfig` requires it for both bean factories.
2. The key loader can provide a valid RSA public key and, where token issuance is enabled, the matching private key.
3. Spring Security is configured to consume the exposed `JwtDecoder` for bearer-token validation.
4. Token claims and validators match the service's trust boundaries.
5. Any `AccessDeniedObserver` implementation is registered by the host application if authorization-failure observation is needed.
6. Operational logs expose configuration failures without revealing PEM contents or private-key values.

## Scope And Non-Goals

Openframe Security Core does not, based on the supplied source:

- Expose REST or GraphQL authentication endpoints.
- Manage users, tenants, sessions, OAuth clients, or refresh tokens.
- Persist keys or authorization events.
- Define gateway routes or WebSocket policy.
- Implement access-denied HTTP responses.
- Provide a public JWKS endpoint or automatic key rotation.

Those capabilities should be documented from the respective consuming service or adjacent OpenFrame security modules when their source components are available.
