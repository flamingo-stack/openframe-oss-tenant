# Ai Dto

## Overview

The Ai Dto module contains the data-transfer objects and enumerations used by the OpenFrame test service to describe AI-assisted dialog data. It belongs to the `com.openframe.test.data.dto.ai` package in the upstream OpenFrame OSS Library and is consumed at runtime by this repository's `openframe/services/openframe-test` service.

The module models five concerns:

- Choices presented when an AI interaction requires clarification.
- References to domain objects that enrich an AI message's context.
- The supported kinds of contextual objects.
- Cursor-based dialog result edges.
- Ownership and model metadata for messages produced by an AI assistant.

The implementation is intentionally lightweight. Lombok supplies builders, constructors, accessors, and value mutation methods, while Jackson annotations control compatibility and optional-field serialization.

## Architecture Overview

Ai Dto is a leaf-level contract module. It does not perform orchestration, persistence, transport, or AI inference. Instead, higher-level test-service components can compose these types into request and response models for dialog workflows.

```mermaid
flowchart LR
    Consumer["OpenFrame Test Service"] --> Contracts["AI Dialog Contracts"]
    Contracts --> Ask["AskOption"]
    Contracts --> Context["ContextItemReference"]
    Context --> Types["ContextItemType"]
    Contracts --> Edge["DialogEdge"]
    Edge --> Response["DialogResponse"]
    Contracts --> Owner["MessageOwner"]
    Owner --> OwnerType["MessageOwnerType"]
```

`DialogResponse` and `MessageOwnerType` are referenced types outside the five components supplied for this module. Their definitions are therefore not documented as part of Ai Dto.

## Component Responsibilities

### Ask Option

`AskOption` represents one selectable alternative associated with an AI `ASK` interaction. It has two text properties:

- `label`: the short name shown for the alternative.
- `description`: additional explanation that helps distinguish the alternative.

The class uses `@JsonIgnoreProperties(ignoreUnknown = true)`, allowing deserialization to tolerate fields added by a newer producer. Lombok provides a no-argument constructor, an all-argument constructor, a builder, getters, setters, `equals`, `hashCode`, and `toString` through `@Data` and the related annotations.

Source: [AskOption.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/data/dto/ai/AskOption.java)

### Context Item Reference

`ContextItemReference` identifies a domain object included as supporting context for an AI message. It contains:

- `type`: a `ContextItemType` value describing the referenced domain category.
- `id`: the identifier of the referenced object.

The class uses `@JsonInclude(JsonInclude.Include.NON_NULL)`. Null properties are omitted when the object is serialized, which keeps incomplete or partially populated references compact. Unlike the dialog's ticket-derived execution target, a context reference only enriches prompt content; it does not select the machine on which an action runs.

Source: [ContextItemReference.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/data/dto/ai/ContextItemReference.java)

### Context Item Type

`ContextItemType` constrains the categories that can be attached to a message as contextual references:

| Value | Meaning |
| --- | --- |
| `DEVICE` | A managed device or machine. |
| `SCRIPT` | A script definition. |
| `TICKET` | A support ticket. |
| `ORGANIZATION` | An organization or tenant-level object. |
| `USER` | A user identity. |
| `KB_ARTICLE` | A knowledge-base article. |
| `POLICY` | A policy definition. |
| `QUERY` | A query or query-derived context item. |
| `SCHEDULED_SCRIPT` | A scheduled script definition. |

The enum provides a stable vocabulary for consumers and avoids representing context categories as free-form strings.

Source: [ContextItemType.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/data/dto/ai/ContextItemType.java)

### Dialog Edge

`DialogEdge` is the edge shape for cursor-based dialog results. It contains:

- `cursor`: the pagination cursor associated with the edge.
- `node`: the dialog payload represented by `DialogResponse`.

The class is Jackson-tolerant through `@JsonIgnoreProperties(ignoreUnknown = true)` and supports both builder-based and constructor-based creation. It provides the DTO shape needed by a connection-style response without implementing pagination itself.

Source: [DialogEdge.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/data/dto/ai/DialogEdge.java)

### Message Owner

`MessageOwner` describes who or what produced an AI message. Its required discriminator is:

- `type`: a `MessageOwnerType` value.

It also carries assistant-specific metadata:

- `model`: the resolved model identifier.
- `modelName`: a display name for that model.
- `providerName`: the model provider's display name.

The model fields are intended for assistant ownership records; they may be unset for other owner types. The class accepts unknown JSON properties so response evolution does not break existing test clients.

Source: [MessageOwner.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/data/dto/ai/MessageOwner.java)

## Data Relationships

The DTO relationships are structural rather than behavioral. A contextual reference selects a typed domain object, a dialog edge wraps a dialog response for pagination, and a message owner records origin metadata for a message.

```mermaid
flowchart TD
    Message["AI Message"] --> References["Context References"]
    References --> Reference["ContextItemReference"]
    Reference --> ReferenceType["ContextItemType"]
    Message --> Ownership["MessageOwner"]
    Ownership --> OwnerType["MessageOwnerType"]
    DialogConnection["Dialog Connection"] --> DialogEdge["DialogEdge"]
    DialogEdge --> DialogNode["DialogResponse"]
    AskMessage["ASK Message"] --> Options["AskOption List"]
```

The diagram shows composition points implied by the DTO fields. It does not imply that the module owns the enclosing message, dialog, or connection classes.

## Serialization And Compatibility

The module uses Jackson annotations in two ways:

1. `AskOption`, `DialogEdge`, and `MessageOwner` ignore unknown JSON properties during deserialization. This supports forward-compatible test responses when producers add fields.
2. `ContextItemReference` omits null properties during serialization. Its output contains only populated reference attributes.

All five types expose no custom validation, business rules, network calls, or persistence behavior. Consumers are responsible for validating identifiers, interpreting owner types, resolving referenced objects, and deciding how to handle missing optional values.

## Usage Flow

A typical dialog-oriented test flow can use these DTOs as follows:

```mermaid
sequenceDiagram
    participant Test as Test Scenario
    participant Dialog as Dialog API
    participant Mapper as DTO Mapper

    Test->>Mapper: Build context references
    Mapper->>Dialog: Submit or query dialog data
    Dialog-->>Mapper: Return dialog edges and message ownership
    Mapper-->>Test: Expose typed AI test data
    Test->>Test: Inspect ASK options or context
```

This flow describes the module's role as a contract layer. The supplied classes do not implement the `Dialog API`, mapper, or test scenario.

## Construction And Consumer Guidance

- Prefer the generated builders when assembling nested AI test data, especially when only some optional properties are available.
- Treat `ContextItemType` values as an explicit compatibility surface. Adding a new value may require updates in serializers, fixtures, and assertions.
- Do not use a context reference as an execution-target selector. The source contract states that the execution target is resolved from the dialog's ticket.
- Treat `MessageOwner` model metadata as assistant-specific. Consumers should not assume `model`, `modelName`, or `providerName` is populated for every owner type.
- Preserve cursors from `DialogEdge` when implementing pagination tests; the DTO stores the cursor but does not advance or validate it.
- Keep deserialization tolerant of additional producer fields, consistent with the existing Jackson annotations.

## Module Boundaries

Ai Dto is part of the upstream artifact `com.openframe.oss:openframe-test-service-core`. In this repository, that library-backed test service is one of the OpenFrame tenant services. The module supplies test-facing Java contracts only; service orchestration, AI behavior, API transport, and persistence belong to surrounding components and are not represented by the supplied core components.
