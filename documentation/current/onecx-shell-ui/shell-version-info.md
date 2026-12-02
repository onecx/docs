# undefined

### [](#shell-version-information)Shell Version Information

The shell supports a range of Angular versions across all environments. Supported package versions in any environment can be checked using the methods described below.

#### [](#%5Fprimary%5Fmethod%5Fabout%5Fpage)Primary Method: About Page

The preferred method to check shell version information is through the **About page** in the Shell UI. The About page can be accessed by appending `/onecx-shell/about-shell` to your application’s base URL:

`<application-base-url>/onecx-shell/about-shell`

**Examples:**

* Base URL: `<https://myDomain.com/admin>` → About page: `<https://myDomain.com/onecx-shell/about-shell>`
* Base URL: `<https://myDomain.com/portal/admin>` → About page: `<https://myDomain.com/portal/onecx-shell/about-shell>`

The About page displays comprehensive version information for all supported packages and can be accessed in any environment to verify deployed versions.

| |  The About page is only available in newer versions of the Shell. If you encounter an error when loading the page, please use the alternative Browser DevTools method described below. |
| ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |

#### [](#%5Falternative%5Fmethod%5Fbrowser%5Fdevtools)Alternative Method: Browser DevTools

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

#### [](#%5Fangular%5Flibs%5Fversion%5Fcompatibility)Angular - Libs Version Compatibility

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

#### [](#%5Freact%5Flibs%5Fversion%5Fcompatibility)React - Libs Version Compatibility

The following table outlines the compatibility between OneCX library versions and their corresponding React framework versions:

| OneCX Libs | React |
| ---------- | ----- |
| v8         | 19    |

| |  The major React version in the application determines which OneCX library version should be used. While all versions within the major are compatible, it is **recommended to use the lowest possible OneCX library version** that provides the required features and fixes. |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |

For further details on version compatibility, refer to the following resources:

* [OneCX Compatibility Documentation](../onecx-portal-ui-libs/onecx-compatibility.html)
* [Troubleshooting for Shell Issues](../docs-guides-ui/troubleshooting/shell-compatibility.html)

### [](#%5Fupgrading%5Fthe%5Fshell)Upgrading the Shell

Upgrading the OneCX Shell means moving to a newer OneCX library major version in step with the Angular version it supports. Use the Angular - Libs Version Compatibility table above to choose the target library version, then follow the library migration guide for your target Angular version.

#### [](#%5Flibrary%5Fmigration%5Fguides)Library Migration Guides

OneCX ships a migration guide for each Angular major-version transition. Complete the steps in the guide that matches the Angular version you are upgrading to:

* [Migrate from Angular 18 to Angular 19 (libs v6)](../onecx-portal-ui-libs/migrations/angular-19/index.html)
* [Migrate from Angular 19 to Angular 20 (libs v7)](../onecx-portal-ui-libs/migrations/angular-20/index.html)
* [Migrate from Angular 20 to Angular 21 (libs v8)](../onecx-portal-ui-libs/migrations/angular-21/index.html)
