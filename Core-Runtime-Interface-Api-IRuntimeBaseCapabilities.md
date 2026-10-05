# `runtime\interface\api\IRuntimeBaseCapabilities`

[Core index](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Reference) · [Package execution guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Modules)

## Purpose

Defines the IRuntimeBaseCapabilities contract for interchangeable implementations. Its methods specify the required operations and PHP type constraints.

## How it works

Package metadata is distinct from execution state. RuntimeLoader/Creator create state; RuntimeOrchestrator validates and orders execution; RuntimeExecutor injects context/registries and runs environmentSetup → setup → main. Linked components have independent flags and waits.

## Declaration and source

Source: [awt_src/classes/runtime/interface/api/IRuntimeBaseCapabilities.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/awt_src/classes/runtime/interface/api/IRuntimeBaseCapabilities.php) (declaration near line 21).

```php
interface IRuntimeBaseCapabilities
```

Related contracts and collaborators (including the parent reference where available):

- [`cli\interfaces\CLICommand`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Cli-Interfaces-CLICommand)
- [`runtime\enums\ERuntimeFlags`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Runtime-Enums-ERuntimeFlags)

## Properties, constants, and enum cases

These are members declared in this file. Inherited members are documented on the parent reference. A typed property without a declaration default is uninitialized until assigned; constructor/setup assignments may initialize it. Private/protected members are implementation details.

No properties, constants, or enum cases are declared directly.

## Methods

Signatures are copied from PHP declarations, including visibility, parameter types/defaults, and return types. Prose describes local behavior; expandable implementation blocks preserve exact conditions. Some older PHPDoc describes historical behavior—use the shown implementation and feature guide when they differ.

### `setRuntimeFlag()`

Contract declaration: the implementation must supply this operation with the parameter and return types shown below.

```php
public function setRuntimeFlag(ERuntimeFlags $flag): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `ERuntimeFlags $flag` | * @return void |

Return contract: `void`.

### `waitForPackage()`

Contract declaration: the implementation must supply this operation with the parameter and return types shown below.

```php
public function waitForPackage(string $package): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $package` | Name of the package to be waited for. Missing or disabled targets and dependency cycles stop execution with a diagnostic. |

Return contract: `void`.

### `setShared()`

Contract declaration: the implementation must supply this operation with the parameter and return types shown below.

```php
public function setShared(string $name, mixed $share): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $name` | Name of the item to be accessed by. |
| `mixed $share` | The shared item. |

Return contract: `void`.

### `getShared()`

Contract declaration: the implementation must supply this operation with the parameter and return types shown below.

```php
public function getShared(string $name, string $shared, string $expectedType = null) : mixed
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $name` | Name of the package that is providing a shared item. |
| `string $shared` | Name of the shared item. |
| `string $expectedType = null` | Expected type of the shared item. If null, any type is allowed. |

Return contract: `mixed`.

### `getPassable()`

Contract declaration: the implementation must supply this operation with the parameter and return types shown below.

```php
public function getPassable(string $className): ?object
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $className` | * @return object|null |

Return contract: `?object`.

### `getLocalObject()`

Contract declaration: the implementation must supply this operation with the parameter and return types shown below.

```php
public function getLocalObject(string $pathFromRoot): ?object
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $pathFromRoot` | The relative path to the class file. Example: "classes/MyClass.php" |

Return contract: `?object`.

### `addCommand()`

Contract declaration: the implementation must supply this operation with the parameter and return types shown below.

```php
public function addCommand(CLICommand $command): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `CLICommand $command` | * @return void |

Return contract: `void`.

## Example

The framework bootstrap supplies constants/autoloading. Variables such as $controller, $dispatcher, $db, and paths below represent dependencies already initialized by the caller.

```php
namespace runtime\interface\api;

use cli\interfaces\CLICommand;
use runtime\enums\ERuntimeFlags;

// Integration helper: caller supplies the initialized component and inputs.
function useIRuntimeBaseCapabilities(\runtime\interface\api\IRuntimeBaseCapabilities $component, ERuntimeFlags $flag): void
{
    $component->setRuntimeFlag($flag);
}
```

For a complete feature workflow, see [Package execution guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Modules).
