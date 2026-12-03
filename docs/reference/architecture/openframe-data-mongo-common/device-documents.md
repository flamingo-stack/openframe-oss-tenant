# Device Documents

## Overview

The Device Documents module defines the MongoDB document model and embedded value objects used to represent managed devices, their configuration, health, compliance, and security posture. It is part of the `openframe-data-mongo-common` artifact in OpenFrame OSS Library and is consumed by OpenFrame OSS Tenant at version `7.0.11`.

The module is a data-contract layer rather than a service layer. Its classes describe persisted state and typed status values; they do not contain repositories, controllers, scheduling, transport, or device-management workflows.

## Module Scope

The module contains ten Java components in two conceptual groups:

- **Device persistence model:** `Device` is the MongoDB document root.
- **Embedded device state:** `DeviceConfiguration`, `DeviceHealth`, `Alert`, `SecuritySettings`, `SecurityAlert`, `ComplianceRequirement`, and the `ComplianceState` and `SecurityState` enumerations.
- **Client installation classification:** `InstallationType` classifies how the OpenFrame Client is installed. It belongs to the client-configuration document namespace and is included in the module tree alongside the device documents.

All supplied implementations come from the OpenFrame OSS Library source repository. The source links below point to the exact library revision represented by the provided component code.

## Architecture Overview

The document model uses composition. `Device` owns the tenant and machine identity fields, operational metadata, and two embedded objects: `DeviceConfiguration` and `DeviceHealth`. Configuration embeds `SecuritySettings`, while health embeds a collection of `Alert` objects.

```mermaid
flowchart TD
    Device["Device MongoDB document"] --> Identity["Identity and tenancy"]
    Device --> Operations["Operational metadata"]
    Device --> Configuration["DeviceConfiguration"]
    Device --> Health["DeviceHealth"]
    Configuration --> SecuritySettings["SecuritySettings"]
    Configuration --> Software["Installed software"]
    Configuration --> Network["Network configuration"]
    Health --> Alerts["Alert collection"]
    Alerts --> Alert["Alert"]
    Device --> DeviceType["DeviceType reference"]
```

`DeviceType` is referenced by `Device` but is not one of the supplied core components. Its definition therefore belongs to another part of the library model and is not described as part of this module.

## Persistence Boundary

`Device` is annotated with Spring Data MongoDB’s `@Document(collection = "devices")`, making it the persistence root for the `devices` collection. Its `id` field is annotated with `@Id`, and `tenantId` is annotated with `@Indexed`.

The tenant index is important for tenant-scoped lookups. `Device` also implements `TenantScoped`, which establishes the model’s participation in the shared tenant-scoping contract. The contract itself is outside the supplied component set.

```mermaid
flowchart LR
    Tenant["Tenant context"] --> TenantId["Device.tenantId"]
    TenantId --> TenantIndex["MongoDB tenant index"]
    DeviceRecord["Device instance"] --> Collection["devices collection"]
    DeviceRecord --> Identifier["Device.id"]
    Identifier --> MongoId["MongoDB document identifier"]
```

### Persistence Characteristics

| Concern | Implementation | Effect |
|---|---|---|
| Collection | `@Document(collection = "devices")` | Persists device roots in the `devices` collection. |
| Identifier | `@Id private String id` | Maps the device identifier to MongoDB’s document identifier. |
| Tenant partitioning | `@Indexed private String tenantId` | Provides an indexed tenant key for scoped access. |
| Tenant contract | `implements TenantScoped` | Makes the document compatible with the shared tenant-scoped data model. |
| Embedded state | `DeviceConfiguration configuration`, `DeviceHealth health` | Stores configuration and health as nested document data. |

## Core Document Model

### Device

`Device` is the aggregate-like document root. It carries identity, inventory, lifecycle, and embedded state fields:

| Field | Type | Purpose |
|---|---|---|
| `id` | `String` | Persistent device identifier. |
| `tenantId` | `String` | Tenant ownership and query partition key. |
| `machineId` | `String` | Link to the related machine entity. |
| `serialNumber` | `String` | Hardware serial number. |
| `model` | `String` | Device model information. |
| `osVersion` | `String` | Operating-system version recorded for the device. |
| `status` | `String` | Operational status such as `ACTIVE`, `OFFLINE`, or `MAINTENANCE`. |
| `type` | `DeviceType` | Device category such as desktop, laptop, or server. |
| `lastCheckin` | `Instant` | Most recent device check-in time. |
| `configuration` | `DeviceConfiguration` | Current configuration and security settings. |
| `health` | `DeviceHealth` | Current resource-health measurements and alerts. |

The class uses Lombok `@Data`, `@Builder`, `@NoArgsConstructor`, and `@AllArgsConstructor`. These annotations provide generated accessors and utility methods, a builder, and both no-argument and full-argument construction paths. The source class does not enforce allowed values for the string fields; values such as device status and alert severity are documented conventions in the model comments rather than Java enums.

Source: [`Device.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-common/src/main/java/com/openframe/data/document/device/Device.java)

### Device Configuration

`DeviceConfiguration` is an embedded configuration object with four areas of state:

- `settings`: arbitrary string key-value settings.
- `installedSoftware`: names or identifiers of software installed on the device.
- `networkConfig`: arbitrary network-related key-value settings.
- `security`: nested `SecuritySettings` describing endpoint security controls.

It uses Lombok `@Data`, `@Builder`, `@NoArgsConstructor`, and `@AllArgsConstructor`, matching the construction and accessor conventions of the root document.

Source: [`DeviceConfiguration.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-common/src/main/java/com/openframe/data/document/device/DeviceConfiguration.java)

### Device Health

`DeviceHealth` captures point-in-time or latest-known health information:

- `cpuUsage`, `memoryUsage`, and `diskUsage` are numeric utilization values.
- `activeProcesses` lists currently active process names or identifiers.
- `alerts` contains embedded `Alert` records.

The class uses Lombok `@Data`, so callers receive generated accessors and value-oriented utility methods.

Source: [`DeviceHealth.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-common/src/main/java/com/openframe/data/document/device/DeviceHealth.java)

## Configuration and Security

### Security Settings

`SecuritySettings` is embedded within `DeviceConfiguration`. It models endpoint-control settings using:

| Field | Type | Meaning |
|---|---|---|
| `firewallEnabled` | `boolean` | Whether the firewall is enabled. |
| `antivirusEnabled` | `boolean` | Whether antivirus protection is enabled. |
| `encryptionStatus` | `String` | Recorded encryption status. |
| `lastSecurityScan` | `String` | Recorded time or representation of the latest security scan. |
| `securityPolicies` | `Map<String, String>` | Extensible security-policy key-value data. |

The class deliberately leaves encryption and scan representations as strings, allowing the consuming services or API contracts to define the accepted format.

Source: [`SecuritySettings.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-common/src/main/java/com/openframe/data/document/device/SecuritySettings.java)

### Security Alerts

`SecurityAlert` represents a security-specific alert record with a resolution trail:

- `id` identifies the alert.
- `severity` records its severity as a string.
- `description` explains the detected condition.
- `detectedAt` records detection time.
- `resolved` indicates whether remediation is complete.
- `resolvedAt` records resolution time when resolved.
- `resolution` records the resolution description.

The supplied components define this class as a standalone data object. They do not show it being embedded directly in `DeviceHealth` or `DeviceConfiguration`; consumers should therefore preserve that distinction rather than assuming a storage relationship not present in this module.

Source: [`SecurityAlert.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-common/src/main/java/com/openframe/data/document/device/SecurityAlert.java)

### Security State

`SecurityState` provides a constrained status vocabulary:

- `COMPLIANT`
- `NON_COMPLIANT`
- `UNKNOWN`

It is a status enum rather than a field on the supplied `Device` class. It can be used by higher-level security or API models that need a normalized security posture.

Source: [`SecurityState.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-common/src/main/java/com/openframe/data/document/device/SecurityState.java)

## Health and Compliance

### Alerts

`Alert` is the alert type embedded in `DeviceHealth.alerts`. It contains:

| Field | Type | Meaning |
|---|---|---|
| `id` | `String` | Alert identifier. |
| `severity` | `String` | Severity conventionally represented as `HIGH`, `MEDIUM`, or `LOW`. |
| `message` | `String` | Human-readable alert message. |
| `timestamp` | `Instant` | Time at which the alert was recorded. |
| `resolved` | `boolean` | Whether the alert has been resolved. |

Because severity is a string, the class does not prevent values outside the documented convention. Validation, normalization, and resolution workflows must be supplied by the consuming service layer.

Source: [`Alert.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-common/src/main/java/com/openframe/data/document/device/Alert.java)

### Compliance Requirements

`ComplianceRequirement` describes one control check against a named standard:

- `standard` identifies the framework, for example `NIST` or `ISO27001`.
- `control` identifies the relevant control.
- `compliant` records the result of the check.
- `details` provides explanatory data.
- `lastCheck` records when the requirement was last evaluated.

The class is a reusable data object. No collection mapping or parent relationship is declared in the supplied source.

Source: [`ComplianceRequirement.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-common/src/main/java/com/openframe/data/document/device/ComplianceRequirement.java)

### Compliance State

`ComplianceState` defines four lifecycle outcomes for compliance evaluation:

- `COMPLIANT`: the evaluated requirement or subject meets the expected policy.
- `NON_COMPLIANT`: the evaluated requirement or subject does not meet the policy.
- `IN_REMEDIATION`: corrective action is in progress.
- `UNKNOWN`: no reliable compliance state is available.

The enum supplies vocabulary only; it does not perform evaluation or transition management.

Source: [`ComplianceState.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-common/src/main/java/com/openframe/data/document/device/ComplianceState.java)

## Client Installation Classification

`InstallationType` belongs to `com.openframe.data.document.clientconfiguration` and classifies the OpenFrame Client installation form:

- `STANDARD`: standard client installation.
- `GUI_APP`: GUI application installation.
- `SERVICE`: service-oriented installation.

The enum has no behavior or metadata. It is suitable for persistence or configuration contracts that need a stable installation-mode vocabulary.

Source: [`InstallationType.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-common/src/main/java/com/openframe/data/document/clientconfiguration/InstallationType.java)

## Data Flow Through the Model

The supplied classes support a data flow from device identity to nested operational state. This is a structural view of the model, not an assertion about a particular runtime publisher or API endpoint.

```mermaid
flowchart TD
    Checkin["Device check-in or inventory input"] --> Identity["Device identity and tenant fields"]
    Identity --> Root["Device document"]
    Root --> Config["DeviceConfiguration"]
    Root --> Health["DeviceHealth"]
    Config --> Software["Installed software list"]
    Config --> Network["Network configuration map"]
    Config --> Security["SecuritySettings"]
    Health --> Usage["Resource usage"]
    Health --> Processes["Active processes"]
    Health --> DeviceAlerts["Device alerts"]
    Root --> Persist["Persisted in devices collection"]
```

## State Vocabulary

The module mixes typed enums and open string fields. This distinction is important when integrating with APIs, repositories, or event handlers.

| Domain | Typed values | Open string conventions |
|---|---|---|
| Installation mode | `STANDARD`, `GUI_APP`, `SERVICE` | None in `InstallationType`. |
| Compliance posture | `COMPLIANT`, `NON_COMPLIANT`, `IN_REMEDIATION`, `UNKNOWN` | `ComplianceRequirement.compliant` remains boolean. |
| Security posture | `COMPLIANT`, `NON_COMPLIANT`, `UNKNOWN` | `SecuritySettings.encryptionStatus` remains a string. |
| Device status | Not typed in supplied `Device` source | `ACTIVE`, `OFFLINE`, `MAINTENANCE`. |
| Device type | Referenced as `DeviceType` | Definition not supplied in this module input. |
| Alert severity | Not typed in supplied `Alert` source | `HIGH`, `MEDIUM`, `LOW`. |
| Security alert severity | Not typed in supplied `SecurityAlert` source | String-defined by consumers. |

## Integration Considerations

### Tenant Isolation

Every persisted `Device` carries `tenantId`, and that field is indexed. Repository and service integrations should include tenant scoping in reads, updates, and deletes rather than treating `id` as the only lookup boundary.

