# `runtime\interface\api\IRuntimeAPI`

[Core index](../../../README.md) · [Package execution guide](../../../../development/modules.md)

## Purpose

Defines the IRuntimeAPI contract for interchangeable implementations. Its methods specify the required operations and PHP type constraints.

## How it works

Package metadata is distinct from execution state. RuntimeLoader/Creator create state; RuntimeOrchestrator validates and orders execution; RuntimeExecutor injects context/registries and runs environmentSetup → setup → main. Linked components have independent flags and waits.

## Declaration and source

Source: [awt_src/classes/runtime/interface/api/IRuntimeAPI.php](../../../../../awt_src/classes/runtime/interface/api/IRuntimeAPI.php) (declaration near line 23).

```php
interface IRuntimeAPI
```

Related contracts and collaborators (including the parent reference where available):

- [`runtime\interface\IRuntime`](../IRuntime.md)

## Properties, constants, and enum cases

These are members declared in this file. Inherited members are documented on the parent reference. A typed property without a declaration default is uninitialized until assigned; constructor/setup assignments may initialize it. Private/protected members are implementation details.

No properties, constants, or enum cases are declared directly.

## Methods

Signatures are copied from PHP declarations, including visibility, parameter types/defaults, and return types. Prose describes local behavior; expandable implementation blocks preserve exact conditions. Some older PHPDoc describes historical behavior—use the shown implementation and feature guide when they differ.

### `getRuntime()`

Contract declaration: the implementation must supply this operation with the parameter and return types shown below.

```php
public function getRuntime(): IRuntime
```

Return contract: `IRuntime`.

### `setInfo()`

Contract declaration: the implementation must supply this operation with the parameter and return types shown below.

```php
public function setInfo(IRuntime $runtime): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `IRuntime $runtime` | Base runtime object containing universal information about the runtime. |

Return contract: `void`.

### `environmentSetup()`

Contract declaration: the implementation must supply this operation with the parameter and return types shown below.

```php
public function environmentSetup(): void
```

Return contract: `void`.

### `setup()`

Contract declaration: the implementation must supply this operation with the parameter and return types shown below.

```php
public function setup(): void
```

Return contract: `void`.

### `main()`

Contract declaration: the implementation must supply this operation with the parameter and return types shown below.

```php
public function main(): void
```

Return contract: `void`.

## Example

The framework bootstrap supplies constants/autoloading. Variables such as $controller, $dispatcher, $db, and paths below represent dependencies already initialized by the caller.

```php
namespace runtime\interface\api;

use runtime\interface\IRuntime;

// The caller supplies an initialized IRuntimeAPI implementation/instance.
function inspectIRuntimeAPI(\runtime\interface\api\IRuntimeAPI $component): mixed
{
    return $component->getRuntime();
}
```

For a complete feature workflow, see [Package execution guide](../../../../development/modules.md).
