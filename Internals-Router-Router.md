# router\Router

[Framework Internals](Framework-Internals) · [Subsystem overview](Internals-HTTP) · [Developer guide](Developer-Guide-Routing-and-Controllers)

Source: [awt_src/classes/router/Router.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/router/Router.php) · Snapshot `8411f4287706`.

Routing separates definition, HTTP request snapshot, matching, method policy, execution and error responses. Collaborators can be replaced through constructor injection.

## Imports and dependencies

```php
use controller\Controller;
use event\EventDispatcher;
use middleware\IMiddleware;
use object\ObjectFactory;
use redirect\Redirect;
use response\Response;
use view\View;
use router\execution\RouteExecutor;
use router\http\HttpMethod;
use router\interface\IRequest;
use router\interface\IRequestProvider;
use router\interface\IMethodPolicy;
use router\http\GlobalsRequestProvider;
use router\interface\IPathMatcher;
use router\interface\IRouteExecutor;
use router\matching\SegmentPathMatcher;
```


## Router

### Declaration and architectural role

```php
class Router implements \router\interface\IRoute
```


Source description (behavioral corrections are recorded in [Known discrepancies](Documentation-Discrepancies)):

Route definition and fluent configuration. Matching and execution are
delegated to replaceable collaborators; the existing route API is preserved.

### Constants, enum cases, traits and properties

Declarations below preserve visibility, type, default and modifiers exactly. A typed property without an initializer remains uninitialized until its constructor or another method assigns it. Mutable fields belong to this instance unless marked `static`; readonly fields can be initialized once. Constructor-promoted properties are also listed below.

| Member | Declaration | Purpose or source contract |
| --- | --- | --- |
| $name | `public ?string $name;` | @var ?string $name The name of the route, if defined. |
| $path | `public string $path;` | @var string $path The path pattern for the route. |
| $action | `public string $action;` | @var string $action The action name to be executed when the route is matched. |
| $alias | `public ?string $alias;` | @var ?string $alias An optional alias for the route. |
| $controller | `public ObjectFactory\|Controller $controller;` | @var ObjectFactory\|Controller $controller The controller instance associated with the route. |
| $eventDispatcher | `public EventDispatcher $eventDispatcher;` | @var EventDispatcher $eventDispatcher The event dispatcher to handle events for the route. |
| $middleware | `private ?IMiddleware $middleware;` | Used by `__construct()`, `addMiddleware()`, `getMiddleware()`. |
| $shared | `public array $shared = [];` | Declared extension/state field; no own method directly consumes it in this source file. |
| $service | `public bool $service = false;` | @var bool Service Determines if this route is used for processing data or other type of jobs, and should be hidden from UI. |
| $method | `private string $method = 'GET';` | Used by `setMethod()`, `getMethod()`. |
| $csrf | `private bool $csrf = true;` | Used by `withoutCsrf()`, `requiresCsrf()`. |
| $pathMatcher | `private readonly IPathMatcher $pathMatcher;` | Used by `__construct()`, `match()`. |
| $executor | `private readonly IRouteExecutor $executor;` | Used by `__construct()`, `route()`. |
| Constructor-promoted | `private readonly IRequestProvider $requests = new GlobalsRequestProvider()` | Initialized from the constructor argument; default expression is evaluated when the argument is omitted. |
| Constructor-promoted | `private readonly IMethodPolicy $methods = new HttpMethod()` | Initialized from the constructor argument; default expression is evaluated when the argument is omitted. |

### Method index

