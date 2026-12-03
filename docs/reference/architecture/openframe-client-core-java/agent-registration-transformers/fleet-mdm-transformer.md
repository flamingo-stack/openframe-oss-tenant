# Fleet Mdm Transformer

## Overview

The Fleet Mdm Transformer resolves the identifier reported by a Fleet MDM agent into the positive numeric Fleet host ID used by OpenFrame. It is implemented by `FleetMdmAgentIdTransformer` in the OpenFrame OSS Library and runs as part of the OpenFrame Client service.

The transformer supports two identifier forms:

- A Fleet host UUID, resolved through a host search.
- An `osquery_host_id`, resolved through a direct host lookup. This path supports instance-mode devices whose identifier is not returned by the normal host search.

After a host is resolved, the transformer returns its numeric Fleet host ID and attempts to persist host facts. Host-fact persistence is deliberately best effort: a failure to store facts does not fail the tool connection.

The implementation is supplied by the `com.openframe.oss:openframe-client-core` artifact at version `7.0.11`, consumed by this repository's OpenFrame Client service. The source file is available in the [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/agentregistration/transformer/FleetMdmAgentIdTransformer.java).

## Position in the System

Fleet Mdm Transformer belongs to the agent-registration transformer layer of OpenFrame Client. The surrounding registration flow selects a transformer for the registered tool type, invokes it with the machine identity and reported tool identifier, and receives the canonical tool identifier used by subsequent client operations.

The module itself does not own registration retries or error-state persistence. Its class documentation states that an unresolved identifier is a failed resolution and that the registration writer owns retry and `ERROR` persistence.

```mermaid
flowchart LR
    Agent["Fleet MDM Agent"] --> Client["OpenFrame Client"]
    Client --> Registration["Agent Registration"]
    Registration --> Transformer["Fleet Mdm Transformer"]
    Transformer --> Fleet["Fleet MDM API"]
    Transformer --> Facts["Fleet Host Facts Writer"]
    Transformer --> RegistrationResult["Canonical Fleet Host ID"]
```

## Responsibilities

### Identifier Validation

`transform` rejects a blank or whitespace-only `agentToolId` immediately with an `IllegalArgumentException`. This protects the Fleet lookup layer from an invalid identifier and distinguishes caller input errors from lookup failures.

### Fleet Host Resolution

Resolution uses an ordered strategy:

1. Search Fleet hosts by the reported identifier as a UUID.
2. If no valid UUID match is found, retrieve a Fleet host directly by identifier and validate it as an `osquery_host_id` match.
3. Reject candidates that do not have a positive numeric Fleet host ID or a nonblank osquery version.
4. Return the selected host's numeric ID as a string.

### Host-Facts Enrichment

The Fleet host returned by the lookup contains facts that can be reused by the client. The transformer passes the host to `FleetHostFactsWriter` after successful resolution. Errors from this enrichment step are logged as warnings and are not propagated.

### Logging and Diagnostics

The implementation logs:

- The result of a UUID host search.
- The selected UUID or osquery identifier match.
- The transformed ID.
- A missing host for a direct identifier lookup.
- Resolution failures with the machine ID and reported identifier.
- Host-facts persistence failures.

The reported identifier is included in diagnostic messages, so deployments should treat these logs as operational data and apply their normal log-access controls.

## Component Structure

The transformer is a Spring component with constructor-injected collaborators.

| Component | Role |
| --- | --- |
| `FleetMdmAgentIdTransformer` | Implements the transformation contract and coordinates lookup, validation, logging, and fact enrichment. |
| `ToolAgentIdTransformer` | Contract implemented by tool-specific agent-ID transformers. |
| `FleetMdmClients` | Supplies the configured `FleetMdmClient` used for Fleet API operations. |
| `FleetMdmClient` | Performs host search and direct host lookup operations. |
| `FleetHostFactsWriter` | Persists facts obtained from the resolved Fleet host. |
| `Host` | Fleet SDK model containing the UUID, osquery host ID, numeric host ID, enrollment timestamp, and osquery version used by this flow. |
| `ToolType.FLEET_MDM` | Identifies this transformer as the Fleet MDM implementation. |

The Fleet SDK types and Fleet-specific client abstractions are dependencies of the OpenFrame Client implementation. Their detailed behavior is outside the provided component, so this document describes only the operations directly invoked by the transformer.

## Resolution Flow

