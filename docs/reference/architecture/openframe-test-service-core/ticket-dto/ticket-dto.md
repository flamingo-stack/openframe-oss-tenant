# Ticket Dto

## Overview

The Ticket Dto module defines the data-transfer objects used by the OpenFrame test service for ticket-related API responses and test fixtures. It is supplied by the `com.openframe.oss:openframe-test-service-core` artifact from the OpenFrame OSS Library and is consumed at runtime by this repository's `openframe/services/openframe-test` service.

The module is intentionally model-focused. It does not implement persistence, validation, transport, or ticket business rules. Its supplied classes describe ticket attachments, dialog state, images, machines, owners, users, pagination, status aggregates, and AI token usage.

All supplied DTOs use Lombok to provide accessors and common value-object behavior, Jackson to ignore unknown response properties, and builders plus no-argument and all-argument constructors to support both deserialization and fixture construction.

## Module Source

The DTO implementations are maintained in the OpenFrame OSS Library at version `7.0.11` in the `openframe-test-service-core` artifact. The supplied source snapshot is available from the following verified upstream files:

- [TicketAttachment](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/data/dto/ticket/TicketAttachment.java)
- [TicketDialog](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/data/dto/ticket/TicketDialog.java)
- [TicketImage](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b/openframe-test-service-core/src/main/java/com/openframe/test/data/dto/ticket/TicketImage.java)
- [TicketMachine](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/data/dto/ticket/TicketMachine.java)
- [TicketOwner](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/data/dto/ticket/TicketOwner.java)
- [TicketPageInfo](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/data/dto/ticket/TicketPageInfo.java)
- [TicketStatusDefinitionCount](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/data/dto/ticket/TicketStatusDefinitionCount.java)
- [TicketTokenUsage](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/data/dto/ticket/TicketTokenUsage.java)
- [TicketUser](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/data/dto/ticket/TicketUser.java)

The module tree identifies ten core components. The source list contains nine distinct files because `TicketStatusDefinition` is a referenced type rather than a component defined by the supplied Ticket Dto files.

## Architecture Overview

Ticket Dto is a leaf contract module. Service or test code creates these objects when constructing fixtures, and Jackson maps JSON responses into them. Nested relationships remain within the ticket model: an owner can contain either a machine or a user, while a dialog contains token-usage records.

```mermaid
flowchart LR
    Client["Ticket API response or test fixture"] --> Jackson["Jackson mapping"]
    Jackson --> Contracts["Ticket Dto contracts"]
    Contracts --> Attachment["TicketAttachment"]
    Contracts --> Dialog["TicketDialog"]
    Contracts --> Image["TicketImage"]
    Contracts --> Owner["TicketOwner"]
    Contracts --> Page["TicketPageInfo"]
    Contracts --> Status["TicketStatusDefinitionCount"]
    Contracts --> Usage["TicketTokenUsage"]
    Owner --> Machine["TicketMachine"]
    Owner --> User["TicketUser"]
    Dialog --> Usage
```

### Common Serialization Behavior

Each supplied DTO has the following behavior:

- `@Data` generates getters, setters, `equals`, `hashCode`, and `toString`.
- `@Builder` supports readable fixture and test-object construction.
- `@NoArgsConstructor` supports Jackson and reflective construction.
- `@AllArgsConstructor` supports complete programmatic construction.
- `@JsonIgnoreProperties(ignoreUnknown = true)` makes deserialization tolerant of additional server fields.

The DTOs do not declare explicit validation annotations, custom serializers, or custom deserializers. Nullability and semantic validation therefore remain responsibilities of the API layer or consuming tests.

## Data Model

### TicketAttachment

`TicketAttachment` describes a file associated with a ticket.

| Field | Type | Meaning |
| --- | --- | --- |
| `id` | `String` | Attachment identifier. |
| `ticketId` | `String` | Ticket associated with the attachment. |
| `fileName` | `String` | Original or display file name. |
| `contentType` | `String` | Media type of the file. |
| `fileSize` | `Long` | File size, typically in bytes. |
| `uploadedAt` | `Instant` | Upload timestamp. |
| `uploadedBy` | `String` | Identity of the uploader. |

The use of `Instant` preserves an absolute timestamp and delegates wire-format handling to the application's Jackson configuration.

### TicketDialog

`TicketDialog` represents dialog metadata associated with a ticket or AI interaction.

| Field | Type | Meaning |
| --- | --- | --- |
| `id` | `String` | Dialog identifier. |
| `currentMode` | `String` | Current dialog or assistant mode. |
| `tokenUsage` | `List<TicketTokenUsage>` | Token accounting records for the dialog. |

`tokenUsage` is a nested collection rather than a single aggregate, allowing callers to preserve usage by chat type or interaction segment.

### TicketImage

`TicketImage` is a minimal image reference containing one field:

| Field | Type | Meaning |
| --- | --- | --- |
| `imageUrl` | `String` | URL or serialized reference for the ticket image. |

It carries no image bytes or metadata, so retrieval and rendering remain outside this module.

### TicketMachine

`TicketMachine` identifies a machine related to a ticket owner.

| Field | Type | Meaning |
| --- | --- | --- |
| `id` | `String` | Ticket-side machine record identifier. |
| `machineId` | `String` | Machine or device identifier. |
| `hostname` | `String` | Machine host name. |
| `organizationId` | `String` | Owning organization identifier. |

### TicketOwner

`TicketOwner` models the polymorphic owner relationship for a ticket. The `type` field identifies the owner kind, while the corresponding identifiers and expanded objects provide the owner data.

