# `runtime\api\RuntimeControllerAPI`

[Core index](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Reference) · [Package execution guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Modules)

## Purpose

Registers controllers or lazy factories and attaches package context when a controller is requested.

## How it works

Package metadata is distinct from execution state. RuntimeLoader/Creator create state; RuntimeOrchestrator validates and orders execution; RuntimeExecutor injects context/registries and runs environmentSetup → setup → main. Linked components have independent flags and waits.

## Declaration and source

Source: [awt_src/classes/runtime/api/RuntimeControllerAPI.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/awt_src/classes/runtime/api/RuntimeControllerAPI.php) (declaration near line 8).

```php
abstract class RuntimeControllerAPI extends RuntimeAPI implements IRuntimeControllerCapabilities
```

Related contracts and collaborators (including the parent reference where available):

- [`context\Context`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Context-Context)
- [`controller\Controller`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Controller-Controller)
- [`object\ObjectFactory`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Object-ObjectFactory)
- [`runtime\api\RuntimeAPI`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Runtime-Api-RuntimeAPI)
- [`runtime\enums\ERuntimeFlags`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Runtime-Enums-ERuntimeFlags)
- [`runtime\interface\api\IRuntimeControllerCapabilities`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Runtime-Interface-Api-IRuntimeControllerCapabilities)

## Properties, constants, and enum cases

These are members declared in this file. Inherited members are documented on the parent reference. A typed property without a declaration default is uninitialized until assigned; constructor/setup assignments may initialize it. Private/protected members are implementation details.

### `$controllers`

```php
public array $controllers = [];
```

Declared default: `[]`.

Used by `addController()`, `getController()`. These operations describe how the state is initialized, read, or changed.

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
        $this->setRuntimeFlag(ERuntimeFlags::Controller);
        $this->setRuntimeFlag(ERuntimeFlags::CreatePassable);
```

</details>

### `addController()`

Runs the addController operation. Updates `$this->controllers[$controller instanceof Controller ? $controller->controllerName : $name]`.

```php
protected function addController(ObjectFactory|Controller $controller, string $name = ''): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `ObjectFactory&#124;Controller $controller` | See signature for accepted type and optional default. |
| `string $name = ''` | See signature for accepted type and optional default. |

Return contract: `void`.

Direct exception construction: `\InvalidArgumentException`. Calls to collaborators can also propagate exceptions.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
if ($controller instanceof ObjectFactory && $controller->type === null) {
            throw new \InvalidArgumentException('Controller factories must declare their expected type.');
        }
        $this->controllers[$controller instanceof Controller ? $controller->controllerName : $name] = $controller;
```

</details>

### `getController()`

Runs the getController operation.

```php
public function getController(string $name): ObjectFactory|Controller
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $name` | See signature for accepted type and optional default. |

Return contract: `ObjectFactory&#124;Controller`.

Direct exception construction: `\OutOfBoundsException`. Calls to collaborators can also propagate exceptions.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$controller = $this->controllers[$name] ?? throw new \OutOfBoundsException("Unknown controller: {$name}");
        $context = new Context($this->rootPath, $this->name, (string) $this->id);
        if ($controller instanceof ObjectFactory) {
            $controller->addProperty('packageName', $this->name);
            $controller->addMethodCall('setContext')->addMethodArgs('setContext', [$context]);
        } else {
            $controller->packageName = $this->name;
            $controller->setContext($context);
        }
        return $controller;
```

</details>

## Example

The framework bootstrap supplies constants/autoloading. Variables such as $controller, $dispatcher, $db, and paths below represent dependencies already initialized by the caller.

```php
namespace runtime\api;

use context\Context;
use controller\Controller;
use object\ObjectFactory;
use runtime\enums\ERuntimeFlags;
use runtime\interface\api\IRuntimeControllerCapabilities;

// Integration helper: caller supplies the initialized component and inputs.
function useRuntimeControllerAPI(\runtime\api\RuntimeControllerAPI $component): void
{
    $component->environmentSetup();
}
```

For a complete feature workflow, see [Package execution guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Modules).
