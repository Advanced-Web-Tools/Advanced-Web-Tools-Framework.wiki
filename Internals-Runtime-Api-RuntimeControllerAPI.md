# runtime\api\RuntimeControllerAPI

[Framework Internals](Framework-Internals) · [Subsystem overview](Internals-Runtime) · [Developer guide](Developer-Guide-Runtimes)

Source: [awt_src/classes/runtime/api/RuntimeControllerAPI.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/runtime/api/RuntimeControllerAPI.php) · Snapshot `8411f4287706`.

Runtime state, package API classes, loader, executor and orchestrator have separate responsibilities. Dependency validation precedes package code and nested execution restores context.

## Imports and dependencies

```php
use context\Context;
use controller\Controller;
use object\ObjectFactory;
use runtime\enums\ERuntimeFlags;
use runtime\interface\api\IRuntimeControllerCapabilities;
```


## RuntimeControllerAPI

### Declaration and architectural role

```php
abstract class RuntimeControllerAPI extends RuntimeAPI implements IRuntimeControllerCapabilities
```


### Constants, enum cases, traits and properties

Declarations below preserve visibility, type, default and modifiers exactly. A typed property without an initializer remains uninitialized until its constructor or another method assigns it. Mutable fields belong to this instance unless marked `static`; readonly fields can be initialized once. Constructor-promoted properties are also listed below.

| Member | Declaration | Purpose or source contract |
| --- | --- | --- |
| $controllers | `public array $controllers = [];` | Used by `addController()`, `getController()`. |

### Method index

| Method | Signature |
| --- | --- |
| [environmentSetup](#method-environmentsetup) | `public function environmentSetup(): void` |
| [addController](#method-addcontroller) | `protected function addController(ObjectFactory\|Controller $controller, string $name = ''): void` |
| [getController](#method-getcontroller) | `public function getController(string $name): ObjectFactory\|Controller` |

<a id="method-environmentsetup"></a>

### `environmentSetup`

[Source line 11](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/runtime/api/RuntimeControllerAPI.php#L11)

```php
public function environmentSetup(): void
```


Delegates to `setRuntimeFlag()`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function environmentSetup(): void
    {
        parent::environmentSetup();
        $this->setRuntimeFlag(ERuntimeFlags::Controller);
        $this->setRuntimeFlag(ERuntimeFlags::CreatePassable);
    }
```


</details>

<a id="method-addcontroller"></a>

### `addController`

[Source line 17](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/runtime/api/RuntimeControllerAPI.php#L17)

```php
protected function addController(ObjectFactory|Controller $controller, string $name = ''): void
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$controller` | `ObjectFactory\|Controller $controller` | Controller instance or lazy ObjectFactory depending on the union type. |
| `$name` | `string $name = ''` | Named key/label selected by this API; its exact scope is shown by the implementation trace. |


State writes: `$this->controllers[$controller instanceof Controller ? $controller->controllerName : $name]`.

Explicit exceptions: `\InvalidArgumentException`. The guards in the implementation below show when each is raised; exceptions from collaborators also propagate unless caught.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
protected function addController(ObjectFactory|Controller $controller, string $name = ''): void
    {
        if ($controller instanceof ObjectFactory && $controller->type === null) {
            throw new \InvalidArgumentException('Controller factories must declare their expected type.');
        }
        $this->controllers[$controller instanceof Controller ? $controller->controllerName : $name] = $controller;
    }
```


</details>

<a id="method-getcontroller"></a>

### `getController`

[Source line 24](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/runtime/api/RuntimeControllerAPI.php#L24)

```php
public function getController(string $name): ObjectFactory|Controller
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$name` | `string $name` | Named key/label selected by this API; its exact scope is shown by the implementation trace. |


Return expressions (including local callbacks): `$controller`.

Explicit exceptions: `\OutOfBoundsException`. The guards in the implementation below show when each is raised; exceptions from collaborators also propagate unless caught.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function getController(string $name): ObjectFactory|Controller
    {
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
    }
```


</details>

## Related types

- [context\Context](Internals-Context-Context)

- [controller\Controller](Internals-Controller-Controller)

- [object\ObjectFactory](Internals-Object-ObjectFactory)

- [runtime\api\RuntimeAPI](Internals-Runtime-Api-RuntimeAPI)

- [runtime\enums\ERuntimeFlags](Internals-Runtime-Enums-ERuntimeFlags)

- [runtime\interface\api\IRuntimeControllerCapabilities](Internals-Runtime-Interface-Api-IRuntimeControllerCapabilities)
