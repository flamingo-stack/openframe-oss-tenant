# Openframe Security Core

## Purpose

Openframe Security Core is the shared security library used by OpenFrame services to create and validate JSON Web Tokens (JWTs) and to observe authorization failures. It is published by the OpenFrame OSS Library as the Maven artifact `com.openframe.oss:openframe-security-core` and is consumed by this repository at version `7.0.11`.

The module provides three focused capabilities:

- **RSA key material conversion** through `KeyConfig`.
- **Spring Security JWT infrastructure** through `JwtSecurityConfig`.
- **An authorization-denied extension point** through `AccessDeniedObserver`.

The implementation is intentionally small. It supplies reusable security primitives while leaving application-specific authentication rules, endpoint authorization, tenant behavior, and access-denied handling to the service that embeds it.

## Module Boundaries

Openframe Security Core is a library module in the OpenFrame OSS Library, not a standalone service. In this repository, it is one of the pinned upstream libraries used by the OpenFrame service applications.

| Concern | Responsibility | Primary Component |
| --- | --- | --- |
| Key parsing | Converts a PEM-encoded RSA public key into an `RSAPublicKey` | [`KeyConfig`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-security-core/src/main/java/com/openframe/security/jwt/KeyConfig.java) |
| JWT encoding | Creates a Nimbus-backed Spring `JwtEncoder` from an RSA key pair | [`JwtSecurityConfig`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-security-core/src/main/java/com/openframe/security/config/JwtSecurityConfig.java) |
| JWT decoding | Creates a Nimbus-backed Spring `JwtDecoder` from the RSA public key | [`JwtSecurityConfig`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-security-core/src/main/java/com/openframe/security/config/JwtSecurityConfig.java) |
| Authorization failure notification | Defines a callback contract for denied access events | [`AccessDeniedObserver`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-security-core/src/main/java/com/openframe/gatewayauth/AccessDeniedObserver.java) |

## Architecture Overview

The library connects application configuration to Spring Security's JWT interfaces. `JwtSecurityConfig` receives a `JwtConfig` object, asks it for the public and private RSA keys, and exposes encoder and decoder beans. `KeyConfig` supplies a public-key conversion utility that can be used by the broader security configuration when key material is represented as PEM text.

```mermaid
flowchart LR
    App["OpenFrame Service Application"] --> Spring["Spring Application Context"]
    Spring --> JwtConfig["JwtConfig Key Provider"]
    JwtConfig --> PublicKey["RSA Public Key"]
    JwtConfig --> PrivateKey["RSA Private Key"]
    PublicKey --> Decoder["Nimbus JwtDecoder"]
    PublicKey --> Jwk["RSA JWK"]
    PrivateKey --> Jwk
    Jwk --> Encoder["Nimbus JwtEncoder"]
    Spring --> Observer["AccessDeniedObserver Implementations"]
```

## Component Details

### Jwt Security Configuration

`JwtSecurityConfig` is a Spring `@Configuration` class. It contributes two beans:

- `jwtEncoder(JwtConfig jwtConfig)` returns a `JwtEncoder`.
- `jwtDecoder(JwtConfig jwtUtils)` returns a `JwtDecoder`.

#### JWT Encoder

The encoder method performs the following steps:

1. Loads the RSA public key from `JwtConfig`.
2. Loads the RSA private key from `JwtConfig`.
3. Builds an RSA JWK containing both keys.
4. Wraps the JWK in a `JWKSet` and `ImmutableJWKSet` source.
5. Creates a `NimbusJwtEncoder` from that source.

The private key is therefore required for signing tokens. The public key is included in the same JWK representation and is available to the encoder's Nimbus implementation as part of the key material.

#### JWT Decoder

The decoder method loads the RSA public key from `JwtConfig` and passes it to `NimbusJwtDecoder.withPublicKey(...).build()`. Verification is consequently based on the public half of the RSA key pair. The method does not define issuer, audience, expiration, or claim policies itself; those policies must be configured by the consuming service's Spring Security setup.

```mermaid
sequenceDiagram
    participant Context as "Spring Context"
    participant Config as "JwtSecurityConfig"
    participant Keys as "JwtConfig"
    participant Nimbus as "Nimbus JWT Components"

    Context->>Config: Create security configuration
    Config->>Keys: loadPublicKey()
    Keys-->>Config: RSAPublicKey
    Config->>Keys: loadPrivateKey()
    Keys-->>Config: RSAPrivateKey
    Config->>Nimbus: Build JwtEncoder from RSA JWK
    Config->>Nimbus: Build JwtDecoder from public key
    Nimbus-->>Context: Register JWT beans
```

### Key Configuration

`KeyConfig` is a Lombok `@Data` class with one property, `value`, representing a PEM-formatted public key. Its `toRSAPublicKey()` method converts that text into a Java RSA public-key object.

The conversion process is:

1. Remove the `-----BEGIN PUBLIC KEY-----` and `-----END PUBLIC KEY-----` markers.
2. Remove all whitespace, including line breaks.
3. Base64-decode the remaining content.
4. Wrap the decoded bytes in an `X509EncodedKeySpec`.
5. Ask an RSA `KeyFactory` to generate an `RSAPublicKey`.

The method throws `Exception` for malformed PEM content, invalid Base64, an unsupported key format, or key-generation failures. Callers should treat the configured value as sensitive security configuration and fail startup or configuration validation clearly when conversion fails.

