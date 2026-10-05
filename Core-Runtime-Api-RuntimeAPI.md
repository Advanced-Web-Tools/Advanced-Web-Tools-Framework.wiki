# `runtime\api\RuntimeAPI`

[Core index](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Reference) · [Package execution guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Modules)

## Purpose

Base extension point for package startup. Override main() and optionally environmentSetup() and setup().

## How it works

Package metadata is distinct from execution state. RuntimeLoader/Creator create state; RuntimeOrchestrator validates and orders execution; RuntimeExecutor injects context/registries and runs environmentSetup → setup → main. Linked components have independent flags and waits.

## Declaration and source

Source: [awt_src/classes/runtime/api/RuntimeAPI.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/awt_src/classes/runtime/api/RuntimeAPI.php) (declaration near line 14).

```php
abstract class RuntimeAPI implements IRuntimeAPI, IRuntimeBaseCapabilities
```

Related contracts and collaborators (including the parent reference where available):

- [`cli\CLIHandler`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Cli-CLIHandler)
- [`cli\interfaces\CLICommand`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Cli-Interfaces-CLICommand)
- [`event\EventDispatcher`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Event-EventDispatcher)
- [`object\ObjectHandler`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Object-ObjectHandler)
- [`package\model\InstalledPackage`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Package-Model-InstalledPackage)
- [`runtime\enums\ERuntimeFlags`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Runtime-Enums-ERuntimeFlags)
- [`runtime\interface\IRuntime`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Runtime-Interface-IRuntime)
- [`runtime\interface\api\IRuntimeAPI`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Runtime-Interface-Api-IRuntimeAPI)
- [`runtime\interface\api\IRuntimeBaseCapabilities`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Runtime-Interface-Api-IRuntimeBaseCapabilities)

## Properties, constants, and enum cases

These are members declared in this file. Inherited members are documented on the parent reference. A typed property without a declaration default is uninitialized until assigned; constructor/setup assignments may initialize it. Private/protected members are implementation details.

### `$id`

```php
protected int $id;
```

Used by `setInfo()`. These operations describe how the state is initialized, read, or changed.

### `$name`

```php
protected string $name;
```

Used by `setInfo()`, `setShared()`, `getPassable()`. These operations describe how the state is initialized, read, or changed.

### `$rootPath`

```php
protected string $rootPath;
```

Used by `setInfo()`, `getLocalObject()`. These operations describe how the state is initialized, read, or changed.

### `$runtimePath`

```php
protected string $runtimePath;
```

Used by `setInfo()`. These operations describe how the state is initialized, read, or changed.

### `$package`

```php
protected InstalledPackage $package;
```

Used by `setInfo()`. These operations describe how the state is initialized, read, or changed.

### `$runtime`

```php
protected IRuntime $runtime;
```

Used by `setInfo()`, `getRuntime()`, `setRuntimeFlag()`, `waitForPackage()`, `setShared()`, `getShared()`, `getPassable()`. These operations describe how the state is initialized, read, or changed.

### `$eventDispatcher`

```php
public EventDispatcher $eventDispatcher;
```

Used by `setInfo()`. These operations describe how the state is initialized, read, or changed.

### `$CLIHandler`

```php
public CLIHandler $CLIHandler;
```

Used by `addCommand()`. These operations describe how the state is initialized, read, or changed.

## Methods

Signatures are copied from PHP declarations, including visibility, parameter types/defaults, and return types. Prose describes local behavior; expandable implementation blocks preserve exact conditions. Some older PHPDoc describes historical behavior—use the shown implementation and feature guide when they differ.

### `setInfo()`

Runs the setInfo operation. Updates `$this->runtime`, `$this->package`, `$this->id`, `$this->name`, `$this->rootPath`, `$this->runtimePath`, `$this->eventDispatcher`.

```php
public function setInfo(IRuntime $runtime): void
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
        $this->package = $runtime->getPackage();
        $this->id = $runtime->getRuntimeId();
        $this->name = $runtime->getRuntimeName();
        $this->rootPath = rtrim($runtime->getRootPath(), DIRECTORY_SEPARATOR);
        $this->runtimePath = $this->rootPath;
        $this->eventDispatcher = $runtime->getEventDispatcher();
```

</details>

### `getRuntime()`

Returns `$this->runtime`.

```php
public function getRuntime(): IRuntime
```

