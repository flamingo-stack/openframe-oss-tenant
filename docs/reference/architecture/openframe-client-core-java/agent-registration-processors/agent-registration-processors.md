# Agent Registration Processors

## Overview

The Agent Registration Processors module provides the extension point for post-processing a newly registered agent in the OpenFrame client. Its shipped implementation, `DefaultAgentRegistrationProcessor`, is a Spring component that supplies a safe no-op fallback when an application does not register a custom processor.

The module is part of the `openframe-client-core` library from OpenFrame OSS Library. In this tenant, that library is consumed as `com.openframe.oss:openframe-client-core` version `7.0.11` and runs in the OpenFrame client service.

The implementation is intentionally small: it receives the persisted or assembled machine representation and the original registration request, emits a debug log, and leaves customization to another `AgentRegistrationProcessor` implementation.

## Responsibilities

The module is responsible for:

- Providing a default Spring-managed `AgentRegistrationProcessor`.
- Ensuring the client has a processor when no application-specific implementation is available.
- Accepting the registered machine and registration request as post-processing context.
- Emitting diagnostic information at debug level without changing registration state.
- Allowing downstream applications or deployments to replace the default behavior through Spring bean configuration.

The module does not itself generate agent credentials, resolve organization identity, assign registration tags, install tools, or transform external agent identifiers. Those concerns belong to neighboring agent-registration services and transformers in the same client library.

## Source And Ownership

The implementation is defined in the OpenFrame OSS Library rather than this tenant repository:

- [DefaultAgentRegistrationProcessor source](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/agentregistration/processor/DefaultAgentRegistrationProcessor.java)
- Artifact: `com.openframe.oss:openframe-client-core`
- Consumed version: `7.0.11`
- Package: `com.openframe.client.service.agentregistration.processor`

The source file is part of the library assembled and run by this repository's OpenFrame client service.

## Architecture Overview

The processor sits at the boundary between the registration workflow and deployment-specific post-registration behavior. The registration workflow supplies a `Machine` and an `AgentRegistrationRequest`; the selected Spring bean then performs post-processing.

```mermaid
flowchart LR
    RegistrationFlow["Agent Registration Flow"] -->|"Machine and AgentRegistrationRequest"| ProcessorContract["AgentRegistrationProcessor"]
    ProcessorContract -->|"Default bean when no custom bean exists"| DefaultProcessor["DefaultAgentRegistrationProcessor"]
    ProcessorContract -->|"Application-specific replacement"| CustomProcessor["Custom Agent Registration Processor"]
    DefaultProcessor -->|"Debug event only"| ClientLog["OpenFrame Client Logs"]
    CustomProcessor -->|"Deployment-specific actions"| RegistrationExtensions["Registration Extensions"]
```

Only the default implementation is included in the supplied component set. The custom processor represents the supported extension path, not a component documented as present in this repository.

## Core Component

### Default Agent Registration Processor

`DefaultAgentRegistrationProcessor` is annotated with `@Component`, so Spring can discover it during component scanning. It implements `AgentRegistrationProcessor` and defines the `postProcessAgentRegistration` operation.

Its method accepts:

- `Machine machine`: the machine associated with the registration.
- `AgentRegistrationRequest request`: the data submitted for registration, including the hostname used by the diagnostic message.

The method performs the following actions:

1. Reads the machine identifier with `machine.getMachineId()`.
2. Reads the hostname with `request.getHostname()`.
3. Writes a debug-level message describing the registration post-processing context.
4. Returns without modifying either object or invoking another service.

The class is also annotated with Lombok's `@Slf4j`, which supplies the logger used by the implementation.

## Bean Selection And Replacement

The `@ConditionalOnMissingBean` declaration makes the default implementation conditional:

```java
@ConditionalOnMissingBean(
    value = AgentRegistrationProcessor.class,
    ignored = DefaultAgentRegistrationProcessor.class
)
```

This expresses the following selection behavior:

- If an application provides another `AgentRegistrationProcessor`, Spring can use that application-specific bean.
- If no replacement is present, Spring creates `DefaultAgentRegistrationProcessor`.
- The default class is excluded from the condition's missing-bean check so that its own registration does not prevent creation of the fallback bean.

The condition is a runtime wiring rule, not a registration validation rule. It does not verify the contents of `Machine` or `AgentRegistrationRequest` and does not decide whether registration succeeds.

```mermaid
flowchart TD
    Start["Registration post-processing requested"] --> BeanCheck{"Custom AgentRegistrationProcessor exists?"}
    BeanCheck -->|"Yes"| Custom["Invoke custom processor"]
    BeanCheck -->|"No"| Default["Create and invoke DefaultAgentRegistrationProcessor"]
    Default --> Log["Write debug message"]
    Log --> Complete["Complete without state changes"]
    Custom --> CustomComplete["Complete custom post-processing"]
```

## Registration Context

### Machine

