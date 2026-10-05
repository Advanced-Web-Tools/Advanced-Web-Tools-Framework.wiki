# `runtime\api\RuntimeRouterAPI`

[Core index](../../README.md) · [Package execution guide](../../../development/modules.md)

## Purpose

Collects package routes for later registration in the request router manager.

## How it works

Package metadata is distinct from execution state. RuntimeLoader/Creator create state; RuntimeOrchestrator validates and orders execution; RuntimeExecutor injects context/registries and runs environmentSetup → setup → main. Linked components have independent flags and waits.

## Declaration and source

Source: [awt_src/classes/runtime/api/RuntimeRouterAPI.php](../../../../awt_src/classes/runtime/api/RuntimeRouterAPI.php) (declaration near line 7).

```php
abstract class RuntimeRouterAPI extends RuntimeAPI implements IRuntimeRouterCapabilities, IRouter
```

Related contracts and collaborators (including the parent reference where available):

- [`router\Router`](../../router/Router.md)
- [`router\interface\IRouter`](../../router/interface/IRouter.md)
- [`runtime\api\RuntimeAPI`](RuntimeAPI.md)
- [`runtime\enums\ERuntimeFlags`](../enums/ERuntimeFlags.md)
- [`runtime\interface\api\IRuntimeRouterCapabilities`](../interface/api/IRuntimeRouterCapabilities.md)

## Properties, constants, and enum cases

These are members declared in this file. Inherited members are documented on the parent reference. A typed property without a declaration default is uninitialized until assigned; constructor/setup assignments may initialize it. Private/protected members are implementation details.

### `$routers`

```php
public array $routers = [];
```

Declared default: `[]`.

Used by `addRouter()`, `getRouters()`. These operations describe how the state is initialized, read, or changed.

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
        foreach ([ERuntimeFlags::Router, ERuntimeFlags::CreatePassable, ERuntimeFlags::AccessOtherInstances, ERuntimeFlags::EventDispatcher] as $flag) {
            $this->setRuntimeFlag($flag);
        }
```

</details>

### `addRouter()`

Runs the addRouter operation. Updates `$this->routers[]`.

```php
public function addRouter(Router $router): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `Router $router` | See signature for accepted type and optional default. |

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$router->eventDispatcher = $this->eventDispatcher;
        $this->routers[] = $router;
```

</details>

### `getRouters()`

Returns `$this->routers`.

```php
public function getRouters(): array
```

Return contract: `array`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->routers;
```

</details>

## Example

The framework bootstrap supplies constants/autoloading. Variables such as $controller, $dispatcher, $db, and paths below represent dependencies already initialized by the caller.

```php
namespace runtime\api;

use router\Router;
use router\interface\IRouter;
use runtime\enums\ERuntimeFlags;
use runtime\interface\api\IRuntimeRouterCapabilities;

// The caller supplies an initialized RuntimeRouterAPI implementation/instance.
function inspectRuntimeRouterAPI(\runtime\api\RuntimeRouterAPI $component): mixed
{
    return $component->getRouters();
}
```

For a complete feature workflow, see [Package execution guide](../../../development/modules.md).
