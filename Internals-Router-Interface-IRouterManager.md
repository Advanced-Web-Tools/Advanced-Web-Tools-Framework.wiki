# router\interface\IRouterManager

[Framework Internals](Framework-Internals) · [Subsystem overview](Internals-HTTP) · [Developer guide](Developer-Guide-Routing-and-Controllers)

Source: [awt_src/classes/router/interface/IRouterManager.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/router/interface/IRouterManager.php) · Snapshot `8411f4287706`.

Routing separates definition, HTTP request snapshot, matching, method policy, execution and error responses. Collaborators can be replaced through constructor injection.

## Imports and dependencies

```php
use event\EventDispatcher;
use redirect\Redirect;
use response\Response;
use view\View;
```


## IRouterManager

### Declaration and architectural role

```php
interface IRouterManager extends IRouter
```


### Constants, enum cases, traits and properties

No own constants, enum cases, traits or property declarations. Inherited members are documented on the parent reference page.

### Method index

| Method | Signature |
| --- | --- |
| [addEventDispatcher](#method-addeventdispatcher) | `public function addEventDispatcher(EventDispatcher $eventDispatcher): self` |
| [loadRouters](#method-loadrouters) | `public function loadRouters(array $routers): void` |
| [getRoutes](#method-getroutes) | `public function getRoutes(): array` |
| [getRouteByName](#method-getroutebyname) | `public function getRouteByName(string $name): ?IRoute` |
| [getRouteByPath](#method-getroutebypath) | `public function getRouteByPath(string $path, string $method = 'GET'): ?IRoute` |
| [startRouter](#method-startrouter) | `public function startRouter(?IRequest $request = null): View\|Redirect\|Response` |

<a id="method-addeventdispatcher"></a>

### `addEventDispatcher`

[Source line 12](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/router/interface/IRouterManager.php#L12)

```php
public function addEventDispatcher(EventDispatcher $eventDispatcher): self;
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$eventDispatcher` | `EventDispatcher $eventDispatcher` | Dispatcher used for synchronous listener registration/dispatch and context propagation. |


Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

<a id="method-loadrouters"></a>

### `loadRouters`

[Source line 14](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/router/interface/IRouterManager.php#L14)

```php
public function loadRouters(array $routers): void;
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$routers` | `array $routers` | */ |


@param IRoute[] $routers

Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

<a id="method-getroutes"></a>

### `getRoutes`

[Source line 16](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/router/interface/IRouterManager.php#L16)

```php
public function getRoutes(): array;
```


@return array<string, IRoute>

Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

<a id="method-getroutebyname"></a>

### `getRouteByName`

[Source line 17](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/router/interface/IRouterManager.php#L17)

```php
public function getRouteByName(string $name): ?IRoute;
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$name` | `string $name` | Named key/label selected by this API; its exact scope is shown by the implementation trace. |


Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

<a id="method-getroutebypath"></a>

### `getRouteByPath`

[Source line 18](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/router/interface/IRouterManager.php#L18)

```php
public function getRouteByPath(string $path, string $method = 'GET'): ?IRoute;
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$path` | `string $path` | Filesystem or route path as defined by the owning component; no universal path normalization is implied. |
| `$method` | `string $method = 'GET'` | HTTP method token; validation/normalization follows the method policy. |


Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

<a id="method-startrouter"></a>

### `startRouter`

[Source line 19](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/router/interface/IRouterManager.php#L19)

```php
public function startRouter(?IRequest $request = null): View|Redirect|Response;
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$request` | `?IRequest $request = null` | Request snapshot consumed by matching, method and security checks. |


Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

## Related types

- [event\EventDispatcher](Internals-Event-EventDispatcher)

- [redirect\Redirect](Internals-Redirect-Redirect)

- [response\Response](Internals-Response-Response)

- [router\interface\IRouter](Internals-Router-Interface-IRouter)

- [view\View](Internals-View-View)
