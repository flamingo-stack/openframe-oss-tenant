# Tool Api Key Response

The Tool Api Key Response module defines the Java data-transfer object used to represent an API key configuration for an external tool. It is a small contract model in the OpenFrame test-service data layer, rather than a service, controller, persistence component, or key-management implementation.

The model is provided by the `com.openframe.oss:openframe-test-service-core` library and is consumed by this repository at version `7.0.11`. Its source is maintained in the OpenFrame OSS Library:

[ToolApiKeyResponse.java source](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/data/dto/external/tool/ToolApiKeyResponse.java)

## Purpose And Scope

Tool Api Key Response is a transport model for the external-tool API contract. It packages three pieces of descriptive information about a tool API key:

- `key`: the key value or key material returned by the external-tool contract.
- `type`: the type or classification of the key.
- `keyName`: the name assigned to the key.

The class does not generate, validate, rotate, persist, encrypt, or revoke credentials. Those responsibilities, if required, belong to the API and service layers that create or consume this response.

## Module Context

The class resides in the `external.tool` DTO package of `openframe-test-service-core`. The package groups response objects for external-tool interactions. The sibling response models named in the module tree are separate contracts and are not merged into this model.

```mermaid
flowchart TD
    Contract["OpenFrame External API contract"] -->|"GET /api-docs, version 1.1.0"| Dto["Tool Api Key Response"]
    Dto -->|"key, type, keyName"| Consumer["External-tool test or integration consumer"]
    Library["openframe-test-service-core, version 7.0.11"] --> Dto
```

The source documentation identifies the OpenFrame External API OpenAPI contract as the contract origin and records version `1.1.0`. The DTO therefore acts as a Java representation of contract data; it is not itself an endpoint implementation.

## Class Structure

`ToolApiKeyResponse` is a mutable Java bean with Lombok-generated convenience methods and Jackson-compatible construction behavior.

```mermaid
classDiagram
    class ToolApiKeyResponse {
        -String key
        -String type
        -String keyName
        +ToolApiKeyResponse()
        +ToolApiKeyResponse(String key, String type, String keyName)
        +builder()
        +getKey() String
        +setKey(String key) void
        +getType() String
        +setType(String type) void
        +getKeyName() String
        +setKeyName(String keyName) void
    }
```

### Package And Artifact

| Property | Value |
| --- | --- |
| Class | `com.openframe.test.data.dto.external.tool.ToolApiKeyResponse` |
| Source artifact | `com.openframe.oss:openframe-test-service-core` |
| Consumed version | `7.0.11` |
| Contract origin | OpenFrame External API OpenAPI contract |
| Contract documentation version | `1.1.0` |
| Model category | External-tool response DTO |

## Data Model

| Field | Java type | Meaning | Nullability and validation |
| --- | --- | --- | --- |
| `key` | `String` | API key value or key material | No nullability annotation or validation constraint is declared by the class |
| `type` | `String` | Key type or classification | No nullability annotation or validation constraint is declared by the class |
| `keyName` | `String` | Human-readable or contract-defined key name | No nullability annotation or validation constraint is declared by the class |

The class contains no custom constructor logic, default values, normalization, or field transformation. Any required-field checks, format checks, and secret-handling policy must be enforced by the surrounding contract or service layer.

## Construction And Access

Lombok annotations generate the following behavior:

- `@Data` generates accessors, mutators, equality and hash-code methods, and a string representation for the declared fields.
- `@Builder` provides a builder for named field assignment.
- `@NoArgsConstructor` provides a no-argument constructor.
- `@AllArgsConstructor` provides a constructor accepting `key`, `type`, and `keyName`.

The generated no-argument constructor supports frameworks that instantiate a DTO before populating properties. The generated all-argument constructor and builder support direct creation in Java code.

A representative builder usage is:

```java
ToolApiKeyResponse response = ToolApiKeyResponse.builder()
    .key("example-key")
    .type("api")
    .keyName("primary")
    .build();
```

The example illustrates object construction only. It does not specify a production key value or imply that secrets should be hard-coded.

## Serialization Behavior

`@JsonIgnoreProperties(ignoreUnknown = true)` configures Jackson deserialization to ignore JSON properties that are not represented by this class. This gives consumers forward compatibility when the external contract adds fields that older clients do not know about.

