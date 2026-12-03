# Integrated Tools

The Integrated Tools module documents the read-only tenant tool registry exposed through the API and validated by the `IntegratedToolsTest` integration test. It verifies that a tenant can list its integrated tools, discover the available filter facets, filter by those facets and enabled state, search by name or description, and combine search with filters.

The module is implemented as a feature test in the OpenFrame test service. Its source is [IntegratedToolsTest.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/IntegratedToolsTest.java).

## Purpose and Scope

Integrated tools represent the tools registered for a tenant. The tested API is read-only: the test suite reads the registry and its derived facets, but does not create, update, or delete tools.

The module establishes these externally observable guarantees:

- The unfiltered registry is not empty for a configured tenant.
- Every tool has a globally encoded identifier, a non-empty name, and a defined enabled flag.
- Tool identifiers are unique within the returned registry.
- Type, category, and platform-category facets contain sorted, distinct, non-null values derived from the registry.
- Facet filters return exactly the tools carrying the selected value.
- Enabled and disabled filters partition the complete tool list.
- Search is case-insensitive and matches a tool name or description.
- Search and filtering are combined with AND semantics.
- Unknown facet values and unmatched searches return an empty list.
- Search input containing regular-expression metacharacters is treated literally by the server-side search behavior tested here.

## System Context

The test belongs to the `openframe-test-service-core` artifact and is tagged for SaaS, feature, and read coverage. It uses `ToolApi` as the test-facing API client and the following DTOs:

- `IntegratedTool`: the tool record returned by the registry.
- `ToolFilterInput`: optional filter criteria and the input to combined queries.
- `ToolFilters`: the three advertised facet collections.
- `RelayIds`: the helper used to decode and validate the global identifier prefix.

The test comments identify the backing API surface as the `integratedTools` and `toolFilters` GraphQL fields. The exact transport details are intentionally hidden behind `ToolApi`.

```mermaid
flowchart LR
    Test["IntegratedToolsTest"] --> Client["ToolApi"]
    Client --> Api["GraphQL API"]
    Api --> Registry["Tenant tool registry"]
    Api --> Facets["Derived tool facets"]
    Registry --> Records["IntegratedTool records"]
    Facets --> Filters["ToolFilters"]
```

## Architecture Overview

The module has three logical layers:

1. **Contract tests** invoke public `ToolApi` operations and assert behavior rather than implementation details.
2. **API DTOs** carry tool records, filter input, and facet output between the client and API.
3. **Tenant registry services** supply the read-only tool records and derive the filter facets. The implementation is outside the provided component, so this document describes only the behavior established by the test.

```mermaid
flowchart TD
    Contract["Feature contract tests"] --> Operations["ToolApi operations"]
    Operations --> ListOp["List integrated tools"]
    Operations --> FacetOp["Read tool filters"]
    Operations --> FilterOp["Filter integrated tools"]
    Operations --> SearchOp["Search integrated tools"]
    ListOp --> ToolDto["IntegratedTool DTO"]
    FacetOp --> FilterDto["ToolFilters DTO"]
    FilterOp --> FilterInput["ToolFilterInput"]
    SearchOp --> FilterInput
    ToolDto --> Assertions["Contract assertions"]
    FilterDto --> Assertions
```

## Public Operations Exercised

### List Integrated Tools

`ToolApi.getIntegratedTools()` retrieves the complete tenant registry. The test requires at least one result and validates each returned record:

- The decoded global identifier starts with `IntegratedTool:`.
- The name is not empty.
- The enabled flag is not null.
- No identifier is repeated.

The identifier assertion verifies the GraphQL relay-style identity type without requiring a particular opaque identifier value.

### Read Tool Filters

`ToolApi.getToolFilters()` returns three facet collections:

- `types`
- `categories`
- `platformCategories`

The expected values are calculated from the unfiltered tool list by removing nulls, deduplicating, and sorting in natural order. Consequently, a facet is not an independently maintained list in the tested contract; it must reflect the distinct non-null values present in the current registry.

