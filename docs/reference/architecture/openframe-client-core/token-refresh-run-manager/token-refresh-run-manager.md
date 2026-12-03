# Token Refresh Run Manager

The Token Refresh Run Manager is a background scheduler in the OpenFrame client core. It proactively renews the agent access token before expiration, updates the shared encrypted token used by connected tools, and coordinates refresh attempts with client deactivation state.

The implementation is supplied by the OpenFrame OSS Library's `openframe_agent_lib` artifact and runs inside this repository's OpenFrame client. The source file is [token_refresh_run_manager.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/token_refresh_run_manager.rs).

## Purpose And Responsibilities

Token Refresh Run Manager has four primary responsibilities:

- Start one long-lived asynchronous refresh loop.
- Determine the next refresh deadline from the server-provided token lifetime.
- Refresh before the access token's `exp` claim while avoiding excessive requests.
- Pause normal scheduling during deactivation and use the deactivation probe path until authentication succeeds again.

The manager is intentionally independent of NATS reconnects. A successful reauthentication updates the persisted shared token through `AgentAuthService`, allowing tools to continue using a valid token without requiring a NATS connection cycle.

## Module Context

The manager belongs to the OpenFrame client service layer. `TokenRefreshRunManager` receives an `AgentAuthService` for authentication operations and a shared `DeactivationService` for suspension and recovery state.

```mermaid
flowchart LR
    ClientRuntime["OpenFrame Client Runtime"] --> Manager["Token Refresh Run Manager"]
    Manager --> Auth["Agent Auth Service"]
    Manager --> Deactivation["Deactivation Service"]
    Auth --> Token["Agent Token Response"]
    Auth --> Shared["shared_token.enc"]
    Shared --> Tools["Connected Tools"]
```

The broader client contains related authentication and configuration services, but this module's direct runtime dependencies are limited to the authentication service, deactivation service, token response model, JWT time parsing, Tokio scheduling, and tracing.

## Core Components

### Token Refresh Run Manager

`TokenRefreshRunManager` is a cloneable coordinator containing:

- `auth_service`: an `AgentAuthService` used to call `reauthenticate()`.
- `deactivation`: an `Arc<DeactivationService>` used to observe suspension and calculate probe delays.
- `timing`: internal production timing parameters held by `RefreshTiming`.

The manager does not expose a synchronous refresh operation. Its public lifecycle consists of construction with `new` and background-loop startup with `start`.

### Constructor

`TokenRefreshRunManager::new(auth_service, deactivation)` stores the supplied services and initializes `RefreshTiming` with production defaults. It does not perform network I/O, inspect the current token, or spawn a task.

### Start Method

`TokenRefreshRunManager::start()` clones its dependencies, logs startup, and spawns the refresh loop with `tokio::spawn`. The method returns immediately after scheduling the task.

The loop has no explicit shutdown handle. Its lifetime therefore follows the spawned Tokio task and the owning client runtime. Shutdown behavior must be provided by the surrounding runtime or task lifecycle management.

## Refresh Timing Model

The internal `RefreshTiming` configuration provides safety boundaries around token-derived scheduling:

| Setting | Default | Role |
| --- | ---: | --- |
| Refresh margin | 5 minutes | Refresh this long before normal token expiry. |
| Minimum lead | 30 seconds | Lead time for short-lived tokens. |
| Fallback interval | 30 minutes | Used when no usable lifetime can be derived. |
| Maximum token lifetime | 24 hours | Caps an untrusted or malformed lifetime claim. |
| Minimum interval | 60 seconds | Prevents a hot refresh loop. |
| Wait slice | 60 seconds | Rechecks the boot clock and suspension state periodically. |
| Retry interval | 60 seconds | Delay between failed refresh attempts. |
| Reauthentication timeout | 30 seconds | Caps each authentication request. |

For a token with a known lifetime, the next refresh delay is calculated as:

```text
refresh delay = max(token lifetime - lead time, minimum interval)
```

The lead time is normally five minutes. For tokens whose lifetime is five minutes or less, the manager uses a 30-second lead instead of repeatedly scheduling an immediately due refresh.

## Token Lifetime Resolution

