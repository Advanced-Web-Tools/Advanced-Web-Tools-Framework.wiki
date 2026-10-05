# `event\EventDispatcher`

[Core index](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Reference) · [Events guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Events-And-Context)

## Purpose

Registers listeners by event name, dispatches synchronously in registration order, and returns listener results.

## How it works

Dispatch is synchronous: listeners are registered by event name and run in registration order. Their results are collected; mutable event objects also carry context responses. Exceptions propagate from listeners.

## Declaration and source

Source: [awt_src/classes/event/EventDispatcher.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/awt_src/classes/event/EventDispatcher.php) (declaration near line 16).

```php
class EventDispatcher
```

Related contracts and collaborators (including the parent reference where available):

- [`event\interfaces\IEvent`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Event-Interfaces-IEvent)
- [`event\interfaces\IEventListener`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Event-Interfaces-IEventListener)

## Properties, constants, and enum cases

These are members declared in this file. Inherited members are documented on the parent reference. A typed property without a declaration default is uninitialized until assigned; constructor/setup assignments may initialize it. Private/protected members are implementation details.

### `$listeners`

```php
public array $listeners = [];
```

Declared default: `[]`.

Source annotation: `array $listeners`.

## Methods

Signatures are copied from PHP declarations, including visibility, parameter types/defaults, and return types. Prose describes local behavior; expandable implementation blocks preserve exact conditions. Some older PHPDoc describes historical behavior—use the shown implementation and feature guide when they differ.

### `addListener()`

Adds an event listener for a specified event name.
 This method allows a listener to be registered for a specific event, enabling the listener to respond when that event is dispatched. Updates `$this->listeners[$eventName][]`.

```php
public function addListener(string $eventName, IEventListener $listener): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $eventName` | The name of the event to listen for. |
| `IEventListener $listener` | An instance of a class that implements |

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->listeners[$eventName][] = $listener;
```

</details>

### `dispatch()`

Dispatches an event to its registered listeners.
 This method triggers the handling of an event by invoking all listeners registered for that event name. The results of each listener's handling are collected and returned.

```php
public function dispatch(IEvent $event): array
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `IEvent $event` | An instance of a class that implements |

Return contract: `array`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$eventName = $event->getName();

        $result = [];

        if (!empty($this->listeners[$eventName])) {
            foreach ($this->listeners[$eventName] as $listener) {
                $result[] = $listener->handle($event);
            }
        }


        return $result;
```

</details>

### `removeListeners()`

Removes all listeners for a specific event.

```php
public function removeListeners(string $eventName): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $eventName` | * @return void |

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
if(isset($this->listeners[$eventName]))
            unset(
                $this->listeners[$eventName]
            );
```

</details>

## Example

The framework bootstrap supplies constants/autoloading. Variables such as $controller, $dispatcher, $db, and paths below represent dependencies already initialized by the caller.

```php
namespace event;

use event\interfaces\IEvent;
use event\interfaces\IEventListener;

$dispatcher = new \event\EventDispatcher();
$dispatcher->addListener($event->getName(), $listener);
$results = $dispatcher->dispatch($event); // synchronous listener results
```

For a complete feature workflow, see [Events guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Events-And-Context).
