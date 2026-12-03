# Models Package Ref

Models Package Ref defines the canonical package identity used by the OpenFrame client to describe software managed through supported package managers. It is a small, serialization-oriented Rust model that distinguishes package-manager namespaces, represents Homebrew package types, and provides manager-aware identity matching.

The implementation is supplied by the `openframe_agent_lib` artifact from the OpenFrame OSS Library and is consumed at runtime by this repository's OpenFrame client. The source file is [package_ref.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/models/package_ref.rs).

## Purpose and Scope

Models Package Ref has three responsibilities:

- Represent a package identity for Winget, Homebrew, or Chocolatey.
- Represent the Homebrew distinction between a formula and a cask.
- Compare package identities using the matching rules of the relevant package manager.

The module does not install, update, remove, or discover packages. Those operations belong to the surrounding package-management services. Models Package Ref supplies the stable value object those services can exchange, persist, serialize, and compare.

## Module Position

Models Package Ref is one of the model modules under the Rust OpenFrame client. It sits below higher-level package-management workflows and alongside package update, package adoption, installed-tool, and execution models.

```mermaid
flowchart TD
    PackageRef["Models Package Ref"] --> PackageAdopt["Package Adoption Models"]
    PackageRef --> PackageUpdate["Package Update Models"]
    PackageRef --> PackageManager["Package Manager Services"]
    PackageManager --> Client["OpenFrame Client"]
    PackageRef --> Wire["Serialized Client Messages"]
```

The relationships above describe the architectural role indicated by the module tree and model names. Package Ref is a shared identity model rather than a workflow coordinator.

## Data Model

### Package Ref

`PackageRef` is an enum with an externally tagged representation controlled by Serde:

| Variant | Manager tag | Identity fields | Intended package ecosystem |
|---|---|---|---|
| `Winget { id }` | `WINGET` | `id: String` | Windows Package Manager |
| `Brew { kind, name }` | `BREW` | `kind: BrewKind`, `name: String` | Homebrew |
| `Choco { id }` | `CHOCO` | `id: String` | Chocolatey |

The enum derives `Debug`, `Clone`, `PartialEq`, `Eq`, `Hash`, `Serialize`, and `Deserialize`. Consequently, package references can be inspected, copied, compared for exact equality, used as hash keys, and encoded or decoded through Serde-compatible formats.

### Brew Kind

`BrewKind` identifies the Homebrew package namespace:

| Variant | Serialized value | Meaning |
|---|---|---|
| `Formula` | `FORMULA` | A command-line or library formula managed by Homebrew. |
| `Cask` | `CASK` | A desktop application or other graphical package managed by Homebrew Cask. |

`BrewKind` derives `Copy` in addition to the same comparison, hashing, and serialization traits. This makes the small discriminator inexpensive to pass through package-management logic.

## Serialization Contract

`PackageRef` uses a Serde tag field named `manager` and applies uppercase renaming to its variants. The wire representation therefore carries the package-manager discriminator alongside the variant fields.

Representative JSON shapes are:

```json
{
  "manager": "WINGET",
  "id": "Microsoft.VisualStudioCode"
}
```

```json
{
  "manager": "BREW",
  "kind": "CASK",
  "name": "visual-studio-code"
}
```

```json
{
  "manager": "CHOCO",
  "id": "git"
}
```

These examples describe the structure implied by the Serde attributes. They are not installation commands and do not prescribe package-manager behavior outside the model's identity contract.

The serialization rules are:

- The discriminator key is `manager`.
- Package-manager variant names are uppercase: `WINGET`, `BREW`, and `CHOCO`.
- Homebrew kind names are uppercase: `FORMULA` and `CASK`.
- Identity strings are retained as strings and are not normalized during serialization.

## Matching Semantics

The `matches` method provides semantic identity comparison:

1. If both values are `PackageRef::Winget`, their IDs are compared case-insensitively.
2. Every other comparison uses the enum's derived equality implementation.
3. A difference in package manager, Homebrew kind, or case-sensitive identity text causes a non-Winget comparison to fail.

This means that Winget IDs are treated as equivalent when their spelling differs only by letter case, while Homebrew names and Chocolatey IDs are compared exactly as written.

```mermaid
flowchart TD
    Start["Compare two package references"] --> SameWinget{"Both are Winget?"}
    SameWinget -->|"Yes"| IgnoreCase["Compare IDs without case sensitivity"]
    SameWinget -->|"No"| Exact["Use derived enum equality"]
    IgnoreCase --> Result["Return match result"]
    Exact --> Result
```

