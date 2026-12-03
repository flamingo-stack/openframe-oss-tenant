# Tool Credentials Response

## Overview

The Tool Credentials Response module defines the credentials payload used by the OpenFrame test-service external-tool DTOs. It models the username and password associated with a tool and optionally groups API-key authentication details in a nested `ToolApiKeyResponse` object.

The class is part of the `openframe-test-service-core` library consumed by the OpenFrame OSS Tenant test service. It is generated from the OpenFrame External API OpenAPI contract, version 1.1.0, and is intended to keep test data structures aligned with the external API schema.

Source implementation: [ToolCredentialsResponse.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/data/dto/external/tool/ToolCredentialsResponse.java)

## Module Context

Tool Credentials Response belongs to the external-tool DTO area of `openframe-test-service-core`. It is a transport model rather than a service, persistence component, or authentication processor. The model can represent more than one credential style in a single response: conventional username/password credentials and an optional API key descriptor.

```mermaid
flowchart TD
    Contract["OpenFrame External API contract"] --> Generator["Generated DTO model"]
    Generator --> Credentials["Tool Credentials Response"]
    Credentials --> Username["Username and password fields"]
    Credentials --> ApiKey["Nested API key descriptor"]
    Credentials --> TestService["OpenFrame test service"]
```

## Responsibilities

The module has four focused responsibilities:

- Represent a tool's username as a nullable string field.
- Represent a tool's password as a nullable string field.
- Represent optional API-key metadata through `ToolApiKeyResponse`.
- Support JSON serialization and deserialization for external API test flows while tolerating fields added by the server.

It does not validate credential strength, authenticate a user, retrieve secrets, encrypt values, or make network requests. Those concerns belong to the callers and to the services that use this transport object.

## Class Definition

`ToolCredentialsResponse` is a Lombok-backed Java data-transfer object in the package `com.openframe.test.data.dto.external.tool`.

```java
@Data
@Builder
@NoArgsConstructor
@AllArgsConstructor
@JsonIgnoreProperties(ignoreUnknown = true)
public class ToolCredentialsResponse {

    private String username;

    private String password;

    private ToolApiKeyResponse apiKey;
}
```

### Annotations

| Annotation | Role |
| --- | --- |
| `@Data` | Generates accessors, `equals`, `hashCode`, `toString`, and required data-object methods. |
| `@Builder` | Provides a builder for readable fixture and test-object construction. |
| `@NoArgsConstructor` | Provides a no-argument constructor for Jackson and other reflective consumers. |
| `@AllArgsConstructor` | Provides a constructor accepting all declared fields in declaration order. |
| `@JsonIgnoreProperties(ignoreUnknown = true)` | Allows deserialization to succeed when the API response contains properties not represented by this DTO. |

## Field Model

| Field | Java type | JSON property | Meaning |
| --- | --- | --- | --- |
| `username` | `String` | `username` | Username used by a tool's conventional credential scheme. |
| `password` | `String` | `password` | Password associated with the tool credentials. |
| `apiKey` | `ToolApiKeyResponse` | `apiKey` | Optional structured API-key information, including the key value, key type, and key name. |

No validation annotations or default values are declared. Consequently, each field may be absent or `null` unless validation is imposed by a caller or by the API contract at a higher layer.

## Credential Shape

The DTO intentionally supports a composite representation. A response may contain username/password values, API-key information, or both, depending on the external tool and the contract response.

```mermaid
classDiagram
    class ToolCredentialsResponse {
        +String username
        +String password
        +ToolApiKeyResponse apiKey
    }
    class ToolApiKeyResponse {
        +String key
        +String type
        +String keyName
    }
    ToolCredentialsResponse --> ToolApiKeyResponse : contains optionally
```

The nested API-key type is defined alongside this DTO in the external-tool DTO group. Its fields describe the key itself rather than changing the semantics of `username` or `password`.

## JSON Representation

Jackson uses the Java property names by default. A representative serialized shape is:

```json
{
  "username": "tool-user",
  "password": "tool-password",
  "apiKey": {
    "key": "tool-api-key",
    "type": "bearer",
    "keyName": "Authorization"
  }
}
```

