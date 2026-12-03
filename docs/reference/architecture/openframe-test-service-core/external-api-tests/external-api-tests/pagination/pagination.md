# Pagination Tests

`ExternalPaginationTest` centralizes shared cursor behavior across customers, devices, tickets, and logs. Each collection is invoked through a raw API function so HTTP status codes can be asserted directly.

## Contract

The documented `limit` range is `1` through `100`, with a default of `20`. The suite verifies that `0` and `101` return `400`, while both boundaries return `200`. It also checks that a page never exceeds the requested size and includes page metadata.

```mermaid
flowchart TD
    Input["List Request"] --> Limit{"1 <= limit <= 100?"}
    Limit -->|"No"| BadLimit["400 Validation Error"]
    Limit -->|"Yes"| Cursor{"Cursor Parseable?"}
    Cursor -->|"No"| BadCursor["400 Cursor Error"]
    Cursor -->|"Yes"| Query["Query Collection"]
    Query --> Page["Items and Page Info"]
```

Malformed cursors must be rejected rather than silently treated as an absent cursor. A valid cursor that sorts beyond the final row returns an empty page, `hasNextPage=false`, and `hasPreviousPage=true`.

## Disabled Coverage

The cursor-advance test is disabled pending a known API defect: an exactly full page can report `hasNextPage=true` even when its end cursor does not lead to another page. Once corrected, the test should verify disjoint consecutive pages and previous-page metadata.

## Source

- [ExternalPaginationTest.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/external/ExternalPaginationTest.java)
