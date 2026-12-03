# Models Agent Registration

## Overview

The Models Agent Registration module defines the wire model used when an OpenFrame client registers an agent with the platform. It is implemented by the `AgentRegistrationRequest` Rust structure in the OpenFrame OSS Library and consumed at runtime by the client application built in this repository.

The model is intentionally focused on registration identity and machine metadata. It carries the host name, client version, operating-system information, optional tenant or user association, and device tags. Serde serializes the structure using camelCase field names and omits optional or empty values where the protocol permits them.

Source: [agent_registration_request.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/models/agent_registration_request.rs)

## Module Position

Models Agent Registration is one of the data models in the `openframe-client-core` client library. It sits between client-side discovery services and the registration transport. The model itself does not perform network I/O, persist credentials, or decide when registration occurs.

```mermaid
flowchart LR
    Discovery["Device data discovery"] --> Request["AgentRegistrationRequest"]
    Request --> Registration["Registration client"]
    Registration --> Gateway["OpenFrame gateway"]
    Gateway --> RegistrationService["Agent registration service"]
```

The surrounding client tree identifies the following related responsibilities:

- `services-device-data-fetcher` supplies values such as the host name, operating-system type, time zone, and agent version.
- `models-agent` provides the broader agent configuration model.
- `models-device-tag` defines the tag values carried by the request.
- `models-os-version-number` defines the optional structured operating-system version.
- `registration-client` is the client-side transport boundary that registers an agent.
- `services-agent-registration` coordinates registration and persisted registration credentials.
- `services-registration-processor` handles registration processing in the client service layer.

These relationships describe module responsibilities from the supplied module tree. The request model remains a passive serialization type.

## Data Model

`AgentRegistrationRequest` is a public Rust structure with `Debug` and `Serialize` derives. Its serialized representation uses camelCase names through `#[serde(rename_all = "camelCase")]`.

| Field | Rust type | Serialized key | Serialization behavior | Purpose |
| --- | --- | --- | --- | --- |
| `hostname` | `String` | `hostname` | Always serialized | Identifies the machine by host name. |
| `agent_version` | `String` | `agentVersion` | Always serialized | Reports the installed OpenFrame client version. |
| `organization_id` | `String` | `organizationId` | Omitted when empty | Associates the agent with an organization when supplied. |
| `user_id` | `String` | `userId` | Omitted when empty | Associates the agent with a user when supplied. |
| `os_type` | `String` | `osType` | Always serialized | Identifies the operating-system family or type. |
| `os_version` | `Option<OsVersionNumber>` | `osVersion` | Omitted when `None` | Carries structured operating-system version information when available. |
| `os_build` | `String` | `osBuild` | Omitted when empty | Reports the operating-system build identifier when available. |
| `tags` | `Vec<DeviceTag>` | `tags` | Omitted when empty | Carries zero or more device tags. |

The `organization_id`, `user_id`, and `os_build` fields use `String::is_empty` as their omission predicate. The `tags` field uses `Vec::is_empty`, and `os_version` uses the standard `Option` omission rule. The `default` attributes on empty-string and empty-vector fields allow those fields to deserialize from an absent value if deserialization is added around the model in the future, although the current component derives only `Serialize`.

## Serialization Contract

The structure serializes a populated request approximately as follows:

```json
{
  "hostname": "workstation-01",
  "agentVersion": "1.2.3",
  "organizationId": "org-123",
  "userId": "user-456",
  "osType": "windows",
  "osVersion": {
    "major": 11,
    "minor": 0
  },
  "osBuild": "22631",
  "tags": [
    {
      "name": "environment",
      "value": "production"
    }
  ]
}
```

The example illustrates the naming and omission policy. The exact serialized shape of `OsVersionNumber` and `DeviceTag` is defined by their respective model implementations; this module only stores those types and delegates their serialization to Serde.

An instance with no optional association, no build identifier, no structured OS version, and no tags serializes with only the required fields:

```json
{
  "hostname": "workstation-01",
  "agentVersion": "1.2.3",
  "osType": "linux"
}
```

This omission behavior keeps requests compact and distinguishes unavailable metadata from meaningful empty protocol values.

## Construction And Data Flow