```mermaid
flowchart TD
    Start["transform(machineId, agentToolId, lastAttempt)"] --> Validate{"Identifier blank?"}
    Validate -->|"Yes"| Invalid["Throw IllegalArgumentException"]
    Validate -->|"No"| Client["Obtain Fleet MDM client"]
    Client --> UuidSearch["Search hosts by reported identifier"]
    UuidSearch --> UuidFilter["Keep exact UUID and valid osquery host"]
    UuidFilter --> UuidMatch{"Valid UUID match?"}
    UuidMatch -->|"Yes"| Process["Process matching host"]
    UuidMatch -->|"No"| DirectLookup["Get host by identifier"]
    DirectLookup --> DirectFound{"Host found?"}
    DirectFound -->|"No"| Unresolved["Throw unresolved-host error"]
    DirectFound -->|"Yes"| OsqueryFilter["Validate osquery_host_id and host state"]
    OsqueryFilter --> OsqueryMatch{"Valid osquery match?"}
    OsqueryMatch -->|"No"| Unresolved
    OsqueryMatch -->|"Yes"| Process
    Process --> Facts["Attempt to write host facts"]
    Facts --> Result["Return positive Fleet host ID as text"]
```

## Public Behavior

### Tool Type

`getToolType()` returns `ToolType.FLEET_MDM`. This allows the registration system to associate the transformer with Fleet MDM agent registrations.

### Transformation Method

The transformation entry point is:

```java
String transform(String machineId, String agentToolId, boolean lastAttempt)
```

The parameters have the following meaning in the implementation:

- `machineId` identifies the OpenFrame machine and is used for diagnostics and host-facts persistence.
- `agentToolId` is the identifier reported by the Fleet agent. It is interpreted first as a UUID and then as an osquery host ID.
- `lastAttempt` is accepted as part of the transformer contract but is not currently consulted by this implementation. Retry and terminal-error behavior remain outside this class.

### Successful Result

A successful call returns `String.valueOf(host.getId())`, where the selected host has a non-null ID greater than zero and a nonblank osquery version. The returned value is therefore the canonical numeric Fleet host ID represented as text.

### Failure Behavior

| Situation | Result |
| --- | --- |
| `agentToolId` is blank | `IllegalArgumentException` with `Fleet agent identifier must not be blank`. |
| Fleet lookup or processing throws an unexpected exception | `IllegalStateException` with `Failed to transform Fleet MDM agent tool ID`, preserving the original cause. |
| Direct lookup reports `FleetMdmNotFoundException` | The exception is converted to an empty result, after which the overall resolution fails if no other match exists. |
| No valid host matches either strategy | `IllegalStateException` with a message beginning `No valid fleetmdm-agent mdm host found for machine`. |
| Host-facts writing fails | A warning is logged; the canonical host ID is still returned. |

The outer `transform` method catches all exceptions raised during client acquisition and host resolution, logs the machine ID and reported identifier, and wraps the failure unless the blank-input check fails before the `try` block.

## UUID Resolution

The UUID path calls `searchHosts(uuid, 0, 2)`. The returned collection is logged, then filtered using all of the following conditions:

- The host UUID exactly equals the reported identifier.
- The host has a positive, non-null numeric ID.
- The host has a nonblank osquery version.

If more than one valid host remains, the host with the greatest nonblank `lastEnrolledAt` value is selected. A blank enrollment timestamp is treated as an empty string for comparison, making timestamp-bearing records preferable to records without one.

The search size is limited to two results. The transformer does not perform pagination or a second search when the returned candidates are not usable.

## Osquery Host-ID Resolution

The fallback path calls `getHostByIdentifier(agentToolId)`. It catches `FleetMdmNotFoundException` and converts that specific not-found response into `Optional.empty()`.

A returned host is accepted only when:

- Its `osqueryHostId` exactly equals the reported identifier.
- Its ID is non-null and greater than zero.
- Its osquery version is nonblank.

The explicit equality check is important because the direct client method is used as a lookup mechanism, while the transformer still verifies that the returned record represents the requested identifier.

## Host Validity Rules

The shared validity predicate is `isResolvedOsqueryHost`. A host is considered resolvable only when both conditions are true:

1. `host.getId()` is non-null and greater than zero.
2. `host.getOsqueryVersion()` is nonblank.

The transformer does not require a nonblank UUID, osquery host ID, or enrollment timestamp in the shared predicate. Each lookup strategy applies the identifier-specific equality check before the shared validity predicate.

## Host-Facts Side Effect

Once a matching host is selected, `processMatchingHost` performs two actions in order:

1. Converts the Fleet numeric host ID to a string.
2. Calls `fillHostFacts(machineId, host)`.

`fillHostFacts` catches any exception from `FleetHostFactsWriter.fill`. This creates an intentional reliability boundary: Fleet identity resolution is required for the registration result, while host-facts persistence is enrichment that must not interrupt the connection.

