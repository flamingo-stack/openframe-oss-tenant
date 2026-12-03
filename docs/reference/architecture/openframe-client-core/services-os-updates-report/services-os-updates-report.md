# Services Os Updates Report

## Overview

The Services Os Updates Report module converts a Windows update inventory into the normalized `MachineOsUpdatesMessage` sent by the OpenFrame client. It is a pure reporting boundary: it interprets inventory readings, classifies scan freshness and patch state, filters update records, and preserves diagnostic details without installing or modifying updates.

The implementation is supplied by the `openframe_agent_lib` artifact from OpenFrame OSS Library. In this repository, that library is consumed at version `v0.0.5` for the Rust client and the module runs as part of the `openframe-client` service.

Source implementation: [report.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/os_updates/report.rs)

## Responsibilities

The module has one public operation:

- `report(inventory, manageability) -> MachineOsUpdatesMessage` builds a complete machine OS-update report.

Its responsibilities are to:

1. Identify the report as a Windows report and copy the inventory timestamp.
2. Extract architecture, product name, display version, and OS build information when system facts are readable.
3. Copy the platform-level manageability decision.
4. Produce update state only when the machine is manageable and system facts are available.
5. Classify the last successful update scan as fresh, aging, stale, or unknown.
6. Convert applicable Windows updates to transport-level update items.
7. Include recent update history and identify the most recent successful OS installation.
8. Preserve Windows-specific management, security, and update-service facts in the report.

The module does not perform Windows Update scans, decide whether a device should be managed, install patches, or publish messages. Those concerns belong to inventory collection, manageability evaluation, and the surrounding publisher or run-manager services.

## Architecture Overview

```mermaid
flowchart LR
    Inventory["Windows Inventory"] --> Report["report()"]
    Manageability["Manageability Decision"] --> Report
    Report --> Message["Machine OS Updates Message"]
    Message --> Publisher["OS Updates Report Publisher"]
    Publisher --> Transport["Client Message Transport"]
    Inventory --> Collector["Windows Inventory Reader"]
    Collector --> Windows["Windows Update and System APIs"]
```

The module sits between platform-specific Windows inventory collection and the client’s reporting pipeline. `WindowsInventory` contains raw or partially readable readings; `report` turns those readings into stable message fields and explicit uncertainty states. The publisher and run manager are adjacent services in the same client library and are responsible for scheduling and delivery rather than report interpretation.

## Input Model

### Windows Inventory

The report accepts a `WindowsInventory` value containing:

- `read_at`: timestamp used as `reported_at` and as the reference point for age calculations.
- `system`: system facts such as architecture, OS name, display version, release ID, build, edition, installation type, product type, and domain or cluster indicators.
- `applicable`: the result of the Windows Update applicability search.
- `last_scan`: timestamps for the most recent successful search.
- `history`: Windows Update history entries.
- `reboot_pending`: whether Windows reports that a reboot is pending.
- `management`: management signals such as domain membership and update-service state.
- `defender`: optional Microsoft Defender facts.
- Other inventory signals, including BitLocker and write-filter readings, which are collected by the inventory model but are not directly emitted by this report implementation.

Each major reading can be successful or unreadable. The report deliberately retains that distinction through optional fields and confidence values instead of treating a failed read as an empty, healthy result.

### Manageability

The second input is `Manageability`:

- `Manageable` permits creation of detailed update state when system facts are available.
- `NotManageable` carries one or more reasons and causes the report to omit detailed update state.

The manageability value itself is always copied into the output. This allows consumers to distinguish “no update state because the device is not manageable” from a manageable device whose update readings are incomplete.

## Output Model

`MachineOsUpdatesMessage` contains:

| Field | Meaning |
| --- | --- |
| `reported_at` | Inventory read timestamp. |
| `platform` | Always Windows for this implementation. |
| `architecture` | Native architecture when system facts are readable. |
| `os_version` | OS family number plus display version or release ID when available. |
| `os_build` | Current build, optionally suffixed with the UBR revision. |
| `os_product_name` | Windows product name when available. |
| `os_update_authorization` | Always `NotRequired` in this report. |
| `manageability` | The supplied manageability decision. |
| `state` | Detailed update state, present only for manageable devices with readable system facts. |

