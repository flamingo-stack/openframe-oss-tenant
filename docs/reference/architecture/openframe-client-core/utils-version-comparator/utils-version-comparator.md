# Utils Version Comparator

## Overview

The Utils Version Comparator module provides the OpenFrame client with a small, consistent interface for comparing semantic versions. It accepts version strings from configuration, update messages, or locally reported client metadata, normalizes the supported textual variations, parses them with the Rust `semver` library, and compares semantic-version precedence.

The module is implemented in the OpenFrame OSS Library and is executed by the OpenFrame client supplied by this repository. Its source is [version_comparator.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/utils/version_comparator.rs). The consuming client artifact is the `openframe_agent_lib` Cargo artifact.

## Responsibilities

The module has three focused responsibilities:

| Component | Responsibility | Result |
|---|---|---|
| `parse_version` | Trim surrounding whitespace, remove one leading `v` or `V`, and parse the remaining text as Semantic Versioning | `Option<Version>` |
| `precedence` | Compare major, minor, patch, and pre-release identifiers while excluding build metadata | `Ordering` |
| `compare_versions` | Parse the destination and source strings, then order the destination against the source | `Option<Ordering>` |

The implementation intentionally does not provide version mutation, range evaluation, or loose parsing beyond the documented prefix and whitespace handling.

## Position in the Client

Utils Version Comparator belongs to the utility layer of `openframe-client-core`. It is independent of the service, networking, persistence, and platform layers. Higher-level update and client-information workflows can use it when they need to decide whether a proposed version is newer, equal, or older than an installed version.

```mermaid
flowchart LR
    UpdateFlow["Client Update or Version Workflow"] --> Comparator["Utils Version Comparator"]
    Comparator --> Parser["parse_version"]
    Comparator --> Precedence["precedence"]
    Parser --> Semver["Rust semver::Version"]
    Precedence --> Decision["Ordering Result"]
    Decision --> UpdateFlow
```

The comparator is part of the library code assembled into the client rather than a service endpoint. It therefore has no network protocol, database schema, message subject, or persistent state of its own.

## Version Parsing

### Accepted Input Form

`parse_version` performs the following normalization steps:

1. Removes leading and trailing whitespace with `trim`.
2. Removes exactly one leading lowercase `v` or uppercase `V`, when present.
3. Passes the resulting string to `semver::Version::parse`.
4. Returns `Some(Version)` only when the parser accepts the complete value.

Examples of accepted forms include:

| Input | Normalized value | Outcome |
|---|---|---|
| `1.2.3` | `1.2.3` | Parsed |
| ` v1.2.3 ` | `1.2.3` | Parsed |
| `V2.0.0-beta.1` | `2.0.0-beta.1` | Parsed |
| `1.2` | `1.2` | Rejected because a complete SemVer is required |
| `release-1.2.3` | `release-1.2.3` | Rejected |
| `vv1.2.3` | `v1.2.3` | Rejected by the SemVer parser |

The function returns `None` for malformed, incomplete, or otherwise unsupported input. It does not report a detailed parse error, so callers should treat `None` as an invalid-version condition.

```mermaid
flowchart TD
    Raw["Raw version string"] --> Trim["Trim whitespace"]
    Trim --> Prefix["Remove one leading v or V"]
    Prefix --> Parse["Parse with semver::Version"]
    Parse --> Valid{"Valid SemVer?"}
    Valid -->|"Yes"| Version["Some Version"]
    Valid -->|"No"| Invalid["None"]
```

## Precedence Semantics

`precedence` compares these fields in order:

1. Major version
2. Minor version
3. Patch version
4. Pre-release identifiers

Build metadata is deliberately excluded. This follows Semantic Versioning precedence rules: `1.2.3+build.1` and `1.2.3+build.2` have equal precedence even though the underlying `Version` type may include build metadata in its derived ordering.

The function returns Rust's `Ordering`:

| Result | Meaning when comparing `a` with `b` |
|---|---|
| `Less` | `a` has lower semantic precedence than `b` |
| `Equal` | `a` and `b` have the same semantic precedence |
| `Greater` | `a` has higher semantic precedence than `b` |

Pre-release versions have lower precedence than their corresponding stable release. For example, `1.2.3-beta.1` is lower than `1.2.3`, while `1.2.4-alpha.1` is higher than `1.2.3` because the patch number is compared first.

## Comparing Installed and Proposed Versions

`compare_versions(from, to)` has a deliberately directional contract. It parses both inputs and evaluates:

```text
precedence(to, from)
```

Consequently, the returned value describes the proposed `to` version relative to the existing `from` version:

