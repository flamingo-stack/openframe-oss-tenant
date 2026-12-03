# Utils Version Comparator

The Utils Version Comparator module provides the OpenFrame client with a small, deterministic utility for interpreting and comparing semantic version strings. It accepts ordinary Semantic Versioning values, tolerates surrounding whitespace and one leading `v` or `V`, and compares versions according to semantic precedence rather than build metadata.

The implementation is supplied by the OpenFrame OSS Library's `openframe_agent_lib` artifact and runs as part of the OpenFrame client. Its source is [version_comparator.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/utils/version_comparator.rs).

## Purpose and Scope

Utils Version Comparator isolates version interpretation from client workflows such as update handling, tool management, installation decisions, and compatibility checks. It has three public operations:

- `parse_version` converts a string into a parsed Semantic Versioning value when the input is valid.
- `precedence` compares two parsed versions while ignoring build metadata.
- `compare_versions` parses two raw strings and returns their precedence relationship.

The module does not download releases, select an update, mutate client state, or perform an installation. Callers remain responsible for deciding what to do with the comparison result.

## Module Context

Utils Version Comparator belongs to the `openframe-client-core` client library. The client is a cross-platform agent with update, tool-management, and service workflows. Those workflows can use this utility wherever a version decision must distinguish an upgrade, an unchanged version, or a downgrade.

The comparator itself has no network, filesystem, operating-system, database, or message-bus dependency. Its only external parsing dependency is the Rust `semver` crate, represented in the source by `semver::Version`.

```mermaid
flowchart LR
    ClientWorkflow["OpenFrame Client Workflow"] --> Comparator["Utils Version Comparator"]
    Comparator --> Parser["Semantic Version Parser"]
    Parser --> Result["Ordering Result or No Result"]
    Result --> ClientWorkflow
    Comparator -.-> Metadata["Build Metadata Ignored"]
```

## Architecture Overview

The implementation is intentionally functional and stateless. Raw input is normalized by `parse_version`, parsed into `semver::Version`, and then passed to `precedence`. `compare_versions` composes those two operations for callers that start with strings.

```mermaid
flowchart TD
    RawInput["Raw Version Strings"] --> ParseFrom["Parse from Version"]
    RawInput --> ParseTo["Parse to Version"]
    ParseFrom --> ParsedFrom["Parsed from Version"]
    ParseTo --> ParsedTo["Parsed to Version"]
    ParsedFrom --> Compare["Compare Versions"]
    ParsedTo --> Compare
    Compare --> Precedence["Semantic Precedence"]
    Precedence --> Ordering["Ordering"]
    ParseFrom --> Invalid["Invalid Input"]
    ParseTo --> Invalid
    Invalid --> NoneResult["No Result"]
```

## Public API

### `parse_version`

`parse_version(raw: &str) -> Option<Version>` parses a raw string into `semver::Version`.

Normalization is deliberately limited:

1. Leading and trailing whitespace is removed.
2. One leading lowercase `v` or uppercase `V` is removed.
3. The remaining value is passed to `Version::parse`.
4. A successful parse returns `Some(Version)`; any parse failure returns `None`.

The prefix handling is single-pass. For example, `v1.2.3` and `V1.2.3` are accepted, while an input with multiple prefixes is not recursively normalized.

### `precedence`

`precedence(a: &Version, b: &Version) -> Ordering` compares the following fields, in order:

1. Major version
2. Minor version
3. Patch version
4. Pre-release identifiers

Build metadata is intentionally excluded. This follows Semantic Versioning precedence rules, where values such as `1.2.3+linux` and `1.2.3+windows` have equal precedence.

The function returns Rust's standard `Ordering`:

| Result | Meaning |
| --- | --- |
| `Ordering::Less` | `a` has lower precedence than `b` |
| `Ordering::Equal` | `a` and `b` have equal semantic precedence |
| `Ordering::Greater` | `a` has higher precedence than `b` |

The comparison is implemented by lexicographically comparing the tuple `(major, minor, patch, pre)`.

### `compare_versions`

`compare_versions(from: &str, to: &str) -> Option<Ordering>` is the raw-string convenience API. It parses both arguments and compares the destination version against the source version:

```text
compare_versions(from, to) = precedence(parse(to), parse(from))
```

This orientation makes the result useful for update decisions:

| Result | Interpretation for `to` relative to `from` |
| --- | --- |
| `Ordering::Greater` | `to` is newer than `from`, so it is an upgrade |
| `Ordering::Equal` | `to` has the same precedence as `from` |
| `Ordering::Less` | `to` is older than `from`, so it is a downgrade |
| `None` | Either input is not a valid supported semantic version |

The reversed argument order is significant. `precedence` answers “how does the first parsed version compare with the second,” while `compare_versions` answers “how does `to` compare with `from`.”

## Version Comparison Flow

The following sequence describes the complete operation for `compare_versions`.

```mermaid
sequenceDiagram
    participant Caller
    participant Comparator
    participant Semver
    Caller->>Comparator: compare_versions(from, to)
    Comparator->>Comparator: trim and remove one v or V prefix
    Comparator->>Semver: parse from and to
    alt either value is invalid
        Semver-->>Comparator: parse failure
        Comparator-->>Caller: None
    else both values are valid
        Semver-->>Comparator: Version values
        Comparator->>Comparator: compare to against from
        Comparator-->>Caller: Ordering
    end
```

