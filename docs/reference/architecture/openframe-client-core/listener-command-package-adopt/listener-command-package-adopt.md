# Listener Command Package Adopt

## Overview

The Listener Command Package Adopt module is the OpenFrame client command adapter for package-adoption requests. It receives a `PackageAdoptMessage` on the machine-specific command subject, delegates adoption work to the shared `PackageAdoptRunner`, and reports the command as deferred so the listener and delivery subsystem can track completion asynchronously.

The implementation is supplied by the OpenFrame OSS Library's `openframe_agent_lib` artifact and runs inside this repository's OpenFrame client. The source file is [`package_adopt.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/listener/command/package_adopt.rs).

## Purpose and Scope

Listener Command Package Adopt has a deliberately narrow responsibility:

- Bind the package-adoption command kind to a `CommandHandler` implementation.
- Construct the NATS subject for a particular machine.
- Accept the command before execution begins.
- Reconcile previously owed package-adoption deliveries through the package-adoption runner.
- Submit the command to the runner with its delivery reference.
- Return a deferred outcome rather than performing package work inline.

Package discovery, package-manager selection, installation or adoption mechanics, retry behavior, and status publication belong to the package-manager adoption service and the surrounding delivery infrastructure. This module coordinates those services; it does not implement package-manager operations itself.

## Module Context

The module sits in the OpenFrame client's command-listener layer. A command listener receives a machine-scoped message, selects a handler by command kind, invokes the handler's lifecycle methods, and uses the returned outcome to decide whether the delivery is complete or remains pending.

```mermaid
flowchart LR
    ControlPlane["OpenFrame Control Plane"] -->|"Package adoption command"| Subject["machine.{machine_id}.package_adopt"]
    Subject --> Listener["Command Listener"]
    Listener --> Handler["PackageAdoptHandler"]
    Handler --> Runner["PackageAdoptRunner"]
    Runner --> Managers["Package Managers"]
    Handler -->|"Deferred outcome"| Delivery["Delivery Tracking"]
    Runner -->|"Adoption status"| Delivery
```

The handler is part of the OpenFrame OSS Library client implementation, while the runtime deployment, configuration, message transport, and client process are supplied by OpenFrame OSS Tenant and its client application packaging.

## Core Components

### PackageAdoptHandler

`PackageAdoptHandler` is a cloneable command handler containing one dependency:

- `runner: Arc<PackageAdoptRunner>` — shared ownership of the package-adoption runner.

The shared pointer allows the handler to be registered in the command subsystem while the runner remains usable by the package-management service. Cloning the handler clones the `Arc`, not the runner's underlying state.

The handler declares:

- **Command type:** `PackageAdoptMessage`
- **Guard type:** `()`
- **Command kind:** `PACKAGE_ADOPT_KIND`
- **Deferred delivery type:** `PACKAGE_ADOPT_DELIVERY_TYPE`

### `new`

`PackageAdoptHandler::new` accepts an `Arc<PackageAdoptRunner>` and stores it without additional configuration or side effects. Construction therefore establishes dependency wiring, while command processing remains in the handler lifecycle.

### `subject`

The handler creates a machine-scoped subject using the pattern:

```text
machine.{machine_id}.{PACKAGE_ADOPT_KIND}
```

For a concrete machine identifier, the subject identifies the adoption command stream for that machine. The command kind is provided by the shared model constants, which keeps the producer and consumer naming contract centralized.

### `begin`

`begin` returns `Begin::Accepted(())` for every `PackageAdoptMessage`. The handler does not perform validation or acquire a specialized guard at this stage. The unit guard communicates that no additional per-command guard value is required by this adapter.

### `owed_deliveries`

`owed_deliveries` delegates to `PackageAdoptRunner::owed`. The returned set contains delivery types or identifiers that the runner still considers outstanding. The command listener can use this information to reconcile deferred work after a restart or reconnect.

### `run`

`run` forwards three pieces of information to the runner:

1. The machine identifier.
2. A cloned `DeliveryRef`.
3. The decoded `PackageAdoptMessage`.

After calling `PackageAdoptRunner::submit`, the handler returns `Outcome::Deferred`. The handler therefore acknowledges receipt at the command-dispatch layer without claiming that package adoption has finished.

## Command Lifecycle

```mermaid
sequenceDiagram
    participant Producer as Control Plane
    participant Listener as Command Listener
    participant Handler as PackageAdoptHandler
    participant Runner as PackageAdoptRunner
    participant Delivery as Delivery Tracking

    Producer->>Listener: Publish PackageAdoptMessage
    Listener->>Handler: Resolve machine-scoped subject
    Handler-->>Listener: Begin::Accepted
    Listener->>Handler: run(machine_id, delivery, command)
    Handler->>Runner: submit(machine_id, delivery, command)
    Handler-->>Listener: Outcome::Deferred
    Listener->>Delivery: Keep delivery pending
    Runner->>Delivery: Publish eventual adoption result
```

The important lifecycle property is the separation between **command acceptance** and **operation completion**. The handler accepts the command synchronously, but the runner owns the asynchronous adoption operation and its eventual result.

## Data and Delivery Flow

The handler operates on three contracts from the client library:

| Contract | Role in this module |
| --- | --- |
| `PackageAdoptMessage` | Payload describing the package-adoption request. |
| `DeliveryRef` | Correlates the command with delivery tracking and later settlement. |
| `Outcome::Deferred` | Tells command processing that completion is not available at dispatch time. |

The module also uses two shared constants:

| Constant | Role |
| --- | --- |
| `PACKAGE_ADOPT_KIND` | Identifies the command kind and forms the machine subject. |
| `PACKAGE_ADOPT_DELIVERY_TYPE` | Identifies the deferred delivery category used during reconciliation. |

```mermaid
flowchart TD
    Message["PackageAdoptMessage"] --> Handler["PackageAdoptHandler::run"]
    DeliveryRef["DeliveryRef"] --> Handler
    MachineId["machine_id"] --> Handler
    Handler --> Submit["PackageAdoptRunner::submit"]
    Submit --> Pending["Deferred adoption work"]
    Pending --> Result["Adoption result"]
    Result --> Settlement["Delivery settlement"]
    Owed["PackageAdoptRunner::owed"] --> Reconcile["Pending delivery reconciliation"]
    Reconcile --> Settlement
```

## Dependency Relationships

### Direct Dependencies

The implementation directly depends on:

- The command framework's `Begin`, `CommandHandler`, and `Outcome` types.
- The package-adoption message and delivery constants from the client models.
- `DeliveryRef` for delivery correlation.
- `PackageAdoptRunner` for package-adoption execution and owed-delivery recovery.
- Rust's `HashSet` for the owed-delivery contract.
- `Arc` for shared runner ownership.

### Surrounding Components

At runtime, the module participates in the following logical relationships:

```mermaid
flowchart LR
    Models["Client Models"] --> Handler["PackageAdoptHandler"]
    CommandCore["Command Listener Core"] --> Handler
    Handler --> AdoptionRunner["PackageAdoptRunner"]
    AdoptionRunner --> PackageManager["Package Manager Services"]
    AdoptionRunner --> Status["Package Adoption Status"]
    Status --> DeliveryStore["Delivery and Result Store"]
```

The command-listener core supplies the handler trait and dispatch lifecycle. The package-manager adoption service owns the work queue or runner state. Package-adoption status models and delivery storage complete the operation outside this adapter.

## State and Failure Semantics

The handler itself has no mutable lifecycle state beyond its shared runner reference. Its behavior can be summarized as follows:

```mermaid
stateDiagram-v2
    [*] --> Received
    Received --> Accepted: begin returns Accepted
    Accepted --> Submitted: runner submit succeeds
    Submitted --> Deferred: handler returns Deferred
    Deferred --> Settled: runner publishes final result
    Deferred --> PendingAfterRestart: delivery remains owed
    PendingAfterRestart --> Submitted: owed work is reconciled
```

The source code does not expose a local error branch in `run`; it submits the command and returns `Deferred`. Consequently, operational failures are expected to be represented by the runner's processing and status-reporting paths rather than by synchronous handler execution. The `owed_deliveries` hook is the recovery boundary for work that remains outstanding.

## Concurrency and Ownership

`PackageAdoptHandler` derives `Clone` and stores the runner in `Arc`. This design supports registration in a command-handler collection and allows multiple dispatch paths to reference the same runner. The handler does not clone the command payload explicitly; ownership of the decoded command is moved into `run`, then into `submit`.

The delivery reference is cloned before submission. That allows the command-listener call frame to retain or release its own reference independently of the runner's asynchronous processing lifecycle.

## Registration and Dispatch Contract

A host command-listener assembly is responsible for constructing the handler with `PackageAdoptHandler::new` and registering it with the command framework. Once registered, dispatch is determined by the handler's associated command kind and generated machine subject.

The effective contract is:

```text
subject(machine_id) = machine.{machine_id}.{PACKAGE_ADOPT_KIND}
command payload     = PackageAdoptMessage
initial decision    = Begin::Accepted(())
execution           = PackageAdoptRunner::submit(...)
handler result      = Outcome::Deferred
recovery source     = PackageAdoptRunner::owed()
```

This keeps routing, acceptance, execution, and settlement concerns separate. It also means that changes to subject naming or delivery constants must remain compatible with the producers and the runner's recovery logic.

## Operational Considerations

### Deferred Completion

Consumers of `Outcome::Deferred` must not treat handler return as proof that a package was adopted. The authoritative result is produced later by the package-management and delivery-reporting paths.

### Restart Recovery

On startup or reconnect, the command subsystem can query `owed_deliveries`. The handler delegates this to the runner, allowing previously submitted work to be rediscovered without duplicating recovery logic in the listener layer.

### Idempotency and Correlation

The `DeliveryRef` is passed to the runner unchanged apart from cloning. This preserves the delivery correlation needed for duplicate suppression, result publication, and settlement. Any idempotency guarantees are therefore implemented by the runner and delivery subsystem, not by `PackageAdoptHandler`.

### Subject Compatibility

The machine identifier is interpolated into the subject. Producers and consumers must use the same machine identifier representation and command-kind constant. Subject construction should not be changed independently of the command protocol.

## Extension Guidance

When modifying this module:

1. Preserve the `CommandHandler` associated types unless the command protocol changes intentionally.
2. Keep `begin` lightweight; validation or package policy belongs in the runner or model validation layer.
3. Continue passing the original machine identifier, delivery reference, and command payload to the runner.
4. Preserve deferred semantics unless the runner becomes a synchronous operation with a different delivery contract.
5. Update the shared command and delivery constants together if the wire protocol changes.
6. Test both fresh command submission and owed-delivery recovery.

## Summary

Listener Command Package Adopt is a thin, asynchronous adapter between machine-scoped command delivery and the OpenFrame client's package-adoption runner. It defines routing through `PACKAGE_ADOPT_KIND`, accepts `PackageAdoptMessage` commands, delegates execution with a correlated `DeliveryRef`, exposes owed deliveries for recovery, and returns `Outcome::Deferred` so package adoption can complete and report independently of command dispatch.