# Agent Registration Transformers

## Purpose

The Agent Registration Transformers module converts tool-reported agent identifiers into the identifiers required by OpenFrame's enrolled-tool integrations. It is part of the `openframe-client-core` artifact from the OpenFrame OSS Library and runs inside this repository's `openframe-client` service.

The module exposes one strategy contract, `ToolAgentIdTransformer`, and two concrete transformations:

- Fleet MDM identifiers are resolved against Fleet MDM hosts and converted to a positive numeric host ID.
- MeshCentral identifiers are formatted as legacy or tenant-scoped node identifiers.

The transformer selected by the surrounding registration workflow is determined by `ToolType`. Registration processing remains responsible for invoking the transformer, handling retries, and persisting terminal failures. The transformers focus on identifier validation, normalization, external lookup, and diagnostic logging.

## Source And Version Context

All three components are supplied by the OpenFrame OSS Library's `com.openframe.oss:openframe-client-core` artifact. This repository consumes the library at version `7.0.11`; the source links below identify the reviewed library revision.

- [FleetMdmAgentIdTransformer source](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/agentregistration/transformer/FleetMdmAgentIdTransformer.java)
- [MeshCentralAgentIdTransformer source](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/agentregistration/transformer/MeshCentralAgentIdTransformer.java)
- [ToolAgentIdTransformer source](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/agentregistration/transformer/ToolAgentIdTransformer.java)

## Architecture Overview

The module uses a small strategy interface so registration code can treat tool-specific identifier rules uniformly. Spring discovers the concrete implementations as components, while each implementation advertises the tool type it supports.

```mermaid
flowchart LR
    Registration["Agent Registration Workflow"] -->|"selects by ToolType"| Transformer["ToolAgentIdTransformer"]
    Transformer --> Fleet["FleetMdmAgentIdTransformer"]
    Transformer --> Mesh["MeshCentralAgentIdTransformer"]
    Fleet --> Clients["FleetMdmClients"]
    Fleet --> HostApi["Fleet MDM Host API"]
    Fleet --> Facts["FleetHostFactsWriter"]
    Mesh --> MeshConfig["MeshCentral Configuration"]
    Fleet --> Result["Numeric Fleet Host ID"]
    Mesh --> MeshResult["Formatted MeshCentral Node ID"]
```

### Component Responsibilities

| Component | Tool type | Responsibility | External state |
|---|---|---|---|
| `ToolAgentIdTransformer` | Any supported tool | Defines the common `getToolType` and `transform` contract. | None |
| `FleetMdmAgentIdTransformer` | `FLEET_MDM` | Resolves a reported UUID or osquery host ID to an enrolled Fleet host's final positive numeric ID. | Fleet MDM host records and host facts |
| `MeshCentralAgentIdTransformer` | `MESHCENTRAL` | Converts a MeshCentral agent ID into the configured node-ID format. | `openframe.client.meshcentral.node-id` and `openframe.client.meshcentral.tenant-scoped-node-id` |

## Common Transformation Contract

`ToolAgentIdTransformer` defines two operations:

- `getToolType()` identifies the tool integration handled by the implementation.
- `transform(String machineId, String agentToolId, boolean lastAttempt)` returns the identifier used for registration.

The `machineId` provides correlation context for logs and host resolution. `agentToolId` is the identifier reported by the tool. `lastAttempt` is part of the shared contract, but the current implementations do not make a different transformation based on it. Retry and failure persistence belong to the registration workflow rather than to this interface implementation.

## Fleet MDM Transformation

### Resolution Strategy

`FleetMdmAgentIdTransformer` advertises `ToolType.FLEET_MDM`. Its resolution algorithm is deliberately ordered:

1. Reject a blank reported identifier with `IllegalArgumentException`.
2. Search Fleet MDM hosts using the identifier as a UUID, requesting a small result set.
3. Keep only hosts whose UUID exactly matches and whose host ID and osquery version are usable.
4. If no UUID match is usable, query Fleet MDM directly by identifier as an osquery host ID.
5. Require the returned host's `osqueryHostId` to exactly match the requested identifier and apply the same validity checks.
6. Return the host's positive numeric ID as a string.
7. Best-effort persist the host facts discovered during the lookup.

When several UUID matches are valid, the newest enrolled host is selected using `lastEnrolledAt`. An absent enrollment timestamp sorts as an empty value, so hosts with a usable timestamp take precedence over hosts without one.

```mermaid
flowchart TD
    Start["Reported Fleet Identifier"] --> Valid{{"Identifier blank?"}}
    Valid -->|"yes"| Invalid["Raise IllegalArgumentException"]
    Valid -->|"no"| Search["Search hosts by UUID"]
    Search --> UuidMatch{{"Valid UUID match?"}}
    UuidMatch -->|"yes"| Select["Select newest enrolled host"]
    UuidMatch -->|"no"| Lookup["Fetch host by identifier"]
    Lookup --> OsqueryMatch{{"Exact osquery host ID and valid host?"}}
    OsqueryMatch -->|"yes"| Select
    OsqueryMatch -->|"no"| Failure["Raise unresolved-host failure"]
    Select --> Id["Return positive Fleet host ID"]
    Id --> Facts["Persist host facts best effort"]
    Facts --> Done["Registration continues"]
```

