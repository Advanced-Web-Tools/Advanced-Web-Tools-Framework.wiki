# `packages\runtime\api\RuntimeControllerAPI`

[Core index](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Reference) · [Legacy packages guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Modules)

## Purpose

Registers controllers or lazy factories and attaches package context when a controller is requested.

## How it works

These classes preserve existing package APIs. The web/CLI bootstrap executes packages through runtime\ classes. Legacy flags and two-argument getPassable calls are adapted. Do not interchange the native and legacy method signatures.

## Declaration and source

Source: [awt_src/classes/packages/runtime/api/RuntimeControllerAPI.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/awt_src/classes/packages/runtime/api/RuntimeControllerAPI.php) (declaration near line 18).

```php
abstract class RuntimeControllerAPI extends RuntimeAPI
```

Related contracts and collaborators (including the parent reference where available):

- [`context\Context`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Context-Context)
- [`controller\Controller`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Controller-Controller)
- [`object\ObjectFactory`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Object-ObjectFactory)
- [`packages\runtime\api\RuntimeAPI`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Packages-Runtime-Api-RuntimeAPI)
- [`packages\runtime\handler\enums\ERuntimeFlags`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Packages-Runtime-Handler-Enums-ERuntimeFlags)

## Properties, constants, and enum cases

These are members declared in this file. Inherited members are documented on the parent reference. A typed property without a declaration default is uninitialized until assigned; constructor/setup assignments may initialize it. Private/protected members are implementation details.

### `$controllers`

```php
public array $controllers = [];
```

Declared default: `[]`.

Used by `getController()`, `addController()`. These operations describe how the state is initialized, read, or changed.

### `$context`

```php
protected Context $context;
```

Used by `getController()`. These operations describe how the state is initialized, read, or changed.

## Methods

Signatures are copied from PHP declarations, including visibility, parameter types/defaults, and return types. Prose describes local behavior; expandable implementation blocks preserve exact conditions. Some older PHPDoc describes historical behavior—use the shown implementation and feature guide when they differ.

### `environmentSetup()`

Sets up the environment for the runtime controller.
 This method configures the runtime by setting the necessary flags for controllers and passable objects. Uses `setRuntimeFlag()`.

```php
public function environmentSetup(): void
```

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->setRuntimeFlag(ERuntimeFlags::Controller);
        $this->setRuntimeFlag(ERuntimeFlags::CreatePassableObject);
```

</details>

### `getController()`

Retrieves a controller by its name. Updates `$this->context`.

```php
final public function getController(string $name): ObjectFactory|Controller
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $name` | The name of the controller to retrieve. |

Return contract: `ObjectFactory&#124;Controller`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->context = new Context($this->runtimePath, $this->name, $this->id);
        if($this->controllers[$name] instanceof ObjectFactory) {
            $this->controllers[$name]->addProperty("packageName", $this->name);
            $this->controllers[$name]->addMethodCall("setContext")->addMethodArgs("setContext", [$this->context]);
            return $this->controllers[$name];
        }

        $this->controllers[$name]->packageName = $this->name;
        $this->controllers[$name]->setContext($this->context);

        return $this->controllers[$name];
```

</details>

### `addController()`

Adds a controller to the internal controllers array.
 To pass an ObjectFactory $type must be set to Controller. Updates `$this->controllers[$controller->controllerName]`, `$this->controllers[$name]`.

```php
protected function addController(ObjectFactory|Controller $controller, string $name = ""): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `ObjectFactory&#124;Controller $controller` | The controller to be added. |
| `string $name = ""` | Optional, only used when ObjectFactory is passed. |

Return contract: `void`.

Direct exception construction: `Exception`. Calls to collaborators can also propagate exceptions.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
if($controller instanceof ObjectFactory)
            if($controller->type == null && DEBUG)
                throw new Exception("RuntimeControllerAPI: To pass an ObjectFactory you must set 'type' parameter.");

        if($controller instanceof Controller) {
            $this->controllers[$controller->controllerName] = $controller;
        } else {
            $this->controllers[$name] = $controller;
        }
```

</details>

## Example

The framework bootstrap supplies constants/autoloading. Variables such as $controller, $dispatcher, $db, and paths below represent dependencies already initialized by the caller.

```php
namespace packages\runtime\api;

use context\Context;
use controller\Controller;
use Exception;
use object\ObjectFactory;
use packages\runtime\handler\enums\ERuntimeFlags;

// Integration helper: caller supplies the initialized component and inputs.
function useRuntimeControllerAPI(\packages\runtime\api\RuntimeControllerAPI $component): void
{
    $component->environmentSetup();
}
```

For a complete feature workflow, see [Legacy packages guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Modules).