A tenant may have an empty facet collection when no registered tool supplies a value for that facet.

### Filter by Facets

The test sends a `ToolFilterInput` containing each advertised type, category, and platform category in turn. Each response must:

1. Be non-empty.
2. Contain only tools carrying the requested value.
3. Contain exactly the matching tool identifiers from the unfiltered registry, regardless of ordering.

This checks both inclusion and exclusion behavior, preventing an implementation from returning only a subset of valid matches or unrelated records.

### Filter by Enabled State

The enabled filter is tested with both boolean values:

- `enabled=true` returns only enabled tools.
- `enabled=false` returns only disabled tools.
- The two result sizes add up to the size of the unfiltered list.

The partition assertion establishes that each tool belongs to one and only one enabled-state result for the tenant snapshot used by the test.

### Search by Name or Description

`ToolApi.searchIntegratedTools(search)` searches the tool registry using a case-insensitive query. The test selects the first registered tool, converts its name to uppercase, and requires that the original tool is still returned. Every returned result must contain the search text in either its name or its description.

The test also sends a value that cannot match and includes the literal characters `.*(`. The expected empty result verifies that those characters do not become an unintended regular-expression pattern.

### Combine Search and Filters

`ToolApi.getIntegratedTools(filter, search)` combines a filter input and a search string. The test uses a selected tool's own name and enabled state:

- Matching enabled state plus matching name includes the selected tool.
- The opposite enabled state plus the same name excludes the selected tool.

This demonstrates AND semantics across search and filter criteria.

## Data Model

The provided test observes the following `IntegratedTool` properties:

| Property | Contract observed by the test |
| --- | --- |
| `id` | Unique global identifier whose decoded value starts with `IntegratedTool:` |
| `name` | Required to be non-empty |
| `description` | Optional for matching purposes; search may match it when non-null |
| `enabled` | Required boolean state used for partitioning |
| `type` | Optional facet value; null values are omitted from `ToolFilters.types` |
| `category` | Optional facet value; null values are omitted from `ToolFilters.categories` |
| `platformCategory` | Optional facet value; null values are omitted from `ToolFilters.platformCategories` |

`ToolFilterInput` supports the facet fields and the enabled flag. `ToolFilters` exposes the distinct values used to drive facet-filter requests.

```mermaid
classDiagram
    class IntegratedTool {
        +String id
        +String name
        +String description
        +Boolean enabled
        +String type
        +String category
        +String platformCategory
    }
    class ToolFilterInput {
        +String type
        +String category
        +String platformCategory
        +Boolean enabled
    }
    class ToolFilters {
        +List~String~ types
        +List~String~ categories
        +List~String~ platformCategories
    }
    ToolFilterInput ..> IntegratedTool : selects
    ToolFilters ..> IntegratedTool : describes facets of
```

## Request and Response Flow

The normal read flow begins with a test or another client operation, passes through `ToolApi`, and reaches the GraphQL API. Filtered operations use `ToolFilterInput`; facet discovery is used to obtain valid values before exercising facet filters.

```mermaid
sequenceDiagram
    participant Test as IntegratedToolsTest
    participant Client as ToolApi
    participant Api as GraphQL API
    participant Registry as Tenant registry
    Test->>Client: Request tools or facets
    Client->>Api: Execute read operation
    Api->>Registry: Read tenant tool records
    Registry-->>Api: Tool records
    Api-->>Client: IntegratedTool or ToolFilters DTOs
    Client-->>Test: Typed result
    Test->>Test: Validate contract and relationships
```

For a filtered request, the API applies all supplied criteria before returning results:

```mermaid
flowchart TD
    Start["Tool query"] --> Search["Apply name or description search"]
    Search --> Facet["Apply type, category, or platform facet"]
    Facet --> Enabled["Apply enabled state"]
    Enabled --> Results["Return matching integrated tools"]
    Results --> Empty["Empty list when no record matches"]
```

