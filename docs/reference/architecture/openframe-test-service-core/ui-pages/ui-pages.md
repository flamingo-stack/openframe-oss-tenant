# Ui Pages

The Ui Pages module is the Playwright page-object layer for OpenFrame end-to-end browser tests. It models the authentication, device-management, monitoring, scripting, remote-access, and file-management screens that tests exercise through the OpenFrame web interface.

The module is implemented in the `com.openframe.test.pages` package of the published `com.openframe.oss:openframe-test-service-core` library. In this deployment, the library is consumed by the repository's `openframe/services/openframe-test` service. The source files documented here come from [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/tree/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/pages).

## Purpose and Scope

Ui Pages centralizes browser-facing details behind typed Java objects. Tests interact with page methods such as `openOnlineDevice`, `filterByTag`, `waitForCanvasVisible`, and `executeCommand` rather than duplicating CSS selectors, URL waits, retry policies, or DOM traversal in every test.

The module provides page objects for:

- Authentication-method selection and OpenFrame SSO.
- Device discovery, filtering, navigation, and lifecycle actions.
- Device detail metadata, tabs, agents, and remote-access entry points.
- MeshCentral-backed remote desktop, remote shell, and file management.
- Device enrollment and generated installation commands.
- Monitoring policies and queries.
- Script lists, schedules, script execution configuration, and target selection.

It is a test-support module, not a production API or UI implementation. Its selectors describe the rendered OpenFrame frontend, while its waits and assertions make asynchronous browser behavior deterministic enough for end-to-end tests.

## Architecture Overview

Each page object owns a Playwright `Page`, defines selectors close to the behavior they support, and exposes three kinds of operations:

1. **Locators** return reusable Playwright `Locator` instances for assertions and specialized test interactions.
2. **Readers** derive visible state such as headings, statuses, counts, metadata, and terminal output.
3. **Actions** perform navigation or user interactions and return either the current page object or the next page object when the route changes.

```mermaid
flowchart LR
    Test["End-to-End Test"] --> Auth["Authentication Pages"]
    Test --> Devices["Device Pages"]
    Test --> Monitoring["Monitoring Page"]
    Test --> Scripts["Script Pages"]
    Auth --> Sso["Sso Login Page"]
    Auth --> AuthMethod["Auth Method Page"]
    Devices --> DeviceList["Devices Page"]
    Devices --> NewDevice["New Device Page"]
    Devices --> Details["Device Details Page"]
    Details --> Desktop["Remote Desktop Page"]
    Details --> Shell["Remote Shell Page"]
    Details --> Files["File Manager Page"]
    Details --> Run["Run Script Page"]
    Scripts --> ScriptList["Scripts Page"]
    ScriptList --> Run
    AuthMethod --> Sso
    DeviceList --> Details
    DeviceList --> NewDevice
```

## Page Object Navigation Model

The page objects generally reuse one browser tab. A navigation action waits for a URL fragment or a page-specific rendering condition and then constructs the object representing the destination.

```mermaid
sequenceDiagram
    participant Test as "Test"
    participant List as "Devices Page"
    participant Detail as "Device Details Page"
    participant Session as "Remote Session Page"
    participant Target as "Device or File Service"

    Test->>List: Search and select a device
    List->>List: Wait for network idle and settled row
    List->>Detail: Navigate to device details
    Detail->>Session: Open remote desktop, shell, or files
    Session->>Target: Establish remote session
    Target-->>Session: Stream output or file listing
    Session-->>Detail: Return to device details
```

## Authentication Pages

### Auth Method Page

`AuthMethodPage` models the provider picker at `/auth/login`. It distinguishes the OpenFrame, Google, and Microsoft buttons by their rendered button text. The OpenFrame action waits for navigation to `/sas/login` and returns an `SsoLoginPage`.

The page intentionally uses `button:has-text(...)` selectors. The visible provider label is rendered inside a child span, while the actionable element is the ancestor button; a text-only locator would therefore target the wrong element.

Source: [AuthMethodPage.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/pages/AuthMethodPage.java)