Return contract: `IRuntime`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->runtime;
```

</details>

### `environmentSetup()`

No operation in this base implementation. Subclasses can supply lifecycle or extension behavior.

```php
public function environmentSetup(): void
```

Return contract: `void`.

### `setup()`

No operation in this base implementation. Subclasses can supply lifecycle or extension behavior.

```php
public function setup(): void
```

Return contract: `void`.

### `main()`

Contract declaration: the implementation must supply this operation with the parameter and return types shown below.

```php
abstract public function main(): void
```

Return contract: `void`.

### `setRuntimeFlag()`

Runs the setRuntimeFlag operation.

```php
public function setRuntimeFlag(ERuntimeFlags|\packages\runtime\handler\enums\ERuntimeFlags $flag): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `ERuntimeFlags&#124;\packages\runtime\handler\enums\ERuntimeFlags $flag` | See signature for accepted type and optional default. |

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->runtime->setFlags([...$this->runtime->getFlags(), $flag]);
```

</details>

### `waitForPackage()`

Runs the waitForPackage operation.

```php
public function waitForPackage(string $package): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $package` | See signature for accepted type and optional default. |

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->runtime->setWaitFor([...$this->runtime->getWaitFor(), $package]);
```

</details>

### `waitForRuntime()`

Runs the waitForRuntime operation. Uses `waitForPackage()`.

```php
public function waitForRuntime(string $package): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $package` | See signature for accepted type and optional default. |

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->waitForPackage($package);
```

</details>

### `setShared()`

Runs the setShared operation.

```php
public function setShared(string $name, mixed $share): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $name` | See signature for accepted type and optional default. |
| `mixed $share` | See signature for accepted type and optional default. |

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$shared = $this->runtime->getSharedRegistry();
        $shared[$this->name][$name] = $share;
        $this->runtime->setSharedRegistry($shared);
```

</details>

### `getShared()`

Runs the getShared operation.

```php
public function getShared(string $name, string $shared, ?string $expectedType = null): mixed
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $name` | See signature for accepted type and optional default. |
| `string $shared` | See signature for accepted type and optional default. |
| `?string $expectedType = null` | See signature for accepted type and optional default. |

Return contract: `mixed`.

Direct exception construction: `\RuntimeException`. Calls to collaborators can also propagate exceptions.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$value = $this->runtime->getSharedRegistry()[$name][$shared] ?? null;
        if ($value !== null && $expectedType !== null && !$value instanceof $expectedType) {
            throw new \RuntimeException('Unexpected shared type ' . get_debug_type($value) . "; expected {$expectedType}.");
        }
        return $value;
```

</details>

### `getPassable()`

Returns `$this->runtime->getPassable($this->name)[$className] ?? null`.

```php
public function getPassable(string $className): ?object
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $className` | See signature for accepted type and optional default. |

Return contract: `?object`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->runtime->getPassable($this->name)[$className] ?? null;
```

</details>

### `getLocalObject()`

Returns `ObjectHandler::createObjectFromFile($this->rootPath . '/' . ltrim($pathFromRoot, '/'))`.

```php
public function getLocalObject(string $pathFromRoot): ?object
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $pathFromRoot` | See signature for accepted type and optional default. |

Return contract: `?object`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return ObjectHandler::createObjectFromFile($this->rootPath . '/' . ltrim($pathFromRoot, '/'));
```

</details>

### `addCommand()`

Runs the addCommand operation.

```php
public function addCommand(CLICommand $command): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `CLICommand $command` | See signature for accepted type and optional default. |

Return contract: `void`.

Direct exception construction: `\LogicException`. Calls to collaborators can also propagate exceptions.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
if (PHP_SAPI === 'cli') {
            if (!isset($this->CLIHandler)) throw new \LogicException('CLI handler is unavailable.');
            $this->CLIHandler->addCommand($command);
        }
```

</details>

## Example

The framework bootstrap supplies constants/autoloading. Variables such as $controller, $dispatcher, $db, and paths below represent dependencies already initialized by the caller.

```php
namespace runtime\api;

use cli\CLIHandler;
use cli\interfaces\CLICommand;
use event\EventDispatcher;
use object\ObjectHandler;
use package\model\InstalledPackage;
use runtime\enums\ERuntimeFlags;
use runtime\interface\api\IRuntimeAPI;
use runtime\interface\api\IRuntimeBaseCapabilities;
use runtime\interface\IRuntime;

final class HelloMain extends \runtime\api\RuntimeAPI
{
    public function main(): void
    {
        $this->setShared('greeting', 'Hello Ada');
    }
}
```

For a complete feature workflow, see [Package execution guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Modules).
