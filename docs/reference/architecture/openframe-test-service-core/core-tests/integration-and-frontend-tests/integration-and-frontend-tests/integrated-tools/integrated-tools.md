# Integrated Tools

## Purpose

The Integrated Tools module documents the read-only tenant tool registry validated by `IntegratedToolsTest`. It covers tool listing, derived facets, facet filtering, enabled-state filtering, case-insensitive search, combined query semantics, and safe empty results.

The implementation comes from the upstream `openframe-test-service-core` library and runs through this repository's OpenFrame test service. See the [IntegratedToolsTest source](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/IntegratedToolsTest.java).

## System Context

The test is tagged `saas`, `integrated-tools`, `feature`, and `read`. It uses `ToolApi` and the following DTOs and helpers:

- `IntegratedTool` represents a registered tool.
- `ToolFilterInput` carries optional type, category, platform-category, and enabled criteria.
- `ToolFilters` exposes the available facet values.
- `RelayIds` decodes and validates the global `IntegratedTool` identifier.

The test comments identify the API surface as the `integratedTools` and `toolFilters` GraphQL fields. Transport and persistence details are intentionally hidden behind `ToolApi`.

```mermaid
flowchart LR
    Test["IntegratedToolsTest"] --> Client["ToolApi"]
    Client --> Api["GraphQL API"]
    Api --> Registry["Tenant tool registry"]
    Api --> Facets["Derived tool facets"]
    Registry --> Records["IntegratedTool records"]
    Facets --> Filters["ToolFilters"]
```

## Registry Contract

`ToolApi.getIntegratedTools()` must return a non-empty list for a configured tenant. Every returned tool must have:

- A unique ID whose decoded value starts with `IntegratedTool:`.
- A non-empty name.
- A non-null enabled state.

The test does not require a particular list order. It compares IDs and field values while treating the registry as a tenant snapshot.

## Facet Contract

`ToolApi.getToolFilters()` exposes `types`, `categories`, and `platformCategories`. Each facet is expected to equal the distinct, non-null, naturally sorted values derived from the unfiltered tool list. A facet may be empty when no tool provides that optional value.

```mermaid
flowchart TD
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

## Filtering and Search

For every advertised type, category, and platform category, the test requires the filtered result to be non-empty, contain only tools with the requested value, and contain exactly the matching IDs from the unfiltered list.

Enabled filtering must partition the registry: `enabled=true` returns only enabled tools, `enabled=false` returns only disabled tools, and the two result sizes equal the unfiltered-list size.

Search is case-insensitive and may match either name or description. The test searches for an uppercase form of a known tool name and requires that tool to be returned. An unmatched value containing `.*(` must return an empty list, demonstrating literal-safe search behavior rather than unintended regular-expression matching.

When search and filters are combined, criteria use AND semantics. A known name with the tool's own enabled state includes the tool; the same name with the opposite state excludes it. Unknown facet values also return an empty list.

```mermaid
flowchart TD
    Start["Tool query"] --> Search["Apply name or description search"]
    Search --> Facet["Apply type, category, or platform facet"]
    Facet --> Enabled["Apply enabled state"]
    Enabled --> Results["Return matching tools"]
    Results --> Empty["Return empty list when nothing matches"]
```

## Behavioral Matrix

| Area | Expected behavior |
| --- | --- |
| List | Non-empty records with valid unique IDs, names, and enabled states |
| Facets | Sorted distinct non-null values derived from the current list |
| Facet filters | Exactly the records carrying the requested value |
| Enabled filter | True and false results partition the complete list |
| Search | Case-insensitive match on name or description |
| Search safety | Regex metacharacters are treated literally for the tested input |
| Combined query | Search and filters intersect with AND semantics |
| Unknown criteria | Unknown facets and unmatched searches return an empty list |

## Conditional Coverage

Facet-specific assertions are skipped when all three facet collections are empty because the tenant has no advertised facet values. Registry integrity, enabled-state filtering, search, and no-match behavior remain independently covered.

## Failure Interpretation

- An empty registry usually indicates missing tenant setup or an unavailable list operation.
- Invalid or duplicate IDs indicate identity or projection problems.
- Facet mismatches indicate stale, unsorted, null-containing, or over-inclusive facet derivation.
- Filter mismatches indicate predicates that are too broad or too narrow.
- Partition failures indicate enabled-state records were lost or duplicated.
- Search failures indicate incorrect case handling, description handling, or unrelated results.
- Combined-query failures indicate OR behavior where the contract requires intersection.

## Boundaries

The component does not define tool registration or mutation operations, persistence, authorization, pagination, or a required order for the tool list. This documentation therefore describes only the externally observed read contract and its relationships among records, facets, filters, and search.

## Parent Module

See [Integration And Frontend Tests](../../integration-and-frontend-tests.md) for the module overview and the sibling Frontend Support test area.
