# Tags Tests

## Purpose

The Tags Tests class validates the device-tag definition lifecycle and the suggestion queries used by the device tag picker. It uses `TagApi` and `TagDefinition` and creates a unique tag key for each run.

Source: [TagsTest.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/TagsTest.java)

## Ordered Lifecycle

The class uses JUnit order annotations because its cases share the tag created in the first case.

```mermaid
flowchart LR
    Create["Create DEVICE tag"] --> Edit["Update description and color"]
    Edit --> List["List by entity type"]
    List --> Suggest["Read key and value suggestions"]
    Suggest --> Delete["Delete tag"]
    Delete --> Verify["Verify it is absent"]
```

## Assertions

The create and edit case verifies that:

- Creation returns a non-blank identifier and the `DEVICE` entity type.
- Updating without a key preserves the existing key.
- Description and color changes are persisted.
- A device tag appears in the `DEVICE` list but not in `SCRIPT` or script-tag results.

The suggestion case verifies that the unique key is returned by an unrestricted suggestion query and by a prefix query. It also checks that returned keys contain the requested prefix. A newly created tag without values returns no value suggestions; when an existing tag has values, those values are expected to be suggested.

The delete case expects a successful boolean result and verifies that the tag disappears from both device-tag listings and key suggestions. An `@AfterAll` hook performs best-effort deletion if an earlier ordered case stops before cleanup.

## Isolation and Scope

The key is derived from `RunId`, uppercased, and prefixed with `E2E_`, reducing collisions between concurrent suites. The test is tenant-wide for tag definitions but explicitly limits entity-type assertions so a `DEVICE` tag is not accidentally exposed as a script tag.

## API Interaction

```mermaid
sequenceDiagram
    participant Test as "Tags Test"
    participant Api as "TagApi"
    participant GraphQL as "GraphQL API"

    Test->>Api: Create or update DEVICE tag
    Api->>GraphQL: Mutate tag definition
    GraphQL-->>Api: TagDefinition
    Api-->>Test: Return definition
    Test->>Api: Query lists and suggestions
    Api->>GraphQL: Read tag data
    GraphQL-->>Test: Matching definitions and values
    Test->>Api: Delete temporary tag
```

