# Utils Version Comparator

The Utils Version Comparator module provides the version-normalization and precedence logic used by the OpenFrame client. It accepts semantic-version strings from client configuration, update metadata, and platform reporting paths, then produces a consistent ordering that can distinguish upgrades, equal versions, and downgrades.

The implementation is part of the `openframe_agent_lib` artifact supplied by the OpenFrame OSS Library and executed by this repository's `openframe-client` service. The source file is [version_comparator.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/utils/version_comparator.rs).

## Purpose And Scope

Utils Version Comparator has three focused responsibilities:

- Normalize an input string by trimming surrounding whitespace and removing one leading `v` or `V`.
- Parse the normalized value as a semantic version.
- Compare two parsed versions using semantic-version precedence while ignoring build metadata.

It does not download releases, select update assets, persist client state, or perform an update. Those responsibilities belong to the surrounding client update and platform tooling services. Utils Version Comparator supplies the small, deterministic comparison primitive those services can use.

## Architecture Overview

The module is a pure utility boundary. Callers provide strings, parsing produces `semver::Version` values, and precedence produces an `Ordering`. Invalid input stops the comparison before an ordering is returned.

```mermaid
flowchart LR
    Caller["OpenFrame Client Caller"] --> Compare["compare_versions"]
    Compare --> ParseTo["parse_version(to)"]
    Compare --> ParseFrom["parse_version(from)"]
    ParseTo --> VersionTo["semver::Version"]
    ParseFrom --> VersionFrom["semver::Version"]
    VersionTo --> Precedence["precedence"]
    VersionFrom --> Precedence
    Precedence --> Result["std::cmp::Ordering"]
```

The module is supplied by the OpenFrame OSS Library rather than reimplemented in this tenant repository. At runtime, the client uses the library artifact version pinned by the repository's dependency graph: `openframe_agent_lib` version `v0.0.5`.

## Component Responsibilities

### `parse_version`

`parse_version(raw: &str) -> Option<Version>` converts a string into a `semver::Version` when possible.

The normalization sequence is:

1. Trim leading and trailing whitespace.
2. Remove exactly one lowercase `v` prefix, or exactly one uppercase `V` prefix.
3. Pass the remaining string to `semver::Version::parse`.
4. Return `Some(Version)` for valid semantic versions, or `None` for invalid input.

Examples of accepted normalization include `"1.2.3"`, `" v1.2.3 "`, and `"V1.2.3"`. The function does not invent missing version components or convert arbitrary product-version formats into semantic versions.

### `precedence`

`precedence(a: &Version, b: &Version) -> Ordering` compares the semantic components that determine release precedence:

- Major version
- Minor version
- Patch version
- Pre-release identifiers

The comparison intentionally excludes build metadata. Therefore, versions that differ only in a `+build` suffix have equal precedence even though the underlying `semver::Version` values may have a crate-level ordering that includes build metadata.

### `compare_versions`

`compare_versions(from: &str, to: &str) -> Option<Ordering>` parses both inputs and compares the target version against the source version.

The implementation calls `precedence(parse_version(to), parse_version(from))`. This direction is deliberate:

- `Ordering::Greater` means `to` has higher precedence than `from`, so the target is an upgrade.
- `Ordering::Equal` means both versions have equal release precedence.
- `Ordering::Less` means `to` has lower precedence than `from`, so the target is a downgrade.
- `None` means either input is not a valid semantic version after normalization.

## Version Comparison Flow

```mermaid
flowchart TD
    Start["Source and Target Strings"] --> Normalize["Trim Whitespace and Remove One v Prefix"]
    Normalize --> Parse["Parse Both Values as Semantic Versions"]
    Parse --> Valid{"Both Values Valid?"}
    Valid -->|"No"| Invalid["Return None"]
    Valid -->|"Yes"| Fields["Compare Major, Minor, Patch, and Pre-release"]
    Fields --> Build["Ignore Build Metadata"]
    Build --> Order["Return Ordering"]
```

## Precedence Rules

Utils Version Comparator follows semantic-version precedence rather than textual or floating-point comparison.

### Major, Minor, And Patch

The numeric components are compared from left to right. A larger major component takes precedence over any lower major component. If major components are equal, minor components are compared, followed by patch components.

For example, `2.0.0` is greater than `1.99.99`, and `1.3.0` is greater than `1.2.99`.

### Pre-release Versions

The pre-release component participates in precedence through the `Version` value's semantic-version ordering. A stable release takes precedence over its corresponding pre-release version, while pre-release identifiers are compared according to semantic-version rules.

For example, `1.0.0` takes precedence over `1.0.0-rc.1`. The utility does not treat a pre-release suffix as an opaque string appended to the patch number.

### Build Metadata

Build metadata follows a plus sign, such as `1.2.3+linux.x86_64`. It is retained by parsing but excluded by `precedence`. Consequently, `1.2.3+build-a` and `1.2.3+build-b` compare as equal precedence.

This behavior prevents packaging or build identifiers from being interpreted as release upgrades or downgrades.

## Comparison Outcomes

