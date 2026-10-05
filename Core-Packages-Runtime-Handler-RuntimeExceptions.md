# `packages\runtime\handler\RuntimeExceptions`

[Core index](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Reference) · [Legacy packages guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Modules)

## Purpose

Legacy diagnostic helper whose exception() method terminates execution with a message selected by ERuntimeExceptions.

## How it works

These classes preserve existing package APIs. The web/CLI bootstrap executes packages through runtime\ classes. Legacy flags and two-argument getPassable calls are adapted. Do not interchange the native and legacy method signatures.

## Declaration and source

Source: [awt_src/classes/packages/runtime/handler/RuntimeExceptions.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/awt_src/classes/packages/runtime/handler/RuntimeExceptions.php) (declaration near line 15).

```php
abstract class RuntimeExceptions
```

Related contracts and collaborators (including the parent reference where available):

- [`packages\runtime\handler\enums\ERuntimeExceptions`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Packages-Runtime-Handler-Enums-ERuntimeExceptions)

## Properties, constants, and enum cases

These are members declared in this file. Inherited members are documented on the parent reference. A typed property without a declaration default is uninitialized until assigned; constructor/setup assignments may initialize it. Private/protected members are implementation details.

No properties, constants, or enum cases are declared directly.

## Methods

Signatures are copied from PHP declarations, including visibility, parameter types/defaults, and return types. Prose describes local behavior; expandable implementation blocks preserve exact conditions. Some older PHPDoc describes historical behavior—use the shown implementation and feature guide when they differ.

### `exception()`

Handles exceptions based on the provided ERuntimeExceptions value.

```php
#[NoReturn] public function exception(ERuntimeExceptions $runtimeExceptions, string $name): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `ERuntimeExceptions $runtimeExceptions` | The specific runtime exception to handle. |
| `string $name` | The name of the package or component causing the exception. |

Return contract: `void`.

Direct effects visible in this implementation: process termination.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
switch ($runtimeExceptions) {
            case ERuntimeExceptions::InvalidFlag:
                die("AWT Runtime Error: Invalid flag in runtime <br> Name: " . htmlspecialchars($name));

            case ERuntimeExceptions::CircularError:
                die("AWT Runtime Fatal Error: Some packages are waiting for each other to be loaded! This is a circular loading behaviour and is preventing AWT from loading them! <br> Name: " . htmlspecialchars($name));

            case ERuntimeExceptions::NotRuntime:
                die("AWT Runtime Fatal Error: Non-runtime object was provided.<br> Name: " . htmlspecialchars($name));

            case ERuntimeExceptions::MissingRuntimeAPI:
                die("AWT Runtime Fatal Error: Runtime tried to initialize RuntimeAPI, but it was not found.<br> Name: " . htmlspecialchars($name));

            case ERuntimeExceptions::LinkerMissingRuntimeAPI:
                die("AWT Runtime Fatal Error: Runtime linker provided non-RuntimeAPI files. <br> Name: " . htmlspecialchars($name));

            default:
                die("AWT Runtime Error: An unknown runtime error occurred.<br> Name: " . htmlspecialchars($name));
        }
```

</details>

## Example

The framework bootstrap supplies constants/autoloading. Variables such as $controller, $dispatcher, $db, and paths below represent dependencies already initialized by the caller.

```php
namespace packages\runtime\handler;

use JetBrains\PhpStorm\NoReturn;
use packages\runtime\handler\enums\ERuntimeExceptions;

// Integration helper: caller supplies the initialized component and inputs.
function useRuntimeExceptions(\packages\runtime\handler\RuntimeExceptions $component, ERuntimeExceptions $runtimeExceptions, string $name): void
{
    $component->exception($runtimeExceptions, $name);
}
```

For a complete feature workflow, see [Legacy packages guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Modules).
