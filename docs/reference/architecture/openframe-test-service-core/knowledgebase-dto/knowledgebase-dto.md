# Knowledgebase Dto

## Overview

The Knowledgebase Dto module defines the data-transfer objects and enum used by the OpenFrame test service when it represents knowledge-base authors, author images, and tag ownership. The module is intentionally small: it contains two Jackson-compatible value objects and one domain enum.

The implementation is supplied by the `com.openframe.oss:openframe-test-service-core` artifact from the OpenFrame OSS Library and is used by this repository through the OpenFrame test service. The module contains no persistence, transport, or business-service logic. Its responsibility is to provide stable Java types for request and response serialization, test fixtures, and assertions around knowledge-base data.

## Module Position

Knowledgebase Dto is a child of the OpenFrame test service core module. Its classes are located in the `com.openframe.test.data.dto.knowledgebase` package in the upstream library.

```mermaid
flowchart TD
    Library["OpenFrame OSS Library"] --> Artifact["openframe-test-service-core"]
    Artifact --> Package["com.openframe.test.data.dto.knowledgebase"]
    Package --> Author["KnowledgeBaseAuthor"]
    Package --> Image["KnowledgeBaseImage"]
    Package --> TagType["TagEntityType"]
    TestService["OpenFrame Test Service"] --> Package
```

## Core Components

| Component | Kind | Responsibility |
| --- | --- | --- |
| `KnowledgeBaseAuthor` | Lombok data class | Represents an author associated with a knowledge-base record, including identity, contact fields, and an optional profile image. |
| `KnowledgeBaseImage` | Lombok data class | Represents image metadata with a URL and content hash. |
| `TagEntityType` | Java enum | Restricts tag ownership to devices, tickets, or knowledge articles. |

## Architecture And Data Relationships

`KnowledgeBaseAuthor` owns a nested `KnowledgeBaseImage` value. `TagEntityType` is independent of the author and image objects and models the entity category to which a tag is attached.

```mermaid
classDiagram
    class KnowledgeBaseAuthor {
        +String id
        +String firstName
        +String lastName
        +String email
        +KnowledgeBaseImage image
    }

    class KnowledgeBaseImage {
        +String imageUrl
        +String hash
    }

    class TagEntityType {
        <<enumeration>>
        DEVICE
        TICKET
        KNOWLEDGE_ARTICLE
    }

    KnowledgeBaseAuthor --> KnowledgeBaseImage : contains
```

## KnowledgeBaseAuthor

`KnowledgeBaseAuthor` is the author representation used in knowledge-base test data. It contains:

- `id`: the author identifier.
- `firstName`: the author's given name.
- `lastName`: the author's family name.
- `email`: the author's email address.
- `image`: an optional `KnowledgeBaseImage` containing profile-image metadata.

The class uses Lombok `@Data`, `@Builder`, `@NoArgsConstructor`, and `@AllArgsConstructor`. These annotations provide accessors, equality and string methods, a builder, and both no-argument and full-argument construction paths. Jackson's `@JsonIgnoreProperties(ignoreUnknown = true)` allows deserialization to tolerate response fields added by the service that are not yet represented by this DTO.

### Construction And Serialization

The class supports both builder-based fixture construction and Jackson's no-argument deserialization path.

```java
KnowledgeBaseAuthor author = KnowledgeBaseAuthor.builder()
    .id("author-123")
    .firstName("Ada")
    .lastName("Lovelace")
    .email("ada@example.test")
    .image(KnowledgeBaseImage.builder()
        .imageUrl("https://example.test/images/ada.png")
        .hash("sha256:example")
        .build())
    .build();
```

The example illustrates the DTO API only. It does not imply that the example URL or identifier is a service route or a production value.

## KnowledgeBaseImage

`KnowledgeBaseImage` carries the metadata required to identify and validate an author's image:

- `imageUrl`: the location from which the image can be obtained.
- `hash`: a content or version hash used to detect changes or correlate the image representation.

Like `KnowledgeBaseAuthor`, the class is a Lombok data class with builder and constructor support. It also ignores unknown JSON properties during deserialization, which makes it resilient to additive fields in the upstream knowledge-base response.

## TagEntityType

`TagEntityType` defines the supported entity categories for tags:

| Value | Meaning |
| --- | --- |
| `DEVICE` | The tag is associated with a managed device. |
| `TICKET` | The tag is associated with a support ticket. |
| `KNOWLEDGE_ARTICLE` | The tag is associated with a knowledge-base article. |

Because this is an enum rather than a free-form string, callers can use exhaustive branching and receive compile-time feedback when additional entity types are introduced.

## Runtime Data Flow

The module participates in a data flow in which the test service obtains knowledge-base data, maps JSON fields into the DTOs, and uses the resulting objects in test operations or assertions. The DTOs do not initiate network calls and do not own persistence.

```mermaid
sequenceDiagram
    participant Service as "OpenFrame Test Service"
    participant Jackson as "Jackson Mapper"
    participant Dto as "Knowledgebase Dto"
    participant Test as "Knowledge-Base Test"

    Service->>Jackson: Receive knowledge-base JSON
    Jackson->>Dto: Construct KnowledgeBaseAuthor and KnowledgeBaseImage
    Jackson->>Dto: Convert tag entity type to TagEntityType
    Dto-->>Test: Provide typed test data
    Test->>Dto: Read fields for assertions or request fixtures
```

## Serialization And Compatibility

The DTO classes share a compatibility policy:

1. Jackson can instantiate them through their no-argument constructors.
2. Jackson can populate their fields through Lombok-generated setters.
3. Unknown JSON properties are ignored for forward-compatible reads.
4. Builders and all-argument constructors make deterministic test fixture creation convenient.
5. Lombok-generated equality and string methods support value-oriented assertions and diagnostics.

`TagEntityType` uses Java enum names as its declared values. Any external JSON representation must therefore agree with the configured Jackson enum handling used by the consuming test service.

## Boundaries And Non-Responsibilities

Knowledgebase Dto does not:

- fetch knowledge-base articles or images;
- validate whether an image URL is reachable;
- calculate or verify the image hash;
- store authors, images, tags, or articles;
- define knowledge-base API routes;
- perform authorization or tenant selection;
- model the complete knowledge-base article or tag response.

Those concerns belong to the service, API, repository, or test layers that consume these types.

## Source Components

The implementation is maintained in the OpenFrame OSS Library at the following verified source files:

- [`KnowledgeBaseAuthor.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/data/dto/knowledgebase/KnowledgeBaseAuthor.java)
- [`KnowledgeBaseImage.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/data/dto/knowledgebase/KnowledgeBaseImage.java)
- [`TagEntityType.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/data/dto/knowledgebase/TagEntityType.java)

## Maintenance Guidance

When extending this module, preserve the Jackson no-argument construction path and the unknown-property tolerance unless a deliberate compatibility change is required. Add new fields as optional data where possible, and add enum values only when the upstream contract and its tests support the new entity category. Changes to field names or enum names can affect serialized payloads and test fixture compatibility across the OpenFrame test service.
