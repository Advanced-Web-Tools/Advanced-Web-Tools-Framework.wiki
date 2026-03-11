# Package Initialization and Execution System — Technical Reference

> **Applies to:** Framework Core · Package/Runtime Layer · v1.0  
> **Namespaces:** `packages\`, `packages\runtime\`, `packages\runtime\api\`, `packages\runtime\handler\`, `packages\manager\`  
> **Entry points:** `index.php` (web), `cli.php` (CLI)  
> **Last updated:** 2026

---

## Table of Contents

1. [Overview](#1-overview)
2. [Architecture](#2-architecture)
   - 2.1 [Design Principles](#21-design-principles)
   - 2.2 [Class Hierarchy](#22-class-hierarchy)
   - 2.3 [Component Map](#23-component-map)
3. [Package Model](#3-package-model)
   - 3.1 [Package](#31-package)
   - 3.2 [Runtime](#32-runtime)
   - 3.3 [ManifestReader](#33-manifestreader)
   - 3.4 [EPackageType](#34-epackagetype)
   - 3.5 [EPackageStatus](#35-epackagestatus)
4. [Runtime API Layer](#4-runtime-api-layer)
   - 4.1 [IRuntime](#41-iruntime)
   - 4.2 [RuntimeAPI](#42-runtimeapi)
   - 4.3 [RuntimeControllerAPI](#43-runtimecontrollerapi)
   - 4.4 [RuntimeLinkerAPI](#44-runtimelinkerapi)
   - 4.5 [RuntimeRouterAPI](#45-runtimerouterapi)
5. [Flags System](#5-flags-system)
   - 5.1 [ERuntimeFlags Reference](#51-eruntimeflags-reference)
   - 5.2 [How Flags Are Processed](#52-how-flags-are-processed)
6. [Runtime Lifecycle](#6-runtime-lifecycle)
   - 6.1 [Phase 1: environmentSetup()](#61-phase-1-environmentsetup)
   - 6.2 [Phase 2: setup()](#62-phase-2-setup)
   - 6.3 [Phase 3: main()](#63-phase-3-main)
   - 6.4 [Full Lifecycle Trace](#64-full-lifecycle-trace)
7. [RuntimeHandler](#7-runtimehandler)
   - 7.1 [runtimeCreator()](#71-runtimecreator)
   - 7.2 [execute()](#72-execute)
   - 7.3 [Linker Recursion](#73-linker-recursion)
   - 7.4 [Shared Objects](#74-shared-objects)
   - 7.5 [Passable Instances](#75-passable-instances)
8. [PackageManager](#8-packagemanager)
9. [Loader](#9-loader)
   - 9.1 [Package Discovery](#91-package-discovery)
   - 9.2 [Load Loop](#92-load-loop)
   - 9.3 [Dependency Waiting (WaitForPackage)](#93-dependency-waiting-waitforpackage)
   - 9.4 [Circular Dependency Detection](#94-circular-dependency-detection)
10. [Error Handling](#10-error-handling)
    - 10.1 [RuntimeExceptions](#101-runtimeexceptions)
    - 10.2 [ERuntimeExceptions Reference](#102-eruntimeexceptions-reference)
11. [Shared Objects and Passable Instances](#11-shared-objects-and-passable-instances)
    - 11.1 [Shared Objects](#111-shared-objects)
    - 11.2 [Passable Instances](#112-passable-instances)
    - 11.3 [Differences](#113-differences)
12. [Entry Points](#12-entry-points)
    - 12.1 [Web (index.php)](#121-web-indexphp)
    - 12.2 [CLI (cli.php)](#122-cli-cliphp)
13. [Writing a Package](#13-writing-a-package)
    - 13.1 [Manifest File](#131-manifest-file)
    - 13.2 [Choosing a Base Class](#132-choosing-a-base-class)
    - 13.3 [Basic Plugin](#133-basic-plugin)
    - 13.4 [Controller Plugin](#134-controller-plugin)
    - 13.5 [Router Plugin](#135-router-plugin)
    - 13.6 [Linker Plugin](#136-linker-plugin)
14. [Glossary](#14-glossary)

---

## 1. Overview

The Runtime Execution System is the core machinery that discovers, loads, and executes packages — plugins, themes, and system components — at application startup. Every package that provides controllers, routes, commands, or other services exposes them through a standardised lifecycle that the framework controls.

The system is responsible for four things:

- **Discovery:** Reading installed packages from the database and locating their files on disk.
- **Instantiation:** Loading each package's `main.php` entry point and constructing its `RuntimeAPI` subclass.
- **Lifecycle execution:** Calling `environmentSetup()`, `setup()`, and `main()` in a controlled sequence, injecting dependencies along the way.
- **Inter-package communication:** Passing shared objects and passable instances between packages so they can cooperate without tight coupling.

---

## 2. Architecture

### 2.1 Design Principles

| Principle | How It Is Applied |
|---|---|
| **Single Responsibility** | `PackageManager` handles database interactions. `Loader` handles load ordering. `RuntimeHandler` handles lifecycle execution. `RuntimeAPI` defines the package contract. None of these overlap. |
| **Open / Closed** | New package behaviours are added by extending `RuntimeAPI` (or one of its sub-bases like `RuntimeControllerAPI`). The framework's loading machinery does not change. |
| **Liskov Substitution** | Any `RuntimeAPI` subclass can be loaded and executed by `RuntimeHandler` without special-casing, because they all honour the `IRuntime` contract. |
| **Interface Segregation** | `IRuntime` defines only the four methods the framework calls: `setInfo()`, `environmentSetup()`, `setup()`, and `main()`. Package authors are not forced to implement unrelated concerns. |
| **Dependency Inversion** | `RuntimeHandler` executes against `IRuntime`, not against any concrete package class. The `EventDispatcher`, `CLIHandler`, and shared objects are injected by the handler, not fetched by the package. |

---

### 2.2 Class Hierarchy

```
Package                         (base data model)
└── Runtime                     (adds installedByUsername)
    └── RuntimeAPI  (abstract)  (implements IRuntime, base for all packages)
        ├── RuntimeControllerAPI  (abstract)  — for packages that provide controllers
        ├── RuntimeLinkerAPI      (abstract)  — for packages that load sub-runtimes
        └── RuntimeRouterAPI      (abstract)  — for packages that register routes

