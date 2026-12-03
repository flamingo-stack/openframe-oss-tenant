# Integration And Frontend Tests

## Purpose

The Integration And Frontend Tests module is a SaaS integration-test slice of the OpenFrame test service. It verifies two contracts that are consumed by the frontend and its tool-management views:

- Frontend feature-flag reads and dashboard activity-event publication.
- Integrated-tool discovery, faceting, filtering, searching, and combined query behavior.

The tests are implemented in the upstream `openframe-test-service-core` library and run by this repository's `openframe/services/openframe-test` service. The source files are maintained in [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/tree/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core).

## Scope

The module contains two ordered JUnit 5 test classes:

| Test area | Component | Main contract |
| --- | --- | --- |
| Frontend support | [Frontend Support](integration-and-frontend-tests/frontend-support/frontend-support.md) | Feature-flag query semantics and dashboard activity-event validation |
| Integrated tools | [Integrated Tools](integration-and-frontend-tests/integrated-tools/integrated-tools.md) | Tool registry integrity, facets, filters, search, and no-match behavior |

Both classes extend `BaseTest`, use the test service's API clients, and are tagged with `saas` plus a module-specific tag. They are therefore intended to run against a configured tenant environment rather than as isolated unit tests.

## Architecture Overview

```mermaid
flowchart LR
    Runner["JUnit 5 Test Runner"] --> Base["BaseTest Tenant Context"]
    Base --> Frontend["Frontend Support Tests"]
    Base --> Tools["Integrated Tools Tests"]
    Frontend --> FlagApi["Feature Flag API"]
    Frontend --> EventApi["Tenant Event API"]
    Tools --> ToolApi["Tool API"]
    FlagApi --> Tenant["Tenant API and Configuration"]
    EventApi --> Kafka["Kafka Event Pipeline"]
    ToolApi --> Registry["Integrated Tool Registry"]
```

The tests exercise the service through API abstractions rather than directly calling application internals. This keeps assertions aligned with externally observable behavior: response status, response body, returned DTOs, ordering, uniqueness, and filtering semantics.

## Test Execution Model

The test classes use AssertJ for assertions and JUnit assumptions for environment-dependent prerequisites. The frontend-support class uses explicit method ordering because later assertions reuse the complete feature-flag map established by the first test. If that setup test does not populate the map, dependent tests are skipped rather than executed with incomplete state.

```mermaid
sequenceDiagram
    participant Runner as "JUnit Runner"
    participant Frontend as "Frontend Support Tests"
    participant Flags as "Feature Flag API"
    participant Events as "Tenant Event API"
    participant Tools as "Integrated Tools Tests"
    participant Registry as "Tool API"

    Runner->>Frontend: Run ordered feature and event checks
    Frontend->>Flags: Read all known flags
    Flags-->>Frontend: Names and enabled values
    Frontend->>Flags: Read selected or empty names
    Flags-->>Frontend: Ordered values or complete map
    Frontend->>Events: Publish invalid and valid event requests
    Events-->>Frontend: 400 validation or 202 accepted
    Runner->>Tools: Run registry checks
    Tools->>Registry: Read tools and facets
    Registry-->>Tools: Tool DTOs and distinct values
    Tools->>Registry: Apply filters and search
    Registry-->>Tools: Matching or empty result sets
```

## Frontend Support Behavior

[Frontend Support](integration-and-frontend-tests/frontend-support/frontend-support.md) documents the two calls made by the UI shell during a session. The tests establish that an unfiltered feature-flag query is complete and stable, that named queries preserve request order, and that unknown flags default to disabled. They also verify strict validation for tenant events and the asynchronous acceptance of a valid dashboard activity event.

## Integrated Tool Behavior

[Integrated Tools](integration-and-frontend-tests/integrated-tools/integrated-tools.md) documents the read-only integrated-tool registry contract. The tests verify globally identifiable tools, non-empty names, configured enabled states, unique IDs, sorted distinct facets, facet and enabled filtering, case-insensitive search, AND semantics when search and filters are combined, and safe empty results for unknown criteria.

## Dependencies and Runtime Assumptions

- The test service must have a tenant with frontend feature flags and integrated tools configured.
- The feature-flag test expects the known `billings` flag to be present in the tenant's defaults.
- A successful dashboard activity publication is expected to be accepted for asynchronous processing and return HTTP `202` with an empty body.
- Tool search and filtering are tested against data returned by the same tenant, so the assertions remain data-driven while still checking API invariants.
- Event acceptance implies downstream Kafka handoff, but these tests assert the HTTP contract rather than consuming Kafka output.

## Source Components

- [FrontendSupportTest.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/FrontendSupportTest.java)
- [IntegratedToolsTest.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/IntegratedToolsTest.java)

## Interpreting Failures

- A failure in the unfiltered feature-flag test usually indicates missing tenant configuration, duplicate flag projection, or a malformed flag value.
- A failure in named-flag tests can indicate incorrect ordering, incorrect unknown-flag defaults, or a mismatch between API filtering and frontend expectations.
- A `400` validation test failure indicates the event contract became too permissive or changed its required fields or allowed event types.
- A `202` publication failure indicates an ingestion, authorization, or event-handoff problem; the test does not prove downstream processing.
- Tool facet failures indicate divergence between advertised facets and the underlying tool list.
- Search, filter, or partition failures indicate incorrect query composition, case handling, null handling, or result completeness.

## Summary

Integration And Frontend Tests protects the boundary between the tenant backend and frontend-facing workflows. Its two test classes combine contract validation with tenant-derived expectations, covering both normal data retrieval and negative input behavior without duplicating application implementation details.
