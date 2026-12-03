# Meshcentral Transformer

## Overview

The Meshcentral Transformer converts a MeshCentral agent identifier into the tool identifier expected by OpenFrame agent-registration services. It is a small Spring component in the OpenFrame Client Core library and is selected when the registered tool type is `MESHCENTRAL`.

The transformer supports two identifier formats:

- **Tenant-scoped format:** `node/{nodeId}/{agentToolId}`
- **Legacy format:** `node//{agentToolId}`

The tenant-scoped format is enabled explicitly through configuration. The legacy format remains the default for compatibility with existing MeshCentral integrations.

The implementation is supplied by the OpenFrame OSS Library and runs as part of the repository's `openframe-client` service. See the verified [Meshcentral Transformer source](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/agentregistration/transformer/MeshCentralAgentIdTransformer.java).

## Purpose and Scope

The Meshcentral Transformer has three responsibilities:

1. Identify itself as the transformer for `ToolType.MESHCENTRAL`.
2. Preserve blank agent identifiers without producing a synthetic identifier.
3. Add the configured MeshCentral node prefix to a nonblank agent identifier using either the tenant-scoped or legacy format.

It does not contact MeshCentral, validate the agent identifier against a remote API, resolve a machine, or persist registration state. Those responsibilities remain with the surrounding agent-registration workflow.

## Position in the Registration Architecture

The transformer implements the `ToolAgentIdTransformer` contract from the OpenFrame Client Core library. The registration pipeline can therefore treat tool-specific identifier conversion as a polymorphic operation: it supplies the machine identifier, the raw tool identifier, and an attempt flag, while the Meshcentral Transformer returns the identifier format required by MeshCentral.

```mermaid
flowchart LR
    RegistrationService["Agent Registration Service"] --> TransformerContract["Tool Agent ID Transformer"]
    TransformerContract --> MeshcentralTransformer["Meshcentral Transformer"]
    MeshcentralTransformer --> RegistrationState["Registration Orchestration"]
    MeshcentralTransformer --> MeshcentralId["Meshcentral Tool Identifier"]
```

The `lastAttempt` contract argument is accepted by the interface, but this implementation intentionally does not use it. The source names the parameter `__`, making that behavior explicit.

## Component Structure

The component is a Spring-managed bean annotated with `@Component`. Lombok's `@Slf4j` supplies structured logging through the class logger. Configuration values are injected into private fields with Spring's `@Value` support.

```mermaid
classDiagram
    class ToolAgentIdTransformer {
        <<interface>>
        +getToolType() ToolType
        +transform(machineId, agentToolId, lastAttempt) String
    }

    class MeshCentralAgentIdTransformer {
        -LEGACY_NODE_PREFIX: String
        -nodeId: String
        -tenantScopedNodeId: boolean
        +getToolType() ToolType
        +transform(machineId, agentToolId, ignoredAttempt) String
    }

    ToolAgentIdTransformer <|.. MeshCentralAgentIdTransformer
```

### Tool Type Selection

`getToolType()` returns `ToolType.MESHCENTRAL`. The registration layer uses this value to associate the component with MeshCentral rather than with another supported tool such as Fleet MDM.

### Configuration State

The component reads two properties:

| Property | Default | Meaning |
| --- | --- | --- |
| `openframe.client.meshcentral.node-id` | Empty string | Node or tenant prefix inserted in tenant-scoped identifiers. |
| `openframe.client.meshcentral.tenant-scoped-node-id` | `false` | Selects the tenant-scoped format when `true`; otherwise selects the legacy format. |

The configuration is evaluated through Spring property injection when the component is created. The transformer does not reload these values during an individual transformation.

## Transformation Flow

The transformation is deterministic for a given agent identifier and injected configuration. The machine identifier is used for diagnostic logging but does not alter the returned value.

```mermaid
flowchart TD
    Start["Receive machine ID and agent tool ID"] --> BlankCheck{"Agent ID blank?"}
    BlankCheck -->|"Yes"| Warn["Log warning"]
    Warn --> ReturnBlank["Return original blank value"]
    BlankCheck -->|"No"| ScopeCheck{"Tenant-scoped mode enabled?"}
    ScopeCheck -->|"Yes"| ScopedFormat["Build node slash node ID slash agent ID"]
    ScopeCheck -->|"No"| LegacyFormat["Build node slash slash agent ID"]
    ScopedFormat --> Info["Log transformed identifier"]
    LegacyFormat --> Info
    Info --> ReturnId["Return transformed identifier"]
```

### Blank Identifier Handling

The implementation uses Apache Commons Lang `StringUtils.isBlank`, so whitespace-only values are treated as blank as well as `null` and empty strings. For a blank value, it:

1. Logs a warning containing the machine identifier.
2. Returns the original `agentToolId` unchanged.
3. Does not add a `node/` prefix.

This behavior avoids manufacturing an identifier that could appear valid while retaining the caller's original value for downstream handling.

### Tenant-Scoped Format

When `openframe.client.meshcentral.tenant-scoped-node-id` is `true`, the result is constructed as:

```text
node/{nodeId}/{agentToolId}
```

For example, with `nodeId` set to `tenant-a` and the agent identifier set to `abc123`, the returned value is `node/tenant-a/abc123`.

The implementation does not independently reject a blank `nodeId`. If tenant-scoped mode is enabled while the node ID is empty, the resulting value follows the same concatenation rule and should be treated as a configuration error by deployment validation or operations.

### Legacy Format

When tenant-scoped mode is `false`, the result is constructed as:

```text
node//{agentToolId}
```

