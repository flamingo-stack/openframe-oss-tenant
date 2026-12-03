# Listener Command Package Adopt

## Overview

The Listener Command Package Adopt module is the command-dispatch adapter for package-adoption requests received by an OpenFrame client. It connects the listener command framework to the package-manager adoption workflow without performing package operations itself.

The module is implemented in the OpenFrame OSS Library and consumed at runtime by the OpenFrame client in this repository. Its central type, `PackageAdoptHandler`, accepts a `PackageAdoptMessage`, delegates the request to `PackageAdoptRunner`, and returns a deferred command outcome so the package manager can complete the operation asynchronously.

Source implementation: [package_adopt.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/listener/command/package_adopt.rs)

## Responsibilities

The module has four focused responsibilities:

1. **Register the command kind** through `PACKAGE_ADOPT_KIND`.
2. **Derive the machine-specific subject** used to receive package-adoption commands.
3. **Restore outstanding work** by exposing adoption deliveries returned by `PackageAdoptRunner::owed`.
4. **Submit new work** to `PackageAdoptRunner` and tell the command listener that the result is deferred.

The handler deliberately does not contain package-manager logic, operating-system checks, installation commands, or status construction. Those concerns belong to the package-manager adoption service and its associated models.

## Position in the Client Architecture

The module sits between the generic command listener and the package-manager adoption runner. The listener supplies the machine identity, delivery metadata, and deserialized command. The handler supplies the command-specific routing and delegates execution to the runner.

```mermaid
flowchart LR
    CommandBus["Command Delivery"] --> CommandListener["Command Listener"]
    CommandListener --> PackageAdoptHandler["PackageAdoptHandler"]
    PackageAdoptHandler --> PackageAdoptRunner["PackageAdoptRunner"]
    PackageAdoptRunner --> PackageManager["Package Manager Adoption Workflow"]
    PackageAdoptRunner --> StatusFlow["Deferred Result and Status Flow"]
```

The handler is part of the `openframe-client-core` library supplied by the OpenFrame OSS Library. The repository consumes that library as the `openframe_agent_lib` Cargo artifact, while the implementation source is maintained in the library repository.

## Core Components

### `PackageAdoptHandler`

`PackageAdoptHandler` is a clonable command handler containing one dependency:

```rust
pub struct PackageAdoptHandler {
    runner: Arc<PackageAdoptRunner>,
}
```

The runner is stored behind `Arc` so the handler can be cloned and shared by the command-listener infrastructure while referring to the same adoption workflow state.

The handler implements the generic `CommandHandler` trait with these command-specific choices:

| Contract | Value | Meaning |
| --- | --- | --- |
| Command type | `PackageAdoptMessage` | Incoming payload for an adoption request |
| Guard type | `()` | No handler-specific pre-execution guard is required |
| Kind | `PACKAGE_ADOPT_KIND` | Identifies package-adoption commands |
| Deferred type | `Some(PACKAGE_ADOPT_DELIVERY_TYPE)` | The eventual response is represented by a deferred delivery |
| Sequencing | Default | The handler does not declare sequence-based dispatch behavior |
| Restart behavior | Default | The handler does not declare that adoption restarts the client |
| Removal behavior | Default | The handler does not remove the client after execution |

### `new`

`PackageAdoptHandler::new` accepts an `Arc<PackageAdoptRunner>` and returns a handler that uses that runner for all adoption requests. Construction therefore keeps dependency ownership outside the handler and makes the handler straightforward to register with the command listener.

### `subject`

The subject is generated from the machine identifier and the package-adoption kind:

```text
machine.<machine_id>.<package_adopt_kind>
```

The exact suffix is supplied by `PACKAGE_ADOPT_KIND`. This keeps subscription routing consistent with the command kind used by the wider listener framework.

### `begin`

`begin` always returns `Begin::Accepted(())`. There is no synchronous validation or reservation stage in this adapter. Any adoption-specific validation, support checks, conflicts, or execution decisions are deferred to the package-manager runner.

### `owed_deliveries`

`owed_deliveries` calls `PackageAdoptRunner::owed` and returns its set of delivery identifiers. The command listener uses this information when recovering deferred work, allowing outstanding adoption requests to remain associated with the handler across listener startup or reconnection.

### `run`

`run` receives the machine identifier, a `DeliveryRef`, the decoded `PackageAdoptMessage`, and the empty guard. It forwards the machine identifier, clones the delivery reference, and submits the command to `PackageAdoptRunner`:

```rust
self.runner.submit(machine_id, delivery.clone(), command);
Outcome::Deferred
```

The method does not await package adoption to completion. Returning `Outcome::Deferred` tells the command framework that completion will be reported later through the deferred delivery path identified by `PACKAGE_ADOPT_DELIVERY_TYPE`.

## Request Model

The command payload is `PackageAdoptMessage`:

| Field | Type | Role |
| --- | --- | --- |
| `request_id` | `String` | Correlates the adoption request with later processing and status |
| `package` | `PackageRef` | Identifies the package to adopt |
| `bundle_id` | `Option<String>` | Optional bundle or application grouping information |

The handler treats this structure as an opaque command payload. Package identity matching and package-manager-specific interpretation occur downstream.

## Delivery Model

The handler receives a `DeliveryRef` containing the metadata required to track the command:

| Field | Type | Role |
| --- | --- | --- |
| `delivery_type` | `String` | Identifies the delivery category |
| `target_id` | `String` | Identifies the target of the delivery |
| `dispatch_id` | `String` | Identifies the individual dispatch for correlation and recovery |
| `sequence` | `Option<i64>` | Optional ordering information |

