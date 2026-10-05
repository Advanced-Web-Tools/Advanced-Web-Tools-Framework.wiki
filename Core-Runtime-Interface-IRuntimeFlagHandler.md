# `runtime\interface\IRuntimeFlagHandler`

[Core index](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Reference) · [Package execution guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Modules)

## Purpose

Defines the IRuntimeFlagHandler contract for interchangeable implementations. Its methods specify the required operations and PHP type constraints.

## How it works

Package metadata is distinct from execution state. RuntimeLoader/Creator create state; RuntimeOrchestrator validates and orders execution; RuntimeExecutor injects context/registries and runs environmentSetup → setup → main. Linked components have independent flags and waits.

## Declaration and source

Source: [awt_src/classes/runtime/interface/IRuntimeFlagHandler.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/awt_src/classes/runtime/interface/IRuntimeFlagHandler.php) (declaration near line 3).

```php
interface IRuntimeFlagHandler
```

## Properties, constants, and enum cases

These are members declared in this file. Inherited members are documented on the parent reference. A typed property without a declaration default is uninitialized until assigned; constructor/setup assignments may initialize it. Private/protected members are implementation details.

No properties, constants, or enum cases are declared directly.

## Methods

Signatures are copied from PHP declarations, including visibility, parameter types/defaults, and return types. Prose describes local behavior; expandable implementation blocks preserve exact conditions. Some older PHPDoc describes historical behavior—use the shown implementation and feature guide when they differ.

### `normalize()`

Contract declaration: the implementation must supply this operation with the parameter and return types shown below.

```php
public function normalize(array $flags): array
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `array $flags` | See signature for accepted type and optional default. |

Return contract: `array`.

## Example

The framework bootstrap supplies constants/autoloading. Variables such as $controller, $dispatcher, $db, and paths below represent dependencies already initialized by the caller.

```php
namespace runtime\interface;

// Integration helper: caller supplies the initialized component and inputs.
function useIRuntimeFlagHandler(\runtime\interface\IRuntimeFlagHandler $component, array $flags): void
{
    $component->normalize($flags);
}
```

For a complete feature workflow, see [Package execution guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Modules).