The declared Java property names are `key`, `type`, and `keyName`. No Jackson property aliases, custom serializers, custom deserializers, naming strategy annotations, or inclusion rules are declared in the class.

```mermaid
sequenceDiagram
    participant Api as External API contract
    participant Jackson as Jackson mapper
    participant Dto as Tool Api Key Response
    participant Test as Test or integration consumer
    Api->>Jackson: JSON response with tool key data
    Jackson->>Dto: Populate key, type, and keyName
    Jackson-->>Dto: Ignore unknown response properties
    Dto->>Test: Expose typed response object
```

The diagram describes the DTO boundary shown by the source annotations. It does not claim that this class owns the HTTP request or response pipeline.

## Runtime Data Flow

The expected data flow is a contract-to-model conversion followed by consumption in an external-tool test or integration path.

```mermaid
flowchart LR
    Source["External-tool API response"] --> Decode["Jackson deserialization"]
    Decode --> Model["Tool Api Key Response"]
    Model --> Inspect["Read key metadata"]
    Model --> Forward["Pass response to caller"]
    Extra["Unknown JSON properties"] -->|"Ignored by annotation"| Decode
```

The class has no outbound calls, repository access, event publishing, or persistence behavior. Its observable role is limited to carrying the three declared properties across a Java boundary.

## Compatibility And Evolution

The model is permissive in two important ways:

1. All fields are represented as `String`, so the DTO does not impose a structured enumeration for key types.
2. Unknown JSON properties are ignored during Jackson deserialization, allowing additive contract changes to pass through older versions without failing solely because of extra fields.

When changing this model, consider the following compatibility effects:

- Renaming a field changes the default JSON property name and can break consumers.
- Removing a field can prevent consumers from receiving data they expect.
- Changing a field type can break deserialization or generated accessors.
- Adding a field is generally compatible with this class's unknown-property policy, but consumers still need to be updated if they require the new value.
- Introducing validation or secret redaction changes behavior beyond the current source contract and should be coordinated with the external API contract.

## Security Considerations

The `key` field may contain credential material. Although the source class does not define security policy, callers should treat the value as sensitive:

- Do not place real key values in source code, examples, snapshots, or logs.
- Avoid relying on Lombok's generated `toString()` for objects that contain secrets; the current `@Data` annotation generates a string representation including declared fields unless the surrounding build or Lombok configuration changes that behavior.
- Apply transport, storage, and access controls in the API and service layers.
- Prefer redacted diagnostics when logging a response.

These concerns are operational guidance for consumers; they are not implemented by the DTO itself.

## Testing Guidance

Tests for this module should focus on contract behavior rather than business logic:

- Verify construction through the no-argument constructor, all-argument constructor, and builder where those paths are used.
- Verify that JSON properties named `key`, `type`, and `keyName` populate the corresponding fields.
- Verify that an additional unknown JSON property does not cause deserialization to fail.
- Verify equality and accessors only when those generated behaviors are part of the consuming code's expectations.
- Ensure test fixtures use fake or redacted key values.

No test classes or direct call sites were included among the provided core components, so consumer-specific assertions cannot be inferred from this module alone.

## Boundaries And Responsibilities

| Concern | Owned by Tool Api Key Response | Expected owner outside this DTO |
| --- | --- | --- |
| Carry key data | Yes | — |
| Map JSON properties to Java fields | Yes, through Jackson conventions | — |
| Ignore unknown JSON properties | Yes, through `@JsonIgnoreProperties` | — |
| Generate or rotate an API key | No | External-tool or credential service |
| Validate key format or permissions | No | API validation or service layer |
| Call an HTTP endpoint | No | API client or controller |
| Persist credentials | No | Secure persistence layer |
| Protect secrets in logs | No explicit implementation | Calling and observability layers |

## Summary

Tool Api Key Response is a compact external-tool response DTO from `openframe-test-service-core`. It models `key`, `type`, and `keyName`, supports builder and bean-style construction through Lombok, and tolerates additional JSON properties through Jackson. Its design keeps contract representation separate from HTTP orchestration, credential lifecycle management, validation, persistence, and security policy.