### Sso Login Page

`SsoLoginPage` models the server-rendered OpenFrame credential form at `/sas/login`. It exposes the username, password, submit, forgotten-password, and password-visibility controls. `login` fills both credentials and submits, while `clickSubmit` waits until the browser leaves `/sas/login` and returns the next dashboard page object.

A failed submission remains on `/sas/login`; `isLoginFailed` and `getEmailValue` allow tests to verify that behavior without requiring an inline error element.

Source: [SsoLoginPage.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/pages/SsoLoginPage.java)

## Device Management Pages

### Devices Page

`DevicesPage` models the device list at `/devices`. It supports both table and grid views, device search, result-count parsing, tag-key and tag-value filtering, filter reset and clearing, row context menus, and opening device details.

Important behaviors include:

- Rows are located through the stable `/devices/details` href rather than utility-class layout selectors.
- `openOnlineDevice` combines device name and an exact `ONLINE` badge match. This avoids opening stale records when multiple rows share a hostname.
- `filterByTag` expands a tag key before selecting a value, applies the filter, waits for the modal to close, and waits for network idle.
- Context-menu locators are qualified as `div[role='menu']` because media-player custom elements also carry `role='menu'` in the application shell.
- Navigation retries the row click once if a SPA re-render causes the first click to miss.

The page exposes both raw locators, such as `deviceRows` and `filterPanel`, and derived helpers, such as `getResultsCount`, `statusesOfRowsNamed`, `isTableViewActive`, and `isLoaded`.

Source: [DevicesPage.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/pages/DevicesPage.java)

### New Device Page

`NewDevicePage` models `/devices/new/`, reached from the device list's Add Device action. It covers organization selection, Windows and macOS platform selection, generated installation commands, additional command-line arguments, local execution, clipboard copying, and antivirus exclusion paths.

Organization selection opens a searchable dropdown and chooses a matching option. Platform state is read from the active `bg-ods-accent` presentation; Linux is recognized as unavailable when the rendered option carries disabled styling. The generated command and exclusion paths are read from scoped sections to avoid collisions with unrelated monospace content.

Source: [NewDevicePage.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/pages/NewDevicePage.java)

### Device Details Page

`DeviceDetailsPage` models `/devices/details/{id}/` and acts as the central transition point for device actions. It reads the device name, connectivity status, last-updated text, information-card fields, and agent status. It also controls tabs for hardware, network, security, compliance, agents, users, software, vulnerabilities, and logs.

The action bar supports:

- Back navigation to the device list.
- Remote desktop via the `/remote-desktop` route.
- File management via the Manage Files menu item.
- Remote shell selection for CMD or PowerShell.
- Run Script, Archive Device, and Delete Device menu actions.

Remote session openers share a bounded retry policy. A MeshCentral session gets up to two attempts, each with a 60-second session budget. If the first attempt times out, the object navigates back to the captured details URL and waits for the page to reload before retrying. This isolates transient relay startup delays without hiding a persistent failure.

Source: [DeviceDetailsPage.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/pages/DeviceDetailsPage.java)

## Remote Device Interaction Pages

### Remote Desktop Page

`RemoteDesktopPage` models the noVNC or MeshCentral canvas at `/devices/details/{deviceId}/remote-desktop/`. A usable session is represented by a visible `canvas[tabindex='0']`; the object also reads the device heading and desktop subtitle and exposes Actions, Settings, and Back to Device controls.

`clearApprovalGate` handles environments where remote-access approval is enabled. It detects the waiting screen, uses the mock Approve control when available, waits for the gate to disappear, and reports explicit disabled, declined, no-response, or failed states. `waitForDesktop` then polls the canvas until a sampled pixel is non-black, providing a stronger signal than canvas attachment alone.

Source: [RemoteDesktopPage.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/pages/RemoteDesktopPage.java)

### Remote Shell Page

