# Platform &amp; Package Compatibility Requirements

Before an application can be loaded by the OneCX shell, it must satisfy a baseline of platform and package compatibility constraints.

## [](#angular-version-compatibility)Angular Version Compatibility

The application’s Angular version must be equal to or lower than the version used by the shell (or, for shell-loaded technology preloaders, the respective preloader).

* Check the shell version and ensure the app uses an equal or lower Angular version. See [Shell Version Information](../../../onecx-shell-ui/onecx-shell-ui-docs.html#shell-version-information) for how to check the shell’s supported version.
* To see which package versions the running shell actually shares, see [Inspect the shell’s shared packages in the browser](../../troubleshooting/shell-compatibility.html#devtools-inspection).

__Table 1\. Compatible package versions for Angular 18 (libs version 5.x)__
| Package             | Compatible Versions |
| ------------------- | ------------------- |
| @ngx-translate/core | ^15.0.0             |
| ngx-build-plus      | ^18.0.0             |
| primeng             | ^17.18.0            |

__Table 2\. Compatible package versions for Angular 19 (libs version 6.x)__
| Package             | Compatible Versions |
| ------------------- | ------------------- |
| @ngx-translate/core | ^16.0.0             |
| ngx-build-plus      | ^19.0.0             |
| primeng             | ^19.0.0             |

__Table 3\. Compatible package versions for Angular 20 (libs version 7.x)__
| Package             | Compatible Versions |
| ------------------- | ------------------- |
| @ngx-translate/core | ^17.0.0             |
| ngx-build-plus      | ^20.0.0             |
| primeng             | ^20.3.0             |

__Table 4\. Compatible package versions for Angular 21 (libs version 8.x)__
| Package             | Compatible Versions |
| ------------------- | ------------------- |
| @ngx-translate/core | ^17.0.0             |
| ngx-build-plus      | ^21.0.0             |
| primeng             | ^21.0.0             |

## [](#react-version-compatibility)React Version Compatibility

The shell loads React applications through its React 19 preloader, so a React application must use React 19, in a version equal to or lower than the one provided by the shell. The OneCX React libraries (`@onecx/react-*`) are available from libs version 8.x and require React 19.

* Check the shell version and ensure the app uses an equal or lower React version. See [Shell Version Information](../../../onecx-shell-ui/onecx-shell-ui-docs.html#shell-version-information) for how to check the shell’s supported version.

__Table 5\. Compatible package versions for React 19 (libs version 8.x and 9.x)__
| Package       | Compatible Versions |
| ------------- | ------------------- |
| react         | ^19.2.4             |
| react-dom     | ^19.2.4             |
| react-router  | ^7.13.0             |
| react-i18next | ^16.5.4             |
| primereact    | 10.9.7              |

## [](#package-sharing-convention)Package Sharing Convention

Use the caret (`^`) range for all shared package versions in `package.json`, except `rxjs`, which should use tilde (`~`).

See [Configure Remote Package Sharing](configure-remote-package-sharing.html) for the list of packages that must be shared and the recommended utility for applying OneCX sharing settings.
