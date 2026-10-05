# `exception\ExceptionBase`

[Core index](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Reference) · [Exceptions guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Contributing)

## Purpose

Shared framework exception base that retains context and a previous throwable.

## How it works

The global handler wraps non-framework throwables and chooses CLI or web rendering. DEBUG controls extra diagnostics. Native PHP Throwable chaining and framework Context preserve the origin of failures.

## Declaration and source

Source: [awt_src/classes/exception/ExceptionBase.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/awt_src/classes/exception/ExceptionBase.php) (declaration near line 8).

```php
abstract class ExceptionBase extends \Exception
```

Related contracts and collaborators (including the parent reference where available):

- [`context\Context`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Context-Context)
- [`context\events\GetContextEvent`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Context-Events-GetContextEvent)

## Properties, constants, and enum cases

These are members declared in this file. Inherited members are documented on the parent reference. A typed property without a declaration default is uninitialized until assigned; constructor/setup assignments may initialize it. Private/protected members are implementation details.

### `$context`

```php
public Context $context;
```

Used by `__construct()`. These operations describe how the state is initialized, read, or changed.

### `$event`

```php
private GetContextEvent $event;
```

Used by `__construct()`. These operations describe how the state is initialized, read, or changed.

## Methods

Signatures are copied from PHP declarations, including visibility, parameter types/defaults, and return types. Prose describes local behavior; expandable implementation blocks preserve exact conditions. Some older PHPDoc describes historical behavior—use the shown implementation and feature guide when they differ.

### `__construct()`

Initializes the instance and its dependencies. Constructor-promoted parameters also initialize the properties documented above.

```php
public function __construct(?\Throwable $previous = null)
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `?\Throwable $previous = null` | See signature for accepted type and optional default. |

Return contract: no explicit PHP return type.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
global $eventDispatcher;
        $this->event = new GetContextEvent();
        $this->context = new Context("", "System", "/");
        $this->event->setContext($this->context);
        if ($eventDispatcher instanceof \event\EventDispatcher) $eventDispatcher->dispatch($this->event);
        $this->context = $this->event->getContext();

        $message = $this->buildMessage();
        if ($previous) {
            $message .= "\nCaused by: " . $previous->getMessage();
        }

        parent::__construct($message, 0, $previous);
```

</details>

### `buildMessage()`

Contract declaration: the implementation must supply this operation with the parameter and return types shown below.

```php
abstract public function buildMessage(): string
```

Return contract: `string`.

## Example

The framework bootstrap supplies constants/autoloading. Variables such as $controller, $dispatcher, $db, and paths below represent dependencies already initialized by the caller.

```php
namespace exception;

use context\Context;
use context\events\GetContextEvent;

// Integration helper: caller supplies the initialized component and inputs.
function useExceptionBase(\exception\ExceptionBase $component): void
{
    $component->buildMessage();
}
```

For a complete feature workflow, see [Exceptions guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Contributing).
