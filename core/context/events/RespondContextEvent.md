# `context\events\RespondContextEvent`

[Core index](../../README.md) · [Context guide](../../../development/events-and-context.md)

## Purpose

Carries or responds to an event in context. getName() supplies the dispatch key; payload fields or listener methods are listed below.

## How it works

Context holds the active package identity/path. Runtime execution updates context responders; controller routing adds the controller context responder. Use explicit package aliases when resource resolution must be independent of the current context.

## Declaration and source

Source: [awt_src/classes/context/events/RespondContextEvent.php](../../../../awt_src/classes/context/events/RespondContextEvent.php) (declaration near line 9).

```php
final class RespondContextEvent implements IEventListener
```

Related contracts and collaborators (including the parent reference where available):

- [`context\Context`](../Context.md)
- [`event\interfaces\IEvent`](../../event/interfaces/IEvent.md)
- [`event\interfaces\IEventListener`](../../event/interfaces/IEventListener.md)

## Properties, constants, and enum cases

These are members declared in this file. Inherited members are documented on the parent reference. A typed property without a declaration default is uninitialized until assigned; constructor/setup assignments may initialize it. Private/protected members are implementation details.

### `$context`

```php
public Context $context;
```

Used by `__construct()`, `handle()`. These operations describe how the state is initialized, read, or changed.

## Methods

Signatures are copied from PHP declarations, including visibility, parameter types/defaults, and return types. Prose describes local behavior; expandable implementation blocks preserve exact conditions. Some older PHPDoc describes historical behavior—use the shown implementation and feature guide when they differ.

### `__construct()`

Initializes the instance and its dependencies. Constructor-promoted parameters also initialize the properties documented above.

```php
public function __construct(Context $context)
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `Context $context` | See signature for accepted type and optional default. |

Return contract: no explicit PHP return type.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->context = $context;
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
$context = $event->bundle()['context'];
        $context->setContext($this->context);
        return ["context" => $context, "event" => $event, "type" => "respond"];
```

</details>

## Example

The framework bootstrap supplies constants/autoloading. Variables such as $controller, $dispatcher, $db, and paths below represent dependencies already initialized by the caller.

```php
namespace context\events;

use context\Context;
use event\interfaces\IEvent;
use event\interfaces\IEventListener;

// Integration helper: caller supplies the initialized component and inputs.
function useRespondContextEvent(\context\events\RespondContextEvent $component, IEvent $event): void
{
    $component->handle($event);
}
```

For a complete feature workflow, see [Context guide](../../../development/events-and-context.md).
