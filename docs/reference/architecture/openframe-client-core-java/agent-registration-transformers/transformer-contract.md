# Transformer Contract

The Transformer Contract module defines the extension point used during agent registration to convert a tool-specific agent identifier into the identifier representation expected by OpenFrame. It is a small Java interface in the OpenFrame Client Core library, but it establishes a stable boundary between registration orchestration and integrations for individual remote-management tools.

The contract is implemented by tool-specific transformers. The module tree identifies implementations for FleetMdm, MeshCentral, and a generic tool-agent transformer. The interface itself does not select an implementation, persist results, perform network operations, or define the transformation algorithm.

## Module Context

Transformer Contract is a child of Agent Registration Transformers in OpenFrame Client Core Java. It is consumed by the client-side agent-registration flow, where a machine identifier and a tool-provided agent identifier must be interpreted together.

```mermaid
flowchart TD
    Registration["Agent Registration Flow"] --> TransformerSelection["Transformer Selection"]
    TransformerSelection --> TransformerContract["Transformer Contract"]
    TransformerContract --> Fleet["FleetMdm Transformer"]
    TransformerContract --> Mesh["MeshCentral Transformer"]
    TransformerContract --> Tool["Tool Agent Transformer"]
    Fleet --> RegistrationResult["Registration Result"]
    Mesh --> RegistrationResult
    Tool --> RegistrationResult
```

The interface is supplied by the `com.openframe.oss:openframe-client-core` artifact from the OpenFrame OSS Library. The referenced library source is available in [ToolAgentIdTransformer.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/agentregistration/transformer/ToolAgentIdTransformer.java).

## Contract Definition

The contract declares two operations:

```java
public interface ToolAgentIdTransformer {

    ToolType getToolType();

    String transform(String machineId, String agentToolId, boolean lastAttempt);

}
```

### `getToolType`

`getToolType()` identifies the remote-management tool associated with an implementation. The return type is `ToolType`, supplied by the OpenFrame data model. A registration coordinator can use this value to associate a transformer with the tool-specific agent identifier it understands.

The interface does not document a default value, nullability policy, or lookup strategy. Implementations and the component that selects them are responsible for enforcing those policies.

### `transform`

`transform(String machineId, String agentToolId, boolean lastAttempt)` produces a transformed identifier as a `String`.

The parameters represent three pieces of registration context:

| Parameter | Role in the contract | Contractual implication |
| --- | --- | --- |
| `machineId` | The OpenFrame machine identifier associated with the registration attempt | The transformation may use machine identity when deriving the result. The interface does not prescribe its format. |
| `agentToolId` | The identifier supplied by the external tool or agent | The implementation is responsible for interpreting and converting the tool-specific value. |
| `lastAttempt` | Whether the current registration attempt is the final attempt known to the caller | An implementation may use attempt-finality to choose validation, fallback, or failure behavior. The interface does not define that behavior. |

The return type is a string because the resulting identifier is intended to cross the boundary back into registration processing. The interface does not specify whether the value is newly generated, normalized, selected from an existing value, or unchanged.

## Architecture

Transformer Contract separates registration coordination from tool-specific identifier rules. The coordinator needs only two capabilities: determine which tool an implementation serves and request a transformation. Tool integrations remain behind the interface.

```mermaid
flowchart LR
    RegistrationCoordinator["Registration Coordinator"] -->|"selects tool implementation"| Transformer["ToolAgentIdTransformer"]
    Transformer -->|"getToolType()"| ToolType["ToolType"]
    Transformer -->|"transform(machineId, agentToolId, lastAttempt)"| Identifier["Transformed Identifier"]
    Identifier --> RegistrationCoordinator
```

This design provides the following boundaries:

- **Registration boundary:** The registration flow owns when transformation is requested.
- **Tool boundary:** Each implementation owns the rules for one tool type.
- **Model boundary:** `ToolType` communicates the implementation's supported tool without exposing implementation details.
- **Result boundary:** A transformed `String` returns control to the caller without requiring the caller to know how the value was produced.

## Runtime Interaction

A typical interaction has four stages. The exact selection mechanism and error handling are outside this interface and must be inferred from the caller or implementation.

```mermaid
sequenceDiagram
    participant Coordinator as Registration Coordinator
    participant Transformer as Tool Transformer
    participant Model as Registration Model
    Coordinator->>Transformer: getToolType()
    Transformer-->>Coordinator: ToolType
    Coordinator->>Transformer: transform(machineId, agentToolId, lastAttempt)
    Transformer-->>Coordinator: transformed identifier
    Coordinator->>Model: continue registration with identifier
```

