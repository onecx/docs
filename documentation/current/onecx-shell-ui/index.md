# undefined

## [](#%5Fonecx%5Fshell%5Fui)onecx-shell-ui

## [](#onecx-shell-ui)OneCX Shell UI

### [](#what-is-shell)What is Shell

Shell is the backbone of OneCX and serves essential data and acts as wrapper for all other applications.

### [](#overview)Overview

tbd

### [](#getting-started)Getting Started

To start developing the OneCX Shell User Interface, you need to set up your local development environment. It’s recommended that you use WSL as the runtime for your application, as shown in the figure below. If you are using a different runtime, please check that you meet the requirements below.

#### [](#prerequisites)Prerequisites

Before you begin, ensure you have the following installed:

* Java Development Kit (JDK) version 17
* Maven build tool
* Git
* Docker + Docker Compose
* Windows Subsystem for Linux (WSL) - recommended
* NodeJS

#### [](#clone-the-repository)Clone the Repository

Start by cloning the required repositories to your local machine using the following command:

```bash
git clone https://github.com/onecx/onecx-shell-ui.git
```

The repository `onecx-shell` contains the source code of the OneCX Shell product. The repository `onecx-shell-ui` contains the source code of the OneCX Shell user interface as part of the product.

#### [](#update-local-dns-resolution)Update local DNS resolution

Assuming you are using WSL, updating the local host file for local development allows you to map domain names to specific IP addresses, making it easier to test and debug applications using custom domain names instead of IP addresses. To enable multiple services on the same port, we use traefik as a reverse proxy. A running traefik container is therefore essential for your local setup to route your traffic to the appropriate Docker containers based on hostnames.

**It is recommended that the WSL host file and the Windows host file are aligned. Unless you have disabled this behaviour, the WSL host file will be automatically generated from the Windows host file when WSL is restarted.**

##### [](#update-windows-host-file)Update Windows host file

Open the file `C:\Windows\System32\drivers\etc\hosts` in your favorite editor and add the following entries:

```bash
127.0.0.1       postgresdb
127.0.0.1       keycloak-app
127.0.0.1       traefik
127.0.0.1       onecx-shell-ui
127.0.0.1       onecx-shell-bff
```

##### [](#update-wsl-host-file)Update WSL host file

If needed, update the file `\etc\hosts` in `your` favorite linux editor and add the same entries like above.

#### [](#starting-onecx-dependencies)Starting OneCX dependencies

In a local development environment, Docker Compose is used to define and manage multiple containers as a single application stack. It enables developers to easily start, stop, and configure all the necessary services and dependencies required by OneCX Shell using a simple configuration file.

```bash
mkdir onecx-shell
cd onecx-shell
docker compose up -d traefik postgresdb pgadmin keycloak-app
```

* `traefik`: Traefik is an ingress controller for Kubernetes deployments that enables dynamic traffic routing and load balancing based on defined rules and configurations.
* `postgresdb`: PostgreSQL is an open-source relational database management system. It is used as persistence layer for storing and managing data of OneCX products, providing reliability and scalability.
* `pgadmin`: pgAdmin is an open-source administration and development platform that offers a user-friendly graphical interface for managing and interacting with the local PostgreSQL database. This is optional.
* `keycloak`: Keycloak is an open-source identity and access management system that simplifies authentication, authorization, and single sign-on for web and mobile applications.

#### [](#dependency-install-script-policy)Dependency Install-Script Policy

Running `npm ci` or `npm install` in the repository root also installs all pre-loaders: the root `postinstall` script runs `npm install --prefix pre_loaders/<pre-loader>` for each of them. npm distinguishes two kinds of scripts in this flow:

* The root `postinstall` script is project code. It is reviewed like any other change and is not part of the dependency policy.
* Install scripts (`preinstall`, `install`, `postinstall`, and `prepare` for git or file dependencies) of dependency packages only run if the package is approved in the `allowScripts` field of the installing project’s `package.json`. npm approves packages, not single scripts or commands.

