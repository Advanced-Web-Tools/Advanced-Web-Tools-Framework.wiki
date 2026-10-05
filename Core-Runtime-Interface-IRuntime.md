# `runtime\interface\IRuntime`

[Core index](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Reference) · [Package execution guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Modules)

## Purpose

Defines the IRuntime contract for interchangeable implementations. Its methods specify the required operations and PHP type constraints.

## How it works

Package metadata is distinct from execution state. RuntimeLoader/Creator create state; RuntimeOrchestrator validates and orders execution; RuntimeExecutor injects context/registries and runs environmentSetup → setup → main. Linked components have independent flags and waits.

## Declaration and source

Source: [awt_src/classes/runtime/interface/IRuntime.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/awt_src/classes/runtime/interface/IRuntime.php) (declaration near line 22).

```php
interface IRuntime
```

Related contracts and collaborators (including the parent reference where available):

- [`event\EventDispatcher`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Event-EventDispatcher)
- [`package\model\InstalledPackage`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Package-Model-InstalledPackage)
- [`runtime\enums\ERuntimeStatus`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Runtime-Enums-ERuntimeStatus)

## Properties, constants, and enum cases

These are members declared in this file. Inherited members are documented on the parent reference. A typed property without a declaration default is uninitialized until assigned; constructor/setup assignments may initialize it. Private/protected members are implementation details.

No properties, constants, or enum cases are declared directly.

## Methods

Signatures are copied from PHP declarations, including visibility, parameter types/defaults, and return types. Prose describes local behavior; expandable implementation blocks preserve exact conditions. Some older PHPDoc describes historical behavior—use the shown implementation and feature guide when they differ.

### `create()`

Contract declaration: the implementation must supply this operation with the parameter and return types shown below.

```php
public static function create(?InstalledPackage $package): IRuntime
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `?InstalledPackage $package` | See signature for accepted type and optional default. |

Return contract: `IRuntime`.

### `getEventDispatcher()`

Contract declaration: the implementation must supply this operation with the parameter and return types shown below.

```php
public function getEventDispatcher(): EventDispatcher
```

Return contract: `EventDispatcher`.

### `setEventDispatcher()`

Contract declaration: the implementation must supply this operation with the parameter and return types shown below.

```php
public function setEventDispatcher(EventDispatcher $eventDispatcher): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `EventDispatcher $eventDispatcher` | See signature for accepted type and optional default. |

Return contract: `void`.

### `getRuntimeId()`

Contract declaration: the implementation must supply this operation with the parameter and return types shown below.

```php
public function getRuntimeId(): int
```

Return contract: `int`.

### `getRuntimeName()`

Contract declaration: the implementation must supply this operation with the parameter and return types shown below.

```php
public function getRuntimeName(): string
```

Return contract: `string`.

### `setRuntimeStatus()`

Contract declaration: the implementation must supply this operation with the parameter and return types shown below.

```php
public function setRuntimeStatus(ERuntimeStatus $status): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `ERuntimeStatus $status` | See signature for accepted type and optional default. |

Return contract: `void`.

### `getRuntimeStatus()`

Contract declaration: the implementation must supply this operation with the parameter and return types shown below.

```php
public function getRuntimeStatus(): ERuntimeStatus
```

Return contract: `ERuntimeStatus`.

### `getPackage()`

Contract declaration: the implementation must supply this operation with the parameter and return types shown below.

```php
public function getPackage(): InstalledPackage
```

Return contract: `InstalledPackage`.

### `getRootPath()`

Contract declaration: the implementation must supply this operation with the parameter and return types shown below.

```php
public function getRootPath(): string
```

Return contract: `string`.

### `setFlags()`

Contract declaration: the implementation must supply this operation with the parameter and return types shown below.

```php
public function setFlags (array $flags): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `array $flags` | See signature for accepted type and optional default. |

Return contract: `void`.

### `getFlags()`

Contract declaration: the implementation must supply this operation with the parameter and return types shown below.

```php
public function getFlags(): array
```

Return contract: `array`.

### `setWaitFor()`

Contract declaration: the implementation must supply this operation with the parameter and return types shown below.

```php
public function setWaitFor(array $package): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `array $package` | See signature for accepted type and optional default. |

Return contract: `void`.

### `getWaitFor()`

Contract declaration: the implementation must supply this operation with the parameter and return types shown below.

```php
public function getWaitFor(): array
```

Return contract: `array`.

### `setPassable()`

Contract declaration: the implementation must supply this operation with the parameter and return types shown below.

```php
public function setPassable(array $passable): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `array $passable` | See signature for accepted type and optional default. |

Return contract: `void`.

### `getPassable()`

Contract declaration: the implementation must supply this operation with the parameter and return types shown below.

```php
public function getPassable(string $name): array
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $name` | See signature for accepted type and optional default. |

Return contract: `array`.

### `setSharedRegistry()`

Contract declaration: the implementation must supply this operation with the parameter and return types shown below.

```php
public function setSharedRegistry(array $shared): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `array $shared` | See signature for accepted type and optional default. |

Return contract: `void`.

### `getSharedRegistry()`

Contract declaration: the implementation must supply this operation with the parameter and return types shown below.

```php
public function getSharedRegistry(): array
```

Return contract: `array`.

## Example

The framework bootstrap supplies constants/autoloading. Variables such as $controller, $dispatcher, $db, and paths below represent dependencies already initialized by the caller.

```php
namespace runtime\interface;

use event\EventDispatcher;
use package\model\InstalledPackage;
use runtime\enums\ERuntimeStatus;

// The caller supplies an initialized IRuntime implementation/instance.
function inspectIRuntime(\runtime\interface\IRuntime $component): mixed
{
    return $component->getEventDispatcher();
}
```

For a complete feature workflow, see [Package execution guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Modules).
