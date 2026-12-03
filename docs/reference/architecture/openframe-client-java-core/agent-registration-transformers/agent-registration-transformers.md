# Agent Registration Transformers

## Purpose

The Agent Registration Transformers module normalizes tool-reported agent identifiers during OpenFrame client registration. It is part of the `com.openframe.oss:openframe-client-core` library at version `7.0.11`, supplied by [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib) and executed by this repository's OpenFrame client service.

The module exposes one strategy contract, `ToolAgentIdTransformer`, and two tool-specific implementations:

- `FleetMdmAgentIdTransformer` resolves a Fleet MDM UUID or osquery host identifier to the enrolled host's positive numeric ID.
- `MeshCentralAgentIdTransformer` converts a MeshCentral agent identifier to the node identifier format expected by the configured MeshCentral deployment.

The transformed value is the canonical tool identifier used by later registration and tool-connection processing. This module does not itself persist registration state, retry failed registrations, or expose HTTP endpoints. Those responsibilities remain with the surrounding registration workflow.

## Scope and Runtime Context

The module runs inside the OpenFrame client application, rather than as an independently deployed service. A registration processor selects a transformer by `ToolType`, invokes `transform`, and passes the resulting identifier to the registration flow. The transformer implementations are Spring components, so component scanning supplies them to the application at runtime.

The source implementation is in the upstream library:

- [ToolAgentIdTransformer.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/agentregistration/transformer/ToolAgentIdTransformer.java)
- [FleetMdmAgentIdTransformer.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/agentregistration/transformer/FleetMdmAgentIdTransformer.java)
- [MeshCentralAgentIdTransformer.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/agentregistration/transformer/MeshCentralAgentIdTransformer.java)

## Architecture Overview

```mermaid
flowchart LR
    Registration["Agent Registration Workflow"] --> Selector["Tool Type Selection"]
    Selector --> Contract["Tool Agent ID Transformer"]
    Contract --> Fleet["Fleet MDM Transformer"]
    Contract --> Mesh["MeshCentral Transformer"]
    Fleet --> FleetSdk["Fleet MDM SDK"]
    Fleet --> Facts["Fleet Host Facts Writer"]
    Fleet --> Canonical["Canonical Tool ID"]
    Mesh --> MeshConfig["MeshCentral Configuration"]
    Mesh --> Canonical
    Canonical --> RegistrationState["Registration and Tool Connection State"]
```

The interface is intentionally small: a transformer identifies its supported `ToolType` and converts an incoming identifier. This keeps tool-specific identifier rules isolated from the broader registration processor.

## Component Responsibilities

| Component | Supported tool | Responsibility | External input | Output |
| --- | --- | --- | --- | --- |
| `ToolAgentIdTransformer` | Any supported tool | Defines the transformer contract | Machine ID, reported agent ID, attempt flag | Canonical agent ID |
| `FleetMdmAgentIdTransformer` | `ToolType.FLEET_MDM` | Resolves and validates a Fleet host, stores opportunistic host facts, and returns the numeric Fleet host ID | UUID or osquery host identifier | Positive numeric host ID as text |
| `MeshCentralAgentIdTransformer` | `ToolType.MESHCENTRAL` | Applies the configured MeshCentral node namespace format | MeshCentral agent ID | `node/<agent>` or `node/<configured-node>/<agent>` |

## Transformation Contract

`ToolAgentIdTransformer` defines two operations:

- `getToolType()` declares which `ToolType` the implementation handles.
- `transform(String machineId, String agentToolId, boolean lastAttempt)` converts the reported identifier.

The `machineId` provides correlation context for logs and host-facts persistence. The `lastAttempt` flag is part of the shared contract. Fleet MDM currently does not branch on it, and MeshCentral intentionally names the parameter as unused. Retry ownership therefore remains outside this module.

A transformer should return a value only when it can apply the tool's identifier rules. Implementations may preserve an input value or throw, depending on whether the input is malformed, unresolved, or simply requires no transformation.

## Fleet MDM Transformation

### Resolution Strategy

`FleetMdmAgentIdTransformer` handles two Fleet identifier shapes. It tries them in a deterministic order:

1. Search Fleet hosts using the reported value as a UUID.
2. If no valid UUID match exists, retrieve a host by identifier and verify that the value equals `osqueryHostId`.
3. Accept only a host with a positive numeric Fleet ID and a non-blank osquery version.
4. Return the Fleet host ID as a string.
5. Attempt to persist host facts without allowing facts persistence to fail the identifier transformation.

