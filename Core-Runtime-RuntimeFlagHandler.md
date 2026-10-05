# `runtime\RuntimeFlagHandler`

[Core index](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Reference) · [Package execution guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Modules)

## Purpose

Normalizes native and legacy flags into the native runtime flag enum.

## How it works

Package metadata is distinct from execution state. RuntimeLoader/Creator create state; RuntimeOrchestrator validates and orders execution; RuntimeExecutor injects context/registries and runs environmentSetup → setup → main. Linked components have independent flags and waits.

## Declaration and source

Source: [awt_src/classes/runtime/RuntimeFlagHandler.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/awt_src/classes/runtime/RuntimeFlagHandler.php) (declaration near line 7).

```php
final class RuntimeFlagHandler implements IRuntimeFlagHandler
```

Related contracts and collaborators (including the parent reference where available):

- [`runtime\enums\ERuntimeFlags`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Runtime-Enums-ERuntimeFlags)
- [`runtime\interface\IRuntimeFlagHandler`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Runtime-Interface-IRuntimeFlagHandler)

## Properties, constants, and enum cases

These are members declared in this file. Inherited members are documented on the parent reference. A typed property without a declaration default is uninitialized until assigned; constructor/setup assignments may initialize it. Private/protected members are implementation details.

No properties, constants, or enum cases are declared directly.

## Methods

Signatures are copied from PHP declarations, including visibility, parameter types/defaults, and return types. Prose describes local behavior; expandable implementation blocks preserve exact conditions. Some older PHPDoc describes historical behavior—use the shown implementation and feature guide when they differ.

### `normalize()`

Legacy and native flags have the same meanings, with one renamed case.

```php
public function normalize(array $flags): array
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `array $flags` | See signature for accepted type and optional default. |

Return contract: `array`.

Direct exception construction: `\InvalidArgumentException`. Calls to collaborators can also propagate exceptions.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$normalized = [];
        foreach ($flags as $flag) {
            if (!$flag instanceof \UnitEnum) {
                throw new \InvalidArgumentException('Runtime flags must be enum cases.');
            }
            $name = $flag->name === 'CreatePassableObject' ? 'CreatePassable' : $flag->name;
            foreach (ERuntimeFlags::cases() as $candidate) {
                if ($candidate->name === $name) {
                    $normalized[$name] = $candidate;
                    continue 2;
                }
            }
            throw new \InvalidArgumentException('Unknown runtime flag: ' . $name);
        }
        return array_values($normalized);
```

</details>

## Example

The framework bootstrap supplies constants/autoloading. Variables such as $controller, $dispatcher, $db, and paths below represent dependencies already initialized by the caller.

```php
namespace runtime;

use runtime\enums\ERuntimeFlags;
use runtime\interface\IRuntimeFlagHandler;

// Integration helper: caller supplies the initialized component and inputs.
function useRuntimeFlagHandler(\runtime\RuntimeFlagHandler $component, array $flags): void
{
    $component->normalize($flags);
}
```

For a complete feature workflow, see [Package execution guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Modules).
