# Create a React UI App

What is a UI App?

A UI App is a microfrontend application built using modern web technologies such as [Angular](https://angular.de/) or [React](https://reactjs.org/). Such application is designed to seamlessly integrate with the OneCX platform, providing a consistent user experience across different modules and features.  
Within the OneCX ecosystem, a UI App typically serves as the **front-end interface** for users to interact with various functionalities offered by OneCX. It can be a standalone application or part of a larger suite of applications, and it communicates with backend services to fetch and display data, handle user inputs, and perform various operations.

| |  The UI App created with the OneCX App Generator is only the base of a functional UI application. You will need to further develop and customize the application to meet your specific requirements and business logic. |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |

## [](#generate-a-react-ui-app)Generate a React UI App

The React generator supports different templates and configurations. The creation of a new workspace takes a while, as the generator sets up a complete React application with all necessary dependencies and configurations.

Generate the React UI App with following commands

```bash
npx <namespace>/create-workspace react <product> [--appPrefix=<prefix>] [--ci=<none|github|gitlab>]
cd <product>
npm install
```

with:

| _<namespace>_  | The base namespace of the project where the application is part of.For the OneCX, use @onecx.                                                                                                                         |
| -------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| _<flavor>_     | angular, ngrx, standalone-ngrx or react.                                                                                                                                                                              |
| _<product>_    | The technical base name of the application (product) for a certain business case.E.g. bookstore for an application named "Book Store".                                                                                |
| _\--appPrefix_ | Optional application prefix, default empty. Use \--appPrefix=onecx for legacy application naming, \--appPrefix=acme for a custom prefix, or\--appPrefix="" for explicitly empty. Do not include a trailing separator. |
| _\--ci_        | Optional pipeline for the new repository: none (default), github or gitlab. See [Continuous Integration](../continuous-integration.html).                                                                             |

The generator creates a new directory with the specified product name and sets up the OneCX React UI App according to the chosen template. Please note that the product name from your command is used as base of some essential application parts as following:

### [](#create-the-app-in-the-current-folder)Create the App in the Current Folder

The command above creates a new folder `<product>`. Add `--directory=.` to put the files of the App directly into the current folder, for example an empty, freshly cloned repository. `.` is the only supported value.

```bash
cd <repository>
npx @onecx/create-workspace react <product> --directory=.
```

* The folder may contain `.git`, `README.md`, `LICENSE`, `.gitignore` and `.gitattributes`. With any other entry the command stops and names it before anything is generated.
* `LICENSE` and `.gitattributes` are kept. `.gitignore` contains the generated rules followed by your rules. `README.md` contains the generated text followed by your text.
* An existing repository and its history are kept. A folder without `.git` gets a repository.
* The App is generated in a temporary `create-workspace-tmp-*` subfolder and then moved up. A failed generation removes it and leaves the folder as it was. If you interrupt the command, delete that subfolder yourself. If moving the files fails and cannot be undone, the subfolder is kept and the error names it. Previous files that could not be restored are in its `.previous` folder.

### [](#key-naming-conventions)Key Naming Conventions

`appPrefix` defaults to the empty string. Use `--appPrefix=onecx` for legacy application naming, `--appPrefix=acme` for custom naming, or `--appPrefix=""`for an explicitly empty prefix. Separated forms (`--appPrefix acme`,`--appPrefix ""`) also work. Prefixes are lowercase kebab-case without a trailing separator. For `orders`, omitted/empty produces `orders-ui` and `orders-bff`;`onecx` produces `onecx-orders-ui` and `onecx-orders-bff`;`acme` produces `acme-orders-ui` and `acme-orders-bff`.

For product `orders` with `--appPrefix=acme`:

* `acme-orders-ui`  
Project name  
Helm chart name for deployment and microservice registration in OneCX
* `acmeOrdersUi`  
Identifier-safe federation remote name, matching operator metadata
* `./AcmeOrdersUiModule`  
Federation exposed identifier pointing to `src/bootstrap.ts`
* `acme-orders-ui-component`  
Tag name for integration the web component into the DOM
* `onecx-apps/acme-orders-ui`  
Repository name for docker image repository
* `dist/acme-orders-ui/`  
Build output and Docker COPY source
* `<http://acme-orders-bff:8080/>`  
Default Docker, development proxy (`/bff`) and OpenAPI BFF destination
* `onecx-<product>` / `/onecx-<product>` / `/mfe/onecx-<product>/`  
Existing product registration, product base path and asset base are unchanged, independent of application prefix.

Workspace directories and OneCX framework packages/APIs are unchanged.

Direct generator usage also supports the option:

```bash
nx g @onecx/react-generator:react orders --appPrefix=acme --non-interactive
```

The `--ci` option adds a [CI pipeline](../continuous-integration.html) to the new repository.

Next step may [create a feature module](create-feature.html).

| |  The generated app contains the dependency for the OneCX React Generator (@onecx/react-generator).This allows you to easily add new features, components, and services within your app’s user interface using the OneCX React Generator functions. |
| ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |

## [](#integrate-ui-app-into-onecx)Integrate UI App into OneCX

After the generation, you need to integrate the generated App into the local running OneCX. This involves adding the search component to the routing configuration of the feature module and ensuring that it is properly linked to the rest of the application.

| |  It is recommended to use the mechanism of OneCX Local environment to integrate the generated UI App into the running OneCX environment. Follow the guide in [Extend OneCX](../../onecx-local-env/extend/extend.html). |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |

Steps for integration:

* Start the application with a dedicated port  
```bash  
npm run start -- --port=6023 --publicHost=http://localhost:6023  
```
* Integrate the application into running OneCX environment with this port  
```bash  
./toggle-mfes.sh -a bookstore:6023  
```
* Add necessary data to the backend to be able to call the search component  
(product, permissions, workspace registration, menu entry, etc.)
* After making these changes, reload the OneCX UI and navigate to the search component route

## [](#example)Example

The following commands create a new workspace directory named "bookstore" with the necessary structure and configurations for a OneCX React UI App. The generator sets up a complete [React](https://reactjs.org/) application with all necessary dependencies and configurations.

Create a UI App named "bookstore" (product)

```bash
npx @onecx/create-workspace react bookstore
cd bookstore
npm install
```
