# External Ticket Dto

## Purpose

The External Ticket Dto module provides Java response models used by the OpenFrame external API test service when it reads ticket-related data. The module is part of the `openframe-test-service-core` artifact in the OpenFrame OSS Library and is consumed by this repository through the OpenFrame test service.

The module contains three contract-oriented DTOs:

- `StatusDefinitionCount`, which associates a ticket lifecycle status with its count.
- `TicketAttachmentResponse`, which represents ticket attachment metadata.
- `TicketOwnerResponse`, which represents the owner identity associated with a ticket.

The DTOs are generated from the OpenFrame External API OpenAPI contract, version 1.1.0. They are deliberately tolerant of additive backend changes and are designed for JSON deserialization in integration and external API tests.

## Module Context

The OpenFrame OSS Tenant publishes and runs the OpenFrame test service as part of its service set. The DTO definitions themselves are supplied by the pinned OpenFrame OSS Library dependency, `com.openframe.oss:openframe-test-service-core`, version `7.0.11`.

The package is:

```text
com.openframe.test.data.dto.external.ticket
```

The source files are maintained in the OpenFrame OSS Library:

- [`StatusDefinitionCount.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/data/dto/external/ticket/StatusDefinitionCount.java)
- [`TicketAttachmentResponse.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/data/dto/external/ticket/TicketAttachmentResponse.java)
- [`TicketOwnerResponse.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/data/dto/external/ticket/TicketOwnerResponse.java)

## Architecture Overview

External ticket responses enter the test service as JSON. Jackson maps the payload into one of the DTOs, while Lombok supplies the standard construction and data-access methods used by test code.

```mermaid
flowchart LR
    Api["OpenFrame External API"] --> Json["JSON Ticket Response"]
    Json --> Jackson["Jackson Deserialization"]
    Jackson --> Status["StatusDefinitionCount"]
    Jackson --> Attachment["TicketAttachmentResponse"]
    Jackson --> Owner["TicketOwnerResponse"]
    Status --> StatusModel["TicketStatusResponse"]
    Status --> Assertions["External API Test Assertions"]
    Attachment --> Assertions
    Owner --> Assertions
```

### Main Design Characteristics

- **Contract-shaped models:** Field names and types mirror the external API response contract.
- **Jackson compatibility:** Each DTO uses `@JsonIgnoreProperties(ignoreUnknown = true)`, allowing the client to deserialize responses containing fields introduced by a newer server.
- **Lombok-based boilerplate reduction:** `@Data`, `@Builder`, `@NoArgsConstructor`, and `@AllArgsConstructor` provide accessors, value-style utility methods, builders, and both constructor forms.
- **Nullable response fields:** No validation annotations or required-field constraints are declared in these DTOs. Missing JSON properties therefore remain nullable and can be handled by the consuming test or assertion layer.
- **Forward-compatible categorical values:** `TicketOwnerResponse.type` is a `String`, rather than an enum, so new owner categories do not fail deserialization. The same strategy is used for the status model referenced by `StatusDefinitionCount`.

## Data Flow

The DTOs represent separate portions of an external ticket response. They do not perform network calls, persistence, transformation, or business decisions.

```mermaid
flowchart TD
    Start["External API Request"] --> Payload["Ticket JSON Payload"]
    Payload --> Decode["Jackson Reads Known Fields"]
    Decode --> Ignore["Unknown Fields Are Ignored"]
    Ignore --> Models["External Ticket DTO Instances"]
    Models --> Verify["Tests Verify API Contract"]
```

## Core Components

### Status Definition Count

`StatusDefinitionCount` models a count grouped by a ticket lifecycle status.

| Property | Type | Description |
|---|---|---|
| `status` | `TicketStatusResponse` | The lifecycle status represented by the count. |
| `count` | `Integer` | Number of tickets associated with the status. |

The source comment specifies that this count is empty when lifecycle management is disabled. The `status` field uses the external test service's `TicketStatusResponse` model, which contains status identity and presentation data such as `id`, `name`, `color`, `position`, `kind`, system-status metadata, and timestamps.

Because `count` is an `Integer`, the object can represent a missing value as `null`; callers should not assume that a zero value was supplied unless the response contract or assertion explicitly establishes that behavior.

### Ticket Attachment Response

`TicketAttachmentResponse` models attachment metadata associated with a ticket. It contains descriptive and audit information, but not the attachment contents themselves.

| Property | Type | Description |
|---|---|---|
| `id` | `String` | Attachment identifier. |
| `ticketId` | `String` | Identifier of the ticket owning the attachment. |
| `fileName` | `String` | Original or displayed file name. |
| `contentType` | `String` | Media type of the attachment. |
| `fileSize` | `Long` | Attachment size, represented as a long integer. |
| `uploadedAt` | `Instant` | Timestamp at which the attachment was uploaded. |
| `uploadedBy` | `String` | Identifier or display value for the uploader. |

`uploadedAt` relies on the application's Jackson Java Time configuration to deserialize an ISO-8601-compatible timestamp into `java.time.Instant`. This DTO does not expose a byte array, stream, download URL, or upload operation.

### Ticket Owner Response

`TicketOwnerResponse` models the owner relationship for a ticket.

| Property | Type | Description |
|---|---|---|
| `type` | `String` | Owner category. Contract values are `CLIENT` and `ADMIN`; the string representation preserves compatibility with future values. |
| `machineId` | `String` | Machine identifier when ownership is associated with a machine. |
| `userId` | `String` | User identifier when ownership is associated with a user. |

The model permits both `machineId` and `userId` to be absent because the owner shape depends on the owner category returned by the API. The DTO itself does not enforce which identifier must be present for a given `type`.

## Serialization And Compatibility

All three classes use the same serialization policy:

1. Jackson creates an instance through the no-argument constructor.
2. JSON properties are assigned to matching Java fields.
3. Unknown properties are ignored because of `@JsonIgnoreProperties(ignoreUnknown = true)`.
4. Test code accesses values through Lombok-generated getters or uses builders and constructors when creating fixtures.

The compatibility boundary is intentionally permissive. These classes do not validate enum-like strings, reject missing properties, or normalize values. Contract assertions remain responsible for deciding whether a received response is valid for a particular test.

## Relationship To Adjacent Ticket Models

The External Ticket Dto module is a compact external-contract layer. It should be distinguished from the broader ticket DTO models in the test service:

- `TicketAttachmentResponse` describes the external response shape for attachment metadata.
- `TicketOwnerResponse` describes the external response shape for ownership metadata.
- `StatusDefinitionCount` describes an external status aggregation and references `TicketStatusResponse`.

The module therefore complements, rather than replaces, the ticket response models used by other API surfaces. No conversion or inheritance relationship is declared in the provided components.

## Operational Considerations

### Adding A Contract Field

When the external API adds a response field, the existing DTO can continue to deserialize it without modification because unknown fields are ignored. Add a Java field when test coverage needs to inspect that value or when the field participates in a fixture or assertion.

### Adding A New Categorical Value

Do not convert `type`, `kind`, or similar contract values to strict enums without confirming the API's compatibility policy. The current string-based representation is intentional: it prevents a new backend value from causing deserialization failure before the test can inspect the response.

### Handling Timestamps

Use `Instant` for `uploadedAt` and preserve the configured Jackson time-module behavior. Tests comparing timestamps should account for the API's precision and serialization format rather than treating the value as a local timezone timestamp.

### Handling Optional Values

The DTOs contain no bean-validation annotations. Consumers should perform null-safe assertions and distinguish between an omitted property, an explicit JSON `null`, and a populated value where that distinction matters.

## Summary

The External Ticket Dto module is a small, forward-compatible set of Java response models for external ticket API testing. `StatusDefinitionCount` captures lifecycle aggregation, `TicketAttachmentResponse` captures attachment metadata, and `TicketOwnerResponse` captures ownership information. Shared Jackson and Lombok annotations keep the models easy to deserialize and construct while leaving contract validation to the tests that consume them.
