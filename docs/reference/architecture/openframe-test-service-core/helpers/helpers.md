# Helpers

The Helpers module provides reusable Rest Assured filters for the OpenFrame integration-test service. It isolates two classes of gateway instability from API assertions:

- `RateLimitRetryFilter` paces requests against the gateway's per-key rate limit and retries HTTP `429` responses.
- `TransientGatewayRetryFilter` retries a narrow set of idempotent requests when the gateway returns transient `502` or `504` responses.

The implementation is supplied by the `com.openframe.oss:openframe-test-service-core` library and runs as part of this repository's `openframe/services/openframe-test` service. The library dependency is pinned to version `7.0.11` in the repository ecosystem metadata.

## Purpose And Scope

Test suites can fail for infrastructure reasons before an OpenFrame API operation is meaningfully evaluated. The Helpers module addresses those conditions at the HTTP-filter boundary, where it can inspect both the outgoing request and the gateway response.

The filters intentionally do not retry every failure:

- Rate-limit responses are retried because the gateway rejects them before the request reaches an application service.
- Gateway `502` and `504` responses are retried only for methods treated as idempotent.
- `503` responses are not retried by the transient gateway filter because the External API uses that status for meaningful backend errors such as Pinot or database failures.
- A missing response is passed through as `null`, preserving the underlying connection failure instead of replacing it with a filter-level null-pointer failure.

## Architecture Overview

The module sits between Rest Assured and the OpenFrame gateway. A request enters one or both filters, the filter decides whether to pace or retry it, and the final response is returned to the test code.

```mermaid
flowchart LR
    TestSuite["Integration Test Suite"] --> RestAssured["Rest Assured Request"]
    RestAssured --> RateFilter["Rate Limit Retry Filter"]
    RateFilter --> GatewayFilter["Transient Gateway Retry Filter"]
    GatewayFilter --> Gateway["OpenFrame Gateway"]
    Gateway --> Response["HTTP Response"]
    Response --> GatewayFilter
    GatewayFilter --> RateFilter
    RateFilter --> TestResult["Test Assertion Response"]
```

The filters address different failure planes:

```mermaid
flowchart TD
    Request["Outgoing HTTP Request"] --> RateDecision{"Rate Limited?"}
    RateDecision -->|"No"| GatewayCall["Send Request"]
    RateDecision -->|"Yes"| Pace["Wait For Shared Request Slot"]
    Pace --> GatewayCall
    GatewayCall --> StatusDecision{"Response Status"}
    StatusDecision -->|"429"| RateRetry["Wait Retry-After Plus Grace"]
    RateRetry --> GatewayCall
    StatusDecision -->|"502 or 504"| MethodDecision{"Idempotent Method?"}
    MethodDecision -->|"Yes"| TransientRetry["Wait Three Seconds"]
    TransientRetry --> GatewayCall
    MethodDecision -->|"No"| ReturnResponse["Return Response"]
    StatusDecision -->|"Other"| ReturnResponse
```

## Components

### Rate Limit Retry Filter

`RateLimitRetryFilter` implements Rest Assured's `Filter` interface and protects the External API test suite from per-key gateway throttling.

Source: [RateLimitRetryFilter.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/helpers/RateLimitRetryFilter.java)

#### Request Pacing

Every request passes through `send`, which first calls `awaitTurn`. Pacing state is static and protected by a shared lock because the gateway applies the quota per API key rather than per Rest Assured specification or test thread.

The initial assumed limit is 5 requests per minute. Once a response advertises `X-RateLimit-Limit-Minute`, the filter adopts that value. The interval is calculated as:

- 60 seconds divided by the advertised requests-per-minute limit.
- Increased by 10 percent to avoid fixed-window boundary collisions.
- Clamped to a minimum spacing of 10 milliseconds.

When a response changes the advertised limit, the next request is rebased to the current time so the new pace takes effect immediately.

#### Rate-Limit Retry Behavior

A response with status `429` is retried up to four attempts. For each retry, the filter:

1. Reads `Retry-After` from the response.
2. Uses a 60-second fallback when the header is absent or malformed.
3. Adds a two-second grace period for clock skew and window rounding.
4. Sleeps before retrying.
5. Resets the shared pacing schedule.
6. Sends the request again through the same pacing and response-observation path.

The retry is considered safe for all methods in this filter's operating context because the gateway rejects the request at its rate-limit filter before application-side work is performed.

#### Budget Diagnostics

When retries are exhausted, the filter distinguishes the exhausted budget using these headers:

- `X-RateLimit-Remaining-Day`: a zero value identifies a daily budget exhaustion.
- `X-RateLimit-Remaining-Hour`: a zero value identifies an hourly budget exhaustion.
- `X-RateLimit-Remaining-Minute`: used for diagnostic logging when the short window is the likely constraint.

This distinction prevents a misleading recommendation to increase the minute limit when the hour or day budget is actually exhausted.

#### Null Responses And Interrupts

If Rest Assured returns no response, the filter logs the request and returns `null` unchanged. If a pacing or retry sleep is interrupted, the filter restores the thread's interrupted flag and returns the current response rather than continuing to retry.