The detailed state includes scan status, patch status, reboot status, update confidence, applicable update items, the last qualifying OS installation, and Windows-specific details.

## Report Construction Flow

```mermaid
flowchart TD
    Start["Receive inventory and manageability"] --> Metadata["Build platform and OS metadata"]
    Metadata --> Eligible{"Manageable and system facts readable?"}
    Eligible -->|"No"| NoState["Leave detailed state absent"]
    Eligible -->|"Yes"| Scan["Classify scan age"]
    Scan --> Confidence["Classify update-list confidence"]
    Confidence --> Applicable["Filter applicable updates"]
    Applicable --> Patch["Determine patch state"]
    Patch --> History["Build recent history and last OS install"]
    History --> Details["Attach Windows details"]
    NoState --> Output["Return Machine OS Updates Message"]
    Details --> Output
```

## OS Metadata Derivation

### OS Version

The report prefers `display_version` and falls back to `release_id`. It then searches the OS product name for the first whitespace-delimited numeric word, treating that word as the Windows family. When a family is found, the resulting value is formatted as `family version`; otherwise, the raw version is used.

For example, a product name containing a numeric family and a display version produces a combined value such as `10 22H2`. If neither display version nor release ID is available, `os_version` is absent.

### OS Build

The base build comes from `current_build`. When a UBR value exists, the report appends it using a dot, producing a value equivalent to `current_build.ubr`. Without UBR, the current build is returned unchanged.

## Scan And Patch Classification

### Scan State

The report compares `last_scan_at` with `inventory.read_at`:

| Condition | `ScanState` |
| --- | --- |
| No successful scan, or scan time is in the future | `Unknown` |
| Age up to 48 hours | `Fresh` |
| Age greater than 48 hours and up to 7 days | `Aging` |
| Age greater than 7 days | `Stale` |

The future-timestamp check prevents a clock discrepancy from being interpreted as a fresh scan.

### Update-List Confidence

Confidence is derived independently from scan age:

- `Unreadable` when the applicable-update reading failed.
- `Confirmed` when the reading succeeded, its search succeeded, and a successful scan timestamp exists.
- `Unconfirmed` for all other readable applicable-update results.

Applicable update definitions are excluded before update items are created. The implementation uses the update model’s definition predicate, so definition updates do not appear as ordinary patches.

### Patch State

The report marks a machine as `UpdatesAvailable` when the applicable list is confirmed and contains at least one update that is not:

- a driver update,
- browse-only, or
- an OS upgrade.

When the list is confirmed, contains no such update, and the scan is fresh or aging, the patch state is `UpToDate`. Every other combination produces `Unknown`. In particular, stale scans do not support an `UpToDate` conclusion, and an unreadable or unconfirmed list cannot establish patch compliance.

```mermaid
stateDiagram-v2
    [*] --> Unknown
    Unknown --> UpdatesAvailable: confirmed list has applicable patch
    Unknown --> UpToDate: confirmed empty patch set and fresh or aging scan
    Unknown --> Unknown: unreadable, unconfirmed, stale, or missing facts
    UpdatesAvailable --> [*]
    UpToDate --> [*]
```

## Update Item Mapping

Every retained Windows update becomes an `UpdateItem` with an identifier composed of the Windows update ID and revision, formatted as `update_id:revision`.

The display title is copied to `display_name`. Windows-specific details include:

- KB article identifiers
- MSRC severity and CVE identifiers
- categories and publication timestamp
- maximum download size and download status
- reboot behavior and reboot requirement
- browse-only status and update type
- exclusive-install requirement
- whether user input can be requested
- EULA acceptance and website auto-selection flags
- uninstallability

