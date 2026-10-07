# vfs\resource\event\ContextRequestEvent

[Framework Internals](Framework-Internals) · [Subsystem overview](Internals-Storage) · [Developer guide](Developer-Guide-Storage-and-Caching)

Source: [awt_src/classes/vfs/resource/event/ContextRequestEvent.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/vfs/resource/event/ContextRequestEvent.php) · Snapshot `8411f4287706`.

VFS includes package resource lookup, database-backed file metadata, filesystem collaborators, transient pools and persistent PHP-array caches.

## Imports and dependencies

```php
use event\interfaces\IEvent;
```


## ContextRequestEvent

### Declaration and architectural role

```php
class ContextRequestEvent implements IEvent
```


### Constants, enum cases, traits and properties

Declarations below preserve visibility, type, default and modifiers exactly. A typed property without an initializer remains uninitialized until its constructor or another method assigns it. Mutable fields belong to this instance unless marked `static`; readonly fields can be initialized once. Constructor-promoted properties are also listed below.

| Member | Declaration | Purpose or source contract |
| --- | --- | --- |
| $context | `public string $context;` | Declared extension/state field; no own method directly consumes it in this source file. |

### Method index

| Method | Signature |
| --- | --- |
| [getName](#method-getname) | `public function getName(): string` |
| [bundle](#method-bundle) | `public function bundle(): array` |

<a id="method-getname"></a>

### `getName`

[Source line 14](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/vfs/resource/event/ContextRequestEvent.php#L14)

```php
public function getName(): string
```


Return expressions (including local callbacks): `"vfs.context.request"`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
/**
     * @inheritDoc
     */
    public function getName(): string
    {
        return "vfs.context.request";
    }
```


</details>

<a id="method-bundle"></a>

### `bundle`

[Source line 22](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/vfs/resource/event/ContextRequestEvent.php#L22)

```php
public function bundle(): array
```


Return expressions (including local callbacks): `["context" => $this]`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
/**
     * @inheritDoc
     */
    public function bundle(): array
    {
        return ["context" => $this];
    }
```


</details>

## Related types

- [event\interfaces\IEvent](Internals-Event-Interfaces-IEvent)
