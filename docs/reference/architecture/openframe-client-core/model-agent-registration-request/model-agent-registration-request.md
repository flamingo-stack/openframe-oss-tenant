# Model Agent Registration Request

The Model Agent Registration Request module defines the Rust request model used when an OpenFrame client presents an agent for registration. It is a serialization-focused data contract: the `AgentRegistrationRequest` structure collects host, agent, operating-system, organization, user, and device-tag information and converts it into the camelCase wire representation expected by the registration flow.

The implementation belongs to the OpenFrame OSS Library's `openframe_agent_lib` artifact and is consumed at runtime by this repository's OpenFrame client. The source is available in [agent_registration_request.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/models/agent_registration_request.rs).

## Module Scope

The module contains one public type:

- `AgentRegistrationRequest`, a `Debug` and `Serialize` Rust struct.

The module does not implement registration transport, authentication, persistence, retries, or response handling. Those responsibilities remain in the surrounding client and service layers. This module supplies the request payload that those layers can serialize and send.

## Architectural Role

The request model sits between client-side device discovery and the agent registration transport. Device and operating-system information can be collected by client services, assembled into this structure, serialized by Serde, and passed to a registration client.

```mermaid
flowchart LR
    Discovery["Client Device Discovery"] --> Assembly["Request Assembly"]
    Assembly --> Model["AgentRegistrationRequest"]
    Model --> Serialization["Serde Serialization"]
    Serialization --> Transport["Registration Transport"]
    Transport --> Server["Agent Registration Endpoint"]
```

The model is part of the `openframe-client-core` model layer. Its direct data dependencies are the sibling model types `DeviceTag` and `OsVersionNumber`. Its operational collaborators are outside the provided source file, so this document describes the contract boundary rather than assigning endpoint or persistence behavior to the model itself.

## Data Contract

`AgentRegistrationRequest` uses `#[serde(rename_all = "camelCase")]`. Rust field names therefore become camelCase properties in serialized output. Optional values are omitted when they are absent or empty according to the field-specific Serde attributes.

| Rust field | Serialized property | Type | Serialization behavior | Purpose indicated by the field name |
| --- | --- | --- | --- | --- |
| `hostname` | `hostname` | `String` | Always serialized | Identifies the client host name. |
| `agent_version` | `agentVersion` | `String` | Always serialized | Reports the installed agent version. |
| `organization_id` | `organizationId` | `String` | Omitted when empty | Carries an organization identifier when one is available. |
| `user_id` | `userId` | `String` | Omitted when empty | Carries a user identifier when one is available. |
| `os_type` | `osType` | `String` | Always serialized | Identifies the operating-system type. |
| `os_version` | `osVersion` | `Option<OsVersionNumber>` | Omitted when `None` | Carries a structured operating-system version when known. |
| `os_build` | `osBuild` | `String` | Omitted when empty | Carries the operating-system build value when available. |
| `tags` | `tags` | `Vec<DeviceTag>` | Omitted when empty | Carries zero or more device tags. |

The omission rules are significant for compatibility. Required-looking scalar fields such as `hostname`, `agent_version`, and `os_type` remain present even when their strings are empty. In contrast, organization, user, build, and tag data is intentionally omitted when no value is available. `os_version` is omitted when it has no structured version value.

## Serialization Example

The following example illustrates the wire naming and omission behavior. The exact representation of `OsVersionNumber` and `DeviceTag` is defined by their respective model types and is not expanded here.

```json
{
  "hostname": "workstation-01",
  "agentVersion": "1.2.3",
  "organizationId": "org-123",
  "userId": "user-456",
  "osType": "windows",
  "osBuild": "22631",
  "tags": []
}
```

Because `tags` is empty in this example, the `tags` property is omitted by `skip_serializing_if = "Vec::is_empty"`. Likewise, an absent `osVersion` value is omitted, and empty organization, user, and build strings are not emitted.

## Component Structure

The structure has two categories of information:

1. **Required wire fields**: host identity and basic agent and operating-system identity are represented by `hostname`, `agent_version`, and `os_type`.
2. **Conditional enrollment context**: organization, user, build, structured version, and device tags are sent only when their values are available under the configured omission rules.

```mermaid
flowchart TD
    Request["AgentRegistrationRequest"] --> Identity["Host And Agent Identity"]
    Request --> Organization["Organization And User Context"]
    Request --> OperatingSystem["Operating-System Details"]
    Request --> Tags["Device Tags"]
    Identity --> Hostname["hostname"]
    Identity --> AgentVersion["agentVersion"]
    Organization --> OrganizationId["organizationId"]
    Organization --> UserId["userId"]
    OperatingSystem --> OsType["osType"]
    OperatingSystem --> OsVersion["osVersion"]
    OperatingSystem --> OsBuild["osBuild"]
    Tags --> DeviceTag["DeviceTag Values"]
```

## Registration Data Flow

