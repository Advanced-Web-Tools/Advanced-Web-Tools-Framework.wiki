# `runtime\RuntimeExecutor`

[Core index](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Reference) · [Package execution guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Modules)

## Purpose

Loads package API objects and executes their lifecycle, linked components, context changes, and request registries.

## How it works

Package metadata is distinct from execution state. RuntimeLoader/Creator create state; RuntimeOrchestrator validates and orders execution; RuntimeExecutor injects context/registries and runs environmentSetup → setup → main. Linked components have independent flags and waits.

## Declaration and source

Source: [awt_src/classes/runtime/RuntimeExecutor.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/awt_src/classes/runtime/RuntimeExecutor.php) (declaration near line 17).

```php
final class RuntimeExecutor implements IRuntimeExecutor
```

Related contracts and collaborators (including the parent reference where available):

- [`cli\CLIHandler`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Cli-CLIHandler)
- [`context\Context`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Context-Context)
- [`context\events\RespondContextEvent`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Context-Events-RespondContextEvent)
- [`object\ObjectHandler`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Object-ObjectHandler)
- [`packages\runtime\api\RuntimeAPI`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Packages-Runtime-Api-RuntimeAPI)
- [`runtime\compatibility\LegacyRuntimeAdapter`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Runtime-Compatibility-LegacyRuntimeAdapter)
- [`runtime\enums\ERuntimeFlags`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Runtime-Enums-ERuntimeFlags)
- [`runtime\interface\IRuntime`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Runtime-Interface-IRuntime)
- [`runtime\interface\IRuntimeExecutor`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Runtime-Interface-IRuntimeExecutor)
- [`runtime\interface\api\IRuntimeAPI`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Runtime-Interface-Api-IRuntimeAPI)
- [`vfs\resource\event\ContextSwitchEvent`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Vfs-Resource-Event-ContextSwitchEvent)

## Properties, constants, and enum cases

These are members declared in this file. Inherited members are documented on the parent reference. A typed property without a declaration default is uninitialized until assigned; constructor/setup assignments may initialize it. Private/protected members are implementation details.

### `$sharedObjects`

```php
public array $sharedObjects = [];
```

Declared default: `[]`.

Used by `inject()`, `prepareAPI()`, `executeMain()`. These operations describe how the state is initialized, read, or changed.

### `$passableInstances`

```php
public array $passableInstances = [];
```

Declared default: `[]`.

Used by `inject()`, `executeMain()`. These operations describe how the state is initialized, read, or changed.

### `$routers`

```php
public array $routers = [];
```

Declared default: `[]`.

Used by `executeMain()`. These operations describe how the state is initialized, read, or changed.

### `$CLIHandler`

```php
public ?CLIHandler $CLIHandler = null;
```

Declared default: `null`.

Used by `inject()`. These operations describe how the state is initialized, read, or changed.

### `$eventDispatcher`

```php
public ?\event\EventDispatcher $eventDispatcher = null;
```

Declared default: `null`.

Used by `activateContext()`, `inject()`, `waitForDependencies()`, `prepareAPI()`, `executeMain()`. These operations describe how the state is initialized, read, or changed.

### `$runtime`

```php
private IRuntime $runtime;
```

Used by `setRuntime()`, `initRuntime()`, `setup()`, `execute()`. These operations describe how the state is initialized, read, or changed.

### `$api`

```php
private LegacyAPI|IRuntimeAPI $api;
```

Used by `initRuntime()`, `setupEnvironment()`, `setup()`, `execute()`. These operations describe how the state is initialized, read, or changed.

### `$linkStack`

```php
private array $linkStack = [];
```

Declared default: `[]`.

Used by `executeMain()`. These operations describe how the state is initialized, read, or changed.

### `$dependencyRunner`

```php
private ?\Closure $dependencyRunner = null;
```

Declared default: `null`.

Used by `setDependencyRunner()`, `waitForDependencies()`. These operations describe how the state is initialized, read, or changed.

### `$flagHandler`

```php
private readonly \runtime\interface\IRuntimeFlagHandler $flagHandler = new RuntimeFlagHandler();
```

Declared default: `new RuntimeFlagHandler()`.

Constructor-promoted property: initialized from the corresponding constructor argument. A default on that argument applies when omitted.

Used by `prepareAPI()`, `executeMain()`. These operations describe how the state is initialized, read, or changed.

## Methods