```mermaid
flowchart TD
    Start["Reported Fleet Identifier"] --> Blank{"Identifier blank?"}
    Blank -->|"yes"| Invalid["Throw IllegalArgumentException"]
    Blank -->|"no"| UuidSearch["Search hosts by UUID"]
    UuidSearch --> UuidCandidate{"Valid UUID host?"}
    UuidCandidate -->|"yes"| Match["Select newest enrolled host"]
    UuidCandidate -->|"no"| IdentifierLookup["Fetch host by identifier"]
    IdentifierLookup --> OsqueryCandidate{"Matching osquery host ID?"}
    OsqueryCandidate -->|"yes"| Match
    OsqueryCandidate -->|"no"| Unresolved["Throw unresolved host error"]
    Match --> Facts["Fill host facts best effort"]
    Facts --> Result["Return positive Fleet host ID"]
```

### UUID Lookup

The UUID path calls `FleetMdmClient.searchHosts(uuid, 0, 2)`. Search results are filtered so that:

- The host UUID exactly equals the input.
- The host has a positive, non-null `id`.
- The host has a non-blank `osqueryVersion`.

If multiple valid hosts remain, the transformer chooses the one with the greatest `lastEnrolledAt` value. A blank enrollment timestamp is treated as an empty string, which sorts before a non-blank timestamp under the normal string comparison used by the implementation.

### Osquery Host Identifier Lookup

Some instance-mode devices report an `osqueryHostId` that the host search does not match. The fallback calls `FleetMdmClient.getHostByIdentifier(identifier)`, then verifies the returned host's `osqueryHostId` exactly matches the input. A `FleetMdmNotFoundException` is treated as an empty lookup result and logged at info level; other exceptions follow the general failure path.

### Validation and Failure Semantics

Fleet MDM uses distinct failure categories:

- A blank input immediately raises `IllegalArgumentException` with the message `Fleet agent identifier must not be blank`.
- A lookup that returns no acceptable host raises an `IllegalStateException` whose message starts with `No valid fleetmdm-agent mdm host found for machine`.
- Unexpected lookup or processing failures are logged with the machine ID and identifier, then wrapped in `IllegalStateException` with the message `Failed to transform Fleet MDM agent tool ID`.
- Failure to write host facts is logged as a warning and does not fail the transformation.

This separation is important because the registration writer or processor owns retry behavior and error persistence. The transformer only reports whether it could produce a canonical ID.

### Host Facts Side Effect

After a host is resolved, `FleetHostFactsWriter.fill(machineId, host)` receives the complete host returned by Fleet. This is an opportunistic side effect: the lookup already provides the facts, but a facts-writing error must never prevent the tool connection from using the successfully resolved host ID.

## MeshCentral Transformation

`MeshCentralAgentIdTransformer` handles `ToolType.MESHCENTRAL` and applies one of two identifier formats controlled by configuration:

| `openframe.client.meshcentral.tenant-scoped-node-id` | Result format | Meaning |
| --- | --- | --- |
| `false` or unset | `node/<agentToolId>` | Legacy empty-domain form retained as the default during migration |
| `true` | `node/<nodeId>/<agentToolId>` | Tenant-scoped node form |

The `nodeId` value comes from `openframe.client.meshcentral.node-id`. The implementation does not validate whether this configured value is blank before constructing a tenant-scoped identifier, so deployment configuration should provide it whenever tenant-scoped mode is enabled.

A blank MeshCentral agent ID is not treated as an exception. The transformer logs a warning and returns the blank value unchanged. This behavior differs intentionally from Fleet MDM, where a blank identifier is invalid because resolution requires a lookup key.

```mermaid
flowchart TD
    Input["MeshCentral Agent ID"] --> Blank{"Identifier blank?"}
    Blank -->|"yes"| Preserve["Log warning and preserve input"]
    Blank -->|"no"| Scope{"Tenant scoped mode?"}
    Scope -->|"yes"| Scoped["Build node/node ID/agent ID"]
    Scope -->|"no"| Legacy["Build node/agent ID"]
    Preserve --> Output["Return transformed value"]
    Scoped --> Output
    Legacy --> Output
```

The legacy form is marked for removal after the corresponding MeshCentral release. Until that migration is complete, the default remains compatible with the existing empty-domain representation.

## End-to-End Registration Flow

