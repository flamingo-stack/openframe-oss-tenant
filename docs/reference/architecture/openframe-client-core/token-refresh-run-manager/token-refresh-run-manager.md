# Token Refresh Run Manager

The Token Refresh Run Manager is a background component of the Rust OpenFrame client. It proactively renews the agent access token before expiration, updates the shared encrypted token used by connected tools, and coordinates refresh behavior with the client deactivation state.

The implementation is provided by the `openframe_agent_lib` artifact in the OpenFrame OSS Library and is run by this repository's OpenFrame client. The source file is [`token_refresh_run_manager.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/token_refresh_run_manager.rs).

## Purpose and Responsibilities

The Token Refresh Run Manager keeps authentication usable during a long-running client session without requiring a NATS reconnect. Its responsibilities are:

- Start an independent asynchronous refresh loop.
- Refresh once immediately when the loop starts.
- Derive the next refresh deadline from the server-issued token lifetime.
- Prefer the shorter lifetime from `expires_in` and the JWT `exp - iat` claims.
- Refresh before expiration using a normal margin or a short-token lead time.
- Prevent hot loops with a minimum interval between refreshes.
- Retry failed or timed-out refreshes at a controlled interval.
- Pause normal scheduling while the client is suspended or deactivated.
- Probe for recovery through the deactivation service while suspended.
- Use a boot-duration clock so elapsed time continues across sleep and hibernation on supported platforms.
- Warn when the device wall clock differs materially from the server-issued token clock.

## Position in the Client

The manager is a service-level coordinator. It does not perform authentication itself and does not persist token data directly. Instead, it delegates renewal to `AgentAuthService`, which owns the reauthentication operation and the resulting token update. `DeactivationService` controls whether the client is currently suspended and supplies the next recovery-probe delay.

```mermaid
flowchart LR
    ClientRuntime["OpenFrame Client Runtime"] --> Manager["Token Refresh Run Manager"]
    Manager --> Auth["Agent Auth Service"]
    Auth --> Token["Agent Token Response"]
    Auth --> Shared["shared_token.enc"]
    Manager --> Deactivation["Deactivation Service"]
    Deactivation --> Gateway["Gateway Availability and Suspension State"]
```

## Module API

### `TokenRefreshRunManager`

`TokenRefreshRunManager` is cloneable and stores three pieces of state:

- An `AgentAuthService` used to reauthenticate.
- An `Arc<DeactivationService>` used to observe suspension and obtain probe delays.
- A private `RefreshTiming` value containing production scheduling and timeout parameters.

### `new`

```rust
pub fn new(
    auth_service: AgentAuthService,
    deactivation: Arc<DeactivationService>,
) -> Self
```

The constructor stores the authentication and deactivation dependencies and initializes the default refresh timing configuration.

### `start`

```rust
pub fn start(&self)
```

`start` clones the required dependencies and launches the refresh loop with `tokio::spawn`. It returns immediately; lifecycle work continues in the spawned asynchronous task.

The method does not expose a join handle or an explicit stop method. The task therefore follows the lifetime and shutdown behavior of the Tokio runtime that owns it.

## Refresh Timing Model

The manager uses the following default values:

| Setting | Default | Role |
| --- | ---: | --- |
| Refresh margin | 5 minutes | Normal lead time before token expiration |
| Minimum lead | 30 seconds | Lead time for tokens whose lifetime is at most the normal margin |
| Fallback interval | 30 minutes | Used when no usable lifetime can be determined |
| Maximum token lifetime | 24 hours | Caps a lifetime read from token claims |
| Minimum refresh interval | 60 seconds | Prevents repeated refreshes in a hot loop |
| Wait slice | 60 seconds | Rechecks the boot clock during long waits |
| Retry interval | 60 seconds | Delay between failed refresh attempts |
| Reauthentication timeout | 30 seconds | Maximum duration of one refresh call |

The values are held in `RefreshTiming`. The code also contains test support that can shrink these intervals so the real loop can be exercised at millisecond scale.

### Lifetime Selection

After a successful refresh, the manager evaluates two possible lifetime sources:

1. The positive `expires_in` value returned with the response.
2. The JWT lifetime calculated from `exp - iat`.

When both values are available, the shorter value wins. This prevents either claim from independently extending the refresh interval beyond the other claim's boundary. The selected lifetime is capped at 24 hours.