##### [](#independent-policies)Independent Policies

The root project and every pre-loader in `pre_loaders/` (currently Angular 18 to 22 and React 19) are independent npm projects. Each one has its own policy, which applies whether the project is installed from the root or directly in its folder:

* `.npmrc` sets `strict-allow-scripts=true`.
* `package.json` contains the `allowScripts` field with the reviewed decisions:  
   * `"<package>": false` denies the install scripts of a package (name-only).  
   * `"<package>@<version>": true` approves the install scripts of exactly one version.

In strict mode, an install fails with the error code `ESTRICTALLOWSCRIPTS` if a dependency has an install script that is neither approved nor denied. The error lists the packages and their scripts. Denied packages are installed without running their scripts.

##### [](#reviewing-install-scripts)Reviewing Install Scripts

When an install fails with `ESTRICTALLOWSCRIPTS`, review each listed package in the project that failed. Change the policy of every project that reports the package. The `npm install-scripts` commands only work on installed packages, so install the project without scripts first:

```bash
cd pre_loaders/angular-20                 # the project that reported the package
npm ci --ignore-scripts                   # install without running any script
npm install-scripts ls                    # list packages with unreviewed install scripts
npm install-scripts deny <package>        # default: the script is not needed
```

Then run `npm ci` in the repository root and build all pre-loaders with `npm run prebuild`. If the installation or builds fail without the script, remove the package’s `false` entry from the project’s `allowScripts` field. Run `npm ci --ignore-scripts` again in that project to restore its installed packages. Then run `npm install-scripts approve <package>` in that project. Repeat the root installation and pre-loader builds to verify the approval.

* Deny a package unless a clean installation and the pre-loader builds fail without its script.
* `npm install-scripts approve` pins the approval to the installed version. After a version update, the install fails again until the new version is reviewed.
* Never use `npm install-scripts approve --all`, `--no-allow-scripts-pin`, wildcard or name-only approvals, an `allow-scripts` setting in a user or global npm configuration, or `--dangerously-allow-all-scripts`.

Record the reasons in the pull request, not in the documentation. For each changed entry, the pull request description lists the package version and its script, the decision and its reason, the npm versions used, and the evidence: a clean `npm ci` in the root and successful pre-loader builds, and for an approval, the failing installation or build without it.

##### [](#pull-request-check)Pull Request Check

The workflow `Install Script Policy` (`.github/workflows/install-script-policy.yml`) runs for pull requests that change a `package.json`, `package-lock.json` or `.npmrc` of the root project or a pre-loader, another pre-loader configuration file, the pre-loader build scripts, or the check itself. On Linux with the latest npm 12 patch release, it:

1. rejects missing strict mode and blanket, wildcard, name-only or global approvals,
2. runs `npm ci` in the root, which installs all pre-loaders through the root `postinstall` script,
3. builds all pre-loaders (`npm run prebuild`),
4. verifies that every project rejects a dependency with an unreviewed install script.

The reusable `Build Pull Request` workflow still builds and tests the application.

##### [](#compatibility-and-validation-scope)Compatibility and Validation Scope

The project does not require a specific npm version. npm versions that do not support the policy ignore it and run dependency install scripts as before. Some of them may print `npm warn Unknown project config "strict-allow-scripts"`; this warning does not mean that the installation failed. Verify policy changes with npm 12.

The check runs on Linux only. Platform-specific optional dependencies for other operating systems, for example macOS, are not installed there, so their install scripts are not reviewed. If an installation on another operating system fails with `ESTRICTALLOWSCRIPTS`, review the package in a pull request in the same way. ==== Slot Groups

Slot Groups are a layout mechanism in OneCX Shell UI that organize multiple slots into structured regions. They enable flexible positioning and dynamic loading of remote components within defined areas of the shell interface’s portal viewport.

![slot groups portal viewport](_images/slot_groups_portal_viewport.png) 

##### [](#overview-2)Overview

A Slot Group is a container component that divides content into three distinct regions:

