# External Ticket Dto

## Purpose

The External Ticket Dto module defines the Java response models used by the OpenFrame external-ticket test-service contract. The models represent ticket lifecycle aggregates, ticket attachment metadata, and ticket ownership information returned by the External API.

The classes are generated from the OpenFrame External API OpenAPI contract exposed through `GET /api-docs`, version 1.1.0. They are part of the `com.openframe.oss:openframe-test-service-core` artifact at version 7.0.11, consumed by this repository through the OpenFrame OSS Library.

The module is intentionally transport-focused. It does not implement ticket business rules, persistence, HTTP clients, or lifecycle transitions. Its role is to provide stable Jackson-compatible objects for deserializing external API responses and for passing those responses into integration and external API tests.

## Module Location And Ownership

The source files are owned by the OpenFrame OSS Library rather than this repository. The OpenFrame OSS Tenant runs the test service that consumes these classes.

| Model | Responsibility | Source |
|---|---|---|
| `StatusDefinitionCount` | Associates a ticket status with the number of tickets in that status. | [StatusDefinitionCount.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/data/dto/external/ticket/StatusDefinitionCount.java) |
| `TicketAttachmentResponse` | Carries metadata for a file attached to a ticket. | [TicketAttachmentResponse.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/data/dto/external/ticket/TicketAttachmentResponse.java) |
| `TicketOwnerResponse` | Describes whether the ticket owner is a client or administrator and identifies the related machine or user. | [TicketOwnerResponse.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/data/dto/external/ticket/TicketOwnerResponse.java) |

## Architecture Overview

External API responses are deserialized by the test-service HTTP and assertion layers into these DTOs. The DTOs then expose ordinary Java properties to test flows and response validators.

```mermaid
flowchart LR
    Api["OpenFrame External API"] -->|"JSON response"| Jackson["Jackson Deserialization"]
    Jackson --> Status["StatusDefinitionCount"]
    Jackson --> Attachment["TicketAttachmentResponse"]
    Jackson --> Owner["TicketOwnerResponse"]
    Status --> Assertions["External Ticket Assertions"]
    Attachment --> Assertions
    Owner --> Assertions
```

The models are data boundaries rather than service boundaries:

- The API defines the response contract.
- Jackson converts JSON into Java objects.
- Lombok supplies the object boilerplate used by test code.
- External API tests inspect the resulting properties.

## Common Serialization Characteristics

All three models use the same conventions:

- `@Data` provides accessors, mutators, equality, hash-code, and string representation.
- `@Builder` supports fluent construction in test fixtures.
- `@NoArgsConstructor` supports Jackson and framework instantiation.
- `@AllArgsConstructor` supports complete programmatic construction.
- `@JsonIgnoreProperties(ignoreUnknown = true)` allows newer API fields to be ignored instead of failing deserialization.

The unknown-property behavior is especially useful for contract compatibility. The tests can continue to deserialize a response when the server adds fields that are not yet represented by this version of the test-service artifact.

## Data Flow

```mermaid
flowchart TD
    Request["External ticket request"] --> Response["External API response"]
    Response --> Decode["Jackson decodes JSON"]
    Decode --> Count["StatusDefinitionCount for status aggregates"]
    Decode --> File["TicketAttachmentResponse for attachment metadata"]
    Decode --> Ownership["TicketOwnerResponse for ownership"]
    Count --> Verify["Test assertions and reporting"]
    File --> Verify
    Ownership --> Verify
```

The models are independent. A response may use one model or compose several of them in a larger response object. No inheritance relationship or shared base DTO is present in the provided components.

## Status Definition Count

`StatusDefinitionCount` represents a count grouped by ticket lifecycle status. Its class-level contract states that the count is empty when lifecycle support is disabled.

| Field | Type | Meaning |
|---|---|---|
| `status` | `TicketStatusResponse` | The lifecycle status associated with the count. The referenced type is the status contract used by the external ticket DTO set. |
| `count` | `Integer` | Number of tickets associated with the status. |

The status is modeled as `TicketStatusResponse`, preserving the structured status representation expected by the external API. The provided component set does not include the definition of `TicketStatusResponse`, so its fields and allowed values are intentionally not expanded here.

Typical consumers can use this model to verify that status-based ticket summaries contain the expected status and count, while also handling an absent count when lifecycle functionality is disabled.

## Ticket Attachment Response

