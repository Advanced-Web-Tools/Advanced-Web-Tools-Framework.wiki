# runtime\interface\IRuntimeExecutor

[Framework Internals](Framework-Internals) · [Subsystem overview](Internals-Runtime) · [Developer guide](Developer-Guide-Runtimes)

Source: [awt_src/classes/runtime/interface/IRuntimeExecutor.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/runtime/interface/IRuntimeExecutor.php) · Snapshot `8411f4287706`.

Runtime state, package API classes, loader, executor and orchestrator have separate responsibilities. Dependency validation precedes package code and nested execution restores context.

## IRuntimeExecutor

### Declaration and architectural role

```php
interface IRuntimeExecutor
```


### Constants, enum cases, traits and properties

No own constants, enum cases, traits or property declarations. Inherited members are documented on the parent reference page.

### Method index

| Method | Signature |
| --- | --- |
| [setRuntime](#method-setruntime) | `public function setRuntime(IRuntime $runtime): void` |
| [initRuntime](#method-initruntime) | `public function initRuntime(): void` |
| [setupEnvironment](#method-setupenvironment) | `public function setupEnvironment(): void` |
| [setup](#method-setup) | `public function setup(): void` |
| [execute](#method-execute) | `public function execute(): void` |
| [run](#method-run) | `public function run(IRuntime $runtime): void` |
| [setDependencyRunner](#method-setdependencyrunner) | `public function setDependencyRunner(callable $runner): void` |

<a id="method-setruntime"></a>

### `setRuntime`

[Source line 5](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/runtime/interface/IRuntimeExecutor.php#L5)

```php
public function setRuntime(IRuntime $runtime): void;
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$runtime` | `IRuntime $runtime` | Runtime state carrying package metadata, flags and request registries. |


Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

<a id="method-initruntime"></a>

### `initRuntime`

[Source line 6](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/runtime/interface/IRuntimeExecutor.php#L6)

```php
public function initRuntime(): void;
```


Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

<a id="method-setupenvironment"></a>

### `setupEnvironment`

[Source line 7](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/runtime/interface/IRuntimeExecutor.php#L7)

```php
public function setupEnvironment(): void;
```


Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

<a id="method-setup"></a>

### `setup`

[Source line 8](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/runtime/interface/IRuntimeExecutor.php#L8)

```php
public function setup(): void;
```


Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

<a id="method-execute"></a>

### `execute`

[Source line 9](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/runtime/interface/IRuntimeExecutor.php#L9)

```php
public function execute(): void;
```


Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

<a id="method-run"></a>

### `run`

[Source line 10](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/runtime/interface/IRuntimeExecutor.php#L10)

```php
public function run(IRuntime $runtime): void;
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$runtime` | `IRuntime $runtime` | Runtime state carrying package metadata, flags and request registries. |


Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

<a id="method-setdependencyrunner"></a>

### `setDependencyRunner`

[Source line 11](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/runtime/interface/IRuntimeExecutor.php#L11)

```php
public function setDependencyRunner(callable $runner): void;
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$runner` | `callable $runner` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.