Signatures are copied from PHP declarations, including visibility, parameter types/defaults, and return types. Prose describes local behavior; expandable implementation blocks preserve exact conditions. Some older PHPDoc describes historical behavior—use the shown implementation and feature guide when they differ.

### `__construct()`

There is no additional constructor body. Any constructor-promoted parameters initialize their corresponding properties.

```php
public function __construct(private readonly \runtime\interface\IRuntimeFlagHandler $flagHandler = new RuntimeFlagHandler())
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `private readonly \runtime\interface\IRuntimeFlagHandler $flagHandler = new RuntimeFlagHandler()` | See signature for accepted type and optional default. |

Return contract: no explicit PHP return type.

### `setDependencyRunner()`

Runs the setDependencyRunner operation. Updates `$this->dependencyRunner`.

```php
public function setDependencyRunner(callable $runner): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `callable $runner` | See signature for accepted type and optional default. |

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->dependencyRunner = \Closure::fromCallable($runner);
```

</details>

### `setRuntime()`

Runs the setRuntime operation. Updates `$this->runtime`.

```php
public function setRuntime(IRuntime $runtime): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `IRuntime $runtime` | See signature for accepted type and optional default. |

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->runtime = $runtime;
```

</details>

### `initRuntime()`

Runs the initRuntime operation. Updates `$this->api`. Uses `activateContext()`, `loadAPI()`, `initialize()`.

```php
public function initRuntime(): void
```

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->activateContext($this->runtime);
        $this->api = $this->loadAPI($this->runtime->getRootPath() . 'main.php');
        $this->initialize($this->api, $this->runtime);
```

</details>

### `setupEnvironment()`

Runs the setupEnvironment operation.

```php
public function setupEnvironment(): void
```

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->api->environmentSetup();
```

</details>

### `setup()`

Runs the setup operation. Uses `inject()`.

```php
public function setup(): void
```

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->inject($this->api, $this->runtime); $this->api->setup();
```

</details>

### `execute()`

Runs the execute operation. Uses `executeMain()`.

```php
public function execute(): void
```

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->executeMain($this->api, $this->runtime);
```

</details>

### `run()`

Runs the run operation. Uses `activateContext()`, `loadAPI()`, `runComponent()`.

```php
public function run(IRuntime $runtime): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `IRuntime $runtime` | See signature for accepted type and optional default. |

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
// Local variables survive nested dependency executions on this executor.
        $this->activateContext($runtime);
        $api = $this->loadAPI($runtime->getRootPath() . 'main.php');
        $this->runComponent($api, $runtime);
```

</details>

### `loadAPI()`

Runs the loadAPI operation.

```php
private function loadAPI(string $file): LegacyAPI|IRuntimeAPI
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $file` | See signature for accepted type and optional default. |

Return contract: `LegacyAPI&#124;IRuntimeAPI`.

Direct exception construction: `\RuntimeException`. Calls to collaborators can also propagate exceptions.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$api = ObjectHandler::createObjectFromFile($file);
        if (!$api instanceof LegacyAPI && !$api instanceof IRuntimeAPI) {
            throw new \RuntimeException("Runtime file must declare a package RuntimeAPI: {$file}");
        }
        return $api;
```

</details>

### `activateContext()`

Runs the activateContext operation. Updates `$this->eventDispatcher`.

```php
private function activateContext(IRuntime $runtime): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `IRuntime $runtime` | See signature for accepted type and optional default. |

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->eventDispatcher ??= $runtime->getEventDispatcher();
        $runtime->setEventDispatcher($this->eventDispatcher);
        $dispatcher = $runtime->getEventDispatcher();
        $dispatcher->removeListeners('context.get');
        $dispatcher->addListener('context.get', new RespondContextEvent(
            new Context($runtime->getRootPath(), $runtime->getRuntimeName(), (string) $runtime->getRuntimeId())
        ));
```

</details>

### `initialize()`

Runs the initialize operation. Uses `activateContext()`, `inject()`.

```php
private function initialize(LegacyAPI|IRuntimeAPI $api, IRuntime $runtime): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `LegacyAPI&#124;IRuntimeAPI $api` | See signature for accepted type and optional default. |
| `IRuntime $runtime` | See signature for accepted type and optional default. |

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->activateContext($runtime);
        if ($api instanceof LegacyAPI) {
            LegacyRuntimeAdapter::initialize($api, $runtime);
        } else {
            $api->setInfo($runtime);
        }
        // Each component owns its flags; they must not leak from its linker.
        $runtime->setFlags([]);
        $runtime->setWaitFor([]);
        $this->inject($api, $runtime);