```mermaid
sequenceDiagram
    participant Processor as "Registration Processor"
    participant Transformer as "Selected Transformer"
    participant Fleet as "Fleet MDM Client"
    participant Facts as "Host Facts Writer"
    participant State as "Registration State"

    Processor->>Transformer: transform(machine ID, reported ID, last attempt)
    alt Fleet MDM transformation
        Transformer->>Fleet: Search by UUID
        Fleet-->>Transformer: Candidate hosts
        Transformer->>Fleet: Fallback lookup by identifier when needed
        Fleet-->>Transformer: Enrolled host or not found
        Transformer->>Facts: Fill host facts on successful match
        Facts-->>Transformer: Best-effort result
    else MeshCentral transformation
        Transformer->>Transformer: Apply configured node namespace
    end
    Transformer-->>Processor: Canonical tool ID or failure
    Processor->>State: Persist registration outcome
```

The sequence shows the boundary of this module: it computes the identifier and, for Fleet MDM, writes host facts. Registration outcome persistence and retry decisions belong to the caller.

## Configuration

Only the MeshCentral implementation reads application properties directly:

| Property | Default | Used by | Operational effect |
| --- | --- | --- | --- |
| `openframe.client.meshcentral.node-id` | Empty string | `MeshCentralAgentIdTransformer` | Supplies the node segment in tenant-scoped identifiers |
| `openframe.client.meshcentral.tenant-scoped-node-id` | `false` | `MeshCentralAgentIdTransformer` | Selects tenant-scoped or legacy identifier formatting |

Fleet MDM client connectivity is supplied through the injected `FleetMdmClients` abstraction. The transformer does not construct the SDK client or read its endpoint and credentials itself. The implementation contains a TODO noting that a standard Fleet MDM SDK configuration should eventually be shared across Fleet integrations.

## Logging and Observability

The implementations log correlation and decision data using `machineId` and the reported identifier. Fleet MDM logs:

- The complete host search result before filtering.
- A successful UUID or osquery host ID match.
- The final transformed host ID.
- Not-found fallback lookups.
- Resolution errors and non-fatal host-facts write failures.

MeshCentral logs blank-input warnings and successful transformations. Operators should use the machine ID and tool identifier fields to correlate registration failures with the surrounding client registration logs.

Because host objects are rendered through `Host.toString()` in Fleet search-result logging, log configuration should be reviewed to ensure the SDK's string representation does not expose secrets or unnecessary host attributes.

## Design Decisions and Invariants

- **Strategy isolation:** Tool-specific identifier formats are implemented behind one interface instead of being embedded in registration orchestration.
- **Canonical Fleet identity:** The returned Fleet value is the positive numeric host ID, not the UUID or osquery identifier reported by the agent.
- **Newest valid enrollment wins:** When UUID search returns multiple valid records, the latest non-blank enrollment timestamp is preferred.
- **Strict Fleet validation:** A host without a positive ID or osquery version cannot resolve successfully.
- **Best-effort facts persistence:** Host facts enrich registration but cannot invalidate a successful Fleet identifier lookup.
- **Compatibility-first MeshCentral behavior:** Legacy formatting remains the default while tenant-scoped IDs are opt-in.
- **Caller-owned retries:** The `lastAttempt` parameter is available to the contract, but retry and terminal error persistence remain outside the transformers.

## Testing Considerations

Tests for this module should verify behavior at the contract boundary rather than private helper methods. The important cases are:

1. Each implementation returns the expected `ToolType`.
2. Fleet MDM rejects a blank identifier.
3. Fleet UUID lookup selects the newest valid enrolled host.
4. Fleet lookup falls back to `osqueryHostId` when UUID search cannot resolve the host.
5. Fleet not-found responses become unresolved results rather than leaking the SDK not-found exception.
6. Invalid Fleet hosts, including null IDs, non-positive IDs, and blank osquery versions, are rejected.
7. Fleet host-facts write failures do not fail a successful transformation.
8. Unexpected Fleet client failures are wrapped in the documented transformation exception.
9. MeshCentral preserves blank input and uses both legacy and tenant-scoped formats correctly.
10. Tenant-scoped MeshCentral formatting uses the configured node ID.

## Limitations and Integration Boundaries

This module does not define the complete agent registration lifecycle. It does not generate secrets, resolve organizations, install tools, issue tokens, publish messages, or store registration state. Those concerns are owned by neighboring registration services and processors in the OpenFrame client library.

The module also assumes that the caller has already selected the correct transformer and supplied the identifier associated with that tool. Passing a Fleet identifier to the MeshCentral transformer, or vice versa, is not detected by the shared contract.

## Source and Version

The documented implementations are from `com.openframe.oss:openframe-client-core` version `7.0.11`, consumed by the OpenFrame OSS Tenant service. The source links above point to the exact upstream revision represented by the provided component definitions.