The `Machine` object supplies the machine identifier used in the default diagnostic message. The default processor treats the object as read-only and does not persist, mutate, or enrich it.

### Agent Registration Request

The `AgentRegistrationRequest` supplies the hostname used for diagnostics. The default processor does not validate, normalize, or persist the request.

Because the supplied implementation only accesses these two values, the module's observable behavior is independent of other registration request fields. Any field-level validation or registration decisions must occur elsewhere in the registration workflow or in a custom processor.

## Processing Flow

```mermaid
sequenceDiagram
    participant Flow as Registration Flow
    participant Spring as Spring Bean Container
    participant Processor as AgentRegistrationProcessor
    participant Log as Client Logger

    Flow->>Spring: Resolve registration processor
    Spring-->>Flow: Return custom or default bean
    Flow->>Processor: postProcessAgentRegistration(machine, request)
    alt Default processor selected
        Processor->>Log: Write machine ID and hostname at debug level
        Processor-->>Flow: Return without mutation
    else Custom processor selected
        Processor-->>Flow: Execute deployment-specific behavior
    end
```

## Dependencies And Integration Boundaries

The implementation has four direct code-level dependencies:

| Dependency | Role |
|---|---|
| `AgentRegistrationProcessor` | Contract implemented by the default processor. |
| `AgentRegistrationRequest` | Registration input supplied to post-processing. |
| `Machine` | Machine context supplied to post-processing. |
| Spring Boot condition and component annotations | Bean discovery and fallback selection. |

It also uses Lombok's `@Slf4j` to provide a logger. No database repository, HTTP client, message publisher, scheduler, token service, or external agent integration is called by the default implementation.

The broader `openframe-client-core` registration area contains related responsibilities such as agent authentication, configuration, tag assignment, machine identity generation, tool installation, and agent identifier transformation. Those responsibilities are integration boundaries for this module rather than operations performed by `DefaultAgentRegistrationProcessor`.

## Error And Failure Behavior

The supplied implementation contains no explicit error handling and no checked exception path. Its behavior is therefore straightforward:

- A successful invocation writes a debug message and returns.
- It does not report a registration failure.
- It does not retry or schedule follow-up work.
- It does not catch exceptions from `machine.getMachineId()` or `request.getHostname()`.
- It does not protect against null inputs before dereferencing them.

The registration caller is responsible for establishing the input invariants expected by the method. A custom implementation may introduce validation or failure behavior, but that behavior is outside the default module contract shown here.

## Observability

The default processor emits one debug-level message containing:

- The machine identifier.
- The hostname from the registration request.

At normal log levels, this no-op fallback may be silent. Operators troubleshooting registration post-processing should enable the relevant client package's debug logging before concluding that the processor was not invoked.

The message is diagnostic only. It is not an audit record, registration acknowledgement, or delivery event, and the implementation does not publish a metric or message.

## Extension Guidance

Use a custom `AgentRegistrationProcessor` when registration requires deployment-specific behavior after the machine and request have been assembled. Typical examples might include coordinating an additional local integration or applying tenant-specific policy, but the concrete behavior must be implemented and validated by the consuming application.

A replacement should:

1. Implement the `AgentRegistrationProcessor` contract.
2. Be registered as a Spring bean visible to the client application context.
3. Preserve the expected post-registration lifecycle and input semantics.
4. Avoid assuming that the default no-op behavior performs persistence or retries.
5. Add focused tests for success, invalid input, and integration with the registration caller.

Do not create a second unconditional default bean with the same contract. Doing so can make bean selection ambiguous or defeat the conditional fallback behavior.

## Testing Considerations

Tests for this module should focus on wiring and the intentionally minimal behavior:

- Verify that the default bean is available when no custom processor is configured.
- Verify that a custom `AgentRegistrationProcessor` takes precedence over the fallback.
- Verify that the default processor logs the machine identifier and hostname at debug level when logging behavior is part of the test contract.
- Verify that the default processor does not mutate the supplied machine or request.
- Verify the caller's handling of null or invalid registration context, since the default method does not guard those inputs.

A test should not expect database writes, token creation, tag assignment, tool installation, or outbound messages from `DefaultAgentRegistrationProcessor`; none of those operations are present in the supplied implementation.

## Operational Characteristics

| Characteristic | Default behavior |
|---|---|
| Execution model | Synchronous method invocation |
| Persistence | None |
| Network calls | None |
| Messaging | None |
| Retries | None |
| Scheduling | None |
| Logging | One debug-level diagnostic message |
| Object mutation | None intended |
| Replacement mechanism | Spring bean conditional configuration |

## Summary

Agent Registration Processors is a small but important extension boundary in the OpenFrame client registration lifecycle. `DefaultAgentRegistrationProcessor` keeps the base client functional by supplying a Spring-discoverable fallback that performs diagnostic-only post-processing. Deployments that need additional registration behavior can provide their own `AgentRegistrationProcessor`, while the default implementation remains deliberately side-effect-free and easy to reason about.
