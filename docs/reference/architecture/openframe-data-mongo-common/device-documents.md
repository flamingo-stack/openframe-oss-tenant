# Device Documents

## Overview

The Device Documents module defines the MongoDB document model for tenant-scoped managed devices. It belongs to the `com.openframe.oss:openframe-data-mongo-common` library, which this repository consumes at version `7.0.11`. The model groups a device's identity, operational status, configuration, health telemetry, compliance information, and security state into Java data objects that can be persisted or exchanged by higher-level OpenFrame services.

The module is a data-contract layer rather than an orchestration layer. It does not contain repositories, controllers, schedulers, or device-management workflows. Those responsibilities are implemented by consumers such as the device repositories and API services. The classes here provide the stable shape those consumers use when reading and writing device information.

## Module Location And Ownership

- **Logical module:** `openframe-data-mongo-common/device-documents`
- **Java package:** `com.openframe.data.document.device`
- **Owning artifact:** `com.openframe.oss:openframe-data-mongo-common`
- **Consumed version:** `7.0.11`
- **Persistence technology:** Spring Data MongoDB, for the `Device` root document
- **Primary aggregate:** `Device`

The implementation is supplied by OpenFrame OSS Library rather than defined in this repository. The source links below point to the exact library revision represented by the supplied components.

## Architecture Overview

The module uses `Device` as the aggregate root. Scalar identity and lifecycle fields live directly on that document, while configuration and health are embedded value objects. Health contains operational alerts, and configuration contains security settings. Compliance and security state enums are part of the same device-domain vocabulary, although the supplied `Device` class does not embed them directly.

```mermaid
flowchart TD
    Consumer["OpenFrame Services"] --> Root["Device MongoDB Document"]
    Root --> Identity["Identity And Lifecycle Fields"]
    Root --> Configuration["DeviceConfiguration"]
    Root --> Health["DeviceHealth"]
    Configuration --> SecuritySettings["SecuritySettings"]
    Health --> Alert["Alert"]
    ComplianceRequirement["ComplianceRequirement"] --> ComplianceState["ComplianceState"]
    SecurityAlert["SecurityAlert"] --> SecurityState["SecurityState"]
    Root --> MongoDB["MongoDB devices Collection"]
```

## Aggregate Root: Device

`Device` is annotated with Spring Data's `@Document(collection = "devices")`, so instances map to the MongoDB `devices` collection. Its `id` field is the MongoDB identifier, and `tenantId` is indexed for tenant-aware lookup. The class implements `TenantScoped`, establishing that the document participates in the platform's tenant isolation contract.

The class provides Lombok-generated data methods, a builder, a no-argument constructor, and an all-argument constructor. This supports both persistence frameworks and convenient construction in service code.

| Field | Type | Role |
| --- | --- | --- |
| `id` | `String` | MongoDB document identifier, mapped with `@Id` |
| `tenantId` | `String` | Tenant boundary and indexed lookup key |
| `machineId` | `String` | Link to the corresponding machine entity |
| `serialNumber` | `String` | Hardware or inventory identifier |
| `model` | `String` | Device model description |
| `osVersion` | `String` | Reported operating-system version |
| `status` | `String` | Lifecycle state such as `ACTIVE`, `OFFLINE`, or `MAINTENANCE` |
| `type` | `DeviceType` | Device category, such as desktop, laptop, or server |
| `lastCheckin` | `Instant` | Most recent device check-in timestamp |
| `configuration` | `DeviceConfiguration` | Embedded settings and installed software |
| `health` | `DeviceHealth` | Embedded resource and alert telemetry |

The status values are documented as comments in the source, not enforced by an enum in the supplied class. Consumers should therefore preserve the established values and validate external input before writing it.

Source: [Device.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-common/src/main/java/com/openframe/data/document/device/Device.java)

## Configuration Model

`DeviceConfiguration` is an embedded value object containing the device's configurable and installed-software state.

| Field | Type | Description |
| --- | --- | --- |
| `settings` | `Map<String, String>` | General device settings represented as key-value pairs |
| `installedSoftware` | `List<String>` | Software identifiers or names currently installed |
| `networkConfig` | `Map<String, String>` | Network-related configuration values |
| `security` | `SecuritySettings` | Embedded security controls and policy values |

The maps are intentionally open-ended. This allows platform integrations to carry settings that vary by operating system or device type without changing the document class. A consumer should define key conventions and avoid putting secrets into these maps unless the persistence and masking policies explicitly allow it.

Source: [DeviceConfiguration.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-common/src/main/java/com/openframe/data/document/device/DeviceConfiguration.java)

### Security Settings

`SecuritySettings` captures the security posture reported by a device:

- `firewallEnabled` indicates whether the firewall is enabled.
- `antivirusEnabled` indicates whether antivirus protection is enabled.
- `encryptionStatus` records the reported encryption state.
- `lastSecurityScan` records the latest scan value as a string.
- `securityPolicies` stores policy names and values.

The class does not normalize `encryptionStatus` or `lastSecurityScan` into enums or temporal types. Any normalization, interpretation, or validation belongs to the consuming service.

Source: [SecuritySettings.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-common/src/main/java/com/openframe/data/document/device/SecuritySettings.java)

## Health And Alert Model

`DeviceHealth` is embedded in `Device` and represents a point-in-time operational snapshot:

- `cpuUsage`, `memoryUsage`, and `diskUsage` are numeric utilization values.
- `activeProcesses` lists processes observed during collection.
- `alerts` contains operational `Alert` objects.

