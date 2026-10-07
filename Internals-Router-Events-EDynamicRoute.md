# router\events\EDynamicRoute

[Framework Internals](Framework-Internals) · [Subsystem overview](Internals-HTTP) · [Developer guide](Developer-Guide-Routing-and-Controllers)

Source: [awt_src/classes/router/events/EDynamicRoute.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/router/events/EDynamicRoute.php) · Snapshot `8411f4287706`.

Routing separates definition, HTTP request snapshot, matching, method policy, execution and error responses. Collaborators can be replaced through constructor injection.

## Imports and dependencies

```php
use event\interfaces\IEvent;
use router\interface\IRoute;
```


## EDynamicRoute

### Declaration and architectural role

```php
final class EDynamicRoute implements IEvent
```


### Constants, enum cases, traits and properties

Declarations below preserve visibility, type, default and modifiers exactly. A typed property without an initializer remains uninitialized until its constructor or another method assigns it. Mutable fields belong to this instance unless marked `static`; readonly fields can be initialized once. Constructor-promoted properties are also listed below.

| Member | Declaration | Purpose or source contract |
| --- | --- | --- |
| $routes | `private array $routes = [];` | Used by `addRoute()`, `bundle()`. |

### Method index

| Method | Signature |
| --- | --- |
| [getName](#method-getname) | `public function getName(): string` |
| [addRoute](#method-addroute) | `public function addRoute(IRoute $router): void` |
| [bundle](#method-bundle) | `public function bundle(): array` |

<a id="method-getname"></a>

### `getName`

[Source line 13](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/router/events/EDynamicRoute.php#L13)

```php
public function getName(): string
```


Return expressions (including local callbacks): `"route.dynamic.add"`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function getName(): string
    {
        return "route.dynamic.add";
    }
```


</details>

<a id="method-addroute"></a>

### `addRoute`

[Source line 18](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/router/events/EDynamicRoute.php#L18)

```php
public function addRoute(IRoute $router): void
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$router` | `IRoute $router` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


State writes: `$this->routes[]`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function addRoute(IRoute $router): void
    {
        $this->routes[] = $router;
    }
```


</details>

<a id="method-bundle"></a>

### `bundle`

[Source line 23](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/router/events/EDynamicRoute.php#L23)

```php
public function bundle(): array
```


Return expressions (including local callbacks): `$this->routes`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function bundle(): array
    {
        return $this->routes;
    }
```


</details>

## Related types

- [event\interfaces\IEvent](Internals-Event-Interfaces-IEvent)

- [router\interface\IRoute](Internals-Router-Interface-IRoute)
