# Agent Registration Transformers

## Purpose

The Agent Registration Transformers module normalizes tool-specific agent identifiers during OpenFrame client registration. It exposes one strategy contract, `ToolAgentIdTransformer`, and two concrete implementations:

- Fleet MDM identifiers are resolved against Fleet MDM hosts and converted to the host's positive numeric ID.
- MeshCentral identifiers are formatted into the node-ID representation expected by MeshCentral.

The implementations are provided by the OpenFrame OSS Library's `openframe-client-core` artifact at version `7.0.11`. In this repository, that library code runs as part of the `openframe/services/openframe-client` service.

## Module Location and Ownership

| Item | Value |
|---|---|
| Source repository | [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib) |
| Artifact | `com.openframe.oss:openframe-client-core` |
| Source revision | `7a569d782b661df3a80986fb78063b66ec1c244b` |
| Runtime service | `openframe/services/openframe-client` |
| Package | `com.openframe.client.service.agentregistration.transformer` |
| Spring model | Component-scanned implementations of `ToolAgentIdTransformer` |

## Architecture Overview

The registration processor selects a transformer using the registered tool type. Each transformer receives the machine identifier, the tool-reported agent identifier, and whether the operation is the last attempt. It returns the identifier that should be persisted or used for subsequent tool operations.

```mermaid
flowchart LR
    Registration["Agent Registration"] --> Processor["Registration Processor"]
    Processor --> Selector["Tool Type Selection"]
    Selector --> Contract["ToolAgentIdTransformer"]
    Contract --> Fleet["Fleet MDM Transformer"]
    Contract --> Mesh["MeshCentral Transformer"]
    Fleet --> FleetApi["Fleet MDM SDK"]
    Fleet --> Facts["Fleet Host Facts Writer"]
    Fleet --> HostId["Positive Fleet Host ID"]
    Mesh --> MeshId["MeshCentral Node ID"]
```

## Transformer Contract

[ToolAgentIdTransformer](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/agentregistration/transformer/ToolAgentIdTransformer.java) defines the strategy boundary:

- `getToolType()` identifies the tool handled by the implementation.
- `transform(String machineId, String agentToolId, boolean lastAttempt)` converts the reported identifier.

The contract deliberately does not prescribe retry, persistence, or error-state handling. Those responsibilities remain with the registration workflow. The Fleet implementation explicitly documents that unresolved identifiers remain failures for the registration writer to retry or persist as `ERROR`.

## Implementations

### Fleet MDM Transformation

[FleetMdmAgentIdTransformer](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/agentregistration/transformer/FleetMdmAgentIdTransformer.java) handles `ToolType.FLEET_MDM`.

Its resolution sequence is:

1. Reject a blank agent identifier with `IllegalArgumentException`.
2. Obtain a Fleet MDM client from `FleetMdmClients`.
3. Search hosts using the reported value as a UUID, requesting up to two results.
4. Keep hosts whose UUID matches exactly and whose host ID is positive and whose osquery version is present.
5. If several UUID matches remain, select the host with the latest non-blank `lastEnrolledAt` value.
6. If UUID lookup fails, fetch a host by identifier for instance-mode devices and require an exact `osqueryHostId` match.
7. Return the selected Fleet numeric host ID as a string.
8. Opportunistically write host facts through `FleetHostFactsWriter`; a facts-write failure is logged but does not fail registration.

A missing host, an invalid host, a Fleet lookup failure, or another unexpected exception is surfaced as an `IllegalStateException` with the resolution context logged. A `FleetMdmNotFoundException` from the identifier lookup is treated as an ordinary unresolved candidate so the workflow can report the final failure consistently.

```mermaid
flowchart TD
    Start["Reported Fleet Identifier"] --> Blank{"Identifier blank?"}
    Blank -->|"yes"| Reject["Throw IllegalArgumentException"]
    Blank -->|"no"| Uuid["Search hosts by UUID"]
    Uuid --> MatchUuid{"Valid UUID match?"}
    MatchUuid -->|"yes"| Select["Select newest enrolled host"]
    MatchUuid -->|"no"| Osquery["Fetch host by identifier"]
    Osquery --> MatchOsquery{"Exact osquery host ID and valid host?"}
    MatchOsquery -->|"yes"| Select
    MatchOsquery -->|"no"| Fail["Throw unresolved-host failure"]
    Select --> Facts["Attempt host-facts write"]
    Facts --> Return["Return positive numeric host ID"]
```

