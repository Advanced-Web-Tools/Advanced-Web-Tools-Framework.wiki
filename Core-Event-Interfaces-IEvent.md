# `event\interfaces\IEvent`

[Core index](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Reference) · [Events guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Events-And-Context)

## Purpose

Defines the IEvent contract for interchangeable implementations. Its methods specify the required operations and PHP type constraints.

## How it works

Dispatch is synchronous: listeners are registered by event name and run in registration order. Their results are collected; mutable event objects also carry context responses. Exceptions propagate from listeners.

## Declaration and source

Source: [awt_src/classes/event/interfaces/IEvent.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/awt_src/classes/event/interfaces/IEvent.php) (declaration near line 12).

```php
interface IEvent
```

## Properties, constants, and enum cases

These are members declared in this file. Inherited members are documented on the parent reference. A typed property without a declaration default is uninitialized until assigned; constructor/setup assignments may initialize it. Private/protected members are implementation details.

No properties, constants, or enum cases are declared directly.

## Methods

Signatures are copied from PHP declarations, including visibility, parameter types/defaults, and return types. Prose describes local behavior; expandable implementation blocks preserve exact conditions. Some older PHPDoc describes historical behavior—use the shown implementation and feature guide when they differ.

### `getName()`

Contract declaration: the implementation must supply this operation with the parameter and return types shown below.

```php
public function getName(): string
```

Return contract: `string`.

### `bundle()`

Contract declaration: the implementation must supply this operation with the parameter and return types shown below.

```php
public function bundle(): array
```

Return contract: `array`.

## Example

The framework bootstrap supplies constants/autoloading. Variables such as $controller, $dispatcher, $db, and paths below represent dependencies already initialized by the caller.

```php
namespace event\interfaces;

// The caller supplies an initialized IEvent implementation/instance.
function inspectIEvent(\event\interfaces\IEvent $component): mixed
{
    return $component->getName();
}
```

For a complete feature workflow, see [Events guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Events-And-Context).