The delivery reference is cloned before submission because the asynchronous runner owns the lifecycle after `run` returns. This preserves the command listener's ownership boundary while allowing the runner to record or publish the eventual result.

## Processing Flow

```mermaid
sequenceDiagram
    participant Bus as Command Bus
    participant Listener as Command Listener
    participant Handler as PackageAdoptHandler
    participant Runner as PackageAdoptRunner
    participant Manager as Package Manager

    Bus->>Listener: Deliver PackageAdoptMessage
    Listener->>Handler: begin(command)
    Handler-->>Listener: Accepted
    Listener->>Handler: run(machine_id, delivery, command, guard)
    Handler->>Runner: submit(machine_id, delivery, command)
    Handler-->>Listener: Deferred
    Runner->>Manager: Execute adoption workflow
    Manager-->>Runner: Adoption progress or completion
    Runner-->>Bus: Publish deferred result
```

The important boundary is between `submit` and the eventual result. The listener considers the command accepted for asynchronous processing, while the runner remains responsible for completing and reporting the adoption operation.

## Deferred Processing and Recovery

The handler declares `PACKAGE_ADOPT_DELIVERY_TYPE` as its deferred response type. Together with `owed_deliveries`, this creates a recovery contract:

1. A command is accepted and submitted to the runner.
2. The handler returns `Outcome::Deferred` instead of a final result.
3. The runner records or tracks the outstanding delivery.
4. On listener initialization, the handler reports outstanding delivery identifiers from `PackageAdoptRunner::owed`.
5. The command framework can reconcile deferred deliveries with later results.

This design avoids treating an asynchronously running package operation as a failed command merely because it outlives the initial message handler invocation.

```mermaid
stateDiagram-v2
    [*] --> Received
    Received --> Accepted: begin returns Accepted
    Accepted --> Submitted: runner.submit
    Submitted --> Deferred: run returns Deferred
    Deferred --> Completed: runner publishes result
    Deferred --> Recovered: owed delivery restored
    Recovered --> Completed: deferred work settles
    Completed --> [*]
```

## Interaction With Related Components

The module relies on the following neighboring responsibilities in the client architecture:

- **Command listener core**: Defines `CommandHandler`, `Begin`, `Outcome`, subscription subjects, and delivery lifecycle semantics.
- **Package-adopt model**: Defines `PackageAdoptMessage`, including the request identifier, package reference, and optional bundle identifier.
- **Package-manager adoption service**: Defines `PackageAdoptRunner`, including `submit`, `owed`, and the asynchronous adoption workflow.
- **Package-adopt status model**: Defines `PackageAdoptStatusMessage` and the adoption state and failure representations used when the deferred operation reports progress or completion.
- **Package reference model**: Defines `PackageRef`, which identifies the package selected for adoption.
- **Delivery model**: Defines `DeliveryRef`, which carries dispatch and correlation metadata into the runner.

The package-adoption handler should remain a thin adapter. Changes to package-manager behavior should be implemented in the adoption runner or its service dependencies rather than in command dispatch code.

## Error And Validation Boundaries

No explicit error path appears in this handler implementation:

- `begin` does not reject a command.
- `run` does not return a synchronous failure outcome.
- `submit` is invoked without awaiting a result.

Consequently, validation and failure reporting are downstream responsibilities. Maintainers should inspect `PackageAdoptRunner` and the package-adoption status model when changing behavior related to unsupported packages, missing package managers, adoption conflicts, command persistence, or failure reasons.

This separation also means that adding synchronous validation to `begin` would change the command lifecycle contract. Such a change should be coordinated with deferred-delivery recovery and status reporting.

## Operational Considerations

### Concurrency

The handler is `Clone`, and its runner is shared through `Arc`. The command listener may therefore hold multiple handler clones, but adoption state is centralized in the shared runner rather than duplicated per clone.

### Idempotency And Recovery

The handler itself does not deduplicate requests or compare package state. Delivery recovery is represented through `owed_deliveries`, while any adoption-level idempotency belongs to the runner and package-manager service.

### Observability

The handler contains no logging or metrics calls. Observability for adoption progress, failures, and completion should be implemented in the runner and the status-publication path, where the operation's actual state is known.

### Platform Behavior

The handler is platform-neutral. Package-manager selection, operating-system support, privileges, and package state are outside this module and should not be inferred from the routing adapter.

## Maintenance Guidance

When modifying this module:

1. Preserve the `PackageAdoptMessage` command type unless the wire contract changes intentionally.
2. Keep `PACKAGE_ADOPT_KIND` and `PACKAGE_ADOPT_DELIVERY_TYPE` aligned with the command publisher and result consumer.
3. Preserve the machine-specific subject format so commands continue to route to the intended client.
4. Keep `run` asynchronous from the listener's perspective by returning `Outcome::Deferred` after submission.
5. Continue exposing `PackageAdoptRunner::owed` so deferred work can be recovered.
6. Pass the original `DeliveryRef` through to the runner to retain dispatch correlation.
7. Put package adoption policy and execution logic in the package-manager service, not in the handler.

## Summary

Listener Command Package Adopt is a small but important integration point in the OpenFrame client. It maps machine-scoped package-adoption messages into the package-manager adoption runner, preserves delivery metadata, and establishes deferred completion and recovery semantics. Its value is architectural: the command listener remains generic, while package adoption remains encapsulated in the package-manager service.