```mermaid
flowchart TD
    Response["Agent Token Response"] --> Declared["Read positive expires_in"]
    Response --> Claims["Read JWT exp and iat"]
    Declared --> Both{{"Both lifetimes available?"}}
    Claims --> Both
    Both -->|"Yes"| Shorter["Select shorter lifetime"]
    Both -->|"No"| One["Select available lifetime"]
    Shorter --> Cap["Cap at maximum TTL"]
    One --> Cap
    Cap --> Lead["Subtract refresh lead"]
    Lead --> Floor["Apply minimum interval"]
    Floor --> Deadline["Schedule next refresh"]
    Response --> Unknown{{"Usable lifetime absent?"}}
    Unknown -->|"Yes"| Fallback["Use fallback interval"]
    Fallback --> Deadline
```

### Refresh Lead

For tokens with a lifetime greater than five minutes, the manager refreshes five minutes before expiration. For shorter-lived tokens, it uses a 30-second lead instead of subtracting the full five-minute margin.

The resulting delay is calculated as:

```text
refresh delay = max(token lifetime - refresh lead, minimum refresh interval)
```

If neither `expires_in` nor a usable JWT lifetime is available, the manager logs a warning and schedules the fallback interval.

## Boot-Clock Scheduling

The manager deliberately does not use a plain Tokio or Rust `Instant` as its sole deadline clock. On macOS and Linux, the relevant monotonic clock behavior can omit sleep or hibernation time. A deadline based only on that clock could therefore be delayed by the duration of a machine nap.

The private `boot_clock::now` function provides a duration that continues across sleep on the supported platforms:

- Linux uses `CLOCK_BOOTTIME`.
- Apple platforms use `CLOCK_MONOTONIC`, which the implementation documents as continuing through sleep.
- Other platforms use a process-relative `Instant` fallback. Windows is documented in the source as counting through standby and hibernation for its performance counter.

`RefreshSchedule` stores the next deadline as a boot-clock duration. Its `wait` method sleeps in slices no longer than 60 seconds, then re-reads the boot clock. This allows the deadline to be corrected after a suspend or hibernation event and also lets the deactivation state interrupt the wait.

```mermaid
sequenceDiagram
    participant Manager as Token Refresh Run Manager
    participant Clock as Boot Clock
    participant Timer as Tokio Timer
    participant State as Deactivation Service

    Manager->>Clock: Read current boot duration
    Manager->>State: Check suspension
    State-->>Manager: Active or suspended
    Manager->>Timer: Sleep for remaining time or wait slice
    Timer-->>Manager: Wake
    Manager->>Clock: Re-read boot duration
    Manager->>State: Check suspension again
    State-->>Manager: Continue or interrupt wait
```

## Normal Refresh Flow

When the client is active, `start` follows this sequence:

1. Create an immediate `RefreshSchedule` so the first refresh occurs without trusting the age of the stored token.
2. Wait until the schedule is due, checking for suspension during the wait.
3. Capture both the wall-clock send time and boot-clock send time.
4. Call `AgentAuthService::reauthenticate` with a 30-second timeout.
5. On success, derive the next schedule from the response and log that the access token was refreshed.
6. On an authentication error or timeout, log the failure, wait 60 seconds, and retry.
7. If suspension begins during retries, abandon the normal retry loop and return to the suspension-probe path.

```mermaid
flowchart TD
    Start["Start manager"] --> Immediate["Schedule immediate refresh"]
    Immediate --> Wait["Wait until deadline or suspension"]
    Wait --> Suspended{{"Suspended?"}}
    Suspended -->|"Yes"| Probe["Use deactivation probe path"]
    Suspended -->|"No"| Send["Record wall and boot send times"]
    Send --> Reauth["Call reauthenticate with timeout"]
    Reauth --> Success{{"Refresh succeeded?"}}
    Success -->|"Yes"| Reschedule["Calculate next schedule"]
    Reschedule --> Wait
    Success -->|"No"| Retry["Wait retry interval"]
    Retry --> SuspendedAgain{{"Suspended during retry?"}}
    SuspendedAgain -->|"Yes"| Probe
    SuspendedAgain -->|"No"| Reauth
    Probe --> ProbeWait["Wait for next recovery probe"]
    ProbeWait --> ProbeAuth["Attempt bounded reauthentication"]
    ProbeAuth --> ProbeResult{{"Probe succeeded?"}}
    ProbeResult -->|"Yes"| Reschedule
    ProbeResult -->|"No"| ProbeWait
```

## Suspension and Recovery Behavior

