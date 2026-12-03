# Machine Service

The Machine Service module is the machine-related portion of `openframe-data-mongo-sync` used by OpenFrame OSS Tenant. In the supplied source snapshot, it contains one public utility: `AgentVersion`. The utility evaluates whether an OpenFrame client agent version meets a configured minimum version.

The module is intentionally small and has no controller, persistence, network, or scheduling code in the supplied component. Its responsibility is deterministic version-gating logic that can be reused by higher-level machine and agent services.

## Scope And Ownership

| Item | Value |
| --- | --- |
| Module | Machine Service |
| Source artifact | `com.openframe.oss:openframe-data-mongo-sync` |
| Pinned upstream version | `7.0.11` |
| Package | `com.openframe.data.service.machine` |
| Supplied public component | `AgentVersion` |
| Component kind | Final, non-instantiable utility class |
| External dependency | Spring `StringUtils.hasText` |

The implementation comes from the OpenFrame OSS Library rather than from this repository's local source tree. The verified source is [`AgentVersion.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/service/machine/AgentVersion.java).

## Architectural Role

Machine Service sits below application-level machine and agent workflows. A caller supplies an agent's reported version and an optional minimum version. `AgentVersion` returns a boolean that a caller can use to allow, reject, or branch a workflow. The module does not decide what action follows a failed comparison.

```mermaid
flowchart LR
    Caller["Machine or agent workflow"] --> Gate["AgentVersion.isAtLeast()"]
    Gate --> Result["Version gate result"]
    Result --> Allowed["Continue when compatible"]
    Result --> Blocked["Handle unsupported or missing version"]
    Gate -.-> Dependency["Spring StringUtils.hasText"]
```

### Dependency Boundary

The module has a narrow dependency boundary:

- **Input:** two strings, `actual` and `min`.
- **Validation:** Spring's `hasText` determines whether either value contains non-whitespace text.
- **Comparison:** private numeric comparison logic inside `AgentVersion`.
- **Output:** a boolean result.
- **Side effects:** none. The method does not access MongoDB, publish messages, write files, or mutate shared state.

```mermaid
flowchart TD
    Input["actual and min version strings"] --> TextCheck["Check text presence"]
    TextCheck -->|"actual is blank"| False["Return false"]
    TextCheck -->|"min is blank"| True["Return true"]
    TextCheck -->|"both contain text"| Compare["Compare numeric components"]
    Compare --> Decision{"actual meets min?"}
    Decision -->|"yes"| True
    Decision -->|"no"| False
```

## Public API

### `AgentVersion.isAtLeast`

```java
public static boolean isAtLeast(String actual, String min)
```

The method evaluates an actual client version against a minimum version.

| Condition | Result |
| --- | --- |
| `actual` is `null`, empty, or whitespace-only | `false` |
| `actual` contains text and `min` is `null`, empty, or whitespace-only | `true` |
| Both values contain text and `actual` is numerically greater than `min` | `true` |
| Both values contain text and `actual` equals `min` numerically | `true` |
| Both values contain text and `actual` is numerically less than `min` | `false` |

The method treats a blank minimum as no minimum requirement. This is different from a blank actual version, which is always rejected because the client has not supplied a usable version.

## Comparison Algorithm

`AgentVersion` compares dotted version strings from left to right.

1. Split each version on `.`.
2. Iterate through the maximum number of components in either version.
3. Parse the leading digits of each component.
4. Treat a missing component as zero.
5. Return the first non-equal numeric comparison.
6. Return equality when all normalized components match.

A suffix after a numeric component is ignored. For example, a component such as `11-beta` contributes `11`. If a component has no leading numeric portion, it contributes zero because parsing fails.

```mermaid
sequenceDiagram
    participant Caller as Caller
    participant Gate as AgentVersion
    participant Parser as Component parser
    Caller->>Gate: isAtLeast(actual, min)
    Gate->>Gate: Check actual and min text
    Gate->>Parser: Split dotted components
    Parser-->>Gate: Numeric component values
    Gate->>Gate: Compare left to right
    Gate-->>Caller: true or false
```

### Normalization Examples

