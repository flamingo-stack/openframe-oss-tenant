# External Tool Dto

## Overview

The External Tool Dto module defines the Java response models used by the OpenFrame test-service integration for external-tool data. The models represent the connection information returned by the OpenFrame External API and are generated from the API's OpenAPI contract exposed through `GET /api-docs`, version `1.1.0`.

The module is part of the `openframe-test-service-core` artifact in the OpenFrame OSS Library. It contains three related response types:

- `ToolUrlResponse` describes the external tool address and connection type.
- `ToolApiKeyResponse` describes an API key configuration.
- `ToolCredentialsResponse` groups username/password credentials with an optional API key configuration.

The source implementations are maintained in the OpenFrame OSS Library:

- [ToolUrlResponse source](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/data/dto/external/tool/ToolUrlResponse.java)
- [ToolApiKeyResponse source](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/data/dto/external/tool/ToolApiKeyResponse.java)
- [ToolCredentialsResponse source](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/data/dto/external/tool/ToolCredentialsResponse.java)

## Module Position

The External Tool Dto module belongs to the external DTO area of the OpenFrame test-service core. It is a contract-facing model layer rather than a service, repository, controller, or transport implementation. The containing artifact supplies the models to external API tests and other test-support code that needs to deserialize tool-related responses.

```mermaid
flowchart LR
    Contract["OpenAPI Contract 1.1.0"] -->|"GET /api-docs"| Models["External Tool Dto Models"]
    Models --> Url["ToolUrlResponse"]
    Models --> Credentials["ToolCredentialsResponse"]
    Credentials --> ApiKey["ToolApiKeyResponse"]
    Models --> Tests["OpenFrame Test-Service Consumers"]
```

## Design Characteristics

### Contract-Oriented Models

Each class is a response DTO whose fields mirror the external API contract. The classes do not contain business logic, validation logic, persistence behavior, or network operations.

### Jackson Compatibility

All three DTOs use `@JsonIgnoreProperties(ignoreUnknown = true)`. Deserialization therefore tolerates additional response properties that may be introduced by the API contract without being represented in the current model.

### Lombok-Generated API

Each DTO uses the following Lombok annotations:

- `@Data` provides accessors, mutators, equality, hash-code, and string representation methods.
- `@Builder` provides a builder-based construction API.
- `@NoArgsConstructor` provides a no-argument constructor for serialization frameworks and general-purpose instantiation.
- `@AllArgsConstructor` provides a constructor accepting every declared field.

## Component Relationships

The three DTOs form a small composition hierarchy. URL data and credential data are separate concerns. Credential data can contain an API key object, allowing a response to represent username/password authentication, API-key authentication, or both, depending on the contract payload.

```mermaid
classDiagram
    class ToolUrlResponse {
        String url
        String port
        String type
    }
    class ToolCredentialsResponse {
        String username
        String password
        ToolApiKeyResponse apiKey
    }
    class ToolApiKeyResponse {
        String key
        String type
        String keyName
    }
    ToolCredentialsResponse *-- ToolApiKeyResponse : contains
```

## Tool Url Response

`ToolUrlResponse` represents the address information needed to identify or reach an external tool.

**Package:** `com.openframe.test.data.dto.external.tool`

**Fields:**

| Field | Type | Description |
|---|---|---|
| `url` | `String` | The external tool URL or host address supplied by the API response. |
| `port` | `String` | The port associated with the tool address. It is modeled as text rather than a numeric type. |
| `type` | `String` | The connection or URL type associated with the tool address. |

The class is defined in the [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/data/dto/external/tool/ToolUrlResponse.java).

## Tool Api Key Response

`ToolApiKeyResponse` represents an API key configuration nested within tool credentials or returned as a tool authentication detail.

**Package:** `com.openframe.test.data.dto.external.tool`

**Fields:**

| Field | Type | Description |
|---|---|---|
| `key` | `String` | The API key value. This field should be handled as sensitive data. |
| `type` | `String` | The API key type or authentication scheme label. |
| `keyName` | `String` | The name or identifier associated with the API key. |

The class is defined in the [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/data/dto/external/tool/ToolApiKeyResponse.java).

