# External Device Dto

## Overview

The External Device Dto module contains the Java data-transfer objects used by OpenFrame's external API test service to represent device-tag data. The module is part of the `openframe-test-service-core` artifact from the OpenFrame OSS Library and is consumed by this repository's `openframe/services/openframe-test` service.

The module provides two Jackson-compatible response models:

- `DeviceTagResponse`, which represents a tag assigned to a device, including metadata and its values.
- `TagFilterItem`, which represents one tag-filter option together with the number of matching devices or records.

Both classes are generated from the OpenFrame External API OpenAPI contract exposed through `GET /api-docs`, version 1.1.0. They are transport models rather than persistence entities or business-service implementations.

## Source And Ownership

The source files live in the OpenFrame OSS Library rather than this repository:

- [`DeviceTagResponse.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/data/dto/external/device/DeviceTagResponse.java)
- [`TagFilterItem.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/data/dto/external/device/TagFilterItem.java)

The package for both models is `com.openframe.test.data.dto.external.device`. The dependency is supplied by the `com.openframe.oss:openframe-test-service-core` library at the pinned library version recorded for this repository.

## Architecture Overview

External API responses are deserialized into the DTOs below. The DTOs are deliberately passive: they hold contract data, while callers and test flows decide how to validate, display, or use that data.

```mermaid
flowchart LR
    Contract["External API OpenAPI Contract"] -->|"defines response shapes"| Models["External Device Dto Models"]
    Models --> DeviceTag["DeviceTagResponse"]
    Models --> FilterItem["TagFilterItem"]
    DeviceTag -->|"device tag metadata and values"| TestService["OpenFrame Test Service"]
    FilterItem -->|"filter option and count"| TestService
```

## Component Responsibilities

### DeviceTagResponse

`DeviceTagResponse` models a tag assigned to a device. Its fields cover the tag identity, user-facing metadata, values, and creation information:

| Field | Java type | Purpose |
| --- | --- | --- |
| `tagId` | `String` | Identifies the tag. |
| `key` | `String` | Stores the tag key or name. |
| `description` | `String` | Provides descriptive text for the tag. |
| `color` | `String` | Carries the tag's presentation color. |
| `values` | `List<String>` | Contains the tag values associated with the device. |
| `createdAt` | `Instant` | Records when the tag was created. |
| `createdBy` | `String` | Identifies the creator of the tag. |

The class uses Lombok annotations to provide standard data-object behavior, a builder, and both no-argument and all-argument constructors. Jackson's `@JsonIgnoreProperties(ignoreUnknown = true)` allows the client to tolerate additional response properties that are not represented by the current generated model.

### TagFilterItem

`TagFilterItem` models a single tag-filter result. It is intentionally smaller than `DeviceTagResponse` and focuses on filtering and aggregation:

| Field | Java type | Purpose |
| --- | --- | --- |
| `key` | `String` | Identifies the tag key used by the filter. |
| `value` | `String` | Identifies the selected or available tag value. |
| `count` | `Integer` | Reports the number associated with the filter item. |

Like `DeviceTagResponse`, the class is a Lombok data object with builder support, both standard constructors, and tolerance for unknown JSON properties.

## Serialization And Construction Model

The two classes follow the same model construction pattern:

1. Jackson creates or populates the DTO during response deserialization.
2. Lombok-generated accessors expose the contract fields to test code and service helpers.
3. Builder and constructor support allows tests or fixtures to create equivalent objects without manually implementing boilerplate.
4. Unknown response fields are ignored, which helps preserve compatibility when the external contract adds fields that the current library version does not yet expose.

```mermaid
sequenceDiagram
    participant API as "External API"
    participant Jackson
    participant DTO as "External Device Dto"
    participant Test as "OpenFrame Test Flow"

    API->>Jackson: Return device-tag response data
    Jackson->>DTO: Populate DeviceTagResponse or TagFilterItem
    DTO-->>Test: Expose typed fields and accessors
    Test->>Test: Validate or use contract data
```

## Contract And Compatibility Considerations

- The models reflect the OpenFrame External API contract version 1.1.0 stated in their source documentation.
- `Instant` is used for `createdAt`, so JSON configuration must support the Java time type when a `DeviceTagResponse` is deserialized or serialized.
- `values` is a list because one device tag can carry multiple string values.
- `count` is nullable at the Java type level because it uses `Integer`, not the primitive `int`.
- Unknown JSON properties are ignored on both models. This is forward-compatible behavior, but it also means a newly added server field is not automatically available to callers until the DTO is regenerated or updated.
- The models do not perform validation, normalization, authorization, persistence, or filtering themselves.

## Relationship Between the Models

The two DTOs describe complementary views of external device-tag data. `DeviceTagResponse` is the detailed representation of a tag, while `TagFilterItem` is an aggregated filter representation.

```mermaid
flowchart TD
    TagData["External Device Tag Data"] --> Detail["DeviceTagResponse"]
    TagData --> Aggregate["TagFilterItem"]
    Detail --> DetailFields["Identity, metadata, values, creation data"]
    Aggregate --> AggregateFields["Key, value, matching count"]
```

## Usage Boundaries

The External Device Dto module should be treated as a contract boundary for external device-related test interactions. Code that needs detailed tag metadata should use `DeviceTagResponse`; code that needs filter choices and result sizes should use `TagFilterItem`.

Because these types are supplied by `openframe-test-service-core`, changes to field names, Java types, annotations, or package names should be coordinated with the OpenFrame OSS Library contract and the consumers in the test service. This repository does not own the source definitions shown above.

## Summary

External Device Dto is a small, contract-focused model layer with two responsibilities:

- Represent complete device-tag responses through `DeviceTagResponse`.
- Represent tag-filter options and their counts through `TagFilterItem`.

Together, the models give OpenFrame external API tests typed access to device-tag details while remaining tolerant of additive API response changes.