```mermaid
sequenceDiagram
    participant Registration as Registration Flow
    participant Transformer as Fleet Mdm Transformer
    participant Clients as Fleet MDM Client Provider
    participant Fleet as Fleet MDM API
    participant Writer as Fleet Host Facts Writer

    Registration->>Transformer: transform(machineId, reportedIdentifier, lastAttempt)
    Transformer->>Clients: client()
    Clients-->>Transformer: Fleet MDM client
    Transformer->>Fleet: searchHosts(identifier, 0, 2)
    Fleet-->>Transformer: Candidate hosts
    alt Valid UUID match exists
        Transformer->>Transformer: Select newest enrolled valid host
    else No UUID match
        Transformer->>Fleet: getHostByIdentifier(identifier)
        Fleet-->>Transformer: Host or not found
        Transformer->>Transformer: Validate osquery host ID and host state
    end
    Transformer->>Writer: fill(machineId, host)
    Writer-->>Transformer: Success or exception handled locally
    Transformer-->>Registration: Canonical numeric host ID
```

## Error Handling And Retry Ownership

The transformer intentionally does not use `lastAttempt`. This keeps the component focused on identity translation rather than registration lifecycle policy. A caller that needs retries should invoke the transformer according to the registration process's retry rules. The caller also owns recording a terminal registration error after resolution remains unsuccessful.

There are three distinct error classes:

- **Input error:** a blank reported identifier is rejected immediately.
- **Expected absence:** a direct Fleet lookup can report not found, which is represented internally as an empty optional and ultimately becomes an unresolved-host failure.
- **Operational or programming failure:** other exceptions are logged and wrapped as a transformation failure.

Fact-writing errors are intentionally separate from all three classes because they do not change the identity-resolution result.

## Operational Considerations

### Configuration

The transformer obtains its client through `FleetMdmClients`. The provided implementation does not read URLs, credentials, or other configuration directly. Client configuration therefore belongs to the injected client-provider and surrounding OpenFrame Client configuration.

### Observability

Use the machine ID together with the reported identifier when tracing a failed transformation. The logs distinguish UUID matches, osquery host-ID matches, missing direct lookups, unresolved hosts, and fact-writing failures.

### Identifier Privacy

UUIDs and osquery host IDs appear in informational and error logs. Access to these logs should be limited according to the deployment's device-identity and tenant-isolation requirements.

### Dependency Availability

Successful transformation requires access to the Fleet MDM client and a Fleet host record satisfying the validity rules. A host record that exists but has no positive Fleet ID or no osquery version is treated as unresolved rather than partially accepted.

## Testing Guidance

Tests for this module should cover the externally visible contract and the reliability boundaries:

- Return `ToolType.FLEET_MDM`.
- Reject null, empty, and whitespace-only identifiers.
- Resolve an exact UUID match.
- Select the newest enrolled host when multiple valid UUID candidates are returned.
- Ignore UUID candidates with a mismatched UUID, missing ID, nonpositive ID, or blank osquery version.
- Fall back to `getHostByIdentifier` when UUID search yields no valid match.
- Require exact equality between the requested and returned osquery host IDs.
- Convert `FleetMdmNotFoundException` into an unresolved result.
- Wrap unexpected Fleet-client failures in `IllegalStateException` while preserving the cause.
- Continue successfully when `FleetHostFactsWriter.fill` throws.
- Verify that the returned ID is the selected host's numeric ID represented as a string.
- Verify that `lastAttempt` does not change the current transformation behavior.

## Extension And Maintenance Notes

The source contains TODO notes about introducing a normal Fleet MDM agent SDK that obtains its URL and API key from the machine, and about revisiting the broader architecture. Any such change should preserve the current contract unless the registration flow is changed together:

- Keep the tool type association explicit.
- Preserve the UUID-first and osquery-ID fallback semantics, or update the agent registration contract and its tests at the same time.
- Keep host validity checks aligned with the Fleet API's lifecycle states.
- Preserve the best-effort nature of host-facts persistence unless registration is intentionally made dependent on enrichment.
- Decide explicitly whether `lastAttempt` should become part of resolution policy or remain owned by the caller.

## Related Runtime Context

Fleet Mdm Transformer is one of the tool-specific implementations under OpenFrame Client's agent-registration transformer area. The module tree also identifies a transformer contract and a MeshCentral transformer beside it; those are separate implementations and are not duplicated here. The broader OpenFrame Client service supplies registration orchestration, client configuration, and downstream tool operations.

## Source Reference

- [FleetMdmAgentIdTransformer.java in OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/agentregistration/transformer/FleetMdmAgentIdTransformer.java)
