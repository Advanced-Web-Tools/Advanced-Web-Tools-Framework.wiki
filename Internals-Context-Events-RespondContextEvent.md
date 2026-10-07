# context\events\RespondContextEvent

[Framework Internals](Framework-Internals) · [Subsystem overview](Internals-Events-and-Context) · [Developer guide](Developer-Guide-Events-and-Objects)

Source: [awt_src/classes/context/events/RespondContextEvent.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/context/events/RespondContextEvent.php) · Snapshot `8411f4287706`.

Context carries the current package root, name and ID. Context events let consumers request or replace that information through the dispatcher.

## Imports and dependencies

```php
use context\Context;
use event\interfaces\IEvent;
use event\interfaces\IEventListener;
```


## RespondContextEvent

### Declaration and architectural role

```php
final class RespondContextEvent implements IEventListener
```


### Constants, enum cases, traits and properties

Declarations below preserve visibility, type, default and modifiers exactly. A typed property without an initializer remains uninitialized until its constructor or another method assigns it. Mutable fields belong to this instance unless marked `static`; readonly fields can be initialized once. Constructor-promoted properties are also listed below.

| Member | Declaration | Purpose or source contract |
| --- | --- | --- |
| $context | `public Context $context;` | Used by `__construct()`, `handle()`. |
| Constructor-promoted | `public function __construct(Context $context)` | Initialized from the constructor argument; default expression is evaluated when the argument is omitted. |

### Method index

| Method | Signature |
| --- | --- |
| [__construct](#method-__construct) | `public function __construct(Context $context)` |
| [handle](#method-handle) | `public function handle(IEvent $event): array` |

<a id="method-__construct"></a>

### `__construct`

[Source line 12](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/context/events/RespondContextEvent.php#L12)

```php
public function __construct(Context $context)
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$context` | `Context $context` | Package context object or package name according to the declared type. |


State writes: `$this->context`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function __construct(Context $context)
    {
        $this->context = $context;
    }
```


</details>

<a id="method-handle"></a>

### `handle`

[Source line 16](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/context/events/RespondContextEvent.php#L16)

```php
public function handle(IEvent $event): array
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$event` | `IEvent $event` | Event object; its name selects listeners and its bundle carries their payload. |


Return expressions (including local callbacks): `["context" => $context, "event" => $event, "type" => "respond"]`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function handle(IEvent $event): array
    {
        $context = $event->bundle()['context'];
        $context->setContext($this->context);
        return ["context" => $context, "event" => $event, "type" => "respond"];
    }
```


</details>

## Related types

- [context\Context](Internals-Context-Context)

- [event\interfaces\IEvent](Internals-Event-Interfaces-IEvent)

- [event\interfaces\IEventListener](Internals-Event-Interfaces-IEventListener)
