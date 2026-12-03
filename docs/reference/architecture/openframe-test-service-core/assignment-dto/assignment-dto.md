# Assignment Dto

The Assignment Dto module defines the Java transport objects used by the OpenFrame test service to deserialize and move assignment data returned by the assignment GraphQL contract. It belongs to the `openframe-test-service-core` artifact in the OpenFrame OSS Library and is consumed at runtime by this repository's `openframe/services/openframe-test` service.

The module contains two focused DTOs:

- `AssignmentTarget` describes the assignable object referenced by an assignment.
- `ItemAssignmentEdge` represents one item in a cursor-based assignment connection.

The DTOs use Lombok to provide boilerplate accessors and constructors, Jackson annotations for JSON compatibility, and tolerant deserialization so additional server fields do not break the test service.

## Module Context

The Assignment Dto module is supplied by the pinned OpenFrame OSS Library dependency `com.openframe.oss:openframe-test-service-core:7.0.11`. Its source is maintained in the library repository rather than in this repository:

- [AssignmentTarget source](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/data/dto/assignment/AssignmentTarget.java)
- [ItemAssignmentEdge source](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/data/dto/assignment/ItemAssignmentEdge.java)

The module is a data-contract layer, not a service or persistence layer. It does not issue requests, perform validation, resolve assignments, or mutate assignment state.

## Architecture Overview

Assignment data is modeled as a connection edge containing a node and a cursor. The node identifies the assigned target using a GraphQL `__typename` discriminator and fields appropriate to the target type.

```mermaid
flowchart LR
    GraphQL["Assignment GraphQL response"] --> Edge["ItemAssignmentEdge"]
    Edge --> Node["ItemAssignment node"]
    Node --> Target["AssignmentTarget"]
    Edge --> Cursor["Cursor string"]
    Target --> Type["__typename discriminator"]
    Target --> Identity["Target identity and display fields"]
```

The `ItemAssignment` type referenced by `ItemAssignmentEdge.node` is not defined in the supplied core components. This documentation therefore treats it as the surrounding assignment contract's node type and does not infer its fields or behavior.

## Core Components

### Assignment Target

`AssignmentTarget` is a Jackson-compatible representation of the assignable target referenced by an assignment. It is intentionally broad because the target may represent different GraphQL types. The `typename` property receives the GraphQL `__typename` value and can be used by callers to interpret the remaining optional fields.

The class is annotated with `@JsonIgnoreProperties(ignoreUnknown = true)`, which allows the service to accept target payloads containing fields introduced by the server or belonging to another target subtype. Lombok annotations provide a builder, no-argument and all-argument constructors, getters, setters, `equals`, `hashCode`, and `toString`.

#### Assignment Target Fields

| Java field | JSON name | Type | Role |
| --- | --- | --- | --- |
| `typename` | `__typename` | `String` | GraphQL runtime type discriminator for the target. |
| `id` | `id` | `String` | Identifier of the target object. |
| `ticketNumber` | `ticketNumber` | `Integer` | Ticket number when the target is ticket-shaped. |
| `title` | `title` | `String` | Human-readable title when supplied by the target. |
| `statusKind` | `statusKind` | `String` | Status classification when supplied by the target. |
| `name` | `name` | `String` | Display or resource name when supplied by the target. |
| `machineId` | `machineId` | `String` | Machine identifier when the target represents a device or machine. |
| `hostname` | `hostname` | `String` | Hostname associated with a machine target. |

The source comment notes that a ticket target in this assignment contract is the trimmed `assignment.graphqls` ticket type, not the AI-agent ticket type. Consumers should use `__typename` and only read fields applicable to that target shape.

### Item Assignment Edge

`ItemAssignmentEdge` models one entry in an assignment connection. It contains an `ItemAssignment node` and a `String cursor`. The node carries the assignment-specific data, while the cursor supports traversal through a paginated GraphQL result.

Like `AssignmentTarget`, the class uses `@JsonIgnoreProperties(ignoreUnknown = true)` and Lombok's data, builder, and constructor annotations. The DTO does not itself implement pagination or fetch additional pages; it only preserves the edge data returned by the API.

#### Item Assignment Edge Fields

| Java field | Type | Role |
| --- | --- | --- |
| `node` | `ItemAssignment` | Assignment record represented by this edge. The definition is outside the supplied component set. |
| `cursor` | `String` | Opaque pagination cursor associated with the edge. |

## Data Flow

The expected data flow is a read-only transformation from a GraphQL response into Java DTO instances used by test-service flows.

```mermaid
sequenceDiagram
    participant API as "Assignment GraphQL API"
    participant Jackson as "Jackson mapper"
    participant Edge as "ItemAssignmentEdge"
    participant Consumer as "Test service consumer"

    API->>Jackson: Return assignment connection payload
    Jackson->>Edge: Deserialize node and cursor
    Jackson->>Edge: Map target __typename to typename
    Edge->>Consumer: Expose assignment edge data
    Consumer->>Consumer: Interpret target fields by typename
```

Unknown JSON properties are ignored during deserialization. This makes the DTO boundary resilient to additive API changes, but it also means that fields not represented by the DTO are intentionally unavailable to consumers.

## Serialization And Deserialization Contract

- Jackson maps the JSON property `__typename` to the Java field `typename` through `@JsonProperty("__typename")`.
- All other declared fields use their Java names as JSON property names.
- Both DTOs accept missing fields because their fields are reference types and no required-field validation is declared.
- Both DTOs ignore unknown properties through `@JsonIgnoreProperties(ignoreUnknown = true)`.
- Lombok-generated setters make the objects mutable after deserialization.
- Lombok-generated builders support programmatic construction in tests and fixtures.

## Usage Considerations

### Type-Aware Field Access

`AssignmentTarget` is a polymorphic, flattened DTO rather than a sealed hierarchy. Consumers should inspect `typename` before relying on fields such as `ticketNumber`, `machineId`, or `hostname`. A null field generally indicates that the field was not present for the returned target shape, not necessarily that deserialization failed.

### Cursor Handling

Treat `cursor` as opaque. The DTO preserves it for connection pagination, but callers should not parse or construct cursor values unless the surrounding GraphQL client contract explicitly requires that behavior.

### Compatibility Boundary

Because unknown properties are ignored, the DTO is compatible with richer server responses. Conversely, adding a server field does not make that field available in Java until the DTO is updated. Changes to the assignment GraphQL contract should therefore be reviewed together with the DTO fields and assignment-related test flows.

## Scope And Limitations

The supplied components establish the shape of assignment target and edge data only. They do not define:

- The `ItemAssignment` node implementation.
- GraphQL query documents or mutation behavior.
- Assignment creation, update, or deletion operations.
- Pagination orchestration.
- Target-type validation or business rules.
- Persistence mappings.

Those concerns belong to the surrounding test-service and API contract components in the OpenFrame OSS Library.

## Summary

Assignment Dto provides a small, tolerant contract layer for assignment test data. `ItemAssignmentEdge` preserves connection structure and pagination metadata, while `AssignmentTarget` provides a flexible target projection keyed by GraphQL `__typename`. Together they allow the OpenFrame test service to consume assignment responses without coupling the DTO layer to target-specific behavior.
