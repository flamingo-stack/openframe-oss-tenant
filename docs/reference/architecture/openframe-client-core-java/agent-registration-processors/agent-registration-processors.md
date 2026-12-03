# Agent Registration Processors

## Overview

The Agent Registration Processors module provides the default post-processing hook for agent registration in the OpenFrame client. Its implementation is supplied by the OpenFrame OSS Library and runs inside the client service packaged by this repository.

The module currently contains one concrete component, `DefaultAgentRegistrationProcessor`. The component is deliberately conservative: it accepts the registered machine and the original registration request, records a debug message, and performs no state mutation. Spring uses it only when the application does not provide another `AgentRegistrationProcessor` implementation.

Source: [DefaultAgentRegistrationProcessor.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/agentregistration/processor/DefaultAgentRegistrationProcessor.java)

## Module Position

Agent Registration Processors is a child module of the Java client core's agent-registration services. It is not a standalone service or endpoint. The implementation is loaded as a Spring component in the client runtime, where registration processing has already produced or resolved a `Machine` and has access to an `AgentRegistrationRequest`.

The surrounding agent-registration area contains the services that prepare registration data, generate identifiers or secrets, assign tags, and process client updates. The processor is the post-registration extension boundary among those responsibilities. The supplied implementation does not itself perform registration, persistence, authentication, or tool installation.

```mermaid
flowchart LR
    RegistrationFlow["Agent registration flow"] --> RegistrationServices["Agent registration services"]
    RegistrationServices --> Processor["Agent Registration Processors"]
    Processor --> DefaultProcessor["DefaultAgentRegistrationProcessor"]
    DefaultProcessor --> DebugLog["Debug log"]
    RegistrationServices --> Machine["Machine"]
    RegistrationServices --> Request["AgentRegistrationRequest"]
    Machine --> Processor
    Request --> Processor
```

## Responsibilities

The default processor has three responsibilities:

1. Implement the agent-registration processor contract used by the client core.
2. Receive the registered machine and registration request after the registration flow reaches the post-processing point.
3. Emit diagnostic information at debug level without changing registration state.

It intentionally does not:

- create or persist a machine;
- generate an agent secret or machine identifier;
- assign registration tags;
- install tools or update the client;
- issue access or refresh tokens;
- publish a message to NATS or another broker;
- make an HTTP request; or
- expose a controller or public route.

These boundaries keep the fallback implementation safe to include in applications that do not need custom post-registration behavior.

## Components

### DefaultAgentRegistrationProcessor

`DefaultAgentRegistrationProcessor` is a Spring-managed component implementing `AgentRegistrationProcessor`.

Its `postProcessAgentRegistration` method accepts:

- `Machine machine`: the machine associated with the registration; and
- `AgentRegistrationRequest request`: the registration data, including the hostname used in the diagnostic message.

The method logs the machine identifier and request hostname at debug level. It does not return a value and does not declare a checked exception.

The class is annotated with `@ConditionalOnMissingBean`, configured with `AgentRegistrationProcessor.class` as the searched type and the default class as the ignored implementation. In practical terms, the default bean is available as a fallback while allowing an application-provided processor to take precedence.

```mermaid
classDiagram
    class AgentRegistrationProcessor {
        <<interface>>
        +postProcessAgentRegistration(Machine, AgentRegistrationRequest) void
    }
    class DefaultAgentRegistrationProcessor {
        +postProcessAgentRegistration(Machine, AgentRegistrationRequest) void
    }
    class Machine {
        machineId
    }
    class AgentRegistrationRequest {
        hostname
    }
    AgentRegistrationProcessor <|.. DefaultAgentRegistrationProcessor
    DefaultAgentRegistrationProcessor --> Machine : reads machineId
    DefaultAgentRegistrationProcessor --> AgentRegistrationRequest : reads hostname
```

The interface definition is not included in the supplied core component set, so the diagram records the contract visible from the implementation and its method signature rather than inferring additional methods.

## Registration Processing Flow

The processor is invoked after the surrounding registration flow has the machine and request objects available. The default path is intentionally side-effect free apart from logging.

```mermaid
sequenceDiagram
    participant Flow as Registration flow
    participant Processor as Default processor
    participant Machine as Machine
    participant Request as Registration request
    participant Log as Debug logger
    Flow->>Processor: postProcessAgentRegistration(machine, request)
    Processor->>Machine: Read machineId
    Processor->>Request: Read hostname
    Processor->>Log: Write diagnostic message
    Processor-->>Flow: Return with no result
```

The source does not show the caller, persistence transaction, or preceding registration steps. Those concerns therefore remain owned by the broader client registration flow rather than by this module.

## Spring Bean Selection

The processor uses conditional bean registration to support customization:

```mermaid
flowchart TD
    Start["Application starts"] --> FindBean{{"Custom AgentRegistrationProcessor exists?"}}
    FindBean -->|"Yes"| Custom["Use application-provided processor"]
    FindBean -->|"No"| Default["Register DefaultAgentRegistrationProcessor"]
    Custom --> Invoke["Invoke post-registration hook"]
    Default --> Invoke
    Invoke --> Complete["Continue registration flow"]
```

