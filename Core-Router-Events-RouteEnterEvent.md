# `router\events\RouteEnterEvent`

[Core index](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Reference) · [Routing guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Routing-And-Controllers)

## Purpose

Carries or responds to an event in routing. getName() supplies the dispatch key; payload fields or listener methods are listed below.

## How it works

Package router APIs contribute Router objects to RouterManager. The manager strips the request query string and tries registered paths in order. Parameters occupy whole path segments; actions receive one parameter array. There is no HTTP-method constraint in Router.

## Declaration and source

Source: [awt_src/classes/router/events/RouteEnterEvent.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/awt_src/classes/router/events/RouteEnterEvent.php) (declaration near line 14).

```php
class RouteEnterEvent implements IEvent
```

Related contracts and collaborators (including the parent reference where available):

- [`controller\Controller`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Controller-Controller)
- [`event\interfaces\IEvent`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Event-Interfaces-IEvent)

## Properties, constants, and enum cases

These are members declared in this file. Inherited members are documented on the parent reference. A typed property without a declaration default is uninitialized until assigned; constructor/setup assignments may initialize it. Private/protected members are implementation details.

### `$path`

```php
public string $path;
```

Source annotation: `string The path of the route that has been entered.`.

### `$action`

```php
public string $action;
```

Source annotation: `string The action associated with the route.`.

### `$controller`

```php
public Controller $controller;
```

Source annotation: `string The name of the controller handling the route.`.

## Methods

Signatures are copied from PHP declarations, including visibility, parameter types/defaults, and return types. Prose describes local behavior; expandable implementation blocks preserve exact conditions. Some older PHPDoc describes historical behavior—use the shown implementation and feature guide when they differ.

### `__construct()`

Initializes the instance and its dependencies. Constructor-promoted parameters also initialize the properties documented above.

```php
public function __construct(string $path, string $action, Controller $controller)
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $path` | The path of the route. |
| `string $action` | The action associated with the route. |
| `Controller $controller` | Controller that handles the route. |

Return contract: no explicit PHP return type.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->path = $path;
        $this->action = $action;
        $this->controller = $controller;
```

</details>

### `getName()`

Returns `'router.enter'`.

```php
public function getName(): string
```

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return 'router.enter';
```

</details>

### `bundle()`

Returns `["path" => $this->path, "action" => $this->action, "controller" => $this->controller]`.

```php
public function bundle(): array
```

Return contract: `array`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return ["path" => $this->path, "action" => $this->action, "controller" => $this->controller];
```

</details>

## Example

The framework bootstrap supplies constants/autoloading. Variables such as $controller, $dispatcher, $db, and paths below represent dependencies already initialized by the caller.

```php
namespace router\events;

use controller\Controller;
use event\interfaces\IEvent;

// The caller supplies an initialized RouteEnterEvent implementation/instance.
function inspectRouteEnterEvent(\router\events\RouteEnterEvent $component): mixed
{
    return $component->getName();
}
```

For a complete feature workflow, see [Routing guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Routing-And-Controllers).
