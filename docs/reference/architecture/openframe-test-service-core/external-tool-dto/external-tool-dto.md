# External Tool Dto

## Overview

The External Tool Dto module defines the Java response models used by OpenFrame's external API test layer when exchanging tool configuration data. The module is part of the `com.openframe.oss:openframe-test-service-core` artifact supplied by OpenFrame OSS Library and is consumed by this repository through the `openframe/services/openframe-test` service.

The models represent three related concerns:

- **Tool URL configuration** through `ToolUrlResponse`.
- **API-key configuration** through `ToolApiKeyResponse`.
- **Combined credentials** through `ToolCredentialsResponse`, which can contain username/password credentials and an embedded API-key configuration.

The classes are generated from the OpenFrame External API OpenAPI contract exposed by `GET /api-docs`, version 1.1.0. They are transport objects rather than business services: they carry deserialized response data into tests and other consumers without performing validation, persistence, networking, or credential management.

## Module Placement

The External Tool Dto module sits in the external API test-support area of OpenFrame OSS Library:

```mermaid
flowchart LR
    TestService["OpenFrame Test Service"] --> TestCore["openframe-test-service-core"]
    TestCore --> ExternalDtos["External Tool Dto"]
    ExternalDtos --> ToolUrl["ToolUrlResponse"]
    ExternalDtos --> ToolCredentials["ToolCredentialsResponse"]
    ToolCredentials --> ToolApiKey["ToolApiKeyResponse"]
    ExternalApi["OpenFrame External API"] --> TestService
```

This module does not publish an independent runtime service or endpoint. Its role is to provide a stable Java representation of tool-related external API payloads for the test service.

## Architecture Overview

The module uses a small composition-based DTO model:

```mermaid
classDiagram
    class ToolUrlResponse {
        +String url
        +String port
        +String type
    }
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
    ToolCredentialsResponse *-- ToolApiKeyResponse : contains optional API-key data
```

All three classes share the same serialization conventions:

- Lombok `@Data` provides accessors, equality, hash-code, and string representation.
- Lombok `@Builder` supports fluent fixture construction.
- Lombok `@NoArgsConstructor` supports Jackson-style deserialization and framework construction.
- Lombok `@AllArgsConstructor` supports direct construction in tests.
- Jackson `@JsonIgnoreProperties(ignoreUnknown = true)` allows responses to evolve with additional fields without breaking these DTOs.

## Components

### Tool Api Key Response

Detailed component documentation: [Tool Api Key Response](tool_api_key_response.md)

`ToolApiKeyResponse` models API-key configuration associated with an external tool.

| Field | Type | Meaning |
| --- | --- | --- |
| `key` | `String` | API-key value returned by the external API. |
| `type` | `String` | API-key type or scheme. |
| `keyName` | `String` | Name under which the key is expected or identified. |

The class is intentionally a plain response model. It does not obscure, rotate, validate, or otherwise process the key value.

Source: [ToolApiKeyResponse.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/data/dto/external/tool/ToolApiKeyResponse.java)

### Tool Credentials Response

Detailed component documentation: [Tool Credentials Response](tool_credentials_response.md)

`ToolCredentialsResponse` models the credential container for an external tool.

| Field | Type | Meaning |
| --- | --- | --- |
| `username` | `String` | Username-based authentication value, when supplied. |
| `password` | `String` | Password-based authentication value, when supplied. |
| `apiKey` | `ToolApiKeyResponse` | Nested API-key configuration, when the tool uses an API key. |

The model supports multiple credential shapes in one response. Username/password and API-key data are represented as separate fields, allowing callers to select the authentication information appropriate to a tool integration.

Source: [ToolCredentialsResponse.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/data/dto/external/tool/ToolCredentialsResponse.java)

### Tool Url Response

Detailed component documentation: [Tool Url Response](tool_url_response.md)

`ToolUrlResponse` models the network location and URL classification of an external tool.

| Field | Type | Meaning |
| --- | --- | --- |
| `url` | `String` | Tool URL or host address. |
| `port` | `String` | Port associated with the tool endpoint. |
| `type` | `String` | URL or endpoint type. |

The port is represented as a string, matching the generated API contract and preserving the wire representation for test assertions and serialization.

Source: [ToolUrlResponse.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/data/dto/external/tool/ToolUrlResponse.java)

## Serialization And Compatibility

Jackson can instantiate these DTOs through their no-argument constructors and populate their fields through Lombok-generated setters. Unknown response properties are ignored because each class uses `@JsonIgnoreProperties(ignoreUnknown = true)`. This is useful when the external API adds fields that are not yet represented in the test-service model.

The DTOs contain no explicit field annotations, so their JSON property names follow the default Jackson naming strategy and correspond to the Java field names:

```json
{
  "username": "example-user",
  "password": "example-password",
  "apiKey": {
    "key": "example-key",
    "type": "header",
    "keyName": "X-API-Key"
  }
}
```

The example illustrates the object shape only. Real credentials and keys must not be committed to source control or documentation.

## Typical Data Flow

```mermaid
sequenceDiagram
    participant API as "External API"
    participant Test as "OpenFrame Test Service"
    participant Jackson
    participant DTO as "External Tool Dto"

    API-->>Test: Tool configuration response
    Test->>Jackson: Deserialize response body
    Jackson->>DTO: Construct response model
    DTO-->>Test: Tool URL or credentials data
    Test->>Test: Assert or use mapped fields
```

The module participates at the boundary between an external API response and test logic. It does not call the API itself; request execution, authentication, and assertions belong to surrounding test-service components.

## Construction Patterns

The Lombok annotations support both builder-based fixture creation and framework-oriented mutation. A representative builder pattern is:

```java
ToolApiKeyResponse apiKey = ToolApiKeyResponse.builder()
    .key("example-key")
    .type("header")
    .keyName("X-API-Key")
    .build();

ToolCredentialsResponse credentials = ToolCredentialsResponse.builder()
    .username("example-user")
    .password("example-password")
    .apiKey(apiKey)
    .build();
```

These objects should be treated as data carriers. Callers should avoid logging complete credential instances because Lombok-generated `toString()` output includes field values.

## Boundaries And Responsibilities

| Concern | External Tool Dto responsibility | Owning area outside this module |
| --- | --- | --- |
| Response shape | Define fields and nested relationships | OpenFrame External API OpenAPI contract |
| JSON mapping | Provide Jackson-compatible constructors and properties | Test-service HTTP and serialization infrastructure |
| Fixture creation | Provide builders and constructors | External API test cases |
| Credential security | No masking, encryption, rotation, or storage | Calling service and secret-management configuration |
| Validation | No field-level validation rules | API contract validation or test assertions |
| Network communication | None | External API clients and test-service infrastructure |

## Extension Guidance

When the external API contract changes, update these DTOs from the corresponding contract version and review all tests that inspect the affected fields. Preserve the tolerant deserialization behavior unless strict schema detection is an explicit requirement. New nested credential types should follow the existing composition pattern rather than adding authentication behavior to the DTOs.

Because the source classes are maintained in OpenFrame OSS Library, changes should be made in that upstream library and then consumed through the repository's pinned library version. The current ecosystem metadata identifies OpenFrame OSS Library dependencies at version `7.0.11`; the source links above identify the exact revision from which these DTO definitions were documented.

## Summary

External Tool Dto provides three small, contract-oriented response models for external tool configuration. `ToolUrlResponse` describes endpoint information, `ToolApiKeyResponse` describes API-key metadata, and `ToolCredentialsResponse` groups username/password fields with optional API-key data. Together, they give OpenFrame's test service a tolerant, builder-friendly representation of tool configuration returned by the external API.