| `from` | `to` | Result | Interpretation |
|---|---|---|---|
| `1.2.3` | `1.3.0` | `Greater` | Upgrade |
| `1.2.3` | `1.2.3` | `Equal` | No version change |
| `1.3.0` | `1.2.3` | `Less` | Downgrade |
| `1.2.3+old` | `1.2.3+new` | `Equal` | Build metadata does not affect precedence |
| invalid | `1.2.3` | `None` | Comparison cannot be made |
| `1.2.3` | invalid | `None` | Comparison cannot be made |

```mermaid
sequenceDiagram
    participant Caller as "Update Workflow"
    participant Comparator as "Utils Version Comparator"
    participant Parser as "semver::Version"
    Caller->>Comparator: compare_versions(from, to)
    Comparator->>Parser: parse to
    Parser-->>Comparator: Version or invalid
    Comparator->>Parser: parse from
    Parser-->>Comparator: Version or invalid
    Comparator->>Comparator: precedence(to, from)
    Comparator-->>Caller: Greater, Equal, Less, or None
```

## Control Flow

The comparison path is intentionally fail-closed. Either input must parse successfully before precedence is evaluated. The `?` operator propagates a failed parse as `None`, preventing a partial comparison from being mistaken for a valid update decision.

```mermaid
flowchart TD
    Start["compare_versions(from, to)"] --> ParseTo["Parse to"]
    ParseTo --> ToValid{"to valid?"}
    ToValid -->|"No"| NoneResult["Return None"]
    ToValid -->|"Yes"| ParseFrom["Parse from"]
    ParseFrom --> FromValid{"from valid?"}
    FromValid -->|"No"| NoneResult
    FromValid -->|"Yes"| Compare["precedence(to, from)"]
    Compare --> Result["Return Ordering"]
```

## API Reference

### `parse_version`

```rust
pub fn parse_version(raw: &str) -> Option<Version>
```

Use this function when a caller needs a normalized, validated `semver::Version`. It accepts borrowed input and returns an owned parsed version on success. The function does not preserve the original prefix or surrounding whitespace in the returned value.

### `precedence`

```rust
pub fn precedence(a: &Version, b: &Version) -> Ordering
```

Use this function when versions have already been parsed. It compares semantic precedence without considering build metadata. The argument order is direct: the result describes `a` relative to `b`.

### `compare_versions`

```rust
pub fn compare_versions(from: &str, to: &str) -> Option<Ordering>
```

Use this function for the common installed-versus-proposed comparison. The first argument is the existing or source version; the second is the proposed or destination version. Interpret `Greater` as a proposed upgrade, `Equal` as no precedence change, and `Less` as a proposed downgrade.

## Error Handling And Caller Guidance

- Treat `None` as an invalid or unavailable version, not as equality.
- Do not compare the returned `Ordering` using the reverse direction: `compare_versions` already orders `to` against `from`.
- Use `parse_version` before `precedence` when multiple comparisons are needed, avoiding repeated parsing.
- Do not use build metadata to decide whether one release should replace another; this module intentionally considers build-only differences equal.
- Keep version policy separate from parsing. Decisions such as whether downgrades are allowed, whether a missing version should block installation, or whether a pre-release channel is eligible belong to the calling workflow.

## Testing Considerations

The source file includes a companion test module through `version_comparator_tests.rs`. Tests for this module should cover:

- Whitespace trimming.
- Lowercase and uppercase `v` prefixes.
- Invalid and incomplete SemVer strings.
- Major, minor, and patch precedence.
- Pre-release ordering against stable versions.
- Equality when only build metadata differs.
- Upgrade, equality, and downgrade interpretations of `compare_versions`.
- Propagation of invalid `from` or `to` input as `None`.

## Dependency And Runtime Context

Utils Version Comparator is Rust code from the OpenFrame OSS Library, consumed by the OpenFrame client through the `openframe_agent_lib` artifact. Its only algorithmic dependency shown in the implementation is `semver::Version`; it does not access OpenFrame services or tenant infrastructure directly.

At runtime, the module supports client-side workflows such as version reconciliation and update evaluation. The surrounding workflow is responsible for obtaining the current version, receiving or constructing the target version, enforcing update policy, and applying any resulting update. This module only normalizes, validates, and orders the two version values.

## Design Properties

- **Deterministic:** The same two valid semantic versions always produce the same result.
- **Side-effect free:** No files, processes, network connections, or shared state are touched.
- **Explicit failure:** Invalid input returns `None` rather than silently falling back to lexical or numeric comparison.
- **SemVer-compliant precedence:** Build metadata does not change ordering.
- **Small integration surface:** Callers can choose either string-based comparison or comparison of already parsed values.