`AgentRegistrationRequest` has no constructor or validation method in the supplied implementation. Callers construct it directly using Rust struct syntax, generally after collecting local machine information.

```mermaid
sequenceDiagram
    participant Client as Client startup
    participant Fetcher as Device data fetcher
    participant Model as AgentRegistrationRequest
    participant Transport as Registration client
    participant Platform as OpenFrame platform
    Client->>Fetcher: Collect host and OS metadata
    Fetcher-->>Client: Return discovered values
    Client->>Model: Build registration request
    Model-->>Transport: Serialize as camelCase JSON
    Transport->>Platform: Send registration payload
    Platform-->>Transport: Return registration response
```

The model does not determine whether a value is trustworthy or complete. Discovery, configuration, and registration services are responsible for supplying the values they have available and deciding how to handle failures or retries.

## Field Semantics

### Required Identity Fields

`hostname`, `agent_version`, and `os_type` are non-optional `String` fields and are always emitted by Serde. The type system therefore requires callers to provide values, but it does not enforce non-empty content. Any semantic validation of blank or invalid values must occur before transport or on the receiving service.

### Optional Tenant And User Association

`organization_id` and `user_id` remain plain strings rather than `Option<String>`. Empty strings represent an absent association at serialization time. This design lets callers use ordinary string storage while preserving a compact payload when association data is unavailable.

### Operating-System Version Metadata

`os_version` is an `Option<OsVersionNumber>`. It is absent from the serialized payload when no structured version is available. `os_build` is a separate optional-by-convention string because a build identifier can be available independently of a parsed version.

### Device Tags

`tags` is a vector of `DeviceTag` values. An empty vector is omitted, while a non-empty vector is serialized under the `tags` key. Tag parsing and tag-specific validation belong to the device-tag model and its callers rather than to this request type.

## Integration Boundaries

```mermaid
flowchart TD
    Config["Initial configuration"] --> RegistrationService["Agent registration service"]
    Machine["Machine identity"] --> RegistrationService
    DeviceData["Device data fetcher"] --> RegistrationService
    RegistrationService --> Request["AgentRegistrationRequest"]
    Request --> RegistrationClient["Registration client"]
    RegistrationClient --> Auth["Authentication and token handling"]
    RegistrationClient --> Response["Agent registration response"]
    Response --> Credentials["Persisted registration credentials"]
```

The supplied module tree shows the request model alongside the registration client, agent authentication, configuration, and response models. Together, these components support a lifecycle in which the client gathers identity, submits the request, receives registration data, and persists credentials. The request model is the input-side contract in that lifecycle; it does not contain response tokens or persistence behavior.

## Error And Edge-Case Considerations

Because the model contains no methods beyond derived serialization, callers should account for these cases before creating or sending it:

- A missing or unusable host name cannot be detected by this structure solely because `hostname` is a `String`.
- An empty organization or user identifier is silently omitted from serialized output.
- An unavailable OS version is represented by `None`, not by a fabricated version.
- An empty tag collection is omitted, while supplied tags remain in caller-provided order.
- Serialization can still fail because nested `OsVersionNumber` or `DeviceTag` values must themselves satisfy Serde serialization.
- Network errors, authentication failures, server validation errors, and retry policy belong to the registration client and service layers.

## Maintenance Guidance

When changing this model, preserve compatibility intentionally:

1. Treat serialized field names as protocol keys. Renaming a Rust field changes its JSON key unless an explicit Serde rename is added.
2. Decide whether a new field is required or optional before adding it. Required fields increase the burden on every request builder.
3. Use omission rules consistently for metadata that may be unavailable.
4. Update the receiving registration contract and related response or service code when changing payload semantics.
5. Add serialization-focused tests for new fields, especially for empty values and nested models.
6. Keep authentication tokens and registration responses out of this request model; those concerns belong to the related authentication and response models.

## Summary

Models Agent Registration is a compact, serialization-only contract for submitting OpenFrame client identity and machine metadata. Its camelCase wire format, explicit required fields, and omission of empty optional metadata make it suitable for registration requests across heterogeneous client platforms. Registration orchestration, authentication, persistence, validation, and transport remain outside the model and are provided by neighboring client services.
