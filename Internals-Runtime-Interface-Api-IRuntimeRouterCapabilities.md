# runtime\interface\api\IRuntimeRouterCapabilities

[Framework Internals](Framework-Internals) · [Subsystem overview](Internals-Runtime) · [Developer guide](Developer-Guide-Runtimes)

Source: [awt_src/classes/runtime/interface/api/IRuntimeRouterCapabilities.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/runtime/interface/api/IRuntimeRouterCapabilities.php) · Snapshot `8411f4287706`.

Runtime state, package API classes, loader, executor and orchestrator have separate responsibilities. Dependency validation precedes package code and nested execution restores context.

## IRuntimeRouterCapabilities

### Declaration and architectural role

```php
interface IRuntimeRouterCapabilities extends IRuntimeBaseCapabilities
```


### Constants, enum cases, traits and properties

No own constants, enum cases, traits or property declarations. Inherited members are documented on the parent reference page.

### Method index

| Method | Signature |
| --- | --- |
| [addRouter](#method-addrouter) | `public function addRouter(\router\interface\IRoute $router): void` |
| [getRouters](#method-getrouters) | `public function getRouters(): array` |

<a id="method-addrouter"></a>

### `addRouter`

[Source line 20](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/runtime/interface/api/IRuntimeRouterCapabilities.php#L20)

```php
public function addRouter(\router\interface\IRoute $router): void;
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$router` | `\router\interface\IRoute $router` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

<a id="method-getrouters"></a>

### `getRouters`

[Source line 21](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/runtime/interface/api/IRuntimeRouterCapabilities.php#L21)

```php
public function getRouters(): array;
```


Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

## Related types

- [router\interface\IRoute](Internals-Router-Interface-IRoute)

- [runtime\interface\api\IRuntimeBaseCapabilities](Internals-Runtime-Interface-Api-IRuntimeBaseCapabilities)
