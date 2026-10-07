# exception\ExceptionBase

[Framework Internals](Framework-Internals) · [Subsystem overview](Internals-Errors) · [Developer guide](Developer-Guide-Responses-and-Errors)

Source: [awt_src/classes/exception/ExceptionBase.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/exception/ExceptionBase.php) · Snapshot `8411f4287706`.

Framework exception wrappers retain the previous Throwable and attach the current context when available. Installed boot registers CLI/web renderers.

## Imports and dependencies

```php
use context\Context;
use context\events\GetContextEvent;
```


## ExceptionBase

### Declaration and architectural role

```php
abstract class ExceptionBase extends \Exception
```


### Constants, enum cases, traits and properties

Declarations below preserve visibility, type, default and modifiers exactly. A typed property without an initializer remains uninitialized until its constructor or another method assigns it. Mutable fields belong to this instance unless marked `static`; readonly fields can be initialized once. Constructor-promoted properties are also listed below.

| Member | Declaration | Purpose or source contract |
| --- | --- | --- |
| $context | `public Context $context;` | Used by `__construct()`. |
| $event | `private GetContextEvent $event;` | Used by `__construct()`. |
| Constructor-promoted | `public function __construct(?\Throwable $previous = null)` | Initialized from the constructor argument; default expression is evaluated when the argument is omitted. |

### Method index

| Method | Signature |
| --- | --- |
| [__construct](#method-__construct) | `public function __construct(?\Throwable $previous = null)` |
| [buildMessage](#method-buildmessage) | `abstract public function buildMessage(): string` |

<a id="method-__construct"></a>

### `__construct`

[Source line 13](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/exception/ExceptionBase.php#L13)

```php
public function __construct(?\Throwable $previous = null)
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$previous` | `?\Throwable $previous = null` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


State writes: `$this->event`, `$this->context`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function __construct(?\Throwable $previous = null)
    {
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
    }
```


</details>

<a id="method-buildmessage"></a>

### `buildMessage`

[Source line 30](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/exception/ExceptionBase.php#L30)

```php
abstract public function buildMessage(): string;
```


Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

## Related types

- [context\Context](Internals-Context-Context)

- [context\events\GetContextEvent](Internals-Context-Events-GetContextEvent)

- [event\EventDispatcher](Internals-Event-EventDispatcher)
