# Package Manager Handlers

## Overview

The Package Manager Handlers module provides the package-manager-specific translation layer for remote software operations. It contains Spring components for Homebrew and Windows Package Manager (WinGet) that translate a common software action into an OpenFrame script code and construct the command arguments required by the selected package manager.

The handlers are supplied by the `com.openframe.oss:openframe-data-mongo-sync` library at version `7.0.11`. They are consumed by the RMM software service layer in the OpenFrame client and API runtime. The implementations documented here are defined in the OpenFrame OSS Library:

- [BrewPackageManagerHandler source](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/service/rmm/software/BrewPackageManagerHandler.java)
- [WingetPackageManagerHandler source](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/service/rmm/software/WingetPackageManagerHandler.java)

The module has two responsibilities:

1. Select the script code associated with `INSTALL` or `UPDATE`.
2. Validate package input and produce package-manager-specific argument lists.

Package adoption is deliberately not represented as a package-manager script operation. An adoption request is rejected by both handlers because adoption is modeled as an order rather than as a software script.

## Architecture Overview

The handlers implement a shared `PackageManagerHandler` contract. A higher-level RMM software service can select an implementation using its reported `PackageManagerType`, then ask that implementation to resolve a script and build arguments.

```mermaid
flowchart LR
    SoftwareService["RMM Software Service"] --> HandlerContract["PackageManagerHandler Contract"]
    HandlerContract --> BrewHandler["BrewPackageManagerHandler"]
    HandlerContract --> WingetHandler["WingetPackageManagerHandler"]
    BrewHandler --> BrewScript["BREW INSTALL or BREW UPDATE"]
    BrewHandler --> BrewArgs["Homebrew Arguments"]
    WingetHandler --> WingetScript["WINGET INSTALL or WINGET UPDATE"]
    WingetHandler --> WingetArgs["WinGet Arguments"]
```

### Component Responsibilities

| Component | Manager identity | Script mapping | Argument behavior |
|---|---|---|---|
| `BrewPackageManagerHandler` | `PackageManagerType.BREW` | `INSTALL` → `BREW_INSTALL`; `UPDATE` → `BREW_UPDATE` | Requires a package name and a `BrewPackageType`; adds `--cask` for casks |
| `WingetPackageManagerHandler` | `PackageManagerType.WINGET` | `INSTALL` → `WINGET_INSTALL`; `UPDATE` → `WINGET_UPDATE` | Requires a package name; produces an exact ID selection argument list |

Both classes are Spring `@Component` implementations and are enabled only when `openframe.rmm.software.enabled` is set to `true`.

## Handler Lifecycle And Activation

Spring discovers each handler as a component only when the RMM software feature property is enabled. When the property is disabled or absent, neither implementation is activated through this conditional configuration.

```mermaid
flowchart TD
    Start["Application Startup"] --> Property["Read openframe.rmm.software.enabled"]
    Property --> Enabled{{"Property is true?"}}
    Enabled -->|"Yes"| Register["Register Brew and WinGet Handlers"]
    Enabled -->|"No"| Skip["Do Not Register These Handlers"]
    Register --> Select["Select Handler by PackageManagerType"]
    Skip --> NoOperation["Package Operations Cannot Use These Components"]
```

The activation condition is identical for both handlers:

```yaml
openframe:
  rmm:
    software:
      enabled: true
```

The configuration snippet illustrates the required property shape. The handlers themselves do not define a default value or an alternative activation path.

## Common Operation Flow

A package operation follows a common sequence regardless of the selected package manager:

1. The RMM software layer identifies the requested package manager.
2. It resolves the matching handler through the shared handler contract.
3. It asks the handler for a script code for the requested `SoftwareAction`.
4. It asks the handler to build command arguments from the package information.
5. The resulting script code and arguments are passed to the downstream software execution flow.

```mermaid
sequenceDiagram
    participant Service as RMM Software Service
    participant Handler as Package Manager Handler
    participant Script as Software Script Catalog
    participant Executor as Software Executor
    Service->>Handler: Resolve by PackageManagerType
    Service->>Handler: scriptCode(action)
    Handler-->>Service: SoftwareScriptCode
    Service->>Handler: buildArgs(packageName, packageType)
    Handler-->>Service: Argument list or BadRequestException
    Service->>Script: Resolve script code
    Script-->>Service: Script definition
    Service->>Executor: Execute script with arguments
```

The two handler methods are intentionally small and deterministic. They do not execute commands, persist package state, or communicate with external package repositories.

## Homebrew Handler

`BrewPackageManagerHandler` represents Homebrew operations. Its `manager()` method returns `PackageManagerType.BREW`.

### Script Mapping

The handler maps the shared action enum to Homebrew-specific script codes:

| `SoftwareAction` | Result |
|---|---|
| `INSTALL` | `SoftwareScriptCode.BREW_INSTALL` |
| `UPDATE` | `SoftwareScriptCode.BREW_UPDATE` |
| `ADOPT` | Throws `BadRequestException` |

The adoption error message is `No software script adopts a package: an adoption is an order`. This prevents callers from treating adoption as an executable package-manager script.

### Argument Construction

The method requires both a package name and a package type:

- A null or blank package name raises `BadRequestException` with `packageName is required for a brew package`.
- A null package type raises `BadRequestException` with `brewPackageType (CASK/FORMULA) is required for a brew package`.
- A `CASK` package produces `--cask` followed by the package name.
- A `FORMULA` package produces only the package name.