This arrangement gives the client a usable default without forcing every deployment to define a custom processor. A custom implementation can add tenant-specific or deployment-specific behavior while preserving the same processor contract.

## Inputs and Observable Effects

| Input or dependency | Use in the module | Observable effect |
| --- | --- | --- |
| `Machine` | Reads `machineId` | Machine identifier appears in the debug message |
| `AgentRegistrationRequest` | Reads `hostname` | Hostname appears in the debug message |
| `AgentRegistrationProcessor` | Defines the extension contract | Enables alternate implementations |
| Spring component scanning | Discovers the default implementation | Makes the fallback available for dependency injection |
| SLF4J through Lombok `@Slf4j` | Provides the logger | Emits one debug-level diagnostic entry |

The implementation does not document validation, retries, transactional behavior, or error recovery. Consumers should treat those behaviors as belonging to the caller or to a replacement processor unless the surrounding client code specifies otherwise.

## Extension Model

The default implementation is a safe baseline for deployments that require no additional post-registration work. To customize the behavior, an application should provide another Spring bean implementing `AgentRegistrationProcessor`. The conditional annotation is designed to prevent the default bean from competing with that application-specific implementation.

A custom processor should preserve the narrow contract of the hook:

1. Accept the machine and registration request supplied by the registration flow.
2. Keep registration-specific side effects explicit and observable.
3. Avoid assuming that the default diagnostic log is the only registration audit mechanism.
4. Define failure behavior in coordination with the caller, because the supplied default method provides no retry or compensation policy.
5. Protect sensitive registration data when adding logs or external calls.

The source supplied for this module does not establish whether the caller treats processor failures as fatal. That decision must be verified in the registration flow before introducing behavior that can throw or block registration.

## Relationship to Adjacent Client Modules

Agent Registration Processors is closely related to, but separate from, the following client-core areas listed in the module tree:

- **Agent Registration Services**: prepares registration-related data and supporting operations such as secret generation, machine identification, organization resolution, tag assignment, client feature flags, client updates, and tool installation.
- **Agent Registration Transformers**: transforms identifiers from external systems such as Fleet MDM, MeshCentral, and tool agents.
- **Authentication Services**: handles access and refresh token concerns rather than post-registration customization.
- **Registration Client**: represents the client-side registration transport boundary.
- **Models Agent Registration** and **Models Agent Registration Response**: represent registration payloads and responses used by the wider client.

The processor should be understood as an extension point across these concerns, not as a replacement for them. The supplied default implementation only observes the completed registration context through its two method arguments.

## Runtime and Deployment Context

The component comes from the OpenFrame OSS Library artifact `com.openframe.oss:openframe-client-core`, pinned by this repository at version `7.0.11`. This repository runs that library code through the `openframe-client` service. The module therefore executes in the client service's Spring application context rather than as an independently deployable process.

No datasource, message broker, HTTP route, filesystem location, or environment variable is referenced directly by `DefaultAgentRegistrationProcessor`. Any such resources used before or after the hook belong to the surrounding client service and are not dependencies of this implementation itself.

## Logging and Diagnostics

The diagnostic entry is written at debug level and includes:

- the machine identifier from `machine.getMachineId()`; and
- the hostname from `request.getHostname()`.

At normal production log levels, this entry may not be emitted. If debug logging is enabled, operators should consider machine identifiers and hostnames operational metadata and apply the deployment's existing log-access and retention controls.

## Failure and Edge-Case Considerations

The implementation assumes that both method arguments provide the accessors used by the log statement. The source does not contain explicit null checks. Whether null values are possible, and whether the surrounding flow guarantees non-null inputs, must be established by the caller and its request-validation path.

Because the method performs no domain mutation, the fallback implementation does not need rollback or idempotency handling. A custom implementation that persists data, publishes events, or calls external services should define those properties explicitly.

## Testing Considerations

Tests for this module should focus on the bean-selection contract and the narrow behavior visible in the source:

- verify that the default implementation satisfies the processor interface;
- verify that the fallback is available when no custom processor is registered;
- verify that an application-provided processor can replace the fallback;
- verify that invocation does not perform unexpected domain mutation; and
- verify diagnostic behavior without asserting fragile formatting unless log output is part of the supported contract.

Integration tests should exercise the surrounding registration flow separately to establish when the hook is called and how failures are handled. Those call-site behaviors are not present in the supplied component code.

## Summary

Agent Registration Processors is a small but important customization boundary in the OpenFrame client. Its only supplied implementation, `DefaultAgentRegistrationProcessor`, gives Spring applications a no-op fallback that logs the machine identifier and hostname after registration. Conditional bean selection allows deployments to provide richer post-registration behavior without modifying the library implementation or requiring every deployment to implement the extension point.