* **start:** The beginning region of the slot group
* **center:** The middle region of the slot group
* **end:** The ending region of the slot group

Each slot group automatically creates three named slots based on its name: `<name>.start`, `<name>.center`, and `<name>.end`. Remote components can be loaded into any of these slots dynamically based on configuration.

##### [](#configuration-properties)Configuration Properties

| Property         | Type                              | Description                                                                                                        |                          |                                                                  |
| ---------------- | --------------------------------- | ------------------------------------------------------------------------------------------------------------------ | ------------------------ | ---------------------------------------------------------------- |
| name (required)  | string                            | Unique identifier for the slot group. Automatically generates three slots: <name>.start, <name>.center, <name>.end |                          |                                                                  |
| direction        | 'row' \| 'row-reverse'            | 'column'                                                                                                           | 'column-reverse'         | Controls the flex direction for laying out slots. Default: 'row' |
| slotStyles       | { \[key: string\]: any }          | CSS styles object applied to each individual slot within the group                                                 |                          |                                                                  |
| slotClasses      | string \| string\[\]              | Set<string>                                                                                                        | { \[key: string\]: any } | CSS classes applied to each individual slot within the group     |
| slotInputs       | Record<string, unknown>           | Input properties passed to all remote components loaded in the slots                                               |                          |                                                                  |
| slotOutputs      | Record<string, EventEmitter<any>> | Output event handlers bound to all remote components loaded in the slots                                           |                          |                                                                  |
| groupStyles      | { \[key: string\]: any }          | CSS styles object applied to the slot group container element                                                      |                          |                                                                  |
| groupClasses     | string \| string\[\]              | Set<string>                                                                                                        | { \[key: string\]: any } | CSS classes applied to the slot group container element          |
| rcWrapperStyles  | { \[key: string\]: any }          | CSS styles applied to the remote component wrapper elements                                                        |                          |                                                                  |
| rcWrapperClasses | string \| string\[\]              | Set<string>                                                                                                        | { \[key: string\]: any } | CSS classes applied to the remote component wrapper elements     |

##### [](#usage-example)Usage Example

```html
<ocx-shell-slot-group
  name="onecx-shell-header"
  direction="row"
></ocx-shell-slot-group>
```

This example creates a horizontal slot group named `onecx-shell-header` with three available slots:

* `onecx-shell-header.start`
* `onecx-shell-header.center`
* `onecx-shell-header.end`

##### [](#layout-behavior)Layout Behavior

The slot group uses CSS Flexbox for layout:

* **Row directions** (`row`, `row-reverse`): Sets width to 100% and uses `justify-content: space-between`
* **Column directions** (`column`, `column-reverse`): Sets height to 100% and uses `justify-content: space-between`

Each slot within the group is configured with:

* `display: flex`
* `flex-direction` matching the group direction
* `align-items: center`

##### [](#resize-events)Resize Events

The Slot Group Component automatically monitors size changes and publishes resize events to the OneCX Topic event system. This allows remote components to respond dynamically to layout changes.

**Event Details:**

* **Event Type:** `SLOT_GROUP_RESIZED` (from `@onecx/integration-interface`)
* **Debounce Time:** 100ms
* **Payload:**  
   * `slotGroupName`: The name of the slot group  
   * `slotGroupDetails`: Object containing `width` and `height` properties

**Implementation:**

The component uses a `ResizeObserver` to monitor the slot group’s dimensions. When changes occur, they are debounced and published on the `ResizedEventsTopic`, making them available to all micro frontends in the shell.

```typescript
import { ResizedEventsTopic, ResizedEventType } from '@onecx/integration-interface'
import { filter } from 'rxjs'

const resizedEventsTopic = new ResizedEventsTopic()

// Remote components can subscribe to resize events
resizedEventsTopic
  .pipe(filter((event) => event.type === ResizedEventType.SLOT_GROUP_RESIZED))
  .subscribe((event) => {
    console.log('Slot group resized:', event.payload.slotGroupName);
    console.log('New dimensions:', event.payload.slotGroupDetails);
  });
```