For example, the raw identifier `abc123` becomes `node//abc123`. The double slash is intentional: it preserves the legacy empty-domain form while older MeshCentral deployments are migrated. The source contains a TODO indicating that this compatibility form is expected to be removed after the relevant MeshCentral release.

## Data Flow and Side Effects

The transformation has no network or storage side effects. Its only external behavior is logging.

```mermaid
sequenceDiagram
    participant Registration as Agent Registration
    participant Transformer as Meshcentral Transformer
    participant Config as Spring Configuration

    Registration->>Transformer: transform(machineId, agentToolId, lastAttempt)
    Transformer->>Config: Read injected node ID and mode
    alt agent ID is blank
        Transformer-->>Registration: Original blank value
        Transformer->>Transformer: Write warning log
    else agent ID is present
        Transformer->>Transformer: Build scoped or legacy identifier
        Transformer-->>Registration: Transformed identifier
        Transformer->>Transformer: Write informational log
    end
```

The `lastAttempt` value is not consulted, and the machine identifier is not embedded in the transformed identifier. It is included in warning and informational log records to support correlation with registration activity.

## Logging Behavior

The component emits two relevant log patterns:

- A warning when the MeshCentral agent identifier is blank, including `machineId`.
- An informational message after a nonblank identifier is transformed, including `machineId`, the original identifier, and the transformed identifier.

Because the informational message contains both the original and transformed identifiers, deployments should apply their normal log access and retention controls. Agent identifiers may be operationally sensitive even when they are not authentication secrets.

## Integration Contract

The `ToolAgentIdTransformer` contract defines the following operations:

| Operation | Meshcentral Transformer behavior |
| --- | --- |
| `getToolType()` | Returns `MESHCENTRAL`. |
| `transform(machineId, agentToolId, lastAttempt)` | Returns the unchanged blank value or a prefixed nonblank value. |
| Attempt awareness | The attempt flag is ignored. |
| Failure signaling | Blank input does not throw; it is logged and returned unchanged. |

This behavior differs from a transformer that resolves an external resource before returning an ID. In particular, the Meshcentral Transformer does not retry, query a MeshCentral API, or throw when the identifier is blank.

## Configuration Examples

### Legacy Compatibility Mode

The default behavior requires no MeshCentral-specific mode override. A raw identifier such as `abc123` is transformed to `node//abc123`.

```yaml
openframe:
  client:
    meshcentral:
      tenant-scoped-node-id: false
```

### Tenant-Scoped Mode

Tenant-scoped mode requires both the feature flag and a meaningful node ID.

```yaml
openframe:
  client:
    meshcentral:
      node-id: tenant-a
      tenant-scoped-node-id: true
```

With this configuration, `abc123` becomes `node/tenant-a/abc123`.

The exact property source used by a deployment can vary with the service configuration assembly. The names above are the property keys consumed directly by the component.

## Operational Considerations

### Migration To Tenant-Scoped IDs

A deployment moving from legacy IDs to tenant-scoped IDs should coordinate the configuration change with the MeshCentral release and the registration data that consumes the identifier. Switching the flag changes the returned identifier format for every subsequent transformation; the component does not migrate previously stored identifiers.

A safe rollout should verify:

1. The configured node ID is nonblank and matches the intended tenant or domain.
2. The receiving MeshCentral integration accepts `node/{nodeId}/{agentToolId}`.
3. Existing registrations using `node//{agentToolId}` remain readable or are migrated by the surrounding registration process.
4. Logs no longer show unexpected blank identifiers after the change.

### Input Validation

Only the agent identifier is checked for blankness. The component does not validate path separators, whitespace within a nonblank identifier, or the contents of `nodeId`. If those constraints matter to the receiving system, validate them at configuration or registration boundaries rather than relying on this formatter.

### Failure Diagnosis

When a registration does not produce the expected MeshCentral identifier, inspect the following in order:

1. Confirm the selected tool type is `MESHCENTRAL`.
2. Check whether the raw agent identifier is blank or whitespace-only.
3. Check the effective value of `openframe.client.meshcentral.tenant-scoped-node-id`.
4. If tenant-scoped mode is enabled, verify `openframe.client.meshcentral.node-id`.
5. Compare the informational transformation log with the identifier expected by the MeshCentral integration.

## Testing Guidance

Tests for this component should cover the behavior implied by the implementation:

| Scenario | Expected result |
| --- | --- |
| Nonblank ID in default mode | `node//{agentToolId}` |
| Nonblank ID in tenant-scoped mode | `node/{nodeId}/{agentToolId}` |
| Empty ID | Empty value returned and warning logged |
| `null` ID | `null` returned and warning logged |
| Whitespace-only ID | Original whitespace value returned and warning logged |
| Any `lastAttempt` value | Same output for the same input and configuration |
| Blank configured node ID in scoped mode | Concatenation follows the implementation; deployment validation should prevent this configuration |

The test suite should also verify `getToolType()` returns `ToolType.MESHCENTRAL` and that the machine identifier affects logs only, not the transformed value.

## Source and Ownership

The implementation documented here belongs to the OpenFrame OSS Library's OpenFrame Client Core artifact, version `7.0.11` as consumed by OpenFrame OSS Tenant. At runtime, the tenant repository packages and runs it through the `openframe-client` service. The source is maintained in the library repository rather than in the tenant repository.

For the surrounding registration workflow, refer to the agent-registration services and processors in the module tree. This document intentionally focuses on the Meshcentral-specific identifier transformation and does not duplicate the broader registration lifecycle.
