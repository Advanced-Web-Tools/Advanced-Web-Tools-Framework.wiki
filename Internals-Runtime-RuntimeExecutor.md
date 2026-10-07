# runtime\RuntimeExecutor

[Framework Internals](Framework-Internals) · [Subsystem overview](Internals-Runtime) · [Developer guide](Developer-Guide-Runtimes)

Source: [awt_src/classes/runtime/RuntimeExecutor.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/runtime/RuntimeExecutor.php) · Snapshot `8411f4287706`.

Runtime state, package API classes, loader, executor and orchestrator have separate responsibilities. Dependency validation precedes package code and nested execution restores context.

## Imports and dependencies

```php
use cli\CLIHandler;
use context\Context;
use context\events\RespondContextEvent;
use object\ObjectHandler;
use runtime\enums\ERuntimeFlags;
use runtime\interface\api\IRuntimeAPI;
use runtime\interface\IRuntime;
use runtime\interface\IRuntimeExecutor;
use vfs\resource\event\ContextSwitchEvent;
```


## RuntimeExecutor

### Declaration and architectural role

```php
final class RuntimeExecutor implements IRuntimeExecutor
```


Source description (behavioral corrections are recorded in [Known discrepancies](Documentation-Discrepancies)):

Runs package APIs through one lifecycle and one request-wide registry.

### Constants, enum cases, traits and properties

Declarations below preserve visibility, type, default and modifiers exactly. A typed property without an initializer remains uninitialized until its constructor or another method assigns it. Mutable fields belong to this instance unless marked `static`; readonly fields can be initialized once. Constructor-promoted properties are also listed below.

| Member | Declaration | Purpose or source contract |
| --- | --- | --- |
| $sharedObjects | `public array $sharedObjects = [];` | Used by `inject()`, `capture()`, `executeMain()`. |
| $passableInstances | `public array $passableInstances = [];` | Used by `inject()`, `executeMain()`. |
| $routers | `public array $routers = [];` | Used by `executeMain()`. |
| $CLIHandler | `public ?CLIHandler $CLIHandler = null;` | Used by `inject()`. |
| $eventDispatcher | `public ?\event\EventDispatcher $eventDispatcher = null;` | Used by `activateContext()`, `inject()`, `waitForDependencies()`, `capture()`, `executeMain()`. |
| $runtime | `private IRuntime $runtime;` | Used by `setRuntime()`, `initRuntime()`, `setupEnvironment()`, `setup()`, `execute()`. |
| $api | `private IRuntimeAPI $api;` | Used by `initRuntime()`, `setupEnvironment()`, `setup()`, `execute()`. |
| $linkStack | `private array $linkStack = [];` | Used by `executeMain()`. |
| $dependencyRunner | `private ?\Closure $dependencyRunner = null;` | Used by `setDependencyRunner()`, `waitForDependencies()`. |
| Constructor-promoted | `public function __construct(private readonly \runtime\interface\IRuntimeFlagHandler $flagHandler = new RuntimeFlagHandler())` | Initialized from the constructor argument; default expression is evaluated when the argument is omitted. |

### Method index

