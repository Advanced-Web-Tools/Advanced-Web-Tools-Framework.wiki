# `packages\runtime\handler\RuntimeHandler`

[Core index](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Reference) · [Legacy packages guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Modules)

## Purpose

Compatibility wrapper for preparing/executing APIs through the native runtime executor.

## How it works

These classes preserve existing package APIs. The web/CLI bootstrap executes packages through runtime\ classes. Legacy flags and two-argument getPassable calls are adapted. Do not interchange the native and legacy method signatures.

## Declaration and source

Source: [awt_src/classes/packages/runtime/handler/RuntimeHandler.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/awt_src/classes/packages/runtime/handler/RuntimeHandler.php) (declaration near line 16).

```php
class RuntimeHandler extends RuntimeExceptions
```

Related contracts and collaborators (including the parent reference where available):

- [`cli\CLIHandler`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Cli-CLIHandler)
- [`context\events\RespondContextEvent`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Context-Events-RespondContextEvent)
- [`event\EventDispatcher`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Event-EventDispatcher)
- [`object\ObjectHandler`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Object-ObjectHandler)
- [`packages\runtime\Runtime`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Packages-Runtime-Runtime)
- [`packages\runtime\api\RuntimeAPI`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Packages-Runtime-Api-RuntimeAPI)
- [`packages\runtime\handler\RuntimeExceptions`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Packages-Runtime-Handler-RuntimeExceptions)
- [`packages\runtime\interface\IRuntime`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Packages-Runtime-Interface-IRuntime)
- [`runtime\RuntimeExecutor`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Runtime-RuntimeExecutor)
- [`runtime\compatibility\LegacyRuntimeAdapter`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Runtime-Compatibility-LegacyRuntimeAdapter)
- [`vfs\resource\event\ContextSwitchEvent`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Vfs-Resource-Event-ContextSwitchEvent)

## Properties, constants, and enum cases

These are members declared in this file. Inherited members are documented on the parent reference. A typed property without a declaration default is uninitialized until assigned; constructor/setup assignments may initialize it. Private/protected members are implementation details.

### `$runtime`

```php
protected RuntimeAPI $runtime;
```

Used by `runtimeCreator()`, `execute()`, `flagHandler()`. These operations describe how the state is initialized, read, or changed.

### `$runtimeState`

```php
protected \runtime\Runtime $runtimeState;
```

Used by `runtimeCreator()`, `execute()`, `flagHandler()`. These operations describe how the state is initialized, read, or changed.

### `$executor`

```php
protected RuntimeExecutor $executor;
```

Used by `__construct()`, `configureExecutor()`, `syncExecutor()`, `runtimeCreator()`, `execute()`. These operations describe how the state is initialized, read, or changed.

### `$passableInstances`

```php
public array $passableInstances = [];
```

Declared default: `[]`.

Used by `configureExecutor()`, `syncExecutor()`. These operations describe how the state is initialized, read, or changed.

### `$routers`

```php
public array $routers = [];
```

Declared default: `[]`.

Used by `configureExecutor()`, `syncExecutor()`. These operations describe how the state is initialized, read, or changed.

### `$sharedObjects`

```php
public array $sharedObjects = [];
```

Declared default: `[]`.

Used by `configureExecutor()`, `syncExecutor()`. These operations describe how the state is initialized, read, or changed.

### `$vfsContext`

```php
public ContextSwitchEvent $vfsContext;
```

Used by `__construct()`. These operations describe how the state is initialized, read, or changed.

### `$respondContext`

```php
public RespondContextEvent $respondContext;
```

State supplied through construction or exposed to collaborators; no direct own-method reference is present in this file.

### `$CLIHandler`

```php
public ?CLIHandler $CLIHandler = null;
```

Declared default: `null`.

Used by `configureExecutor()`. These operations describe how the state is initialized, read, or changed.

### `$eventDispatcher`

```php
public EventDispatcher $eventDispatcher;
```

Used by `configureExecutor()`, `syncExecutor()`, `runtimeCreator()`. These operations describe how the state is initialized, read, or changed.

## Methods

Signatures are copied from PHP declarations, including visibility, parameter types/defaults, and return types. Prose describes local behavior; expandable implementation blocks preserve exact conditions. Some older PHPDoc describes historical behavior—use the shown implementation and feature guide when they differ.