This mapping keeps platform-specific fields grouped under `windows` while retaining enough information for consumers to explain why an update is available and what installation constraints may apply.

## History And Installation Reporting

### Recent History

The report reads the update history when available and retains completed entries from the 30-day window ending at `inventory.read_at`. Entries without a date, operation, or result are discarded as incomplete. Each retained entry includes its update ID, revision, title, installation time, operation, result code, and HRESULT.

### Last OS Installation

The report separately identifies the most recent successful history entry that:

1. represents an install operation,
2. has a succeeded result,
3. contains `KB` in its title, and
4. is not a Defender platform update or a malicious software removal tool update.

The resulting `LastOsInstall` contains the update identifier, display name, and installation timestamp. This is intended to represent the latest qualifying operating-system patch rather than security-definition or malware-removal maintenance.

## Windows Details

For manageable devices, the report includes:

- edition ID
- display version
- installation type
- product type
- domain-joined status when the management signal is readable
- domain-controller status
- cluster-node status
- Defender facts when readable
- Windows Update service information when readable
- the filtered recent history

Unreadable nested readings remain absent rather than being converted into affirmative values. The report therefore supports conservative downstream decisions and clear UI explanations.

## Runtime Interaction

```mermaid
sequenceDiagram
    participant Runner as OS Updates Report Run Manager
    participant Reader as Windows Inventory Reader
    participant Reporter as Report Function
    participant Publisher as OS Updates Report Publisher
    participant Bus as Client Message Transport
    Runner->>Reader: Collect inventory
    Reader-->>Runner: Windows inventory and manageability
    Runner->>Reporter: Build report
    Reporter-->>Runner: Machine OS updates message
    Runner->>Publisher: Publish message
    Publisher->>Bus: Send serialized report
```

The report function is synchronous and deterministic for a given inventory and manageability value. Scheduling, retries, connection management, and transport acknowledgment are outside this module.

## Failure And Uncertainty Semantics

The module favors explicit uncertainty:

- Missing system facts prevent detailed state construction.
- A non-manageable device receives metadata and manageability information but no detailed update state.
- Failed applicable-update reads produce `Unreadable` confidence.
- Missing or future scan timestamps produce `Unknown` scan state.
- Stale scans cannot establish that a device is up to date.
- Incomplete history entries are ignored.
- Missing optional Windows signals are represented as absent values.

These rules avoid reporting false patch compliance when the client cannot verify the underlying Windows state.

## Related Runtime Components

The module is part of the `openframe-client` OS-update reporting path. The adjacent runtime components named in the module tree have these roles:

- The OS updates message model defines `MachineOsUpdatesMessage`, `UpdateState`, update items, scan states, and Windows detail structures.
- The Windows inventory reader supplies `WindowsInventory` from platform-specific Windows data.
- The OS updates report publisher owns delivery of the resulting message.
- The OS updates report run manager schedules report generation and invokes the publisher.

Their implementation source is maintained in the OpenFrame OSS Library alongside this report module; this document intentionally describes only the report transformation and not their internal scheduling or transport behavior.

## Operational Considerations

When diagnosing an unexpected report:

1. Check `reported_at` and `last_scan_at` to validate clock and scan freshness.
2. Check `updates.confidence` before interpreting `patch_state`.
3. Check whether the machine was marked manageable.
4. Inspect filtered update items and their Windows-specific metadata.
5. Compare recent history with `last_os_install` to distinguish a recent OS patch from Defender or malware-removal updates.
6. Treat `Unknown`, `Unreadable`, and absent fields as information about collection limitations, not as evidence that the machine is compliant.

## Summary

Services Os Updates Report is the normalization layer for Windows patch posture in the OpenFrame client. It combines system identity, scan freshness, conservative patch classification, applicable update metadata, recent history, and manageability into one transport-ready message. Its central design property is evidence preservation: only a confirmed and sufficiently recent inventory can produce a positive `UpToDate` result, while incomplete or stale evidence remains explicitly uncertain.