#### [](#onecx-extensions-slot)OneCX Extensions Slot

The `onecx-shell-extensions` slot is a dedicated slot designed for hosting extension components that enhance Shell UI functionality.

##### [](#purpose)Purpose

The extensions slot provides a standardized integration point for example such as:

* **Utility Components:** Tools and helpers
* **Custom Integrations:** Third-party or custom micro frontend extensions

##### [](#integration)Integration

Extension components are registered through the OneCX slot configuration system and loaded dynamically.

##### [](#configuration)Configuration

Extensions are defined in the slot configuration and can be managed through the OneCX Workspace UI or configured in the helm values yaml file.

Each extension component loaded into the `onecx-shell-extensions` slot receives standard slot inputs and can emit events back to the shell through the OneCX Topic event system.

##### [](#accessibility-rules)Accessibility rules

The extensions slot is rendered with a size of 0 x 0 pixels and `overflow: hidden`, so that it takes no space in the layout. It is not hidden with `display: none`, `visibility: hidden` or the `hidden` attribute, because live regions such as the toast container must stay rendered to be announced by screen readers. Therefore, a component in this slot must be one of:

* **Non-visual:** it renders nothing visible, for example a service, an event listener or a live region that only announces messages.
* **Fixed overlay:** everything it shows is positioned with `position: fixed` (or rendered into an overlay container outside the slot, such as the CDK overlay), like the Shell Toast Remote Component.

Never place focusable content (links, buttons, form fields, elements with `tabindex`) in normal flow inside the slot. It would be clipped and invisible, but keyboard users could still tab to it and lose track of the focus (WCAG 2.4.7 Focus Visible, 2.4.11 Focus Not Obscured).