`TicketAttachmentResponse` represents attachment metadata without embedding the attachment contents. This keeps external ticket responses small and lets consumers identify or display an attachment without treating the DTO as a file-transfer object.

| Field | Type | Meaning |
|---|---|---|
| `id` | `String` | Identifier of the attachment. |
| `ticketId` | `String` | Identifier of the ticket to which the attachment belongs. |
| `fileName` | `String` | Original or display name of the attached file. |
| `contentType` | `String` | MIME type reported for the file. |
| `fileSize` | `Long` | File size, represented as a long integer. |
| `uploadedAt` | `Instant` | Timestamp at which the attachment was uploaded. |
| `uploadedBy` | `String` | Identifier or name of the uploader, as supplied by the API. |

The use of `Instant` makes the timestamp suitable for an absolute point in time and delegates wire-format conversion to the configured Jackson time module. The model contains no binary field, download operation, or validation logic.

## Ticket Owner Response

`TicketOwnerResponse` identifies the ownership context for a ticket. It separates the owner category from the identifiers that may be relevant to that category.

| Field | Type | Meaning |
|---|---|---|
| `type` | `String` | Owner category. The documented contract values are `CLIENT` and `ADMIN`. |
| `machineId` | `String` | Machine identifier associated with the owner, when applicable. |
| `userId` | `String` | User identifier associated with the owner, when applicable. |

The `type` field deliberately remains a `String`. The source documentation states that this allows a new backend value to deserialize without throwing an exception. Consumers should therefore treat `CLIENT` and `ADMIN` as currently documented values rather than assuming the string is a closed Java enum.

Depending on the owner type and API response, one of `machineId` or `userId` may be relevant. The DTO does not enforce conditional presence rules; those rules belong to the API contract or the test assertions that consume the response.

## Construction And Consumption Pattern

The Lombok annotations support two complementary use cases:

1. Jackson creates an instance through the no-argument constructor and populates properties during response deserialization.
2. Test fixtures create predictable instances through builders or the generated all-argument constructor.

A representative fixture pattern is shown below. It illustrates the DTO construction style without assuming fields or behavior that are not present in the supplied components.

```java
TicketOwnerResponse owner = TicketOwnerResponse.builder()
    .type("CLIENT")
    .machineId("machine-123")
    .userId(null)
    .build();
```

The builder example is for test setup. It does not establish that a particular endpoint requires all shown values or that `machineId` has a specific server-side format.

## Contract And Compatibility Considerations

### Forward-Compatible Fields

Unknown JSON properties are ignored by all three DTOs. This supports incremental server evolution, but it also means a newly added server field will not be visible to tests until the corresponding model is regenerated or updated.

### Nullable Values

The fields are reference types such as `String`, `Integer`, `Long`, and `Instant`. The supplied classes do not declare bean-validation constraints or enforce non-null values. Consumers should validate required fields at the boundary where the API behavior is being tested.

### Temporal Values

`uploadedAt` uses `Instant`, so test comparisons should account for the API's timestamp precision and serialization configuration rather than comparing unrelated local-time representations.

### Status Values

`TicketOwnerResponse.type` is intentionally open-ended. Status data is represented by the separate `TicketStatusResponse` type referenced by `StatusDefinitionCount`; this documentation does not infer its shape from the reference alone.

## Testing Role

The module supports external ticket contract tests by giving assertions typed access to ticket-related response data. Useful verification areas include:

- status aggregation and the relationship between `status` and `count`;
- attachment identity, ticket association, file metadata, and upload timestamp;
- owner type handling for documented and forward-compatible values;
- deserialization behavior when the API adds unrecognized properties;
- null or omitted values where the external contract permits them.

The DTOs themselves contain no executable ticket workflow. Failures involving authorization, endpoint routing, pagination, ticket mutation, or persistence should be investigated in the corresponding API client, service, or test-flow components rather than in these data classes.

## Dependency Boundary

This module is supplied by the OpenFrame OSS Library and consumed by the OpenFrame OSS Tenant's test-service runtime. The library dependency is pinned to version 7.0.11 in the repository ecosystem metadata. The DTO source links above identify the exact library commit from which the documented classes were indexed.

Because these classes are generated from the External API OpenAPI contract, a contract change should be reflected in the library artifact before tenant-side tests rely on the new shape. Until then, the ignore-unknown behavior provides limited compatibility for additive response fields, but it cannot provide access to fields absent from the Java models.
