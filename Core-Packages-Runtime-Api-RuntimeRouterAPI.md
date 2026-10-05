# `packages\runtime\api\RuntimeRouterAPI`

[Core index](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Reference) · [Legacy packages guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Modules)

## Purpose

Collects package routes for later registration in the request router manager.

## How it works

These classes preserve existing package APIs. The web/CLI bootstrap executes packages through runtime\ classes. Legacy flags and two-argument getPassable calls are adapted. Do not interchange the native and legacy method signatures.

## Declaration and source

Source: [awt_src/classes/packages/runtime/api/RuntimeRouterAPI.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/awt_src/classes/packages/runtime/api/RuntimeRouterAPI.php) (declaration near line 16).

```php
abstract class RuntimeRouterAPI extends RuntimeAPI implements IRouter
```

Related contracts and collaborators (including the parent reference where available):

- [`packages\runtime\api\RuntimeAPI`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Packages-Runtime-Api-RuntimeAPI)
- [`packages\runtime\handler\enums\ERuntimeFlags`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Packages-Runtime-Handler-Enums-ERuntimeFlags)
- [`router\Router`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Router-Router)
- [`router\interface\IRouter`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Router-Interface-IRouter)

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

Sets up the environment for the runtime router.
 This method configures the runtime by setting the necessary flags for routing, passable objects, access to other instances, and event dispatching. Uses `setRuntimeFlag()`.

```php
public function environmentSetup(): void
```

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->setRuntimeFlag(ERuntimeFlags::Router);
        $this->setRuntimeFlag(ERuntimeFlags::CreatePassableObject);
        $this->setRuntimeFlag(ERuntimeFlags::AccessOtherInstances);
        $this->setRuntimeFlag(ERuntimeFlags::EventDispatcher);
```

</details>

### `addRouter()`

Adds a Router instance to the routers' collection. Updates `$this->routers[]`.

```php
public function addRouter(Router $router): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `Router $router` | The router instance to be added. |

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
namespace packages\runtime\api;

use packages\runtime\handler\enums\ERuntimeFlags;
use router\interface\IRouter;
use router\Router;

// The caller supplies an initialized RuntimeRouterAPI implementation/instance.
function inspectRuntimeRouterAPI(\packages\runtime\api\RuntimeRouterAPI $component): mixed
{
    return $component->getRouters();
}
```

For a complete feature workflow, see [Legacy packages guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Modules).
