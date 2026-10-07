# runtime\api\RuntimeRouterAPI

[Framework Internals](Framework-Internals) · [Subsystem overview](Internals-Runtime) · [Developer guide](Developer-Guide-Runtimes)

Source: [awt_src/classes/runtime/api/RuntimeRouterAPI.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/runtime/api/RuntimeRouterAPI.php) · Snapshot `8411f4287706`.

Runtime state, package API classes, loader, executor and orchestrator have separate responsibilities. Dependency validation precedes package code and nested execution restores context.

## Imports and dependencies

```php
use router\interface\IRoute;
use router\interface\IRouter;
use runtime\enums\ERuntimeFlags;
use runtime\interface\api\IRuntimeRouterCapabilities;
```


## RuntimeRouterAPI

### Declaration and architectural role

```php
abstract class RuntimeRouterAPI extends RuntimeAPI implements IRuntimeRouterCapabilities, IRouter
```


### Constants, enum cases, traits and properties

Declarations below preserve visibility, type, default and modifiers exactly. A typed property without an initializer remains uninitialized until its constructor or another method assigns it. Mutable fields belong to this instance unless marked `static`; readonly fields can be initialized once. Constructor-promoted properties are also listed below.

| Member | Declaration | Purpose or source contract |
| --- | --- | --- |
| $routers | `public array $routers = [];` | Used by `addRouter()`, `getRouters()`. |

### Method index

| Method | Signature |
| --- | --- |
| [environmentSetup](#method-environmentsetup) | `public function environmentSetup(): void` |
| [addRouter](#method-addrouter) | `public function addRouter(IRoute $router): void` |
| [getRouters](#method-getrouters) | `public function getRouters(): array` |

<a id="method-environmentsetup"></a>

### `environmentSetup`

[Source line 10](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/runtime/api/RuntimeRouterAPI.php#L10)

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
        foreach ([ERuntimeFlags::Router, ERuntimeFlags::CreatePassable, ERuntimeFlags::AccessOtherInstances, ERuntimeFlags::EventDispatcher] as $flag) {
            $this->setRuntimeFlag($flag);
        }
    }
```


</details>

<a id="method-addrouter"></a>

### `addRouter`

[Source line 17](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/runtime/api/RuntimeRouterAPI.php#L17)

```php
public function addRouter(IRoute $router): void
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$router` | `IRoute $router` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


State writes: `$this->routers[]`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function addRouter(IRoute $router): void
    {
        $router->addEventDispatcher($this->eventDispatcher);
        $this->routers[] = $router;
    }
```


</details>

<a id="method-getrouters"></a>

### `getRouters`

[Source line 22](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/runtime/api/RuntimeRouterAPI.php#L22)

```php
public function getRouters(): array
```


Return expressions (including local callbacks): `$this->routers`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function getRouters(): array { return $this->routers; }
```


</details>

## Related types

- [router\interface\IRoute](Internals-Router-Interface-IRoute)

- [router\interface\IRouter](Internals-Router-Interface-IRouter)

- [runtime\api\RuntimeAPI](Internals-Runtime-Api-RuntimeAPI)

- [runtime\enums\ERuntimeFlags](Internals-Runtime-Enums-ERuntimeFlags)

- [runtime\interface\api\IRuntimeRouterCapabilities](Internals-Runtime-Interface-Api-IRuntimeRouterCapabilities)
