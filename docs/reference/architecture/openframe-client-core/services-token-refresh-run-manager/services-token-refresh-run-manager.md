# Services Token Refresh Run Manager

The Services Token Refresh Run Manager module keeps the OpenFrame client’s access token current. It runs as a background task, refreshes authentication before the token expires, and coordinates refresh timing with client suspension and system sleep.

The implementation is supplied by the OpenFrame OSS Library’s `openframe_agent_lib` artifact and is run by this repository’s OpenFrame client. See the verified source file: [token_refresh_run_manager.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/token_refresh_run_manager.rs).

## Purpose And Responsibilities

The module is a scheduling and coordination layer. It does not implement authentication itself. Its responsibilities are to:

- Start a long-lived asynchronous refresh loop.
- Refresh once at startup, before dependent tools connect.
- Schedule the next refresh from the token lifetime.
- Refresh early enough to avoid using an expiring token.
- Use a sleep-aware boot clock so deadlines remain meaningful across suspend, sleep, and hibernation.
- Pause normal scheduling while the client is suspended.
- Retry failed or timed-out refresh calls without a hot loop.
- Warn when the device clock differs materially from the server clock.

`AgentAuthService` owns token acquisition and persistence. `DeactivationService` owns suspension state and suspension probe pacing.

## Module Context

The module is part of the services layer in the OpenFrame client core. Its direct collaborators are:

- `AgentAuthService`, which exposes `reauthenticate()` and falls back from refresh-token authentication to client-credentials authentication.
- `DeactivationService`, which exposes suspension state and the next probe delay.
- `AgentTokenResponse`, which contains the access token and optional `expires_in` value.
- `openframe_common::auth::jwt`, which extracts JWT timing claims.
- Tokio timers and task execution, which provide asynchronous scheduling and bounded refresh calls.

```mermaid
flowchart LR
    App["OpenFrame Client"] --> Manager["Token Refresh Run Manager"]
    Manager --> Auth["Agent Auth Service"]
    Auth --> Token["Agent Token Response"]
    Auth --> Shared["Encrypted Shared Token State"]
    Manager --> Deactivation["Deactivation Service"]
    Manager --> Jwt["JWT Timing Claims"]
```

## Public API

### `TokenRefreshRunManager`

`TokenRefreshRunManager` stores an `AgentAuthService`, a shared reference to `DeactivationService`, and private refresh timing configuration. The type is clonable so it can be passed into client startup code without transferring ownership of its collaborators.

### `new`

```rust
pub fn new(
    auth_service: AgentAuthService,
    deactivation: Arc<DeactivationService>,
) -> Self
```

The constructor captures the authentication and suspension services and initializes production refresh timing through `RefreshTiming::default()`.

### `start`

```rust
pub fn start(&self)
```

`start` logs the startup event and spawns the refresh loop with `tokio::spawn`. It returns immediately; refresh work is performed asynchronously in the spawned task. Calling code should therefore treat this method as task launch rather than as a synchronous refresh operation.

## Refresh Timing Model

The default timing policy is deliberately defensive:

| Setting | Default | Meaning |
| --- | --- | --- |
| Refresh margin | 5 minutes | Normal lead time before token expiration |
| Minimum lead | 30 seconds | Lead time for short-lived tokens |
| Fallback interval | 30 minutes | Used when token lifetime cannot be determined |
| Maximum token lifetime | 24 hours | Caps an untrusted or unreasonable lifetime claim |
| Minimum interval | 60 seconds | Prevents repeated refreshes in a hot loop |
| Wait slice | 60 seconds | Rechecks the sleep-aware clock periodically |
| Retry interval | 60 seconds | Delay after a failed refresh attempt |
| Reauthentication timeout | 30 seconds | Maximum duration of one authentication call |

For a successful refresh, the manager determines the token lifetime using both available sources when possible:

1. Read the positive `expires_in` value from `AgentTokenResponse`.
2. Read the JWT lifetime derived from `exp - iat`.
3. If both exist, use the shorter lifetime.
4. Cap the result at 24 hours.
5. Subtract the normal five-minute margin, or the 30-second minimum lead for short-lived tokens.
6. Enforce the 60-second minimum interval.

If neither lifetime source is available, the manager logs a warning and schedules the next attempt using the 30-minute fallback interval.

```mermaid
flowchart TD
    Refresh["Successful Reauthentication"] --> Claims["Read expires_in and JWT Claims"]
    Claims --> Both{{"Both Lifetimes Available?"}}
    Both -->|"Yes"| Shorter["Choose Shorter Lifetime"]
    Both -->|"No"| One["Use Available Lifetime"]
    Shorter --> Cap["Cap at 24 Hours"]
    One --> Cap
    Cap --> Lead["Subtract Refresh Lead"]
    Lead --> Floor["Apply 60-Second Minimum"]
    Floor --> Schedule["Schedule on Boot Clock"]
    Both -->|"Neither"| Fallback["Use 30-Minute Fallback"]
    Fallback --> Schedule
```

## Runtime Process

The refresh task begins with an immediately due schedule. This is intentional: the manager cannot safely infer the remaining lifetime of a persisted token without relying on the device wall clock, and the encrypted shared token must be refreshed before tools use it.