The source file defines no constructor or validation method. Consequently, the surrounding client code is responsible for obtaining values, constructing the public struct, and deciding when registration should occur. Once assembled, the request can pass through Serde serialization to the registration transport.

```mermaid
sequenceDiagram
    participant Collector as Client Data Collector
    participant Builder as Registration Preparation
    participant Request as Request Model
    participant Serializer as Serde Serializer
    participant Transport as Registration Client
    Collector->>Builder: Gather host, version, OS, identity, and tags
    Builder->>Request: Construct AgentRegistrationRequest
    Request->>Serializer: Serialize request fields
    Serializer->>Transport: Provide camelCase payload
    Transport->>Transport: Send registration request
```

The model itself does not perform network I/O. It also does not decide whether a registration is initial, repeated, authenticated, or being retried. Those lifecycle decisions belong to the registration and authentication services that use the model.

## Field Population Guidance

### Host And Agent Identity

`hostname` and `agent_version` are always part of the serialized contract. Callers should populate them from the client machine and the running agent rather than deriving them from organization or user data.

### Organization And User Context

`organization_id` and `user_id` are optional in practice. Empty values are omitted instead of serialized as empty strings. This allows callers to represent a registration attempt where that context has not yet been assigned or is not available.

### Operating-System Information

`os_type` is always serialized. `os_version` supports a structured version through `OsVersionNumber`, while `os_build` carries a separate build string. The two fields are independent: a caller may have a build value without a structured version, or a structured version without a build value.

### Device Tags

`tags` is a collection of `DeviceTag` values. An empty collection is omitted, which keeps a request without tags distinct from a request that explicitly contains one or more tag values. Tag parsing and tag semantics are owned by the `DeviceTag` model and its callers.

## Lifecycle And Integration Boundaries

The module participates in the broader client lifecycle as a passive model:

```mermaid
flowchart TD
    Start["Registration Trigger"] --> Gather["Gather Client Facts"]
    Gather --> Build["Build Request Model"]
    Build --> Encode["Encode As camelCase"]
    Encode --> Submit["Submit Through Registration Client"]
    Submit --> Result["Process Registration Result"]
    Result --> Persist["Persist Credentials Or State"]
```

The following boundaries should be preserved:

- **Collection boundary**: device-information services supply facts; the request model stores them.
- **Serialization boundary**: Serde applies the camelCase naming and omission attributes; callers should not manually rename properties.
- **Transport boundary**: a registration client sends the serialized payload; the request model does not own HTTP or authentication behavior.
- **Response boundary**: registration response and token models handle server results; this request type should not be extended to represent response state.
- **Persistence boundary**: configuration services store credentials or registration state; this request type contains no storage hooks.

## Failure And Edge-Case Considerations

The type derives `Serialize`, but it does not derive or implement validation. The following cases therefore require attention from callers or server-side validation:

- An empty `hostname`, `agent_version`, or `os_type` still serializes because those fields have no skip rule.
- Empty `organization_id`, `user_id`, and `os_build` values disappear from the payload rather than appearing as empty strings.
- `None` for `os_version` disappears from the payload.
- An empty `tags` vector disappears from the payload.
- The request can contain a structured operating-system version and no build, or a build and no structured version.

These behaviors are serialization outcomes, not validation guarantees. Consumers should verify required values before constructing or submitting the request when the registration protocol requires them.

## Testing Considerations

The source file includes a test module through `agent_registration_request_tests.rs`, but the test implementation is not included in the provided component code. Based on the type definition, focused tests should cover:

- camelCase conversion for `agent_version`, `organization_id`, `user_id`, `os_type`, `os_version`, and `os_build`;
- retention of `hostname`, `agentVersion`, and `osType` in serialized output;
- omission of empty organization, user, and build strings;
- omission of `None` for `osVersion`;
- omission of an empty `tags` collection;
- serialization of populated `DeviceTag` and `OsVersionNumber` values through their public contracts.

These tests should assert the serialized contract rather than internal Rust field names alone, because the primary behavior of this module is the wire representation.

## Extension Guidelines

When extending `AgentRegistrationRequest`, maintain the following compatibility rules:

1. Use the Rust naming convention and let `rename_all = "camelCase"` define the wire property name.
2. Add an explicit omission rule when a new field is optional and should not be sent when empty or absent.
3. Prefer an existing model type for structured values instead of embedding transport-specific JSON logic in this module.
4. Keep network calls, authentication, persistence, and retry policy outside the request model.
5. Update serialization tests whenever a field or Serde attribute changes.
6. Treat changes to required versus omitted fields as protocol changes and review the registration server contract before merging.

## Source And Ownership

- **Artifact**: `openframe_agent_lib` from the OpenFrame OSS Library.
- **Source file**: `clients/openframe-client/src/models/agent_registration_request.rs`.
- **Primary type**: `AgentRegistrationRequest`.
- **Local role**: request payload model used by the OpenFrame client registration flow.
- **Source revision documented here**: `7a569d782b661df3a80986fb78063b66ec1c244b`.