The example describes the wire shape only. Real credential values must be supplied through the surrounding test or integration flow and must not be committed to source control or documentation.

Because `@JsonIgnoreProperties(ignoreUnknown = true)` is present, a payload such as the following remains deserializable even when the server adds a property that this version of the DTO does not know about:

```json
{
  "username": "tool-user",
  "password": "tool-password",
  "apiKey": null,
  "credentialSource": "external-vault"
}
```

Unknown properties are ignored; they are not retained by the object and cannot be recovered from it after deserialization.

## Object Construction

The generated builder is the clearest construction mechanism for fixtures and test inputs:

```java
ToolCredentialsResponse credentials = ToolCredentialsResponse.builder()
    .username("tool-user")
    .password("tool-password")
    .apiKey(apiKeyResponse)
    .build();
```

The no-argument constructor and generated setters support Jackson population and mutable fixture setup. The all-argument constructor is available when all three values are already available, but using positional arguments can be less readable because the constructor order follows field declaration order: `username`, `password`, then `apiKey`.

## Data Flow

The response typically moves from an external API contract into Jackson, then into test-service logic. The DTO is the boundary representation; it does not perform the transport operation itself.

```mermaid
sequenceDiagram
    participant Api as External API
    participant Jackson as Jackson mapper
    participant Dto as Tool Credentials Response
    participant Test as Test service flow
    Api-->>Jackson: Credentials JSON
    Jackson->>Dto: Deserialize fields
    Dto-->>Test: Credential DTO
    Test->>Dto: Read username, password, or apiKey
    Test-->>Api: Request or assertion flow
```

The final request or assertion behavior is determined by the consumer. This class only supplies the data model used between deserialization and that consumer.

## Compatibility And Evolution

The DTO is designed for additive API evolution:

- New server-side properties do not break deserialization because unknown properties are ignored.
- Existing property names remain Java/Jackson defaults and therefore form the compatibility surface.
- `apiKey` is a nested object, so additional API-key attributes can be added to its own response type without changing the top-level credential shape.
- No explicit `@JsonProperty` aliases are defined, so renamed or differently cased server properties are not automatically mapped by this class.

Changes to field names, nesting, or nullability should be evaluated against the OpenAPI contract and the external-tool test fixtures before release.

## Security Considerations

`password` and `apiKey.key` are sensitive values. The class uses Lombok-generated `toString` behavior through `@Data`, so callers should avoid logging the DTO or including it in assertion failure messages without redaction. In particular:

- Do not log the complete object at normal or debug level.
- Do not serialize it into diagnostic output unless secrets are masked.
- Do not place real credentials in test fixtures, source files, examples, or snapshots.
- Prefer short-lived test credentials and revoke them after use.
- Treat the nested API-key object as sensitive even when the key type or key name is not secret.

The DTO itself provides no masking, encryption, or secret-storage integration.

## Testing Guidance

Tests using this module should cover the credential combinations supported by the external contract:

1. Username and password populated, with no API key.
2. API key populated, with username and password absent when the tool uses key-only authentication.
3. Both credential forms populated when a tool requires or returns both.
4. An absent or `null` `apiKey` value.
5. Deserialization with an additional unknown property.
6. Serialization of the expected `username`, `password`, and `apiKey` property names.

Assertions should validate structure and behavior without printing secret values. When a test must compare sensitive data, compare the expected and actual values directly and keep failure diagnostics redacted.

## Scope And Non-Responsibilities

Tool Credentials Response does not define:

- Tool URL or port information, which is represented by the separate tool URL response model.
- API-key generation, rotation, or validation.
- Credential lookup or secret-vault access.
- HTTP clients, controllers, authentication filters, or endpoint routing.
- Persistence mappings or database schemas.

Keeping those concerns outside the DTO preserves its role as a stable external-contract representation.

## Summary

Tool Credentials Response is a small, contract-derived DTO that carries optional username/password and API-key credentials for external-tool test flows. Lombok supplies construction and data-object support, Jackson supplies JSON mapping, and unknown-property tolerance improves forward compatibility. Consumers remain responsible for validation, secret handling, authentication behavior, and safe logging.
