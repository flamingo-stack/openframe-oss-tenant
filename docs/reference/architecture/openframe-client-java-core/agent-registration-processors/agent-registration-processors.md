# Agent Registration Processors

## Overview

The Agent Registration Processors module provides the default post-registration extension point for the OpenFrame client. Its implementation is supplied by the OpenFrame OSS Library and runs inside the repository's `openframe-client` service.

The module contains one core component: `DefaultAgentRegistrationProcessor`. This component implements the `AgentRegistrationProcessor` contract and performs diagnostic logging after an agent has been registered. It is deliberately non-invasive: when no specialized processor is configured, the default implementation accepts the registration context and performs no state mutation or follow-up operation.

Source implementation: [DefaultAgentRegistrationProcessor.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/agentregistration/processor/DefaultAgentRegistrationProcessor.java)

## Module Scope

The module is intentionally small, but it occupies an important boundary in the client registration lifecycle:

- It receives a registered `Machine` and the originating `AgentRegistrationRequest`.
- It exposes the `postProcessAgentRegistration` callback through the `AgentRegistrationProcessor` contract.
- It supplies a Spring component only when the application has not provided another processor.
- It records a debug-level message containing the machine identifier and request hostname.
- It leaves customization to an application- or deployment-specific implementation.

The component does not itself perform authentication, generate machine identifiers, assign tags, install tools, persist registration data, or call a remote API. Those responsibilities belong to neighboring registration services and the registration workflow that invokes this extension point.

## Architectural Position

The implementation is packaged in `com.openframe.client.service.agentregistration.processor` in the upstream `openframe-client-core` library. The tenant repository consumes that library at version `7.0.11` and runs the resulting client functionality in `openframe/services/openframe-client`.

```mermaid
flowchart LR
    RegistrationFlow["Agent Registration Flow"] -->|"post-registration callback"| ProcessorContract["AgentRegistrationProcessor Contract"]
    ProcessorContract --> DefaultProcessor["DefaultAgentRegistrationProcessor"]
    DefaultProcessor -->|"debug message"| ClientLogging["OpenFrame Client Logging"]
    CustomProcessor["Application-Specific Processor"] -.->|"replaces default bean"| ProcessorContract
    Library["OpenFrame OSS Library"] --> DefaultProcessor
    TenantClient["openframe-client Service"] --> Library
```

### Ownership and Runtime Boundary

| Concern | Responsibility | Implementation source |
| --- | --- | --- |
| Processor contract | Defines the post-registration callback | Upstream OpenFrame client library; the contract is referenced by the provided implementation |
| Default callback | Provides a safe no-op fallback and debug logging | `DefaultAgentRegistrationProcessor` in `openframe-client-core` |
| Registration orchestration | Invokes the callback as part of agent registration | OpenFrame client registration workflow outside this module |
| Registration data | Supplies `Machine` and `AgentRegistrationRequest` values | OpenFrame client registration workflow and its related model components |
| Custom behavior | Overrides the default callback when required | Application-provided Spring bean |

## Components

### DefaultAgentRegistrationProcessor

`DefaultAgentRegistrationProcessor` is a Spring-managed component annotated with `@Component`. It implements `AgentRegistrationProcessor` and defines one method:

```java
public void postProcessAgentRegistration(Machine machine, AgentRegistrationRequest request)
```

The method logs the following values at debug level:

- `machine.getMachineId()`, identifying the registered machine.
- `request.getHostname()`, identifying the hostname supplied by the registration request.

The method does not return a value and does not declare a checked exception. The source contains no persistence, network, event-publication, mutation, or retry logic.

### Conditional Bean Selection

The class is annotated with `@ConditionalOnMissingBean` using `AgentRegistrationProcessor.class` as the lookup type and excluding `DefaultAgentRegistrationProcessor.class` from the condition. In practical terms, the default is available when the application context does not contain another processor implementation. A custom processor can therefore take ownership of the callback without changing this library class.

```mermaid
flowchart TD
    Context["Spring Application Context"] --> Check["Look for AgentRegistrationProcessor Bean"]
    Check -->|"Custom implementation exists"| Custom["Use Custom Processor"]
    Check -->|"No custom implementation"| Fallback["Register DefaultAgentRegistrationProcessor"]
    Custom --> Callback["Post-Registration Callback"]
    Fallback --> Callback
```

## Registration Flow

The exact orchestration is outside the provided component, so the flow below describes the behavior guaranteed by this module rather than undocumented upstream sequencing.

```mermaid
sequenceDiagram
    participant Flow as Registration Flow
    participant Processor as AgentRegistrationProcessor
    participant Default as DefaultAgentRegistrationProcessor
    participant Log as Client Logger
    Flow->>Processor: postProcessAgentRegistration(machine, request)
    Processor->>Default: Dispatch to selected Spring bean
    Default->>Default: Read machine identifier and hostname
    Default->>Log: Write debug registration message
    Default-->>Flow: Return without a result
```

