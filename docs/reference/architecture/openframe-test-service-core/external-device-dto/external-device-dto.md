# External Device Dto

## Overview

The External Device Dto module defines the Java transport objects used by the OpenFrame test-service integration layer when it reads device and tag data from the External API. It contains two Jackson-compatible data transfer objects:

- `DeviceTagResponse`, which represents a tag definition assigned to a device.
- `TagFilterItem`, which represents an available tag filter value and its matching-device count.

Both classes are generated from the OpenFrame External API OpenAPI contract exposed through `GET /api-docs`, contract version `1.1.0`. The source classes are supplied by the `com.openframe.oss:openframe-test-service-core` artifact from the OpenFrame OSS Library and are consumed by this repository's OpenFrame test service.

## Position in the System

The module is a contract boundary rather than a business-service layer. It does not perform HTTP requests, persistence, filtering, or aggregation. Test clients and test cases deserialize External API payloads into these objects, then use their accessors in assertions and test flows.

```mermaid
flowchart LR
    Contract["External API OpenAPI contract"] -->|"defines JSON shape"| Dtos["External Device Dto"]
    Dtos -->|"deserializes payloads"| TestService["OpenFrame test service"]
    TestService -->|"supports assertions"| ExternalTests["External device tests"]
    Dtos -->|"provided by"| Library["OpenFrame OSS Library"]
```

### Artifact and Source Ownership

| Item | Value |
| --- | --- |
| Source artifact | `com.openframe.oss:openframe-test-service-core` |
| Source library | OpenFrame OSS Library |
| Java package | `com.openframe.test.data.dto.external.device` |
| Contract source | OpenFrame External API OpenAPI contract |
| Contract discovery endpoint | `GET /api-docs` |
| Contract version documented by the classes | `1.1.0` |
| Serialization framework | Jackson |
| Model generation style | Lombok data classes with builders |

Source files are maintained in the OpenFrame OSS Library:

- [`DeviceTagResponse.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/data/dto/external/device/DeviceTagResponse.java)
- [`TagFilterItem.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/data/dto/external/device/TagFilterItem.java)

## Components

### DeviceTagResponse

`DeviceTagResponse` models a device tag with identity, presentation, value, and audit information.

| Field | Java type | Meaning |
| --- | --- | --- |
| `tagId` | `String` | Identifier of the tag. |
| `key` | `String` | Tag key or tag name. |
| `description` | `String` | Human-readable description of the tag. |
| `color` | `String` | Presentation color associated with the tag. |
| `values` | `List<String>` | Values associated with the tag. |
| `createdAt` | `Instant` | Timestamp at which the tag was created. |
| `createdBy` | `String` | Creator identity recorded by the API. |

The class is annotated with Lombok `@Data`, `@Builder`, `@NoArgsConstructor`, and `@AllArgsConstructor`. These annotations provide the standard accessor, equality, string, constructor, and builder APIs expected by test code and Jackson. `@JsonIgnoreProperties(ignoreUnknown = true)` makes deserialization forward-compatible with additional response properties not yet represented by the test DTO.

### TagFilterItem

`TagFilterItem` models one tag filter option and the number of records associated with it.

| Field | Java type | Meaning |
| --- | --- | --- |
| `key` | `String` | Tag key used by the filter. |
| `value` | `String` | Tag value represented by the filter item. |
| `count` | `Integer` | Number of matching records reported by the API. |

Like `DeviceTagResponse`, the class uses Lombok-generated accessors, constructors, equality methods, a string representation, and a builder. It also ignores unknown JSON properties during deserialization.

## Data Flow

The module participates in two related read paths: a detailed tag response path and an aggregated filter-option path.

```mermaid
flowchart TD
    Api["External API response"] --> Jackson["Jackson deserialization"]
    Jackson --> TagResponse["DeviceTagResponse"]
    Jackson --> FilterItem["TagFilterItem"]
    TagResponse --> TagAssertions["Tag identity and metadata assertions"]
    FilterItem --> FilterAssertions["Filter value and count assertions"]
    TagResponse --> Values["Tag values"]
    TagResponse --> Audit["Creation metadata"]
```

The DTOs are passive representations. Any request construction, response retrieval, pagination, filtering behavior, or assertion policy belongs to the surrounding test-service and external API test components, not to these classes.

## Serialization and Compatibility

### Jackson Behavior

Jackson can instantiate either DTO through the generated no-argument constructor and populate fields through the generated setters. The generated all-argument constructor and builder are also available for fixture construction in Java test code.

`DeviceTagResponse.createdAt` uses `java.time.Instant`, so the surrounding Jackson configuration must provide the project's normal Java time handling. The DTO itself does not define custom serializers, date formats, validation annotations, or field aliases.

### Unknown Properties

Both DTOs use `@JsonIgnoreProperties(ignoreUnknown = true)`. As a result, a response containing fields added by a newer External API contract can still be read by these classes, provided the existing fields retain compatible names and types. This behavior prevents unrelated response additions from breaking existing test deserialization.

### Nullability and Defaults

The classes do not declare validation constraints or explicit defaults. Unless the payload or fixture supplies a value, reference fields may be `null`; `values` may also be `null` because no collection initializer is declared. `count` is an `Integer`, allowing the absent state to remain distinguishable from a count of zero.

## Usage Responsibilities

The module has a narrow responsibility boundary:

1. Represent the External API's device-tag response shapes.
2. Provide Java-friendly construction and access for tests.
3. Tolerate additive response fields during deserialization.
4. Preserve timestamp and count types used by the API contract.

It does not:

- Call the External API.
- Validate whether a tag exists on a device.
- Calculate filter counts.
- Normalize tag keys or values.
- Persist device tags.
- Enforce authorization or tenant scope.

## Maintenance Guidance

When the External API contract changes, compare the generated response schema with both DTOs before updating them. Pay particular attention to:

- Renamed JSON properties, because no `@JsonProperty` aliases are defined.
- Changes to the timestamp representation used by `createdAt`.
- Changes from nullable to required fields or from scalar to collection values.
- Count semantics for `TagFilterItem.count`.
- Additive fields, which are already tolerated by `@JsonIgnoreProperties`.

Keep these classes aligned with the OpenAPI-generated contract style. If custom mapping or normalization is required, place it in the surrounding test-service client or assertion layer rather than adding behavior to the DTOs.

## Summary

External Device Dto provides the typed contract objects required by OpenFrame test integrations for device-tag data. `DeviceTagResponse` carries tag metadata and audit information, while `TagFilterItem` carries a filter key, value, and associated count. Both are intentionally lightweight, builder-friendly, Jackson-compatible, and resilient to additive API fields.
