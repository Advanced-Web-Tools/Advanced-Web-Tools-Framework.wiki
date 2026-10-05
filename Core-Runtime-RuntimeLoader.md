# `runtime\RuntimeLoader`

[Core index](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Reference) · [Package execution guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Modules)

## Purpose

Loads active executable packages through the package service and creates their runtime state.

## How it works

Package metadata is distinct from execution state. RuntimeLoader/Creator create state; RuntimeOrchestrator validates and orders execution; RuntimeExecutor injects context/registries and runs environmentSetup → setup → main. Linked components have independent flags and waits.

## Declaration and source

Source: [awt_src/classes/runtime/RuntimeLoader.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/awt_src/classes/runtime/RuntimeLoader.php) (declaration near line 6).

```php
class RuntimeLoader implements IRuntimeLoader
```

Related contracts and collaborators (including the parent reference where available):

- [`package\model\service\interface\IPackageService`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Package-Model-Service-Interface-IPackageService)
- [`runtime\interface\IRuntimeCreator`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Runtime-Interface-IRuntimeCreator)
- [`runtime\interface\IRuntimeLoader`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Runtime-Interface-IRuntimeLoader)

## Properties, constants, and enum cases

These are members declared in this file. Inherited members are documented on the parent reference. A typed property without a declaration default is uninitialized until assigned; constructor/setup assignments may initialize it. Private/protected members are implementation details.

### `$runtimes`

```php
public array $runtimes = [];
```

Declared default: `[]`.

Used by `load()`, `getLoaded()`. These operations describe how the state is initialized, read, or changed.

### `$packageService`

```php
private IPackageService $packageService;
```

Constructor-promoted property: initialized from the corresponding constructor argument. A default on that argument applies when omitted.

Used by `load()`. These operations describe how the state is initialized, read, or changed.

### `$runtimeCreator`

```php
private IRuntimeCreator $runtimeCreator;
```

Constructor-promoted property: initialized from the corresponding constructor argument. A default on that argument applies when omitted.

Used by `load()`. These operations describe how the state is initialized, read, or changed.

## Methods

Signatures are copied from PHP declarations, including visibility, parameter types/defaults, and return types. Prose describes local behavior; expandable implementation blocks preserve exact conditions. Some older PHPDoc describes historical behavior—use the shown implementation and feature guide when they differ.

### `__construct()`

There is no additional constructor body. Any constructor-promoted parameters initialize their corresponding properties.

```php
public function __construct(private IPackageService $packageService, private IRuntimeCreator $runtimeCreator)
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `private IPackageService $packageService` | See signature for accepted type and optional default. |
| `private IRuntimeCreator $runtimeCreator` | See signature for accepted type and optional default. |

Return contract: no explicit PHP return type.

### `load()`

Runs the load operation. Updates `$this->runtimes`, `$this->runtimes[]`.

```php
public function load(): void
```

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->runtimes = [];
        foreach ($this->packageService->getActive() as $package) {
            if ($package->getType() !== 0) $this->runtimes[] = $this->runtimeCreator->create($package);
        }
```

</details>

### `getLoaded()`

Returns `$this->runtimes`.

```php
public function getLoaded(): array
```

Return contract: `array`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->runtimes;
```

</details>

## Example

The framework bootstrap supplies constants/autoloading. Variables such as $controller, $dispatcher, $db, and paths below represent dependencies already initialized by the caller.

```php
namespace runtime;

use package\model\service\interface\IPackageService;
use runtime\interface\IRuntimeCreator;
use runtime\interface\IRuntimeLoader;

// The caller supplies an initialized RuntimeLoader implementation/instance.
function inspectRuntimeLoader(\runtime\RuntimeLoader $component): mixed
{
    return $component->getLoaded();
}
```

For a complete feature workflow, see [Package execution guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Modules).
