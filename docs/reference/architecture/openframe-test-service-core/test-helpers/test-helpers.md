# Test Helpers

## Purpose

The Test Helpers module provides Rest Assured filters used by the OpenFrame integration-test service to make HTTP test traffic resilient to two gateway-level conditions:

- Per-key rate limiting, represented by HTTP `429` responses.
- Transient gateway or load-balancer failures, represented by HTTP `502` and `504` responses.

The module is part of the upstream `com.openframe.oss:openframe-test-service-core` library, consumed by OpenFrame OSS Tenant at version `7.0.11`. The service runs these helpers in the `openframe-test` service. Both helpers implement Rest Assured's `Filter` contract, so they can participate in the request and response pipeline without changing individual test cases.

## Architecture Overview

The module contains two independent filters. `RateLimitRetryFilter` controls request admission and handles rate-limit responses. `TransientGatewayRetryFilter` handles a narrow class of retryable gateway responses for idempotent methods.

```mermaid
flowchart LR
    TestCase["Integration Test"] --> RestAssured["Rest Assured Request"]
    RestAssured --> RateFilter["Rate Limit Retry Filter"]
    RateFilter --> GatewayFilter["Transient Gateway Retry Filter"]
    GatewayFilter --> Gateway["Gateway or Load Balancer"]
    Gateway --> Response["HTTP Response"]
    Response --> GatewayFilter
    GatewayFilter --> RateFilter
    RateFilter --> TestCase
    RateFilter -.-> RateState["Shared Per-Key Pacing State"]
```

The filters address different failure layers:

| Layer | Filter | Conditions handled | Retry policy |
| --- | --- | --- | --- |
| Gateway admission | `RateLimitRetryFilter` | `429 Too Many Requests` | Pace all requests, then wait for `Retry-After` and retry up to four attempts |
| Gateway transport edge | `TransientGatewayRetryFilter` | `502 Bad Gateway`, `504 Gateway Timeout` | Retry only idempotent methods, up to two retries with a three-second backoff |
| Transport connection | HTTP client configuration outside this module | Connection failures | Handled by the HTTP client factory rather than these response filters |

## Components

### Rate Limit Retry Filter

Source: [`RateLimitRetryFilter.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/helpers/RateLimitRetryFilter.java)

`RateLimitRetryFilter` implements both proactive pacing and reactive recovery for gateway rate limits.

#### Request Pacing

Every request passes through `send`, which first calls `awaitTurn`. The filter maintains the next available request time in static state protected by `PACING_LOCK`. This is intentional: the gateway enforces the limit per API key, while a test suite may use several Rest Assured specifications or threads with the same key.

The initial pacing assumption is five requests per minute. After any response includes a valid `X-RateLimit-Limit-Minute` header, the filter adopts that advertised value. The spacing calculation is:

- One minute divided by the advertised request limit.
- Inflated by a 10% headroom factor to avoid fixed-window boundary collisions.
- Clamped to a minimum of 10 milliseconds to prevent a very high advertised limit from becoming a busy loop.

When the advertised limit changes, the filter resets its pacing schedule so the new rate applies immediately.

#### Rate-Limit Retry Flow

When a response has status `429`, the filter reads `Retry-After`. A malformed or missing header uses a 60-second default, and every wait receives an additional two-second grace period for clock skew and window rounding. The request is then sent again through the same pacing and response-observation path.

The filter permits a maximum of four retry attempts after rate limiting. If the thread is interrupted during a wait, it restores the interrupt flag and returns the current response instead of hiding the interruption.

```mermaid
flowchart TD
    Start["Request enters filter"] --> Pace["Wait for shared pacing slot"]
    Pace --> Send["Send request"]
    Send --> HasResponse{"Response available?"}
    HasResponse -->|"No"| PassThrough["Return null and preserve failure"]
    HasResponse -->|"Yes"| Observe["Read advertised rate-limit headers"]
    Observe --> IsLimited{"Status is 429?"}
    IsLimited -->|"No"| ReturnResponse["Return response"]
    IsLimited -->|"Yes"| Wait["Wait Retry-After plus grace"]
    Wait --> RetryBudget{"Attempts remain?"}
    RetryBudget -->|"Yes"| Reset["Reset pacing window"]
    Reset --> Pace
    RetryBudget -->|"No"| Exhausted["Log exhausted window and return 429"]
```

#### Budget Diagnostics

When all retry attempts are exhausted, `exhaustedWindow` distinguishes the budget that is actually depleted:

- A daily budget of zero means the suite must wait for the daily window to roll over.
- An hourly budget of zero cannot be cleared by a 60-second retry delay.
- Otherwise, the per-minute limit is considered too small for the suite and should be raised rather than hidden with a longer retry window.

The filter also logs when the per-minute remaining budget reaches zero. Header parsing is deliberately tolerant: absent, blank, or non-numeric values are ignored rather than causing a test failure.

#### Response and Method Safety

A `429` is retried for any HTTP method because the gateway rejects the request at its rate-limit filter before the request reaches the application service. The helper therefore treats the retry as side-effect-free, including for non-idempotent methods.

If Rest Assured returns `null`, the filter returns `null` unchanged. This preserves the underlying connection failure and avoids replacing it with a null-pointer failure inside the helper.

### Transient Gateway Retry Filter

Source: [`TransientGatewayRetryFilter.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/helpers/TransientGatewayRetryFilter.java)