```mermaid
flowchart TD
    BrewStart["Build Homebrew Arguments"] --> NameCheck{{"Package name present?"}}
    NameCheck -->|"No"| NameError["Throw BadRequestException"]
    NameCheck -->|"Yes"| TypeCheck{{"Brew package type present?"}}
    TypeCheck -->|"No"| TypeError["Throw BadRequestException"]
    TypeCheck -->|"Yes"| CaskCheck{{"Type is CASK?"}}
    CaskCheck -->|"Yes"| CaskArgs["Return --cask and package name"]
    CaskCheck -->|"No"| FormulaArgs["Return package name"]
```

Examples of the resulting argument lists are:

| Package type | Package name | Resulting list |
|---|---|---|
| `CASK` | `google-chrome` | `--cask`, `google-chrome` |
| `FORMULA` | `jq` | `jq` |

The handler does not trim, normalize, or otherwise rewrite the package name. Validation checks only whether the value is null or blank.

## WinGet Handler

`WingetPackageManagerHandler` represents Windows Package Manager operations. Its `manager()` method returns `PackageManagerType.WINGET`.

### Script Mapping

The handler maps actions to WinGet-specific script codes:

| `SoftwareAction` | Result |
|---|---|
| `INSTALL` | `SoftwareScriptCode.WINGET_INSTALL` |
| `UPDATE` | `SoftwareScriptCode.WINGET_UPDATE` |
| `ADOPT` | Throws `BadRequestException` |

As with Homebrew, `ADOPT` is rejected with `No software script adopts a package: an adoption is an order`.

### Argument Construction

The handler requires a non-null, non-blank package name. A valid package name produces this fixed argument sequence:

```text
--id, packageName, -e
```

The flags identify the package by its ID and request an exact match. For example, a package name of `Mozilla.Firefox` produces the following argument list:

```text
--id, Mozilla.Firefox, -e
```

The method signature includes a `BrewPackageType` parameter because it follows the common handler contract, but the WinGet implementation does not inspect that value. WinGet argument generation depends only on the package name.

```mermaid
flowchart TD
    WingetStart["Build WinGet Arguments"] --> NameCheck{{"Package name present?"}}
    NameCheck -->|"No"| Error["Throw BadRequestException"]
    NameCheck -->|"Yes"| IdArgs["Return --id, package name, and -e"]
```

## Validation And Error Handling

Both handlers use `BadRequestException` for input or operation combinations that cannot be represented by their package-manager script model.

| Condition | Handler behavior |
|---|---|
| Null or blank package name for Homebrew | Rejects the request |
| Null package name for WinGet | Rejects the request |
| Blank package name for WinGet | Rejects the request |
| Missing Homebrew package type | Rejects the request |
| `ADOPT` action | Rejects the request for both managers |
| Valid `INSTALL` or `UPDATE` action | Returns the corresponding script code |

The handlers do not catch or transform the exception after throwing it. Error translation, response formatting, and logging are therefore responsibilities of the calling service or API boundary.

## Dependencies And Integration Points

The implementation depends on shared domain types from the OpenFrame OSS Library:

- `PackageManagerType` identifies the package manager.
- `SoftwareAction` identifies the requested operation.
- `SoftwareScriptCode` identifies the script that should execute.
- `BrewPackageType` distinguishes Homebrew casks from formulas and is part of the shared handler method contract.
- `BadRequestException` communicates invalid package requests.
- `PackageManagerHandler` defines the common handler operations.

The handlers are part of the library artifact `com.openframe.oss:openframe-data-mongo-sync`, which this repository consumes at version `7.0.11`. They sit below package-management orchestration and above the script execution mechanism: they select identifiers and arguments, but they do not own scheduling, persistence, execution, reporting, or delivery.

```mermaid
flowchart LR
    Request["Package Operation Request"] --> Orchestrator["Package Management Orchestrator"]
    Orchestrator --> Type["PackageManagerType"]
    Type --> Brew["BrewPackageManagerHandler"]
    Type --> Winget["WingetPackageManagerHandler"]
    Brew --> Action["SoftwareAction"]
    Winget --> Action
    Action --> ScriptCode["SoftwareScriptCode"]
    Brew --> Arguments["Command Arguments"]
    Winget --> Arguments
    ScriptCode --> Execution["Script Execution Layer"]
    Arguments --> Execution
    Execution --> Report["Operation Result and Reporting"]
```

## Operational Considerations

### Feature Availability

The `openframe.rmm.software.enabled` property is a prerequisite for handler registration. Deployments that disable the RMM software feature should not expect these components to be available for dependency injection.

### Package Name Semantics

A package name must contain at least one non-whitespace character. The handlers preserve the supplied value rather than applying canonicalization. Callers should therefore provide the package identifier in the form expected by the selected package manager.

### Adoption Semantics

Adoption is intentionally separated from installation and update. The handlers make no attempt to construct an adoption command. Callers should route adoption through the package-order workflow rather than invoking `scriptCode(ADOPT)`.

### Platform-Specific Behavior

Homebrew supports the `CASK` and `FORMULA` distinction through its argument builder. WinGet does not use the Homebrew package type and always emits its ID and exact-match flags. The shared method shape allows both implementations to be selected uniformly while preserving manager-specific behavior.

## Source References

- [BrewPackageManagerHandler.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/service/rmm/software/BrewPackageManagerHandler.java)
- [WingetPackageManagerHandler.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/service/rmm/software/WingetPackageManagerHandler.java)