### Transient Gateway Retry Filter

`TransientGatewayRetryFilter` retries intermittent gateway failures that can occur when the test runner reaches the cluster through an external load-balancer path.

Source: [TransientGatewayRetryFilter.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/helpers/TransientGatewayRetryFilter.java)

#### Status Policy

Only these statuses are considered transient:

- `502 Bad Gateway`
- `504 Gateway Timeout`

The filter deliberately excludes `503 Service Unavailable`. In the External API, `503` can represent semantic backend failures such as `PINOT_QUERY_ERROR` and `DATABASE_ERROR`; retrying those would conceal a real service problem.

#### Method Policy

Retries are limited to the following methods:

- `GET`
- `HEAD`
- `OPTIONS`
- `PUT`
- `DELETE`

`POST` and `PATCH` are not retried. A gateway error does not reveal whether a non-idempotent request reached the application, so resending it could create duplicate records or repeat a mutation.

#### Retry Timing

The filter allows at most two retries. Each retry waits three seconds before invoking the request again. A retry response is checked again for both status and nullability, so a failed connection does not become a null-pointer exception during the retry loop.

## Request And Response Flow

The following sequence shows the normal rate-limit path and the transient gateway path as independent decisions around the same outbound request.

```mermaid
sequenceDiagram
    participant Test as "Test Suite"
    participant Rest as "Rest Assured"
    participant Rate as "Rate Limit Filter"
    participant Transient as "Transient Gateway Filter"
    participant Gateway as "OpenFrame Gateway"

    Test->>Rest: Build API request
    Rest->>Rate: Apply filter chain
    Rate->>Rate: Reserve shared pacing slot
    Rate->>Transient: Forward request
    Transient->>Gateway: Send request
    Gateway-->>Transient: Return HTTP response
    alt Response is 502 or 504 and method is idempotent
        Transient->>Transient: Wait three seconds
        Transient->>Gateway: Retry request
        Gateway-->>Transient: Return retry response
    else Response is 429
        Transient-->>Rate: Return rate-limit response
        Rate->>Rate: Wait Retry-After plus grace period
        Rate->>Transient: Re-drive request
        Transient->>Gateway: Send request again
        Gateway-->>Transient: Return response
    else Response is accepted
        Transient-->>Rate: Return response
    end
    Rate-->>Rest: Return final response
    Rest-->>Test: Expose response to assertion
```

## Configuration And Operational Assumptions

The filters obtain their behavior from response headers and constants in the library implementation rather than from repository-local application configuration.

Important assumptions are:

- The gateway enforces rate limits per API key.
- The External API exposes the minute, hour, and day remaining-budget headers.
- `Retry-After` is expressed in seconds when present.
- A `429` is produced before application-side processing.
- The external load-balancer path can produce intermittent `502` or `504` responses.
- The test environment's gateway status semantics remain stable, especially the distinction between transient `502` or `504` and meaningful `503` responses.

The filters log pacing, retry, interruption, and exhausted-budget events. These logs are intended to distinguish test assertions from infrastructure or quota failures without changing the response ultimately observed by the suite.

## Failure Handling Matrix

| Condition | Filter behavior | Why |
|---|---|---|
| Normal response | Return the response | The API result is available to the test assertion. |
| `429` response | Wait, reset pacing, and retry up to four attempts | The gateway rejected the request before application processing. |
| `502` or `504` on an idempotent method | Wait three seconds and retry up to two times | These statuses represent an intermittent gateway path failure in this environment. |
| `502` or `504` on a non-idempotent method | Return the response | Retrying could duplicate a mutation. |
| `503` response | Return the response | The status can represent a meaningful backend error. |
| Missing response | Return `null` | Preserves the underlying connection-failure behavior. |
| Interrupted sleep | Restore interruption and stop retrying | Avoids swallowing thread cancellation. |
| Exhausted hour or day quota | Return `429` with a diagnostic log | A minute-scale retry cannot clear a longer quota window. |

## Integration Guidance

When wiring the Helpers module into a Rest Assured client:

1. Install the filters in the client's filter chain used by the External API test suite.
2. Keep the rate-limit filter's shared state scoped to the process using the API key.
3. Preserve the filter order if the client relies on a specific composition: rate-limit handling must observe retry responses, while transient gateway handling must remain responsible for the gateway statuses it understands.
4. Do not broaden the transient status set to include `503` without first verifying the External API's error contract.
5. Do not add `POST` or `PATCH` to the transient retry set unless the operation has an explicit, externally enforced idempotency guarantee.
6. Treat exhausted hour and day budgets as environment or credential-capacity problems rather than as ordinary request failures.

## Dependency And Ownership Context

Helpers is not implemented as a local module in this repository. Its two core classes are assembled from the upstream OpenFrame OSS Library artifact `com.openframe.oss:openframe-test-service-core`, pinned at `7.0.11`. The source links above point to the upstream implementation revision that supplies the documented behavior.

Within this repository, the functionality is consumed by the OpenFrame test service. It supports integration tests for the tenant's gateway and External API paths by reducing false negatives caused by request throttling and transient load-balancer behavior.
