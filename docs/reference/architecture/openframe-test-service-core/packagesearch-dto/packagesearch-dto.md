# Packagesearch Dto

The Packagesearch Dto module defines the test-service data-transfer object used to represent one package-search result edge. Its sole component, `PackageSearchEdge`, combines a package-search item with the cursor required to continue traversing a paginated result set.

The implementation belongs to the OpenFrame OSS Library test-service artifact and is consumed by the repository's OpenFrame test service. The source is maintained in the upstream library at [PackageSearchEdge.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/data/dto/packagesearch/PackageSearchEdge.java).

## Module Scope

Packagesearch Dto is a deliberately small contract module. It does not perform package discovery, query execution, persistence, pagination, or API transport. Instead, it provides the object shape that test code can use when decoding or constructing a package-search edge.

```mermaid
flowchart LR
    SearchOperation["Package Search Operation"] --> Edge["PackageSearchEdge"]
    Edge --> Item["PackageSearchItem"]
    Edge --> Cursor["Pagination Cursor"]
    Edge --> Consumer["OpenFrame Test Service"]
```

## PackageSearchEdge

`PackageSearchEdge` is a Java DTO in the `com.openframe.test.data.dto.packagesearch` package. It has two properties:

| Property | Type | Purpose |
|---|---|---|
| `node` | `PackageSearchItem` | Holds the package-search result represented by the edge. The item type is referenced by this class but its implementation is not included in the supplied component set. |
| `cursor` | `String` | Carries the opaque position marker used to continue pagination or identify the edge's position in a result connection. |

The class is annotated with Lombok and Jackson metadata:

- `@Data` generates getters, setters, `equals`, `hashCode`, and `toString`.
- `@Builder` enables fluent construction in tests and fixtures.
- `@NoArgsConstructor` supplies a no-argument constructor for deserialization and framework use.
- `@AllArgsConstructor` supplies a constructor accepting both fields.
- `@JsonIgnoreProperties(ignoreUnknown = true)` allows JSON payloads to contain fields that this DTO does not model without failing deserialization.

## Class Structure

```mermaid
classDiagram
    class PackageSearchEdge {
        +PackageSearchItem node
        +String cursor
        +PackageSearchEdge()
        +PackageSearchEdge(PackageSearchItem node, String cursor)
        +PackageSearchEdgeBuilder builder()
    }

    class PackageSearchItem {
        <<referenced type>>
    }

    PackageSearchEdge --> PackageSearchItem : contains node
```

The generated methods shown in the diagram are supplied by Lombok rather than written explicitly in the source file. The exact members of `PackageSearchItem` are outside the supplied Packagesearch Dto component and should be documented with the component that defines that type.

## Serialization And Deserialization

Jackson can deserialize a package-search edge into the DTO using the no-argument constructor and generated setters. Unknown JSON properties are ignored, which makes the DTO tolerant of response evolution.

```mermaid
sequenceDiagram
    participant Test as Test Service
    participant Jackson as Jackson Mapper
    participant Edge as PackageSearchEdge
    participant Item as PackageSearchItem

    Test->>Jackson: Read package-search edge JSON
    Jackson->>Edge: Create edge with no-argument constructor
    Jackson->>Item: Deserialize the node payload
    Jackson->>Edge: Set node and cursor
    Edge-->>Test: Return populated DTO
```

A representative payload shape is:

```json
{
  "node": {
    "name": "example-package"
  },
  "cursor": "opaque-page-position"
}
```

The fields inside `node` are illustrative because the supplied component does not define `PackageSearchItem`. Consumers should follow the actual schema returned by the package-search contract rather than assume the example fields are exhaustive.

## Construction Patterns

The Lombok builder supports readable fixture construction without requiring callers to know the generated all-arguments constructor signature.

```java
PackageSearchEdge edge = PackageSearchEdge.builder()
    .node(packageSearchItem)
    .cursor("opaque-page-position")
    .build();
```

The generated all-arguments constructor is also available:

```java
PackageSearchEdge edge = new PackageSearchEdge(packageSearchItem, "opaque-page-position");
```

For deserialization-oriented code, the no-argument constructor and generated setters are available through `@NoArgsConstructor` and `@Data`.

## Package Search Result Flow

The DTO represents an edge rather than an entire connection. A package-search response can therefore contain multiple instances, each pairing one result node with its cursor.

```mermaid
flowchart TD
    Request["Package Search Request"] --> Service["Package Search Test Flow"]
    Service --> Response["Search Response"]
    Response --> EdgeList["List of PackageSearchEdge"]
    EdgeList --> EdgeNode["PackageSearchEdge.node"]
    EdgeList --> EdgeCursor["PackageSearchEdge.cursor"]
    EdgeCursor --> NextRequest["Next Page Request"]
    EdgeNode --> Assertions["Test Assertions"]
```

The DTO itself does not decide when to request the next page. It only exposes the cursor needed by the surrounding package-search flow.

## Compatibility Characteristics

`PackageSearchEdge` has several characteristics that make it suitable for integration and end-to-end test data:

1. **Schema tolerance:** unknown JSON properties are ignored during deserialization.
2. **Simple edge semantics:** one node and one cursor make the pagination boundary explicit.
3. **Fixture-friendly construction:** the builder and all-arguments constructor support concise test setup.
4. **Framework compatibility:** the no-argument constructor supports object mappers and reflective frameworks.
5. **Value-style behavior:** Lombok-generated equality and string methods simplify assertions and diagnostics.

## Boundaries And Responsibilities

| Concern | Responsibility of Packagesearch Dto |
|---|---|
| Package-search query execution | None |
| Package result representation | Holds the referenced `PackageSearchItem` |
| Pagination state | Carries the `cursor` string |
| JSON mapping | Provides Jackson-compatible metadata and constructors |
| Validation | No validation annotations or business rules are declared |
| Persistence | None |
| Transport or controller behavior | None |

Because the class declares no validation constraints, nullability and cursor format are enforced, if at all, by the package-search service or test assertions that use this DTO.

## Operational Considerations

- Treat `cursor` as opaque. The DTO stores it but does not parse, normalize, or generate it.
- Keep `PackageSearchItem` compatible with the JSON shape expected by the package-search response.
- When the upstream response adds fields to the edge, deserialization remains tolerant because unknown properties are ignored.
- When changing the meaning or type of `node` or `cursor`, update the package-search contract and its tests together.
- Use the upstream source link above for the authoritative implementation because this component is supplied by the pinned OpenFrame OSS Library artifact.

## Summary

Packagesearch Dto provides the minimal pagination-edge contract for package-search test flows. `PackageSearchEdge` wraps a `PackageSearchItem` in `node` and associates it with a `String` cursor. Lombok supplies the standard Java API, while Jackson configuration makes the DTO suitable for tolerant JSON deserialization. All query, pagination, validation, and business behavior remains outside this module.
