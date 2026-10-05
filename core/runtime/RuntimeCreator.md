# `runtime\RuntimeCreator`

[Core index](../README.md) · [Package execution guide](../../development/modules.md)

## Purpose

Creates execution-state objects from installed package metadata using the configured runtime prototype.

## How it works

Package metadata is distinct from execution state. RuntimeLoader/Creator create state; RuntimeOrchestrator validates and orders execution; RuntimeExecutor injects context/registries and runs environmentSetup → setup → main. Linked components have independent flags and waits.

## Declaration and source

Source: [awt_src/classes/runtime/RuntimeCreator.php](../../../awt_src/classes/runtime/RuntimeCreator.php) (declaration near line 9).

```php
readonly class RuntimeCreator implements IRuntimeCreator
```

Related contracts and collaborators (including the parent reference where available):

- [`package\model\InstalledPackage`](../package/model/InstalledPackage.md)
- [`runtime\interface\IRuntime`](interface/IRuntime.md)
- [`runtime\interface\IRuntimeCreator`](interface/IRuntimeCreator.md)

## Properties, constants, and enum cases

These are members declared in this file. Inherited members are documented on the parent reference. A typed property without a declaration default is uninitialized until assigned; constructor/setup assignments may initialize it. Private/protected members are implementation details.

### `$runtimeBase`

```php
private IRuntime $runtimeBase;
```

Constructor-promoted property: initialized from the corresponding constructor argument. A default on that argument applies when omitted.

Used by `create()`. These operations describe how the state is initialized, read, or changed.

## Methods

Signatures are copied from PHP declarations, including visibility, parameter types/defaults, and return types. Prose describes local behavior; expandable implementation blocks preserve exact conditions. Some older PHPDoc describes historical behavior—use the shown implementation and feature guide when they differ.

### `__construct()`

There is no additional constructor body. Any constructor-promoted parameters initialize their corresponding properties.

```php
public function __construct(private IRuntime $runtimeBase)
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `private IRuntime $runtimeBase` | See signature for accepted type and optional default. |

Return contract: no explicit PHP return type.

### `create()`

Returns `$this->runtimeBase::create($packages)`.

```php
public function create(InstalledPackage $packages): IRuntime
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `InstalledPackage $packages` | See signature for accepted type and optional default. |

Return contract: `IRuntime`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->runtimeBase::create($packages);
```

</details>

## Example

The framework bootstrap supplies constants/autoloading. Variables such as $controller, $dispatcher, $db, and paths below represent dependencies already initialized by the caller.

```php
namespace runtime;

use package\model\InstalledPackage;
use runtime\interface\IRuntime;
use runtime\interface\IRuntimeCreator;

// Integration helper: caller supplies the initialized component and inputs.
function useRuntimeCreator(\runtime\RuntimeCreator $component, InstalledPackage $packages): void
{
    $component->create($packages);
}
```

For a complete feature workflow, see [Package execution guide](../../development/modules.md).
