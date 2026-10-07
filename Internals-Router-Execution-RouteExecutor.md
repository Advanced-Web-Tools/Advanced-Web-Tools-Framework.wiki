# router\execution\RouteExecutor

[Framework Internals](Framework-Internals) · [Subsystem overview](Internals-HTTP) · [Developer guide](Developer-Guide-Routing-and-Controllers)

Source: [awt_src/classes/router/execution/RouteExecutor.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/router/execution/RouteExecutor.php) · Snapshot `8411f4287706`.

Routing separates definition, HTTP request snapshot, matching, method policy, execution and error responses. Collaborators can be replaced through constructor injection.

## Imports and dependencies

```php
use context\events\RespondContextEvent;
use object\ObjectFactory;
use redirect\Redirect;
use response\Response;
use router\events\RouteEnterEvent;
use router\http\HttpMethod;
use router\interface\IRequest;
use router\interface\ICsrfValidator;
use router\interface\IRouteExecutor;
use router\interface\IRoute;
use router\security\SessionCsrfValidator;
use view\View;
```


## RouteExecutor

### Declaration and architectural role

```php
final class RouteExecutor implements IRouteExecutor
```


Source description (behavioral corrections are recorded in [Known discrepancies](Documentation-Discrepancies)):

Executes the route pipeline in security, middleware, event, action order.

### Constants, enum cases, traits and properties

Declarations below preserve visibility, type, default and modifiers exactly. A typed property without an initializer remains uninitialized until its constructor or another method assigns it. Mutable fields belong to this instance unless marked `static`; readonly fields can be initialized once. Constructor-promoted properties are also listed below.

| Member | Declaration | Purpose or source contract |
| --- | --- | --- |
| Constructor-promoted | `private readonly ICsrfValidator $csrfValidator = new SessionCsrfValidator()` | Initialized from the constructor argument; default expression is evaluated when the argument is omitted. |
| Constructor-promoted | `private readonly \router\interface\IMethodPolicy $methods = new HttpMethod()` | Initialized from the constructor argument; default expression is evaluated when the argument is omitted. |
| Constructor-promoted | `private readonly \router\interface\IRouteResponseFactory $responses = new \router\response\RouteResponseFactory()` | Initialized from the constructor argument; default expression is evaluated when the argument is omitted. |

### Method index

| Method | Signature |
| --- | --- |
| [__construct](#method-__construct) | `public function __construct( private readonly ICsrfValidator $csrfValidator = new SessionCsrfValidator(), private readonly \router\interface\IMethodPolicy $methods = new HttpMethod(), private readonly \router\interface\IRouteResponseFactory $responses = new \router\response\RouteResponseFactory(), )` |
| [execute](#method-execute) | `public function execute(IRoute $route, IRequest $request, array $params = []): View\|Redirect\|Response` |

<a id="method-__construct"></a>

### `__construct`

[Source line 21](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/router/execution/RouteExecutor.php#L21)

```php
public function __construct(
        private readonly ICsrfValidator $csrfValidator = new SessionCsrfValidator(),
        private readonly \router\interface\IMethodPolicy $methods = new HttpMethod(),
        private readonly \router\interface\IRouteResponseFactory $responses = new \router\response\RouteResponseFactory(),
    );
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$csrfValidator` | `private readonly ICsrfValidator $csrfValidator = new SessionCsrfValidator()` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |
| `$methods` | `private readonly \router\interface\IMethodPolicy $methods = new HttpMethod()` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |
| `$responses` | `private readonly \router\interface\IRouteResponseFactory $responses = new \router\response\RouteResponseFactory()` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


Concrete no-op/default hook: this method performs no work. Override it where the lifecycle or extension contract calls for behavior.

<a id="method-execute"></a>

### `execute`

[Source line 27](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/router/execution/RouteExecutor.php#L27)

```php
public function execute(IRoute $route, IRequest $request, array $params = []): View|Redirect|Response
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$route` | `IRoute $route` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |
| `$request` | `IRequest $request` | Request snapshot consumed by matching, method and security checks. |
| `$params` | `array $params = []` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


Return expressions (including local callbacks): `$this->responses->methodNotAllowed($this->methods->allowed($route->getMethod()))`; `$this->responses->csrfRejected()`; `$controller->{$route->getAction()}($params)`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function execute(IRoute $route, IRequest $request, array $params = []): View|Redirect|Response
    {
        if (!$this->methods->allows($route->getMethod(), $request->method())) {
            return $this->responses->methodNotAllowed($this->methods->allowed($route->getMethod()));
        }
        if ($route->requiresCsrf() && !$this->methods->isSafe($request->method())
            && !$this->csrfValidator->validate($request)) {
            return $this->responses->csrfRejected();
        }

        $route->getMiddleware()?->handle();
        $controller = $route->getController();
        if ($controller instanceof ObjectFactory) {
            $controller = $controller->create();
            $route->setController($controller);
        }
        $context = $controller->getContext();
        if ($context !== null) {
            $route->getEventDispatcher()->addListener('context.get', new RespondContextEvent($context));
        }
        $route->getEventDispatcher()->dispatch(new RouteEnterEvent($route->getPath(), $route->getAction(), $controller));
        $controller->viewName = $route->getAction();
        return $controller->{$route->getAction()}($params);
    }
```


</details>

## Related types

- [context\events\RespondContextEvent](Internals-Context-Events-RespondContextEvent)

- [object\ObjectFactory](Internals-Object-ObjectFactory)

- [redirect\Redirect](Internals-Redirect-Redirect)

- [response\Response](Internals-Response-Response)

- [router\events\RouteEnterEvent](Internals-Router-Events-RouteEnterEvent)

- [router\http\HttpMethod](Internals-Router-Http-HttpMethod)

- [router\interface\ICsrfValidator](Internals-Router-Interface-ICsrfValidator)

- [router\interface\IMethodPolicy](Internals-Router-Interface-IMethodPolicy)

- [router\interface\IRequest](Internals-Router-Interface-IRequest)

- [router\interface\IRoute](Internals-Router-Interface-IRoute)

- [router\interface\IRouteExecutor](Internals-Router-Interface-IRouteExecutor)

- [router\interface\IRouteResponseFactory](Internals-Router-Interface-IRouteResponseFactory)

- [router\response\RouteResponseFactory](Internals-Router-Response-RouteResponseFactory)

- [router\security\SessionCsrfValidator](Internals-Router-Security-SessionCsrfValidator)

- [view\View](Internals-View-View)
