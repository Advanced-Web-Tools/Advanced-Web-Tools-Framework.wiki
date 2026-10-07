# vfs\resource\event\ContextSwitchEvent

[Framework Internals](Framework-Internals) · [Subsystem overview](Internals-Storage) · [Developer guide](Developer-Guide-Storage-and-Caching)

Source: [awt_src/classes/vfs/resource/event/ContextSwitchEvent.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/vfs/resource/event/ContextSwitchEvent.php) · Snapshot `8411f4287706`.

VFS includes package resource lookup, database-backed file metadata, filesystem collaborators, transient pools and persistent PHP-array caches.

## Imports and dependencies

```php
use event\interfaces\IEvent;
use event\interfaces\IEventListener;
```


## ContextSwitchEvent

### Declaration and architectural role

```php
class ContextSwitchEvent implements IEventListener
```


### Constants, enum cases, traits and properties

Declarations below preserve visibility, type, default and modifiers exactly. A typed property without an initializer remains uninitialized until its constructor or another method assigns it. Mutable fields belong to this instance unless marked `static`; readonly fields can be initialized once. Constructor-promoted properties are also listed below.

| Member | Declaration | Purpose or source contract |
| --- | --- | --- |
| $contextName | `public string $contextName;` | Used by `handle()`. |

### Method index

| Method | Signature |
| --- | --- |
| [handle](#method-handle) | `public function handle(IEvent $event): array` |

<a id="method-handle"></a>

### `handle`

[Source line 11](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/vfs/resource/event/ContextSwitchEvent.php#L11)

```php
public function handle(IEvent $event): array
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$event` | `IEvent $event` | Event object; its name selects listeners and its bundle carries their payload. |


Return expressions (including local callbacks): `[]`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function handle(IEvent $event): array
    {
        $context = $event->bundle()['context'];
        $context->context = $this->contextName;
        return [];
    }
```


</details>

## Related types

- [event\interfaces\IEvent](Internals-Event-Interfaces-IEvent)

- [event\interfaces\IEventListener](Internals-Event-Interfaces-IEventListener)