| Field | Type | Meaning |
| --- | --- | --- |
| `type` | `String` | Owner category discriminator. |
| `machineId` | `String` | Referenced machine identifier, when the owner is a machine. |
| `machine` | `TicketMachine` | Expanded machine owner, when returned by the API. |
| `userId` | `String` | Referenced user identifier, when the owner is a user. |
| `user` | `TicketUser` | Expanded user owner, when returned by the API. |

The class does not enforce that exactly one owner branch is populated. Consumers should interpret the discriminator and handle absent nested values safely.

### TicketUser

`TicketUser` is the compact user representation used by ticket ownership data.

| Field | Type | Meaning |
| --- | --- | --- |
| `id` | `String` | User identifier. |
| `firstName` | `String` | User's given name. |
| `lastName` | `String` | User's family name. |

### TicketPageInfo

`TicketPageInfo` carries cursor-based pagination metadata.

| Field | Type | Meaning |
| --- | --- | --- |
| `hasNextPage` | `Boolean` | Whether a later page exists. |
| `hasPreviousPage` | `Boolean` | Whether an earlier page exists. |
| `startCursor` | `String` | Cursor for the first item in the current page. |
| `endCursor` | `String` | Cursor for the last item in the current page. |

The DTO reports pagination state but does not fetch pages or interpret cursor values.

### TicketStatusDefinitionCount

`TicketStatusDefinitionCount` represents a count grouped by ticket status.

| Field | Type | Meaning |
| --- | --- | --- |
| `status` | `TicketStatusDefinition` | Referenced status definition. |
| `count` | `Integer` | Number of tickets in that status. |

`TicketStatusDefinition` is referenced by this DTO but is not included in the supplied Ticket Dto component set. Its lifecycle and allowed values are defined by the surrounding ticket contract.

### TicketTokenUsage

`TicketTokenUsage` records model token consumption for a dialog interaction.

| Field | Type | Meaning |
| --- | --- | --- |
| `chatType` | `String` | Category of chat or model interaction. |
| `inputTokensSize` | `Long` | Number of input tokens. |
| `outputTokensSize` | `Long` | Number of output tokens. |
| `totalTokensSize` | `Long` | Total tokens for the record. |
| `contextSize` | `Long` | Context size associated with the interaction. |

The class stores reported values and does not calculate or reconcile the totals.

## Relationship And Data Flow

The principal nested flow is ownership and dialog accounting. A ticket response can expose an owner as a user or machine, and a dialog can expose one or more token-usage records.

```mermaid
flowchart TD
    Ticket["Ticket response"] --> Owner["TicketOwner"]
    Owner -->|"machine branch"| Machine["TicketMachine"]
    Owner -->|"user branch"| User["TicketUser"]
    Ticket --> Dialog["TicketDialog"]
    Dialog --> UsageList["List of token usage"]
    UsageList --> Usage["TicketTokenUsage"]
    Ticket --> Attachments["TicketAttachment records"]
    Ticket --> Images["TicketImage records"]
    Ticket --> Pagination["TicketPageInfo"]
    Ticket --> StatusCounts["TicketStatusDefinitionCount records"]
```

A typical deserialization path is:

1. The OpenFrame test service receives a ticket payload from the API under test.
2. Jackson matches JSON properties to the DTO fields.
3. Unknown fields are ignored, allowing the test artifact to tolerate additive API changes.
4. Nested owner, dialog, and usage objects are materialized as their corresponding DTO types.
5. Test flows inspect the resulting objects to assert ticket behavior, pagination, ownership, attachments, or AI usage.

## Usage Guidance

### Constructing A Fixture

The generated builders are suitable for focused fixtures. A fixture should populate only fields relevant to the scenario and should use nested builders for expanded relationships.

```java
TicketOwner owner = TicketOwner.builder()
    .type("USER")
    .user(TicketUser.builder()
        .id("user-1")
        .firstName("Ada")
        .lastName("Lovelace")
        .build())
    .build();
```

### Handling Optional Branches

`TicketOwner` may contain identifiers without expanded objects, or expanded objects without every identifier. Consumers should not assume that `machine`, `user`, `machineId`, or `userId` is always present. Use `type` as the first interpretation signal and treat nested objects as optional response expansions.

### Handling Pagination

Use `hasNextPage` and `endCursor` together when iterating forward. Do not infer page availability solely from cursor presence, because the explicit Boolean flags are the contract's pagination indicators.

### Handling Forward-Compatible Responses

Because unknown JSON properties are ignored, these DTOs are appropriate for tests that need to remain stable as the API adds fields. This tolerance does not mean malformed known fields are accepted: type conversion and downstream assertions can still fail when a known property has an incompatible value.

## Boundaries And Non-Responsibilities

Ticket Dto does not:

- retrieve or persist tickets;
- define ticket endpoints or GraphQL queries;
- validate owner-type exclusivity;
- calculate token totals or status counts;
- download attachment or image content;
- implement pagination traversal;
- define the complete `TicketStatusDefinition` contract.

Those concerns belong to the service, API client, repository, or test layers that consume the artifact.

## Dependency And Delivery Context

This repository consumes the OpenFrame OSS Library's `com.openframe.oss:openframe-test-service-core` artifact at the pinned library release line `7.0.11`. The DTO package is assembled into the OpenFrame test service rather than published as an independent artifact by this module.

The module therefore acts as a stable boundary between ticket-shaped API data and test code. Changes to field names, types, nested relationships, or Jackson behavior can affect ticket assertions and external API test flows, so compatibility should be evaluated with the ticket and external-ticket test suites that consume these contracts.
