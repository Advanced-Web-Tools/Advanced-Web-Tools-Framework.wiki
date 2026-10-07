# router\interface\IRouter

[Framework Internals](Framework-Internals) · [Subsystem overview](Internals-HTTP) · [Developer guide](Developer-Guide-Routing-and-Controllers)

Source: [awt_src/classes/router/interface/IRouter.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/router/interface/IRouter.php) · Snapshot `8411f4287706`.

Routing separates definition, HTTP request snapshot, matching, method policy, execution and error responses. Collaborators can be replaced through constructor injection.

## IRouter

### Declaration and architectural role

```php
interface IRouter
```


Source description (behavioral corrections are recorded in [Known discrepancies](Documentation-Discrepancies)):

Small registration contract shared by package runtimes and route managers.

### Constants, enum cases, traits and properties

No own constants, enum cases, traits or property declarations. Inherited members are documented on the parent reference page.

### Method index

| Method | Signature |
| --- | --- |
| [addRouter](#method-addrouter) | `public function addRouter(IRoute $router): void` |
| [getRouters](#method-getrouters) | `public function getRouters(): array` |

<a id="method-addrouter"></a>

### `addRouter`

[Source line 8](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/router/interface/IRouter.php#L8)

```php
public function addRouter(IRoute $router): void;
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$router` | `IRoute $router` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

<a id="method-getrouters"></a>

### `getRouters`

[Source line 11](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/router/interface/IRouter.php#L11)

```php
public function getRouters(): array;
```


@return IRoute[]

Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.
