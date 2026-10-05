# Architecture

AWT separates installed package metadata, package execution, HTTP dispatch, and response delivery. The bootstrap connects these parts for both web and CLI entry points.

## Request lifecycle

```mermaid
flowchart TD
    Entry[public/index.php or awt] --> Paths[Directory constants and configuration]
    Paths --> Boot[Autoloading, errors, settings, events]
    Boot --> Repo[PackageRepository and PackageService]
    Repo --> Load[RuntimeLoader and RuntimeCreator]
    Load --> Order[RuntimeOrchestrator: dependencies and cycles]
    Order --> Exec[RuntimeExecutor: package and linked lifecycles]
    Exec --> Routes[Collect package and built-in routes]
    Routes --> Mode{Web or CLI}
    Mode -->|Web| Match[RouterManager matches path]
    Match --> Action[Middleware, context, controller action]
    Action --> Output[View, Redirect, or Response]
    Mode -->|CLI| Command[CLIHandler executes command]
```

`public/index.php` and the root `awt` script define BASE_PATH, load the directory map, and require bootstrap/boot.php. The directory map creates required writable runtime directories. Boot loads PHP configuration, registers autoload/error callbacks, initializes settings, creates routing/event services, exposes settings through shared state, and starts package loading. CLIHandler exists before package startup so packages can add commands.

PackageRepository reads installed database metadata. PackageService returns InstalledPackage objects. RuntimeLoader selects active executable packages; type-0 library/metadata dependencies are validated without executing main.php. RuntimeCreator turns package objects into runtime state.

RuntimeOrchestrator validates dependencies and execution cycles. RuntimeExecutor loads main.php through ObjectHandler and executes `environmentSetup() → setup() → main()`. Explicit waits resolve at the environment/setup boundary. Each linked runtime component has its own flags and wait list. Shared/passable registries survive package boundaries for the current request.

After execution, package router APIs contribute their routes. Built-in routes add storage downloads and package assets. CLI stops before HTTP routing and enters command dispatch. Web routing returns the first matching controller result: Redirect emits Location and exits; Response sends through its MIME sender and exits; View renders HTML. A rendered view also records the last navigation location.

## Responsibility map

| Area | Responsibility | Reference entry |
| --- | --- | --- |
| Package metadata | Installed state, manifests, dependencies | [PackageService](core/package/model/service/PackageService.md) |
| Runtime | Lifecycle, scheduling, flags, registries | [RuntimeExecutor](core/runtime/RuntimeExecutor.md) |
| Routing | Match URL segments and invoke actions | [Router](core/router/Router.md) |
| Presentation | Bundle, DOM, server-side template compilation | [View](core/view/View.md) |
| Responses | Status, headers, MIME choice, delivery | [Response](core/response/Response.md) |
| Data | SQL construction/execution/cache and model behavior | [DatabaseManager](core/database/DatabaseManager.md) |
| VFS | Resource lookup, public assets, storage, transient/cache files | [Storage](core/vfs/storage/Storage.md) |
| Integration | Events, context, delayed construction | [EventDispatcher](core/event/EventDispatcher.md) |

## File organization and compatibility

Namespace autoloading first tries CLASSES and then PACKAGES. File-based runtime discovery and controller factories can load explicitly chosen paths. `main.php` remains the executable package entry point.

Native `runtime\` classes are the bootstrap engine. Existing `packages\runtime\api` subclasses are accepted through LegacyRuntimeAdapter. The nested `installer/interfaces/installer` source tree contains historical duplicates of canonical installer names; normal autoloading selects the canonical namespace path. Loading both definitions would collide.

The configured application database is used by real bootstrap. Standalone regression suites use temporary storage/SQLite; integration suites also need the sample package. This matters when choosing a verification command.

## Example: one request

For `/hello/Ada?format=json`, RouterManager parses the path `/hello/Ada`. A Router registered as `/hello/{name}` matches `['name' => 'Ada']`, invokes `hello($params)`, and receives a Response. Returning `Response::make()->data(['greeting' => 'Hello Ada'])->asJson()` produces:

```json
{
  "status": 200,
  "message": "OK",
  "data": {"greeting": "Hello Ada"}
}
```

No template compilation is needed for this action. An HTML action would instead prepare a View and return it for bootstrap rendering.
