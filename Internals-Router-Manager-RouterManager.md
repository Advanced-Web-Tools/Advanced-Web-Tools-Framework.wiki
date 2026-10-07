# router\manager\RouterManager

[Framework Internals](Framework-Internals) · [Subsystem overview](Internals-HTTP) · [Developer guide](Developer-Guide-Routing-and-Controllers)

Source: [awt_src/classes/router/manager/RouterManager.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/router/manager/RouterManager.php) · Snapshot `8411f4287706`.

Routing separates definition, HTTP request snapshot, matching, method policy, execution and error responses. Collaborators can be replaced through constructor injection.

## Imports and dependencies

```php
use event\EventDispatcher;
use redirect\Redirect;
use response\Response;
use router\http\GlobalsRequestProvider;
use router\interface\IRequest;
use router\interface\IRequestProvider;
use router\interface\IRoute;
use router\interface\IRouterManager;
use router\interface\IRouteResolver;
use router\interface\IRouteResponseFactory;
use router\matching\RouteResolver;
use router\response\RouteResponseFactory;
use view\View;
```


## RouterManager

### Declaration and architectural role

```php
final class RouterManager implements IRouterManager
```


Source description (behavioral corrections are recorded in [Known discrepancies](Documentation-Discrepancies)):

Registers route contracts and coordinates replaceable resolution and responses.

### Constants, enum cases, traits and properties

Declarations below preserve visibility, type, default and modifiers exactly. A typed property without an initializer remains uninitialized until its constructor or another method assigns it. Mutable fields belong to this instance unless marked `static`; readonly fields can be initialized once. Constructor-promoted properties are also listed below.

| Member | Declaration | Purpose or source contract |
| --- | --- | --- |
| $routesName | `private array $routesName = [];` | @var array<string, IRoute> |
| $eventDispatcher | `public EventDispatcher $eventDispatcher;` | Used by `__construct()`, `addEventDispatcher()`, `addRouter()`. |
| Constructor-promoted | `private readonly IRequestProvider $requests = new GlobalsRequestProvider()` | Initialized from the constructor argument; default expression is evaluated when the argument is omitted. |
| Constructor-promoted | `private readonly IRouteResolver $resolver = new RouteResolver()` | Initialized from the constructor argument; default expression is evaluated when the argument is omitted. |
| Constructor-promoted | `private readonly IRouteResponseFactory $responses = new RouteResponseFactory()` | Initialized from the constructor argument; default expression is evaluated when the argument is omitted. |

### Method index

