# Expose Library Assets in Angular Applications

This page covers exposing the static assets of the OneCX libraries an Angular application depends on. See [Expose Library Assets](../expose-library-assets.html) for why this matters.

If the application uses OneCX libraries, confirm their assets (e.g. i18n files) are exposed and available in the build output — otherwise assets shipped by those libraries are missing. Nx workspaces commonly configure the assets array in the application’s `project.json`; Angular CLI workspaces configure the same assets array under the project’s build target in `angular.json`.

Nx project.json assets configuration

```json
...
  "build": {
    ...
    "assets": [
      ...
      // @onecx/portal-integration-angular
      {
        "glob": "**/*",
        "input": "node_modules/@onecx/portal-integration-angular/assets/",
        "output": "/onecx-portal-lib/assets/"
      },
      // @onecx/angular-accelerator
      {
        "glob": "**/*",
        "input": "./node_modules/@onecx/angular-accelerator/assets/",
        "output": "/onecx-angular-accelerator/assets/"
      },
      // @onecx/angular-utils
      {
        "glob": "**/*",
        "input": "./node_modules/@onecx/angular-utils/assets/",
        "output": "/onecx-angular-utils/assets/"
      },
      ...
    ],
    ...
  }
...
```

Angular CLI angular.json assets configuration

```json
...
  "projects": {
    "<project-name>": {
      ...
      "architect": {
        "build": {
          "options": {
            ...
            "assets": [
              ...
              // @onecx/portal-integration-angular
              {
                "glob": "**/*",
                "input": "node_modules/@onecx/portal-integration-angular/assets/",
                "output": "/onecx-portal-lib/assets/"
              },
              // @onecx/angular-accelerator
              {
                "glob": "**/*",
                "input": "./node_modules/@onecx/angular-accelerator/assets/",
                "output": "/onecx-angular-accelerator/assets/"
              },
              // @onecx/angular-utils
              {
                "glob": "**/*",
                "input": "./node_modules/@onecx/angular-utils/assets/",
                "output": "/onecx-angular-utils/assets/"
              },
              ...
            ]
          }
        }
      }
    }
  }
...
```

## [](#angular-webpack-import-meta)Webpack Configuration for importMeta

The application (and shared OneCX libraries such as `@onecx/angular-accelerator`) resolves translation paths from `import.meta.url`, relative to the URL the code was loaded from (e.g. with `provideTranslationPathFromMeta(import.meta.url, …​)` from `@onecx/angular-utils`). For this to work, webpack must leave `import.meta.url` to the browser instead of replacing it with the local file path at build time. Otherwise translations are missing and the following error is logged:

Cannot construct translation path from local file path. Please check whether the webpack configuration for importMeta is correct: https://webpack.js.org/configuration/module/#moduleparserjavascriptimportmeta

Disable the `importMeta` parser option in `module.exports` of the application’s `webpack.config.js`:

webpack.config.js

```javascript
module.exports = {
  ...config,
  module: { parser: { javascript: { importMeta: false } } },
  ...
}
```

See [Provide the translation path](../../../angular/translation/multi-language-setup.html#provide-translation-path) for how an application provides its own translation path.