`RemoteShellPage` models `/devices/details/{id}/remote-shell/?shellType=cmd|powershell`. It reads connection metadata and interacts with xterm.js through its hidden terminal-input textarea. Terminal output is collected from `.xterm-rows` in one snapshot using `allTextContents`, which avoids races while xterm recycles row elements.

The object supports command execution, raw text entry, key presses, output searches, bounded waits for expected output, connection-state checks, disconnect, and return navigation. `isConnected` requires both the green connected-state class and non-empty terminal output.

Source: [RemoteShellPage.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/pages/RemoteShellPage.java)

### File Manager Page

`FileManagerPage` models `/devices/details/{id}/file-manager/`. It provides breadcrumb navigation, remote file and folder inspection, search, selection, copy, cut, paste, upload, new-folder creation, and row context actions for Copy, Rename, Cut, and Delete.

The remote listing is a custom div grid rather than a semantic HTML table. The page object therefore uses scoped row containers and fixed column positions for names, sizes, and edited timestamps. `isLoaded` is deliberately non-blocking so it can be polled while a remote listing is arriving.

Source: [FileManagerPage.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/pages/FileManagerPage.java)

## Monitoring Page

`MonitoringPage` models `/monitoring` and its `?tab=queries` variant. It contains two tab-specific surfaces:

- **Policies:** heading, Add Policy controls, search, total-policy, compliance-rate, failed-policy, and updated metric cards, result count, policy rows, status/severity readers, row actions, and policy-detail navigation.
- **Queries:** heading, Add Query controls, search, and the No queries found empty state.

The policy row reader waits for a matching row for up to 15 seconds before producing a descriptive failure. Direct-child column access reflects the current row contract: name, severity, status, actions, and link. Navigation methods use explicit policy and query URLs, while tab actions return the same page object for fluent use.

Source: [MonitoringPage.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/pages/MonitoringPage.java)

## Script Pages

### Scripts Page

`ScriptsPage` models the scripts section and its two URL-backed tabs:

- `/scripts` for the Scripts List.
- `/scripts?tab=schedules` for Scripts Schedules.

The Scripts List supports search, result-count parsing, filter drawers for shell type, operating system, and category, script-row context menus, Script Details and Edit Script actions, and direct Run actions. The Schedules tab supports schedule search and editing a named schedule.

The active tab is detected through the `bg-ods-accent` underline rendered inside the active tab button. Filter operations wait for the drawer to become visible or hidden and then wait for network idle after applying changes. Context-menu selectors use the same `div[role='menu']` qualification used by the device pages.

Source: [ScriptsPage.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/pages/ScriptsPage.java)

### Run Script Page

`RunScriptPage` models `/scripts/details/{id}/run/`. It reads script metadata, configures timeout seconds, edits script arguments and environment variables, searches and filters target devices, selects or clears devices, and submits the run.

The page distinguishes the two groups of repeated `Key` inputs by offsetting environment-variable indexes by the current script-argument count. Device cards expose selection through `aria-selected`, and the Run Script button is expected to remain disabled until at least one device is selected.

Source: [RunScriptPage.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/pages/RunScriptPage.java)

## Cross-Page Interaction Flows

### Login to Device Interaction

```mermaid
flowchart TD
    Start["Start Browser Test"] --> Auth["Open Authentication Method"]
    Auth --> Provider["Choose OpenFrame Provider"]
    Provider --> Credentials["Fill SSO Credentials"]
    Credentials --> Dashboard["Reach Dashboard"]
    Dashboard --> DeviceList["Open Devices List"]
    DeviceList --> Search["Search Device"]
    Search --> Online["Select Online Record"]
    Online --> Details["Read Device Details"]
```

### Device to Remote Session

```mermaid
flowchart TD
    Details["Device Details"] --> Choice{"Choose Action"}
    Choice -->|"Remote Control"| Approval["Handle Approval Gate"]
    Approval --> Canvas["Wait for Desktop Canvas"]
    Choice -->|"Remote Shell"| Shell["Select CMD or PowerShell"]
    Shell --> Output["Wait for Terminal Output"]
    Choice -->|"Manage Files"| Listing["Wait for File Listing"]
    Listing --> Files["Browse and Modify Files"]
    Canvas --> Return["Return to Device"]
    Output --> Return
    Files --> Return
```

