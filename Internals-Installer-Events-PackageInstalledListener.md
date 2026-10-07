# installer\events\PackageInstalledListener

[Framework Internals](Framework-Internals) · [Subsystem overview](Internals-Installation) · [Developer guide](Developer-Guide-Package-Lifecycle)

Source: [awt_src/classes/installer/events/PackageInstalledListener.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/installer/events/PackageInstalledListener.php) · Snapshot `8411f4287706`.

Installation validates archives and manifests, moves files, persists metadata, copies data into storage, invokes an optional hook and emits an event. These operations do not form one atomic transaction.

## Imports and dependencies

```php
use event\interfaces\IEvent;
use event\interfaces\IEventListener;
```


## PackageInstalledListener

### Declaration and architectural role

```php
class PackageInstalledListener implements IEventListener
```


### Constants, enum cases, traits and properties

No own constants, enum cases, traits or property declarations. Inherited members are documented on the parent reference page.

### Method index

| Method | Signature |
| --- | --- |
| [handle](#method-handle) | `public function handle(IEvent $event): array` |

<a id="method-handle"></a>

### `handle`

[Source line 27](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/installer/events/PackageInstalledListener.php#L27)

```php
public function handle(IEvent $event): array
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$event` | `IEvent $event` | Event object; its name selects listeners and its bundle carries their payload. |


Return expressions (including local callbacks): `$event->bundle()`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
/**
     * @inheritDoc
     */
    public function handle(IEvent $event): array
    {
        return $event->bundle();
    }
```


</details>

## Related types

- [event\interfaces\IEvent](Internals-Event-Interfaces-IEvent)

- [event\interfaces\IEventListener](Internals-Event-Interfaces-IEventListener)
