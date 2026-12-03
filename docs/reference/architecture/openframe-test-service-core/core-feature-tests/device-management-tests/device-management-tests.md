# Device Management Tests

## Purpose

The Device Management Tests module is an end-to-end JUnit 5 test group for device inventory, device telemetry, device lifecycle cleanup, device logs, and device tag definitions. It runs as part of the `openframe-test` service in OpenFrame OSS Tenant, while the test classes are supplied by the pinned `com.openframe.oss:openframe-test-service-core` library.

The module validates behavior through the test API clients rather than through implementation details. Its coverage includes GraphQL reads and mutations, validation errors, cursor pagination, tenant and organization scoping, external Fleet MDM and MeshCentral data, asynchronous client deletion, and cleanup of state created by a test run.

## Ownership And Source

The four core components are implemented in OpenFrame OSS Library at version `7.0.11`:

- [DeviceLogsTest](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/DeviceLogsTest.java)
- [DevicesTest](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/DevicesTest.java)
- [StaleDeviceCleanupTest](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/StaleDeviceCleanupTest.java)
- [TagsTest](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/TagsTest.java)

The tests extend `BaseTest` and use shared clients and fixtures such as `DeviceApi`, `DeviceLogApi`, `TagApi`, `DeviceGenerator`, `FleetWait`, `MachineConfig`, `PipelineContext`, and `RunId`. Those helpers are not reimplemented here; they provide the authenticated API boundary, fixture selection, run-specific identifiers, and polling behavior used by this module.

## Architecture Overview

The module is organized around four complementary test responsibilities. Read-only inventory and integration checks establish the device contract. Log tests validate tenant and device telemetry behavior. Lifecycle tests remove stale or explicitly deleted device records without hard-deleting data. Tag tests create, edit, query, and remove a run-scoped device tag.

```mermaid
flowchart TD
    Runner["OpenFrame Test Service"] --> Suite["Device Management Tests"]
    Suite --> Inventory["Device Inventory and Integrations"]
    Suite --> Logs["Device Logs"]
    Suite --> Cleanup["Stale Device Cleanup"]
    Suite --> Tags["Device Tag Definitions"]
    Inventory --> DeviceApi["DeviceApi"]
    Logs --> DeviceLogApi["DeviceLogApi"]
    Cleanup --> DeviceApi
    Tags --> TagApi["TagApi"]
    DeviceApi --> GraphQL["GraphQL API"]
    DeviceLogApi --> GraphQL
    TagApi --> GraphQL
    GraphQL --> Tenant["Tenant Device Data"]
    DeviceApi --> Fleet["Fleet MDM"]
    DeviceApi --> Mesh["MeshCentral"]
```

## Test Execution Model

Most cases are independent reads and are tagged for selective execution. `DevicesTest` uses `feature`, `saas`, and `read` tags for inventory checks. `DeviceLogsTest` uses `feature`, `saas`, and `device-logs`, with the single-device case additionally requiring `needs-device`. `TagsTest` uses ordered tests because later cases verify the tag created by the first case. `StaleDeviceCleanupTest` is tagged `oss` and `stale-devices` because it changes device status and is intended to run after the current run's installation.

The module uses assumptions when an environment does not contain a required fixture. This distinguishes an unavailable optional device or log window from a failed API contract. In contrast, malformed arguments, incorrect filtering, missing required fields, and invalid state transitions are asserted as failures.

## Device Inventory And Integrations

`DevicesTest` verifies the device-facing contract exposed through `DeviceApi`:

- Device filter metadata contains statuses, operating-system types, organization IDs, labels, values, counts, and a nonzero filtered count.
- A selected device can be fetched by machine ID and exposes identity, agent, status, timestamps, operating-system, organization, tool connections, and installed-agent information.
- Tool integrations include both `MESHCENTRAL` and `FLEET_MDM` connections.
- Fleet information contains hardware, users, software, and, when present, vulnerability details such as CVE, link, creation time, and software name.
- MeshCentral information contains node identity, a positive last-connect timestamp, and a connection address.
- Hostname search returns the requested hostname, operating-system filtering returns only the requested operating system, and tag filtering returns only devices carrying the requested key and value.

The destructive dashboard deletion case is archived rather than part of the normal feature/read path. It calls force uninstall for a pipeline-scoped online or offline device, expects `PENDING_DELETION` or `DELETED` immediately, polls until `DELETED`, and confirms that the device is no longer listed. The test protects shared tenants by checking the pipeline organization before issuing the mutation.

The nickname case is a reversible mutation test. It writes a run-specific nickname, verifies the mutation response and persisted value, clears it with `null`, and restores the original value in a `finally` block.

## Device Log Contract

`DeviceLogsTest` validates the read-only device log view used by the device Logs tab. Its ordered cases establish a reusable tenant window in the first test, then use that window for filtering and pagination.

### Default Windows And Ordering

A tenant-wide query defaults to a 24-hour lookback and returns no more than 100 entries. A query naming a device defaults to a seven-day lookback. The assertions allow five minutes of clock skew between the runner and API service. Results are newest first by ingestion timestamp, and explicit ranges use inclusive `from` and `to` bounds.

