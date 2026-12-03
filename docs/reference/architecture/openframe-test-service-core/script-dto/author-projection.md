# Author Projection

## Overview

The Author Projection module defines the compact author representation embedded in script-related data. It is implemented by `ScriptAuthor` in the OpenFrame OSS Library's test-service data-transfer layer and is consumed at runtime by this repository's OpenFrame test service.

The projection represents the user who created a script without exposing the complete user record. It contains the identifiers and display/contact fields selected for the script response, plus an optional nested image object.

[View the `ScriptAuthor` source in OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/data/dto/script/ScriptAuthor.java)

## Module Position

Author Projection is a child of the script DTO area in `openframe-test-service-core`. It is a data-contract module rather than a service, controller, repository, or persistence component.

```mermaid
flowchart TD
    ScriptDtoArea["Script DTO Area"] --> AuthorProjection["Author Projection"]
    AuthorProjection --> ScriptAuthor["ScriptAuthor DTO"]
    ScriptAuthor --> ScriptResponse["Script-related response data"]
    ScriptResponse --> TestService["OpenFrame test service"]
```

The implementation comes from the `com.openframe.oss:openframe-test-service-core` library. The tenant service assembles and runs this library as part of its test-service application; the projection itself does not create a separate process or endpoint.

## Responsibilities

Author Projection has four responsibilities:

- Define the stable shape of a script author embedded in script data.
- Keep only the author fields selected for script-facing data.
- Support Java object construction through Lombok-generated constructors, a builder, accessors, and value-style methods.
- Tolerate additional JSON properties during deserialization so the contract can receive a larger author payload without failing solely because of unknown fields.

It deliberately does not perform authorization, user lookup, persistence, validation, image processing, or business-rule evaluation.

## Architecture

The module consists of one top-level DTO and one nested DTO:

```mermaid
classDiagram
    class ScriptAuthor {
        +String id
        +String firstName
        +String lastName
        +String email
        +Image image
    }

    class Image {
        +String imageUrl
        +String hash
    }

    ScriptAuthor "1" *-- "0..1" Image : contains
```

`ScriptAuthor` is annotated with `JsonIgnoreProperties(ignoreUnknown = true)`. Its nested `Image` class has the same compatibility behavior. The nested type models image metadata belonging to the author projection and is not a standalone image service abstraction.

## Data Contract

### ScriptAuthor Fields

| Field | Type | Meaning |
| --- | --- | --- |
| `id` | `String` | Identifier of the authoring user. |
| `firstName` | `String` | Author's first name. |
| `lastName` | `String` | Author's last name. |
| `email` | `String` | Author's email address. |
| `image` | `Image` | Optional author image metadata. |

### Image Fields

| Field | Type | Meaning |
| --- | --- | --- |
| `imageUrl` | `String` | Location or reference for the author's image. |
| `hash` | `String` | Hash associated with the image representation. |

All fields are reference types and the class does not declare field-level validation constraints. Callers should therefore treat fields as potentially absent unless the enclosing response contract establishes stronger guarantees.

## Data Flow

The projection is intended to be populated as part of script data selection and then serialized with the surrounding script DTO. The class does not fetch the user or image; those values must be supplied by the producer of the enclosing data.

```mermaid
flowchart LR
    AuthorRecord["Author data selected for a script"] --> Populate["Populate ScriptAuthor"]
    Populate --> ImageData["Populate optional Image"]
    ImageData --> Serialize["Serialize with script data"]
    Serialize --> Consumer["Script-data consumer"]
    Consumer --> Deserialize["Deserialize ScriptAuthor"]
    Deserialize --> Ignore["Ignore unknown properties"]
```

The compatibility boundary is the JSON representation. Unknown properties are ignored when Jackson deserializes either `ScriptAuthor` or `Image`, while the declared fields remain available to the consumer.

## Construction and Serialization Behavior

Lombok annotations on both classes generate the following practical capabilities:

- `@NoArgsConstructor` provides a no-argument constructor for serialization frameworks and framework-driven object creation.
- `@AllArgsConstructor` provides full-field construction.
- `@Builder` supports explicit, readable object construction.
- `@Data` generates accessors and common object methods such as equality, hash code, and string conversion.
- `@JsonIgnoreProperties(ignoreUnknown = true)` allows deserialization to ignore fields not represented by this projection.

The source does not specify custom JSON property names, inclusion rules, converters, or null handling. Consequently, the declared Java field names are the expected JSON property names under the application's normal Jackson configuration.

## Interaction With Script Data

The class-level documentation describes the projection as the creating user of a script, corresponding to an `author: User` field, reduced to the fields selected by the scripts table. This establishes the module's boundary:

1. A script-facing data producer obtains or selects author information.
2. The selected values are represented as `ScriptAuthor`.
3. The optional image values are represented as `ScriptAuthor.Image`.
4. The enclosing script DTO carries the projection to the test-service response or another data consumer.

No direct relationship to a user repository, GraphQL resolver, REST controller, or persistence document is declared in the provided component. Those integrations belong to the surrounding script DTO and service modules.

## Compatibility Considerations

### Additive Changes

Adding a new property can be made compatible with existing consumers when producers and consumers continue to honor the unknown-property tolerance and when the enclosing contract permits the additional field.

### Renaming or Removing Fields

Renaming or removing `id`, `firstName`, `lastName`, `email`, `image`, `imageUrl`, or `hash` can break consumers that rely on the current serialized property names. Such changes should be coordinated with the enclosing script response contract and its consumers.

### Null and Missing Values

The DTO does not enforce required fields. Consumers should distinguish between:

- A missing property, which may result in an unset field during deserialization.
- An explicit JSON null, which may also result in a null Java reference.
- An empty string, which remains a supplied string value.

The correct interpretation is determined by the enclosing API contract and its producer.

## Operational Scope

Author Projection has no independent runtime configuration, scheduled work, network connection, or datastore. Its runtime footprint is limited to object construction and JSON mapping performed by the surrounding OpenFrame test service.

The service-level dependency is the library artifact that provides this DTO:

- Artifact: `com.openframe.oss:openframe-test-service-core`
- Consuming application context: OpenFrame test service in OpenFrame OSS Tenant
- Source repository: OpenFrame OSS Library

## Maintenance Guidance

When changing this module:

1. Preserve the serialized field names unless a coordinated contract migration is intended.
2. Keep unknown-property behavior aligned between `ScriptAuthor` and `Image` unless compatibility requirements change.
3. Update the surrounding script DTO contract when the projection changes.
4. Check consumers that render author identity or image metadata.
5. Verify serialization and deserialization for complete, partial, null, and extended payloads.

## Summary

Author Projection is a small, compatibility-oriented DTO module. `ScriptAuthor` reduces a script's creating user to identity, display, contact, and optional image metadata. Its nested `Image` type keeps image details close to the author contract. Lombok supplies construction and accessor mechanics, while Jackson annotations make both types tolerant of additional input properties. All service behavior, user retrieval, persistence, and transport concerns remain outside this module.
