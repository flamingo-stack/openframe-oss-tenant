# Ui Pages

## Overview

The Ui Pages module is the browser-automation page-object layer used by OpenFrame's end-to-end test service. It is supplied by the `com.openframe.oss:openframe-test-service-core` artifact from the [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/tree/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core) and runs in this repository through the `openframe/services/openframe-test` service.

The module wraps Playwright's `Page` and `Locator` APIs behind domain-oriented Java classes. Each page object owns selectors, exposes readable state, and provides actions that model user workflows. The objects also encode synchronization behavior for asynchronous SPA navigation, remote sessions, terminal output, file listings, and filter dialogs.

The provided page objects cover:

- Authentication method selection and OpenFrame SSO.
- Device discovery, filtering, creation, and device details.
- Remote desktop, remote shell, and remote file management.
- Monitoring policies and queries.
- Scripts, schedules, and script execution.

## Module Context

Ui Pages is a test-support module rather than a production application UI. It translates visible OpenFrame behavior into reusable test APIs. The classes are consumed by higher-level UI flows and test cases in the same test-service artifact; the page objects do not own business data, browser lifecycle, or test assertions beyond targeted state helpers.

```mermaid
flowchart LR
    TestRunner["UI Tests and Flows"] --> PageObjects["Ui Pages"]
    PageObjects --> Playwright["Playwright Page and Locator APIs"]
    Playwright --> Browser["OpenFrame Web Application"]
    DeviceDetails["Device Details"] --> RemotePages["Remote Desktop, Shell, and Files"]
    Devices["Devices"] --> DeviceDetails
    Scripts["Scripts"] --> RunScript["Run Script"]
    Auth["Authentication"] --> Devices
```

## Architecture Overview

Each class follows a page-object pattern:

1. A constructor receives the active Playwright `Page`.
2. Stable selectors are defined as constants or initialized as locators.
3. Accessors expose page state such as headings, status, counts, and selected items.
4. Actions perform clicks, fills, navigation, or session interaction.
5. Navigation actions return the next page object when the destination is known.
6. Waits are placed at asynchronous boundaries instead of being scattered through test cases.

The page objects share the browser tab. A transition such as opening a device or signing in constructs a new wrapper around the same `Page`, preserving the browser context while changing the domain API available to the test.

```mermaid
flowchart TD
    BrowserPage["Shared Playwright Page"] --> AuthPages["Authentication Page Objects"]
    BrowserPage --> DevicePages["Device Page Objects"]
    BrowserPage --> OperationsPages["Monitoring and Script Page Objects"]
    AuthPages --> AuthTransition["SSO and Tenant Navigation"]
    DevicePages --> DeviceTransition["Device and MeshCentral Navigation"]
    OperationsPages --> OperationTransition["Policy, Query, and Script Workflows"]
    DeviceTransition --> SessionPages["Remote Session Page Objects"]
```

## Authentication Page Objects

### Auth Method Page

[AuthMethodPage.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/pages/AuthMethodPage.java) models the second step of the `/auth/login` flow. It exposes locators for OpenFrame, Google, and Microsoft authentication choices. The OpenFrame action clicks the provider button and waits for the URL to contain `/sas/login` before returning an `SsoLoginPage`.

The selector deliberately targets the ancestor button with `:has-text()` because the visible provider label is rendered inside a nested span and the button does not provide a usable accessible name.

### Sso Login Page

[SsoLoginPage.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/pages/SsoLoginPage.java) models the server-rendered OpenFrame SSO form at `/sas/login`.

It provides:

- Username or email and password inputs.
- Submit, forgot-password, and password-visibility controls.
- A failure check based on remaining at `/sas/login`.
- Fluent field-entry methods.
- A combined `login` operation that submits and returns the post-login page wrapper.

A successful submission is expected to leave `/sas/login` and land on the dashboard flow. The dashboard page object is referenced by the source class but is outside the provided Ui Pages component set.

```mermaid
sequenceDiagram
    participant Test as Test Flow
    participant Auth as Auth Method Page
    participant Sso as SSO Login Page
    participant App as OpenFrame Web App

    Test->>Auth: Select OpenFrame provider
    Auth->>App: Click provider button
    App-->>Sso: Navigate to /sas/login
    Test->>Sso: Fill credentials and submit
    Sso->>App: POST login form
    App-->>Test: Redirect to tenant dashboard or retain /sas/login
```

## Device Discovery And Setup

### Devices Page

[DevicesPage.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/pages/DevicesPage.java) models the `/devices` list.

Its responsibilities include:

- Reading the page heading and result count.
- Switching between table and grid views.
- Searching for devices and clearing the search.
- Opening the tag filter dialog, selecting tag keys and values, resetting, applying, and clearing filters.
- Reading device rows, statuses, and active filter chips.
- Opening a row context menu for remote control and other device operations.
- Opening a device detail page by name or by name plus exact `ONLINE` status.