### Script Execution Setup

```mermaid
flowchart LR
    Scripts["Scripts List"] --> Run["Run Script Page"]
    Run --> Configure["Configure Timeout and Variables"]
    Configure --> Filter["Search or Filter Devices"]
    Filter --> Select["Select Target Devices"]
    Select --> Submit["Enable Run Script"]
    Submit --> Execute["Submit Script Run"]
```

## Selector and Synchronization Conventions

### Stable Selector Strategy

Selectors prefer the following order where the UI permits it:

1. Stable IDs, placeholders, accessible names, roles, and URL fragments.
2. Scoped visible text within a known page or card.
3. Structural selectors only where the rendered component has no stronger contract.
4. Utility classes only when they represent a meaningful state, such as `bg-ods-accent` for an active control.

Selectors are scoped to `main` where possible. Portal menus are qualified as `div[role='menu']`, and repeated rows are narrowed by name, status, or row index before actions are performed.

### Waiting Strategy

The module uses several complementary synchronization techniques:

- `waitForURL` for route transitions.
- `waitForLoadState(NETWORKIDLE)` for list and filter updates.
- `Locator.waitFor` for modal, menu, canvas, row, and listing visibility.
- `waitForCondition` or `waitForFunction` for state that is rendered asynchronously.
- Non-blocking `count` and visibility checks for predicates that are themselves polled.

A page object's `isLoaded` method should remain cheap and non-blocking. This is especially important for remote listings, device headers, and page transitions where a blocking accessor inside a polling callback would turn a normal not-yet-ready state into a premature timeout.

### Failure Diagnostics

The page objects turn ambiguous browser timeouts into more useful failures by preserving context:

- Device lookup reports whether no name matched or whether the requested status was absent among matching rows.
- Remote-session retry logs the operation, timeout budget, and attempt number.
- Approval failures preserve the gate's visible refusal reason.
- Policy lookup identifies the missing policy name.
- Terminal and file-manager operations expose the relevant rendered state rather than relying only on navigation success.

## Component Inventory

| Component | Primary route or surface | Main responsibilities |
|---|---|---|
| `AuthMethodPage` | `/auth/login` | Provider selection and SSO transition |
| `SsoLoginPage` | `/sas/login` | Credential entry and login outcome |
| `DevicesPage` | `/devices` | Search, views, tag filters, row actions, device navigation |
| `NewDevicePage` | `/devices/new` | Organization, platform, install command, exclusions |
| `DeviceDetailsPage` | Device detail route | Metadata, tabs, agents, lifecycle and remote actions |
| `RemoteDesktopPage` | Remote desktop route | Approval gate and canvas session |
| `RemoteShellPage` | Remote shell route | xterm input, output, connection control |
| `FileManagerPage` | File manager route | Breadcrumbs, rows, selection, file actions |
| `MonitoringPage` | `/monitoring` | Policy and query tabs, metrics, searches, row actions |
| `ScriptsPage` | `/scripts` | Script list, schedules, filters, and run entry |
| `RunScriptPage` | Script run route | Arguments, environment, device selection, submission |

## Maintenance Guidance

When the frontend changes, update the page object closest to the changed surface rather than adding selectors to individual tests. Preserve the following invariants:

- Keep selectors scoped to the page or row that owns the behavior.
- Prefer semantic or stable attributes over layout-only utility classes.
- Use exact status and label matching when duplicate records are possible.
- Keep retry budgets finite and log every recovery attempt.
- Do not place auto-waiting accessors inside non-blocking readiness predicates.
- When a component is portal-mounted, qualify the portal container before using strict locators.
- If a route changes, update the URL wait and the returned page-object type together.

The implementation source remains in the OpenFrame OSS Library artifact at the source links attached to each page-object section. This repository consumes that library through the OpenFrame test service rather than defining a second copy of these page objects.
