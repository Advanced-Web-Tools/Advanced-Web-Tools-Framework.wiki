# router\facade\Router

[Framework Internals](Framework-Internals) · [Subsystem overview](Internals-HTTP) · [Developer guide](Developer-Guide-Routing-and-Controllers)

Source: [awt_src/classes/router/facade/Router.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/router/facade/Router.php) · Snapshot `8411f4287706`.

Routing separates definition, HTTP request snapshot, matching, method policy, execution and error responses. Collaborators can be replaced through constructor injection.

## Imports and dependencies

```php
use controller\Controller;
use object\ObjectFactory;
use router\factory\RouteFactory;
use router\interface\IRoute;
use router\interface\IRouteFactory;
```


## Router

### Declaration and architectural role

```php
final class Router
```


Source description (behavioral corrections are recorded in [Known discrepancies](Documentation-Discrepancies)):

Static entry point; creation is delegated to a replaceable instance factory.

### Constants, enum cases, traits and properties

Declarations below preserve visibility, type, default and modifiers exactly. A typed property without an initializer remains uninitialized until its constructor or another method assigns it. Mutable fields belong to this instance unless marked `static`; readonly fields can be initialized once. Constructor-promoted properties are also listed below.

| Member | Declaration | Purpose or source contract |
| --- | --- | --- |
| $factory | `private static ?IRouteFactory $factory = null;` | Used by `setFactory()`, `make()`. |

### Method index

| Method | Signature |
| --- | --- |
| [__construct](#method-__construct) | `private function __construct()` |
| [setFactory](#method-setfactory) | `public static function setFactory(?IRouteFactory $factory): void` |
| [make](#method-make) | `public static function make(string $path, string $action, ObjectFactory\|Controller $controller, bool $service = false): IRoute` |

<a id="method-__construct"></a>

### `__construct`

[Source line 15](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/router/facade/Router.php#L15)

```php
private function __construct();
```


Concrete no-op/default hook: this method performs no work. Override it where the lifecycle or extension contract calls for behavior.

<a id="method-setfactory"></a>

### `setFactory`

[Source line 17](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/router/facade/Router.php#L17)

```php
public static function setFactory(?IRouteFactory $factory): void
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$factory` | `?IRouteFactory $factory` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


State writes: `self::$factory`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public static function setFactory(?IRouteFactory $factory): void
    {
        self::$factory = $factory;
    }
```


</details>

<a id="method-make"></a>

### `make`

[Source line 22](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/router/facade/Router.php#L22)

```php
public static function make(string $path, string $action, ObjectFactory|Controller $controller, bool $service = false): IRoute
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$path` | `string $path` | Filesystem or route path as defined by the owning component; no universal path normalization is implied. |
| `$action` | `string $action` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |
| `$controller` | `ObjectFactory\|Controller $controller` | Controller instance or lazy ObjectFactory depending on the union type. |
| `$service` | `bool $service = false` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


State writes: `self::$factory`.

Return expressions (including local callbacks): `(self::$factory ??= new RouteFactory())->make($path, $action, $controller, $service)`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public static function make(string $path, string $action, ObjectFactory|Controller $controller, bool $service = false): IRoute
    {
        return (self::$factory ??= new RouteFactory())->make($path, $action, $controller, $service);
    }
```


</details>

## Related types

- [controller\Controller](Internals-Controller-Controller)

- [object\ObjectFactory](Internals-Object-ObjectFactory)

- [router\factory\RouteFactory](Internals-Router-Factory-RouteFactory)

- [router\interface\IRoute](Internals-Router-Interface-IRoute)

- [router\interface\IRouteFactory](Internals-Router-Interface-IRouteFactory)