## Tool Credentials Response

`ToolCredentialsResponse` groups the supported credential forms for an external tool.

**Package:** `com.openframe.test.data.dto.external.tool`

**Fields:**

| Field | Type | Description |
|---|---|---|
| `username` | `String` | The username portion of username/password authentication. |
| `password` | `String` | The password portion of username/password authentication. This field should be handled as sensitive data. |
| `apiKey` | `ToolApiKeyResponse` | An API key configuration, including the key value, type, and key name. |

The class is defined in the [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/data/dto/external/tool/ToolCredentialsResponse.java).

## Response Composition Flow

A consumer can deserialize address and authentication details independently, then use the nested API key when the response includes one. The DTO layer only carries the data; selecting an authentication method and connecting to the tool belong to consuming services or tests.

```mermaid
flowchart TD
    Response["External Tool Response"] --> Address["ToolUrlResponse"]
    Response --> Auth["ToolCredentialsResponse"]
    Address --> Endpoint["URL, Port, and Type"]
    Auth --> Basic["Username and Password"]
    Auth --> Key["ToolApiKeyResponse"]
    Key --> KeyDetails["Key, Type, and Key Name"]
```

## Serialization And Deserialization

The DTOs are designed for Jackson-based object mapping:

1. Jackson can instantiate each class through its no-argument constructor.
2. JSON properties matching the declared field names can be assigned through Lombok-generated setters.
3. Nested `apiKey` content can be mapped to `ToolApiKeyResponse`.
4. Unknown JSON properties are ignored because of `@JsonIgnoreProperties(ignoreUnknown = true)`.
5. Consumers can construct expected objects in tests with the generated builders or all-arguments constructors.

The available source does not define custom property names, custom serializers, validation annotations, default values, or normalization rules. Consequently, field names are expected to follow the Java property names shown in the tables above.

## Construction Example

The generated builder APIs can be used to create a complete model graph in Java:

```java
ToolApiKeyResponse apiKey = ToolApiKeyResponse.builder()
        .key("secret-value")
        .type("api-key")
        .keyName("external-tool-key")
        .build();

ToolCredentialsResponse credentials = ToolCredentialsResponse.builder()
        .username("tool-user")
        .password("secret-password")
        .apiKey(apiKey)
        .build();

ToolUrlResponse url = ToolUrlResponse.builder()
        .url("https://tool.example.test")
        .port("443")
        .type("https")
        .build();
```

The values in this example are illustrative only. Production tests and integrations should obtain credentials from approved fixtures or secure configuration, not from source-controlled literals.

## Operational And Security Considerations

- Treat `key` and `password` as secrets. Avoid logging DTO instances because Lombok's generated `toString()` includes declared fields by default.
- Keep credentials out of committed test data, snapshots, and diagnostic output.
- Do not assume that `type` has a fixed finite set of values. The model stores it as a string because the supplied contract model does not declare an enum.
- Do not assume that `port` is numeric. The contract model intentionally represents it as a `String`, so consumers should preserve that representation unless they have an explicit conversion requirement.
- Handle a missing or null `apiKey` as a valid possibility at the DTO boundary. The class does not declare a non-null constraint.
- Because unknown properties are ignored, contract additions may not be visible to consumers until the DTO model is regenerated or updated.

## Compatibility And Maintenance

The module is tied to the OpenFrame External API OpenAPI contract version `1.1.0` as documented in the source classes. When the contract changes, review the three DTOs for field additions, renames, type changes, and authentication-shape changes. In particular:

1. Update the DTO definitions from the contract source.
2. Re-run external-tool API tests that consume these response models.
3. Check serialization and deserialization of nested `apiKey` data.
4. Review test logging and assertion output for accidental secret exposure.
5. Confirm that consumers still distinguish endpoint data from credential data.

## Summary

External Tool Dto is a compact, Jackson-compatible model set for external-tool endpoint and authentication responses. `ToolUrlResponse` carries connection location data, `ToolCredentialsResponse` carries username/password and nested API-key data, and `ToolApiKeyResponse` describes the API-key details. Together they provide a tolerant DTO boundary for OpenFrame External API contract version `1.1.0` without embedding transport or business behavior.