Extensions that animate (for example overlays that slide or fade in) must respect `prefers-reduced-motion: reduce`. The shell stops CSS animations and transitions for this preference globally (except inline styles, ID-based selectors and `!important` declarations); see [Reduced Motion](#reduced-motion).

#### [](#shell-toast-remote-component)Shell Toast Remote Component

The Shell Toast component provides a centralized, application-wide notification system for displaying messages across the OneCX Shell and all loaded micro frontends.

##### [](#overview-3)Overview

`OneCXShellToastComponent` is a standalone remote component that can be embedded as a web component. It integrates with the OneCX messaging infrastructure to display toast notifications using PrimeNG components.

**Key Features:**

* Centralized message handling for all micro frontends
* PrimeNG Toast integration
* Automatic subscription to portal-wide messages
* Translation support for internationalization
* Word-wrap styling for long messages

##### [](#setup-and-configuration)Setup and Configuration

To enable toast messages by using the `OneCXShellToastComponent`, it must be configured in the `onecx-shell-extensions` slot. This ensures that the toast container is available globally for all micro frontends.

**Configuration Steps:**

1. Register the `onecx-shell-extensions` slot in the slot configuration of your workspace
2. Assign the `OneCXShellToastComponent` to the `onecx-shell-extensions` slot
3. The component will automatically subscribe to the `PortalMessageService` message stream

Once configured in the extensions slot, any micro frontend can send messages through the `PortalMessageService`, and they will be displayed as toast notifications to the user.

##### [](#toast-timing-policy)Toast Timing Policy

To meet WCAG 2.2.1 (Timing Adjustable) and 4.1.3 (Status Messages), the shell applies a timing policy to every toast:

* `error`, `warn` and `warning` toasts are sticky: they stay until the user closes them. An app-provided `life` or `sticky: false` is ignored.
* `info` and `success` toasts use the app-provided `life`, or 10 seconds if none is set. `sticky: true` is honoured.
* Hovering a toast or moving keyboard focus into it pauses its timer; the timer restarts when the pointer or focus leaves the toast.
* Pressing `Escape` while a toast has focus closes that toast. Toasts sent with `closable: false` have no close button, so `Escape` does nothing for them.
* Hovering and keyboard focus are tracked separately: the timer stays paused while the pointer is over the toast or the focus is inside it.
* Identical toasts that are already open are not shown again.

#### [](#reduced-motion)Reduced Motion

If the user enables the operating system setting to reduce motion (`prefers-reduced-motion: reduce`), the shell:

* stops CSS animations and sets CSS transitions to 0 ms for the whole page (`global-styles.scss`), so elements jump directly to their end state. The reset uses ID-level specificity instead of `!important`, so it overrides class- and element-based rules of components and PrimeNG, but not inline styles, ID-based selectors or `!important` declarations in micro frontends,
* shows the start-up splash as a static ring without rotation, colour cycling or fade,
* shows the main region loading indicator as a static ring with the visible text "Loading". The loading state is still announced once to screen readers.

Toast messages are still displayed and announced in this mode.

The reset covers CSS only. Animations started from JavaScript (for example the Web Animations API, `element.animate()` or `@angular/animations`) in micro frontends are not affected. Micro frontends that animate this way must check the preference themselves, for example with `window.matchMedia('(prefers-reduced-motion: reduce)')`, and skip or shorten the animation.

### [](#shell-version-information)Shell Version Information

### [](#shell-version-information)Shell Version Information

The shell supports a range of Angular versions across all environments. Supported package versions in any environment can be checked using the methods described below.

#### [](#primary-method-about-page)Primary Method: About Page

The preferred method to check shell version information is through the **About page** in the Shell UI. The About page can be accessed by appending `/onecx-shell/about-shell` to your application’s base URL:

`<application-base-url>/onecx-shell/about-shell`

**Examples:**

* Base URL: `<https://myDomain.com/admin>` → About page: `<https://myDomain.com/onecx-shell/about-shell>`
* Base URL: `<https://myDomain.com/portal/admin>` → About page: `<https://myDomain.com/portal/onecx-shell/about-shell>`

The About page displays comprehensive version information for all supported packages and can be accessed in any environment to verify deployed versions.

| |  The About page is only available in newer versions of the Shell. If you encounter an error when loading the page, please use the alternative Browser DevTools method described below. |
| ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |

#### [](#alternative-method-browser-devtools)Alternative Method: Browser DevTools

You can also use the browser’s Developer Tools to access version information:

1. Open your browser’s Developer Tools
2. Navigate to the Console tab
3. Execute the following command:  
```bash  
window['onecxWebpackContainer']  
```
4. Expand `default` and `angular-core`

This will display a list of all Angular versions that the shell is supporting. The displayed versions represent the maximum supported versions for each major Angular version - **any version less than or equal to the shown version (within the same major) is supported**.

![shell version entries](_images/shell_version_entries.png) 

#### [](#angular-libs-version-compatibility)Angular - Libs Version Compatibility

The following table outlines the compatibility between OneCX library versions and their corresponding Angular framework versions:

| OneCX Libs | Angular |
| ---------- | ------- |
| v5         | 18      |
| v6         | 19      |
| v7         | 20      |
| v8         | 21      |

| |  The major Angular version in the application determines which OneCX library version should be used. While all versions within the major are compatible, it is **recommended to use the lowest possible OneCX library version** that provides the required features and fixes. |
| -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |

For further details on version compatibility, refer to the following resources:

* [OneCX Compatibility Documentation](../onecx-portal-ui-libs/onecx-compatibility.html)
* [Troubleshooting for Shell Issues](../docs-guides-ui/troubleshooting/shell-compatibility.html)

#### [](#react-libs-version-compatibility)React - Libs Version Compatibility

The following table outlines the compatibility between OneCX library versions and their corresponding React framework versions:

| OneCX Libs | React |
| ---------- | ----- |
| v8         | 19    |

| |  The major React version in the application determines which OneCX library version should be used. While all versions within the major are compatible, it is **recommended to use the lowest possible OneCX library version** that provides the required features and fixes. |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |

For further details on version compatibility, refer to the following resources:

* [OneCX Compatibility Documentation](../onecx-portal-ui-libs/onecx-compatibility.html)
* [Troubleshooting for Shell Issues](../docs-guides-ui/troubleshooting/shell-compatibility.html)

### [](#upgrading-the-shell)Upgrading the Shell

Upgrading the OneCX Shell means moving to a newer OneCX library major version in step with the Angular version it supports. Use the Angular - Libs Version Compatibility table above to choose the target library version, then follow the library migration guide for your target Angular version.

#### [](#library-migration-guides)Library Migration Guides

OneCX ships a migration guide for each Angular major-version transition. Complete the steps in the guide that matches the Angular version you are upgrading to:

* [Migrate from Angular 18 to Angular 19 (libs v6)](../onecx-portal-ui-libs/migrations/angular-19/index.html)
* [Migrate from Angular 19 to Angular 20 (libs v7)](../onecx-portal-ui-libs/migrations/angular-20/index.html)
* [Migrate from Angular 20 to Angular 21 (libs v8)](../onecx-portal-ui-libs/migrations/angular-21/index.html)

### [](#module-federation-runtime-plugin)Module Federation Runtime Plugin

The Shell UI registers a Module Federation runtime plugin from `src/main.ts`. It aligns shared package versions between applications for configured package groups.

| |  Only apps whose Module Federation runtime is built on @module-federation/enhanced invoke these hooks. |
| -------------------------------------------------------------------------------------------------------- |

#### [](#runtime-configuration)Runtime Configuration

The Docker image exposes `MF_PLUGIN_ALLOWED_PACKAGE_GROUPS` through `CONFIG_ENV_LIST`. The image injects its value into `assets/env.json`. At startup, before registering the plugin or loading preloaders, the Shell reads this file once and stores the parsed package groups in `window._mfShareResolution_.allowedPackageGroups`.

Set the variable to a comma- or whitespace-separated list of package names or groups. For example:

```yaml
env:
  - name: MF_PLUGIN_ALLOWED_PACKAGE_GROUPS
    value: "@onecx, primeng"
```

The generated runtime configuration contains the value as a string:

```json
{
  "MF_PLUGIN_ALLOWED_PACKAGE_GROUPS": "@onecx, primeng"
}
```

The loader splits this value into `@onecx` and `primeng`. A package matches when its full name or its first path segment matches a configured entry. For example, `@onecx` matches `@onecx/angular-utils`, and `primeng` matches `primeng/button`.

Only packages that match a configured entry are processed by the plugin. Packages that do not match are left to normal Module Federation behavior. If loading `assets/env.json` fails, the loader logs a warning and uses an empty list, so no packages are selected for plugin processing.

#### [](#version-alignment-behavior)Version Alignment Behavior

The plugin groups shared packages by their first path segment: `@onecx/angular-utils` belongs to `@onecx`, and `primeng/button` belongs to `primeng`. Only configured packages with a string `requiredVersion` starting with `^` are tracked for alignment; packages with exact versions or other range syntax are left to Module Federation.

During `beforeInit`, it records packages from the app whose `requiredVersion` starts with `^`. Packages with exact versions or other range syntax are not included in alignment. During `beforeLoadShare`, the plugin:

1. Looks at loading or loaded versions (including packages that already have a resolved module) of the requested package in the current share scope.
2. Keeps candidates whose major version matches the app’s section requirement, then checks them from highest to lowest.
3. Accepts the first candidate version registered for every tracked package required by the requesting app in that section.
4. Sets the requested package’s `requiredVersion` to that exact version. The result is cached by app and section and reused for later package loads.

If no complete candidate is currently loading or loaded, the plugin does not cache a result; a later `beforeLoadShare` call may retry. If the requesting app’s own version is higher than the selected candidate, the plugin logs a warning, caches a skip for that app and section, and leaves resolution to Module Federation. A successfully selected candidate is cached for the app and section, so subsequent package loads reuse that choice.

#### [](#singleton-packages)Singleton Packages

The plugin changes `shareInfo.shareConfig.requiredVersion` in `beforeLoadShare`. This requirement influences normal non-singleton version selection. Module Federation can select a singleton according to its singleton strategy regardless of this requirement; the current plugin does not implement a `resolveShare` override to force singleton selection.

#### [](#runtime-hooks)Runtime Hooks

The plugin implements three hooks:

* `beforeInit` \- records, per app, which shared packages belong to an allowed group and declare a caret (`^`) `requiredVersion`, grouped by section. This is bookkeeping only; no version is picked here.
* `beforeLoadShare` \- for each package about to load, finds (or reuses a cached) best candidate version for its section and overrides this app’s `requiredVersion` for that package to the exact candidate version.
* `errorLoadShare` \- logs every shared package load failure, regardless of the allowlist, so failures are never silent.

These are the only hooks currently implemented by the plugin.

#### [](#troubleshooting)Troubleshooting

* **A package is not aligned:** confirm its package name or group is listed in `MF_PLUGIN_ALLOWED_PACKAGE_GROUPS`, its `requiredVersion` starts with `^`, and a complete candidate version is loading or loaded.
* **No packages are processed:** check the value injected into `assets/env.json` and confirm the package/group matching the shared package name.
* **A package uses a version different from the alignment choice:** check whether it is configured as a singleton; the plugin does not override singleton selection with `resolveShare`.

### [](#application-styles)Application Styles

When a user opens an application, the Shell loads the `styles.css` of the application and shows the application once the styles are applied. An application without `styles.css`, or with a failed request for it, opens without these styles.

#### [](#timeout)Timeout

`STYLES_LOAD_TIMEOUT_MS` limits how long the Shell waits for the styles, in milliseconds. The default is `5000`.

```yaml
env:
  - name: STYLES_LOAD_TIMEOUT_MS
    value: "3000"
```

After this time the Shell logs the error `The styles of <appId> did not load within 3000 ms` in the browser console and opens the application without the styles. Styles that arrive later are still applied.

The value has to be a number between 1 and 2147483647\. The Shell uses the default for any other value, so the timeout cannot be turned off with `0`.

### [](#focus-ring-baseline)Focus ring baseline

The shell ships a global focus-ring baseline (`focus-ring.scss`, part of `global-styles`) for keyboard focus (`:focus-visible`) on links, buttons, form controls and elements with a `tabindex`. It is defined with `:where()` and therefore has lowest specificity (one pseudo-class): any focus style of a remote application or component overrides it. A remote rule written at the same specificity, such as a single class like `.p-button:focus-visible`, ties with the baseline and wins by stylesheet order: the shell’s global styles load once at startup, so a stylesheet a remote adds afterwards overrides the ring.

The halo is part of the ring: it fills the offset gap and replaces any resting `box-shadow` of the focused element for as long as it keeps focus. Give an element its own `:focus-visible` style to keep a resting shadow while it is focused.

Remote authors can adjust the ring with CSS custom properties on `:root` or any ancestor:

| Token                               | Default                                                  | Purpose                                                              |
| ----------------------------------- | -------------------------------------------------------- | -------------------------------------------------------------------- |
| \--p-focus-ring-width               | 2px                                                      | Outline width                                                        |
| \--p-focus-ring-offset              | 2px                                                      | Gap between element and outline                                      |
| \--p-onecx-focus-ring-color         | var(--primary-color, var(--primary-color-default))       | Ring colour (at least 3:1 against the surrounding surface)           |
| \--p-onecx-focus-ring-inverse-color | var(--content-bg-color, var(--content-bg-color-default)) | Halo filling the offset gap, keeps the ring visible on dark surfaces |

In forced-colors mode the ring uses the system `Highlight` colour and the halo is removed. The tokens are expected to be provided by the shared theme preset of the OneCX libs; until then the workspace theme colours apply, and a theme that sets neither of them falls through to the `-default` palette of the libs theme preset, so a keyboard focus indicator is always present.