### `__construct()`

Initializes the instance and its dependencies. Constructor-promoted parameters also initialize the properties documented above.

```php
public function __construct()
```

Return contract: no explicit PHP return type.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->executor = new RuntimeExecutor();
        $this->vfsContext = new ContextSwitchEvent();
```

</details>

### `configureExecutor()`

Runs the configureExecutor operation.

```php
protected function configureExecutor(): void
```

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->executor->sharedObjects = $this->sharedObjects;
        $this->executor->passableInstances = $this->passableInstances;
        $this->executor->routers = $this->routers;
        $this->executor->eventDispatcher = $this->eventDispatcher;
        $this->executor->CLIHandler = $this->CLIHandler;
```

</details>

### `syncExecutor()`

Runs the syncExecutor operation. Updates `$this->sharedObjects`, `$this->passableInstances`, `$this->routers`, `$this->eventDispatcher`.

```php
protected function syncExecutor(): void
```

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->sharedObjects = $this->executor->sharedObjects;
        $this->passableInstances = $this->executor->passableInstances;
        $this->routers = $this->executor->routers;
        $this->eventDispatcher = $this->executor->eventDispatcher ?? $this->eventDispatcher;
```

</details>

### `runtimeCreator()`

Runs the runtimeCreator operation. Updates `$this->runtime`, `$this->runtimeState`. Uses `configureExecutor()`, `syncExecutor()`.

```php
public function runtimeCreator(RuntimeAPI $package, Runtime $origin): IRuntime
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `RuntimeAPI $package` | See signature for accepted type and optional default. |
| `Runtime $origin` | See signature for accepted type and optional default. |

Return contract: `IRuntime`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->configureExecutor();
        $this->runtime = $package;
        $this->runtimeState = \runtime\Runtime::create(LegacyRuntimeAdapter::installedPackage($origin));
        $this->runtimeState->setEventDispatcher($this->eventDispatcher);
        $this->executor->prepareAPI($package, $this->runtimeState);
        $this->syncExecutor();
        return $package;
```

</details>

### `execute()`

Runs the execute operation. Uses `syncExecutor()`.

```php
public function execute(): void
```

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->executor->executeAPI($this->runtime, $this->runtimeState);
        $this->syncExecutor();
```

</details>

### `flagHandler()`

Runs the flagHandler operation.

```php
public function flagHandler(): void
```

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->runtimeState->setFlags((new \runtime\RuntimeFlagHandler())->normalize($this->runtime->configurationFlags));
```

</details>

### `loadLinked()`

Runs the loadLinked operation.

```php
public function loadLinked(RuntimeAPI $runtime): array
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `RuntimeAPI $runtime` | See signature for accepted type and optional default. |

Return contract: `array`.

Direct exception construction: `\RuntimeException`. Calls to collaborators can also propagate exceptions.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$objects = [];
        foreach ($runtime->links ?? [] as $file) {
            $object = ObjectHandler::createObjectFromFile($file);
            if (!$object instanceof RuntimeAPI) throw new \RuntimeException("Missing legacy RuntimeAPI in {$file}");
            $objects[] = $object;
        }
        return $objects;
```

</details>

### `resetRuntimeHandler()`

Runs the resetRuntimeHandler operation.

```php
protected function resetRuntimeHandler(): void
```

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
// Request-wide shared/passable registries deliberately survive package boundaries.
```

</details>

## Example

The framework bootstrap supplies constants/autoloading. Variables such as $controller, $dispatcher, $db, and paths below represent dependencies already initialized by the caller.

```php
namespace packages\runtime\handler;

use cli\CLIHandler;
use context\events\RespondContextEvent;
use event\EventDispatcher;
use object\ObjectHandler;
use packages\runtime\api\RuntimeAPI;
use packages\runtime\interface\IRuntime;
use packages\runtime\Runtime;
use runtime\compatibility\LegacyRuntimeAdapter;
use runtime\RuntimeExecutor;
use vfs\resource\event\ContextSwitchEvent;

// Integration helper: caller supplies the initialized component and inputs.
function useRuntimeHandler(\packages\runtime\handler\RuntimeHandler $component, RuntimeAPI $package, Runtime $origin): void
{
    $component->runtimeCreator($package, $origin);
}
```

For a complete feature workflow, see [Legacy packages guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Modules).