| Method | Signature |
| --- | --- |
| [__construct](#method-__construct) | `public function __construct(private readonly \runtime\interface\IRuntimeFlagHandler $flagHandler = new RuntimeFlagHandler())` |
| [setDependencyRunner](#method-setdependencyrunner) | `public function setDependencyRunner(callable $runner): void` |
| [setRuntime](#method-setruntime) | `public function setRuntime(IRuntime $runtime): void` |
| [initRuntime](#method-initruntime) | `public function initRuntime(): void` |
| [setupEnvironment](#method-setupenvironment) | `public function setupEnvironment(): void` |
| [setup](#method-setup) | `public function setup(): void` |
| [execute](#method-execute) | `public function execute(): void` |
| [run](#method-run) | `public function run(IRuntime $runtime): void` |
| [loadAPI](#method-loadapi) | `private function loadAPI(string $file): IRuntimeAPI` |
| [activateContext](#method-activatecontext) | `private function activateContext(IRuntime $runtime): void` |
| [initialize](#method-initialize) | `private function initialize(IRuntimeAPI $api, IRuntime $runtime): void` |
| [inject](#method-inject) | `private function inject(IRuntimeAPI $api, IRuntime $runtime): void` |
| [waitForDependencies](#method-waitfordependencies) | `private function waitForDependencies(IRuntimeAPI $api, IRuntime $runtime): void` |
| [prepareAPI](#method-prepareapi) | `public function prepareAPI(IRuntimeAPI $api, IRuntime $runtime): void` |
| [capture](#method-capture) | `private function capture(IRuntimeAPI $api, IRuntime $runtime): void` |
| [runComponent](#method-runcomponent) | `private function runComponent(IRuntimeAPI $api, IRuntime $runtime): void` |
| [executeAPI](#method-executeapi) | `public function executeAPI(IRuntimeAPI $api, IRuntime $runtime): void` |
| [executeMain](#method-executemain) | `private function executeMain(IRuntimeAPI $api, IRuntime $runtime): void` |

<a id="method-__construct"></a>

### `__construct`

[Source line 27](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/runtime/RuntimeExecutor.php#L27)

```php
public function __construct(private readonly \runtime\interface\IRuntimeFlagHandler $flagHandler = new RuntimeFlagHandler());
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$flagHandler` | `private readonly \runtime\interface\IRuntimeFlagHandler $flagHandler = new RuntimeFlagHandler()` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


Concrete no-op/default hook: this method performs no work. Override it where the lifecycle or extension contract calls for behavior.

<a id="method-setdependencyrunner"></a>

### `setDependencyRunner`

[Source line 28](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/runtime/RuntimeExecutor.php#L28)

```php
public function setDependencyRunner(callable $runner): void
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$runner` | `callable $runner` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


State writes: `$this->dependencyRunner`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function setDependencyRunner(callable $runner): void { $this->dependencyRunner = \Closure::fromCallable($runner); }
```


</details>

<a id="method-setruntime"></a>

### `setRuntime`

[Source line 29](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/runtime/RuntimeExecutor.php#L29)

```php
public function setRuntime(IRuntime $runtime): void
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$runtime` | `IRuntime $runtime` | Runtime state carrying package metadata, flags and request registries. |


State writes: `$this->runtime`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function setRuntime(IRuntime $runtime): void { $this->runtime = $runtime; }
```


</details>

<a id="method-initruntime"></a>

### `initRuntime`

[Source line 30](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/runtime/RuntimeExecutor.php#L30)

```php
public function initRuntime(): void
```


State writes: `$this->api`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function initRuntime(): void
    {
        $this->activateContext($this->runtime);
        $this->api = $this->loadAPI($this->runtime->getRootPath() . 'main.php');
        $this->initialize($this->api, $this->runtime);
    }
```


</details>

<a id="method-setupenvironment"></a>

### `setupEnvironment`

[Source line 36](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/runtime/RuntimeExecutor.php#L36)

```php
public function setupEnvironment(): void
```


Delegates to `capture()`, `waitForDependencies()`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function setupEnvironment(): void
    {
        $this->api->environmentSetup();
        $this->capture($this->api, $this->runtime);
        $this->waitForDependencies($this->api, $this->runtime);
    }
```


</details>

<a id="method-setup"></a>

### `setup`

[Source line 42](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/runtime/RuntimeExecutor.php#L42)

```php
public function setup(): void
```


Delegates to `inject()`, `capture()`, `waitForDependencies()`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function setup(): void
    {
        $this->inject($this->api, $this->runtime);
        $this->api->setup();
        $this->capture($this->api, $this->runtime);
        $this->waitForDependencies($this->api, $this->runtime);
    }
```


</details>

<a id="method-execute"></a>

### `execute`

[Source line 49](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/runtime/RuntimeExecutor.php#L49)

```php
public function execute(): void
```


Delegates to `executeMain()`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function execute(): void { $this->executeMain($this->api, $this->runtime); }
```


</details>

<a id="method-run"></a>

### `run`

[Source line 51](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/runtime/RuntimeExecutor.php#L51)

```php
public function run(IRuntime $runtime): void
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$runtime` | `IRuntime $runtime` | Runtime state carrying package metadata, flags and request registries. |


Delegates to `activateContext()`, `loadAPI()`, `runComponent()`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function run(IRuntime $runtime): void
    {
        // Local variables survive nested dependency executions on this executor.
        $this->activateContext($runtime);
        $api = $this->loadAPI($runtime->getRootPath() . 'main.php');
        $this->runComponent($api, $runtime);
    }
```


</details>

<a id="method-loadapi"></a>

### `loadAPI`

[Source line 59](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/runtime/RuntimeExecutor.php#L59)

```php
private function loadAPI(string $file): IRuntimeAPI
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$file` | `string $file` | Uploaded file array, file object or path according to the declared contract. |


Return expressions (including local callbacks): `$api`.

Explicit exceptions: `\runtime\exceptions\RuntimeException`. The guards in the implementation below show when each is raised; exceptions from collaborators also propagate unless caught.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
private function loadAPI(string $file): IRuntimeAPI
    {
        $api = ObjectHandler::createObjectFromFile($file);
        if (!$api instanceof IRuntimeAPI) {
            throw new \runtime\exceptions\RuntimeException("Runtime file must declare a package RuntimeAPI: {$file}");
        }
        return $api;
    }
```


</details>

<a id="method-activatecontext"></a>

### `activateContext`

[Source line 68](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/runtime/RuntimeExecutor.php#L68)

```php
private function activateContext(IRuntime $runtime): void
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$runtime` | `IRuntime $runtime` | Runtime state carrying package metadata, flags and request registries. |


State writes: `$this->eventDispatcher`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
private function activateContext(IRuntime $runtime): void
    {
        $this->eventDispatcher ??= $runtime->getEventDispatcher();
        $runtime->setEventDispatcher($this->eventDispatcher);
        $dispatcher = $runtime->getEventDispatcher();
        $dispatcher->removeListeners('context.get');
        $dispatcher->addListener('context.get', new RespondContextEvent(
            new Context($runtime->getRootPath(), $runtime->getRuntimeName(), (string) $runtime->getRuntimeId())
        ));
    }
```


</details>

<a id="method-initialize"></a>

### `initialize`

[Source line 79](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/runtime/RuntimeExecutor.php#L79)

```php
private function initialize(IRuntimeAPI $api, IRuntime $runtime): void
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$api` | `IRuntimeAPI $api` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |
| `$runtime` | `IRuntime $runtime` | Runtime state carrying package metadata, flags and request registries. |


Delegates to `activateContext()`, `inject()`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
private function initialize(IRuntimeAPI $api, IRuntime $runtime): void
    {
        $this->activateContext($runtime);
        $api->setInfo($runtime);
        // Each component owns its flags; they must not leak from its linker.
        $runtime->setFlags([]);
        $runtime->setWaitFor([]);
        $this->inject($api, $runtime);
    }
```


</details>

<a id="method-inject"></a>

### `inject`

[Source line 89](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/runtime/RuntimeExecutor.php#L89)

```php
private function inject(IRuntimeAPI $api, IRuntime $runtime): void
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$api` | `IRuntimeAPI $api` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |
| `$runtime` | `IRuntime $runtime` | Runtime state carrying package metadata, flags and request registries. |


Computes or delegates the operation shown below; no explicit receiver property assignment or throw occurs in this method.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
private function inject(IRuntimeAPI $api, IRuntime $runtime): void
    {
        if ($this->eventDispatcher !== null) $runtime->setEventDispatcher($this->eventDispatcher);
        $runtime->setSharedRegistry($this->sharedObjects);
        $runtime->setPassable($this->passableInstances);
        if (property_exists($api, 'eventDispatcher')) {
            $api->eventDispatcher = $runtime->getEventDispatcher();
        }
        if ($this->CLIHandler !== null && property_exists($api, 'CLIHandler')) {
            $api->CLIHandler = $this->CLIHandler;
        }
    }
```


</details>

<a id="method-waitfordependencies"></a>

### `waitForDependencies`

[Source line 102](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/runtime/RuntimeExecutor.php#L102)

```php
private function waitForDependencies(IRuntimeAPI $api, IRuntime $runtime): void
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$api` | `IRuntimeAPI $api` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |
| `$runtime` | `IRuntime $runtime` | Runtime state carrying package metadata, flags and request registries. |


Explicit exceptions: `\runtime\exceptions\RuntimeException`. The guards in the implementation below show when each is raised; exceptions from collaborators also propagate unless caught.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
private function waitForDependencies(IRuntimeAPI $api, IRuntime $runtime): void
    {
        $waits = $runtime->getWaitFor();
        foreach (array_unique($waits) as $name) {
            if ($this->dependencyRunner === null) {
                throw new \runtime\exceptions\RuntimeException("No dependency scheduler available for {$name}.");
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
    }
```


</details>

<a id="method-prepareapi"></a>

### `prepareAPI`

[Source line 121](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/runtime/RuntimeExecutor.php#L121)

```php
public function prepareAPI(IRuntimeAPI $api, IRuntime $runtime): void
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$api` | `IRuntimeAPI $api` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |
| `$runtime` | `IRuntime $runtime` | Runtime state carrying package metadata, flags and request registries. |


Delegates to `initialize()`, `capture()`, `waitForDependencies()`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function prepareAPI(IRuntimeAPI $api, IRuntime $runtime): void
    {
        $this->initialize($api, $runtime);
        $api->environmentSetup();
        $this->capture($api, $runtime);
        $this->waitForDependencies($api, $runtime);
        $api->setup();
        $this->capture($api, $runtime);
        $this->waitForDependencies($api, $runtime);
    }
```


</details>

<a id="method-capture"></a>

### `capture`

[Source line 132](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/runtime/RuntimeExecutor.php#L132)

```php
private function capture(IRuntimeAPI $api, IRuntime $runtime): void
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$api` | `IRuntimeAPI $api` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |
| `$runtime` | `IRuntime $runtime` | Runtime state carrying package metadata, flags and request registries. |


State writes: `$this->sharedObjects`, `$this->eventDispatcher`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
private function capture(IRuntimeAPI $api, IRuntime $runtime): void
    {
        $runtime->setFlags($this->flagHandler->normalize($runtime->getFlags()));
        $this->sharedObjects = $runtime->getSharedRegistry();
        if (isset($api->eventDispatcher)) {
            $this->eventDispatcher = $api->eventDispatcher;
            $runtime->setEventDispatcher($this->eventDispatcher);
        }
    }
```


</details>

<a id="method-runcomponent"></a>

### `runComponent`

[Source line 142](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/runtime/RuntimeExecutor.php#L142)

```php
private function runComponent(IRuntimeAPI $api, IRuntime $runtime): void
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$api` | `IRuntimeAPI $api` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |
| `$runtime` | `IRuntime $runtime` | Runtime state carrying package metadata, flags and request registries. |


Delegates to `prepareAPI()`, `executeAPI()`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
private function runComponent(IRuntimeAPI $api, IRuntime $runtime): void
    {
        $this->prepareAPI($api, $runtime);
        $this->executeAPI($api, $runtime);
    }
```


</details>

<a id="method-executeapi"></a>

### `executeAPI`

[Source line 148](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/runtime/RuntimeExecutor.php#L148)

```php
public function executeAPI(IRuntimeAPI $api, IRuntime $runtime): void
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$api` | `IRuntimeAPI $api` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |
| `$runtime` | `IRuntime $runtime` | Runtime state carrying package metadata, flags and request registries. |


Delegates to `executeMain()`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function executeAPI(IRuntimeAPI $api, IRuntime $runtime): void
    {
        $this->executeMain($api, $runtime);
    }
```


</details>

<a id="method-executemain"></a>

### `executeMain`

[Source line 153](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/runtime/RuntimeExecutor.php#L153)

```php
private function executeMain(IRuntimeAPI $api, IRuntime $runtime): void
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$api` | `IRuntimeAPI $api` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |
| `$runtime` | `IRuntime $runtime` | Runtime state carrying package metadata, flags and request registries. |


State writes: `$this->sharedObjects`, `$this->eventDispatcher`, `$this->passableInstances[$runtime->getRuntimeName()][get_class($api)]`, `$this->routers[]`, `$this->linkStack[$path]`.

Explicit exceptions: `\runtime\exceptions\RuntimeException`. The guards in the implementation below show when each is raised; exceptions from collaborators also propagate unless caught.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
private function executeMain(IRuntimeAPI $api, IRuntime $runtime): void
    {
        $this->activateContext($runtime);
        $this->inject($api, $runtime);
        $switch = new ContextSwitchEvent();
        $switch->contextName = $runtime->getRuntimeName();
        $dispatcher = $runtime->getEventDispatcher();
        $dispatcher->removeListeners('vfs.context.request');
        $dispatcher->addListener('vfs.context.request', $switch);
        $api->main();
        $flags = $this->flagHandler->normalize($runtime->getFlags());
        $this->sharedObjects = $runtime->getSharedRegistry();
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
                throw new \runtime\exceptions\RuntimeException('Router runtimes must provide getRouters().');
            }
            $this->routers[] = $api;
        }
        if (in_array(ERuntimeFlags::RuntimeLinker, $flags, true)) {
            if (!$api instanceof \runtime\interface\api\IRuntimeLinkerCapabilities) {
                throw new \runtime\exceptions\RuntimeException('Linker runtimes must implement IRuntimeLinkerCapabilities.');
            }
            foreach ($api->getLinks() as $file) {
                $path = realpath($file);
                if ($path === false || !str_starts_with($path, realpath($runtime->getRootPath()) . DIRECTORY_SEPARATOR)) {
                    throw new \runtime\exceptions\RuntimeException("Linked runtime must be inside its package: {$file}");
                }
                if (isset($this->linkStack[$path])) {
                    throw new \runtime\exceptions\RuntimeException("Circular runtime link: {$file}");
                }
                $this->linkStack[$path] = true;
                try {
                    // A separate state prevents child flags/waits from overwriting its parent.
                    $child = Runtime::create($runtime->getPackage());
                    $child->rootPath = $runtime->getRootPath();
                    $child->setEventDispatcher($dispatcher);
                    $this->runComponent($this->loadAPI($path), $child);
                } finally {
                    unset($this->linkStack[$path]);
                    $this->activateContext($runtime);
                    $this->inject($api, $runtime);
                }
            }
        }
    }
```


</details>

## Related types

- [cli\CLIHandler](Internals-Cli-CLIHandler)

- [context\Context](Internals-Context-Context)

- [context\events\RespondContextEvent](Internals-Context-Events-RespondContextEvent)

- [event\EventDispatcher](Internals-Event-EventDispatcher)

- [object\ObjectHandler](Internals-Object-ObjectHandler)

- [runtime\enums\ERuntimeFlags](Internals-Runtime-Enums-ERuntimeFlags)

- [runtime\exceptions\RuntimeException](Internals-Runtime-Exceptions-RuntimeException)

- [runtime\interface\IRuntime](Internals-Runtime-Interface-IRuntime)

- [runtime\interface\IRuntimeExecutor](Internals-Runtime-Interface-IRuntimeExecutor)

- [runtime\interface\IRuntimeFlagHandler](Internals-Runtime-Interface-IRuntimeFlagHandler)

- [runtime\interface\api\IRuntimeAPI](Internals-Runtime-Interface-Api-IRuntimeAPI)

- [runtime\interface\api\IRuntimeLinkerCapabilities](Internals-Runtime-Interface-Api-IRuntimeLinkerCapabilities)

- [vfs\resource\event\ContextSwitchEvent](Internals-Vfs-Resource-Event-ContextSwitchEvent)