After each successful refresh, the manager schedules the next deadline from the boot-clock timestamp captured when the request was sent. Network latency therefore reduces the remaining lead rather than extending the server-granted lifetime.

```mermaid
sequenceDiagram
    participant Manager as Token Refresh Run Manager
    participant Auth as Agent Auth Service
    participant Deactivation as Deactivation Service
    participant Shared as Shared Token State
    Manager->>Auth: reauthenticate()
    Auth->>Shared: update refreshed token state
    Auth-->>Manager: AgentTokenResponse
    Manager->>Manager: derive lifetime and next deadline
    Manager->>Deactivation: check suspension state
    Manager-->>Manager: wait until deadline
```

## Suspension Handling

Suspension changes the loop from normal expiration-based scheduling to probe-based recovery:

1. The manager checks `is_suspended()`.
2. It awaits `next_probe_delay()` from `DeactivationService`.
3. It sleeps for that delay.
4. It attempts bounded reauthentication.
5. A successful response produces a new normal refresh schedule.
6. While suspension remains active, the manager continues using the suspension probe path.

If suspension begins while the manager is waiting for a normal deadline, the wait exits early and the loop transfers to the probe path. If suspension begins during a retry sequence, the retry sequence is abandoned in favor of the same probe path.

## Failure And Retry Behavior

Each call to `reauthenticate()` is wrapped in a 30-second timeout. The manager distinguishes two failure classes for logging:

- An authentication error is logged as a failed proactive refresh.
- A timeout is logged with the configured timeout duration.

Both cases wait 60 seconds before retrying. A successful response replaces the schedule. This keeps transient authentication failures recoverable while preventing an immediately repeating request loop.

The manager does not independently mark the client suspended. Suspension decisions remain centralized in `DeactivationService`.

## Clock And Sleep Semantics

The manager uses two clocks for different purposes:

- The boot clock determines elapsed-time deadlines. On Linux it uses `CLOCK_BOOTTIME`; on Apple platforms it uses `CLOCK_MONOTONIC`; other platforms use a process-relative `Instant` fallback.
- UTC wall-clock time is captured only for comparing the device timestamp with the token’s `iat` claim.

The wait is divided into slices. Tokio sleeps for at most one slice, then the manager rereads the boot clock. This compensates for timer behavior on platforms where a Tokio `Instant`-based wait can stop advancing during sleep.

If the absolute difference between the device timestamp and the token’s issued-at timestamp is at least five minutes, the manager emits a warning. It still bases scheduling on the token lifetime rather than on the potentially inaccurate wall clock.

## Component Interaction

```mermaid
flowchart TD
    Start["start()"] --> Spawn["Spawn Background Task"]
    Spawn --> Suspended{{"Client Suspended?"}}
    Suspended -->|"Yes"| Probe["Wait for Suspension Probe"]
    Probe --> Reauth["Bounded Reauthentication"]
    Suspended -->|"No"| Wait["Wait for Scheduled Deadline"]
    Wait --> SuspendedAgain{{"Suspended During Wait?"}}
    SuspendedAgain -->|"Yes"| Probe
    SuspendedAgain -->|"No"| Reauth
    Reauth --> Success{{"Refresh Succeeded?"}}
    Success -->|"Yes"| Reschedule["Calculate and Store New Schedule"]
    Success -->|"No"| Retry["Wait Retry Interval"]
    Retry --> Suspended
    Reschedule --> Suspended
```

## Safety Invariants

The implementation preserves several important invariants:

- **No immediate expiration scheduling:** the refresh lead and minimum interval prevent a successful refresh from being scheduled at the current instant under normal conditions.
- **No unbounded lifetime:** token lifetimes are capped before conversion into timer durations.
- **No indefinite authentication call:** every reauthentication attempt has a timeout.
- **No refresh storm after malformed claims:** unknown lifetime claims use a fixed fallback interval.
- **No suspension bypass:** normal waits and retry loops both recheck suspension state.
- **No wall-clock dependency for deadlines:** refresh deadlines use boot time, while wall-clock skew is diagnostic only.

## Operational Observability

The manager emits structured or contextual tracing messages for:

- Startup of the proactive refresh task.
- The next normal refresh delay.
- Suspension and the next suspension probe.
- Successful token refresh and shared-token update.
- Authentication failures and retry delays.
- Authentication timeouts.
- Unknown token lifetime fallback.
- Significant device/server clock skew.

These messages are useful for distinguishing token-lifetime calculation issues, network or authentication failures, suspension behavior, and clock configuration problems.

## Source Components

The module’s documented core components are:

- `TokenRefreshRunManager`
- `new`
- `start`

Supporting scheduling types and functions such as `RefreshTiming`, `RefreshSchedule`, and `schedule_after_refresh` are private implementation details in the same source file. They define the timing policy but are not part of the public module API.

## Limitations And Integration Notes

- `start` does not return a task handle, so lifecycle control of the spawned task is not exposed through this API.
- Refresh timing is configured internally through `RefreshTiming::default()` rather than through public constructor parameters.
- The manager depends on `AgentAuthService` to update the shared token state; callers should not assume that `TokenRefreshRunManager` directly writes credentials.
- The module coordinates with suspension state but does not itself define the client’s deactivation policy.
