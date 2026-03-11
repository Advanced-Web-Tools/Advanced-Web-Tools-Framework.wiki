# Settings  — Technical Reference

> **Applies to:** AWT Framework · Configuration & Settings Layer · v1.0
> **Namespace(s):** `setting`, `setting\model`
> **Entry points:** `awt_settings.php`, `index.php`
> **Last updated:** 2026

---

## Table of Contents

1. [Overview](#1-overview)
2. [Architecture](#2-architecture)
   - 2.1 [Design Principles](#21-design-principles)
   - 2.2 [Class Hierarchy](#22-class-hierarchy)
   - 2.3 [Component Map](#23-component-map)
3. [Data Model](#3-data-model)
   - 3.1 [SettingModel](#31-settingmodel)
4. [Service Layer](#4-service-layer)
   - 4.1 [Settings](#41-settings)
   - 4.2 [Config](#42-config)
5. [Entry Points](#5-entry-points)
   - 5.1 [awt_settings.php](#51-awt_settingsphp)
   - 5.2 [index.php](#52-indexphp)
6. [Lifecycle](#6-lifecycle)
   - 6.1 [Phase 1: fetchSettings()](#61-phase-1-fetchsettings)
   - 6.2 [Phase 2: initSettings()](#62-phase-2-initsettings)
   - 6.3 [Phase 3: Config::getConfig()](#63-phase-3-configgetconfig)
   - 6.4 [Full Lifecycle Trace](#64-full-lifecycle-trace)
7. [Error Handling](#7-error-handling)
8. [Known Limitations](#8-known-limitations)
   - 8.1 [Architecture](#81-architecture)
   - 8.2 [Scalability](#82-scalability)
   - 8.3 [Testing](#83-testing)
   - 8.4 [Feature Gaps](#84-feature-gaps)
9. [Usage Guide](#9-usage-guide)
   - 9.1 [Bootstrap and Initialisation](#91-bootstrap-and-initialisation)
   - 9.2 [Reading a Setting Value](#92-reading-a-setting-value)
   - 9.3 [Updating a Setting Value](#93-updating-a-setting-value)
   - 9.4 [Creating a New Setting](#94-creating-a-new-setting)
   - 9.5 [Choosing Between Settings and Config](#95-choosing-between-settings-and-config)
10. [Glossary](#10-glossary)

---

## 1. Overview

The AWT Settings System provides centralised, database-backed configuration management for the AWT PHP framework. It loads all settings for every registered package from the `awt_setting` table at boot time, hydrates each row into a typed `SettingModel` object, and publishes every setting as a named PHP constant so that any code running later in the request lifecycle can read configuration without issuing additional database queries.

The system separates two distinct access patterns. The `Settings` class owns the full lifecycle: fetching rows, constructing models, and registering constants. The `Config` class provides a purely read-only lookup facade against those already-registered constants and returns a fully hydrated `SettingModel` for downstream consumption. Neither class exposes the raw database layer to callers.

`SettingModel` acts as both a value object and an active record: it carries the setting's metadata and current value, exposes typed accessors, and provides a `setValue()` method that writes the new value directly to the database. The constant registration mechanism (`createObjectConstant()`) stores the entire model object under a deterministic global constant name, giving code anywhere in the request access to the full model rather than just the scalar value.

Core responsibilities are:

- Loading all package settings from the database in a single joined query at boot time
- Hydrating each database row into a `SettingModel` instance with typed accessors
- Registering each setting as a PHP global constant holding the model object
- Providing synchronous write-through persistence when a setting value changes at runtime
- Exposing a lightweight, constant-based lookup facade (`Config`) for read-heavy call sites

---

## 2. Architecture

### 2.1 Design Principles

| **Principle** | **How It Is Applied** |
|---|---|
| Single Responsibility | `Settings` handles only loading and registration. `Config` handles only constant-based lookup. `SettingModel` handles only per-row data and persistence. No class crosses into another's concern. |
| Open/Closed | `SettingModel` extends `model\Model`, adding setting-specific behaviour without modifying the base model. New setting types or categories can be added via new rows without changing any class. |
| Dependency Inversion | `Settings` depends on the `DatabaseManager` abstraction rather than a concrete PDO or driver class. `Config` depends on `SettingModel` as a return type contract, not on `Settings` directly. |
| Interface Segregation | `Config::getConfig()` exposes only the lookup operation. Callers that only need to read a value never receive the `Settings` service or the `DatabaseManager`. |

### 2.2 Class Hierarchy

```
model\Model  (base data model)
└── setting\model\SettingModel  (concrete active record / value object)

setting\Settings  (service, instantiable)

setting\Config  (final static facade)
```

> `model\Model` is defined outside this subsystem (referenced via `use model\Model`). Its public contract consumed here includes `paramBlackList()`, `table()`, `where()`, `update()`, and `model_source` / `model_id` / `id_column` properties.

### 2.3 Component Map

```
┌──────────────────────────────────┐
│           index.php              │
│      (framework entry point)     │
└────────────────┬─────────────────┘
                 │ require
                 ▼
┌──────────────────────────────────┐
│         awt_settings.php         │
│        (settings entry point)    │
└────┬───────────────────┬─────────┘
     │ new               │ ::getConfig()
     ▼                   ▼
┌──────────────┐   ┌────────────────────┐
│   Settings   │   │      Config        │
│  (service)   │   │  (static facade)   │
└──────┬───────┘   └────────┬───────────┘
       │                    │ constant($name)
       │ fetchSettings()    │
       ▼                    │
┌──────────────────┐        │
│  DatabaseManager │        │
│  awt_setting     │        │
│  + awt_package   │        │
└──────┬───────────┘        │
       │ result rows        │
       ▼                    │
┌──────────────────┐        │
│  SettingModel    │◄───────┘
│  (per row)       │
│                  │ createObjectConstant()
│                  ├──────────────────────► PHP global constant
│                  │                        SETT_{PKG}_{NAME}
│                  │ setValue()
│                  ├──────────────────────► DatabaseManager (write)
└──────────────────┘
```

---

## 3. Data Model

### 3.1 SettingModel

**File:** `SettingModel.php`
**Namespace:** `setting\model`

`SettingModel` represents a single row from the `awt_setting` table. It carries the full metadata for one setting (identifier, owning package, name, typed value, category, and required permission level) and provides read, write, and constant-registration operations against that row. It does not handle bulk loading, it does not manage collections of settings, and it issues database writes only through its own `setValue()` method.

**Properties**

| **Property** | **Type** | **Description** |
|---|---|---|
| `$id` | `int` | Primary key of the row in `awt_setting`. |
| `$package_id` | `int` | Foreign key referencing the owning package row in `awt_package`. |
| `$package_name` | `string` | Human-readable package name joined from `awt_package.name`. Not persisted by the model (blacklisted). |
| `$name` | `string` | Setting name as stored in `awt_setting.name`. |
| `$value` | `mixed` | Current value of the setting. May be any type after coercion. |
| `$value_type` | `string` | Storage hint describing the intended type (`"text"`, `"number"`, etc.). |
| `$category` | `string` | Grouping label for UI or organisational purposes. |
| `$constName` | `?string` | The generated PHP constant name. `null` until `createObjectConstant()` is called. Blacklisted from base-model persistence. |
| `$required_permission_level` | `int` | Minimum permission level required to view or modify this setting. Defaults to `1`. |

**Methods**

| **Method** | **Returns** | **Description** |
|---|---|---|
| `__construct(int $id, string $package_name, array $data)` | — | Hydrates the model from a database result row. Sets `model_source`, `model_id`, and `id_column` on the parent. Calls `paramBlackList()` for `constName`, `type`, and `package_name` so they are excluded from any base-model persistence operations. |
| `getValue()` | `mixed` | Returns the current in-memory value of `$value`. Does not re-query the database. |
| `getName()` | `string` | Returns `$name`. |
| `getObject()` | `self` | Returns `$this`. Used by `createObjectConstant()` to store the full model under the constant. |
| `setValue(mixed $value)` | `self` | Writes `$value` to `$this->value` and immediately issues an `UPDATE` to `awt_setting` where `id = $this->id`. Returns `$this` for chaining. |
| `createObjectConstant()` | `self` | Derives the constant name as `SETT_{PACKAGE_NAME}_{SETTING_NAME}` (uppercased, spaces and hyphens replaced with underscores). If the constant is not already defined, calls `define()` with the full model object as the value. Returns `$this` for chaining. |
| `convertType()` | `void` | Private. Maps `"text"` to `"string"` and `"number"` to `"int"` using a `match` expression. Called internally; not invoked by any public caller in the provided source. |

The constant name produced by `createObjectConstant()` follows the pattern:

```
SETT_<PACKAGE_NAME>_<SETTING_NAME>
```

where both segments are fully uppercased and every space is replaced with an underscore. For a setting named `"Website Name"` belonging to the package `"AWT"`, the constant name is `SETT_AWT_WEBSITE_NAME`.

> `setValue()` performs a live database write on every call. Calling it inside a tight loop against many settings will produce N individual `UPDATE` statements.

The `convertType()` method assigns its result to `$this->type`, but `$type` is not declared as a property on `SettingModel`. It references an undeclared dynamic property and the method is never called from any reachable code path in the provided source files. It produces no effect at runtime.

---

## 4. Service Layer

### 4.1 Settings

**File:** `Settings.php`
**Namespace:** `setting`

`Settings` orchestrates the full load-and-register lifecycle for all settings stored in the database. It constructs a `DatabaseManager`, executes a single joined query across `awt_setting` and `awt_package`, builds a `SettingModel` per row, and exposes operations to register those models as global constants and to query the in-memory collection. It does not provide a write path for new values; that responsibility belongs to `SettingModel::setValue()`.

**Properties**

| **Property** | **Type** | **Description** |
|---|---|---|
| `$database` | `DatabaseManager` | Query builder instance created in the constructor. Used for all database access within this class. |
| `$settings` | `array` | Map of setting `id` (int key) to hydrated `SettingModel` instances. Populated by `fetchSettings()`. Empty until that method runs. |

**Methods**

| **Method** | **Returns** | **Description** |
|---|---|---|
| `__construct()` | — | Instantiates `DatabaseManager` and initialises `$settings` to an empty array. |
| `fetchSettings()` | `self` | Executes a `SELECT` with a `JOIN` on `awt_package` to retrieve all columns needed to hydrate `SettingModel`. Builds one `SettingModel` per row and stores it in `$settings` keyed by `id`. Returns `$this` for method chaining. |
| `initSettings()` | `self` | Iterates `$settings` and calls `createObjectConstant()` on each model, registering every setting as a global PHP constant. Returns `$this` for method chaining. |
| `getSettings()` | `array` | Returns the full `$settings` array. |
| `getSetting(string $name)` | `?SettingModel` | Performs a linear search through `$settings` matching on `SettingModel::getName()`. Returns the first matching model or `null` if not found. |
| `createSetting(int $package_id, string $name, string $value, int $perm, string $value_type, string $category)` | `int` | Checks whether a row with the same `package_id` and `name` already exists. Returns `0` if a duplicate is found. Otherwise inserts the new row and returns the auto-increment ID via `executeInsert()`. `$value_type` defaults to `"text"` and `$category` defaults to `"Miscellaneous"`. |

`fetchSettings()` and `initSettings()` both return `$this`, enabling the canonical bootstrap chain used in `awt_settings.php`:

```php
$settings->fetchSettings()->initSettings();
```

`createSetting()` does not refresh the in-memory `$settings` array after inserting. If code calls `createSetting()` and then `getSetting()` for the newly created name in the same request, `getSetting()` returns `null`. A subsequent full bootstrap or an explicit `fetchSettings()` call is required to make the new setting visible to lookups.

### 4.2 Config

**File:** `Config.php`
**Namespace:** `setting`

`Config` provides a static lookup facade that resolves a `SettingModel` from a previously registered PHP constant. It performs no database access and holds no mutable state between calls beyond the `$settingModel` static property used as a return buffer. It does not participate in the load-and-register lifecycle; it depends entirely on `Settings::initSettings()` having run before any call to `Config::getConfig()`.

**Properties**

| **Property** | **Type** | **Description** |
|---|---|---|
| `$settingModel` (static) | `SettingModel` | Last successfully resolved model. Overwritten on each successful call to `getConfig()`. This property is not meaningful as a cache; it exists only as a typed return buffer. |

**Methods**

| **Method** | **Returns** | **Description** |
|---|---|---|
| `getConfig(string $package_name, string $setting_name)` | `?SettingModel` | Derives the expected constant name from `$package_name` and `$setting_name` using the same normalisation rules as `SettingModel::createObjectConstant()` (uppercase, spaces and hyphens to underscores, prefixed with `SETT_`). Calls `defined()` to check existence, then `constant()` to retrieve the model. Returns `null` if the constant does not exist. |

`Config` is declared `final` and all methods are `static`. It cannot be extended or instantiated.

> Calling `Config::getConfig()` before `Settings::initSettings()` has registered the relevant constant returns `null`. Code that chains directly onto the return value without a null check, as shown in `index.php` (`Config::getConfig("AWT", "use packages")->getValue()`), will throw a fatal error if the constant is absent.

The constant name derivation in `Config::getConfig()` replaces both spaces (`' '`) and hyphens (`'-'`) with underscores before uppercasing. `SettingModel::createObjectConstant()` replaces only spaces. If a setting name or package name contains a hyphen, `Config::getConfig()` will normalise it to an underscore but `createObjectConstant()` will retain the hyphen, causing a lookup miss.

---

## 5. Entry Points

### 5.1 awt_settings.php

**File:** `awt_settings.php`
**Namespace:** global (no namespace declaration)

`awt_settings.php` bootstraps the settings subsystem for the entire request. It instantiates `Settings`, runs `fetchSettings()->initSettings()` to load and register all settings, then derives the `WEB_NAME` global constant. If the `SETT_AWT_WEBSITE_NAME` constant exists after initialisation, `WEB_NAME` is set to the value returned by `Config::getConfig("AWT", "website name")->getValue()`. Otherwise `WEB_NAME` defaults to the string `"AWT"`.

This file is included by `index.php` via `require_once` and must execute before any code that consumes setting constants or the `WEB_NAME` constant.

### 5.2 index.php

**File:** `index.php`
**Namespace:** global (no namespace declaration)

`index.php` is the HTTP front controller for the AWT framework. It sequences all bootstrap includes, constructs the package loader, router, and event dispatcher, conditionally handles a developer package installation endpoint, loads registered packages, collects their routers, resolves the current route, and renders the response.

Its interaction with the settings system is threefold:

1. It includes `awt_settings.php`, which runs the full settings bootstrap before any package or router code executes.
2. It conditionally reads `Config::getConfig("AWT", "use packages")->getValue()` to decide whether to call `$packages->load()`.
3. It passes the global `$settings` object into `$shared["AWT"]["Settings"]` so that the package loader and loaded packages can access the `Settings` service without re-instantiating it.

`index.php` also contains a debug-mode remote package installation block guarded by `DEBUG`, `REMOTE_INSTALL_FOR_DEVS`, the HTTP method, and the request URI `/dev/install`. This block verifies a `DEV_SECRET` posted value and a file upload before running the `PackageInstaller` chain.

---

## 6. Lifecycle

### 6.1 Phase 1: fetchSettings()

**Called by:** `awt_settings.php` directly on the `Settings` instance.
**State at entry:** `$settings` is an empty array. `DatabaseManager` is ready.
**What occurs:** `Settings::fetchSettings()` issues one SQL query joining `awt_setting` to `awt_package` on `package_id`. For each returned row it constructs a `SettingModel($row["id"], $row["package_name"], $row)` and stores it in `$this->settings[$row["id"]]`. The `SettingModel` constructor calls `parent::__construct()` which initialises the base model, sets `model_source`, `model_id`, and `id_column`, hydrates all public properties from `$data`, and blacklists `constName`, `type`, and `package_name` from base-model update operations.
**Must not do:** The implementor must not call `initSettings()` or any constant-dependent operation during this phase. Constants are not yet registered.

### 6.2 Phase 2: initSettings()

**Called by:** `awt_settings.php` as the second step in the method chain.
**State at entry:** `$this->settings` is fully populated with `SettingModel` instances. No PHP constants have been registered yet.
**What occurs:** `Settings::initSettings()` iterates `$this->settings` and calls `SettingModel::createObjectConstant()` on each. Each call derives the constant name, checks `defined()`, and if the constant is absent calls `define("SETT_{NAME}", $this->getObject())`, storing the full model object. After this phase completes, every loaded setting is accessible via `constant("SETT_...")`.
**Must not do:** The implementor must not rely on constants being available for settings further down the iteration. The iteration order is the insertion order of `$this->settings` (PHP array order by `id`), and each constant becomes available immediately after its own `define()` call, but cross-setting dependencies during this phase are unsupported.

### 6.3 Phase 3: Config::getConfig()

**Called by:** Any code after Phase 2 completes, including `awt_settings.php`, `index.php`, and any loaded package.
**State at entry:** All settings from the database are registered as PHP constants.
**What occurs:** `Config::getConfig($package_name, $setting_name)` normalises both arguments to uppercase with underscores, prepends `SETT_`, checks `defined()`, reads the constant with `constant()`, assigns it to the static buffer `$settingModel`, and returns it.
**Must not do:** Callers must not invoke `getConfig()` without checking the return value for `null` before chaining method calls. A `null` return indicates either that the constant was never registered (the setting does not exist in the database) or that the constant name derivation did not match.

### 6.4 Full Lifecycle Trace

```
index.php
└── require_once awt_settings.php
    └── new Settings()                          // constructs DatabaseManager, $settings = []
        └── fetchSettings()
            └── DatabaseManager::table("awt_setting")
                └── select([...])->join("awt_package",...)->get()
                    └── foreach $result as $setting
                        └── new SettingModel($id, $package_name, $setting)
                            ├── parent::__construct()           // base model init
                            ├── $this->model_source = "awt_setting"
                            ├── $this->model_id = $id
                            ├── $this->id_column = "id"
                            ├── hydrate public properties
                            └── paramBlackList(constName, type, package_name)
        └── initSettings()
            └── foreach $this->settings as $setting
                └── SettingModel::createObjectConstant()
                    ├── derive $constName = SETT_{PKG}_{NAME}
                    ├── defined($constName)?  // skip if already defined
                    └── define("SETT_" . $constName, $this->getObject())
    └── defined("SETT_AWT_WEBSITE_NAME")?
        ├── YES → Config::getConfig("AWT","website name")->getValue()
        │         └── define("WEB_NAME", $val)
        └── NO  → define("WEB_NAME", "AWT")

index.php (continued)
└── Config::getConfig("AWT","use packages")->getValue()  // read after bootstrap
    └── constant("SETT_AWT_USE_PACKAGES")->getValue()
        └── returns SettingModel::$value
```

---

## 7. Error Handling

| **Scenario** | **Behaviour** | **Notes** |
|---|---|---|
| `Config::getConfig()` called before `initSettings()` runs | Returns `null` because the constant is not yet defined. | Any chained method call (e.g., `->getValue()`) on the `null` return throws a fatal `Error`. Add a null check before chaining. |
| `Config::getConfig()` called with a name that has no matching constant | Returns `null` silently. | The caller in `index.php` chains `->getValue()` without a null check, causing a fatal error if the `"use packages"` setting is absent from the database. |
| `Settings::createSetting()` called for a duplicate `package_id` + `name` pair | Returns `0` without inserting. | Callers must check for a `0` return to detect the duplicate. No exception is thrown and no log entry is written. |
| `Settings::getSetting()` called for a name that does not exist in `$settings` | Returns `null`. | Callers must null-check the return. No exception is thrown. |
| `SettingModel::setValue()` database write fails | The base `Model::update()` call silently fails or throws depending on `DatabaseManager` implementation. `SettingModel` does not catch or surface the failure. | Wrap `setValue()` calls in a try/catch if the underlying `DatabaseManager` throws on failure. |
| `Settings::fetchSettings()` encounters a database error | Propagates whatever exception `DatabaseManager::get()` throws. Not caught inside `fetchSettings()`. | The exception will propagate to `awt_settings.php` and terminate the request with an unhandled exception. |
| Developer install block in `index.php`: missing file or wrong `DEV_SECRET` | `die(WEB_NAME . ": Wrong dev secret, or missing file.")` | Terminates the request immediately. Only reachable when `DEBUG` and `REMOTE_INSTALL_FOR_DEVS` are both truthy. |
| `PackageInstaller` chain throws `Throwable` | `die($e->getMessage())` | The install endpoint silently swallows the stack trace in the response body. |
| `$packages->load()` throws `Exception` | `die($e->getMessage())` | Package load failures terminate the request with the raw exception message. |
| `$page->render()` throws `Exception` | `die("Internal error: " . $e->getMessage())` | The full exception message is printed to the HTTP response, potentially leaking internal details to the client. |
| `SettingModel::convertType()` called (private, never called) | Assigns to undeclared `$this->type`. Produces a dynamic property assignment warning in PHP 8.2+. | Remove or complete this method. Connect it to `$this->value_type` coercion during construction if type-casting is required. |

---

## 8. Known Limitations

### 8.1 Architecture

| **Limitation** | **Impact** | **Notes** |
|---|---|---|
| Global PHP constants as the setting registry | Constants are process-global and cannot be unset. In long-running processes or test suites, a constant defined in one test bleeds into all subsequent tests. | Replace with a registry object (e.g., a static array on `Config`) that can be reset between runs. |
| Hyphen normalisation mismatch between `createObjectConstant()` and `Config::getConfig()` | Any setting whose package name or setting name contains a hyphen registers under a name with a literal hyphen, but `getConfig()` looks up a name with an underscore, causing a permanent lookup miss. | Align both methods to replace hyphens with underscores. Update `createObjectConstant()` to mirror the normalisation in `getConfig()`. |
| `Config::$settingModel` static property is overwritten on every `getConfig()` call | The property is not a cache; it holds only the last resolved model. Concurrent reads in an async environment would race on this property. | Remove the static property and return the constant value directly. |
| `SettingModel::convertType()` is dead code | `$this->type` is never declared and `convertType()` is never called, so value type coercion is never applied. | Either remove the method or call it during `__construct()` to coerce `$this->value` based on `$this->value_type`. |
| `createSetting()` does not update the in-memory `$settings` array | Newly created settings are invisible to `getSetting()` and `Config::getConfig()` within the same request. | After a successful insert, construct a new `SettingModel` and append it to `$this->settings`, then call `createObjectConstant()` on it. |

### 8.2 Scalability

| **Limitation** | **Impact** | **Notes** |
|---|---|---|
| All settings are loaded in one query at boot for every HTTP request | On installations with many packages and many settings, boot time increases linearly with the number of rows. No lazy loading is available. | Introduce a per-package lazy-load path that fetches settings only when a package is actually loaded. |
| `getSetting(string $name)` performs a linear scan | Every call iterates the full `$settings` array. With hundreds of settings and frequent lookups, this creates measurable overhead. | Index `$settings` by name in addition to by ID, or build a secondary name-keyed map after `fetchSettings()` completes. |
| `setValue()` issues one `UPDATE` per call with no batching | Bulk value updates require N round trips to the database. | Add a `setValues(array $pairs)` method on `Settings` that batches updates. |

### 8.3 Testing

| **Limitation** | **Impact** | **Notes** |
|---|---|---|
| `Settings` constructs `DatabaseManager` directly inside `__construct()` | The database dependency cannot be replaced with a test double without modifying the class. Unit tests require a real database connection. | Accept `DatabaseManager` as a constructor argument (constructor injection) to allow mock substitution. |
| `Config` uses PHP global constants | There is no mechanism to reset the constant registry between test cases. | Introduce a static `Config::reset()` method or replace constants with a static array for testability. |
| `SettingModel::setValue()` writes to the database immediately | Testing value changes requires a live database or a partial mock of the `table()->where()->update()` chain. | Separate mutation tracking from persistence; expose a `flush()` method that commits pending changes. |

### 8.4 Feature Gaps

| **Limitation** | **Impact** | **Notes** |
|---|---|---|
| `required_permission_level` is stored but never enforced in the provided code | Any caller can read or write any setting regardless of the user's permission level. | Add a permission check in `getValue()` and `setValue()` that compares against the authenticated user's level. |
| No setting change event is fired after `setValue()` | Packages that depend on a setting cannot react to runtime changes without polling. | Dispatch a framework event (e.g., `setting.changed`) from `setValue()` using the event dispatcher already present in `index.php`. |
| `value_type` is stored but `convertType()` is never called | All values remain as raw strings from the database regardless of their declared type. | Call a corrected type-coercion method during `SettingModel::__construct()` to cast `$this->value` to the appropriate PHP type. |
| No default-value fallback mechanism | If a setting row is deleted from the database, any constant-based lookup returns `null` and hard-coded defaults like `"AWT"` for `WEB_NAME` must be scattered across entry-point files. | Add a `$default` parameter to `Config::getConfig()` that is returned when the constant is absent. |

---

## 9. Usage Guide

### 9.1 Bootstrap and Initialisation

The settings subsystem is bootstrapped once per request by including `awt_settings.php`. `index.php` does this via `require_once`. The resulting `$settings` object is a global variable and is also injected into the shared package context.

```php
// awt_settings.php — framework bootstrap entry point
use setting\Settings;
use setting\Config;

$settings = new Settings();
$settings->fetchSettings()->initSettings();

if (defined("SETT_AWT_WEBSITE_NAME")) {
    $val = Config::getConfig("AWT", "website name")->getValue();
    define("WEB_NAME", $val);
} else {
    define("WEB_NAME", "AWT");
}
```

After this file executes, every setting in `awt_setting` is available as a PHP constant and through `Config::getConfig()`.

### 9.2 Reading a Setting Value

Use `Config::getConfig()` to retrieve a `SettingModel` and call `getValue()` on it. Always check for `null` before chaining.

```php
// any file running after awt_settings.php has been included
use setting\Config;

$model = Config::getConfig("MyPackage", "Max Upload Size");

if ($model !== null) {
    $maxUpload = $model->getValue(); // raw value as stored in the database
}
```

Alternatively, access the constant directly when the name is known at development time:

```php
// any file running after awt_settings.php has been included
if (defined("SETT_MYPACKAGE_MAX_UPLOAD_SIZE")) {
    $model = constant("SETT_MYPACKAGE_MAX_UPLOAD_SIZE");
    $maxUpload = $model->getValue();
}
```

### 9.3 Updating a Setting Value

Call `setValue()` on a retrieved `SettingModel`. The change is persisted to the database immediately.

```php
// any file with access to the $settings service or a SettingModel instance
use setting\Config;

$model = Config::getConfig("AWT", "Website Name");

if ($model !== null) {
    $model->setValue("My New Site Name");
    // $model->getValue() now returns "My New Site Name"
    // the awt_setting row is updated in the database
}
```

### 9.4 Creating a New Setting

Call `createSetting()` on the `Settings` service. The setting is not available via `Config::getConfig()` until the next request bootstrap unless a manual refresh is performed.

```php
// package install routine or admin controller
// assumes $settings is the Settings instance from $shared["AWT"]["Settings"]

$newId = $settings->createSetting(
    package_id:  42,
    name:        "Max Upload Size",
    value:       "10485760",
    perm:        3,
    value_type:  "number",
    category:    "Files"
);

if ($newId === 0) {
    // A setting with this package_id + name already exists; no row was inserted.
}
```

### 9.5 Choosing Between Settings and Config

| **Use case** | **Recommended API** |
|---|---|
| Reading a single setting value by package and name | `Config::getConfig($pkg, $name)` |
| Iterating all settings (e.g., rendering an admin panel) | `$settings->getSettings()` |
| Looking up a setting by name within the loaded collection | `$settings->getSetting($name)` |
| Updating a setting value | `$model->setValue($newValue)` on a retrieved `SettingModel` |
| Creating a new setting row | `$settings->createSetting(...)` |

---

## 10. Glossary

| **Term** | **Definition** |
|---|---|
| `SettingModel` | A model class in the `setting\model` namespace that represents a single row from the `awt_setting` table. Combines value-object accessors with an active-record `setValue()` write path. |
| `Settings` | The service class in the `setting` namespace responsible for loading all settings from the database and registering them as PHP constants. |
| `Config` | A `final` static facade class in the `setting` namespace that resolves a `SettingModel` from a PHP constant by name. Performs no database access. |
| `awt_setting` | The database table that stores all package setting rows. Each row holds a `package_id`, `name`, `value`, `value_type`, `category`, and `required_permission_level`. |
| `awt_package` | The database table joined during `fetchSettings()` to supply the human-readable `package_name` for each setting row. |
| `model_source` | A property on the base `model\Model` class that identifies the primary database table for the model instance. Set to `"awt_setting"` in `SettingModel::__construct()`. |
| `paramBlackList` | A method on `model\Model` that prevents a named property from being included in base-model update or insert operations. Used in `SettingModel` to exclude `constName`, `type`, and `package_name`. |
| `createObjectConstant()` | A method on `SettingModel` that derives a deterministic PHP constant name and calls `define()` to register the full model object under that name. |
| `SETT_` prefix | The string prefix prepended to every setting constant name. Combined with the normalised package name and setting name to form the full constant key (e.g., `SETT_AWT_WEBSITE_NAME`). |
| Constant name normalisation | The transformation applied to package and setting names before they become constant identifiers: convert to uppercase, replace spaces with underscores. `Config::getConfig()` also replaces hyphens; `createObjectConstant()` does not. |
| `WEB_NAME` | A global PHP constant defined in `awt_settings.php` that holds the site's display name, derived from the `AWT / Website Name` setting or defaulting to `"AWT"`. |
| `required_permission_level` | An integer stored on each `SettingModel` indicating the minimum user permission required to access or modify the setting. Not enforced by any method in the current codebase. |
| `value_type` | A string descriptor on `SettingModel` indicating the intended data type of `$value` (e.g., `"text"`, `"number"`). Currently stored but never applied for coercion. |
| `DatabaseManager` | An external query-builder service injected into `Settings`. Provides a fluent interface for constructing and executing SQL queries. Defined outside this subsystem. |
| Active record | A pattern where a model object both represents a database row and provides methods to persist changes to that row. `SettingModel::setValue()` follows this pattern. |
| Static facade | A class that exposes functionality exclusively through static methods, acting as a globally accessible entry point to an underlying subsystem. `Config` is a static facade over the PHP constant registry. |
| Write-through | A persistence strategy where a value is updated in the in-memory object and in the database within the same operation. `SettingModel::setValue()` is write-through. |

---

