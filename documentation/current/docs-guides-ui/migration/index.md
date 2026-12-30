# Migrating an Existing App

This section covers bringing an existing Angular application to OneCX. Pick the branch that matches your starting point.

## [](#start-from-vanilla)Start from a vanilla app

Use this branch when the application is not yet a OneCX app. Pick the guide that matches the OneCX platform library version you are integrating against.

* [Migrate a vanilla Angular app to OneCX](vanilla-to-onecx-angular.html) — targets Angular 21 and OneCX UI libraries v8, and cross-links into the setup pages rather than restating their steps. Use it when the app can be brought up on Angular 21 directly. To move the app further afterwards, follow the upgrade guides below, starting with Angular 22.
* [Migrate vanilla Angular apps to OneCX (legacy)](vanilla-to-onecx-angular-legacy.html) — targets Angular 18 and OneCX UI libraries v5\. Use it only if the app must be integrated with OneCX while it is still on Angular 18; then follow the upgrade guides below, starting with Angular 19\. An app that is already on Angular 19 or later should not use this guide, because the guide’s dependencies require Angular 18 — bring it to Angular 21 first and then use the guide above. The version-specific guides below assume the app is already a OneCX app.

## [](#upgrade-an-existing-onecx-app)Upgrade an existing OneCX app

Use this branch when the application is already a OneCX app and needs to be upgraded across OneCX platform library versions. Each Angular major version requires a specific major version of the OneCX UI libraries, so upgrade one version at a time and follow the guide for each version you are moving to:

| Angular version | OneCX UI libraries | Guide                                                                                |
| --------------- | ------------------ | ------------------------------------------------------------------------------------ |
| 19              | v6                 | [Upgrade to Angular 19](../../onecx-portal-ui-libs/migrations/angular-19/index.html) |
| 20              | v7                 | [Upgrade to Angular 20](../../onecx-portal-ui-libs/migrations/angular-20/index.html) |
| 21              | v8                 | [Upgrade to Angular 21](../../onecx-portal-ui-libs/migrations/angular-21/index.html) |
| 22              | v9                 | [Upgrade to Angular 22](../../onecx-portal-ui-libs/migrations/angular-22/index.html) |

| |  Angular 23 is not yet supported by OneCX, and OneCX platform libraries v10 is not released. When they are, a guide will be added here and linked from the table above. |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