### Host Validity Rules

A Fleet host is considered resolvable only when:

- `host.id` is non-null and greater than zero.
- `host.osqueryVersion` is not blank.
- For the fallback lookup, `host.osqueryHostId` exactly equals the requested identifier.

These checks prevent an incomplete or provisional Fleet record from being accepted as the registration target.

### Failure And Side-Effect Boundaries

The transformer distinguishes input, lookup, and enrichment failures:

- A blank identifier is an invalid caller input and produces `IllegalArgumentException`.
- A missing Fleet host or an invalid host produces an `IllegalStateException` indicating that no valid host was resolved.
- Unexpected lookup failures are logged with the machine and identifier, then wrapped in `IllegalStateException`.
- Failure to write host facts is logged as a warning and does not invalidate an otherwise successful identifier transformation.

This boundary is important: resolving the tool ID is required for registration, while host-fact persistence is supplementary because the lookup already supplied the facts.

## MeshCentral Transformation

`MeshCentralAgentIdTransformer` advertises `ToolType.MESHCENTRAL` and performs a local formatting operation. It reads two Spring properties:

- `openframe.client.meshcentral.node-id`, defaulting to an empty value.
- `openframe.client.meshcentral.tenant-scoped-node-id`, defaulting to `false`.

For a nonblank agent ID:

- Tenant-scoped mode returns `node/{nodeId}/{agentToolId}`.
- Default legacy mode returns `node//{agentToolId}`.

A blank MeshCentral identifier is logged and returned unchanged. Unlike Fleet MDM transformation, this implementation does not perform a remote lookup or throw for blank input. The legacy form is retained for compatibility with the current MeshCentral release transition.

```mermaid
flowchart TD
    Input["MeshCentral Agent ID"] --> Blank{{"Identifier blank?"}}
    Blank -->|"yes"| ReturnBlank["Log warning and return unchanged"]
    Blank -->|"no"| Scoped{{"Tenant-scoped mode enabled?"}}
    Scoped -->|"yes"| Tenant["Build node/{nodeId}/{agentId}"]
    Scoped -->|"no"| Legacy["Build node//{agentId}"]
    Tenant --> Output["Return transformed node ID"]
    Legacy --> Output
```

## End-To-End Registration Interaction

The transformers sit between a registration processor and tool-specific systems. The processor supplies the machine and reported tool ID, uses the tool type to choose an implementation, and receives a normalized ID. Fleet MDM may additionally update local host facts during the same operation.

```mermaid
sequenceDiagram
    participant Processor as "Registration Processor"
    participant Transformer as "Selected Transformer"
    participant Fleet as "Fleet MDM"
    participant Facts as "Host Facts Writer"

    Processor->>Transformer: transform(machineId, agentToolId, lastAttempt)
    alt Fleet MDM transformation
        Transformer->>Fleet: Search or fetch enrolled host
        Fleet-->>Transformer: Host record
        Transformer->>Facts: Fill host facts
        Facts-->>Transformer: Best-effort result
        Transformer-->>Processor: Numeric host ID
    else MeshCentral transformation
        Transformer-->>Processor: Formatted node ID
    end
    Processor->>Processor: Continue registration or apply retry policy
```

## Configuration And Integration Notes

### Fleet MDM

The Fleet implementation receives its client through `FleetMdmClients` and writes discovered data through `FleetHostFactsWriter`. The class contains a TODO noting that the Fleet MDM SDK should eventually obtain its URL and API key from the installed agent context. Until that architecture changes, deployment configuration and client construction remain outside this module.

### MeshCentral

The MeshCentral implementation requires the node ID only when tenant-scoped formatting is enabled. Operators changing `openframe.client.meshcentral.tenant-scoped-node-id` should verify that downstream MeshCentral consumers expect the corresponding node-ID shape. The default remains the legacy empty-domain form for compatibility.

### Logging

Logs include the machine ID and reported identifier to support registration diagnosis. Fleet logs also record the matching method, selected host ID, and host-search results. Because identifiers can be sensitive operational data, log access should follow the deployment's normal security and retention controls.

## Operational And Testing Considerations

- Test the common contract for tool-type selection and transformation return values.
- Cover blank, valid, unresolved, and malformed identifiers separately for each tool.
- For Fleet MDM, test UUID matching, newest-enrollment selection, osquery fallback, invalid host records, not-found responses, unexpected client errors, and host-facts write failures.
- For MeshCentral, test both configuration modes and confirm that blank input remains unchanged.
- Verify that the `lastAttempt` argument is passed through by callers and that retry decisions are not accidentally moved into a transformer.
- Preserve the distinction between a failed required ID resolution and a nonfatal host-facts enrichment failure.

## Summary

Agent Registration Transformers provide the tool-specific normalization boundary for OpenFrame client registration. The interface keeps registration orchestration independent of integration details, Fleet MDM performs validated remote host resolution with best-effort fact enrichment, and MeshCentral applies configuration-driven identifier formatting. The module is intentionally narrow: it transforms identifiers and reports resolution outcomes, while registration processors own workflow state, retry behavior, and persistence.