```

</details>

### `inject()`

Runs the inject operation.

```php
private function inject(LegacyAPI|IRuntimeAPI $api, IRuntime $runtime): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `LegacyAPI&#124;IRuntimeAPI $api` | See signature for accepted type and optional default. |
| `IRuntime $runtime` | See signature for accepted type and optional default. |

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
if ($this->eventDispatcher !== null) $runtime->setEventDispatcher($this->eventDispatcher);
        $runtime->setSharedRegistry($this->sharedObjects);
        $runtime->setPassable($this->passableInstances);
        if ($api instanceof LegacyAPI) {
            LegacyRuntimeAdapter::inject($api, $runtime, $this->sharedObjects, $this->passableInstances);
        }
        if ($this->CLIHandler !== null && property_exists($api, 'CLIHandler')) {
            $api->CLIHandler = $this->CLIHandler;
        }
```

</details>

### `waitForDependencies()`

Runs the waitForDependencies operation. Updates `$this->dependencyRunner`. Uses `inject()`.

```php
private function waitForDependencies(LegacyAPI|IRuntimeAPI $api, IRuntime $runtime): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `LegacyAPI&#124;IRuntimeAPI $api` | See signature for accepted type and optional default. |
| `IRuntime $runtime` | See signature for accepted type and optional default. |

Return contract: `void`.

Direct exception construction: `\RuntimeException`. Calls to collaborators can also propagate exceptions.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$waits = $api instanceof LegacyAPI ? $api->waitList : $runtime->getWaitFor();
        foreach (array_unique($waits) as $name) {
            if ($this->dependencyRunner === null) {
                throw new \RuntimeException("No dependency scheduler available for {$name}.");
            }
            ($this->dependencyRunner)($name);
        }
        // A dependency may have changed the context and request registries.
        if ($this->eventDispatcher !== null) $runtime->setEventDispatcher($this->eventDispatcher);
        $dispatcher = $runtime->getEventDispatcher();
        $dispatcher->removeListeners('context.get');
        $dispatcher->addListener('context.get', new RespondContextEvent(
            new Context($runtime->getRootPath(), $runtime->getRuntimeName(), (string) $runtime->getRuntimeId())
        ));
        $this->inject($api, $runtime);
```

</details>

### `prepareAPI()`

Runs the prepareAPI operation. Updates `$this->sharedObjects`, `$this->eventDispatcher`, `$this->sharedObjects`, `$this->eventDispatcher`. Uses `initialize()`, `waitForDependencies()`.

```php
public function prepareAPI(LegacyAPI|IRuntimeAPI $api, IRuntime $runtime): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `LegacyAPI&#124;IRuntimeAPI $api` | See signature for accepted type and optional default. |
| `IRuntime $runtime` | See signature for accepted type and optional default. |

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->initialize($api, $runtime);
        $api->environmentSetup();
        $flags = $api instanceof LegacyAPI ? $api->configurationFlags : $runtime->getFlags();
        $runtime->setFlags($this->flagHandler->normalize($flags));
        $this->sharedObjects = $api instanceof LegacyAPI ? $api->shared : $runtime->getSharedRegistry();
        if (isset($api->eventDispatcher)) {
            $this->eventDispatcher = $api->eventDispatcher;
            $runtime->setEventDispatcher($this->eventDispatcher);
        }
        $this->waitForDependencies($api, $runtime);
        $api->setup();
        // Capture runtime waits declared in setup, without repeating setup.
        $shared = $api instanceof LegacyAPI ? $api->shared : $runtime->getSharedRegistry();
        $this->sharedObjects = $shared;
        if (isset($api->eventDispatcher)) {
            $this->eventDispatcher = $api->eventDispatcher;
            $runtime->setEventDispatcher($this->eventDispatcher);
        }
        $this->waitForDependencies($api, $runtime);
```

</details>

### `runComponent()`

Runs the runComponent operation. Uses `prepareAPI()`, `executeAPI()`.

```php
private function runComponent(LegacyAPI|IRuntimeAPI $api, IRuntime $runtime): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `LegacyAPI&#124;IRuntimeAPI $api` | See signature for accepted type and optional default. |
| `IRuntime $runtime` | See signature for accepted type and optional default. |

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->prepareAPI($api, $runtime);
        $this->executeAPI($api, $runtime);