| Method | Signature |
| --- | --- |
| [__construct](#method-__construct) | `public function __construct( private readonly IRequestProvider $requests = new GlobalsRequestProvider(), private readonly IRouteResolver $resolver = new RouteResolver(), private readonly IRouteResponseFactory $responses = new RouteResponseFactory(), ?EventDispatcher $eventDispatcher = null, )` |
| [addEventDispatcher](#method-addeventdispatcher) | `public function addEventDispatcher(EventDispatcher $eventDispatcher): self` |
| [addRouter](#method-addrouter) | `public function addRouter(IRoute $router): void` |
| [loadRouters](#method-loadrouters) | `public function loadRouters(array $routers): void` |
| [getRoutes](#method-getroutes) | `public function getRoutes(): array` |
| [getRouters](#method-getrouters) | `public function getRouters(): array` |
| [getRouteByName](#method-getroutebyname) | `public function getRouteByName(string $name): ?IRoute` |
| [getRouteByPath](#method-getroutebypath) | `public function getRouteByPath(string $path, string $method = 'GET'): ?IRoute` |
| [startRouter](#method-startrouter) | `public function startRouter(?IRequest $request = null): View\|Redirect\|Response` |

<a id="method-__construct"></a>

### `__construct`

[Source line 26](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/router/manager/RouterManager.php#L26)

```php
public function __construct(
        private readonly IRequestProvider $requests = new GlobalsRequestProvider(),
        private readonly IRouteResolver $resolver = new RouteResolver(),
        private readonly IRouteResponseFactory $responses = new RouteResponseFactory(),
        ?EventDispatcher $eventDispatcher = null,
    )
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$requests` | `private readonly IRequestProvider $requests = new GlobalsRequestProvider()` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |
| `$resolver` | `private readonly IRouteResolver $resolver = new RouteResolver()` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |
| `$responses` | `private readonly IRouteResponseFactory $responses = new RouteResponseFactory()` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |
| `$eventDispatcher` | `?EventDispatcher $eventDispatcher = null` | Dispatcher used for synchronous listener registration/dispatch and context propagation. |


State writes: `$this->eventDispatcher`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function __construct(
        private readonly IRequestProvider $requests = new GlobalsRequestProvider(),
        private readonly IRouteResolver $resolver = new RouteResolver(),
        private readonly IRouteResponseFactory $responses = new RouteResponseFactory(),
        ?EventDispatcher $eventDispatcher = null,
    ) {
        $this->eventDispatcher = $eventDispatcher ?? new EventDispatcher();
    }
```


</details>

<a id="method-addeventdispatcher"></a>

### `addEventDispatcher`

[Source line 35](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/router/manager/RouterManager.php#L35)

```php
public function addEventDispatcher(EventDispatcher $eventDispatcher): self
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$eventDispatcher` | `EventDispatcher $eventDispatcher` | Dispatcher used for synchronous listener registration/dispatch and context propagation. |


State writes: `$this->eventDispatcher`.

Return expressions (including local callbacks): `$this`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function addEventDispatcher(EventDispatcher $eventDispatcher): self
    {
        $this->eventDispatcher = $eventDispatcher;
        foreach ($this->routesName as $route) {
            $route->addEventDispatcher($eventDispatcher);
        }
        return $this;
    }
```


</details>

<a id="method-addrouter"></a>

### `addRouter`

[Source line 44](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/router/manager/RouterManager.php#L44)

```php
public function addRouter(IRoute $router): void
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$router` | `IRoute $router` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


State writes: `$this->routesName[$router->getName()]`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function addRouter(IRoute $router): void
    {
        $name = $router->getName();
        if ($name === null || trim($name) === '') {
            $index = count($this->routesName);
            while (isset($this->routesName[(string) $index])) {
                $index++;
            }
            $router->setName((string) $index);
        }
        $router->addEventDispatcher($this->eventDispatcher);
        $this->routesName[$router->getName()] = $router;
    }
```


</details>

<a id="method-loadrouters"></a>

### `loadRouters`

[Source line 58](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/router/manager/RouterManager.php#L58)

```php
public function loadRouters(array $routers): void
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$routers` | `array $routers` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


Delegates to `addRouter()`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function loadRouters(array $routers): void
    {
        foreach ($routers as $router) {
            $this->addRouter($router);
        }
    }
```


</details>

<a id="method-getroutes"></a>

### `getRoutes`

[Source line 65](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/router/manager/RouterManager.php#L65)

```php
public function getRoutes(): array
```


Return expressions (including local callbacks): `$this->routesName`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function getRoutes(): array { return $this->routesName; }
```


</details>

<a id="method-getrouters"></a>

### `getRouters`

[Source line 66](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/router/manager/RouterManager.php#L66)

```php
public function getRouters(): array
```


Return expressions (including local callbacks): `$this->getRoutes()`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function getRouters(): array { return $this->getRoutes(); }
```


</details>

<a id="method-getroutebyname"></a>

### `getRouteByName`

[Source line 68](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/router/manager/RouterManager.php#L68)

```php
public function getRouteByName(string $name): ?IRoute
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$name` | `string $name` | Named key/label selected by this API; its exact scope is shown by the implementation trace. |


Return expressions (including local callbacks): `$this->routesName[$name] ?? null`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function getRouteByName(string $name): ?IRoute
    {
        return $this->routesName[$name] ?? null;
    }
```


</details>

<a id="method-getroutebypath"></a>

### `getRouteByPath`

[Source line 73](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/router/manager/RouterManager.php#L73)

```php
public function getRouteByPath(string $path, string $method = 'GET'): ?IRoute
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$path` | `string $path` | Filesystem or route path as defined by the owning component; no universal path normalization is implied. |
| `$method` | `string $method = 'GET'` | HTTP method token; validation/normalization follows the method policy. |


Return expressions (including local callbacks): `$route`; `null`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function getRouteByPath(string $path, string $method = 'GET'): ?IRoute
    {
        foreach ($this->routesName as $route) {
            if ($route->getPath() === $path && $route->getMethod() === strtoupper($method)) {
                return $route;
            }
        }
        return null;
    }
```


</details>

<a id="method-startrouter"></a>

### `startRouter`

[Source line 83](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/router/manager/RouterManager.php#L83)

```php
public function startRouter(?IRequest $request = null): View|Redirect|Response
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$request` | `?IRequest $request = null` | Request snapshot consumed by matching, method and security checks. |


Return expressions (including local callbacks): `$match->route->route($match->params, $request)`; `$match->allowed !== [] ? $this->responses->methodNotAllowed($match->allowed) : $this->responses->notFound()`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function startRouter(?IRequest $request = null): View|Redirect|Response
    {
        $request ??= $this->requests->current();
        $match = $this->resolver->resolve($this->routesName, $request);
        if ($match->route !== null) {
            return $match->route->route($match->params, $request);
        }
        return $match->allowed !== []
            ? $this->responses->methodNotAllowed($match->allowed)
            : $this->responses->notFound();
    }
```


</details>

## Related types

- [event\EventDispatcher](Internals-Event-EventDispatcher)

- [redirect\Redirect](Internals-Redirect-Redirect)

- [response\Response](Internals-Response-Response)

- [router\http\GlobalsRequestProvider](Internals-Router-Http-GlobalsRequestProvider)

- [router\interface\IRequest](Internals-Router-Interface-IRequest)

- [router\interface\IRequestProvider](Internals-Router-Interface-IRequestProvider)

- [router\interface\IRoute](Internals-Router-Interface-IRoute)

- [router\interface\IRouteResolver](Internals-Router-Interface-IRouteResolver)

- [router\interface\IRouteResponseFactory](Internals-Router-Interface-IRouteResponseFactory)

- [router\interface\IRouter](Internals-Router-Interface-IRouter)

- [router\interface\IRouterManager](Internals-Router-Interface-IRouterManager)

- [router\matching\RouteResolver](Internals-Router-Matching-RouteResolver)

- [router\response\RouteResponseFactory](Internals-Router-Response-RouteResponseFactory)

- [view\View](Internals-View-View)
