# `router\Router`

[Core index](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Reference) · [Routing guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Routing-And-Controllers)

## Purpose

Matches path segments, runs route middleware, resolves a controller, and calls an action with one associative parameter array.

## How it works

Package router APIs contribute Router objects to RouterManager. The manager strips the request query string and tries registered paths in order. Parameters occupy whole path segments; actions receive one parameter array. There is no HTTP-method constraint in Router.

## Declaration and source

Source: [awt_src/classes/router/Router.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/awt_src/classes/router/Router.php) (declaration near line 20).

```php
class Router
```

Related contracts and collaborators (including the parent reference where available):

- [`context\events\RespondContextEvent`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Context-Events-RespondContextEvent)
- [`controller\Controller`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Controller-Controller)
- [`event\EventDispatcher`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Event-EventDispatcher)
- [`middleware\IMiddleware`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Middleware-IMiddleware)
- [`object\ObjectFactory`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Object-ObjectFactory)
- [`redirect\Redirect`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Redirect-Redirect)
- [`response\Response`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Response-Response)
- [`router\events\RouteEnterEvent`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Router-Events-RouteEnterEvent)
- [`vfs\resource\event\ContextRequestEvent`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Vfs-Resource-Event-ContextRequestEvent)
- [`view\View`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-View-View)

## Properties, constants, and enum cases

These are members declared in this file. Inherited members are documented on the parent reference. A typed property without a declaration default is uninitialized until assigned; constructor/setup assignments may initialize it. Private/protected members are implementation details.

### `$name`

```php
public ?string $name;
```

Source annotation: `?string $name`.

### `$path`

```php
public string $path;
```

Source annotation: `string $path`.

### `$action`

```php
public string $action;
```

Source annotation: `string $action`.

### `$alias`

```php
public ?string $alias;
```

Source annotation: `?string $alias`.

### `$controller`

```php
public ObjectFactory|Controller $controller;
```

Source annotation: `ObjectFactory&#124;Controller $controller`.

### `$eventDispatcher`

```php
public EventDispatcher $eventDispatcher;
```

Source annotation: `EventDispatcher $eventDispatcher`.

### `$middleware`

```php
private ?IMiddleware $middleware;
```

Used by `__construct()`, `addMiddleware()`, `route()`. These operations describe how the state is initialized, read, or changed.

### `$shared`

```php
public array $shared = [];
```

Declared default: `[]`.

State supplied through construction or exposed to collaborators; no direct own-method reference is present in this file.

### `$service`

```php
public bool $service = false;
```

Declared default: `false`.

Source annotation: `bool Service`.

## Methods

Signatures are copied from PHP declarations, including visibility, parameter types/defaults, and return types. Prose describes local behavior; expandable implementation blocks preserve exact conditions. Some older PHPDoc describes historical behavior—use the shown implementation and feature guide when they differ.

### `__construct()`

Initializes the instance and its dependencies. Constructor-promoted parameters also initialize the properties documented above.

```php
public function __construct(string $path, string $action, ObjectFactory|Controller $controller, bool $service = false)
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $path` | The path pattern for the route. |
| `string $action` | The action to be called. |
| `ObjectFactory&#124;Controller $controller` | The controller handling the action. |
| `bool $service = false` | Declared parameter. |

Return contract: no explicit PHP return type.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->path = $path;
        $this->action = $action;
        $this->controller = $controller;
        $this->name = "";
        $this->alias = "";
        $this->middleware = null;
        $this->service = $service;

        return $this;
```

</details>

### `setName()`

Sets the name of the route. Updates `$this->name`. Returns this instance for chaining on the successful path.

```php
public function setName(string $name): self
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $name` | The name to be set. |

Return contract: `self`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->name = $name;
        return $this;
```

</details>

### `setAlias()`

Sets an alias for the route. Updates `$this->alias`. Returns this instance for chaining on the successful path.

```php
public function setAlias(string $alias): self
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $alias` | The alias to be set. |

Return contract: `self`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->alias = $alias;
        return $this;
```

</details>

### `addEventDispatcher()`

Adds an event dispatcher to the router. Updates `$this->eventDispatcher`. Returns this instance for chaining on the successful path.

```php
public function addEventDispatcher(EventDispatcher $eventDispatcher): self
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `EventDispatcher $eventDispatcher` | The event dispatcher to be set. |

Return contract: `self`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->eventDispatcher = $eventDispatcher;
        return $this;
```

</details>

### `addMiddleware()`

Runs the addMiddleware operation. Updates `$this->middleware`. Returns this instance for chaining on the successful path.

```php
public function addMiddleware(IMiddleware $middleware): self
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `IMiddleware $middleware` | See signature for accepted type and optional default. |

Return contract: `self`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->middleware = $middleware;
        return $this;
```

</details>

### `{closure}()`

Matches the provided request path against the route's path pattern.

```php
public function match(string $requestPath): ?array
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $requestPath` | The path of the incoming request. |

Return contract: `?array`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$explodedRoute = explode("/", $this->path);
        $explodedPath = explode("/", $requestPath);
        $matches = [];

        if (count($explodedRoute) !== count($explodedPath)) {
            return null;
        }

        foreach ($explodedRoute as $routeKey => $routeValue) {

            if (str_starts_with($routeValue, "{") && str_ends_with($routeValue, "}")) {
                $paramName = trim($routeValue, '{}');
                $matches[$paramName] = $explodedPath[$routeKey];
            } elseif ($routeValue !== $explodedPath[$routeKey]) {
                return null;
            }
        }

        return $matches;
```

</details>

### `route()`

Routes the request to the appropriate controller action and dispatches the RouteEnterEvent. Updates `$this->controller`.

```php
public function route(array $params = []): View|Redirect|Response
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `array $params = []` | Optional parameters for the controller action. |

Return contract: `View&#124;Redirect&#124;Response`.

Source PHPDoc declares: `\ReflectionException`. Refer to the implementation below for the actual branches.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
if($this->middleware !== null) {
            $this->middleware->handle();
        }


        if($this->controller instanceof ObjectFactory) {
            $this->controller = $this->controller->create();
        }

        $context = $this->controller->getContext();
        if($context !== null) {
            $this->eventDispatcher->addListener('context.get', new RespondContextEvent($context));
        }


        $this->eventDispatcher->dispatch(new RouteEnterEvent($this->path, $this->action, $this->controller));

        $this->controller->viewName = $this->action;

        return $this->controller->{$this->action}($params);
```

</details>

## Example

The framework bootstrap supplies constants/autoloading. Variables such as $controller, $dispatcher, $db, and paths below represent dependencies already initialized by the caller.

```php
namespace router;

use context\events\RespondContextEvent;
use controller\Controller;
use event\EventDispatcher;
use middleware\IMiddleware;
use object\ObjectFactory;
use redirect\Redirect;
use response\Response;
use router\events\RouteEnterEvent;
use vfs\resource\event\ContextRequestEvent;
use view\View;

$route = new \router\Router('/hello/{name}', 'hello', $controller);
$params = $route->match('/hello/Ada'); // ['name' => 'Ada']
```

For a complete feature workflow, see [Routing guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Routing-And-Controllers).