The flow expresses the observed AND behavior. The test does not prescribe the internal order in which the server evaluates predicates.

## Facet Derivation Rules

The expected facet algorithm used by the test is equivalent to:

```java
List<String> distinctSortedValues(List<IntegratedTool> tools, Function<IntegratedTool, String> field) {
    return tools.stream()
            .map(field)
            .filter(Objects::nonNull)
            .distinct()
            .sorted()
            .toList();
}
```

This example documents the assertion model, not a required server implementation. A compliant implementation may derive facets differently internally as long as it produces the same values and ordering.

The facet consistency relationship is:

```mermaid
flowchart LR
    Tools["Unfiltered tool list"] --> Types["Distinct non-null types"]
    Tools --> Categories["Distinct non-null categories"]
    Tools --> Platforms["Distinct non-null platform categories"]
    Types --> SortTypes["Sort ascending"]
    Categories --> SortCategories["Sort ascending"]
    Platforms --> SortPlatforms["Sort ascending"]
    SortTypes --> TypeFacet["ToolFilters.types"]
    SortCategories --> CategoryFacet["ToolFilters.categories"]
    SortPlatforms --> PlatformFacet["ToolFilters.platformCategories"]
```

## Behavioral Test Matrix

| Test case | Input | Expected result |
| --- | --- | --- |
| List registry | No criteria | Non-empty list with valid unique IDs and populated identity fields |
| Read facets | No criteria | Sorted distinct non-null values derived from the list |
| Filter by type | Advertised type | Exactly tools with that type |
| Filter by category | Advertised category | Exactly tools with that category |
| Filter by platform category | Advertised platform category | Exactly tools with that platform category |
| Filter enabled | `enabled=true` | Only enabled tools |
| Filter disabled | `enabled=false` | Only disabled tools |
| Search | Uppercase form of a known name | Matching tool is returned case-insensitively |
| Search safety | Unknown text plus `.*(` | Empty result, with metacharacters treated literally |
| Search and filter | Known name plus matching enabled state | Known tool is returned |
| Contradictory search and filter | Known name plus opposite enabled state | Known tool is excluded |
| Unknown facet | Random type or category | Empty result |

## Conditional Coverage

Facet filtering is conditional when all three facet collections are empty. In that situation, the test records that no type, category, or platform category is advertised and skips the per-value facet assertions. This accommodates tenants whose registered tools do not define any of those optional fields.

Enabled-state, identity, uniqueness, search, and no-match behavior remain independently covered.

## Failure Interpretation

A failure in this module generally indicates one of the following contract regressions:

- **Empty list:** tenant setup did not register integrated tools, or the list operation is unavailable.
- **Invalid ID prefix:** the API returned an ID for the wrong GraphQL type or the relay ID could not be decoded.
- **Duplicate IDs:** registry data contains duplicate identities or the API duplicated records.
- **Facet mismatch:** facet derivation is stale, unsorted, includes nulls, or contains values absent from the registry.
- **Incorrect filter contents:** server-side predicates are too broad or too narrow.
- **Partition mismatch:** enabled-state filtering loses or duplicates records.
- **Search mismatch:** matching is case-sensitive, ignores descriptions unexpectedly, or returns unrelated records.
- **Unexpected regex behavior:** search input is interpreted as a regular expression rather than as literal text.
- **Combined-query mismatch:** search and filters are treated as alternatives instead of intersecting criteria.

## Operational Boundaries

The provided component does not define tool registration, persistence, mutation operations, authorization rules, pagination, or sorting of the returned tool list. Those concerns should not be inferred from this test. What is defined here is the read contract and the relationship between the registry, facets, filters, and search results.

The test also compares identifiers without requiring response ordering. Consumers should therefore rely on IDs and field values rather than assuming the list order is stable unless another API contract documents ordering explicitly.

## Source Reference

- [IntegratedToolsTest.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/IntegratedToolsTest.java) — SaaS feature tests for listing, facets, filtering, search, and combined query behavior.