| Result | Meaning | Typical Client Interpretation |
| --- | --- | --- |
| `Some(Ordering::Greater)` | `to` is newer than `from` | Upgrade is available or target is newer |
| `Some(Ordering::Equal)` | `to` and `from` have equal precedence | No version change is required |
| `Some(Ordering::Less)` | `to` is older than `from` | Target would be a downgrade |
| `None` | At least one value is invalid | Version decision cannot be made safely |

## Behavioral Examples

The following examples describe the observable behavior without depending on a particular caller:

| `from` | `to` | Result | Explanation |
| --- | --- | --- | --- |
| `1.2.3` | `1.2.4` | `Greater` | Patch version increases |
| `1.2.3` | `1.3.0` | `Greater` | Minor version increases |
| `2.0.0` | `1.9.9` | `Less` | Target has a lower major version |
| `1.2.3` | `v1.2.3` | `Equal` | Prefix normalization produces the same version |
| ` 1.2.3 ` | `1.2.3+release` | `Equal` | Whitespace is trimmed and build metadata is ignored |
| `1.2.3-rc.1` | `1.2.3` | `Greater` | Stable release takes precedence over pre-release |
| `latest` | `1.2.3` | `None` | `latest` is not a semantic version |

In the table, `Greater`, `Equal`, and `Less` refer to the contained `Ordering` value. The result is from the perspective of `to` compared with `from`.

## Data And Control Boundaries

```mermaid
sequenceDiagram
    participant Caller as Client Update Logic
    participant Comparator as Utils Version Comparator
    participant Parser as semver Parser
    Caller->>Comparator: compare_versions(from, to)
    Comparator->>Comparator: Normalize source and target strings
    Comparator->>Parser: Parse normalized target
    Parser-->>Comparator: Version or parse failure
    Comparator->>Parser: Parse normalized source
    Parser-->>Comparator: Version or parse failure
    alt Either value is invalid
        Comparator-->>Caller: None
    else Both values are valid
        Comparator->>Comparator: Apply semantic precedence
        Comparator-->>Caller: Ordering
    end
```

## Integration With The OpenFrame Client

Within the larger client library, this utility is relevant anywhere a version is reconciled or an update target is evaluated. The module tree places it near platform version reporting, client information reconciliation, client update handling, tool update flows, and download configuration models. Those components provide the version values and act on the comparison result; Utils Version Comparator remains independent of their storage, transport, and operating-system behavior.

A typical integration pattern is:

1. Obtain the currently running or persisted client version.
2. Obtain a candidate target version from update metadata or configuration.
3. Call `compare_versions(current, target)`.
4. Handle `None` as an invalid or unsupported version decision.
5. Treat `Greater` as a newer target, `Equal` as no precedence change, and `Less` as a downgrade.

```mermaid
flowchart TD
    Current["Current Client Version"] --> Decision["compare_versions"]
    Target["Candidate Target Version"] --> Decision
    Decision --> Invalid["Invalid Version"]
    Decision --> Upgrade["Target Is Newer"]
    Decision --> Same["Equal Precedence"]
    Decision --> Downgrade["Target Is Older"]
    Upgrade --> UpdateFlow["Continue Update Evaluation"]
    Same --> NoChange["Keep Current Version"]
    Downgrade --> Policy["Apply Downgrade Policy"]
    Invalid --> Safe["Fail Closed or Report Invalid Input"]
```

## Error Handling And Safety

The API uses `Option<Ordering>` rather than throwing an exception or silently assigning an order to malformed input. Callers must handle `None` explicitly. This is important for update decisions because treating an invalid version as older or newer could cause an unintended installation or rollback.

The parser is intentionally permissive only about surrounding whitespace and one conventional `v` prefix. It remains strict about the semantic-version grammar delegated to `semver::Version::parse`.

## Testing Considerations

The source file includes a test module in `version_comparator_tests.rs`. Tests for this module should cover:

- Valid plain semantic versions.
- Lowercase and uppercase `v` prefixes.
- Leading and trailing whitespace.
- Invalid and incomplete versions.
- Major, minor, and patch precedence.
- Stable versus pre-release precedence.
- Equality when only build metadata differs.
- The direction of `compare_versions`, especially that `compare_versions(from, to)` evaluates `to` relative to `from`.

When adding callers, test both successful ordering and invalid-input handling. Avoid testing only string equality because textual representations can differ while having equal semantic precedence.

## Operational Characteristics

Utils Version Comparator is deterministic, side-effect free, and synchronous:

- It performs no network or filesystem I/O.
- It does not access configuration or environment variables.
- It does not mutate shared state.
- Its work is bounded by the length of the two input strings and the number of semantic-version components.
- It is suitable for use in synchronous decision points inside asynchronous client services.

## Maintenance Guidance

Changes to this module can affect client update safety and version reconciliation. Preserve the following invariants unless the surrounding update policy is intentionally changed:

- Keep parsing separate from comparison.
- Preserve `None` for invalid input.
- Keep comparison direction aligned with the documented `from` and `to` semantics.
- Do not include build metadata in release precedence.
- Retain support for whitespace and one leading `v` or `V` prefix.

For implementation details and the authoritative source, consult [version_comparator.rs in the OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/utils/version_comparator.rs).
