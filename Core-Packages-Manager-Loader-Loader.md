# `packages\manager\loader\Loader`

[Core index](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Reference) · [Legacy packages guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Modules)

## Purpose

Compatibility entry point that delegates package execution to the native runtime engine.

## How it works

These classes preserve existing package APIs. The web/CLI bootstrap executes packages through runtime\ classes. Legacy flags and two-argument getPassable calls are adapted. Do not interchange the native and legacy method signatures.

## Declaration and source

Source: [awt_src/classes/packages/manager/loader/Loader.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/awt_src/classes/packages/manager/loader/Loader.php) (declaration near line 15).

```php
final class Loader extends RuntimeHandler
```

Related contracts and collaborators (including the parent reference where available):

- [`context\Context`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Context-Context)
- [`context\events\RespondContextEvent`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Context-Events-RespondContextEvent)
- [`object\ObjectHandler`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Object-ObjectHandler)
- [`packages\manager\PackageManager`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Packages-Manager-PackageManager)
- [`packages\runtime\Runtime`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Packages-Runtime-Runtime)
- [`packages\runtime\api\RuntimeAPI`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Packages-Runtime-Api-RuntimeAPI)
- [`packages\runtime\handler\RuntimeHandler`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Packages-Runtime-Handler-RuntimeHandler)
- [`runtime\RuntimeOrchestrator`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Runtime-RuntimeOrchestrator)
- [`runtime\compatibility\LegacyRuntimeAdapter`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Runtime-Compatibility-LegacyRuntimeAdapter)

## Properties, constants, and enum cases

These are members declared in this file. Inherited members are documented on the parent reference. A typed property without a declaration default is uninitialized until assigned; constructor/setup assignments may initialize it. Private/protected members are implementation details.

### `$loadingList`

```php
public array $loadingList = [];
```

Declared default: `[]`.

Used by `__construct()`, `load()`. These operations describe how the state is initialized, read, or changed.

### `$active`

```php
public array $active = [];
```

Declared default: `[]`.

Used by `__construct()`, `load()`. These operations describe how the state is initialized, read, or changed.

### `$loaded`

```php
public array $loaded = [];
```

Declared default: `[]`.

Used by `load()`. These operations describe how the state is initialized, read, or changed.

### `$waitListTrack`

```php
public array $waitListTrack = [];
```

Declared default: `[]`.

State supplied through construction or exposed to collaborators; no direct own-method reference is present in this file.

### `$installed`

```php
private array $installed = [];
```

Declared default: `[]`.

Used by `__construct()`, `load()`. These operations describe how the state is initialized, read, or changed.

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
parent::__construct();
        $manager = new PackageManager();
        $manager->fetchPackages();
        $this->active = $manager->getActive();
        $this->loadingList = $this->active;
        $this->installed = (new \package\model\service\PackageService(
            new \package\model\repository\PackageRepository()
        ))->getInstalled();
```

</details>

### `load()`

Runs the load operation. Updates `$this->loaded[$name]`, `$this->loadingList`. Uses `configureExecutor()`, `syncExecutor()`.

```php
public function load(): void
```

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->configureExecutor();
        $runtimes = [];
        foreach ($this->loadingList as $origin) {
            $state = \runtime\Runtime::create(LegacyRuntimeAdapter::installedPackage($origin));
            $state->setEventDispatcher($this->eventDispatcher);
            $runtimes[] = $state;
        }
        (new RuntimeOrchestrator($this->executor, $runtimes, $this->installed))->run();
        $this->syncExecutor();
        foreach ($this->active as $name => $origin) $this->loaded[$name] = $origin;
        $this->loadingList = [];
        $this->eventDispatcher->removeListeners('context.get');
```

</details>

### `extractPackageObject()`

Runs the extractPackageObject operation.

```php
public function extractPackageObject(Runtime $runtime): array
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `Runtime $runtime` | See signature for accepted type and optional default. |

Return contract: `array`.

Direct exception construction: `\RuntimeException`. Calls to collaborators can also propagate exceptions.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->eventDispatcher->removeListeners('context.get');
        $this->eventDispatcher->addListener('context.get', new RespondContextEvent(
            new Context(PACKAGES . str_replace(' ', '', $runtime->name), $runtime->name, (string) $runtime->getId())
        ));
        $object = ObjectHandler::createObjectFromFile(PACKAGES . str_replace(' ', '', $runtime->name) . '/main.php');
        if (!$object instanceof RuntimeAPI) throw new \RuntimeException('Missing legacy RuntimeAPI: ' . $runtime->name);
        return [$object];
```

</details>

## Example

The framework bootstrap supplies constants/autoloading. Variables such as $controller, $dispatcher, $db, and paths below represent dependencies already initialized by the caller.

```php
namespace packages\manager\loader;

use context\Context;
use context\events\RespondContextEvent;
use object\ObjectHandler;
use packages\manager\PackageManager;
use packages\runtime\api\RuntimeAPI;
use packages\runtime\handler\RuntimeHandler;
use packages\runtime\Runtime;
use runtime\compatibility\LegacyRuntimeAdapter;
use runtime\RuntimeOrchestrator;

// Integration helper: caller supplies the initialized component and inputs.
function useLoader(\packages\manager\loader\Loader $component): void
{
    $component->load();
}
```

For a complete feature workflow, see [Legacy packages guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Modules).