The status-aware open operation is important because device names are not guaranteed to be unique. The implementation filters by the exact status badge to avoid opening stale records such as a previously registered device.

The page object also contains selector knowledge for Radix menus. It qualifies menus as `div[role='menu']` so the test does not accidentally match media-player custom elements that also expose a menu role.

### New Device Page

[NewDevicePage.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/pages/NewDevicePage.java) models `/devices/new/`, reached from the Devices page's Add Device action.

It supports:

- Returning to the device list.
- Searching and selecting an organization.
- Reading and selecting Windows or macOS platform options.
- Detecting whether a platform is available; Linux is represented as unavailable or coming soon.
- Reading the generated device installation command.
- Copying or running the command on the current machine.
- Adding command-line arguments.
- Reading antivirus exclusion paths and copying an individual path.

Platform selection uses DOM evaluation because the platform choices are plain divs with click handlers rather than conventional form controls. The selected state is inferred from the `bg-ods-accent` class on the option's inner element.

## Device Operations And Remote Sessions

### Device Details Page

[DeviceDetailsPage.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/pages/DeviceDetailsPage.java) models `/devices/details/{id}/` and is the central device-operation page.

It provides:

- Device name, connectivity status, last-updated text, and metadata fields.
- Back navigation to the device list.
- Hardware, network, security, compliance, agents, users, software, vulnerabilities, and logs tab controls.
- Agent status lookup for Fleet, MeshCentral, OpenFrame Client, Osquery, and OpenFrame Chat.
- More-actions operations for running a script, archiving, and deleting a device.
- Remote desktop, remote shell, and file-manager entry points.

Remote operations are protected by a bounded retry policy. A MeshCentral operation receives two attempts, each with a 60-second session budget. On a timeout, the page navigates back to the captured device URL and waits for the details page to be loaded before retrying. This handles slow relay startup without retrying indefinitely or hiding a persistent defect.

### Remote Desktop Page

[RemoteDesktopPage.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/pages/RemoteDesktopPage.java) models the canvas-based remote desktop route.

The page object verifies or reads:

- The remote desktop canvas and its dimensions.
- Device name and desktop subtitle.
- Actions, settings, and back-navigation controls.
- Whether the canvas is visible and whether it has rendered non-blank pixels.

It also handles the remote-access approval gate. If the approval screen appears, the page object uses the mock approval control when available, detects explicit refusal states, and reports when no automated approval mechanism exists. This keeps environment-specific approval behavior inside the page object instead of leaking into individual tests.

### Remote Shell Page

[RemoteShellPage.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/pages/RemoteShellPage.java) models the xterm.js terminal route for CMD and PowerShell sessions.

It supports:

- Reading the page heading, device name, shell subtitle, connection status, and shell type from the URL.
- Detecting a connected session using both the success class and non-empty terminal output.
- Typing text, pressing keys, and executing commands through the hidden terminal input textarea.
- Reading terminal rows as a stable snapshot with `allTextContents()`.
- Waiting for expected output.
- Disconnecting or returning to the device.

The implementation reads the terminal's DOM-rendered rows rather than attempting to inspect a canvas. It also snapshots all rows in one operation because xterm.js can recycle row elements during repaint or reconnect.

### File Manager Page

[FileManagerPage.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/pages/FileManagerPage.java) models the remote file browser opened with Manage Files.

It covers:

- Back navigation and device identity.
- Breadcrumb segment inspection and navigation.
- File-list searching.
- New folder, copy, cut, paste, upload, and select-all toolbar actions.
- Header and row checkbox state.
- File or folder names, sizes, and edited dates.
- Folder entry through row chevrons.
- Per-row Copy, Rename, Cut, and Delete context actions.

The page uses a custom div-based grid rather than an HTML table. Its row locator and column accessors therefore rely on the known row layout. The `isLoaded` check is intentionally non-blocking so it can be polled while a remote listing is still arriving.

```mermaid
flowchart TD
    DeviceList["Devices Page"] --> DeviceDetails["Device Details Page"]
    DeviceDetails --> Desktop["Remote Desktop Page"]
    DeviceDetails --> Shell["Remote Shell Page"]
    DeviceDetails --> Files["File Manager Page"]
    Desktop --> Canvas["Canvas Session"]
    Shell --> Terminal["xterm.js Terminal"]
    Files --> FileRows["Remote File Rows"]
```

## Monitoring

### Monitoring Page

[MonitoringPage.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/pages/MonitoringPage.java) models `/monitoring` with Policies and Queries tabs.

For Policies, it exposes:

- Tab navigation and the Policies heading.
- Add Policy and policy search controls.
- Total policies, compliance rate, failed policies, and updated metric cards.
- Result counts and policy rows.
- Policy name, severity, status, status badge, and row actions.

For Queries, it exposes:

- Query-tab navigation.
- Add Query and search controls.
- Empty-state detection and text retrieval.

