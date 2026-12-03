# Models Agent Registration

The Models Agent Registration module defines the serialized request exchanged when an OpenFrame client registers an agent with the platform. It is a Rust data model in the `openframe_agent_lib` client library, consumed at runtime by this repository's OpenFrame client.

The module has one core component, `AgentRegistrationRequest`. Its responsibility is deliberately narrow: collect client identity, operating-system metadata, organization context, and device tags in a structure that can be serialized using the API's camel-case field naming convention.

## Module Location and Ownership

The implementation is provided by the OpenFrame OSS Library and assembled into the OpenFrame client used by OpenFrame OSS Tenant:

- **Artifact:** `openframe_agent_lib`
- **Upstream version:** `v0.0.5`, as recorded for this repository's Cargo dependency
- **Source file:** [`agent_registration_request.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/models/agent_registration_request.rs)
- **Module path:** `openframe-oss-lib.clients.openframe-client.src.models.agent_registration_request`
- **Parent area:** OpenFrame Client Core

The Models Agent Registration module is a contract model rather than a service. It does not open connections, authenticate requests, persist data, or perform registration by itself. Those responsibilities belong to the surrounding client services, while this module supplies the request value passed into that workflow.

## Role in the OpenFrame Client

Registration requires a stable description of the machine and the client agent. `AgentRegistrationRequest` provides that description in a form suitable for JSON serialization. The model can carry:

- Host identity through `hostname`.
- Client identity through `agent_version`.
- Optional tenant or user context through `organization_id` and `user_id`.
- Platform identity through `os_type`, `os_version`, and `os_build`.
- Device classification through zero or more `tags`.

The model depends on two neighboring client model types:

- `OsVersionNumber` represents the optional operating-system version.
- `DeviceTag` represents each optional device tag.

The registration service and registration client use the model as part of the broader registration workflow. Those components are outside this module's implementation, so this document describes their relationship at the contract boundary rather than attributing their behavior to `AgentRegistrationRequest`.

## Architecture Overview

```mermaid
flowchart LR
    ClientBootstrap["OpenFrame Client Bootstrap"] --> RegistrationService["Agent Registration Service"]
    RegistrationService --> RegistrationRequest["Agent Registration Request"]
    RegistrationRequest --> JsonSerializer["Serde JSON Serialization"]
    JsonSerializer --> RegistrationEndpoint["Registration Endpoint"]
    RegistrationRequest -.-> OsVersion["Os Version Number"]
    RegistrationRequest -.-> DeviceTags["Device Tags"]
```

The model is the boundary between client-side registration data collection and wire serialization. It references the operating-system version and tag models, but it does not own their implementation.

## Core Component

### AgentRegistrationRequest

`AgentRegistrationRequest` is a public Rust struct derived with `Debug` and `Serialize`:

```rust
#[derive(Debug, Serialize)]
#[serde(rename_all = "camelCase")]
pub struct AgentRegistrationRequest {
    pub hostname: String,
    pub agent_version: String,
    #[serde(skip_serializing_if = "String::is_empty", default)]
    pub organization_id: String,
    #[serde(skip_serializing_if = "String::is_empty", default)]
    pub user_id: String,
    pub os_type: String,
    #[serde(skip_serializing_if = "Option::is_none")]
    pub os_version: Option<OsVersionNumber>,
    #[serde(skip_serializing_if = "String::is_empty", default)]
    pub os_build: String,
    #[serde(skip_serializing_if = "Vec::is_empty", default)]
    pub tags: Vec<DeviceTag>,
}
```

The struct has no constructor or validation method in the supplied implementation. Callers populate its public fields and pass it to a serialization or registration layer.

## Field Contract

| Rust field | Serialized name | Type | Presence behavior | Meaning |
| --- | --- | --- | --- | --- |
| `hostname` | `hostname` | `String` | Always serialized | Hostname reported for the registering machine |
| `agent_version` | `agentVersion` | `String` | Always serialized | Version of the OpenFrame client agent |
| `organization_id` | `organizationId` | `String` | Omitted when empty | Organization context associated with registration |
| `user_id` | `userId` | `String` | Omitted when empty | User context associated with registration |
| `os_type` | `osType` | `String` | Always serialized | Operating-system family or type |
| `os_version` | `osVersion` | `Option<OsVersionNumber>` | Omitted when absent | Structured operating-system version |
| `os_build` | `osBuild` | `String` | Omitted when empty | Operating-system build identifier |
| `tags` | `tags` | `Vec<DeviceTag>` | Omitted when empty | Device classification or enrollment tags |

The `rename_all = "camelCase"` container attribute converts Rust snake-case field names to camel-case wire names. The explicit `skip_serializing_if` attributes make optional context, build information, version information, and tags compact on the wire when they are not available.

## Serialization Semantics

The serialization behavior is the most important implementation detail in this module:

1. Required string fields, `hostname`, `agent_version`, and `os_type`, remain present even when their values are empty because the struct does not mark them for omission.
2. Empty `organization_id`, `user_id`, and `os_build` values are omitted.
3. An absent `os_version` is omitted; a present value is serialized under `osVersion` using the `OsVersionNumber` representation.
4. An empty `tags` vector is omitted; a non-empty vector is serialized under `tags`.
5. All emitted property names use camel case.

```mermaid
flowchart TD
    Build["Build Agent Registration Request"] --> Required["Collect Required Identity Fields"]
    Required --> Optional["Add Optional Context and Platform Fields"]
    Optional --> Tags["Add Device Tags When Available"]
    Tags --> Serialize["Serialize with Serde"]
    Serialize --> Names["Apply camelCase Property Names"]
    Names --> Omit["Omit Empty Optional Values"]
    Omit --> Payload["Registration JSON Payload"]
```

## Data Flow

```mermaid
sequenceDiagram
    participant Client as OpenFrame Client
    participant Service as Registration Service
    participant Model as Agent Registration Request
    participant Serde as Serde Serializer
    participant Server as Registration Endpoint
    Client->>Service: Gather hostname and agent metadata
    Service->>Model: Populate registration fields
    Model->>Serde: Serialize request model
    Serde->>Serde: Rename fields to camelCase
    Serde->>Serde: Omit empty optional values
    Serde->>Server: Send registration payload
    Server-->>Service: Return registration response
    Service-->>Client: Continue registration workflow
```

The final response is not represented by this module. The response contract belongs to the sibling registration-response model, while this module ends at the serialized request boundary.

## Component Relationships

```mermaid
flowchart TD
    Request["Agent Registration Request"] --> Hostname["Hostname"]
    Request --> AgentVersion["Agent Version"]
    Request --> Organization["Organization Context"]
    Request --> User["User Context"]
    Request --> OperatingSystem["Operating System Metadata"]
    Request --> Tags["Device Tags"]
    OperatingSystem --> Type["Os Type"]
    OperatingSystem --> Version["Optional Os Version Number"]
    OperatingSystem --> Build["Optional Os Build"]
```

The relationships are structural rather than behavioral. `AgentRegistrationRequest` owns the request shape and embeds `OsVersionNumber` and `DeviceTag` values. It does not calculate hostname, determine the operating-system version, or derive tags.

## Registration Process Boundary

```mermaid
stateDiagram-v2
    [*] --> MetadataAvailable
    MetadataAvailable --> RequestConstructed: Populate request fields
    RequestConstructed --> Serialized: Serialize request
    Serialized --> Submitted: Registration layer sends payload
    Submitted --> [*]: Registration workflow handles response
```

The model's direct lifecycle consists of construction and serialization. Network submission, authentication, retries, persistence, and response handling are performed by surrounding client components.

## Usage Guidance

When constructing an `AgentRegistrationRequest`:

- Populate `hostname`, `agent_version`, and `os_type` from the client and machine information available to the registration workflow.
- Set `organization_id` and `user_id` only when the registration context provides them. Leaving them as empty strings intentionally omits them from serialized output.
- Use `Some(OsVersionNumber)` only when a structured operating-system version is known.
- Preserve `os_build` when the platform exposes a build identifier; otherwise leave it empty so it is omitted.
- Add `DeviceTag` values when device classification is available. An empty vector is omitted automatically.
- Do not depend on Rust field names at the wire boundary. Consumers receive camel-case names such as `agentVersion`, `organizationId`, and `osVersion`.

## Error and Validation Considerations

The supplied implementation contains no custom validation, error type, constructor, or serialization implementation beyond Serde's derived `Serialize`. Consequently:

- Field completeness is the responsibility of the caller and the receiving registration contract.
- Invalid or semantically incomplete string values are not rejected by this model itself.
- Optional values are distinguished by omission rules rather than by a validation result.
- Serialization failures, if any arise from nested values or the selected serializer, are handled by the caller.

## Testing Scope

The source file declares a test module at `agent_registration_request_tests.rs`, but the test implementation was not included in the supplied component code. Tests for this module should verify the observable contract rather than internal behavior:

- camel-case field names are emitted;
- empty optional strings are omitted;
- absent `os_version` is omitted;
- empty `tags` are omitted;
- populated optional values are retained; and
- required fields remain part of the serialized shape.

## Summary

Models Agent Registration is the wire-contract model for client agent registration. Its single public struct, `AgentRegistrationRequest`, combines machine identity, client version, optional tenant context, operating-system metadata, and device tags. Serde attributes define the external contract: camel-case property names and omission of empty optional values. The surrounding registration services remain responsible for collecting data, sending the serialized request, and handling the server response.