`Alert` contains an `id`, a severity string, a message, an `Instant` timestamp, and a `resolved` flag. The source documents the severity vocabulary as `HIGH`, `MEDIUM`, and `LOW`. Resolution is represented as a boolean; there is no resolution timestamp or resolution explanation on this class.

```mermaid
flowchart LR
    Device["Device"] --> Health["DeviceHealth"]
    Health --> Utilization["CPU Memory Disk Usage"]
    Health --> Processes["Active Processes"]
    Health --> Alerts["Alert List"]
    Alerts --> Severity["Severity Message Timestamp"]
    Alerts --> Resolution["Resolved Flag"]
```

Sources: [DeviceHealth.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-common/src/main/java/com/openframe/data/document/device/DeviceHealth.java) and [Alert.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-common/src/main/java/com/openframe/data/document/device/Alert.java)

## Compliance Model

`ComplianceRequirement` describes an individual control check against a named standard. It contains:

- `standard`, such as `NIST` or `ISO27001`
- `control`, identifying the checked control
- `compliant`, indicating the result
- `details`, containing explanatory information
- `lastCheck`, recording when the check was performed

`ComplianceState` provides the broader state vocabulary: `COMPLIANT`, `NON_COMPLIANT`, `IN_REMEDIATION`, and `UNKNOWN`. The requirement object and state enum are separate so a consumer can retain detailed control results while also presenting an aggregate state.

Sources: [ComplianceRequirement.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-common/src/main/java/com/openframe/data/document/device/ComplianceRequirement.java) and [ComplianceState.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-common/src/main/java/com/openframe/data/document/device/ComplianceState.java)

## Security Alert Model

`SecurityAlert` represents a security-specific finding. It records the finding's identity, severity, description, detection time, resolution state, resolution time, and resolution text. Compared with `Alert`, it supports a fuller remediation history through `resolvedAt` and `resolution`.

`SecurityState` provides the high-level security vocabulary: `COMPLIANT`, `NON_COMPLIANT`, and `UNKNOWN`.

Sources: [SecurityAlert.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-common/src/main/java/com/openframe/data/document/device/SecurityAlert.java) and [SecurityState.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-common/src/main/java/com/openframe/data/document/device/SecurityState.java)

## Data Lifecycle

A typical device-data flow uses the module as the shared contract between collection, persistence, and presentation layers. The supplied classes do not implement this flow, but their fields support the following integration pattern:

```mermaid
sequenceDiagram
    participant Agent as Device Agent
    participant Service as Device Service
    participant Repository as Device Repository
    participant Mongo as MongoDB
    participant Api as API Consumer
    Agent->>Service: Report identity configuration and health
    Service->>Service: Map report into Device model
    Service->>Repository: Save tenant-scoped Device
    Repository->>Mongo: Upsert devices document
    Mongo-->>Repository: Persisted document
    Repository-->>Service: Device result
    Service->>Api: Return device data and derived states
```

Tenant context must be preserved when creating or updating a `Device`. Because `tenantId` is indexed and the document implements `TenantScoped`, repository and service code should include tenant filtering in reads, updates, and deletes rather than treating `id` as the only authorization boundary.

## Component Interaction And Responsibilities

| Concern | Device Documents responsibility | Consumer responsibility |
| --- | --- | --- |
| Persistence mapping | Declares the `devices` collection and document identifier | Configures MongoDB and invokes repositories |
| Tenant scope | Carries `tenantId` and implements `TenantScoped` | Applies tenant-aware query and authorization rules |
| Device identity | Defines machine, serial, model, and OS fields | Collects and validates reported identity |
| Operational state | Stores status and last check-in | Determines transitions and stale-device behavior |
| Configuration | Stores settings, software, network data, and security settings | Merges updates and protects sensitive values |
| Health | Stores utilization, processes, and alerts | Samples telemetry and derives health views |
| Compliance | Defines requirement and aggregate-state types | Runs checks and computes aggregate compliance |
| Security | Defines security settings, alerts, and state vocabulary | Performs scans, remediation, and reporting |

## Construction And Serialization Characteristics

All supplied classes use Lombok `@Data`, which provides accessors and standard object methods. `Device`, `DeviceConfiguration`, and `SecuritySettings` additionally use builder and constructor annotations appropriate for creating nested document values. The remaining classes rely on a no-argument Java construction model and generated accessors.

Temporal values in the model use `java.time.Instant` for alerts, compliance checks, device check-ins, and security detection or resolution times. Consumers should serialize these values using the application's standard UTC-compatible time representation.

The model contains mutable lists and maps. When applying partial device reports, consumers should define whether nested values are replaced or merged; the data classes themselves do not provide merge semantics.

## Operational Considerations

- Treat `tenantId` as mandatory for persisted devices even though the Java field is nullable at the type level.
- Validate string vocabularies such as device status and alert severity at service boundaries.
- Keep timestamps consistent and use `Instant` values rather than local machine time.
- Avoid assuming that all optional nested objects are present. `configuration`, `health`, and their children may be absent on an incomplete first report.
- Distinguish operational alerts from security alerts. They have different fields and different resolution detail.
- Preserve unknown enum values at integration boundaries only through an explicit compatibility strategy, because Java enum deserialization can fail when an upstream producer adds a value.
- Treat `settings`, `networkConfig`, and `securityPolicies` as potentially sensitive data and apply the platform's logging and access controls.

## Summary

Device Documents provides the shared persistence vocabulary for managed devices. `Device` anchors tenant-aware MongoDB storage, while configuration, health, alert, compliance, and security classes describe the information collected around that device. The module intentionally leaves collection, validation, aggregation, authorization, and workflow behavior to higher-level OpenFrame services, allowing those services to share one consistent document shape without coupling the data model to a particular operational process.
