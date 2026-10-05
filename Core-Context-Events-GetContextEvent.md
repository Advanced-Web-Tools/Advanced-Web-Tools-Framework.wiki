# `context\events\GetContextEvent`

[Core index](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Reference) · [Context guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Events-And-Context)

## Purpose

Carries or responds to an event in context. getName() supplies the dispatch key; payload fields or listener methods are listed below.

## How it works

Context holds the active package identity/path. Runtime execution updates context responders; controller routing adds the controller context responder. Use explicit package aliases when resource resolution must be independent of the current context.

## Declaration and source

Source: [awt_src/classes/context/events/GetContextEvent.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/awt_src/classes/context/events/GetContextEvent.php) (declaration near line 8).

```php
final class GetContextEvent implements IEvent
```

Related contracts and collaborators (including the parent reference where available):

- [`context\Context`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Context-Context)
- [`event\interfaces\IEvent`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Event-Interfaces-IEvent)

## Properties, constants, and enum cases

These are members declared in this file. Inherited members are documented on the parent reference. A typed property without a declaration default is uninitialized until assigned; constructor/setup assignments may initialize it. Private/protected members are implementation details.

### `$context`

```php
private Context $context;
```

Used by `getContext()`, `setContext()`. These operations describe how the state is initialized, read, or changed.

## Methods

Signatures are copied from PHP declarations, including visibility, parameter types/defaults, and return types. Prose describes local behavior; expandable implementation blocks preserve exact conditions. Some older PHPDoc describes historical behavior—use the shown implementation and feature guide when they differ.

### `getContext()`

Returns `$this->context`.

```php
public function getContext(): Context
```

Return contract: `Context`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->context;
```

</details>

### `setContext()`

Runs the setContext operation. Updates `$this->context`.

```php
public function setContext(Context $context): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `Context $context` | See signature for accepted type and optional default. |

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->context = $context;
```

</details>

### `getName()`

Returns `'context.get'`.

```php
public function getName(): string
```

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return 'context.get';
```

</details>

### `bundle()`

Returns `["context" => $this]`.

```php
public function bundle(): array
```

Return contract: `array`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return ["context" => $this];
```

</details>

## Example

The framework bootstrap supplies constants/autoloading. Variables such as $controller, $dispatcher, $db, and paths below represent dependencies already initialized by the caller.

```php
namespace context\events;

use context\Context;
use event\interfaces\IEvent;

// The caller supplies an initialized GetContextEvent implementation/instance.
function inspectGetContextEvent(\context\events\GetContextEvent $component): mixed
{
    return $component->getContext();
}
```

For a complete feature workflow, see [Context guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Events-And-Context).