| Method | Signature |
| --- | --- |
| [__construct](#method-__construct) | `public function __construct( string $path, string $action, ObjectFactory\|Controller $controller, bool $service = false, ?IPathMatcher $pathMatcher = null, ?IRouteExecutor $executor = null, private readonly IRequestProvider $requests = new GlobalsRequestProvider(), private readonly IMethodPolicy $methods = new HttpMethod(), )` |
| [setMethod](#method-setmethod) | `public function setMethod(string $method): self` |
| [getMethod](#method-getmethod) | `public function getMethod(): string` |
| [withoutCsrf](#method-withoutcsrf) | `public function withoutCsrf(): self` |
| [requiresCsrf](#method-requirescsrf) | `public function requiresCsrf(): bool` |
| [setName](#method-setname) | `public function setName(string $name): self` |
| [setAlias](#method-setalias) | `public function setAlias(string $alias): self` |
| [addEventDispatcher](#method-addeventdispatcher) | `public function addEventDispatcher(EventDispatcher $eventDispatcher): self` |
| [addMiddleware](#method-addmiddleware) | `public function addMiddleware(IMiddleware $middleware): self` |
| [getMiddleware](#method-getmiddleware) | `public function getMiddleware(): ?IMiddleware` |
| [getName](#method-getname) | `public function getName(): ?string` |
| [getPath](#method-getpath) | `public function getPath(): string` |
| [getAction](#method-getaction) | `public function getAction(): string` |
| [getAlias](#method-getalias) | `public function getAlias(): ?string` |
| [isService](#method-isservice) | `public function isService(): bool` |
| [getController](#method-getcontroller) | `public function getController(): ObjectFactory\|Controller` |
| [getEventDispatcher](#method-geteventdispatcher) | `public function getEventDispatcher(): EventDispatcher` |
| [setController](#method-setcontroller) | `public function setController(ObjectFactory\|Controller $controller): self` |
| [match](#method-match) | `public function match(string $requestPath): ?array` |
| [route](#method-route) | `public function route(array $params = [], ?IRequest $request = null): View\|Redirect\|Response` |

<a id="method-__construct"></a>

### `__construct`

[Source line 86](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/router/Router.php#L86)

```php
public function __construct(
        string $path,
        string $action,
        ObjectFactory|Controller $controller,
        bool $service = false,
        ?IPathMatcher $pathMatcher = null,
        ?IRouteExecutor $executor = null,
        private readonly IRequestProvider $requests = new GlobalsRequestProvider(),
        private readonly IMethodPolicy $methods = new HttpMethod(),
    )
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$path` | `string $path` | The path pattern for the route. |
| `$action` | `string $action` | The action to be called. |
| `$controller` | `ObjectFactory\|Controller $controller` | The controller handling the action. |
| `$service` | `bool $service = false` | */ |
| `$pathMatcher` | `?IPathMatcher $pathMatcher = null` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |
| `$executor` | `?IRouteExecutor $executor = null` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |
| `$requests` | `private readonly IRequestProvider $requests = new GlobalsRequestProvider()` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |
| `$methods` | `private readonly IMethodPolicy $methods = new HttpMethod()` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


Router constructor.

@param string $path The path pattern for the route.
@param string $action The action to be called.
@param ObjectFactory|Controller $controller The controller handling the action.
@param bool $service

State writes: `$this->path`, `$this->action`, `$this->controller`, `$this->name`, `$this->alias`, `$this->middleware`, `$this->service`, `$this->pathMatcher`, `$this->executor`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
/**
     * Router constructor.
     *
     * @param string $path The path pattern for the route.
     * @param string $action The action to be called.
     * @param ObjectFactory|Controller $controller The controller handling the action.
     * @param bool $service
     */
    public function __construct(
        string $path,
        string $action,
        ObjectFactory|Controller $controller,
        bool $service = false,
        ?IPathMatcher $pathMatcher = null,
        ?IRouteExecutor $executor = null,
        private readonly IRequestProvider $requests = new GlobalsRequestProvider(),
        private readonly IMethodPolicy $methods = new HttpMethod(),
    ) {
        $this->path = $path;
        $this->action = $action;
        $this->controller = $controller;
        $this->name = "";
        $this->alias = "";
        $this->middleware = null;
        $this->service = $service;

        $this->pathMatcher = $pathMatcher ?? new SegmentPathMatcher();
        $this->executor = $executor ?? new RouteExecutor(methods: $this->methods);
    }
```


</details>

<a id="method-setmethod"></a>

### `setMethod`

[Source line 109](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/router/Router.php#L109)

```php
public function setMethod(string $method): self
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$method` | `string $method` | HTTP method token; validation/normalization follows the method policy. |


State writes: `$this->method`.

Return expressions (including local callbacks): `$this`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function setMethod(string $method): self
    {
        $this->method = $this->methods->normalize($method);
        return $this;
    }
```


</details>

<a id="method-getmethod"></a>

### `getMethod`

[Source line 115](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/router/Router.php#L115)

```php
public function getMethod(): string
```


Return expressions (including local callbacks): `$this->method`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function getMethod(): string
    {
        return $this->method;
    }
```


</details>

<a id="method-withoutcsrf"></a>

### `withoutCsrf`

[Source line 120](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/router/Router.php#L120)

```php
public function withoutCsrf(): self
```


State writes: `$this->csrf`.

Return expressions (including local callbacks): `$this`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function withoutCsrf(): self
    {
        $this->csrf = false;
        return $this;
    }
```


</details>

<a id="method-requirescsrf"></a>

### `requiresCsrf`

[Source line 126](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/router/Router.php#L126)

```php
public function requiresCsrf(): bool
```


Return expressions (including local callbacks): `$this->csrf`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function requiresCsrf(): bool
    {
        return $this->csrf;
    }
```


</details>

<a id="method-setname"></a>

### `setName`

[Source line 138](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/router/Router.php#L138)

```php
public function setName(string $name): self
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$name` | `string $name` | The name to be set. |


Sets the name of the route.

@param string $name The name to be set.
@return self The Router instance for method chaining.

State writes: `$this->name`.

Return expressions (including local callbacks): `$this`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
/**
     * Sets the name of the route.
     *
     * @param string $name The name to be set.
     * @return self The Router instance for method chaining.
     */
    public function setName(string $name): self
    {
        $this->name = $name;
        return $this;
    }
```


</details>

<a id="method-setalias"></a>

### `setAlias`

[Source line 150](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/router/Router.php#L150)

```php
public function setAlias(string $alias): self
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$alias` | `string $alias` | The alias to be set. |


Sets an alias for the route.

@param string $alias The alias to be set.
@return self The Router instance for method chaining.

State writes: `$this->alias`.

Return expressions (including local callbacks): `$this`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
/**
     * Sets an alias for the route.
     *
     * @param string $alias The alias to be set.
     * @return self The Router instance for method chaining.
     */
    public function setAlias(string $alias): self
    {
        $this->alias = $alias;
        return $this;
    }
```


</details>

<a id="method-addeventdispatcher"></a>

### `addEventDispatcher`

[Source line 162](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/router/Router.php#L162)

```php
public function addEventDispatcher(EventDispatcher $eventDispatcher): self
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$eventDispatcher` | `EventDispatcher $eventDispatcher` | The event dispatcher to be set. |


Adds an event dispatcher to the router.

@param EventDispatcher $eventDispatcher The event dispatcher to be set.
@return self The Router instance for method chaining.

State writes: `$this->eventDispatcher`.

Return expressions (including local callbacks): `$this`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
/**
     * Adds an event dispatcher to the router.
     *
     * @param EventDispatcher $eventDispatcher The event dispatcher to be set.
     * @return self The Router instance for method chaining.
     */
    public function addEventDispatcher(EventDispatcher $eventDispatcher): self
    {
        $this->eventDispatcher = $eventDispatcher;
        return $this;
    }
```


</details>

<a id="method-addmiddleware"></a>

### `addMiddleware`

[Source line 169](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/router/Router.php#L169)

```php
public function addMiddleware(IMiddleware $middleware): self
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$middleware` | `IMiddleware $middleware` | Middleware object or class name according to the component; route and storage return handling differ. |


State writes: `$this->middleware`.

Return expressions (including local callbacks): `$this`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function addMiddleware(IMiddleware $middleware): self
    {
        $this->middleware = $middleware;
        return $this;
    }
```


</details>

<a id="method-getmiddleware"></a>

### `getMiddleware`

[Source line 175](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/router/Router.php#L175)

```php
public function getMiddleware(): ?IMiddleware
```


Return expressions (including local callbacks): `$this->middleware`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function getMiddleware(): ?IMiddleware
    {
        return $this->middleware;
    }
```


</details>

<a id="method-getname"></a>

### `getName`

[Source line 180](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/router/Router.php#L180)

```php
public function getName(): ?string
```


Return expressions (including local callbacks): `$this->name`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function getName(): ?string { return $this->name; }
```


</details>

<a id="method-getpath"></a>

### `getPath`

[Source line 181](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/router/Router.php#L181)

```php
public function getPath(): string
```


Return expressions (including local callbacks): `$this->path`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function getPath(): string { return $this->path; }
```


</details>

<a id="method-getaction"></a>

### `getAction`

[Source line 182](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/router/Router.php#L182)

```php
public function getAction(): string
```


Return expressions (including local callbacks): `$this->action`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function getAction(): string { return $this->action; }
```


</details>

<a id="method-getalias"></a>

### `getAlias`

[Source line 183](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/router/Router.php#L183)

```php
public function getAlias(): ?string
```


Return expressions (including local callbacks): `$this->alias`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function getAlias(): ?string { return $this->alias; }
```


</details>

<a id="method-isservice"></a>

### `isService`

[Source line 184](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/router/Router.php#L184)

```php
public function isService(): bool
```


Return expressions (including local callbacks): `$this->service`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function isService(): bool { return $this->service; }
```


</details>

<a id="method-getcontroller"></a>

### `getController`

[Source line 185](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/router/Router.php#L185)

```php
public function getController(): ObjectFactory|Controller
```


Return expressions (including local callbacks): `$this->controller`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function getController(): ObjectFactory|Controller { return $this->controller; }
```


</details>

<a id="method-geteventdispatcher"></a>

### `getEventDispatcher`

[Source line 186](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/router/Router.php#L186)

```php
public function getEventDispatcher(): EventDispatcher
```


Return expressions (including local callbacks): `$this->eventDispatcher`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function getEventDispatcher(): EventDispatcher { return $this->eventDispatcher; }
```


</details>

<a id="method-setcontroller"></a>

### `setController`

[Source line 188](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/router/Router.php#L188)

```php
public function setController(ObjectFactory|Controller $controller): self
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$controller` | `ObjectFactory\|Controller $controller` | Controller instance or lazy ObjectFactory depending on the union type. |


State writes: `$this->controller`.

Return expressions (including local callbacks): `$this`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function setController(ObjectFactory|Controller $controller): self
    {
        $this->controller = $controller;
        return $this;
    }
```


</details>

<a id="method-match"></a>

### `match`

[Source line 195](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/router/Router.php#L195)

```php
public function match(string $requestPath): ?array
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$requestPath` | `string $requestPath` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


Return captured path parameters, or null when the path does not match.

Return expressions (including local callbacks): `$this->pathMatcher->match($this->path, $requestPath)`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
/** Return captured path parameters, or null when the path does not match. */
    public function match(string $requestPath): ?array
    {
        return $this->pathMatcher->match($this->path, $requestPath);
    }
```


</details>

<a id="method-route"></a>

### `route`

[Source line 201](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/router/Router.php#L201)

```php
public function route(array $params = [], ?IRequest $request = null): View|Redirect|Response
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$params` | `array $params = []` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |
| `$request` | `?IRequest $request = null` | Request snapshot consumed by matching, method and security checks. |


Execute this route using the supplied request or the current HTTP request.

Return expressions (including local callbacks): `$this->executor->execute($this, $request ?? $this->requests->current(), $params)`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
/** Execute this route using the supplied request or the current HTTP request. */
    public function route(array $params = [], ?IRequest $request = null): View|Redirect|Response
    {
        return $this->executor->execute($this, $request ?? $this->requests->current(), $params);
    }
```


</details>

## Related types

- [controller\Controller](Internals-Controller-Controller)

- [event\EventDispatcher](Internals-Event-EventDispatcher)

- [middleware\IMiddleware](Internals-Middleware-IMiddleware)

- [object\ObjectFactory](Internals-Object-ObjectFactory)

- [redirect\Redirect](Internals-Redirect-Redirect)

- [response\Response](Internals-Response-Response)

- [router\execution\RouteExecutor](Internals-Router-Execution-RouteExecutor)

- [router\http\GlobalsRequestProvider](Internals-Router-Http-GlobalsRequestProvider)

- [router\http\HttpMethod](Internals-Router-Http-HttpMethod)

- [router\interface\IMethodPolicy](Internals-Router-Interface-IMethodPolicy)

- [router\interface\IPathMatcher](Internals-Router-Interface-IPathMatcher)

- [router\interface\IRequest](Internals-Router-Interface-IRequest)

- [router\interface\IRequestProvider](Internals-Router-Interface-IRequestProvider)

- [router\interface\IRoute](Internals-Router-Interface-IRoute)

- [router\interface\IRouteExecutor](Internals-Router-Interface-IRouteExecutor)

- [router\matching\SegmentPathMatcher](Internals-Router-Matching-SegmentPathMatcher)

- [view\View](Internals-View-View)
