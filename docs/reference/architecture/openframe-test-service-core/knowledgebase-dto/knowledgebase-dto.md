# Knowledgebase Dto

## Overview

The Knowledgebase Dto module defines the small set of Java data-transfer types used by the OpenFrame test service when it models knowledge-base data. The module is part of the `openframe-test-service-core` artifact supplied by the OpenFrame OSS Library and is consumed by the repository's `openframe/services/openframe-test` service.

The module contains three types:

- `KnowledgeBaseAuthor`, a user representation associated with a knowledge-base record.
- `KnowledgeBaseImage`, a compact image reference containing a URL and content hash.
- `TagEntityType`, an enum identifying the entity to which a tag belongs.

These classes are transport-oriented fixtures rather than persistence entities or service implementations. They provide stable shapes for deserializing API responses and constructing test data.

## Purpose and Scope

Knowledgebase Dto provides the following capabilities:

1. **Author representation**: Carries an author's identity, display-name fields, email address, and optional profile image.
2. **Image representation**: Carries an image URL and hash so tests can inspect both the location and identity of an image asset.
3. **Tag target classification**: Restricts tag ownership to devices, tickets, or knowledge articles.
4. **Jackson-compatible transport behavior**: Ignores unknown JSON properties, allowing responses to evolve without breaking these DTOs.
5. **Test fixture construction**: Lombok-generated builders and constructors support concise setup of request and response data in integration tests.

The module does not contain HTTP clients, persistence logic, validation rules, or knowledge-base business workflows.

## Architecture Overview

The module is a leaf-level DTO package. `KnowledgeBaseAuthor` composes `KnowledgeBaseImage`, while `TagEntityType` is an independent enum used wherever a knowledge-base tag must identify its owning entity type.

```mermaid
flowchart LR
    TestService["OpenFrame Test Service"] --> DtoPackage["Knowledgebase DTO Package"]
    DtoPackage --> Author["KnowledgeBaseAuthor"]
    Author --> Image["KnowledgeBaseImage"]
    DtoPackage --> EntityType["TagEntityType"]
    DtoPackage --> Jackson["Jackson JSON Mapping"]
    DtoPackage --> Lombok["Lombok Generated API"]
```

The source types are supplied by the OpenFrame OSS Library at version `7.0.11` through the `com.openframe.oss:openframe-test-service-core` artifact. The source links are maintained at the library commit represented by the provided component metadata:

- [`KnowledgeBaseAuthor.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/data/dto/knowledgebase/KnowledgeBaseAuthor.java)
- [`KnowledgeBaseImage.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/data/dto/knowledgebase/KnowledgeBaseImage.java)
- [`TagEntityType.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/data/dto/knowledgebase/TagEntityType.java)

## Data Model

### KnowledgeBaseAuthor

`KnowledgeBaseAuthor` is a mutable DTO with the following fields:

| Field | Type | Description |
|---|---|---|
| `id` | `String` | Identifier of the author. |
| `firstName` | `String` | Author's first name. |
| `lastName` | `String` | Author's last name. |
| `email` | `String` | Author's email address. |
| `image` | `KnowledgeBaseImage` | Optional profile-image metadata. |

The nested image field allows an author response to carry both identity information and presentation metadata without duplicating image fields on the author object.

### KnowledgeBaseImage

`KnowledgeBaseImage` represents image metadata:

| Field | Type | Description |
|---|---|---|
| `imageUrl` | `String` | Location from which the image can be retrieved. |
| `hash` | `String` | Content or version identifier for the image. |

The DTO does not calculate or verify the hash. It transports the value returned by the API or supplied by a test fixture.

### TagEntityType

`TagEntityType` is an enum with three allowed values:

| Value | Meaning |
|---|---|
| `DEVICE` | The tag is associated with a device. |
| `TICKET` | The tag is associated with a ticket. |
| `KNOWLEDGE_ARTICLE` | The tag is associated with a knowledge article. |

The enum provides a closed vocabulary for tag ownership and avoids using unconstrained strings in test data.

## Component Responsibilities

### Author DTO

`KnowledgeBaseAuthor` is annotated with Lombok `@Data`, `@Builder`, `@NoArgsConstructor`, and `@AllArgsConstructor`. These annotations provide accessors, mutators, equality and string methods, a no-argument constructor for mapping, an all-argument constructor, and a builder for fixture creation.

It is also annotated with Jackson `@JsonIgnoreProperties(ignoreUnknown = true)`. During deserialization, fields added by a newer server response are ignored when they are not represented by this DTO. This makes the test model tolerant of additive API changes.

### Image DTO

`KnowledgeBaseImage` follows the same Lombok and Jackson annotation strategy as the author DTO. Its independent type keeps image metadata reusable and makes the author contract explicit through composition.

### Tag Entity Type

`TagEntityType` is a plain Java enum. It has no custom serialization, conversion, or fallback value. JSON mapping therefore uses the enum names unless a surrounding mapper supplies different configuration.

## Serialization and Deserialization Flow

```mermaid
sequenceDiagram
    participant Api as "Knowledge Base API Response"
    participant Jackson as "Jackson Mapper"
    participant Author as "KnowledgeBaseAuthor"
    participant Image as "KnowledgeBaseImage"
    participant Test as "OpenFrame Test"

    Api->>Jackson: JSON author and image fields
    Jackson->>Author: Create author DTO
    Jackson->>Image: Create nested image DTO
    Jackson->>Author: Attach image metadata
    Author-->>Test: Expose mapped author data
    Test->>Jackson: Serialize fixture or request model
    Jackson-->>Test: JSON representation
```

For an author payload, Jackson maps scalar fields directly and recursively maps the nested `image` object into `KnowledgeBaseImage`. Unknown properties at the DTO level are ignored because of `@JsonIgnoreProperties(ignoreUnknown = true)`. The enum is mapped independently when a tag entity type is present in a larger test contract.

## Construction Patterns

The DTOs support three practical construction patterns:

1. **No-argument construction followed by setters**: Useful for Jackson and incremental fixture setup.
2. **All-argument construction**: Useful when every field is already available.
3. **Builder construction**: Useful in tests that need to set only the fields relevant to a scenario.

A representative builder pattern is:

```java
KnowledgeBaseImage image = KnowledgeBaseImage.builder()
    .imageUrl("https://example.invalid/avatar.png")
    .hash("image-hash")
    .build();

KnowledgeBaseAuthor author = KnowledgeBaseAuthor.builder()
    .id("author-id")
    .firstName("Ada")
    .lastName("Lovelace")
    .email("ada@example.invalid")
    .image(image)
    .build();
```

The example illustrates the generated Lombok API. The DTO itself does not enforce URL syntax, email syntax, required fields, or hash format.

## Integration Boundaries

Knowledgebase Dto sits at the boundary between test scenarios and serialized API data:

- **Upstream library**: The classes come from `com.openframe.oss:openframe-test-service-core`, version `7.0.11`.
- **Runtime consumer**: The repository runs the OpenFrame test service that assembles these types into integration-test requests and response assertions.
- **Serialization boundary**: Jackson maps JSON fields to the DTO properties and maps nested image data.
- **Test boundary**: Knowledge-base test scenarios can use the DTOs as fixtures and typed assertions. The module tree identifies `KnowledgeBaseTest` among the core tests and groups knowledge-base coverage with AI and knowledge-base tests.

No downstream repository consumer is recorded in the available ecosystem metadata. This absence is not evidence that no external consumer exists because the ecosystem snapshot has partial coverage.

## Compatibility and Evolution

When extending these DTOs:

- Prefer additive fields for response compatibility.
- Preserve the existing Java property names because Jackson maps them directly by default.
- Keep `@JsonIgnoreProperties(ignoreUnknown = true)` unless strict response validation is an explicit requirement.
- Add enum values only when the API and test scenarios support the new entity category. Existing consumers may assume the current closed set.
- Avoid embedding business rules in these classes; validation and workflow behavior belong to the service or test layer.
- Keep image metadata separate from author identity unless the response contract explicitly changes.

The current types are intentionally permissive: nullable strings and a nullable nested image are accepted by the Java model, and no field-level validation annotations are present.

## Operational Summary

Knowledgebase Dto is a compact contract layer with no independent process, configuration, persistence, or deployment concerns. Its behavior is determined by:

- Java bean conventions generated by Lombok.
- Jackson's default property and enum mapping.
- The response shapes produced by the OpenFrame APIs exercised by the test service.
- The version of `openframe-test-service-core` included by the OpenFrame OSS Library.

Changes to these classes should be evaluated against knowledge-base response fixtures and any integration tests that serialize or deserialize authors, images, or tag entity types.
