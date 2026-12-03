# Machine Service

## Overview

The Machine Service module is a small, shared utility area in the OpenFrame data layer. Its supplied implementation, `AgentVersion`, compares the version reported by an OpenFrame client with a minimum required version.

The module does not perform device persistence, network communication, scheduling, or agent lifecycle changes itself. Instead, it provides a deterministic version-gating operation that other machine-oriented services can use when behavior depends on the client version.

The implementation belongs to the `openframe-data-mongo-sync` artifact in OpenFrame OSS Library version `7.0.11`. Its source is maintained in the upstream library repository: [AgentVersion.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/service/machine/AgentVersion.java).

## Module Scope

The module currently contains one supplied core component:

| Component | Package | Responsibility |
| --- | --- | --- |
| `AgentVersion` | `com.openframe.data.service.machine` | Compares dotted client-agent versions and determines whether an actual version meets a minimum version. |

`AgentVersion` is a final, non-instantiable utility class. Its public operation is static, so callers do not need to create or manage a service instance.

## Architecture Overview

Machine Service sits at the boundary between machine-domain behavior and reusable version policy. It receives version strings from a caller and returns a boolean decision. It has no persistence or infrastructure dependency beyond Spring's `StringUtils.hasText` helper used to classify blank input.

```mermaid
flowchart LR
    Caller["Machine-domain caller"] --> VersionGate["AgentVersion.isAtLeast()"]
    VersionGate --> InputRules["Blank-input rules"]
    VersionGate --> Comparator["Dotted-part comparator"]
    Comparator --> Decision["Boolean version decision"]
```

### Dependency Position

The repository consumes `openframe-data-mongo-sync` from OpenFrame OSS Library at version `7.0.11`. The Machine Service implementation is therefore assembled into this repository through the upstream data artifact rather than defined locally in the tenant repository.

```mermaid
flowchart TD
    Tenant["OpenFrame OSS Tenant"] --> DataArtifact["openframe-data-mongo-sync 7.0.11"]
    DataArtifact --> MachinePackage["com.openframe.data.service.machine"]
    MachinePackage --> AgentVersion["AgentVersion"]
    AgentVersion --> SpringUtility["Spring StringUtils.hasText"]
```

## Public Contract

### `isAtLeast`

```text
isAtLeast(actual, min) -> boolean
```

The method applies these rules in order:

1. If `actual` has no text, return `false`.
2. If `min` has no text, return `true` after the actual value has passed validation.
3. Otherwise, compare the numeric components of both dotted version strings.
4. Return `true` when the actual version is equal to or greater than the minimum version.
5. Return `false` when the actual version is lower than the minimum version.

The method treats a version suffix that starts with a non-digit as metadata outside the numeric comparison. For example, the numeric portion of `7.2.1-beta` is interpreted as `7.2.1`.

## Version Comparison Algorithm

The comparison is component-based rather than lexical. Each input is split on a period, and corresponding components are compared from left to right.

```mermaid
flowchart TD
    Start["Receive actual and minimum versions"] --> ActualCheck{"Actual has text?"}
    ActualCheck -->|"No"| Reject["Return false"]
    ActualCheck -->|"Yes"| MinimumCheck{"Minimum has text?"}
    MinimumCheck -->|"No"| Accept["Return true"]
    MinimumCheck -->|"Yes"| Split["Split both versions on periods"]
    Split --> Parts["Parse numeric prefix of each component"]
    Parts --> Compare["Compare components left to right"]
    Compare --> Difference{"Components differ?"}
    Difference -->|"Yes"| Result["Return comparison result"]
    Difference -->|"No"| MoreParts{"More components remain?"}
    MoreParts -->|"Yes"| Compare
    MoreParts -->|"No"| Equal["Return true"]
```

### Component Parsing

For each component, `AgentVersion`:

- Uses the numeric prefix before the first non-digit character.
- Treats a missing component as `0` when one version has fewer dotted components.
- Treats a component that cannot produce a valid integer as `0`.
- Compares parsed values as integers, avoiding lexical ordering problems such as `10` being considered lower than `2`.

The comparison stops at the first unequal component. If all aligned components are equal, the versions are considered equal after missing trailing components are treated as zero.

## Behavioral Examples

The following examples describe the implementation's observable behavior:

| Actual | Minimum | Result | Reason |
| --- | --- | --- | --- |
| `2.4.0` | `2.3.9` | `true` | The second component is greater. |
| `2.4.0` | `2.4.0` | `true` | Equal versions satisfy the minimum. |
| `2.4` | `2.4.0` | `true` | The missing actual component is treated as zero. |
| `2.4.1` | `2.5` | `false` | The second component is lower. |
| `10.0` | `2.9` | `true` | Components are compared numerically. |
| `2.4.1-beta` | `2.4.1` | `true` | The suffix after the numeric component is ignored. |
| blank | `1.0` | `false` | An actual version is required. |
| `1.0` | blank | `true` | A blank minimum imposes no lower bound. |

These examples assume “blank” means a value for which Spring's `hasText` returns `false`, including an empty or whitespace-only string.

## Internal Components

### `AgentVersion`

`AgentVersion` is declared `final` and has a private constructor. This prevents subclassing and instantiation, making its intended use explicit: callers invoke its static comparison method.

Its internal operations are separated into three responsibilities:

- `isAtLeast` validates the two inputs and converts the comparison into a threshold decision.
- `compare` splits both versions, aligns their component positions, and returns an ordering result.
- `part` converts one component to an integer, applies suffix handling, and supplies zero for missing or malformed values.

This separation keeps input policy distinct from numeric comparison mechanics while retaining a small implementation surface.

## Data Flow

Machine-related code supplies two strings. No object mutation or external state is required, so the same inputs always produce the same result.

```mermaid
sequenceDiagram
    participant Caller as Machine Caller
    participant Gate as AgentVersion
    participant Parser as Numeric Part Parser
    Caller->>Gate: isAtLeast(actual, minimum)
    Gate->>Gate: Validate actual text
    Gate->>Gate: Validate minimum text
    Gate->>Parser: Parse dotted components
    Parser-->>Gate: Numeric component values
    Gate->>Gate: Compare aligned components
    Gate-->>Caller: Boolean decision
```

## Integration Guidance

Use Machine Service when a caller needs a version threshold decision, such as selecting a compatibility path or determining whether a client supports a required capability. Callers should pass the version exactly as reported by the OpenFrame client and provide the required version as the minimum threshold.

Callers should not rely on this utility for:

- Full semantic-version validation.
- Pre-release precedence rules.
- Build metadata comparison.
- Range expressions such as `>=2.0 <3.0`.
- Normalization of arbitrary version formats.

The implementation intentionally performs a lightweight dotted-number comparison. If a caller requires richer semantic-version semantics, that policy belongs in a separate, explicitly designed component.

## Edge Cases And Limitations

### Blank Actual Version

A blank actual version always fails. This prevents an unknown client version from being treated as compatible.

### Blank Minimum Version

A blank minimum version is treated as no minimum. A non-blank actual version therefore passes.

### Different Component Counts

The comparator pads the shorter version with zero-valued components. Consequently, `3`, `3.0`, and `3.0.0` compare as equal.

### Suffixes And Malformed Components

A suffix beginning with a non-digit is ignored after the numeric prefix. A component with no usable numeric prefix contributes zero. This behavior is permissive and should be considered when accepting externally supplied version strings.

### Large Numeric Components

Components are parsed as Java integers. Extremely large numeric components can fail integer parsing and therefore contribute zero rather than representing their full magnitude.

## Operational Characteristics

- **State:** Stateless.
- **Thread safety:** Safe for concurrent use because the class keeps no mutable state.
- **I/O:** None.
- **Persistence:** None.
- **Network access:** None.
- **Scheduling:** None.
- **Return type:** Boolean compatibility decision.
- **Primary failure behavior:** Missing actual versions fail closed; malformed numeric components degrade to zero.

## Testing Considerations

Tests for Machine Service should cover the policy boundary and the component parser independently through the public method. At minimum, verify:

- Blank and whitespace-only actual values.
- Blank and whitespace-only minimum values.
- Equal versions.
- Lower and higher major, minor, and patch components.
- Versions with different numbers of components.
- Numeric ordering with one- and two-digit values.
- Suffixes such as `-beta` or other non-digit endings.
- Malformed components and their zero-value behavior.
- Very large components and integer parsing behavior.

Because the method is deterministic and has no external dependencies other than text classification, tests can remain small, fast, and isolated.

## Summary

Machine Service provides the OpenFrame client version gate used by machine-oriented data services. Its single supplied component, `AgentVersion`, implements a predictable dotted-integer comparison with explicit blank-input rules, suffix tolerance, zero padding for missing components, and fail-closed handling for missing actual versions. The module is intentionally narrow: it supplies comparison policy, while callers remain responsible for deciding what operational behavior follows from the returned boolean.