After a successful refresh, the manager derives the lifetime using the most conservative available information:

1. Read `expires_in` from `AgentTokenResponse` when it is positive.
2. Parse JWT timing claims through `jwt::token_times_unix`.
3. Calculate the lifetime represented by `exp - iat` when both claims are usable.
4. If both values exist, use the shorter lifetime.
5. Cap the resulting lifetime at 24 hours.
6. If neither value is available, use the 30-minute fallback interval.

This prevents either a server-declared duration or a JWT claim from independently extending the refresh interval beyond the other signal. A missing or invalid lifetime does not stop the loop; it causes a warning and uses the fallback schedule.

```mermaid
flowchart TD
    Refresh["Successful Reauthentication"] --> Read["Read expires_in and JWT timing claims"]
    Read --> Both{{"Both lifetimes available?"}}
    Both -->|"Yes"| Shorter["Select the shorter lifetime"]
    Both -->|"No"| One["Use the available lifetime"]
    One --> Cap["Cap at 24 hours"]
    Shorter --> Cap
    Cap --> Lead["Subtract normal or short-token lead"]
    Lead --> Floor["Apply 60-second minimum interval"]
    Both -->|"Neither"| Fallback["Use 30-minute fallback"]
    Floor --> Schedule["Schedule next refresh"]
    Fallback --> Schedule
```

## Clock And Sleep Handling

The manager schedules deadlines on a boot-time clock rather than directly on wall-clock time. The platform-specific `boot_clock::now()` implementation is designed to continue advancing while the machine sleeps or hibernates:

- Linux uses `CLOCK_BOOTTIME`.
- Apple platforms use `CLOCK_MONOTONIC`, which continues through sleep unlike the platform's uptime clock.
- Other platforms use a process-relative `Instant` fallback; Windows' documented performance counter is expected to continue through standby and hibernation.

The `RefreshSchedule` stores a boot-clock deadline. Its `wait` method slices long waits into at most 60-second Tokio sleeps and rereads the boot clock after each slice. This compensates for Tokio timer behavior on platforms where a normal monotonic timer can stop advancing during system sleep.

Wall-clock time is used only for the clock-skew diagnostic. The refresh deadline itself is based on the token lifetime and the boot clock, so wall-clock changes do not move the scheduled refresh.

## Main Processing Flow

The first schedule is immediately due. This causes the manager to refresh once at startup because the remaining lifetime of a persisted token cannot safely be inferred without trusting the device clock, and the shared token must be valid before tools connect.

```mermaid
sequenceDiagram
    participant Runtime as Client Runtime
    participant Manager as Token Refresh Run Manager
    participant Deactivation as Deactivation Service
    participant Auth as Agent Auth Service
    participant Token as Shared Token Storage

    Runtime->>Manager: start()
    Manager->>Manager: Create immediately due schedule
    Manager->>Deactivation: Check suspension state
    Deactivation-->>Manager: Active
    Manager->>Auth: reauthenticate()
    Auth->>Token: Update shared token
    Auth-->>Manager: AgentTokenResponse
    Manager->>Manager: Resolve lifetime and schedule deadline
    Manager->>Manager: Wait in boot-clock slices
    Manager->>Auth: reauthenticate()
    Auth->>Token: Update shared token
    Auth-->>Manager: AgentTokenResponse
    Manager->>Manager: Schedule next refresh
```

## Suspension And Deactivation Handling

Deactivation state changes the loop from normal expiry scheduling to recovery probing:

1. If the client is suspended, the manager asks `DeactivationService::next_probe_delay()` for the next probe delay.
2. It sleeps for that delay.
3. It attempts reauthentication with the normal 30-second timeout.
4. On success, it recalculates the schedule from the returned token response.
5. On failure or timeout, it continues the suspension probe loop.

While waiting for a normal refresh deadline, the manager checks suspension at every wait slice. If suspension begins, the wait returns early, the schedule is reset to immediately due, and the next loop iteration enters the deactivation probe path.

Suspension can also begin during a retry sequence. In that case, the retry loop stops, resets the schedule, and hands control to the suspension path rather than continuing normal retry traffic.