`TransientGatewayRetryFilter` retries gateway responses that are associated with intermittent infrastructure failures rather than application-level failures.

#### Retryable Statuses

Only `502` and `504` are retried. The filter intentionally excludes `503`, because the External API uses that status for meaningful conditions such as `PINOT_QUERY_ERROR` and `DATABASE_ERROR`. Retrying `503` could conceal a real backend problem and make a test appear intermittently healthy.

#### Retryable Methods

The filter retries only these methods:

- `GET`
- `HEAD`
- `OPTIONS`
- `PUT`
- `DELETE`

`POST` is excluded because a gateway error does not prove whether the request reached the service, and resending it could create duplicate state. `PATCH` is also excluded because the verb alone does not guarantee idempotency.

The filter allows two retries, each preceded by a fixed three-second backoff. It stops immediately when the response is no longer `502` or `504`, when the retry budget is exhausted, or when the waiting thread is interrupted. An interrupted wait restores the thread's interrupt flag and returns the current response.

```mermaid
flowchart TD
    GatewayCall["Send request"] --> ResponseCheck{"Response available?"}
    ResponseCheck -->|"No"| NullResult["Return null"]
    ResponseCheck -->|"Yes"| MethodCheck{"Method is idempotent?"}
    MethodCheck -->|"No"| KeepResponse["Return response unchanged"]
    MethodCheck -->|"Yes"| StatusCheck{"Status is 502 or 504?"}
    StatusCheck -->|"No"| KeepResponse
    StatusCheck -->|"Yes"| RetryCheck{"Retries remain?"}
    RetryCheck -->|"Yes"| Backoff["Wait three seconds"]
    Backoff --> RetryCall["Resend request"]
    RetryCall --> ResponseCheck
    RetryCheck -->|"No"| KeepResponse
```

## Component Interaction

The two filters can be composed in a Rest Assured filter chain. Their responsibilities should remain separate:

1. The rate-limit filter paces the initial request and every request it re-drives after a `429`.
2. The transient-gateway filter evaluates gateway responses and re-drives only safe, idempotent requests.
3. A `null` response is passed through rather than interpreted as an HTTP status.
4. Application statuses other than `429`, `502`, and `504` remain visible to the test suite.

The filters do not validate response bodies, transform errors, or decide whether an application assertion passes. They only make selected infrastructure conditions observable and recoverable.

## Operational Characteristics

### Shared State

`RateLimitRetryFilter` uses static pacing state, including the currently known per-minute limit and the next permitted request timestamp. This coordinates calls made by multiple filter instances in the same JVM. The state is process-local; separate test processes do not coordinate with each other and must not share a gateway key without external scheduling or sufficient rate-limit capacity.

### Logging

The helpers use SLF4J:

- Rate-limit waits and exhausted retry windows are logged at warning or error level.
- Rate-limit changes, pacing details, and malformed headers use informational or debug logging.
- Transient gateway retries are logged at warning level.

The request method and URI appear in retry messages. Test environments should configure logging appropriately if request URLs can contain sensitive query parameters.

### Failure Preservation

Neither filter converts a missing response into an artificial HTTP status. Both return `null` when a request produces no response, preserving the failure for the surrounding HTTP client or test framework. Interrupted waits also remain visible through the restored thread interrupt flag.

## Design Boundaries

The helpers deliberately do not replace lower-level HTTP retry behavior:

- Connection exceptions belong to the HTTP client retry configuration.
- HTTP `429` belongs to `RateLimitRetryFilter` because it is a valid response that carries rate-limit metadata.
- HTTP `502` and `504` belong to `TransientGatewayRetryFilter` only when the request method is safe to repeat.
- HTTP `503` and other application responses must remain available to assertions and diagnostics.

This separation prevents transport-only retry handlers from missing response-level failures and prevents broad retry policies from masking real API defects.

## Source And Ownership

The implementation is supplied by the OpenFrame OSS Library's `openframe-test-service-core` artifact. The source files documented here are pinned to commit `7a569d782b661df3a80986fb78063b66ec1c244b` in that repository. OpenFrame OSS Tenant consumes the artifact at version `7.0.11`; changes to these helpers should therefore be made and reviewed in the upstream library, then adopted by updating the tenant's dependency version.
