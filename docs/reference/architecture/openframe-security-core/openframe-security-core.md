# Openframe Security Core

Openframe Security Core is the shared JWT and authorization-support module used by OpenFrame services. It is published by the OpenFrame OSS Library as `com.openframe.oss:openframe-security-core` at version `7.0.11` and consumed by this tenant repository through its Maven dependency set.

The module provides three focused capabilities:

- An extension point for observing Spring Security access-denied events.
- Spring beans for encoding and decoding RSA-signed JSON Web Tokens.
- A small configuration model that converts PEM-formatted RSA public keys into Java security keys.

The implementation lives in the OpenFrame OSS Library rather than this tenant repository. The source links below point to the pinned library revision represented by the supplied component metadata.

## Architecture Overview

Openframe Security Core sits beneath application-specific authentication and authorization configuration. Applications supply key material through their security configuration, while this module adapts that material to Spring Security's JWT interfaces.

```mermaid
flowchart LR
    App["OpenFrame Service"] --> Security["Openframe Security Core"]
    Security --> Config["JWT Key Configuration"]
    Config --> PublicKey["RSA Public Key"]
    Config --> PrivateKey["RSA Private Key"]
    PublicKey --> Decoder["Nimbus JWT Decoder"]
    PublicKey --> Encoder["Nimbus JWT Encoder"]
    PrivateKey --> Encoder
    App --> Denied["Access Denied Handling"]
    Denied --> Observer["AccessDeniedObserver"]
```

At runtime, the application context creates the JWT encoder and decoder from `JwtSecurityConfig`. The encoder signs tokens with an RSA private key and publishes the matching public key in an in-memory JWK set. The decoder validates tokens with the RSA public key. Authorization failures can be forwarded to an implementation of `AccessDeniedObserver`.

## Components

### JWT Security Configuration

`JwtSecurityConfig` is a Spring `@Configuration` class that exposes two beans:

- `jwtEncoder(JwtConfig jwtConfig)` creates a `NimbusJwtEncoder`.
- `jwtDecoder(JwtConfig jwtUtils)` creates a `NimbusJwtDecoder` backed by the configured RSA public key.

The encoder builds an RSA JWK from the configured public and private keys, wraps it in an immutable JWK set, and passes it to Nimbus. The decoder is constructed directly with the public key. This establishes an asymmetric trust model: signing requires the private key, while verification requires only the public key.

Source: [JwtSecurityConfig.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-security-core/src/main/java/com/openframe/security/config/JwtSecurityConfig.java)

### RSA Key Configuration

`KeyConfig` is a Lombok data class containing a string-valued key configuration. Its `toRSAPublicKey()` method:

1. Removes the `BEGIN PUBLIC KEY` and `END PUBLIC KEY` PEM markers.
2. Removes whitespace from the remaining value.
3. Base64-decodes the body.
4. Builds an `X509EncodedKeySpec`.
5. Uses the RSA `KeyFactory` to create an `RSAPublicKey`.

The method expects an X.509 SubjectPublicKeyInfo representation of an RSA public key. Invalid PEM text, invalid Base64, an incompatible key algorithm, or malformed encoded bytes causes the underlying checked exception to propagate to the caller.

Source: [KeyConfig.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-security-core/src/main/java/com/openframe/security/jwt/KeyConfig.java)

### Access-Denied Observation

`AccessDeniedObserver` is a functional-style contract with one operation:

- `onAccessDenied(AccessDeniedException denied)` receives the Spring Security exception describing a rejected authorization attempt.

The interface does not prescribe logging, metrics, HTTP response handling, notification, or audit behavior. Each integrating service can provide an implementation appropriate to its boundary and operational requirements.

Source: [AccessDeniedObserver.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-security-core/src/main/java/com/openframe/gatewayauth/AccessDeniedObserver.java)

## JWT Lifecycle

The following flow shows how key material becomes Spring Security infrastructure.

