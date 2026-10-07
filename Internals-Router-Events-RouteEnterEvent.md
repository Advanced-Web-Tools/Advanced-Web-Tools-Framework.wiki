# router\events\RouteEnterEvent

[Framework Internals](Framework-Internals) · [Subsystem overview](Internals-HTTP) · [Developer guide](Developer-Guide-Routing-and-Controllers)

Source: [awt_src/classes/router/events/RouteEnterEvent.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/router/events/RouteEnterEvent.php) · Snapshot `8411f4287706`.

Routing separates definition, HTTP request snapshot, matching, method policy, execution and error responses. Collaborators can be replaced through constructor injection.

## Imports and dependencies

```php
use controller\Controller;
use event\interfaces\IEvent;
```


## RouteEnterEvent

### Declaration and architectural role

```php
class RouteEnterEvent implements IEvent
```


Source description (behavioral corrections are recorded in [Known discrepancies](Documentation-Discrepancies)):

Class RouteEnterEvent

Represents an event that is triggered when a route is entered in the router.
This event contains information about the route's path, action, and the controller handling the request.

### Constants, enum cases, traits and properties

Declarations below preserve visibility, type, default and modifiers exactly. A typed property without an initializer remains uninitialized until its constructor or another method assigns it. Mutable fields belong to this instance unless marked `static`; readonly fields can be initialized once. Constructor-promoted properties are also listed below.

| Member | Declaration | Purpose or source contract |
| --- | --- | --- |
| $path | `public string $path;` | @var string The path of the route that has been entered. |
| $action | `public string $action;` | @var string The action associated with the route. |
| $controller | `public Controller $controller;` | @var string The name of the controller handling the route. |
| Constructor-promoted | `public function __construct(string $path` | Initialized from the constructor argument; default expression is evaluated when the argument is omitted. |

### Method index

| Method | Signature |
| --- | --- |
| [__construct](#method-__construct) | `public function __construct(string $path, string $action, Controller $controller)` |
| [getName](#method-getname) | `public function getName(): string` |
| [bundle](#method-bundle) | `public function bundle(): array` |

<a id="method-__construct"></a>

### `__construct`

[Source line 39](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/router/events/RouteEnterEvent.php#L39)

```php
public function __construct(string $path, string $action, Controller $controller)
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$path` | `string $path` | The path of the route. |
| `$action` | `string $action` | The action associated with the route. |
| `$controller` | `Controller $controller` | Controller that handles the route. |


RouteEnterEvent constructor.

@param string $path The path of the route.
@param string $action The action associated with the route.
@param string $controller Controller that handles the route.

State writes: `$this->path`, `$this->action`, `$this->controller`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
/**
     * RouteEnterEvent constructor.
     *
     * @param string $path The path of the route.
     * @param string $action The action associated with the route.
     * @param string $controller Controller that handles the route.
     */
    public function __construct(string $path, string $action, Controller $controller)
    {
        $this->path = $path;
        $this->action = $action;
        $this->controller = $controller;
    }
```


</details>

<a id="method-getname"></a>

### `getName`

[Source line 46](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/router/events/RouteEnterEvent.php#L46)

```php
public function getName(): string
```


Return expressions (including local callbacks): `'router.enter'`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function getName(): string
    {
        return 'router.enter';
    }
```


</details>

<a id="method-bundle"></a>

### `bundle`

[Source line 51](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/router/events/RouteEnterEvent.php#L51)

```php
public function bundle(): array
```


Return expressions (including local callbacks): `["path" => $this->path, "action" => $this->action, "controller" => $this->controller]`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function bundle(): array
    {
        return ["path" => $this->path, "action" => $this->action, "controller" => $this->controller];
    }
```


</details>

## Related types

- [controller\Controller](Internals-Controller-Controller)

- [event\interfaces\IEvent](Internals-Event-Interfaces-IEvent)