### Matching Examples

| Left value | Right value | Result | Reason |
|---|---|---|---|
| `Winget { id: "Git.Git" }` | `Winget { id: "git.git" }` | Match | Winget IDs ignore case. |
| `Winget { id: "Git.Git" }` | `Choco { id: "Git.Git" }` | No match | Package managers differ. |
| `Brew { kind: Formula, name: "wget" }` | `Brew { kind: Formula, name: "wget" }` | Match | Exact enum equality succeeds. |
| `Brew { kind: Formula, name: "wget" }` | `Brew { kind: Cask, name: "wget" }` | No match | Formula and cask are different identities. |
| `Choco { id: "Git" }` | `Choco { id: "git" }` | No match | Non-Winget values compare as written. |

## Component Responsibilities

### PackageRef

`PackageRef` is the primary identity value. Its variants prevent callers from confusing identifiers belonging to different package managers and ensure Homebrew package kind is part of the identity.

### BrewKind

`BrewKind` is the Homebrew-specific discriminator. It prevents a formula and cask with the same name from being treated as the same package reference.

### matches

`matches` is the policy-bearing comparison method. Callers that need package identity semantics should use it instead of manually comparing fields, especially for Winget values.

## Data Flow Through the Client

Models Package Ref participates in data flows, but it does not own those flows. A typical lifecycle is:

```mermaid
sequenceDiagram
    participant Workflow as Package Workflow
    participant Ref as Models Package Ref
    participant Codec as Serde Codec
    participant Transport as Client Transport
    Workflow->>Ref: Construct manager-specific identity
    Ref-->>Workflow: PackageRef value
    Workflow->>Ref: Compare candidate with known identity
    Ref-->>Workflow: Match result
    Workflow->>Codec: Serialize PackageRef
    Codec->>Transport: Encode manager and identity fields
    Transport-->>Codec: Decode received fields
    Codec-->>Workflow: Reconstructed PackageRef
```

The package workflow may be an adoption, update, inventory, or tool-management operation. The module only defines the identity and comparison behavior used by that workflow.

## Invariants and Design Considerations

- A package reference always identifies one supported manager variant.
- A Homebrew reference always includes both a package kind and a name.
- Manager identity is part of equality; identical strings under different managers are not interchangeable.
- Only Winget matching is case-insensitive.
- Matching does not mutate either reference.
- The model is value-based and has no external I/O, filesystem access, network access, or package-manager invocation.
- Because the types implement `Hash` and equality, they are suitable for deduplication and keyed collections, provided callers use the intended equality semantics.

## Relationship to Neighboring Modules

The module tree shows several adjacent models that are natural consumers or peers:

- Package adoption messages and adoption status models describe requests and outcomes around adopting an existing package installation.
- Package update messages and update status models describe update intent and progress.
- Installed-tool models describe installed software records, which may contain or be associated with package identities.
- Package-manager services perform discovery and lifecycle operations using model values such as `PackageRef`.
- Execution models describe the commands and results used when package operations require local execution.

These neighboring modules are not duplicated here because Models Package Ref is limited to package identity. Their own documentation should define their message fields, state transitions, and execution behavior.

## Error and Boundary Behavior

The implementation exposes no custom error type and performs no fallible operation in `matches`. Invalid or unsupported wire values are therefore handled by the surrounding Serde deserialization boundary rather than by the comparison method. Callers should validate or reject malformed external data when decoding it and should avoid constructing a reference whose fields do not meet the expectations of the target package manager.

## Testing Focus

The source file includes a dedicated test module at `package_ref_tests.rs`. Tests for Models Package Ref should cover at least:

- Serialization and deserialization of every `PackageRef` variant.
- Uppercase manager and Homebrew kind wire values.
- Case-insensitive matching for Winget IDs.
- Case-sensitive matching for Chocolatey IDs and Homebrew names.
- Non-matching manager variants with otherwise identical text.
- Formula and cask separation for Homebrew.
- Equality and hashing consistency for equivalent values.

## Summary

Models Package Ref is the OpenFrame client's package identity boundary. `PackageRef` models manager-specific identifiers, `BrewKind` preserves Homebrew's formula-versus-cask distinction, and `matches` centralizes the one manager-specific comparison rule: Winget IDs ignore case while all other values use exact equality. The module is intentionally free of operational behavior, allowing package-management services and message handlers to share one consistent identity contract.
