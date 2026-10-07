# installer\events\PackageUpdatedEvent

[Framework Internals](Framework-Internals) · [Subsystem overview](Internals-Installation) · [Developer guide](Developer-Guide-Package-Lifecycle)

Source: [awt_src/classes/installer/events/PackageUpdatedEvent.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/installer/events/PackageUpdatedEvent.php) · Snapshot `8411f4287706`.

Installation validates archives and manifests, moves files, persists metadata, copies data into storage, invokes an optional hook and emits an event. These operations do not form one atomic transaction.

## PackageUpdatedEvent

### Declaration and architectural role

```php
class PackageUpdatedEvent extends PackageInstalledEvent
```


Source description (behavioral corrections are recorded in [Known discrepancies](Documentation-Discrepancies)):

An existing package has received new files and metadata.

### Constants, enum cases, traits and properties

No own constants, enum cases, traits or property declarations. Inherited members are documented on the parent reference page.

### Method index

| Method | Signature |
| --- | --- |
| [getName](#method-getname) | `public function getName(): string` |

<a id="method-getname"></a>

### `getName`

[Source line 7](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/installer/events/PackageUpdatedEvent.php#L7)

```php
public function getName(): string
```


Return expressions (including local callbacks): `'package.updated'`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function getName(): string { return 'package.updated'; }
```


</details>

## Related types

- [installer\events\PackageInstalledEvent](Internals-Installer-Events-PackageInstalledEvent)
