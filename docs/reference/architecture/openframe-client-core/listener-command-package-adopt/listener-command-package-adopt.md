# Listener Command Package Adopt

The Listener Command Package Adopt module handles package-adoption commands received by an OpenFrame client. It is a thin command-layer adapter: it accepts a `PackageAdoptMessage`, records the delivery with the package-adoption worker, and returns a deferred outcome so the worker can complete the operation asynchronously.

The implementation is provided by the OpenFrame OSS Library `openframe_agent_lib` and runs as part of this repository's OpenFrame client. The source is [package_adopt.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/listener/command/package_adopt.rs).

## Purpose And Scope

Listener Command Package Adopt connects the command listener to the package-manager adoption service. Its responsibilities are deliberately narrow:

- Declare the command kind and its machine-scoped NATS subject.
- Accept every syntactically valid package-adoption command at the listener boundary.
- Report outstanding delivery identifiers during listener recovery.
- Enqueue accepted work in the `PackageAdoptRunner`.
- Return `Outcome::Deferred`, leaving completion and status publication to the asynchronous adoption workflow.

The module does not detect package managers, install or replace binaries, decide whether a package can be adopted, or publish the final adoption status directly. Those concerns belong to the package-manager adoption service and its supporting models and publishers.

## Position In The Client Architecture

The module belongs to the OpenFrame client command-listener layer. It consumes shared command abstractions and package-adoption models from the library, then delegates execution to the package-manager adoption runner.

```mermaid
flowchart LR
    Backend["OpenFrame Backend"] -->|"Package adoption command"| Subject["machine.<machine_id>.<package_adopt_kind>"]
    Subject --> Listener["Command Listener"]
    Listener --> Handler["PackageAdoptHandler"]
    Handler --> Runner["PackageAdoptRunner"]
    Runner --> Worker["Package Adoption Worker"]
    Worker --> Managers["Package Manager Operations"]
    Worker --> Status["Package Adoption Status"]
    Status --> Result["Machine Status Subject"]
```

The handler is supplied with a shared, reference-counted runner. This keeps command dispatch independent from worker lifetime and allows the runner to own queueing, execution, timeout, and completion behavior.

## Core Components

### PackageAdoptHandler

`PackageAdoptHandler` is a cloneable command handler containing one dependency:

- `runner: Arc<PackageAdoptRunner>` — the asynchronous package-adoption queue and worker coordinator.

Its constructor is `PackageAdoptHandler::new(runner)`. No additional configuration is held by the handler, and the handler has no mutable command-specific state.

### Command Handler Contract

The handler implements the shared `CommandHandler` trait with these values and operations:

| Contract element | Behavior |
|---|---|
| `Command` | `PackageAdoptMessage` |
| `Guard` | Unit value `()` |
| `KIND` | `PACKAGE_ADOPT_KIND` |
| `DEFERRED_TYPE` | `Some(PACKAGE_ADOPT_DELIVERY_TYPE)` |
| `subject(machine_id)` | `machine.<machine_id>.<PACKAGE_ADOPT_KIND>` |
| `begin(...)` | `Begin::Accepted(())` |
| `owed_deliveries(machine_id)` | Delegates to `runner.owed()` |
| `run(...)` | Delegates to `runner.submit(...)`, then returns `Outcome::Deferred` |

The handler does not enable sequencing, agent restart handling, or agent removal. It therefore uses the default command-handler behavior for those capabilities.

## Command And Delivery Data

### PackageAdoptMessage

The command payload contains:

| Field | Role |
|---|---|
| `request_id` | Correlates the adoption request with later status reporting. |
| `package` | Identifies the package to adopt through a `PackageRef`. Supported variants include Winget, Brew, and Choco references. |
| `bundle_id` | Optional application bundle identifier used when the target package is associated with a bundle. |

The command is transported together with a `DeliveryRef`. The delivery reference supplies the delivery type, target identifier, dispatch identifier, and optional sequence. The handler preserves the complete delivery reference when submitting work to the runner.

### Delivery Identity And Subjects

The handler derives its inbound subject from the machine identifier and the package-adoption command kind:

```text
machine.<machine_id>.<PACKAGE_ADOPT_KIND>
```

The deferred delivery type is declared as `PACKAGE_ADOPT_DELIVERY_TYPE`. This declaration allows the command listener to distinguish work that is still expected to produce a later answer from commands that finish inside the handler.

The eventual adoption status model provides a machine-scoped status subject through `package_adopt_status_subject(machine_id)`:

```text
machine.<machine_id>.<PACKAGE_ADOPT_STATUS_KIND>
```

The exact wire values of the constants are defined by the library models and are intentionally not duplicated in this module.

## Processing Flow

```mermaid
sequenceDiagram
    participant Backend as OpenFrame Backend
    participant Listener as Command Listener
    participant Handler as PackageAdoptHandler
    participant Runner as PackageAdoptRunner
    participant Worker as Adoption Worker
    participant Status as Status Publisher

    Backend->>Listener: Deliver PackageAdoptMessage and DeliveryRef
    Listener->>Handler: begin(command)
    Handler-->>Listener: Begin::Accepted(())
    Listener->>Handler: owed_deliveries(machine_id) during recovery
    Listener->>Handler: run(machine_id, delivery, command, ())
    Handler->>Runner: submit(machine_id, delivery, command)
    Runner-->>Handler: Queue notification
    Handler-->>Listener: Outcome::Deferred
    Listener-->>Backend: Deferred delivery remains outstanding
    Worker->>Runner: Consume queued adoption job
    Worker->>Status: Publish adoption result
    Status-->>Backend: PackageAdoptStatusMessage
```

