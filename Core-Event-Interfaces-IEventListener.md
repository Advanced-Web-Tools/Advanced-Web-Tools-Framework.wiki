# `event\interfaces\IEventListener`

[Core index](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Reference) · [Events guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Events-And-Context)

## Purpose

Defines the IEventListener contract for interchangeable implementations. Its methods specify the required operations and PHP type constraints.

## How it works

Dispatch is synchronous: listeners are registered by event name and run in registration order. Their results are collected; mutable event objects also carry context responses. Exceptions propagate from listeners.

## Declaration and source

Source: [awt_src/classes/event/interfaces/IEventListener.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/awt_src/classes/event/interfaces/IEventListener.php) (declaration near line 14).

```php
interface IEventListener
```

## Properties, constants, and enum cases

These are members declared in this file. Inherited members are documented on the parent reference. A typed property without a declaration default is uninitialized until assigned; constructor/setup assignments may initialize it. Private/protected members are implementation details.

No properties, constants, or enum cases are declared directly.

## Methods

Signatures are copied from PHP declarations, including visibility, parameter types/defaults, and return types. Prose describes local behavior; expandable implementation blocks preserve exact conditions. Some older PHPDoc describes historical behavior—use the shown implementation and feature guide when they differ.

### `handle()`

Contract declaration: the implementation must supply this operation with the parameter and return types shown below.

```php
public function handle(IEvent $event): array
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `IEvent $event` | The event to handle. |

Return contract: `array`.

## Example

The framework bootstrap supplies constants/autoloading. Variables such as $controller, $dispatcher, $db, and paths below represent dependencies already initialized by the caller.

```php
namespace event\interfaces;

// Integration helper: caller supplies the initialized component and inputs.
function useIEventListener(\event\interfaces\IEventListener $component, IEvent $event): void
{
    $component->handle($event);
}
```

For a complete feature workflow, see [Events guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Events-And-Context).
