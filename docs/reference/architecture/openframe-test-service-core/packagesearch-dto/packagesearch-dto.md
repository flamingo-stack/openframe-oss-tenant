# Packagesearch Dto

The Packagesearch Dto module defines the test-facing data-transfer object used to represent one package-search result in the OpenFrame test service. Its core type, `PackageSearchEdge`, models the edge of a cursor-based package-search connection: it pairs a package result with the cursor required to request subsequent pages.

The implementation is supplied by the OpenFrame OSS Library and consumed by the OpenFrame test service. The module is intentionally small, but it is an important boundary object for validating package search, package details, package-manager-specific behavior, and pagination.

## Module Scope

Packagesearch Dto contains one core component:

| Component | Responsibility |
| --- | --- |
| `PackageSearchEdge` | Carries a `PackageSearchItem` node and its pagination cursor. |

The surrounding package-search DTO family also includes `PackageSearchItem`, `PackageSearchConnection`, `PackageDetails`, and `PackageVersion`. Those types are defined in the same library package and are used by the test API layer around the edge object. Only `PackageSearchEdge` is part of the supplied core-component set for this module.

## Source and Ownership

`PackageSearchEdge` is defined in the OpenFrame OSS Library at [`PackageSearchEdge.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/data/dto/packagesearch/PackageSearchEdge.java).

The tenant repository consumes the library's test-service artifact at version `7.0.11`. The class belongs to the Java package `com.openframe.test.data.dto.packagesearch`.

## Architecture Overview

Packagesearch Dto sits between the package-search response produced by the test API client and feature tests that inspect results. The edge is not responsible for querying package managers, validating search parameters, or applying pagination. It is a serialization-friendly value object that preserves the two pieces of information needed to interpret one connection entry.

```mermaid
flowchart LR
    ApiResponse["Package Search API Response"] --> Connection["PackageSearchConnection"]
    Connection --> Edge["PackageSearchEdge"]
    Edge --> Item["PackageSearchItem"]
    Edge --> Cursor["Pagination Cursor"]
    Connection --> PageInfo["PageInfo"]
    Connection --> Tests["Package Search Feature Tests"]
```

## PackageSearchEdge

The class is a Lombok-backed Java DTO:

```java
@Data
@Builder
@NoArgsConstructor
@AllArgsConstructor
@JsonIgnoreProperties(ignoreUnknown = true)
public class PackageSearchEdge {
    private PackageSearchItem node;
    private String cursor;
}
```

### Fields

| Field | Type | Meaning |
| --- | --- | --- |
| `node` | `PackageSearchItem` | The package-search result represented by this edge. The item contains package identity and package-manager-specific metadata such as name, version, package type, install command, and manager. |
| `cursor` | `String` | The opaque position associated with this result. A connection can expose the last edge cursor through `PageInfo.endCursor`, allowing a later request to continue with an `after` value. |

The DTO does not impose validation or transformation on either field. In particular, cursor interpretation belongs to the API and pagination layers, while package identity and package-manager semantics belong to `PackageSearchItem` and the package-search service.

## Generated Behavior

The annotations provide the following behavior:

- `@Data` generates accessors, mutators, `equals`, `hashCode`, and `toString`.
- `@Builder` supports fluent construction in tests and fixtures.
- `@NoArgsConstructor` supports Jackson-style deserialization and framework instantiation.
- `@AllArgsConstructor` supports concise construction when both fields are known.
- `@JsonIgnoreProperties(ignoreUnknown = true)` allows responses to evolve with additional fields without breaking deserialization of this DTO.

There is no custom method, validation rule, cursor decoder, or package-manager logic in `PackageSearchEdge`.

## Relationship to the Package-Search Connection

`PackageSearchConnection` owns a list of edges, page information, and a filtered result count. It derives its node list by mapping each edge to `PackageSearchEdge.getNode()`. It also derives package identifiers from those nodes.

```mermaid
flowchart TD
    Connection["PackageSearchConnection"] --> Edges["List of PackageSearchEdge"]
    Edges --> Node["PackageSearchEdge.node"]
    Node --> Item["PackageSearchItem"]
    Edges --> EdgeCursor["PackageSearchEdge.cursor"]
    Connection --> FilteredCount["filteredCount"]
    Connection --> PageInfo["PageInfo"]
    PageInfo --> EndCursor["endCursor"]
```

This arrangement preserves both views needed by callers:

1. **Domain view:** `connection.nodes()` returns package items for assertions about IDs, versions, install commands, and package-manager metadata.
2. **Traversal view:** `edge.cursor` and `pageInfo.endCursor` preserve the position needed for forward pagination.

## Data Flow

A typical package-search test uses the DTO family as follows:

```mermaid
sequenceDiagram
    participant Test as Package Search Test
    participant Api as Package Search API Client
    participant Service as Package Search Service
    participant Conn as PackageSearchConnection
    participant Edge as PackageSearchEdge

    Test->>Api: Search by manager, term, page size, and cursor
    Api->>Service: Execute package search
    Service-->>Api: Serialized connection response
    Api->>Conn: Deserialize edges and page information
    Conn->>Edge: Store each node and cursor
    Conn-->>Test: Expose nodes, IDs, count, and page metadata
    Test->>Api: Request next page with pageInfo.endCursor
```

The edge cursor is therefore part of the round-trip pagination contract. The test client does not need to understand the cursor's internal encoding; it only needs to pass the server-provided value back as the next request's `after` argument.

## Package-Manager Semantics Exposed Through the Node

Although `PackageSearchEdge` itself is manager-neutral, its `node` can represent results from different package managers. The test suite uses the node fields to verify manager-specific contracts, including:

- Homebrew results with `BREW` as the package manager and `FORMULA` or `CASK` as the package type.
- Winget results with publisher information and an exact-ID install command.
- Chocolatey behavior when the manager is disabled, which is surfaced as a validation error before a usable connection is returned.
- Install commands and versions that remain consistent between search results and package-details responses.

These semantics belong to the package-search API and service, not to the edge DTO. The edge simply ensures that each result remains paired with its traversal cursor.

## Pagination Contract

The package-search tests verify the following edge-related behavior:

1. A full page contains one edge per returned package result.
2. `PageInfo.endCursor` equals the cursor of the final edge on the page.
3. Passing that end cursor as the next request's `after` value returns the following page.
4. The combined results from consecutive pages preserve order without skipped or repeated `(id, packageType)` pairs.
5. A server-side page-size cap can limit the number of returned edges while `hasNextPage` remains true.
6. `filteredCount` describes the matching result set independently of the requested page.

```mermaid
flowchart TD
    First["First Search Page"] --> LastEdge["Last PackageSearchEdge"]
    LastEdge --> EndCursor["PageInfo.endCursor"]
    EndCursor --> NextRequest["Next Search Request after cursor"]
    NextRequest --> Second["Next Search Page"]
    First --> Ordered["Preserve result order"]
    Second --> Ordered
```

## Serialization and Compatibility

`PackageSearchEdge` is designed for JSON response mapping. The expected serialized shape is conceptually equivalent to:

```json
{
  "node": {
    "id": "example.package",
    "name": "Example Package"
  },
  "cursor": "opaque-page-position"
}
```

The example illustrates the edge structure only; the actual node contains the fields supplied by `PackageSearchItem`, and cursor values must be treated as opaque. Unknown JSON properties are ignored by the DTO, which helps tests remain compatible when the response schema gains unrelated fields.

## Construction Patterns

The generated constructors and builder support several fixture styles:

```java
PackageSearchEdge edge = PackageSearchEdge.builder()
        .node(item)
        .cursor(cursor)
        .build();
```

For deserialized API responses, callers generally consume the generated getters:

```java
String cursor = edge.getCursor();
PackageSearchItem item = edge.getNode();
```

The class should remain a passive DTO. Pagination, validation, package lookup, and error handling should be implemented by the corresponding API or service components rather than added to this type.

## Consumers and Verification Coverage

The package-search DTO family is used by the OpenFrame test service's package-search API models and by `PackageSearchTest`. The feature coverage exercises search results, package details, manager-specific fields, strict Homebrew package types, forward pagination, page-size limits, and not-found or validation cases.

Because the supplied module contains only the edge type, changes to its field names or JSON behavior can affect:

- Connection deserialization.
- `PackageSearchConnection.nodes()` and `ids()` derivation.
- Assertions that compare the final edge cursor with `PageInfo.endCursor`.
- Pagination requests that pass the cursor into the next search.

When modifying this DTO, preserve the `node` and `cursor` property names unless the corresponding API contract, connection mapping, and package-search tests are updated together.

## Design Summary

Packagesearch Dto provides a deliberately thin representation of a cursor-based package-search edge. Its responsibilities are limited to:

- Holding one `PackageSearchItem` result.
- Holding the result's opaque pagination cursor.
- Supporting JSON deserialization and test-fixture construction.
- Remaining tolerant of additional response properties.

The surrounding package-search components interpret the node and cursor to provide package details and pagination behavior. Keeping those concerns outside `PackageSearchEdge` makes the DTO reusable across package managers and keeps the test contract focused on the shape of the API response.