```mermaid
sequenceDiagram
    participant App as "OpenFrame Service"
    participant Config as "JwtSecurityConfig"
    participant Keys as "JwtConfig"
    participant Nimbus as "Nimbus JWT Components"

    App->>Config: Start Spring application context
    Config->>Keys: loadPublicKey()
    Config->>Keys: loadPrivateKey()
    Config->>Nimbus: Build RSA JWK and immutable JWK set
    Nimbus-->>App: Register JwtEncoder bean
    Config->>Keys: loadPublicKey()
    Config->>Nimbus: Build decoder with RSA public key
    Nimbus-->>App: Register JwtDecoder bean
    App->>Nimbus: Encode or decode JWT
```

The configuration class obtains keys during bean creation. Consequently, key-loading failures occur during application startup rather than being deferred until the first token operation.

## Security Boundaries and Operational Considerations

### Private-Key Protection

The private key is used only when constructing the encoder and must be protected by the integrating service's secret-management and deployment controls. It should not be exposed through logs, diagnostic endpoints, source control, or client-visible configuration.

### Public-Key Distribution

The public key is sufficient for verification and may be distributed to components that need to validate tokens. It does not permit token signing. The decoder in this module uses the configured public key directly, so key rotation requires coordinated configuration and application lifecycle handling.

### Key Format

`KeyConfig` removes only the standard public-key PEM markers used by the implementation. Configuration should therefore provide a PEM value with the expected `PUBLIC KEY` header and an X.509-encoded RSA key body. PKCS#1-specific headers or unrelated certificate text are not documented as supported by this implementation.

### Authorization Failure Handling

`AccessDeniedObserver` is an observation boundary, not an access-control decision maker. Authorization remains the responsibility of Spring Security and the surrounding application configuration. Observer implementations should avoid changing the security decision unexpectedly and should treat exception details as potentially sensitive.

## Integration Model

Openframe Security Core is a library component of the tenant's service artifacts, not a standalone deployable process. The tenant repository publishes multiple Maven service artifacts and consumes the OpenFrame OSS Library security artifact at version `7.0.11`. The module therefore participates in each consuming service's Spring application context wherever the dependency and configuration are enabled.

The module itself does not define HTTP routes, persistence, message subjects, or database schemas. Service-specific controllers, filters, OAuth flows, and tenant handling are layered around these primitives by other OpenFrame modules.

## Failure Modes

| Condition | Observed behavior | Operational implication |
| --- | --- | --- |
| Missing or malformed public key | Public-key parsing or decoder construction fails | The application may fail while creating security beans |
| Missing or malformed private key | Encoder construction fails | Token issuance cannot be initialized |
| Unsupported key encoding | Java key conversion throws an exception | Correct the configured PEM and encoding format |
| Access denied during request processing | An observer may receive `AccessDeniedException` | The integrating service decides how to log, measure, or translate the event |
| Public/private key mismatch | Signature generation and verification are incompatible | Use a matching RSA key pair and rotate both sides consistently |

## Component Reference

| Component | Responsibility | Source |
| --- | --- | --- |
| `AccessDeniedObserver` | Observes authorization failures | [AccessDeniedObserver.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-security-core/src/main/java/com/openframe/gatewayauth/AccessDeniedObserver.java) |
| `JwtSecurityConfig` | Registers Nimbus JWT encoder and decoder beans | [JwtSecurityConfig.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-security-core/src/main/java/com/openframe/security/config/JwtSecurityConfig.java) |
| `KeyConfig` | Converts configured PEM text to an RSA public key | [KeyConfig.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-security-core/src/main/java/com/openframe/security/jwt/KeyConfig.java) |

## Summary

Openframe Security Core centralizes the cryptographic wiring and authorization-observation contract shared by OpenFrame services. `KeyConfig` turns configured PEM text into an RSA public key, `JwtSecurityConfig` exposes Nimbus-based JWT encoding and decoding, and `AccessDeniedObserver` gives applications a controlled extension point for rejected authorization attempts. Together, these components provide reusable security infrastructure while leaving service-specific authentication flows, policies, endpoints, and failure responses to their respective application modules.