```

</details>

### `executeAPI()`

Runs the executeAPI operation. Uses `executeMain()`.

```php
public function executeAPI(LegacyAPI|IRuntimeAPI $api, IRuntime $runtime): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `LegacyAPI&#124;IRuntimeAPI $api` | See signature for accepted type and optional default. |
| `IRuntime $runtime` | See signature for accepted type and optional default. |

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->executeMain($api, $runtime);
```

</details>

### `executeMain()`

Runs the executeMain operation. Updates `$this->sharedObjects`, `$this->eventDispatcher`, `$this->passableInstances[$runtime->getRuntimeName()][get_class($api)]`, `$this->routers[]`, `$this->linkStack[$path]`. Uses `runComponent()`, `loadAPI()`.

```php
private function executeMain(LegacyAPI|IRuntimeAPI $api, IRuntime $runtime): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `LegacyAPI&#124;IRuntimeAPI $api` | See signature for accepted type and optional default. |
| `IRuntime $runtime` | See signature for accepted type and optional default. |

Return contract: `void`.

Direct exception construction: `\RuntimeException`. Calls to collaborators can also propagate exceptions.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$switch = new ContextSwitchEvent();
        $switch->contextName = $runtime->getRuntimeName();
        $dispatcher = $runtime->getEventDispatcher();
        $dispatcher->removeListeners('vfs.context.request');
        $dispatcher->addListener('vfs.context.request', $switch);
        $api->main();
        $flags = $this->flagHandler->normalize($api instanceof LegacyAPI ? $api->configurationFlags : $runtime->getFlags());
        $this->sharedObjects = $api instanceof LegacyAPI ? $api->shared : $runtime->getSharedRegistry();
        if (isset($api->eventDispatcher)) {
            $this->eventDispatcher = $api->eventDispatcher;
            $runtime->setEventDispatcher($this->eventDispatcher);
            $dispatcher = $this->eventDispatcher;
        }
        if (in_array(ERuntimeFlags::CreatePassable, $flags, true)) {
            $this->passableInstances[$runtime->getRuntimeName()][get_class($api)] = $api;
        }
        if (in_array(ERuntimeFlags::Router, $flags, true)) {
            if (!method_exists($api, 'getRouters')) {
                throw new \RuntimeException('Router runtimes must provide getRouters().');
            }
            $this->routers[] = $api;
        }
        if (in_array(ERuntimeFlags::RuntimeLinker, $flags, true)) {
            foreach ($api->links ?? [] as $file) {
                $path = realpath($file);
                if ($path === false || !str_starts_with($path, realpath($runtime->getRootPath()) . DIRECTORY_SEPARATOR)) {
                    throw new \RuntimeException("Linked runtime must be inside its package: {$file}");
                }
                if (isset($this->linkStack[$path])) {
                    throw new \RuntimeException("Circular runtime link: {$file}");
                }
                $this->linkStack[$path] = true;
                try {
                    // A separate state prevents child flags/waits from overwriting its parent.
                    $child = Runtime::create($runtime->getPackage());
                    $child->setEventDispatcher($dispatcher);
                    $this->runComponent($this->loadAPI($path), $child);
                } finally {
                    unset($this->linkStack[$path]);
                }
            }
        }
```

</details>

## Example

The framework bootstrap supplies constants/autoloading. Variables such as $controller, $dispatcher, $db, and paths below represent dependencies already initialized by the caller.

```php
namespace runtime;

use cli\CLIHandler;
use context\Context;
use context\events\RespondContextEvent;
use object\ObjectHandler;
use packages\runtime\api\RuntimeAPI as LegacyAPI;
use runtime\compatibility\LegacyRuntimeAdapter;
use runtime\enums\ERuntimeFlags;
use runtime\interface\api\IRuntimeAPI;
use runtime\interface\IRuntime;
use runtime\interface\IRuntimeExecutor;
use vfs\resource\event\ContextSwitchEvent;

// Integration helper: caller supplies the initialized component and inputs.
function useRuntimeExecutor(\runtime\RuntimeExecutor $component, callable $runner): void
{
    $component->setDependencyRunner($runner);
}
```

For a complete feature workflow, see [Package execution guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Modules).
