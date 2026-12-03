# Integrated Tools

## Scope

The `IntegratedToolsTest` class verifies the tenant's read-only integrated-tool registry through `ToolApi`.

## Assertions

- The registry is non-empty and every item has a typed `IntegratedTool` Relay ID, name, and enabled flag.
- Tool IDs are unique.
- Type, category, and platform-category facets are the sorted distinct non-null values present in the registry.
- Each advertised facet filters to exactly the matching tools.
- Enabled and disabled queries partition the unfiltered list.
- Search is case-insensitive and matches a name or description.
- Search and filters combine with AND semantics.
- Unknown facet values and literal regex metacharacters return no rows.

The test is tagged `saas`, `integrated-tools`, `feature`, and `read`, and does not mutate tenant state.

## Implementation

The implementation is maintained in [IntegratedToolsTest.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/IntegratedToolsTest.java).
