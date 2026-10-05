# `vfs\resource\event\ContextSwitchEvent`

[Core index](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Reference) · [Virtual filesystem guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Storage-And-Resources)

## Purpose

Carries or responds to an event in virtual filesystem. getName() supplies the dispatch key; payload fields or listener methods are listed below.

## How it works

Separate internal resource lookup, public HTTP asset access, persistent storage metadata, cache pools, and transient files. Resolving a physical resource internally does not make it publicly accessible. Storage middleware runs before delivery.

## Declaration and source

Source: [awt_src/classes/vfs/resource/event/ContextSwitchEvent.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/awt_src/classes/vfs/resource/event/ContextSwitchEvent.php) (declaration near line 8).

```php
class ContextSwitchEvent implements IEventListener
```

Related contracts and collaborators (including the parent reference where available):

- [`event\interfaces\IEvent`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Event-Interfaces-IEvent)
- [`event\interfaces\IEventListener`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Event-Interfaces-IEventListener)

## Properties, constants, and enum cases

These are members declared in this file. Inherited members are documented on the parent reference. A typed property without a declaration default is uninitialized until assigned; constructor/setup assignments may initialize it. Private/protected members are implementation details.

### `$contextName`

```php
public string $contextName;
```

Used by `handle()`. These operations describe how the state is initialized, read, or changed.

## Methods

Signatures are copied from PHP declarations, including visibility, parameter types/defaults, and return types. Prose describes local behavior; expandable implementation blocks preserve exact conditions. Some older PHPDoc describes historical behavior—use the shown implementation and feature guide when they differ.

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
$context = $event->bundle()['context'];
        $context->context = $this->contextName;
        return [];
```

</details>

## Example

The framework bootstrap supplies constants/autoloading. Variables such as $controller, $dispatcher, $db, and paths below represent dependencies already initialized by the caller.

```php
namespace vfs\resource\event;

use event\interfaces\IEvent;
use event\interfaces\IEventListener;

// Integration helper: caller supplies the initialized component and inputs.
function useContextSwitchEvent(\vfs\resource\event\ContextSwitchEvent $component, IEvent $event): void
{
    $component->handle($event);
}
```

For a complete feature workflow, see [Virtual filesystem guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Storage-And-Resources).
