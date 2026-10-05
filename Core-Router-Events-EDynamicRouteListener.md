# `router\events\EDynamicRouteListener`

[Core index](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Reference) · [Routing guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Routing-And-Controllers)

## Purpose

Carries or responds to an event in routing. getName() supplies the dispatch key; payload fields or listener methods are listed below.

## How it works

Package router APIs contribute Router objects to RouterManager. The manager strips the request query string and tries registered paths in order. Parameters occupy whole path segments; actions receive one parameter array. There is no HTTP-method constraint in Router.

## Declaration and source

Source: [awt_src/classes/router/events/EDynamicRouteListener.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/awt_src/classes/router/events/EDynamicRouteListener.php) (declaration near line 9).

```php
final class EDynamicRouteListener implements IEventListener
```

Related contracts and collaborators (including the parent reference where available):

- [`event\interfaces\IEvent`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Event-Interfaces-IEvent)
- [`event\interfaces\IEventListener`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Event-Interfaces-IEventListener)
- [`router\manager\RouterManager`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Router-Manager-RouterManager)

## Properties, constants, and enum cases

These are members declared in this file. Inherited members are documented on the parent reference. A typed property without a declaration default is uninitialized until assigned; constructor/setup assignments may initialize it. Private/protected members are implementation details.

### `$routerManager`

```php
private RouterManager $routerManager;
```

Used by `addManager()`, `handle()`. These operations describe how the state is initialized, read, or changed.

## Methods

Signatures are copied from PHP declarations, including visibility, parameter types/defaults, and return types. Prose describes local behavior; expandable implementation blocks preserve exact conditions. Some older PHPDoc describes historical behavior—use the shown implementation and feature guide when they differ.

### `addManager()`

Runs the addManager operation. Updates `$this->routerManager`, `$this->routerManager`.

```php
public function addManager(?RouterManager $routerManager): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `?RouterManager $routerManager` | See signature for accepted type and optional default. |

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
if($routerManager === null) {
            $this->routerManager = new RouterManager();
        } else {
            $this->routerManager = $routerManager;
        }
```

</details>

### `handle()`

Runs the handle operation.

```php
public function handle(IEvent $event): array
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `IEvent $event` | See signature for accepted type and optional default. |

Return contract: `array`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->routerManager->loadRouters($event->bundle());
        return [];
```

</details>

## Example

The framework bootstrap supplies constants/autoloading. Variables such as $controller, $dispatcher, $db, and paths below represent dependencies already initialized by the caller.

```php
namespace router\events;

use event\interfaces\IEvent;
use event\interfaces\IEventListener;
use router\manager\RouterManager;

// Integration helper: caller supplies the initialized component and inputs.
function useEDynamicRouteListener(\router\events\EDynamicRouteListener $component, ?RouterManager $routerManager): void
{
    $component->addManager($routerManager);
}
```

For a complete feature workflow, see [Routing guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Routing-And-Controllers).
