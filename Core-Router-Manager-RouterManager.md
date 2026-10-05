# `router\manager\RouterManager`

[Core index](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Reference) · [Routing guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Routing-And-Controllers)

## Purpose

Indexes routes by name/path and dispatches the first matching path; unmatched requests produce a 404.

## How it works

Package router APIs contribute Router objects to RouterManager. The manager strips the request query string and tries registered paths in order. Parameters occupy whole path segments; actions receive one parameter array. There is no HTTP-method constraint in Router.

## Declaration and source

Source: [awt_src/classes/router/manager/RouterManager.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/awt_src/classes/router/manager/RouterManager.php) (declaration near line 15).

```php
final class RouterManager
```

Related contracts and collaborators (including the parent reference where available):

- [`event\EventDispatcher`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Event-EventDispatcher)
- [`redirect\Redirect`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Redirect-Redirect)
- [`response\Response`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Response-Response)
- [`router\Router`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Router-Router)
- [`view\View`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-View-View)

## Properties, constants, and enum cases

These are members declared in this file. Inherited members are documented on the parent reference. A typed property without a declaration default is uninitialized until assigned; constructor/setup assignments may initialize it. Private/protected members are implementation details.

### `$routesName`

```php
private array $routesName = [];
```

Declared default: `[]`.

Used by `addRouter()`, `getRoutes()`, `getRouteByName()`. These operations describe how the state is initialized, read, or changed.

### `$routesPath`

```php
private array $routesPath = [];
```

Declared default: `[]`.

Used by `addRouter()`, `getRouteByPath()`, `startRouter()`. These operations describe how the state is initialized, read, or changed.

### `$currentPath`

```php
private string $currentPath;
```

Used by `__construct()`, `startRouter()`. These operations describe how the state is initialized, read, or changed.

### `$eventDispatcher`

```php
public EventDispatcher $eventDispatcher;
```

Source annotation: `EventDispatcher $eventDispatcher`.

## Methods

Signatures are copied from PHP declarations, including visibility, parameter types/defaults, and return types. Prose describes local behavior; expandable implementation blocks preserve exact conditions. Some older PHPDoc describes historical behavior—use the shown implementation and feature guide when they differ.

### `__construct()`

Initializes the instance and its dependencies. Constructor-promoted parameters also initialize the properties documented above.

```php
public function __construct()
```

Return contract: no explicit PHP return type.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->currentPath = parse_url($_SERVER['REQUEST_URI'] ?? '/', PHP_URL_PATH) ?? '/';
```

</details>

### `addRouter()`

Adds a Router instance to the manager. If the router does not have a name, it assigns one based on the count of existing routes. Updates `$this->routesName[$route->name]`, `$this->routesPath[$route->path]`.

```php
public function addRouter(Router $route): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `Router $route` | The Router instance to add. |

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
if ($route->name === null || trim($route->name) === '') {
            $route->name = count($this->routesName);
        }

        $route->eventDispatcher = $this->eventDispatcher;

        $this->routesName[$route->name] = $route;
        $this->routesPath[$route->path] = $route;
```

</details>

### `loadRouters()`

Loads multiple Router instances into the manager. Uses `addRouter()`.

```php
public function loadRouters(array $routers): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `array $routers` | An array of Router instances to load. |

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
foreach ($routers as $router) {
            $this->addRouter($router);
        }
```

</details>

### `getRoutes()`

Returns `$this->routesName`.

```php
public function getRoutes(): array
```

Return contract: `array`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->routesName;
```

</details>

### `getRouteByName()`

Returns `$this->routesName[$name] ?? null`.

```php
public function getRouteByName(string $name): ?Router
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $name` | The name of the route to retrieve. |

Return contract: `?Router`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->routesName[$name] ?? null;
```

</details>

### `getRouteByPath()`

Returns `$this->routesPath[$path] ?? null`.

```php
public function getRouteByPath(string $path): ?Router
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $path` | The path of the route to retrieve. |

Return contract: `?Router`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->routesPath[$path] ?? null;
```

</details>

### `startRouter()`

Starts the routing process, matching the current path against the defined routes. If a matching route is found, it invokes the corresponding action. Uses `handleNotFound()`.

```php
public function startRouter(): View|Redirect|Response
```

Return contract: `View&#124;Redirect&#124;Response`.

Direct effects visible in this implementation: process termination.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
foreach ($this->routesPath as $route) {
            $params = $route->match($this->currentPath);

            if ($params !== null) {
                return $route->route($params);
            }
        }

        $this->handleNotFound();
        exit();
```

</details>

### `handleNotFound()`

Handles 404 Not Found responses when no routes match the current path.

```php
private function handleNotFound(): void
```

Return contract: `void`.

Direct effects visible in this implementation: HTTP headers/status, output.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
http_response_code(404);
        echo "404 Not Found";
```

</details>

## Example

The framework bootstrap supplies constants/autoloading. Variables such as $controller, $dispatcher, $db, and paths below represent dependencies already initialized by the caller.

```php
namespace router\manager;

use event\EventDispatcher;
use redirect\Redirect;
use response\Response;
use router\Router;
use view\View;

$manager = new \router\manager\RouterManager();
$manager->eventDispatcher = $dispatcher;
$manager->addRouter($route->setName('hello'));
$registered = $manager->getRouteByName('hello');
```

For a complete feature workflow, see [Routing guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Routing-And-Controllers).
