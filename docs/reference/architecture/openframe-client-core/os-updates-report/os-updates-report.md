# Os Updates Report

## Overview

The Os Updates Report module transforms a Windows update inventory into a stable, machine-level report for the OpenFrame client. Its single public operation, `report`, is implemented by the OpenFrame OSS Library and executed by the tenant's `openframe-client` runtime.

The module does not scan Windows directly. It consumes a previously collected `WindowsInventory` and a `Manageability` decision, then produces a `MachineOsUpdatesMessage` containing operating-system identity, scan freshness, patch state, applicable updates, reboot status, recent installation history, and Windows-specific details.

Source implementation: [OpenFrame OSS Library `report.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/os_updates/report.rs).

## Responsibilities

The Os Updates Report module is responsible for:

- Constructing the platform envelope for Windows machines.
- Normalizing operating-system version and build values.
- Deriving scan freshness from the last successful update search.
- Determining whether the machine is up to date, has updates available, or has an unknown patch state.
- Filtering definition-only updates from the reported applicable-update list.
- Converting Windows update records into transport-oriented update items.
- Restricting update history to a 30-day reporting window.
- Identifying the most recent successful operating-system installation while excluding Defender and Malicious Software Removal Tool updates.
- Suppressing detailed patch state when Windows is not manageable or system facts are unavailable.

It intentionally does not perform inventory collection, manage updates, install patches, or publish messages. Those responsibilities belong to the Windows inventory reader and the surrounding reporting services.

## Position In the Client Architecture

The module sits between platform-specific Windows inventory collection and the client reporting pipeline. The inventory reader gathers Windows Update Agent, registry, CIM, and system facts. The report function converts those facts into the service message model. A publisher and run manager then handle delivery and scheduling.

```mermaid
flowchart LR
    Reader["Windows Inventory Reader"] --> Inventory["WindowsInventory"]
    Inventory --> Report["Os Updates Report"]
    Manageability["Manageability Decision"] --> Report
    Report --> Message["MachineOsUpdatesMessage"]
    Message --> Publisher["Os Updates Report Publisher"]
    Publisher --> Nats["NATS Message Publisher"]
    RunManager["Os Updates Report Run Manager"] --> Publisher
```

The implementation is supplied by the `openframe_agent_lib` artifact from the OpenFrame OSS Library. In this tenant, that library is consumed at version `v0.0.5` for the Rust client artifact. The report code therefore runs as part of the client service rather than as a standalone tenant process.

## Core Components

### Report Function

`report(inventory, manageability) -> MachineOsUpdatesMessage` is the module's public entry point.

It performs the following top-level work:

1. Reads system facts if they are available.
2. Sets the report timestamp to `inventory.read_at`.
3. Sets the platform to Windows.
4. Copies architecture, operating-system version, build, and product name when available.
5. Copies the manageability decision.
6. Sets update authorization to `NotRequired`.
7. Builds detailed update state only when the machine is manageable and system facts are present.

For a non-manageable machine, or a machine without readable system facts, the message still carries its platform-level identity where possible, but its detailed `state` is `None`.

### Windows Inventory Input

`WindowsInventory` is the snapshot consumed by the report. It contains:

- `read_at` and `read_duration_ms` for collection timing.
- System facts such as architecture, product name, release identifiers, build, edition, and installation type.
- Applicable updates and update-search status.
- Last-search timestamps.
- Update history.
- Reboot signals and the derived `reboot_pending` value.
- Management signals such as domain membership, MDM enrollment, policy values, service configuration, and update services.
- Defender, BitLocker, and write-filter facts.

The report uses the system, applicable-update, last-scan, history, management, defender, and reboot portions of the snapshot. BitLocker, write-filter, collection duration, and raw reboot signals are collected in the inventory but are not emitted directly by this function's report model.

### Manageability Input

`Manageability` is either `Manageable` or `NotManageable` with one or more reasons. It acts as a reporting gate. Manageability is always copied into the output, but detailed update state is generated only for a manageable machine with readable system facts.

## Output Model

The output is `MachineOsUpdatesMessage`:

| Field | Meaning |
| --- | --- |
| `reported_at` | UTC timestamp at which the inventory was read. |
| `platform` | Always Windows for this implementation. |
| `architecture` | Native architecture when system facts provide it. |
| `os_version` | Version assembled from the OS family and display version or release ID. |
| `os_build` | Current build, optionally extended with the UBR revision. |
| `os_product_name` | Product name when available. |
| `os_update_authorization` | Always `NotRequired` in this report. |
| `manageability` | The supplied Windows manageability decision. |
| `state` | Detailed update state for manageable machines with readable system facts. |

The detailed `UpdateState` contains:

- `reboot_pending`: the derived pending-reboot status.
- `patch_state`: `UpdatesAvailable`, `UpToDate`, or `Unknown`.
- `scan_state`: `Fresh`, `Aging`, `Stale`, or `Unknown`.
- `last_scan_at`: the last successful update-search timestamp, if available.
- `updates`: update list plus confidence metadata.
- `last_os_install`: the latest qualifying successful OS installation.
- `windows`: Windows-specific identity, management, Defender, service, and history data.

## Processing Flow

```mermaid
flowchart TD
    Start["Inventory Snapshot"] --> Facts["Read System Facts"]
    Facts --> Envelope["Build Windows Message Envelope"]
    Envelope --> Gate{"Manageable And System Facts Present?"}
    Gate -->|"No"| Minimal["Return Identity And Manageability"]
    Gate -->|"Yes"| Scan["Classify Scan Freshness"]
    Scan --> Confidence["Determine Update List Confidence"]
    Confidence --> Applicable["Filter Definition Updates"]
    Applicable --> Patch["Derive Patch State"]
    Patch --> History["Build Recent History And Last OS Install"]
    History --> Details["Attach Windows Details"]
    Details --> Complete["Return Detailed MachineOsUpdatesMessage"]
    Minimal --> Complete
```

## Operating-System Normalization

### Version

The report prefers `display_version` and falls back to `release_id`. It then searches the operating-system name for the first numeric token, which is treated as the OS family. When a family is found, the result is formatted as `family version`; otherwise, the raw version is returned.

This allows reports to preserve a useful distinction such as a Windows family number plus its display version while remaining tolerant of incomplete system metadata.

### Build

The base build comes from `current_build`. When the Update Build Revision, or UBR, is present, the report appends it as `current_build.ubr`. If no UBR is available, the base build is returned unchanged.

## Scan Freshness

Scan state is calculated from the difference between `inventory.read_at` and the last successful search timestamp:

| Condition | Scan State |
| --- | --- |
| No timestamp, or timestamp is in the future | `Unknown` |
| Age up to 48 hours | `Fresh` |
| More than 48 hours and up to 7 days | `Aging` |
| More than 7 days | `Stale` |

The future-timestamp check prevents a clock anomaly from being presented as a fresh scan.

## Update Confidence And Patch State

The applicable-update reading produces one of three confidence levels:

- `Unreadable`: the applicable-update data could not be read.
- `Confirmed`: the update search succeeded and a last successful search timestamp exists.
- `Unconfirmed`: update data was read, but the search result cannot be confirmed.

Before reporting updates, definition-only records are removed. The remaining records are considered to place the machine behind when at least one record:

- Is not a driver update.
- Is not browse-only.
- Is not an operating-system upgrade.

Patch state is then derived as follows:

| Confidence | Behind | Scan State | Patch State |
| --- | --- | --- | --- |
| Confirmed | Yes | Any | `UpdatesAvailable` |
| Confirmed | No | Fresh or Aging | `UpToDate` |
| Any other combination | Any | Any | `Unknown` |

A stale scan cannot establish that a machine is current. Consequently, a confirmed list with no qualifying updates is reported as `Unknown` when the scan is stale.

## Update Item Mapping

Each applicable Windows update becomes an `UpdateItem` with a stable identifier formed as:

```text
update_id:revision
```

The display name is copied from the update title. Windows-specific details are preserved, including:

- KB article identifiers.
- MSRC severity and CVE identifiers.
- Categories and publication timestamp.
- Maximum download size and download status.
- Reboot behavior and reboot requirement.
- Browse-only status and update type.
- Exclusive-install requirement.
- Whether user input can be requested.
- EULA acceptance and automatic website selection.
- Uninstallability.

This mapping keeps platform-specific update semantics available to consumers without exposing the internal Windows inventory structure.

## History And Last Operating-System Installation

### Recent History

The report considers only history entries newer than `reported_at - 30 days`. Entries without a date, operation, or result are discarded because they cannot be represented as complete `HistoryEntry` values.

The resulting entries retain the update identifier, revision, title, installation date, operation, result code, and HRESULT.

### Last Operating-System Installation

The report searches all readable history entries and selects the most recent entry that satisfies all of these conditions:

- The operation is an install.
- The result is successful.
- The title contains `KB`.
- The title is not a Defender platform update.
- The title is not a Malicious Software Removal Tool update.

The selected entry is returned as `LastOsInstall`. This is intentionally narrower than general update history so security-tool maintenance does not appear to be an operating-system installation.

## Component Interaction

```mermaid
sequenceDiagram
    participant Reader as Windows Inventory Reader
    participant Gate as Manageability Evaluator
    participant Report as Os Updates Report
    participant Publisher as Os Updates Report Publisher
    participant Bus as NATS Message Publisher
    Reader->>Report: Provide WindowsInventory
    Gate->>Report: Provide Manageability
    Report->>Report: Normalize OS identity
    Report->>Report: Classify scan and patch state
    Report->>Report: Map updates and history
    Report-->>Publisher: Return MachineOsUpdatesMessage
    Publisher->>Bus: Publish report message
```

The report itself is synchronous and side-effect free: it reads its inputs, constructs a value, and returns it. Scheduling and transport are outside the function boundary.

## Failure And Degraded Modes

The module uses explicit degraded output rather than failing the entire report for every missing subsection:

- Missing system facts produce absent identity fields and prevent detailed state generation.
- Unreadable applicable updates produce `Unreadable` confidence and an unknown patch state.
- Missing scan dates produce `Unknown` scan state.
- Unreadable history removes recent history and last-install data.
- Incomplete history entries are omitted individually.
- A non-manageable machine receives no detailed update state, even if some inventory data exists.

This behavior lets the client continue reporting machine identity and manageability while clearly signaling that patch conclusions are unavailable.

## Dependencies And Boundaries

The module depends on the following library-level concepts:

- Windows inventory structures from `platform::os_updates::windows`.
- Report message structures from `services::os_updates::message`.
- Chrono UTC timestamps and durations for freshness and history windows.
- Windows update classification helpers such as definition, driver, and upgrade detection.

The surrounding runtime supplies:

- `read_inventory` to collect Windows state.
- `OsUpdatesReportRunManager` to initiate report runs.
- `OsUpdatesReportPublisher` to deliver the resulting message.
- `NatsMessagePublisher` and agent configuration to handle transport.

The report does not depend on a database, does not mutate Windows Update state, and does not install or remove updates.

## Constants And Policy Windows

The implementation centralizes three time windows:

| Constant | Value | Purpose |
| --- | --- | --- |
| `FRESH_SCAN` | 48 hours | Upper bound for a fresh scan. |
| `AGING_SCAN` | 7 days | Upper bound for an aging scan. |
| `HISTORY_WINDOW` | 30 days | Retention window for emitted update history. |

Changes to these constants alter fleet-wide patch-state interpretation and history volume, so they should be treated as reporting-policy changes rather than ordinary implementation details.

## Testing Considerations

The source module includes a dedicated test module through `report_tests.rs`. Tests should cover at least:

- OS version preference for display version and fallback to release ID.
- Build formatting with and without UBR.
- Fresh, aging, stale, unknown, and future-dated scans.
- Confirmed, unconfirmed, and unreadable applicable-update lists.
- Driver, browse-only, definition, and upgrade filtering.
- Patch-state transitions for each confidence and scan-state combination.
- Stable update identifiers containing revision numbers.
- Thirty-day history boundaries and incomplete history entries.
- Exclusion of Defender and Malicious Software Removal Tool entries from `last_os_install`.
- Suppression of detailed state for non-manageable systems.

## Maintenance Guidance

When extending the report:

1. Preserve the separation between inventory collection, report derivation, and message publication.
2. Add new output fields to the message model before mapping them here.
3. Keep missing or unreadable Windows data explicit through optional fields, confidence, or unknown states.
4. Revisit the patch-state truth table when adding new update classifications.
5. Update tests whenever freshness thresholds, filtering rules, or history selection criteria change.
6. Keep platform-specific interpretation in the Windows inventory and model modules where possible, and keep this module focused on report composition.

## Summary

Os Updates Report is the normalization boundary for Windows patch posture in the OpenFrame client. It converts a rich, partially readable Windows inventory into a transport-ready report with conservative status semantics: only a confirmed and sufficiently recent scan can establish that a device is up to date, while unsupported, stale, or unreadable conditions remain visible as unknown rather than being treated as healthy.
