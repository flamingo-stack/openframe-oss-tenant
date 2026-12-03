# Frontend Support

## Purpose

The Frontend Support module is an ordered SaaS integration-test suite for the two backend interactions that the OpenFrame UI shell performs during a session:

- Reading frontend feature flags through `FeatureFlagApi`.
- Publishing a dashboard activity event through `TenantEventApi`.

The module verifies the externally observable contracts used by the frontend: complete and deterministic feature-flag responses, safe handling of unknown flags, strict event validation, and asynchronous acceptance of a valid dashboard activity event.

The implementation is the `FrontendSupportTest` component from the upstream `openframe-test-service-core` library. This repository runs that library through its `openframe/services/openframe-test` service.

## Scope

The module contains one JUnit 5 test class, `FrontendSupportTest`, which extends `BaseTest`. It is tagged with `saas` and `frontend-support`, so it is intended for an authenticated, configured tenant environment rather than an isolated unit-test process.

```mermaid
flowchart LR
    Runner["JUnit 5 Runner"] --> Test["Frontend Support Test"]
    Test --> Base["BaseTest Tenant Context"]
    Test --> Flags["Feature Flag API"]
    Test --> Events["Tenant Event API"]
    Flags --> TenantConfig["Tenant Feature-Flag Configuration"]
    Events --> EventPipeline["Asynchronous Event Pipeline"]
```

## Architectural Role

Frontend Support sits at the integration boundary between the frontend-facing tenant APIs and the test service. It does not call application internals directly. Instead, it uses the test API clients and DTOs supplied by `openframe-test-service-core`:

| Component | Responsibility | Origin |
| --- | --- | --- |
| `FrontendSupportTest` | Defines ordered feature-flag and event contract checks | OpenFrame OSS Library, `openframe-test-service-core` |
| `FeatureFlagApi` | Requests frontend feature flags with an optional name list | OpenFrame OSS Library test API package |
| `TenantEventApi` | Submits tenant event requests and returns the HTTP response | OpenFrame OSS Library test API package |
| `TenantEventRequest` | Builds event type, subtype, and repeat-mode payloads | OpenFrame OSS Library test DTO package |
| `FeFeatureFlag` | Represents a feature-flag name and enabled value | OpenFrame OSS Library test DTO package |
| `RunId` | Makes the unknown-flag name unique for each run | OpenFrame OSS Library test helper package |
| `BaseTest` | Supplies the shared test and tenant context | OpenFrame OSS Library test suite |

The source component is maintained in [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/FrontendSupportTest.java).

## Feature-Flag Contract

### Reading All Flags

`testReadAllFlags` calls `FeatureFlagApi.getFeFeatureFlags(null)`. The test treats a `null` names argument as an unfiltered request and requires that the response:

- Is not empty.
- Contains a non-blank name for every flag.
- Contains no duplicate names.
- Contains a non-null enabled value for every flag.
- Includes the known `billings` flag.

The returned list is converted into the shared `allFlags` map. This map is used as the reference result for subsequent ordered tests.

The `billings` assertion represents the frontend contract: the flag is part of the frontend's known flag names and has a default in the tenant configuration. The test does not require a particular enabled value; it requires consistency between unfiltered and named reads.

### Empty Names Have Unfiltered Semantics

`testEmptyNamesAnswersAllFlags` calls `FeatureFlagApi.getFeFeatureFlags(List.of())`. It requires the result to contain exactly the same name-to-value mapping as the `null` request. This protects the frontend from an implementation that treats an empty collection as a query for no flags rather than as no filter.

The test uses `requireAllFlags()` before reading the shared map. If the first ordered test did not initialize that map, JUnit's `assumeTrue` skips the dependent test instead of producing a misleading assertion failure.

### Named Flags Preserve Order

`testRequestedFlags` requests two names in a deliberate order:

1. The known `billings` flag.
2. A unique unknown name beginning with `e2e-unknown-flag-`.

The response must contain exactly those names in exactly that order. The known flag must retain the value observed in the unfiltered response. The unknown flag must be returned with `enabled` set to `false`, while remaining absent from the complete known-flag map.

This checks both frontend-facing properties at once: callers can request a selected list without losing order, and newly introduced or misspelled names fail closed rather than being treated as enabled.

```mermaid
flowchart TD
    Start["Read feature flags"] --> All["Request with null names"]
    All --> ValidateAll["Validate names, uniqueness, values, and billings"]
    ValidateAll --> Save["Save complete name-to-value map"]
    Save --> Empty["Request with empty names"]
    Empty --> Compare["Compare with complete map"]
    Compare --> Named["Request billings and unique unknown name"]
    Named --> Order["Validate requested order"]
    Order --> Known["Compare known value"]
    Known --> Unknown["Require unknown value is false"]
```

## Dashboard Activity Event Contract

The event tests use the values that the frontend sends for the dashboard activity interaction:

| Field | Test value | Contract represented |
| --- | --- | --- |
| `eventType` | `DASHBOARD_ACTIVITY` | The supported tenant event type for this interaction |
| `subtype` | `skip_onboarding_main_dashboard` | The dashboard activity subtype sent by the UI |
| `repeatMode` | `SINGULAR` | Repeated activity submissions collapse to one event per user |

The tests intentionally validate both rejected and accepted requests.

### Rejected Event Requests

The following requests must return HTTP `400`:

- `testUnsupportedEventType` sends `DEVICE_REGISTERED`, which is outside the allowed event type set.
- `testBlankSubtype` sends a whitespace-only subtype.
- `testMissingRepeatMode` omits the required repeat mode.

These checks ensure that the event boundary rejects unsupported event types and incomplete payloads before they enter asynchronous processing.

### Accepted Dashboard Activity

`testPublishDashboardActivity` sends the supported event type, the frontend subtype, and `SINGULAR` repeat mode. It requires:

- HTTP `202 Accepted`.
- An empty response body.

The `202` response represents handoff for asynchronous processing. The test verifies the HTTP acceptance contract only; it does not consume or assert a downstream Kafka record.

```mermaid
flowchart TD
    EventStart["Build tenant event request"] --> TypeCheck{"Supported event type?"}
    TypeCheck -->|"No"| RejectType["Return HTTP 400"]
    TypeCheck -->|"Yes"| SubtypeCheck{"Subtype has text?"}
    SubtypeCheck -->|"No"| RejectSubtype["Return HTTP 400"]
    SubtypeCheck -->|"Yes"| RepeatCheck{"Repeat mode present?"}
    RepeatCheck -->|"No"| RejectRepeat["Return HTTP 400"]
    RepeatCheck -->|"Yes"| Accept["Return HTTP 202 with empty body"]
    Accept --> Handoff["Hand off for asynchronous processing"]
```

## Test Ordering and State

The class uses `@TestMethodOrder(MethodOrderer.OrderAnnotation.class)` and assigns explicit order values from 1 through 7:

| Order | Test | Expected outcome |
| --- | --- | --- |
| 1 | `testReadAllFlags` | Complete, unique feature-flag map is established |
| 2 | `testEmptyNamesAnswersAllFlags` | Empty names produce the same map |
| 3 | `testRequestedFlags` | Named response preserves order and defaults unknown to `false` |
| 4 | `testUnsupportedEventTypeIsRefused` | Unsupported type returns `400` |
| 5 | `testBlankSubtypeIsRefused` | Blank subtype returns `400` |
| 6 | `testMissingRepeatModeIsRefused` | Missing repeat mode returns `400` |
| 7 | `testPublishDashboardActivity` | Valid activity returns `202` with no body |

The first test initializes the static `allFlags` map. Tests 2 and 3 call `requireAllFlags()` and are skipped when that prerequisite is unavailable. The event tests do not depend on the feature-flag map, but their explicit order makes the complete suite deterministic and mirrors the intended frontend-support workflow.

## Runtime Assumptions

- The test service can authenticate against a tenant and execute the `saas` test profile.
- The tenant exposes at least one frontend feature flag.
- The tenant's default feature flags include `billings`.
- The feature-flag API returns stable name and enabled-value pairs for the duration of the test.
- The event API recognizes `DASHBOARD_ACTIVITY` and validates subtype and repeat mode.
- The valid event can be accepted for asynchronous processing without returning a response body.

The suite does not assume a fixed enabled state for `billings`, and it does not assert downstream event consumption. These choices keep the tests focused on API invariants instead of environment-specific configuration or pipeline timing.

## Failure Interpretation

- **Empty or malformed unfiltered flag response:** The tenant configuration may be missing, or the feature-flag projection may have changed.
- **Duplicate or blank flag names:** The API may be returning invalid frontend configuration data.
- **Empty names differ from `null`:** The API's no-filter semantics may have changed.
- **Named response is reordered:** The API may be sorting or otherwise transforming caller-requested names.
- **Known flag value differs from the unfiltered result:** Named and unfiltered query paths may not share the same configuration source.
- **Unknown flag is enabled:** Unknown names are not failing closed as required by the frontend contract.
- **Invalid event returns something other than `400`:** Request validation may be too permissive or the status contract may have changed.
- **Valid activity does not return `202`:** Authorization, ingestion, or asynchronous handoff may be unavailable.
- **Valid activity has a response body:** The event endpoint's response contract may have changed.

## Relationship to the Parent Test Module

The [Integration And Frontend Tests](../integration-and-frontend-tests.md) module groups Frontend Support with the Integrated Tools test area. Frontend Support covers session-start feature flags and dashboard activity events; the sibling area covers integrated-tool discovery and filtering. Both are frontend-facing SaaS integration checks, but they validate separate API contracts.

## Summary

Frontend Support protects the frontend-to-tenant boundary for feature configuration and dashboard activity tracking. It verifies complete and ordered flag reads, safe defaults for unknown names, strict event validation, and asynchronous acceptance of the exact activity payload used by the UI shell. Because the suite checks API responses through shared test clients, it detects contract regressions without coupling the assertions to implementation details.