### Access Denied Observer

`AccessDeniedObserver` is a functional contract in the gateway-auth package. It declares:

```java
void onAccessDenied(AccessDeniedException denied);
```

The interface does not provide an implementation or prescribe a response format. A consuming service can implement it to connect Spring Security authorization failures to application-specific behavior such as structured logging, metrics, auditing, or gateway error handling.

Because the callback receives Spring Security's `AccessDeniedException`, implementations can inspect the original denial while keeping the shared library independent of a particular web response model.

## Runtime Flow

The following flow describes the security primitives supplied by the module. Application-specific filters and authorization rules are outside this module's implementation boundary.

```mermaid
flowchart TD
    Start["Service Starts"] --> Load["Load JwtConfig"]
    Load --> Parse["Resolve RSA Key Material"]
    Parse --> Beans["Register JwtEncoder and JwtDecoder"]
    Beans --> Request["Receive Authenticated Request"]
    Request --> Verify["Verify JWT with RSA Public Key"]
    Verify --> Allowed{"Authorization Allowed?"}
    Allowed -->|"yes"| Continue["Continue to Service Handler"]
    Allowed -->|"no"| Denied["Raise AccessDeniedException"]
    Denied --> Notify["Invoke AccessDeniedObserver When Registered"]
```

## Configuration and Key Handling

Openframe Security Core expects a separate `JwtConfig` provider to expose the RSA keys. The provided component source shows the following required operations:

- `loadPublicKey()` must return an `RSAPublicKey`.
- `loadPrivateKey()` must return an `RSAPrivateKey` when the encoder is created.

`KeyConfig` itself stores a string value and only parses public-key material. It does not load files, read environment variables, rotate keys, or persist secrets. Those responsibilities belong to the application configuration layer.

For safe operation:

- Keep private-key material outside source control.
- Ensure the public and private keys belong to the same RSA key pair.
- Validate PEM formatting before constructing JWT beans.
- Treat startup failures from key parsing or key loading as configuration errors.
- Define issuer, audience, lifetime, and claim validation in the consuming service rather than assuming this module provides those policies.

## Integration in OpenFrame OSS Tenant

The repository's ecosystem metadata records Openframe Security Core as an upstream Maven dependency of OpenFrame OSS Tenant at version `7.0.11`. The repository publishes several service artifacts, including the API, authorization server, client, external API, gateway, management, stream, and configuration services.

The security library is relevant wherever those applications need shared JWT infrastructure or access-denied observation. The module itself does not define service routes, tenant routing, login pages, OAuth flows, or gateway proxy rules. Those behaviors are supplied by the consuming application modules and by other OpenFrame OSS Library artifacts.

At the deployment level, the tenant manifests run separate service images. The security library is compiled into the relevant application artifacts rather than deployed as its own container.

## Dependency Relationships

```mermaid
flowchart LR
    Tenant["OpenFrame OSS Tenant"] -->|"Maven 7.0.11"| Library["OpenFrame Security Core"]
    Library --> SpringSecurity["Spring Security OAuth2 JWT"]
    Library --> Nimbus["Nimbus JOSE JWT"]
    Library --> JavaCrypto["Java RSA and X509 APIs"]
    Library --> Lombok["Lombok Data Model"]
```

The direct library-to-framework relationships visible in the provided source are:

- Spring Security supplies `JwtEncoder`, `JwtDecoder`, and `AccessDeniedException`.
- Nimbus supplies `NimbusJwtEncoder`, `NimbusJwtDecoder`, JWK objects, and the immutable JWK source.
- Java security APIs supply `KeyFactory`, `RSAPublicKey`, `RSAPrivateKey`, and `X509EncodedKeySpec`.
- Lombok generates the data-class methods for `KeyConfig`.

## Failure Modes and Operational Considerations

| Failure point | Likely cause | Operational effect |
| --- | --- | --- |
| `KeyConfig.toRSAPublicKey()` | Missing PEM markers, malformed Base64, or an invalid X.509 key | Public-key conversion fails and dependent security initialization cannot complete |
| `JwtSecurityConfig.jwtEncoder(...)` | Public or private key cannot be loaded | Token encoding bean creation fails |
| `JwtSecurityConfig.jwtDecoder(...)` | Public key cannot be loaded or is invalid | Token decoding bean creation fails |
| Access-denied callback | Observer implementation throws while processing the denial | Service-specific error handling may be affected; implementations should be defensive |
| JWT policy mismatch | Issuer, audience, expiration, or claims are configured inconsistently by consumers | Valid tokens may be rejected or unsuitable tokens may pass application-level checks |

The shared module does not expose health checks, key rotation, metrics, or fallback behavior. Services requiring those capabilities should add them around the supplied beans and observer contract.

## Source References

The documented implementation is provided by the OpenFrame OSS Library:

- [`AccessDeniedObserver.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-security-core/src/main/java/com/openframe/gatewayauth/AccessDeniedObserver.java)
- [`JwtSecurityConfig.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-security-core/src/main/java/com/openframe/security/config/JwtSecurityConfig.java)
- [`KeyConfig.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-security-core/src/main/java/com/openframe/security/jwt/KeyConfig.java)

The upstream artifact version consumed by this repository is `7.0.11`, while the source links above identify the exact upstream revision represented by the supplied component definitions.
