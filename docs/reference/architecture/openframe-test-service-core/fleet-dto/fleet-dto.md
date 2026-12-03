# Fleet Dto

## Overview

The Fleet Dto module defines the test-service data-transfer objects used to represent Fleet device-management data. It is part of the OpenFrame OSS Library's `openframe-test-service-core` artifact and is consumed by this repository's `openframe-test` service.

The module contains three Jackson-compatible Java models:

- `FleetSoftware`, which groups software by name and associates it with vulnerabilities.
- `FleetVulnerability`, which describes a software vulnerability and its external details link.
- `FleetUser`, which represents a Fleet user by username and user type.

These classes are transport models rather than domain services. They provide a stable shape for serializing and deserializing Fleet-related test data while allowing the upstream payload to evolve without failing on unknown properties.

## Module Location and Ownership

The source files live in the upstream OpenFrame OSS Library rather than in this repository. The dependency is consumed at version `7.0.11` through the `openframe-test-service-core` artifact. The source links below point to the exact upstream revision represented by the supplied components.

| Model | Responsibility | Source |
| --- | --- | --- |
| `FleetSoftware` | Represents software and its vulnerability collection. | [FleetSoftware.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/data/dto/device/fleet/FleetSoftware.java) |
| `FleetVulnerability` | Represents a vulnerability identifier, metadata, and affected software name. | [FleetVulnerability.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/data/dto/device/fleet/FleetVulnerability.java) |
| `FleetUser` | Represents a Fleet user identity and type. | [FleetUser.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/data/dto/device/fleet/FleetUser.java) |

## Architecture Overview

Fleet Dto sits at the boundary between Fleet-shaped data and OpenFrame test-service code. Jackson maps JSON payloads into the DTOs, while Lombok supplies constructors, builders, accessors, mutators, equality, and string representations.

```mermaid
flowchart LR
    FleetPayload["Fleet JSON Payload"] --> Jackson["Jackson Mapping"]
    Jackson --> FleetSoftware["FleetSoftware"]
    Jackson --> FleetVulnerability["FleetVulnerability"]
    Jackson --> FleetUser["FleetUser"]
    FleetSoftware --> Vulnerabilities["List of FleetVulnerability"]
    FleetSoftware --> TestService["OpenFrame Test Service"]
    FleetVulnerability --> TestService
    FleetUser --> TestService
```

The models are intentionally lightweight. There are no repositories, network clients, validation services, persistence mappings, or business methods in this module. Any orchestration, assertions, or API interaction belongs to the consumers in the surrounding test-service modules.

## Data Model

### Fleet Software

`FleetSoftware` is the aggregate model for software inventory data. It contains:

| Field | Java type | JSON property | Description |
| --- | --- | --- | --- |
| `name` | `String` | `name` | Name of the software package or product. |
| `vulnerabilities` | `List<FleetVulnerability>` | `vulnerabilities` | Vulnerabilities associated with the software. |

The vulnerability list establishes the primary relationship in the module: one software record can contain zero or more vulnerability records.

### Fleet Vulnerability

`FleetVulnerability` describes one vulnerability associated with software. It contains:

| Field | Java type | JSON property | Description |
| --- | --- | --- | --- |
| `cve` | `String` | `cve` | Common Vulnerabilities and Exposures identifier. |
| `detailsLink` | `String` | `details_link` | Link to additional vulnerability details. |
| `createdAt` | `String` | `created_at` | Creation timestamp as supplied by the Fleet payload. |
| `softwareName` | `String` | `softwareName` | Name of the related software. |

The `detailsLink` and `createdAt` fields use `@JsonProperty` because the Java naming convention differs from the snake_case wire format. The other fields use their default property names.

### Fleet User

`FleetUser` represents a user associated with Fleet data. It contains:

| Field | Java type | JSON property | Description |
| --- | --- | --- | --- |
| `username` | `String` | `username` | Fleet username or user identifier. |
| `type` | `String` | `type` | Fleet-provided classification of the user. |

The `type` value remains a string so the DTO can carry Fleet classifications without coupling the test service to a locally defined enum.

## Serialization Contract

All three classes use `@JsonIgnoreProperties(ignoreUnknown = true)`. During deserialization, additional fields in a Fleet response are ignored rather than causing a mapping failure. This is useful for integration tests that run against payloads with version-dependent or deployment-specific fields.

`FleetVulnerability` explicitly maps the following wire properties:

```json
{
  "cve": "CVE-2024-0000",
  "details_link": "fleet-details-link",
  "created_at": "2024-01-01T00:00:00Z",
  "softwareName": "Example Software"
}
```

The URL above is illustrative payload data, not a documented endpoint. The DTO does not fetch the link or validate its format.

The corresponding relationship between the models can be summarized as follows:

```mermaid
classDiagram
    class FleetSoftware {
        String name
        List~FleetVulnerability~ vulnerabilities
    }
    class FleetVulnerability {
        String cve
        String detailsLink
        String createdAt
        String softwareName
    }
    class FleetUser {
        String username
        String type
    }
    FleetSoftware "1" --> "0..*" FleetVulnerability : contains
```

## Construction and Lombok Behavior

Each model is annotated with the following Lombok annotations:

- `@Data` generates getters, setters, `equals`, `hashCode`, and `toString`.
- `@Builder` supports fluent construction in tests and fixtures.
- `@NoArgsConstructor` supports Jackson and framework instantiation.
- `@AllArgsConstructor` supports direct construction when all fields are available.

Because the fields are mutable and the classes expose setters, consumers can use the models both as deserialization targets and as test fixture objects. No constructor or builder-level validation is defined in the supplied implementation.

## Data Flow

A typical test-data flow is:

```mermaid
flowchart TD
    Source["Fleet Response or Fixture"] --> Deserialize["Jackson Deserialization"]
    Deserialize --> Software["FleetSoftware"]
    Deserialize --> Vulnerability["FleetVulnerability"]
    Deserialize --> User["FleetUser"]
    Software --> Assertions["Test Assertions or Request Preparation"]
    Vulnerability --> Assertions
    User --> Assertions
```

The DTO layer does not determine how the source response is obtained or how assertions are performed. It only supplies the typed representation passed between those operations.

## Operational Considerations

### Forward Compatibility

Unknown JSON properties are ignored for every model. New Fleet response fields therefore do not automatically break deserialization. This behavior should be preserved when extending the DTOs unless strict contract checking is specifically required.

### Date and Link Representation

`createdAt` and `detailsLink` are represented as strings. Consumers should treat them as opaque values unless a separate layer defines timestamp parsing or URL validation. Changing either field to a specialized type would alter the serialization contract and may affect existing fixtures.

### Nullability and Collections

The supplied classes do not define nullability annotations or default collection values. A missing `vulnerabilities` property may therefore produce a null list, depending on the mapper configuration and payload. Consumers should handle absent or empty collections explicitly.

### Compatibility Changes

When adding fields, retain the existing JSON names and use `@JsonProperty` for wire names that do not follow Java conventions. When renaming fields, consider both serialized output and deserialization of existing fixtures. Because these classes are provided by the upstream library, changes should be coordinated with the library artifact version consumed by the test service.

## Responsibilities by Component

| Component | Responsibility | Does not provide |
| --- | --- | --- |
| `FleetSoftware` | Groups a software name with its vulnerability records. | Vulnerability discovery, sorting, or API calls. |
| `FleetVulnerability` | Carries CVE, details-link, creation-time, and software-name values. | Timestamp parsing, link retrieval, or severity calculation. |
| `FleetUser` | Carries a Fleet username and type. | Authentication, authorization, or user lookup. |

## Testing Guidance

Tests using Fleet Dto should cover the contract at the mapping boundary:

1. Deserialize a software payload containing an empty or populated vulnerability list.
2. Verify `details_link` maps to `detailsLink`.
3. Verify `created_at` maps to `createdAt`.
4. Verify unknown properties do not fail deserialization.
5. Construct each model through its builder when creating deterministic fixtures.
6. Exercise absent values where the surrounding test flow permits them, particularly a missing vulnerability list.

These checks validate the DTO contract without implying behavior that is not present in the model classes.

## Summary

Fleet Dto is a small, compatibility-oriented model layer for Fleet data in the OpenFrame test service. `FleetSoftware` provides the software-to-vulnerability grouping, `FleetVulnerability` captures vulnerability metadata with explicit snake_case mappings, and `FleetUser` carries user identity data. Jackson annotations make the models tolerant of additional upstream fields, while Lombok keeps construction and value-object operations concise. The implementation is supplied by `openframe-test-service-core` in the OpenFrame OSS Library and is consumed by this repository's OpenFrame test-service runtime.
