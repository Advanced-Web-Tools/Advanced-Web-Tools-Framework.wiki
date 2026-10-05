# `runtime\api\RuntimeLinkerAPI`

[Core index](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Reference) · [Package execution guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Modules)

## Purpose

Registers additional runtime PHP files inside the package, preserving link registration order.

## How it works

Package metadata is distinct from execution state. RuntimeLoader/Creator create state; RuntimeOrchestrator validates and orders execution; RuntimeExecutor injects context/registries and runs environmentSetup → setup → main. Linked components have independent flags and waits.

## Declaration and source

Source: [awt_src/classes/runtime/api/RuntimeLinkerAPI.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/awt_src/classes/runtime/api/RuntimeLinkerAPI.php) (declaration near line 5).

```php
abstract class RuntimeLinkerAPI extends RuntimeAPI implements IRuntimeLinkerCapabilities
```

Related contracts and collaborators (including the parent reference where available):

- [`runtime\api\RuntimeAPI`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Runtime-Api-RuntimeAPI)
- [`runtime\enums\ERuntimeFlags`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Runtime-Enums-ERuntimeFlags)
- [`runtime\interface\api\IRuntimeLinkerCapabilities`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Runtime-Interface-Api-IRuntimeLinkerCapabilities)

## Properties, constants, and enum cases

These are members declared in this file. Inherited members are documented on the parent reference. A typed property without a declaration default is uninitialized until assigned; constructor/setup assignments may initialize it. Private/protected members are implementation details.

### `$links`

```php
public array $links = [];
```

Declared default: `[]`.

Used by `createLink()`. These operations describe how the state is initialized, read, or changed.

## Methods

Signatures are copied from PHP declarations, including visibility, parameter types/defaults, and return types. Prose describes local behavior; expandable implementation blocks preserve exact conditions. Some older PHPDoc describes historical behavior—use the shown implementation and feature guide when they differ.

### `environmentSetup()`

Runs the environmentSetup operation. Uses `setRuntimeFlag()`.

```php
public function environmentSetup(): void
```

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
parent::environmentSetup();
        $this->setRuntimeFlag(ERuntimeFlags::RuntimeLinker);
        $this->setRuntimeFlag(ERuntimeFlags::CreatePassable);
```

</details>

### `createLink()`

Runs the createLink operation. Updates `$this->links[$name]`.

```php
public function createLink(string $name, string $path): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $name` | See signature for accepted type and optional default. |
| `string $path` | See signature for accepted type and optional default. |

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->links[$name] = $this->rootPath . '/' . ltrim($path, '/');
```

</details>

## Example

The framework bootstrap supplies constants/autoloading. Variables such as $controller, $dispatcher, $db, and paths below represent dependencies already initialized by the caller.

```php
namespace runtime\api;

use runtime\enums\ERuntimeFlags;
use runtime\interface\api\IRuntimeLinkerCapabilities;

final class HelloMain extends \runtime\api\RuntimeLinkerAPI
{
    public function main(): void
    {
        $this->createLink('routes', '/features/http.php');
    }
}
```

For a complete feature workflow, see [Package execution guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Modules).