`DeactivationService` is the control point for suspended operation. The manager treats suspension differently from an ordinary refresh failure:

- While suspended, it does not use the normal token-expiration schedule.
- It waits for `next_probe_delay()` from the deactivation service.
- After the delay, it attempts a bounded reauthentication.
- A successful probe produces a new schedule from the returned token.
- A failed probe leaves the manager in the suspension-probe loop.
- If suspension starts while the manager is waiting or retrying, the current schedule is reset to immediate and control moves to the probe path.

This design makes the refresh loop the single backoff probe while suspended, as described by the implementation comments. It avoids competing retry mechanisms for the same recovery condition.

## Clock-Skew Detection

The manager compares the device wall-clock timestamp captured immediately before reauthentication with the token's `iat` claim. If the absolute difference is at least five minutes, it logs a warning that the device clock differs from the server clock.

The warning does not replace token-based scheduling. The next refresh deadline continues to use the token lifetime and the boot-clock send timestamp. This means a wall-clock adjustment can produce diagnostics without allowing an unreliable device clock to stretch the refresh interval.

## Error Handling and Safety Guards

The implementation contains several safeguards around refresh reliability:

- **Bounded network call:** Each reauthentication call is wrapped in a 30-second timeout.
- **Controlled retry:** Errors and timeouts retry after a fixed interval rather than spinning.
- **Suspension handoff:** Retries stop when deactivation begins.
- **Lifetime validation:** Non-positive `expires_in` values are ignored.
- **Claim agreement:** When both lifetime sources exist, the shorter is used.
- **Lifetime cap:** A token cannot schedule a timer beyond the configured maximum TTL.
- **Minimum interval:** Even an unusually short lifetime cannot cause a refresh loop faster than the configured floor.
- **Fallback scheduling:** Missing or unusable lifetime information uses a predictable fallback interval.
- **Clock arithmetic protection:** Deadline calculations use saturating duration operations.

## Component Interactions

| Component | Interaction with Token Refresh Run Manager | Responsibility boundary |
| --- | --- | --- |
| `AgentAuthService` | Provides `reauthenticate()` and returns `AgentTokenResponse` | Performs authentication and token persistence, including the shared token update described by the manager logs |
| `DeactivationService` | Provides suspension state and recovery-probe delays | Determines whether the client is suspended and how recovery should be probed |
| `AgentTokenResponse` | Supplies `access_token` and optional `expires_in` | Carries the newly issued token and declared lifetime |
| JWT time helper | Extracts token timing claims | Supplies `iat`, `exp`, and derived token lifetime information |
| Tokio runtime | Hosts the spawned task and timers | Provides asynchronous execution and sleeping |
| Boot clock | Supplies sleep-aware elapsed time | Keeps refresh deadlines aligned with real elapsed machine time |

## Startup and Lifecycle Considerations

The first schedule is intentionally immediate. The manager cannot safely infer how long the persisted token has already been valid without relying on the device wall clock, and the implementation requires `shared_token.enc` to be valid before tools connect.

Because `start` spawns the loop and does not return a task handle, callers should start it as part of the client service initialization sequence and keep the Tokio runtime alive for the duration of the client process. Shutdown behavior is consequently governed by runtime shutdown rather than a manager-specific cancellation API.

## Observability

The manager uses tracing at several levels:

- `info` when the manager starts.
- `info` after a successful proactive refresh.
- `debug` for the next scheduled delay and suspension probe delay.
- `warn` when token lifetime is unknown or clock skew reaches the warning threshold.
- `error` when reauthentication fails or times out.

These messages make it possible to distinguish normal scheduling, suspended recovery, token-lifetime ambiguity, authentication errors, and clock configuration problems.

## Testing Notes

The source declares a separate test module in `token_refresh_run_manager_tests.rs`. The timing structure is designed so tests can reduce production intervals and exercise the actual scheduling loop at millisecond scale. The production manager itself still uses the default five-minute lead, one-minute retry floor, and thirty-second authentication timeout.

## Source Reference

The implementation and its adjacent tests are maintained in the OpenFrame OSS Library. This repository runs that client library artifact rather than defining a second local implementation:

- [Token Refresh Run Manager source](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/token_refresh_run_manager.rs)

The source belongs to the `openframe_agent_lib` client artifact and is consumed at the OpenFrame OSS Tenant's pinned library version. Configuration and deployment details should be read from the client runtime that constructs and starts this manager.
