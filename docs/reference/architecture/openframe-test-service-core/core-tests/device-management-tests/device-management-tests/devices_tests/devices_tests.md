# Devices Tests

## Purpose

The Devices Tests class validates device discovery, filtering, integrated inventory, mutation, and deletion behavior. It uses `DeviceApi` and DTOs such as `Machine`, `DeviceFilters`, `FleetHost`, and `MeshDevice`.

Source: [DevicesTest.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/DevicesTest.java)

## Read and Integration Coverage

The read scenarios verify that:

- Device filter metadata includes status, operating-system, and organization choices with labels, values, and counts.
- A device lookup returns identity, agent, lifecycle, organization, operating-system, tool-connection, and installed-agent fields.
- Fleet-linked devices expose hardware, users, software, and optional vulnerability details.
- MeshCentral-linked devices expose node identity and recent connection information.
- Hostname search returns the requested hostname.
- OS filtering returns only devices of the requested OS.
- Tag filtering returns devices that actually carry the requested key and value, including the seeded `purpose:auto_test` device.

The Fleet and Mesh cases first select a device, then resolve its external identifier from the device record. This checks the relationship between OpenFrame's device document and the integrated tool's inventory API.

## Mutation and Deletion Coverage

The nickname scenario changes a selected device to a unique `E2E-...` value, verifies the mutation and persistence, clears the nickname with `null`, and restores the original value in a `finally` block.

The dashboard deletion scenario is tagged `archive` because it is destructive. It:

1. Selects an online or offline device within the pipeline organization.
2. Verifies organization scope before sending the uninstall request.
3. Calls the force-uninstall operation.
4. Accepts the immediate `PENDING_DELETION` or `DELETED` state.
5. Polls until the client deregisters and the device becomes `DELETED`.
6. Verifies that the device is no longer listed.

```mermaid
stateDiagram-v2
    [*] --> OnlineOrOffline
    OnlineOrOffline --> PendingDeletion: force uninstall
    PendingDeletion --> Deleted: client deregisters
    Deleted --> [*]
```

## Safety Boundaries

The deletion test does not treat a read filter as sufficient protection. It additionally compares the selected device's organization with `PipelineContext` when an organization is available. The operation is isolated from ordinary feature and read tests so a test selection can exclude it.

The suite uses seeded identifiers only for assertions that require a known fixture: `vm115982` for the tag fixture and the Windows log fixture elsewhere in the module. Other selected devices come from API queries and are restored after mutation where applicable.

## Main Collaborators

```mermaid
flowchart LR
    Test["Devices Test"] --> DeviceApi["DeviceApi"]
    DeviceApi --> DeviceService["Device GraphQL operations"]
    DeviceApi --> FleetService["Fleet inventory"]
    DeviceApi --> MeshService["MeshCentral inventory"]
    Test --> Wait["FleetWait polling"]
    Test --> Context["PipelineContext organization scope"]
```