The handler's `run` method is intentionally non-blocking with respect to package operations. `PackageAdoptRunner::submit` places a job in its waiting queue and notifies the worker. The handler then returns immediately with `Outcome::Deferred`.

## Lifecycle And Recovery

The runner exposes a separate `start` operation. It uses an atomic started flag so only one adoption worker is launched. A repeated start attempt logs that the worker is already started and does not create another worker.

The command listener starts its recovery sequence before subscribing to command traffic. For deferred handlers, `owed_deliveries` supplies the dispatch identifiers that are still waiting for completion. The package-adoption runner obtains these identifiers from both:

- Jobs waiting in its queue.
- The currently running job collection.

This coordination prevents a queued or active adoption from being incorrectly treated as orphaned when the command listener reconnects or the client restarts.

```mermaid
flowchart TD
    Start["Client starts"] --> Recover["Command listener recovers pending deliveries"]
    Recover --> Owed["PackageAdoptHandler.owed_deliveries()"]
    Owed --> Queue["Runner returns waiting and running dispatch IDs"]
    Queue --> Subscribe["Listener subscribes to package-adoption subject"]
    Subscribe --> Receive["Receive new command"]
    Receive --> Submit["Submit job to runner"]
    Submit --> Deferred["Return deferred outcome"]
    Deferred --> Complete["Worker completes adoption and reports status"]
```

## Adoption State Model

The handler itself does not construct the final state. The downstream adoption workflow reports a `PackageAdoptStatusMessage` containing an event identifier, request identifier, machine identifier, timestamp, state, and human-readable message.

The state can be represented as:

```mermaid
stateDiagram-v2
    [*] --> Queued
    Queued --> Running: Worker claims job
    Running --> Done: Adoption succeeds
    Running --> Failed: Adoption cannot complete
    Done --> [*]
    Failed --> [*]
```

A successful state carries an `AdoptOutcome` such as:

- `AdoptedInPlace` — the existing installation was adopted without reinstalling.
- `Reinstalled` — the package was reinstalled as part of adoption.
- `AlreadyManaged` — the package was already under management.

A successful result also records whether a restart is required. A failed state carries an `AdoptFailReason` defined by the library's package-adoption status model.

## Responsibilities Of Adjacent Components

The module relies on adjacent library components without reproducing their implementation:

| Component | Responsibility in the flow |
|---|---|
| `CommandHandler` | Defines command kind, admission, execution, deferred completion, and recovery hooks. |
| `CommandListener` | Receives machine-scoped commands, invokes the handler, and recovers deferred deliveries. |
| `PackageAdoptMessage` | Defines the request identifier, package reference, and optional bundle identifier. |
| `PackageRef` | Identifies the package-manager-specific target. |
| `PackageAdoptRunner` | Queues adoption jobs, tracks waiting and running dispatches, and runs the asynchronous workflow. |
| `PackageAdoptStatusMessage` | Carries the eventual adoption result back to the machine-scoped status channel. |
| `NatsMessagePublisher` | Provides the client-side NATS publication mechanism used by downstream reporting services. |

These components are supplied by the OpenFrame OSS Library dependency pinned by this repository as `openframe_agent_lib` version `v0.0.5`.

## Error And Completion Semantics

Admission is unconditional at this layer: `begin` always returns `Begin::Accepted(())`. That means validation or operational rejection is not performed by `PackageAdoptHandler` itself.

Once accepted, the handler always returns `Outcome::Deferred` after queue submission. The distinction is important:

- `Outcome::Done` would mean the handler completed the command synchronously.
- `Outcome::Failed` would mean the handler directly rejected or failed the command.
- `Outcome::Deferred` means the runner owns completion and must produce the later result.

Operational failures, package-manager support decisions, adoption outcomes, and timeout handling therefore belong to the runner and package-manager service rather than to the command adapter.

## Concurrency Characteristics

The design separates command intake from package operations:

1. The handler is cloneable and safe to share across listener tasks because its runner is held behind `Arc`.
2. `submit` locks the runner queue only long enough to append a job.
3. The queue notification wakes the adoption worker.
4. `owed` inspects waiting and running work to support recovery.
5. The runner's atomic started flag prevents duplicate workers.

The delivery reference is cloned before queueing, so the worker receives the dispatch identity and delivery metadata required for deferred completion.

## Operational Considerations

When diagnosing a package-adoption request, inspect the system in this order:

1. Confirm that the client is subscribed to the machine-scoped package-adoption subject.
2. Confirm that the command was admitted by the listener and submitted to the runner.
3. Check whether the dispatch identifier appears in the runner's waiting or running set.
4. Check package-manager support and package presence decisions in the adoption service.
5. Check the eventual package-adoption status message and its request identifier.
6. If the client reconnects, verify that the dispatch identifier is recovered rather than reported as orphaned.

The handler has no user-facing configuration of its own. Configuration affecting NATS connectivity, machine identity, package-manager support, or reporting is owned by the surrounding client services.

## Source And Version Boundary

The command adapter is maintained in the OpenFrame OSS Library rather than in this tenant repository. This repository consumes the library artifact and runs the client code that assembles it. When behavior changes are required, compare the deployed library version with the source revision linked above and inspect the package-manager adoption service and status models before changing the tenant integration.