| Actual | Minimum | Result | Reason |
| --- | --- | --- | --- |
| `2.4.1` | `2.4.0` | `true` | Patch component is greater |
| `2.4` | `2.4.0` | `true` | Missing actual component is zero |
| `2.4.0` | `2.4` | `true` | Missing minimum component is zero |
| `2.4.0-beta` | `2.4.0` | `true` | Suffix after the numeric component is ignored |
| `2.3.9` | `2.4.0` | `false` | Minor component is lower |
| ` ` | `1.0.0` | `false` | Actual version has no text |
| `2.4.0` | ` ` | `true` | No minimum is configured |
| `2.x` | `2.0` | `true` | `x` contributes zero, so both normalize to `2.0` |

The final example illustrates an implementation detail rather than a recommendation for version format: non-numeric components are converted to zero when no leading digits can be parsed.

## Processing Flow

```mermaid
flowchart TD
    Start["Receive actual and min"] --> ActualCheck{"Actual has text?"}
    ActualCheck -->|"no"| Reject["Return false"]
    ActualCheck -->|"yes"| MinimumCheck{"Minimum has text?"}
    MinimumCheck -->|"no"| Accept["Return true"]
    MinimumCheck -->|"yes"| Split["Split both values on dots"]
    Split --> Parts["Read paired components"]
    Parts --> Digits["Parse leading digits"]
    Digits --> Missing["Use zero for missing components"]
    Missing --> Compare["Compare normalized components"]
    Compare --> Difference{"Difference found?"}
    Difference -->|"yes"| NumericResult["Return comparison result"]
    Difference -->|"no"| Equal["Return true"]
```

## Component Design

`AgentVersion` is declared `final` and has a private constructor. It is therefore a static utility and cannot be instantiated or subclassed. Its implementation is split into three responsibilities:

- `isAtLeast` handles input policy and delegates comparison.
- `compare` performs lexicographic comparison across dotted components.
- `part` converts an individual component into a non-negative integer value, using zero for missing or unparsable input.

The comparison is stateless. Equal inputs always produce equal outputs, and calls do not depend on tenant state, machine state, configuration caches, or database contents.

## Complexity And Limits

For version strings with `n` and `m` components, comparison examines at most `max(n, m)` components. Its time complexity is therefore `O(max(n, m))`, excluding the cost of parsing each component. Additional memory is proportional to the number of split components.

The implementation is a numeric dotted-version comparator, not a complete semantic-version parser. In particular:

- It does not apply semantic-version precedence rules for prerelease identifiers.
- It ignores suffixes after the leading digits of each component.
- It does not preserve or compare build metadata.
- It treats malformed or non-numeric components as zero.
- It does not trim each component before parsing, although leading digits can still be read when present at the start of the component.

Callers that require strict version validation should validate the reported version before invoking this utility.

## Integration Guidance

Higher-level machine or agent workflows can use `AgentVersion.isAtLeast` as a capability gate before enabling behavior that requires a newer client. The utility should remain limited to the comparison decision; policy such as which minimum version applies, how to report incompatibility, and whether to retry belongs to the caller.

A typical flow is:

1. Obtain the agent version from a machine registration, heartbeat, or client-information workflow.
2. Select the minimum version required for the operation.
3. Call `AgentVersion.isAtLeast(actual, min)`.
4. Continue only when the result is `true`.
5. Handle a `false` result as an unsupported or unidentified client according to the surrounding workflow's policy.

```java
if (AgentVersion.isAtLeast(reportedVersion, requiredVersion)) {
    // Continue with the version-dependent operation.
} else {
    // Apply the caller's compatibility policy.
}
```

## Operational Considerations

Because the module has no I/O and no mutable state, operational behavior is determined entirely by its inputs and the version of the upstream library packaged into the service. Changes to comparison semantics can affect feature gates, agent compatibility, and rollout behavior even though the change is local to a utility method.

When upgrading the upstream library or changing this component, verify at least the following cases:

- Missing actual version is rejected.
- Missing minimum version allows a non-blank actual version.
- Equal versions are accepted.
- Shorter and longer dotted versions compare as if missing components were zero.
- Suffixes after numeric components are ignored as intended.
- Malformed components follow the documented zero fallback.
- A lower major, minor, or patch component is rejected.

## Summary

Machine Service provides a focused compatibility primitive for OpenFrame client agents. Its only supplied component, `AgentVersion`, converts dotted client version strings into comparable numeric components and answers whether the reported version meets a configured minimum. The utility is deterministic, side-effect free, and deliberately independent of persistence and transport concerns, allowing the surrounding machine and agent workflows to own policy and execution.