Policy-row reads wait for a visible matching row for up to 15 seconds. This is distinct from instantaneous row-count and visibility helpers, which intentionally return the current DOM state and can be used by an outer wait condition.

## Scripts And Execution

### Scripts Page

[ScriptsPage.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/pages/ScriptsPage.java) models the Scripts section and its two URL-backed tabs: the scripts list and scripts schedules.

The Scripts List capabilities are:

- Navigating to the list and schedules views.
- Detecting the active tab through its accent indicator.
- Searching scripts and reading result counts.
- Opening and applying the filter drawer for shell type, operating system, and category.
- Opening a script row's context menu for Edit Script and Script Details.
- Running a named script.

The Schedules capabilities are:

- Adding a schedule.
- Searching schedules.
- Finding a schedule row and opening its edit action.

The page object qualifies Radix menus as `div[role='menu']`, matching the same portal behavior handled by the device page objects.

### Run Script Page

[RunScriptPage.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/pages/RunScriptPage.java) models the script execution setup page.

It provides:

- Back navigation and the Run Script action.
- Script name, description, and metadata reads.
- Timeout configuration.
- Dynamic script-argument rows with key, value, add, and delete operations.
- Dynamic environment-variable rows with key, value, add, and delete operations.
- Device search and organization filtering.
- Device selection, selected-device reads, select-all, clear-selection, and selection counts.
- Run-button enablement based on whether at least one device is selected.

Argument and environment-variable inputs share some placeholders. The implementation accounts for that by offsetting environment-variable key indexes by the number of script arguments, preserving deterministic access to both groups.

```mermaid
sequenceDiagram
    participant Test as Test Flow
    participant Scripts as Scripts Page
    participant Run as Run Script Page
    participant App as OpenFrame Web App

    Test->>Scripts: Search and select a script
    Scripts->>App: Open run route
    App-->>Run: Render script configuration
    Test->>Run: Set timeout and variables
    Test->>Run: Filter and select devices
    Run-->>Test: Enable Run Script when selection is non-empty
    Test->>Run: Submit script run
```

## Synchronization And Selector Design

The module's reliability depends on selectors and waits that reflect the rendered application rather than fragile assumptions about layout.

### Selector Principles

- Prefer semantic roles and visible labels when they are stable.
- Scope selectors to `main`, a row, a card, or a dialog before matching text.
- Use exact text matching for statuses, tabs, filter keys, and values when substring matches could select the wrong element.
- Use stable URL fragments for navigation targets whose query parameters vary.
- Qualify portal menus as `div[role='menu']` to exclude unrelated custom elements.
- Avoid coupling to page layout when the application uses wrappers, portals, or responsive variants.
- Use CSS classes only when they represent a deliberate state, such as an active tab or selected platform.

### Wait Strategy

Waits are applied according to the operation:

- `waitForURL` confirms SPA or server navigation.
- `waitFor` confirms a dialog, menu, row, canvas, or terminal element is visible or hidden.
- `waitForLoadState(NETWORKIDLE)` settles list searches and filter operations.
- `waitForCondition` polls page-level readiness without turning a temporary absence into an inner-text timeout.
- `waitForFunction` observes terminal output rendered by xterm.js.
- Bounded retries handle remote-session startup, while explicit failure states remain visible to the test.

## Component Responsibilities At A Glance

| Page Object | Main Route or Flow | Primary Responsibility |
| --- | --- | --- |
| `AuthMethodPage` | `/auth/login` | Choose an authentication provider |
| `SsoLoginPage` | `/sas/login` | Submit OpenFrame SSO credentials |
| `DevicesPage` | `/devices` | Search, filter, and open device records |
| `NewDevicePage` | `/devices/new/` | Configure and generate a device install command |
| `DeviceDetailsPage` | `/devices/details/{id}/` | Inspect a device and launch operations |
| `RemoteDesktopPage` | Remote desktop sub-route | Validate and control canvas-based sessions |
| `RemoteShellPage` | Remote shell sub-route | Interact with CMD or PowerShell terminal output |
| `FileManagerPage` | File-manager sub-route | Browse and manipulate remote files |
| `MonitoringPage` | `/monitoring` | Inspect policies and queries |
| `ScriptsPage` | `/scripts` | Search, filter, schedule, and launch scripts |
| `RunScriptPage` | Script run route | Configure targets and execute a script |

## Maintenance Guidance

When the OpenFrame frontend changes, update the page object closest to the changed behavior rather than adding selectors to tests. Pay particular attention to:

- Text and accessible-name changes on buttons.
- Portal and menu roles.
- Responsive duplicate controls, especially text and icon-only actions.
- Query-parameter-based routes.
- Device identity collisions and status-aware selection.
- Asynchronous remote-session startup.
- DOM recycling in terminal output.
- Changes to custom grid layouts used by the file manager and policy lists.

The authoritative implementation for this module is maintained in the OpenFrame OSS Library. The source links in this document point to the exact library revision represented by the supplied components.