The test pins a range for subsequent cases. If the default tenant window is empty, it widens the pinned range to the maximum 30-day range instead of silently skipping the suite. Each returned edge must have a cursor, and `startCursor` and `endCursor` must match the first and last edges.

### Filtering And Pagination

The log filter supports the four expected levels: `DEBUG`, `INFO`, `WARN`, and `ERROR`. Level selection returns only requested levels. `contains` and `excludes` are case-insensitive, while search terms are literal rather than regular expressions; for example, `.*` must match the literal characters when present.

Cursor pagination uses `first` and `after`. A second page must advertise a previous page, must not overlap the first page, and must begin with a strictly older timestamp. The test also verifies that a page does not split entries with the same timestamp.

### Validation Behavior

The suite checks that the API rejects:

- Ranges longer than 30 days.
- Inverted ranges where `from` is after `to`.
- An explicitly empty `machineIds` list, which is different from omitting the list for a tenant-wide query.
- More than 50 device IDs.
- Unknown devices with `DEVICE_NOT_FOUND`.
- More than five `contains` terms.
- Search terms longer than 256 characters.
- Cursors that were not issued by the API.

Expected validation failures carry `VALIDATION_ERROR`, while unknown devices carry `DEVICE_NOT_FOUND`. The test uses `attemptDeviceLogsErrors` so these expected GraphQL errors can be inspected without turning them into client exceptions.

## Stale Device Cleanup

`StaleDeviceCleanupTest` handles repeated enrollment of the same physical target. Pipeline runs can leave multiple rows with the same hostname, which makes an assistant or operator target ambiguous. The test obtains the configured hostname from `MachineConfig`, selects listed devices with that hostname, and retires only rows that are not `ONLINE`.

The scope is intentionally conservative:

- It acts only on the current run's configured hostname.
- It never retires an `ONLINE` row, including a second live machine that happens to share the hostname.
- It changes status through `DeviceApi.deleteDevice` rather than hard-deleting the record.
- It verifies afterward that every remaining row for the hostname is `ONLINE`.

If no target hostname is configured, the case is skipped. This makes the cleanup safe for environments where the installation pipeline did not provide a machine target.

## Device Tag Definitions

`TagsTest` validates tenant-wide device tag-definition behavior with a unique key generated from `RunId`. The ordered workflow is:

1. Create a `DEVICE` tag with a description and color.
2. Update the description and color while omitting the key, proving that an omitted key is retained.
3. List tags by entity type and verify that the tag appears under `DEVICE` but not under `SCRIPT`.
4. Query key suggestions with no prefix and with a prefix, then query value suggestions.
5. Delete the tag and verify that it disappears from both the device tag list and key suggestions.

An `AfterAll` cleanup is retained as a best-effort safeguard if an earlier ordered case fails before deletion. The generated key prevents collisions with tags created by other runs.

## Shared Data And Isolation

The module runs against tenant data that may contain devices from multiple pipeline runs and users. Its isolation strategy is therefore based on scoped selection and generated identifiers rather than assuming a clean database:

- Device mutations use pipeline organization checks where available.
- Tag mutations use a unique run-specific key.
- Log tests pin a time window and use the returned data to choose filter terms.
- Stale cleanup limits changes to the configured hostname and non-online records.
- Destructive device deletion is archived and separately tagged.
- Optional device-dependent cases use JUnit assumptions when the expected fixture is absent.

## Coverage Matrix

| Area | Main Assertions | External Boundary |
| --- | --- | --- |
| Device filters | Filter choices, labels, counts, and filtered count | Device GraphQL API |
| Device details | Identity, status, timestamps, agents, and connections | Device GraphQL API |
| Fleet information | Hardware, users, software, and vulnerabilities | Fleet MDM-backed device data |
| Mesh information | Node and connection details | MeshCentral-backed device data |
| Search and filtering | Hostname, OS, and tag predicates | Device GraphQL API |
| Device deletion | Force uninstall, asynchronous transition, and removal from listings | Device lifecycle API and enrolled client |
| Stale cleanup | Non-online duplicate retirement | Device status mutation |
| Device logs | Defaults, ordering, filters, cursors, and validation | Device log GraphQL API |
| Tags | Create, edit, list, suggest, and delete | Tag GraphQL API |

## Failure Interpretation

A failure in a read or validation case generally indicates a contract or deployment regression in the API, data projection, or backing integration. A skipped case indicates that its required fixture was not available, such as no enrolled Windows host or no log lines in the pinned window. A failure in cleanup or deletion should be treated as state-affecting: inspect the device status and tenant records before rerunning destructive tests.

The tests intentionally assert user-visible and API-visible behavior, including error codes and messages, cursor semantics, persisted mutations, and final listing state. They should therefore be updated when the public device, log, or tag contract changes, not merely when an internal helper implementation changes.

## Related Components In This Module Tree

The test classes depend on shared test infrastructure and contracts from the surrounding test-service tree, including device DTOs, test helpers, the test runner core, and the broader core feature test suite. Those components are referenced here conceptually rather than linked because no corresponding documentation files were generated in this run.