### MeshCentral Transformation

[MeshCentralAgentIdTransformer](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/agentregistration/transformer/MeshCentralAgentIdTransformer.java) handles `ToolType.MESHCENTRAL`.

The output format depends on two properties:

| Property | Default | Behavior |
|---|---:|---|
| `openframe.client.meshcentral.node-id` | empty | Supplies the tenant or node prefix when tenant-scoped IDs are enabled |
| `openframe.client.meshcentral.tenant-scoped-node-id` | `false` | Selects tenant-scoped or legacy formatting |

When tenant-scoped formatting is enabled, the result is `node/{nodeId}/{agentToolId}`. Otherwise, the legacy default is `node//{agentToolId}`. A blank input is logged and returned unchanged rather than rejected. The `machineId` is used for diagnostic logging and does not alter the generated identifier.

## End-to-End Registration Flow

```mermaid
sequenceDiagram
    participant Client as "OpenFrame Client"
    participant Processor as "Registration Processor"
    participant Transformer as "ID Transformer"
    participant Tool as "Fleet MDM or MeshCentral"
    participant Writer as "Registration Writer"

    Client->>Processor: Report machine and tool agent ID
    Processor->>Transformer: transform(machineId, agentToolId, lastAttempt)
    alt Fleet MDM
        Transformer->>Tool: Resolve UUID or osquery host ID
        Tool-->>Transformer: Host with numeric ID
        Transformer->>Writer: Best-effort host facts update
    else MeshCentral
        Transformer->>Transformer: Apply configured node format
    end
    Transformer-->>Processor: Normalized agent ID
    Processor->>Writer: Persist registration result
```

## Error and Retry Semantics

- Blank Fleet identifiers are input validation errors and fail immediately.
- Blank MeshCentral identifiers are tolerated and returned unchanged, preserving the existing registration value while emitting a warning.
- Fleet host lookup failures are wrapped as transformation failures. The transformer does not decide whether to retry; the registration processor or writer owns that policy.
- Fleet host-facts persistence is deliberately non-blocking. The host ID transformation remains successful if facts enrichment fails.
- The `lastAttempt` argument is part of the shared contract but is not used by either supplied implementation. Retry and terminal-attempt behavior therefore belongs outside this module.

## Observability

The implementations log the machine identifier and tool identifier at important decision points:

- Fleet search results and UUID matches.
- Fleet osquery-host-ID matches.
- Successful Fleet ID conversion.
- Fleet resolution and facts-write failures.
- MeshCentral blank inputs and converted identifiers.

Operational logs should be treated as potentially sensitive because identifiers can correlate a machine with an external management system. The code avoids making host-facts enrichment a registration availability dependency, which helps keep the primary registration path resilient.

## Configuration and Integration Notes

MeshCentral configuration is read through Spring `@Value` fields. The legacy empty-domain form remains the default for compatibility, while tenant-scoped formatting is opt-in through `openframe.client.meshcentral.tenant-scoped-node-id`.

Fleet resolution depends on `FleetMdmClients`, the Fleet MDM SDK client, `FleetHostFactsWriter`, and the `Host` model. Those collaborators are outside the supplied component set, so their detailed contracts should be documented from their defining source before changing this module.

The module is consumed inside the OpenFrame client registration flow rather than exposed as an HTTP endpoint. It publishes no independent runtime route or message topic.

## Detailed Sub-Module Documentation

The implementation details are split into the following generated documents:

- [Transformer Contract](transformer-contract.md)
- [Fleet MDM Transformer](fleet-mdm-transformer.md)
- [MeshCentral Transformer](meshcentral-transformer.md)

## Source Components

- [ToolAgentIdTransformer](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/agentregistration/transformer/ToolAgentIdTransformer.java)
- [FleetMdmAgentIdTransformer](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/agentregistration/transformer/FleetMdmAgentIdTransformer.java)
- [MeshCentralAgentIdTransformer](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/agentregistration/transformer/MeshCentralAgentIdTransformer.java)
