# `runtime\interface\IRuntimeCreator`

[Core index](../../README.md) · [Package execution guide](../../../development/modules.md)

## Purpose

Defines the IRuntimeCreator contract for interchangeable implementations. Its methods specify the required operations and PHP type constraints.

## How it works

Package metadata is distinct from execution state. RuntimeLoader/Creator create state; RuntimeOrchestrator validates and orders execution; RuntimeExecutor injects context/registries and runs environmentSetup → setup → main. Linked components have independent flags and waits.

## Declaration and source

Source: [awt_src/classes/runtime/interface/IRuntimeCreator.php](../../../../awt_src/classes/runtime/interface/IRuntimeCreator.php) (declaration near line 20).

```php
interface IRuntimeCreator
```

Related contracts and collaborators (including the parent reference where available):

- [`package\model\InstalledPackage`](../../package/model/InstalledPackage.md)

## Properties, constants, and enum cases

These are members declared in this file. Inherited members are documented on the parent reference. A typed property without a declaration default is uninitialized until assigned; constructor/setup assignments may initialize it. Private/protected members are implementation details.

No properties, constants, or enum cases are declared directly.

## Methods

Signatures are copied from PHP declarations, including visibility, parameter types/defaults, and return types. Prose describes local behavior; expandable implementation blocks preserve exact conditions. Some older PHPDoc describes historical behavior—use the shown implementation and feature guide when they differ.

### `create()`

Contract declaration: the implementation must supply this operation with the parameter and return types shown below.

```php
public function create(InstalledPackage $packages): IRuntime
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `InstalledPackage $packages` | See signature for accepted type and optional default. |

Return contract: `IRuntime`.

## Example

The framework bootstrap supplies constants/autoloading. Variables such as $controller, $dispatcher, $db, and paths below represent dependencies already initialized by the caller.

```php
namespace runtime\interface;

use package\model\InstalledPackage;

// Integration helper: caller supplies the initialized component and inputs.
function useIRuntimeCreator(\runtime\interface\IRuntimeCreator $component, InstalledPackage $packages): void
{
    $component->create($packages);
}
```

For a complete feature workflow, see [Package execution guide](../../../development/modules.md).