### Embedded-State Updates

Configuration and health are nested under the root document. Integrations should account for the possibility of partial updates to nested maps, lists, and objects. The model itself does not define merge semantics, conflict handling, or update timestamps for nested state.

### Time Representation

Device check-ins, alert timestamps, and compliance checks use `java.time.Instant`, which represents an absolute point in time. `SecuritySettings.lastSecurityScan` is instead a `String`; consumers should not assume it has the same precision or timezone guarantees as the `Instant` fields.

### Validation

The data classes do not declare Bean Validation annotations, constructors with validation, or normalization logic. Validation of status strings, severity values, utilization ranges, required tenant data, and security-policy formats belongs to the consuming application layer.

### Serialization

Lombok-generated accessors make the classes compatible with conventional Java bean serialization patterns. The supplied source does not declare JSON names, Mongo converters, custom serializers, or schema-version fields, so integrations should use the default field/property conventions unless another layer configures them.

## Component Relationships

```mermaid
classDiagram
    class Device {
        String id
        String tenantId
        String machineId
        String serialNumber
        String model
        String osVersion
        String status
        DeviceType type
        Instant lastCheckin
        DeviceConfiguration configuration
        DeviceHealth health
    }
    class DeviceConfiguration {
        Map settings
        List installedSoftware
        Map networkConfig
        SecuritySettings security
    }
    class DeviceHealth {
        double cpuUsage
        double memoryUsage
        double diskUsage
        List activeProcesses
        List alerts
    }
    class Alert {
        String id
        String severity
        String message
        Instant timestamp
        boolean resolved
    }
    class SecuritySettings {
        boolean firewallEnabled
        boolean antivirusEnabled
        String encryptionStatus
        String lastSecurityScan
        Map securityPolicies
    }
    Device *-- DeviceConfiguration
    Device *-- DeviceHealth
    DeviceConfiguration *-- SecuritySettings
    DeviceHealth *-- Alert
```

## Source Inventory

| Component | Package | Source |
|---|---|---|
| `InstallationType` | `com.openframe.data.document.clientconfiguration` | [`InstallationType.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-common/src/main/java/com/openframe/data/document/clientconfiguration/InstallationType.java) |
| `Alert` | `com.openframe.data.document.device` | [`Alert.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-common/src/main/java/com/openframe/data/document/device/Alert.java) |
| `ComplianceRequirement` | `com.openframe.data.document.device` | [`ComplianceRequirement.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-common/src/main/java/com/openframe/data/document/device/ComplianceRequirement.java) |
| `ComplianceState` | `com.openframe.data.document.device` | [`ComplianceState.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-common/src/main/java/com/openframe/data/document/device/ComplianceState.java) |
| `Device` | `com.openframe.data.document.device` | [`Device.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-common/src/main/java/com/openframe/data/document/device/Device.java) |
| `DeviceConfiguration` | `com.openframe.data.document.device` | [`DeviceConfiguration.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-common/src/main/java/com/openframe/data/document/device/DeviceConfiguration.java) |
| `DeviceHealth` | `com.openframe.data.document.device` | [`DeviceHealth.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-common/src/main/java/com/openframe/data/document/device/DeviceHealth.java) |
| `SecurityAlert` | `com.openframe.data.document.device` | [`SecurityAlert.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-common/src/main/java/com/openframe/data/document/device/SecurityAlert.java) |
| `SecuritySettings` | `com.openframe.data.document.device` | [`SecuritySettings.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-common/src/main/java/com/openframe/data/document/device/SecuritySettings.java) |
| `SecurityState` | `com.openframe.data.document.device` | [`SecurityState.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-common/src/main/java/com/openframe/data/document/device/SecurityState.java) |

## Summary

The Device Documents module provides the shared persistence vocabulary for tenant-owned devices. `Device` anchors the MongoDB representation and embeds configuration and health state. Supporting classes model software, networking, endpoint security, alerts, and compliance-related values, while enums provide stable vocabularies for installation, compliance, and security states. Runtime workflows, validation, and data access are intentionally outside this data-model module.
