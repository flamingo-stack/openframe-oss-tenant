# Assignment Dto

## Purpose

The Assignment Dto module defines the data-transfer objects used by the OpenFrame test service to read assignment results from GraphQL responses. It models both sides of an assignment connection:

- `AssignmentTarget` represents the assignable object referenced by an assignment.
- `ItemAssignmentEdge` represents one edge in a cursor-based assignment collection.

The module is supplied by the OpenFrame OSS Library artifact `com.openframe.oss:openframe-test-service-core` and is executed by this repository's `openframe/services/openframe-test` service. The source files are maintained in the upstream library rather than in this repository.

## Module Scope

The Assignment Dto module is intentionally small. It contains two Jackson-compatible Java DTOs in the `com.openframe.test.data.dto.assignment` package:

| Component | Responsibility |
| --- | --- |
| `AssignmentTarget` | Carries the polymorphic target data for an assignment, including GraphQL type information and target-specific identity or display fields. |
| `ItemAssignmentEdge` | Carries one assignment node together with its pagination cursor. |

Both DTOs use Lombok to provide boilerplate methods and constructors, and both ignore unknown JSON properties so that additive API fields do not break deserialization.

## Architecture Overview

The module sits at the boundary between GraphQL responses and test-service assertions. A GraphQL assignment connection supplies an edge, the edge contains an assignment node, and the node refers to an assignable target. The target's `__typename` identifies which target shape is represented while the remaining fields provide values applicable to that target.

```mermaid
flowchart LR
    ApiResponse["GraphQL Assignment Response"] --> Edge["ItemAssignmentEdge"]
    Edge --> Node["ItemAssignment node"]
    Node --> Target["AssignmentTarget"]
    Edge --> Cursor["Pagination cursor"]
    Target --> Type["GraphQL __typename"]
    Target --> Identity["Target identity and display fields"]
```

## Assignment Target

`AssignmentTarget` is a polymorphic projection of the object an assignment points to. Its class-level comment establishes that the target is identified by GraphQL `__typename`; in the assignment schema, a `Ticket` target is the trimmed assignment GraphQL type and is distinct from the AI-agent ticket type.

### Fields

| Java field | Serialized field | Meaning |
| --- | --- | --- |
| `typename` | `__typename` | GraphQL runtime type name for the target. The explicit `@JsonProperty` mapping preserves the GraphQL naming convention. |
| `id` | `id` | Stable identifier of the target object. |
| `ticketNumber` | `ticketNumber` | Ticket number when the target is ticket-related. |
| `title` | `title` | Human-readable title when supplied by the target type. |
| `statusKind` | `statusKind` | Status classification for target types that expose a status. |
| `name` | `name` | Display name for target types that use a named resource. |
| `machineId` | `machineId` | Machine identifier when the target refers to a device or machine. |
| `hostname` | `hostname` | Hostname when the target refers to a machine. |

The fields are deliberately nullable reference types, allowing one DTO to represent several target variants without requiring separate Java classes for every GraphQL target type. Consumers should use `typename` before interpreting target-specific fields.

### Serialization Behavior

`AssignmentTarget` uses the following Jackson and Lombok behavior:

- `@JsonProperty("__typename")` maps the Java-friendly `typename` field to GraphQL's double-underscore field.
- `@JsonIgnoreProperties(ignoreUnknown = true)` allows the response to contain fields not modeled by this DTO.
- `@Data` supplies accessors, `equals`, `hashCode`, and `toString`.
- `@Builder`, `@NoArgsConstructor`, and `@AllArgsConstructor` support test fixture construction and Jackson deserialization.

## Item Assignment Edge

`ItemAssignmentEdge` models one item in a GraphQL connection. It contains an `ItemAssignment` node and a cursor string. The `ItemAssignment` type is referenced by the DTO but is not one of the supplied core components for this module, so its internal shape is outside the documented scope here.

| Java field | Responsibility |
| --- | --- |
| `node` | The assignment payload represented by `ItemAssignment`. |
| `cursor` | The opaque cursor used to identify the edge during pagination. |

Like `AssignmentTarget`, the edge uses `@JsonIgnoreProperties(ignoreUnknown = true)` and Lombok's data, builder, and constructor annotations. This makes it suitable for deserializing connection responses while keeping pagination metadata alongside the assignment payload.

## Data Flow

The normal data flow is a deserialize-and-inspect sequence. The test service receives a GraphQL connection response, Jackson creates an `ItemAssignmentEdge`, and the nested assignment data can be inspected through its node and target values.

```mermaid
sequenceDiagram
    participant TestService as "OpenFrame Test Service"
    participant GraphQL as "GraphQL API"
    participant Jackson as "Jackson Deserializer"
    participant Edge as "ItemAssignmentEdge"
    participant Target as "AssignmentTarget"

    TestService->>GraphQL: Request assignment connection
    GraphQL-->>TestService: Return edge with node and cursor
    TestService->>Jackson: Deserialize response
    Jackson->>Edge: Create edge DTO
    Jackson->>Target: Map target fields and __typename
    Edge-->>TestService: Expose assignment node and cursor
    Target-->>TestService: Expose target identity and type
```

## Polymorphic Target Handling

The target DTO uses a discriminator-style field rather than Java inheritance. A consumer should first inspect `typename`, then read the fields relevant to that target type. This keeps the wire representation aligned with GraphQL while allowing the test service to tolerate fields added by the API.

```mermaid
flowchart TD
    Start["Read AssignmentTarget"] --> TypeCheck{"Inspect __typename"}
    TypeCheck --> Ticket["Ticket target fields"]
    TypeCheck --> Device["Machine or device target fields"]
    TypeCheck --> Named["Named target fields"]
    TypeCheck --> Other["Other target fields or future type"]
    Ticket --> Common["Use id and available display fields"]
    Device --> Common
    Named --> Common
    Other --> Common
```

The diagram describes the DTO's intended inspection pattern, not a closed enumeration: the model does not declare an enum for `typename`, and unknown target types remain deserializable.

## Integration Context

The Assignment Dto module belongs to the test-service DTO layer of the OpenFrame OSS Library. It supports feature-level tests that exercise assignment behavior, while the actual service, GraphQL schema, assignment operations, and persistence implementations are outside the two supplied DTO definitions.

At runtime, the relationship is:

```mermaid
flowchart LR
    Tenant["OpenFrame OSS Tenant"] --> Service["openframe/services/openframe-test"]
    Service --> Artifact["openframe-test-service-core"]
    Artifact --> Module["Assignment Dto"]
    Module --> Responses["GraphQL assignment responses"]
```

## Compatibility And Error Tolerance

The DTOs favor forward-compatible response handling:

1. Jackson can construct each class through its no-argument constructor.
2. Unknown response fields are ignored rather than causing deserialization failure.
3. The explicit `__typename` mapping preserves GraphQL's runtime type discriminator.
4. Nullable fields allow target variants to share one representation.
5. The cursor is retained independently from the assignment payload for pagination assertions.

These properties make the DTOs appropriate for integration and end-to-end tests, where response shapes can include fields from multiple API versions or target variants.

## Source References

- [`AssignmentTarget.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/data/dto/assignment/AssignmentTarget.java)
- [`ItemAssignmentEdge.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/data/dto/assignment/ItemAssignmentEdge.java)

## Design Summary

Assignment Dto provides a compact adapter between GraphQL assignment connections and Java test code. `ItemAssignmentEdge` preserves connection structure and pagination state, while `AssignmentTarget` provides a tolerant, discriminator-based representation of the assignable object. Together they allow assignment tests to validate both relationship traversal and target-specific response data without coupling the test service to a single concrete target class.