When a custom implementation is present, the selected bean is the custom processor rather than the fallback. The default class is not a chain or decorator: it does not forward processing to another implementation.

## Data Contract

The callback accepts two inputs:

| Input | Role in this module | Observed usage |
| --- | --- | --- |
| `Machine machine` | Represents the machine created or associated with registration | Reads `getMachineId()` for diagnostics |
| `AgentRegistrationRequest request` | Carries registration-request data | Reads `getHostname()` for diagnostics |

Because the default method only reads these two properties, it does not establish whether either object is persisted, whether the hostname is authoritative, or how machine identifiers are generated. Those details belong to the surrounding registration workflow and model definitions.

## Extension and Customization

The default implementation is intended as a library-safe fallback. Applications that need post-registration behavior can provide another Spring bean implementing `AgentRegistrationProcessor`. Examples of responsibilities that may be appropriate for a custom implementation include registration-specific metrics, auditing, integration notifications, or tenant-specific enrichment. Such behavior should remain outside the default implementation so that the library retains predictable behavior for applications that do not opt in.

A custom implementation should preserve the callback's operational characteristics where possible:

1. Treat the `Machine` and `AgentRegistrationRequest` as registration context supplied by the caller.
2. Avoid assuming that the default debug log is present when replacing the bean.
3. Keep failures and side effects explicit, because the default implementation cannot indicate success or failure through a return value.
4. Avoid introducing blocking network or long-running work into the registration callback unless the surrounding registration lifecycle is designed for it.
5. Protect sensitive registration data from logs; the default implementation logs only an identifier and hostname.

## Failure and Observability Characteristics

The provided implementation has no explicit error handling. Any runtime failure while reading the supplied objects or writing the log message is governed by the caller and the logging framework. Since the method is a no-op apart from debug logging, it does not retry, publish an event, or alter registration state.

The diagnostic message is emitted only at debug level and has the following conceptual form:

```text
Default post-processing agent registration for machine: <machine-id> with hostname: <hostname>
```

Operationally, this means normal production logging may not show the callback unless debug logging is enabled for the relevant package. Absence of this message is therefore not evidence that registration did not occur.

## Testing Considerations

Tests for this module should focus on bean selection and the callback's deliberately minimal behavior:

- Verify that the default component can be created as an `AgentRegistrationProcessor`.
- Verify that a custom processor prevents the default processor from being selected by Spring's conditional configuration.
- Verify that invoking the default callback does not mutate the machine or request.
- Verify debug logging only if logging output is part of the application's observability contract.
- Verify null-handling expectations at the integration boundary before changing the implementation; the provided method does not define an explicit null policy.

The surrounding registration workflow should be tested separately for machine creation, authentication, token handling, tag assignment, tool installation, and persistence. Those concerns are not implemented by this module.

## Dependencies and Integration Points

The implementation has a narrow direct dependency set:

- `AgentRegistrationRequest`, the registration request model.
- `Machine`, the device model used as the registration subject.
- Spring component and conditional-bean annotations.
- Lombok's `@Slf4j` annotation for the logger.

At runtime, the module is assembled with the broader OpenFrame client library. The tenant repository consumes the upstream `com.openframe.oss:openframe-client-core` functionality through the OpenFrame OSS Library at pinned version `7.0.11`. The module is therefore a client-side extension point, not an independently deployed service.

```mermaid
flowchart TD
    Request["AgentRegistrationRequest"] --> Processor["DefaultAgentRegistrationProcessor"]
    Machine["Machine"] --> Processor
    Spring["Spring Bean Configuration"] --> Processor
    Lombok["Lombok Logger"] --> Processor
    Processor --> Client["openframe-client Runtime"]
    Client --> Tenant["OpenFrame OSS Tenant"]
```

## Design Rationale

The fallback processor provides three useful properties:

- **Safe default:** applications can start without implementing an optional callback.
- **Replaceability:** conditional registration allows a deployment to supply behavior specific to its integration needs.
- **Low coupling:** the fallback observes registration context but does not own persistence, transport, or business policy.

This design keeps the core registration path usable across deployments while retaining a clear seam for product- or tenant-specific processing.

## Summary

Agent Registration Processors is a single-component extension module in the OpenFrame client. `DefaultAgentRegistrationProcessor` is a conditional Spring bean that implements the post-registration callback with debug-only diagnostics and no business side effects. The OpenFrame OSS Tenant receives this behavior from the upstream OpenFrame OSS Library version `7.0.11`; customization is achieved by supplying another `AgentRegistrationProcessor` implementation in the application context.
