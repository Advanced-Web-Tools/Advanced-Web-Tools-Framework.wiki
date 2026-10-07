# runtime\interface\api\IRuntimeAPI

[Framework Internals](Framework-Internals) · [Subsystem overview](Internals-Runtime) · [Developer guide](Developer-Guide-Runtimes)

Source: [awt_src/classes/runtime/interface/api/IRuntimeAPI.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/runtime/interface/api/IRuntimeAPI.php) · Snapshot `8411f4287706`.

Runtime state, package API classes, loader, executor and orchestrator have separate responsibilities. Dependency validation precedes package code and nested execution restores context.

## Imports and dependencies

```php
use runtime\interface\IRuntime;
```


## IRuntimeAPI

### Declaration and architectural role

```php
interface IRuntimeAPI
```


Source description (behavioral corrections are recorded in [Known discrepancies](Documentation-Discrepancies)):

Provides a set of methods that are called by the RuntimeExecutor to set up and execute the runtime.

### Constants, enum cases, traits and properties

No own constants, enum cases, traits or property declarations. Inherited members are documented on the parent reference page.

### Method index

| Method | Signature |
| --- | --- |
| [getRuntime](#method-getruntime) | `public function getRuntime(): IRuntime` |
| [setInfo](#method-setinfo) | `public function setInfo(IRuntime $runtime): void` |
| [environmentSetup](#method-environmentsetup) | `public function environmentSetup(): void` |
| [setup](#method-setup) | `public function setup(): void` |
| [main](#method-main) | `public function main(): void` |

<a id="method-getruntime"></a>

### `getRuntime`

[Source line 38](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/runtime/interface/api/IRuntimeAPI.php#L38)

```php
public function getRuntime(): IRuntime;
```


@return IRuntime

Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

<a id="method-setinfo"></a>

### `setInfo`

[Source line 45](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/runtime/interface/api/IRuntimeAPI.php#L45)

```php
public function setInfo(IRuntime $runtime): void;
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$runtime` | `IRuntime $runtime` | Base runtime object containing universal information about the runtime. |


This method is called by RuntimeExecutor to set the runtime information.
@param IRuntime $runtime Base runtime object containing universal information about the runtime.
@return void

Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

<a id="method-environmentsetup"></a>

### `environmentSetup`

[Source line 53](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/runtime/interface/api/IRuntimeAPI.php#L53)

```php
public function environmentSetup(): void;
```


This method is called by RuntimeExecutor to set up the runtime environment.
Should be used to set `RuntimeFlags`, `waitForPackages` and `addCommand`.
If another developer is modifying this method through inheritance, make sure to call the parent method.
@return void

Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

<a id="method-setup"></a>

### `setup`

[Source line 65](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/runtime/interface/api/IRuntimeAPI.php#L65)

```php
public function setup(): void;
```


This method is called by RuntimeExecutor to prepare the `main()` method.
This method can be empty; its primary purpose is to provide a way for a developer to create a custom setup without modifying the base class `environmentSetup()`.
Examples:
- Create factories
- Create routes
- Create controllers
- Create and add event listeners
@return void

Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

<a id="method-main"></a>

### `main`

[Source line 81](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/runtime/interface/api/IRuntimeAPI.php#L81)

```php
public function main(): void;
```


This method is called by RuntimeExecutor to execute the main logic of the runtime.

Can be empty if the runtime only provides dependencies to other packages.
When implemented, it should contain the runtime's core purposes and logic.

Examples:
- Register controllers
- Register routes
- Link other runtimes
- Dispatch events

@return void

Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

## Related types

- [runtime\interface\IRuntime](Internals-Runtime-Interface-IRuntime)
