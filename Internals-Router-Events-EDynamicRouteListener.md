# router\events\EDynamicRouteListener

[Framework Internals](Framework-Internals) · [Subsystem overview](Internals-HTTP) · [Developer guide](Developer-Guide-Routing-and-Controllers)

Source: [awt_src/classes/router/events/EDynamicRouteListener.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/router/events/EDynamicRouteListener.php) · Snapshot `8411f4287706`.

Routing separates definition, HTTP request snapshot, matching, method policy, execution and error responses. Collaborators can be replaced through constructor injection.

## Imports and dependencies

```php
use event\interfaces\IEvent;
use event\interfaces\IEventListener;
use router\manager\RouterManager;
use router\interface\IRouterManager;
```


## EDynamicRouteListener

### Declaration and architectural role

```php
final class EDynamicRouteListener implements IEventListener
```


### Constants, enum cases, traits and properties

Declarations below preserve visibility, type, default and modifiers exactly. A typed property without an initializer remains uninitialized until its constructor or another method assigns it. Mutable fields belong to this instance unless marked `static`; readonly fields can be initialized once. Constructor-promoted properties are also listed below.

| Member | Declaration | Purpose or source contract |
| --- | --- | --- |
| $routerManager | `private IRouterManager $routerManager;` | Used by `addManager()`, `handle()`. |
| Constructor-promoted | `public function __construct(?IRouterManager $routerManager = null)` | Initialized from the constructor argument; default expression is evaluated when the argument is omitted. |

### Method index

| Method | Signature |
| --- | --- |
| [__construct](#method-__construct) | `public function __construct(?IRouterManager $routerManager = null)` |
| [addManager](#method-addmanager) | `public function addManager(?IRouterManager $routerManager): void` |
| [handle](#method-handle) | `public function handle(IEvent $event): array` |

<a id="method-__construct"></a>

### `__construct`

[Source line 15](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/router/events/EDynamicRouteListener.php#L15)

```php
public function __construct(?IRouterManager $routerManager = null)
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$routerManager` | `?IRouterManager $routerManager = null` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


Delegates to `addManager()`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function __construct(?IRouterManager $routerManager = null)
    {
        $this->addManager($routerManager);
    }
```


</details>

<a id="method-addmanager"></a>

### `addManager`

[Source line 20](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/router/events/EDynamicRouteListener.php#L20)

```php
public function addManager(?IRouterManager $routerManager): void
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$routerManager` | `?IRouterManager $routerManager` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


State writes: `$this->routerManager`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function addManager(?IRouterManager $routerManager): void
    {
        if($routerManager === null) {
            $this->routerManager = new RouterManager();
        } else {
            $this->routerManager = $routerManager;
        }
    }
```


</details>

<a id="method-handle"></a>

### `handle`

[Source line 28](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/router/events/EDynamicRouteListener.php#L28)

```php
public function handle(IEvent $event): array
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$event` | `IEvent $event` | Event object; its name selects listeners and its bundle carries their payload. |


Return expressions (including local callbacks): `[]`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function handle(IEvent $event): array
    {
        $this->routerManager->loadRouters($event->bundle());
        return [];
    }
```


</details>

## Related types

- [event\interfaces\IEvent](Internals-Event-Interfaces-IEvent)

- [event\interfaces\IEventListener](Internals-Event-Interfaces-IEventListener)

- [router\interface\IRoute](Internals-Router-Interface-IRoute)

- [router\interface\IRouter](Internals-Router-Interface-IRouter)

- [router\interface\IRouterManager](Internals-Router-Interface-IRouterManager)

- [router\manager\RouterManager](Internals-Router-Manager-RouterManager)