RuntimeExceptions   (abstract)  (die-based error reporting)
└── RuntimeHandler              (lifecycle orchestration)
    └── Loader       (final)    (discovery, load ordering, dependency resolution)

PackageManager                  (database CRUD for awt_package)
ManifestReader                  (reads manifest.json, constructs Package)
```

---

### 2.3 Component Map

```
┌───────────────────────────────────────────────────────────────────────┐
│                    index.php / cli.php (Entry Points)                  │
└───────────────────────────┬───────────────────────────────────────────┘
                            │  new Loader()
                            │  $packages->load()
                            ▼
┌───────────────────────────────────────────────────────────────────────┐
│                           Loader  (final)                              │
│                                                                        │
│  1. PackageManager::fetchPackages()  →  array of Runtime objects       │
│  2. For each Runtime:                                                  │
│       extractPackageObject()  →  RuntimeAPI subclass instance          │
│       runtimeCreator()        →  sets up and configures the instance   │
│       execute()               →  runs main(), handles flags            │
└───────┬───────────────────┬──────────────────────────────┬────────────┘
        │                   │                              │
        ▼                   ▼                              ▼
┌───────────────┐  ┌─────────────────────┐  ┌────────────────────────────┐
│PackageManager │  │   RuntimeHandler     │  │  RuntimeAPI subclass        │
│               │  │                     │  │  (the package's main.php)   │
│ awt_package   │  │ runtimeCreator()    │  │                             │
│ DatabaseManager│  │ flagHandler()       │  │  environmentSetup()         │
│               │  │ execute()           │  │  setup()                    │
└───────────────┘  │ loadLinked()        │  │  main()                     │
                   └─────────────────────┘  └────────────────────────────┘
```

---

## 3. Package Model

### 3.1 Package

**File:** `Package.php`  
**Namespace:** `packages`

The base data model for all packages. Holds every descriptive property a package can have and provides getters and setters for the protected ones. It does not connect to the database and contains no execution logic.

**Key properties:**

| Property | Type | Description |
|---|---|---|
| `$id` | `?int` | Internal database ID of the package. |
| `$storeId` | `?string` | Identifier from the package store. |
| `$name` | `string` | Human-readable package name. Also used to derive the package directory path. |
| `$description` | `?string` | Short description shown in the admin interface. |
| `$version` | `?string` | Semantic version string, e.g. "1.2.0". |
| `$minimumAwtVersion` | `string` | Minimum AWT version the package is compatible with. |
| `$maximumAwtVersion` | `?string` | Maximum AWT version the package supports. |
| `$packageType` | `EPackageType` | Plugin, Theme, or System. |
| `$packageStatus` | `EPackageStatus` | Active or Disabled. Defaults to Disabled. |
| `$systemPackage` | `bool` | When true, the package is part of the core AWT system. System packages are loaded first via `ORDER BY system_package DESC`. |

**`getInfo()`** returns a flat associative array of all properties suitable for serialisation to JSON or display in the admin UI. The `type` key is resolved from `$systemPackage` first — a system package is always labelled "System" regardless of the `$packageType` value.

---

### 3.2 Runtime

**File:** `Runtime.php`  
**Namespace:** `packages\runtime`

Extends `Package` with one additional property:

| Property | Type | Description |
|---|---|---|
| `$installedByUsername` | `string` | The username of the administrator who installed the package. Set to "AWT" when installed by the framework itself. |

`Runtime` objects are what `PackageManager` constructs from database rows. They are the data-only representation of an installed package before any code from that package is loaded.

---

### 3.3 ManifestReader

**File:** `ManifestReader.php`  
**Namespace:** `packages`

Reads a package's `manifest.json` file from disk and converts it into a `Package` object. Used during package installation, not during normal runtime loading (which reads from the database instead).

**Usage:**

```php
$reader = new ManifestReader('/path/to/package');
$package = $reader->readManifest()->createPackage();
```

**`createPackage()`** reads the top-level key of the manifest to determine the package type. The key must be one of `"theme"`, `"plugin"`, or `"system"`. All other manifest fields are mapped to `Package` properties.

**Manifest structure expected:**

```json
{
  "plugin": {
    "name":               "My Plugin",
    "storeId":            "my-plugin",
    "description":        "A description.",
    "version":            "1.0.0",
    "minimumAwtVersion":  "2.0",
    "maximumAwtVersion":  null,
    "author":             "Jane Doe",
    "system":             false,
    "icon":               "icon.png",
    "preview_image":      "preview.png"
  }
}
```

---

### 3.4 EPackageType

**File:** `EPackageType.php`

| Case | Description |
|---|---|
| `Plugin` | A user-installable plugin that extends application functionality. |
| `Theme` | A theme package that controls presentation. |
| `System` | A core AWT system package. |

---

### 3.5 EPackageStatus

**File:** `EPackageStatus.php`

| Case | Description |
|---|---|
| `Active` | The package is enabled and will be loaded at startup. |
| `Disabled` | The package is installed but will not be loaded. |

---

## 4. Runtime API Layer

### 4.1 IRuntime

**File:** `IRuntime.php`  
**Namespace:** `packages\runtime\interface`

The contract every loadable package must fulfil. `RuntimeHandler` calls these four methods in order during the lifecycle.

```php
interface IRuntime
{
    public function setInfo(Runtime $runtime): void;
    public function environmentSetup(): void;
    public function setup(): void;
    public function main(): void;
}
```

| Method | Called by | Purpose |
|---|---|---|
| `setInfo(Runtime $runtime)` | `RuntimeHandler::createRuntimeInstance()` | Copy all properties from the database-sourced `Runtime` object into the `RuntimeAPI` instance. |
| `environmentSetup()` | `RuntimeHandler::setupEnvironment()` | Declare which flags this runtime needs by calling `setRuntimeFlag()`. |
| `setup()` | `RuntimeHandler::setup()` | Perform any initialisation that requires the injected dependencies (shared objects, passable instances) to already be present. |
| `main()` | `RuntimeHandler::execute()` | Execute the package's primary logic: register controllers, define routes, subscribe to events, add CLI commands. |

---

### 4.2 RuntimeAPI

**File:** `RuntimeAPI.php`  
**Namespace:** `packages\runtime\api`

The abstract base class for all loadable packages. Extends `Runtime` and implements `IRuntime`. Every package's `main.php` must provide a concrete subclass of `RuntimeAPI` (or one of its sub-bases).

Marked `#[\AllowDynamicProperties]` to support the property-copying performed by `setInfo()`.

**Key members:**

| Member | Type | Description |
|---|---|---|
| `$configurationFlags` | `array` | List of `ERuntimeFlags` values declared during `environmentSetup()`. Consumed by `RuntimeHandler::flagHandler()`. |
| `$passable` | `array` | Injected by `RuntimeHandler` when `AccessOtherInstances` is set. Contains instances shared by other packages. |
| `$shared` | `array` | Objects this package makes available to other packages via `addShared()`. |
| `$waitList` | `array` | Package names this runtime is waiting for, populated by `waitForRuntime()`. |
| `$runtimePath` | `string` | Absolute path to the package directory. Set by `setInfo()` from the `PACKAGES` constant and the package name. |
| `$eventDispatcher` | `EventDispatcher` | Injected when `EventDispatcher` flag is set. |
| `$CLIHandler` | `CLIHandler` | Injected when `CommandProvider` flag is set and running under CLI. |

**Final methods (cannot be overridden):**

| Method | Description |
|---|---|
| `setInfo(Runtime $runtime)` | Copies all properties from the `Runtime` value object. Enums are assigned directly; objects are cloned when possible; scalars are assigned. |
| `hasFlags()` | Returns true when `$configurationFlags` is non-empty. |
| `setRuntimeFlag(ERuntimeFlags $flag)` | Appends a flag to `$configurationFlags`. Called inside `environmentSetup()`. |
| `getPassable(string $runtimeName, string $className, ?string $type)` | Retrieve a passable instance by package name and class name. Optionally validates that the instance is of the expected type. |
| `getLocalObject(string $pathFromRoot)` | Load a PHP file relative to the package directory and return an instance of the first non-abstract class it declares. |
| `waitForRuntime(string $name)` | Register a dependency on another named package. Requires the `WaitForPackage` flag. |
| `addShared(string $name, object $instance)` | Publish an object under the current package's name in the shared registry. |
| `getShared(string $runtime, string $name, ?string $expectedClass)` | Retrieve a shared object by publisher name and key. Throws `RuntimeException` when the instance is not of the expected class. |
| `addCommand(CLICommand $command)` | Register a CLI command with the injected `CLIHandler`. Only operates when running under CLI (`PHP_SAPI === 'cli'`). |

---

### 4.3 RuntimeControllerAPI

**File:** `RuntimeControllerAPI.php`  
**Namespace:** `packages\runtime\api`

Extend this class when a package provides HTTP controllers.

`environmentSetup()` automatically sets two flags:
- `ERuntimeFlags::Controller` — tells the handler this package registers controllers.
- `ERuntimeFlags::CreatePassableObject` — makes this package's instance available to other packages via the passable system.

**Key members:**

| Member | Description |
|---|---|
| `$controllers` | Associative array of controller name → `Controller` or `ObjectFactory` instance. |
| `addController(Controller\|ObjectFactory $controller, string $name)` | Register a controller. When passing a `Controller` directly, the name is read from `$controller->controllerName`. When passing an `ObjectFactory`, a `$name` must be provided and the factory's `type` must be set. |
| `getController(string $name)` | Retrieve a controller by name. Injects the package's `Context` (containing the runtime path, name, and ID) into the controller before returning it. When the controller is an `ObjectFactory`, the context injection is queued as a deferred method call so the controller is initialised only when a route actually enters it. |

**`ObjectFactory` use:** Passing an `ObjectFactory` instead of a fully constructed controller instance defers instantiation until the route is matched. This avoids the overhead of constructing every controller on every request.

---

### 4.4 RuntimeLinkerAPI

**File:** `RuntimeLinkerAPI.php`  
**Namespace:** `packages\runtime\api`

Extend this class when a package's main entry point needs to load additional `RuntimeAPI` files from within the same package directory.

`environmentSetup()` sets:
- `ERuntimeFlags::RuntimeLinker` — triggers `RuntimeHandler::loadLinked()` after `execute()`.
- `ERuntimeFlags::CreatePassableObject` — makes this package available to its linked sub-runtimes.

**`createLink(string $name, string $path)`** registers a path to a PHP file (relative to the package root) that contains another `RuntimeAPI` subclass. `RuntimeHandler::loadLinked()` loads each linked file and executes it as a fully independent runtime in its own lifecycle cycle.

**Typical use case:** A large package that separates its controller logic, router logic, and event logic into separate files, each with its own `RuntimeAPI` subclass, and links them all from a single `RuntimeLinkerAPI` entry point.

---

### 4.5 RuntimeRouterAPI

**File:** `RuntimeRouterAPI.php`  
**Namespace:** `packages\runtime\api`

Extend this class when a package registers HTTP routes.

`environmentSetup()` sets four flags automatically:
- `ERuntimeFlags::Router` — stores this runtime in `RuntimeHandler::$routers` after execution.
- `ERuntimeFlags::CreatePassableObject` — makes this instance passable.
- `ERuntimeFlags::AccessOtherInstances` — injects passable instances from other packages so the router can reference their controllers.
- `ERuntimeFlags::EventDispatcher` — injects the global `EventDispatcher` for dynamic route registration.

**Key members:**

| Member | Description |
|---|---|
| `$routers` | Array of `Router` instances registered via `addRouter()`. |
| `addRouter(Router $router)` | Add a `Router` instance. Injects the `EventDispatcher` into the router at this point. |
| `getRouters()` | Return all registered `Router` instances. Called by `index.php` to load routes into the `RouterManager` after all packages have been executed. |

---

## 5. Flags System

### 5.1 ERuntimeFlags Reference

Flags are declared inside `environmentSetup()` via `setRuntimeFlag()`. `RuntimeHandler::flagHandler()` reads them after `environmentSetup()` completes and configures the handler's own state accordingly.

| Flag | Effect on RuntimeHandler |
|---|---|
| `AccessOtherInstances` | Injects `$this->passableInstances` into `$runtime->passable`, giving the package read access to all previously created passable instances. |
| `CreatePassableObject` | After `execute()`, stores the runtime instance in `$this->passableInstances[$name][ClassName]`. Makes it retrievable by subsequent packages via `getPassable()`. |
| `RuntimeLinker` | Sets `$isLinker = true`. After `execute()`, triggers `loadLinked()` to discover and run sub-runtimes registered via `createLink()`. |
| `Controller` | No direct state change in the handler. Signals that the package registers controllers (used by `RuntimeControllerAPI`). |
| `Router` | Sets `$isRouter = true`. After `execute()`, appends the runtime to `$this->routers`. The entry point then passes these to `RouterManager`. |
| `EventDispatcher` | Injects `$this->eventDispatcher` into `$runtime->eventDispatcher`. Sets `$usesEvents = true` so the handler reads the (possibly mutated) dispatcher back out after `execute()`. |
| `WaitForPackage` | Sets `$waitForRuntime = true`. Causes `Loader` to check `waitList` before executing and defer the package if its dependencies are not yet loaded. |
| `CommandProvider` | When running under CLI, injects `$this->CLIHandler` into `$runtime->CLIHandler`. Sets `$isCommandProvider = true`. |

---

### 5.2 How Flags Are Processed

Flags create a contract between the package and the handler. The package declares what it needs in `environmentSetup()`; the handler fulfils those needs in `flagHandler()` before `setup()` is called. This ordering ensures that by the time `setup()` runs, all injected dependencies are already present.

```
environmentSetup()   ← package declares flags
       ↓
flagHandler()        ← handler reads flags, injects dependencies
       ↓
setup()              ← package runs with dependencies in place
       ↓
main()               ← package executes its primary logic
```

---

## 6. Runtime Lifecycle

Every package goes through the same four-phase lifecycle, controlled by `RuntimeHandler`.

### 6.1 Phase 1: environmentSetup()

**Called by:** `RuntimeHandler::setupEnvironment()`  
**Purpose:** Declaration only. No logic that depends on external state should run here.

The package calls `setRuntimeFlag()` for each capability it needs:

```php
// From RuntimeRouterAPI — sets all four flags the router needs
public function environmentSetup(): void
{
    $this->setRuntimeFlag(ERuntimeFlags::Router);
    $this->setRuntimeFlag(ERuntimeFlags::CreatePassableObject);
    $this->setRuntimeFlag(ERuntimeFlags::AccessOtherInstances);
    $this->setRuntimeFlag(ERuntimeFlags::EventDispatcher);
}
```

After this call, `RuntimeHandler::flagHandler()` reads the flags and injects the requested dependencies.

---

### 6.2 Phase 2: setup()

**Called by:** `RuntimeHandler::setup()`  
**Purpose:** Initialisation that requires injected dependencies.

By this point, `setInfo()` has run (package data is available via `$this->name`, `$this->id`, etc.), `flagHandler()` has run (shared objects, passable instances, and the event dispatcher are available), and `setSharable()` has been called (the full shared objects map is present).

Package authors override `setup()` to register event listeners, initialise services, or perform any other setup that cannot happen before dependencies arrive.

---

### 6.3 Phase 3: main()

**Called by:** `RuntimeHandler::execute()`  
**Purpose:** The package's primary logic.

This is where controllers are added (`addController()`), routes are registered (`addRouter()`), CLI commands are declared (`addCommand()`), and any runtime work is performed.

---

### 6.4 Full Lifecycle Trace

For a single package:

```
Loader::extractPackageObject($runtime)
    └── loads PACKAGES/{name}/main.php
    └── instantiates the RuntimeAPI subclass → $runtimeAPI

RuntimeHandler::runtimeCreator($runtimeAPI, $origin)
    │
    ├── createRuntimeInstance($runtimeAPI, $origin)
    │       runtimeAPI->setInfo($origin)          // copy Package properties
    │       eventDispatcher->addListener(...)     // register VFS context
    │       $this->runtime = $runtimeAPI
    │
    ├── setupEnvironment()
    │       runtime->environmentSetup()           // package declares flags
    │
    ├── flagHandler()
    │       reads configurationFlags
    │       injects: passable, eventDispatcher, CLIHandler as needed
    │
    └── setup()
            runtime->setSharable($sharedObjects)  // inject shared map
            runtime->setup()                      // package initialises

RuntimeHandler::execute()
    ├── runtime->main()                           // package runs
    ├── createPassable()                          // store in passableInstances if flagged
    ├── $sharedObjects = runtime->shared          // read back shared map
    ├── if usesEvents:  $eventDispatcher = runtime->eventDispatcher
    ├── if isRouter:    $routers[] = runtime
    └── if isLinker:
            loadLinked(runtime)
            for each linked object:
                runtimeCreator(linked, runtime)   // full lifecycle for sub-runtime
                execute()
```

---

## 7. RuntimeHandler

**File:** `RuntimeHandler.php`  
**Namespace:** `packages\runtime\handler`

Orchestrates the complete lifecycle for one runtime at a time. Holds state between the three lifecycle phases and is reset between packages by `Loader::resetRuntimeHandler()`.

### 7.1 runtimeCreator()

```php
public function runtimeCreator(RuntimeAPI $package, Runtime $origin): IRuntime
```

Entry point for setting up a single runtime. Calls `createRuntimeInstance()`, `setupEnvironment()`, `flagHandler()`, and `setup()` in sequence. Returns the configured runtime instance ready for `execute()`.

The `$origin` parameter is the `Runtime` value object sourced from the database. The `$package` parameter is the freshly instantiated `RuntimeAPI` subclass from the package's `main.php`. `setInfo()` copies properties from `$origin` into `$package` so the package knows its own name, ID, version, and other metadata.

---

### 7.2 execute()

```php
public function execute(): void
```

Runs `runtime->main()` and then handles all post-execution flag effects:

- Reads `$runtime->shared` back into the handler so it can be passed to the next package.
- Reads back `$runtime->eventDispatcher` if the runtime used events, because the package may have added new listeners during `main()`.
- Appends to `$this->routers` if the runtime is a router.
- Triggers `loadLinked()` recursively if the runtime is a linker.

---

### 7.3 Linker Recursion

When a runtime has `ERuntimeFlags::RuntimeLinker` set, `execute()` calls `loadLinked()` after `main()`. `loadLinked()` iterates `$runtime->links`, loads each file via `ObjectHandler::createObjectFromFile()`, and validates that the result is a non-abstract `RuntimeAPI` subclass. Each linked object then goes through the full lifecycle (`runtimeCreator()` + `execute()`) with the linker's own runtime as the `$origin`, which means linked sub-runtimes inherit all the linker's package properties.

If a link file exists but contains no valid `RuntimeAPI` subclass, `ERuntimeExceptions::LinkerMissingRuntimeAPI` is raised.

---

### 7.4 Shared Objects

The shared objects map is a nested associative array: `$shared[packageName][objectName] = instance`. It is passed into every runtime via `setSharable()` before `setup()` runs. After `execute()`, the handler reads `$runtime->shared` back out so any new entries the package added during `main()` are carried forward to subsequent packages.

A package publishes to the map with:
```php
$this->addShared('MyService', $myServiceInstance);
```

Any subsequent package retrieves it with:
```php
$service = $this->getShared('PublisherPackageName', 'MyService', MyService::class);
```

`getShared()` throws a `RuntimeException` when the stored instance is not of the expected class, catching type mismatches early.

---

### 7.5 Passable Instances

The passable system stores entire `RuntimeAPI` instances (not just individual objects) keyed by package name and class name. A package opts into this with `ERuntimeFlags::CreatePassableObject`. A package that needs to receive others' instances uses `ERuntimeFlags::AccessOtherInstances`, which causes the handler to inject the full map into `$runtime->passable`.

Retrieval:
```php
$controllerRuntime = $this->getPassable('Other Package', OtherRuntime::class, OtherRuntime::class);
```

---

## 8. PackageManager

**File:** `PackageManager.php`  
**Namespace:** `packages\manager`

Handles all database operations on the `awt_package` table. Used by `Loader` to fetch the package list at startup and by administrative code to enable, disable, and remove packages.

**`fetchPackages()`** is the primary method. It queries `awt_package` excluding rows with `type = 0` (using `!=`), orders by `system_package DESC` so system packages are always loaded first, and constructs a `Runtime` object for each row. It categorises each package into either `$this->active` (those with `status = 1`) or `$this->disabled`.

**`removePackage(int $id, bool $purge)`** deletes the database row and recursively removes the package directory from disk. When `$purge = true`, it also calls `DataManager::purgeByOwnerId()` to remove any data rows the package owns. Throws an `Exception` if the package ID is not in `$this->packages`, which guards against removing a package without first calling `fetchPackages()`.

**`removeFiles(string $dir)`** is a private recursive directory removal routine that handles nested directories cleanly by unwinding them depth-first before calling `rmdir()`.

---

## 9. Loader

**File:** `Loader.php`  
**Namespace:** `packages\manager\loader`  
**Extends:** `RuntimeHandler`  
**Modifier:** `final`

The top-level orchestrator for the entire package loading process. Declared `final` — it is not intended to be extended.

### 9.1 Package Discovery

The constructor fetches all active packages from `PackageManager` and populates `$this->loadingList` with the result. The loading list is a copy of `$this->active` at this point; the load loop consumes it destructively.

```php
public function __construct()
{
    $this->packageManager = new PackageManager();
    $this->packageManager->fetchPackages();
    $this->active      = $this->packageManager->getActive();
    $this->loadingList = $this->active;
}
```

---

### 9.2 Load Loop

`load()` iterates `$this->loadingList`. For each entry:

1. Validates the entry is a `Runtime` instance.
2. Removes it from the loading list (consuming it).
3. Calls `resetRuntimeHandler()` to clear flags and state from the previous iteration.
4. Calls `extractPackageObject()` to load and instantiate the package's `RuntimeAPI` subclass from `PACKAGES/{name}/main.php`.
5. Calls `runtimeCreator()` to set up the instance.
6. Checks `$this->waitForRuntime`. If the package has unmet dependencies, defers it by re-adding it to the list.
7. Calls `execute()`.
8. Records the executed runtime in `$this->loaded[$name]`.

**`extractPackageObject(Runtime $runtime)`** loads `PACKAGES/{name}/main.php` via `ObjectHandler::createObjectFromFile()`, checks that the returned class name is a subclass of `RuntimeAPI`, verifies it is non-abstract via reflection, and returns a new instance. Raises `ERuntimeExceptions::MissingRuntimeAPI` if no valid class is found.

---

### 9.3 Dependency Waiting (WaitForPackage)

A package that needs another package to be loaded first calls `waitForRuntime('Package Name')` inside its `setup()` or `environmentSetup()` method and sets the `WaitForPackage` flag.

When `$this->waitForRuntime` is true after `runtimeCreator()`, `Loader` calls `handleLoadOrder()`:

1. `checkForLoaded()` — if all packages in `$runtime->waitList` are already in `$this->loaded`, the dependency is satisfied and loading continues.
2. `awaitListCheck()` — if the waited packages are at least still in the loading list, the package is re-appended to the end of the loading list for a later attempt.
3. `waitListTrack` counts how many times each package has been deferred. When the count reaches `PACKAGE_MAX_LOAD_TRY` (default 5), the package is silently dropped rather than looping indefinitely.

```
Package A needs Package B
Package B needs Package C

Loading list: [A, B, C]

Attempt 1: A → B not loaded → defer → list: [B, C, A]
Attempt 2: B → C not loaded → defer → list: [C, A, B]
Attempt 3: C → no deps → loaded
Attempt 4: A → B not loaded → defer → list: [B, A]
Attempt 5: B → C loaded → loaded
Attempt 6: A → B loaded → loaded
```

---

### 9.4 Circular Dependency Detection

Before deferring a package, `Loader` calls `checkForCircularWaiting()`. This method inspects `$this->waitListOrder` — a map of `packageName → waitList` entries built up as packages declare their wait lists — and checks whether any two packages are waiting for each other (directly or transitively).

```
Package A waits for B
Package B waits for A
→ checkForCircularWaiting() returns true → ERuntimeExceptions::CircularError
```

The check is pairwise: for every package `X` that waits for `Y`, it checks whether `Y` also waits for `X`. This catches direct mutual dependencies. Transitive chains longer than two steps are handled by `PACKAGE_MAX_LOAD_TRY` exhaustion rather than graph analysis.

---

## 10. Error Handling

### 10.1 RuntimeExceptions

**File:** `RuntimeExceptions.php`  
**Namespace:** `packages\runtime\handler`

Abstract base class that provides the `exception()` method. `RuntimeHandler` and `Loader` inherit it.

All errors terminate execution via `die()` with a descriptive message. Package and component names are passed through `htmlspecialchars()` before output to prevent XSS in browser-rendered error messages.

The method accepts an `ERuntimeExceptions` case and a `$name` string that identifies which package triggered the error. The `$name` is displayed in the error output to aid debugging.

---

### 10.2 ERuntimeExceptions Reference

| Case | Meaning | Trigger |
|---|---|---|
| `InvalidFlag` | An unrecognised flag was encountered in `flagHandler()`. | Defensive fallthrough in the flag switch. |
| `CircularError` | Two or more packages are waiting for each other. Execution cannot proceed. | `Loader::checkForCircularWaiting()` returned true. |
| `NotRuntime` | The loading list contained an entry that is not a `Runtime` instance. | `Loader::load()` validates each entry. |
| `MissingRuntimeAPI` | A package's `main.php` was loaded but contained no valid `RuntimeAPI` subclass. | `Loader::extractPackageObject()` found no valid class. |
| `LinkerMissingRuntimeAPI` | A file registered via `createLink()` contained no valid `RuntimeAPI` subclass. | `RuntimeHandler::loadLinked()` found no valid class in a link file. |

---

## 11. Shared Objects and Passable Instances

The system provides two mechanisms for inter-package communication. They serve different purposes and should not be used interchangeably.

### 11.1 Shared Objects

A key-value registry for individual service objects. A package publishes a specific object under a name; any later package can retrieve it.

**Publishing:**
```php
// Inside main() of Package A
$this->addShared('UserRepository', new UserRepository());
```

**Consuming:**
```php
// Inside setup() or main() of Package B (which loads after A)
$repo = $this->getShared('Package A', 'UserRepository', UserRepository::class);
```

Shared objects persist across the entire load cycle. Every package that runs after the publisher can access the object.

---

### 11.2 Passable Instances

Stores entire `RuntimeAPI` instances so that later packages can interact with a previous package's runtime directly — calling its methods, reading its controllers, etc.

**Publishing:** Set `ERuntimeFlags::CreatePassableObject`. After `execute()` the handler automatically stores the runtime.

**Consuming:** Set `ERuntimeFlags::AccessOtherInstances`. The handler injects the full passable map before `setup()` runs.

```php
// Inside setup() of Package B
$packageA = $this->getPassable('Package A', PackageARuntime::class, PackageARuntime::class);
$packageA->doSomething();
```

---

### 11.3 Differences

| | Shared Objects | Passable Instances |
|---|---|---|
| **Unit stored** | Individual service object | Entire `RuntimeAPI` instance |
| **Access** | By publisher name + key string | By publisher name + class name |
| **Type validation** | Via `$expectedClass` parameter | Via `$type` parameter |
| **Typical use** | Sharing services, repositories, config | Accessing another package's controllers or API surface |

---

## 12. Entry Points

### 12.1 Web (index.php)

The web entry point boots the framework in this order:

1. Load directory map, configuration, autoloader, settings, and domain builder.
2. Handle the dev-install shortcut when `DEBUG`, `REMOTE_INSTALL_FOR_DEVS`, and the correct POST route are all active.
3. Construct `Loader` — this fetches packages from the database.
4. Inject settings into `$sharedObjects` so packages can access them via `getShared('AWT', 'Settings')`.
5. Construct `RouterManager` and `EventDispatcher`.
6. Register `EDynamicRouteListener` on the event dispatcher so packages can register routes dynamically via events.
7. Inject `eventDispatcher` and `sharedObjects` into the loader.
8. Call `$packages->load()` if the `use packages` configuration setting is true.
9. After loading, iterate `$packages->routers` and pass each package's routers to `RouterManager`.
10. Start the router, render the matched page, and output the result.

---

### 12.2 CLI (cli.php)

The CLI entry point mirrors the web boot sequence with these differences:

- Guards against non-CLI execution at the top (`PHP_SAPI !== 'cli'`).
- Sets `REQUEST_URI` to `/CLI/` so any code that inspects it behaves consistently.
- Constructs a `CLIHandler` and registers the built-in commands (`ClearCommand`, `VersionCommand`, `HelloCommand`, `PackageManagerCommand`).
- Injects `$handler` into the loader so packages with `CommandProvider` flag receive it and can add their own commands.
- After loading, collects all routers and passes them to `RoutesCommand` so the `routes` CLI command can list them.
- Enters a `while(true)` REPL loop that reads commands from `readline()`.
- The first command can be provided as a CLI argument (non-interactive mode), after which the loop falls back to interactive mode.
- The `help` and `clear` built-in commands are handled inline before delegating to `$handler->execute()`.

---

## 13. Writing a Package

### 13.1 Manifest File

Every package directory must contain a `manifest.json` at its root. The top-level key determines the package type.

```json
{
  "plugin": {
    "name":              "Blog",
    "storeId":           "blog-plugin",
    "description":       "Adds blog functionality.",
    "version":           "1.0.0",
    "minimumAwtVersion": "2.0",
    "author":            "Jane Doe",
    "system":            false
  }
}
```

The directory name must match `name` with spaces removed. A plugin named `"My Blog"` must live in `PACKAGES/MyBlog/`.

---

### 13.2 Choosing a Base Class

| Base Class | Use When |
|---|---|
| `RuntimeAPI` | The package has no controllers, routes, or sub-runtimes to link. General-purpose services, background tasks, or CLI-only packages. |
| `RuntimeControllerAPI` | The package provides HTTP controllers that will be referenced by a router package. |
| `RuntimeLinkerAPI` | The package is large enough to warrant splitting across multiple `RuntimeAPI` files within the same directory. |
| `RuntimeRouterAPI` | The package registers HTTP routes and maps them to controllers. |

A package can only extend one base class. If a package needs both controllers and routes, it should use `RuntimeRouterAPI` and reference controllers from another package via passable instances, or split into a linker that loads both a controller runtime and a router runtime.

---

### 13.3 Basic Plugin

```php
// PACKAGES/MyPlugin/main.php
namespace MyPlugin;

use packages\runtime\api\RuntimeAPI;

class MyPluginRuntime extends RuntimeAPI
{
    public function environmentSetup(): void
    {
        // No flags needed for a simple plugin.
    }

    public function setup(): void
    {
        // Dependencies are available here.
    }

    public function main(): void
    {
        // Primary logic.
        $this->addShared('MyService', new MyService());
    }
}
```

---

### 13.4 Controller Plugin

```php
namespace BlogControllers;

use packages\runtime\api\RuntimeControllerAPI;

class BlogControllersRuntime extends RuntimeControllerAPI
{
    // environmentSetup() is provided by RuntimeControllerAPI.
    // It sets Controller and CreatePassableObject flags.

    public function setup(): void {}

    public function main(): void
    {
        $this->addController(new PostController());
        $this->addController(new CommentController());
    }
}
```

---

### 13.5 Router Plugin

```php
namespace BlogRouter;

use packages\runtime\api\RuntimeRouterAPI;
use router\Router;

class BlogRouterRuntime extends RuntimeRouterAPI
{
    // environmentSetup() is provided by RuntimeRouterAPI.

    public function setup(): void
    {
        // Controllers from the BlogControllers package are available here.
        $this->blogControllers = $this->getPassable('Blog Controllers', BlogControllersRuntime::class);
    }

    public function main(): void
    {
        $router = new Router();
        $router->get('/blog', $this->blogControllers->getController('PostController'));
        $router->get('/blog/{id}', $this->blogControllers->getController('PostController'));
        $this->addRouter($router);
    }
}
```

---

### 13.6 Linker Plugin

```php
namespace Blog;

use packages\runtime\api\RuntimeLinkerAPI;

class BlogRuntime extends RuntimeLinkerAPI
{
    // environmentSetup() is provided by RuntimeLinkerAPI.
    // It sets RuntimeLinker and CreatePassableObject flags.

    public function setup(): void {}

    public function main(): void
    {
        // Each linked file will be loaded and executed as its own full runtime lifecycle.
        $this->createLink('controllers', '/runtimes/ControllersRuntime.php');
        $this->createLink('router',      '/runtimes/RouterRuntime.php');
        $this->createLink('cli',         '/runtimes/CLIRuntime.php');
    }
}
```

---

## 14. Glossary

| Term | Definition |
|---|---|
| **Package** | A self-contained unit of functionality installed into the framework: a plugin, theme, or system component. |
| **Runtime** | A `Runtime` value object constructed from a database row. Holds the package's metadata but contains no executable code from the package itself. |
| **RuntimeAPI** | The abstract base class that a package's `main.php` must extend. Its concrete subclass is the executable entry point for the package. |
| **Lifecycle** | The fixed sequence of method calls the framework makes on every RuntimeAPI subclass: `setInfo()` → `environmentSetup()` → `flagHandler()` (handler-side) → `setup()` → `main()`. |
| **Flag** | An `ERuntimeFlags` value declared inside `environmentSetup()` that tells `RuntimeHandler` which capabilities the package needs. The handler injects the corresponding dependencies before `setup()` runs. |
| **Passable instance** | A complete `RuntimeAPI` object stored by the handler after execution and made available to later packages via `getPassable()`. Requires `CreatePassableObject` and `AccessOtherInstances` flags. |
| **Shared object** | A named service object published by one package and retrievable by any later package via `addShared()` / `getShared()`. |
| **Linker** | A `RuntimeLinkerAPI` subclass that declares links to additional `RuntimeAPI` files within the same package directory. Each linked file runs through its own complete lifecycle. |
| **Load order** | The sequence in which packages are executed. Normally determined by database insertion order and system package priority. Overridden when `WaitForPackage` is used. |
| **Wait list** | The list of package names a runtime is waiting for, declared via `waitForRuntime()`. A package is deferred until all names in its wait list appear in `Loader::$loaded`. |
| **Circular dependency** | A state where Package A waits for Package B and Package B waits for Package A, making it impossible for either to load. Detected by `Loader::checkForCircularWaiting()` and raised as `ERuntimeExceptions::CircularError`. |
| **extractPackageObject** | The process of loading a package's `main.php` file, finding the `RuntimeAPI` subclass it declares, and instantiating it. The result is the object passed to `runtimeCreator()`. |
| **REPL** | Read-Eval-Print Loop. The interactive command prompt in `cli.php` that reads one command at a time, executes it, and waits for the next. |

---
