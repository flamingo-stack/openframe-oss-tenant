# Machine Service

The Machine Service module is the machine-version utility boundary supplied by the OpenFrame OSS Library's `openframe-data-mongo-sync` artifact. Its currently indexed implementation is the `AgentVersion` utility, which compares the version reported by an OpenFrame client with a minimum supported version.

The module is small but operationally important: version-floor decisions can determine whether a client is eligible for a newer delivery path or remains on a legacy path. The implementation is dependency-light, deterministic, and independent of persistence despite being packaged with the MongoDB synchronization artifact.

## Module Scope

The Machine Service module currently contains one indexed component:

| Component | Responsibility | Visibility |
| --- | --- | --- |
| `AgentVersion` | Compare dotted client-agent versions against a minimum version | Public final utility class |

The implementation is maintained in the OpenFrame OSS Library at [`AgentVersion.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/service/machine/AgentVersion.java). This tenant repository consumes the containing library artifact at version `7.0.11`.

## Architectural Position

Machine Service sits at the boundary between client-reported metadata and server-side compatibility policy. A caller supplies an actual client version and an optional minimum version. The utility returns a boolean admission result without accessing a database, network service, configuration store, or clock.

```mermaid
flowchart LR
    ClientReport["Client-reported version"] --> VersionUtility["Machine Service: AgentVersion"]
    CompatibilityPolicy["Minimum-version policy"] --> VersionUtility
    VersionUtility --> AdmissionResult["Compatibility decision"]
    VersionUtility -.-> DeliveryDecision["Delivery or routing policy"]
```

The dashed relationship represents a policy-level use rather than a direct dependency visible in the indexed component. The code graph identifies `AgentVersionFloor.admits` in the OpenFrame OSS Library as a caller of `AgentVersion.isAtLeast`, where the result participates in delivery-path selection.

## Dependency And Packaging Context

Machine Service is packaged inside `com.openframe.oss:openframe-data-mongo-sync`, which the tenant consumes from the OpenFrame OSS Library. The package location should not be interpreted as a requirement for MongoDB access: `AgentVersion` uses only string handling and Spring's `StringUtils.hasText`.

```mermaid
flowchart TD
    Tenant["OpenFrame OSS Tenant"] --> LibraryArtifact["openframe-data-mongo-sync 7.0.11"]
    LibraryArtifact --> MachineService["Machine Service"]
    MachineService --> SpringUtility["Spring StringUtils.hasText"]
    MachineService --> DeliveryPolicy["Agent-version floor policy"]
```

No local service, repository, controller, or persistence component is included in the indexed Machine Service scope. The broader tenant contains client, API, delivery, and management modules, but this utility only supplies the version comparison primitive used by compatible library code.

## `AgentVersion` API

### `isAtLeast`

`AgentVersion.isAtLeast(String actual, String min)` returns whether `actual` is greater than or equal to `min` under the module's numeric dotted-version comparison rules.

| Input condition | Result |
| --- | --- |
| `actual` is null, empty, or whitespace-only | `false` |
| `actual` has text and `min` is null, empty, or whitespace-only | `true` |
| Both values have text | Numeric comparison of dotted components |

The method is static, and the class has a private constructor. It is intended to be used as a stateless utility rather than instantiated or managed as a service object.

## Version Comparison Semantics

The comparison algorithm treats each version as a sequence of dot-separated components:

1. Split both strings on `.`.
2. Compare through the length of the longer sequence.
3. Parse the numeric prefix of each component.
4. Treat a missing component as zero.
5. Return the first non-equal numeric comparison.
6. Treat versions as equal when all compared numeric components are equal.

A suffix beginning with a non-digit is ignored for an individual component. For example, a component such as `12-rc1` contributes `12`. If a component has no parseable numeric prefix, it contributes zero.

```mermaid
flowchart TD
    Start["Receive actual and minimum versions"] --> ActualCheck{{"Actual version has text?"}}
    ActualCheck -->|"No"| Reject["Return false"]
    ActualCheck -->|"Yes"| MinimumCheck{{"Minimum version has text?"}}
    MinimumCheck -->|"No"| Accept["Return true"]
    MinimumCheck -->|"Yes"| Split["Split both versions on dots"]
    Split --> Parts["Parse numeric prefix of each component"]
    Parts --> Compare["Compare components, padding missing parts with zero"]
    Compare --> Difference{{"A component differs?"}}
    Difference -->|"Yes"| Ordered["Return numeric ordering"]
    Difference -->|"No"| Equal["Return true for equal versions"]
```

### Examples

| Actual | Minimum | Result | Reason |
| --- | --- | --- | --- |
| `2.4.1` | `2.4.0` | `true` | The third numeric component is greater. |
| `2.4` | `2.4.0` | `true` | The missing component is treated as zero. |
| `2.4.0` | `2.4` | `true` | The compared components are equal. |
| `2.3.9` | `2.4` | `false` | The second component is lower. |
| `2.4-rc1` | `2.4` | `true` | The suffix is ignored and the values compare equally. |
| ` ` | `1.0` | `false` | The actual version has no text. |
| `2.0` | ` ` | `true` | An absent minimum imposes no floor. |
| `2.x` | `2.1` | `false` | The second component contributes zero. |

These examples describe the implementation's behavior, not a general semantic-versioning specification. In particular, the utility does not implement prerelease precedence, build metadata, range expressions, or strict version validation.

## Component Interaction

The direct interaction path is intentionally narrow. `isAtLeast` validates the two inputs, delegates the textual comparison to private helper methods, and returns the resulting ordering. The helper methods are not public API.

```mermaid
sequenceDiagram
    participant Policy as Version-floor policy
    participant Agent as AgentVersion
    participant Text as StringUtils
    Policy->>Agent: isAtLeast(actual, min)
    Agent->>Text: hasText(actual)
    Text-->>Agent: true or false
    alt actual has no text
        Agent-->>Policy: false
    else actual has text
        Agent->>Text: hasText(min)
        Text-->>Agent: true or false
        alt minimum has no text
            Agent-->>Policy: true
        else both values have text
            Agent->>Agent: compare dotted components
            Agent-->>Policy: true or false
        end
    end
```

## Delivery-Path Use

The indexed code graph shows `AgentVersionFloor.admits` calling `AgentVersion.isAtLeast`. This makes Machine Service a compatibility gate for delivery logic: a reported client version can be checked against a configured or computed floor before selecting a delivery strategy.

```mermaid
flowchart LR
    Report["Reported client version"] --> Floor["AgentVersionFloor"]
    Floor --> Compare["AgentVersion.isAtLeast"]
    Minimum["Required client version"] --> Compare
    Compare -->|"Eligible"| CurrentPath["Current delivery path"]
    Compare -->|"Not eligible"| LegacyPath["Legacy or alternate path"]
```

The utility itself does not select a path, publish a message, update a machine record, or perform delivery. Those responsibilities belong to the caller and surrounding delivery components.

## Error And Edge-Case Behavior

`AgentVersion` is deliberately permissive:

- Missing actual versions fail closed by returning `false`.
- Missing minimum versions fail open by returning `true`.
- Missing trailing components are zero-filled.
- Non-numeric suffixes after a numeric prefix are ignored.
- Components without a numeric prefix contribute zero.
- A malformed component does not throw from the comparison helper; it falls back to zero after `NumberFormatException`.
- Whitespace-only values are treated as missing through `StringUtils.hasText`.

This behavior supports compatibility checks where the actual version must be known, while an unset policy floor means that no minimum restriction is configured. Callers that require strict semantic-version validation must validate inputs before invoking this utility.

## Operational Characteristics

| Characteristic | Behavior |
| --- | --- |
| State | Stateless; no mutable fields or shared cache |
| I/O | None |
| Persistence | None |
| Network access | None |
| Thread safety | Safe to call concurrently because the utility has no mutable state |
| Time complexity | Linear in the number of dotted components |
| Space complexity | Linear in the number of dotted components because both strings are split |
| Failure model | Invalid individual components fall back to zero; missing top-level inputs return a boolean result |

## Maintenance Guidance

When changing Machine Service, preserve the distinction between policy absence and invalid client identity:

- Keep an absent actual version from being accepted accidentally.
- Treat an absent minimum as an explicit absence of a floor, unless the surrounding policy contract changes.
- Document any change to suffix handling because callers may provide client versions with release labels.
- Add focused tests for missing values, unequal component lengths, numeric-prefix suffixes, malformed components, and large numeric components.
- Avoid introducing persistence or network concerns into this utility; those concerns belong to the services that consume the compatibility result.

## Summary

Machine Service provides one focused capability: comparing an OpenFrame client's reported dotted version with a minimum supported version. `AgentVersion` normalizes missing components, ignores non-numeric suffixes after numeric prefixes, and exposes a boolean compatibility result. The OpenFrame OSS Tenant receives this behavior through the OpenFrame OSS Library's `openframe-data-mongo-sync` artifact, where the result can be used by delivery-version policy without coupling the comparison itself to storage or transport.