## Semantic Precedence Rules

Utils Version Comparator follows the semantic components represented by `semver::Version`:

- A greater major component takes precedence over any lower major component.
- If major values match, minor values are compared.
- If major and minor values match, patch values are compared.
- Pre-release versions have lower precedence than the corresponding stable version. For example, `1.2.3-alpha` precedes `1.2.3`.
- Pre-release identifiers are compared according to the ordering supplied by the parsed Semantic Versioning representation.
- Build metadata does not affect precedence.

```mermaid
flowchart TD
    Start["Compare Parsed Versions"] --> Major["Compare Major"]
    Major -->|"different"| MajorResult["Major Determines Result"]
    Major -->|"equal"| Minor["Compare Minor"]
    Minor -->|"different"| MinorResult["Minor Determines Result"]
    Minor -->|"equal"| Patch["Compare Patch"]
    Patch -->|"different"| PatchResult["Patch Determines Result"]
    Patch -->|"equal"| Pre["Compare Pre-release"]
    Pre -->|"different"| PreResult["Pre-release Determines Result"]
    Pre -->|"equal"| Equal["Equal Precedence"]
```

## Examples

### Valid Inputs

| `from` | `to` | Result | Interpretation |
| --- | --- | --- | --- |
| `1.2.3` | `1.3.0` | `Greater` | Upgrade |
| `v1.2.3` | `1.2.3` | `Equal` | Same version |
| ` 1.2.3 ` | `V1.2.2` | `Less` | Downgrade |
| `1.2.3-alpha` | `1.2.3` | `Greater` | Stable release is newer |
| `1.2.3+build-a` | `1.2.3+build-b` | `Equal` | Build metadata ignored |

The `Greater` result in the first row is from the perspective of `to` compared with `from`, not from the direct argument order of `precedence`.

### Invalid Inputs

`compare_versions` returns `None` if either input cannot be parsed as a Semantic Versioning value after normalization. Examples include incomplete versions, arbitrary labels, and values with unsupported extra prefixes.

```rust
use std::cmp::Ordering;

assert_eq!(compare_versions("1.2.3", "1.3.0"), Some(Ordering::Greater));
assert_eq!(compare_versions("v1.2.3", " 1.2.3 "), Some(Ordering::Equal));
assert_eq!(compare_versions("1.2", "1.2.3"), None);
```

The snippet illustrates the API contract; callers must import the comparator functions from the client library's utility module in their own code.

## Integration Boundaries

Utils Version Comparator is most relevant to client components that reason about versions, but the provided implementation does not directly call any of them. In particular:

- Client update workflows can use `compare_versions` before deciding whether a candidate release is newer or older.
- Tool update workflows can use the same semantics when comparing installed and requested asset versions.
- Platform version reporting can retain its own collection and persistence responsibilities while delegating ordering to this utility.
- Configuration and registration code can validate or compare versions without acquiring a network or filesystem dependency.

These are integration boundaries, not direct call relationships established by the implementation shown here. The comparator exposes only parsing and ordering behavior.

## Error Handling and Safety

The API uses `Option` rather than an exception or error object:

- `Some(ordering)` means both inputs were accepted and compared.
- `None` means at least one input was rejected by Semantic Versioning parsing.

This makes malformed external or persisted input non-panicking at the comparator boundary. Callers should handle `None` explicitly rather than treating it as an upgrade, downgrade, or equality result.

The functions do not mutate their inputs, retain global state, perform I/O, or spawn work. They are therefore suitable for synchronous use in update and compatibility decision paths.

## Testing Considerations

The source includes a colocated test module at `version_comparator_tests.rs`. Tests for this module should preserve the following behavioral contract:

- Whitespace is ignored at both ends of an input.
- Exactly one leading `v` or `V` is tolerated.
- Valid Semantic Versioning values produce parsed versions.
- Invalid values produce `None` through `parse_version` and `compare_versions`.
- `compare_versions` evaluates `to` against `from`.
- Major, minor, patch, and pre-release changes affect precedence.
- Build metadata does not affect precedence.

A useful test matrix should include stable releases, pre-releases, mixed prefix casing, whitespace, malformed versions, and equal core versions with different build metadata.

## Operational Characteristics

| Characteristic | Behavior |
| --- | --- |
| State | Stateless |
| Input | UTF-8 string slices or parsed `Version` values |
| Output | `Option<Ordering>` for raw strings, `Ordering` for parsed values |
| I/O | None |
| Network access | None |
| Persistence | None |
| Concurrency concerns | None introduced by this module |
| Build metadata | Ignored for precedence |
| Invalid input | Returned as `None` by parsing APIs |

## Summary

Utils Version Comparator is the OpenFrame client's canonical local boundary for semantic version parsing and ordering. It normalizes only whitespace and one conventional version prefix, delegates syntax validation to the Rust Semantic Versioning parser, compares release components and pre-release identifiers, and deliberately ignores build metadata. Its `compare_versions` orientation is designed for update decisions: a greater result means the proposed `to` version is newer than the current `from` version.