The diagram describes the contract call sequence rather than a guaranteed implementation detail. In particular, the interface does not require `getToolType()` to be called immediately before `transform()`, nor does it require a model object to be passed to the transformer.

## Data Flow

The identifier data flow is intentionally narrow:

```mermaid
flowchart TD
    Machine["Machine Identifier"] --> TransformInput["Transformation Inputs"]
    Agent["Tool Agent Identifier"] --> TransformInput
    Attempt["Final Attempt Flag"] --> TransformInput
    TransformInput --> Transformer["ToolAgentIdTransformer"]
    Transformer --> Output["Transformed Identifier"]
    Output --> Registration["Agent Registration Processing"]
```

Only the three declared arguments enter the transformation operation. There is no configuration object, network client, persistence dependency, or callback in the contract. Any such dependencies belong to a concrete transformer or to the surrounding registration services.

## Implementations In the Module Tree

The surrounding module tree identifies three implementation modules under Agent Registration Transformers:

- **Tool Agent Transformer:** A generic tool-oriented implementation associated with the contract's package.
- **FleetMdm Transformer:** A transformer for FleetMdm agent identifiers.
- **MeshCentral Transformer:** A transformer for MeshCentral agent identifiers.

These names establish the intended extension structure, but the interface does not encode their algorithms or guarantee that every implementation handles the inputs identically. For implementation-specific behavior, inspect the corresponding transformer source and its registration caller.

## Lifecycle And Attempt Semantics

The `lastAttempt` flag is the contract's only explicit lifecycle signal. It allows a transformer to distinguish an ordinary registration attempt from the final attempt known to the caller.

The interface does not state whether a final attempt should:

- return a fallback identifier,
- reject an invalid tool identifier,
- stop retry-oriented work,
- record a terminal state, or
- behave exactly like earlier attempts.

Consequently, callers should treat the flag as an input to the selected implementation rather than as a globally defined policy. Tests and operational documentation for each concrete transformer should define the expected behavior.

## Extension Guidelines

A new transformer implementation should:

1. Implement `ToolAgentIdTransformer`.
2. Return the correct `ToolType` from `getToolType()`.
3. Define how `machineId`, `agentToolId`, and `lastAttempt` are interpreted.
4. Return a value compatible with the registration flow's expectations.
5. Document validation, retry, and final-attempt behavior.
6. Be registered with the surrounding agent-registration transformer selection mechanism.

The contract itself does not provide a registration annotation, factory, map, or dependency-injection configuration. Those integration details belong to the parent agent-registration services.

## Error And Validation Boundaries

No exceptions are declared by either method. This means the Java signature does not constrain whether an implementation:

- validates null or empty identifiers,
- throws a runtime exception,
- returns an unchanged identifier,
- returns a fallback value, or
- delegates failure handling to the caller.

Callers and implementations should therefore agree on validation and failure semantics outside the interface. A change to those semantics can affect registration retries and should be covered by implementation-level tests.

## Testing Considerations

Tests for a concrete transformer should cover the contract's observable dimensions:

| Area | Suggested scenarios |
| --- | --- |
| Tool identity | `getToolType()` returns the tool represented by the implementation. |
| Normal transformation | A valid machine identifier and tool agent identifier produce the expected result. |
| Machine context | Different machine identifiers produce the expected tool-specific behavior. |
| Attempt state | Normal and final attempts are handled according to the implementation's policy. |
| Invalid input | Null, empty, malformed, or otherwise unsupported identifiers follow documented failure behavior. |
| Repeatability | Repeating a transformation with the same inputs has the expected deterministic or stateful behavior. |

These are test-design recommendations derived from the method signatures. They are not behaviors implemented by the interface itself.

## Dependencies And Ownership

The source file imports only `ToolType` from `com.openframe.data.document.tool`. The interface therefore has a minimal compile-time dependency surface:

```mermaid
flowchart LR
    Contract["ToolAgentIdTransformer"] --> ToolType["ToolType"]
    Implementation["Concrete Transformer"] --> Contract
    Registration["Agent Registration Services"] --> Implementation
```

The contract source belongs to the OpenFrame OSS Library and is consumed at runtime by this repository's OpenFrame client service through the `openframe-client-core` library artifact. The implementation source and its selection configuration should be consulted when documenting concrete registration behavior.

## Scope And Limitations

Transformer Contract defines an API boundary, not a complete registration workflow. It does not specify:

- how a transformer is discovered or selected,
- how `ToolType` values are configured,
- how identifiers are persisted,
- how registration requests are sent,
- how retries are scheduled,
- how failures are reported, or
- how transformed identifiers are validated after return.

Those concerns belong to the surrounding agent-registration services and the concrete transformer implementations. This module's stable responsibility is to make tool-specific identifier conversion available through a common interface.
