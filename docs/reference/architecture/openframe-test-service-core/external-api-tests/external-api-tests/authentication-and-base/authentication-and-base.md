# Authentication and Base Setup

This sub-module documents the shared foundation and gateway authentication coverage for External Api Tests. The implementation is supplied by the OpenFrame OSS Library's `openframe-test-service-core` artifact and runs inside this repository's `openframe-test` service.

## Components

- `ExternalApiBaseTest` provides the API-key condition, cleanup tracking, shared status values, and masked actor logging.
- `ExternalApiAuthTest` verifies gateway key acceptance, rejection paths, identity-header safety, and rate-limit headers.

## Shared Fixture Model

Concrete classes extend `ExternalApiBaseTest` and receive `ExternalApiKeyExtension` through `@ExtendWith`. The key is either supplied explicitly by the runner or `TEST_EXTERNAL_API_KEY`, or minted through the administrative `POST /api/api-keys` flow. Provisioned keys are deleted after the run; explicit keys are never deleted.

The `EXTERNAL_API_KEY_CONDITION` points to `ExternalApiConfig#canObtainApiKey`. Every concrete class declares `@EnabledIf` itself because that JUnit annotation is not inherited. The base class's extension is inherited, so key cleanup can remain centralized.

## Authentication Contract

The authentication class uses `/api/v1/tools` as a low-cost probe. It asserts that:

- A valid key returns `200`.
- Missing, malformed, empty, and correctly shaped but unknown keys return `401` with `UNAUTHORIZED`.
- The error message for a missing key identifies the `/external-api` path prefix.
- Caller-supplied `X-User-Id` and `X-API-Key-Id` headers cannot bypass validation.
- Successful calls contain positive minute, hour, and day limits, with non-negative remaining-minute capacity and monotonic limit sizes.

```mermaid
flowchart TD
    Request["External API Request"] --> KeyCheck{"Valid API Key?"}
    KeyCheck -->|"No"| Unauthorized["401 UNAUTHORIZED"]
    KeyCheck -->|"Yes"| Identity["Derive Gateway Identity"]
    Identity --> Limits["Attach Rate Limit Headers"]
    Limits --> Resource["Call External API Resource"]
```

## Safety Properties

The tests deliberately distinguish malformed keys from well-formed unknown keys. This ensures both parsing and lookup branches remain protected. They also verify that identity headers are derived by the gateway rather than trusted from the request, which protects ticket principal resolution and downstream authorization.

## Cleanup Behavior

Customer fixtures are registered through `trackCustomer`. `archiveTrackedCustomers` archives each record independently, logs failures, and clears the registry. Cleanup is best effort so a teardown problem does not mask the assertion that originally failed.

## Source

- [ExternalApiBaseTest.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/external/ExternalApiBaseTest.java)
- [ExternalApiAuthTest.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/external/ExternalApiAuthTest.java)