```mermaid
stateDiagram-v2
    [*] --> Scheduled
    Scheduled --> Refreshing: Deadline reached
    Scheduled --> SuspendedProbe: Deactivation becomes active
    Refreshing --> Scheduled: Refresh succeeds
    Refreshing --> Retrying: Error or timeout
    Retrying --> Refreshing: Retry interval elapsed
    Retrying --> SuspendedProbe: Deactivation becomes active
    SuspendedProbe --> SuspendedProbe: Probe fails
    SuspendedProbe --> Scheduled: Probe succeeds
```

## Failure Handling And Recovery

Each normal refresh attempt is wrapped in `tokio::time::timeout`:

- A successful call produces a new schedule and an informational log.
- An authentication error produces an error log and a retry after 60 seconds.
- A timeout produces an error log and the same retry delay.
- Suspension detected during retry transfers control to the deactivation probe path.

The retry loop continues until a refresh succeeds or suspension takes over. There is no retry-count limit in this module; the intended limiter is the retry interval combined with deactivation state and the enclosing client lifecycle.

## Clock-Skew Diagnostics

The manager compares the device wall-clock timestamp captured immediately before reauthentication with the token's freshly minted `iat` claim. If the absolute difference is at least five minutes, it emits a warning explaining that refresh timing still uses the token lifetime.

This diagnostic does not alter scheduling. It helps operators identify machines whose wall clock differs materially from the server while preserving a schedule based on token claims and the sleep-aware boot clock.

## Data And Control Relationships

```mermaid
flowchart TD
    Start["start()"] --> Spawn["Spawn asynchronous loop"]
    Spawn --> State{{"Deactivation active?"}}
    State -->|"Yes"| ProbeDelay["Read next probe delay"]
    ProbeDelay --> ProbeSleep["Sleep"]
    ProbeSleep --> ProbeAuth["Timed reauthentication"]
    ProbeAuth --> ProbeResult{{"Authentication succeeds?"}}
    ProbeResult -->|"Yes"| Derive["Derive lifetime and schedule"]
    ProbeResult -->|"No"| ProbeDelay
    State -->|"No"| Wait["Wait until boot-clock deadline"]
    Wait --> WaitState{{"Suspended while waiting?"}}
    WaitState -->|"Yes"| ProbeDelay
    WaitState -->|"No"| Refresh["Timed reauthentication"]
    Refresh --> Result{{"Authentication succeeds?"}}
    Result -->|"Yes"| Derive
    Result -->|"No"| Retry["Wait retry interval"]
    Retry --> State
    Derive --> Shared["Agent Auth Service updates shared token"]
    Shared --> State
```

## Operational Characteristics

- **Startup behavior:** One refresh is attempted immediately.
- **Refresh cadence:** Normally five minutes before expiry, subject to the minimum interval and token-lifetime cap.
- **Short-lived tokens:** Use a 30-second lead and a 60-second minimum interval.
- **Unknown lifetime:** Use a 30-minute fallback interval.
- **Request protection:** Every reauthentication call has a 30-second timeout.
- **Failure behavior:** Retry every 60 seconds until success or suspension.
- **Sleep behavior:** Deadlines continue to account for elapsed sleep time through the boot clock.
- **Clock changes:** Wall-clock changes affect only skew diagnostics, not the refresh deadline.
- **Concurrency:** `start()` creates an independent background task; callers should start the manager according to the client runtime's lifecycle conventions.

## Maintenance Considerations

When changing this module, preserve the following invariants:

- Never allow malformed or unbounded token claims to create an excessively distant deadline.
- Keep a nonzero minimum interval to prevent a hot loop for short or malformed tokens.
- Keep request timeouts around reauthentication so the task remains responsive to suspension and retries.
- Continue rereading the sleep-aware boot clock during waits.
- Preserve the handoff between normal scheduling and deactivation probing.
- Treat clock skew as an operational warning rather than a reason to disable token refresh.

The implementation is part of the `openframe_agent_lib` client artifact consumed at version `v0.0.5` by OpenFrame OSS Tenant. The service does not define an HTTP endpoint or a message subject; it operates as an internal client background task around the authentication service and persisted shared-token state.
