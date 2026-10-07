# vfs\storage\interfaces\IOwnerStorageStrategy

[Framework Internals](Framework-Internals) · [Subsystem overview](Internals-Storage) · [Developer guide](Developer-Guide-Storage-and-Caching)

Source: [awt_src/classes/vfs/storage/interfaces/IOwnerStorageStrategy.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/vfs/storage/interfaces/IOwnerStorageStrategy.php) · Snapshot `8411f4287706`.

VFS includes package resource lookup, database-backed file metadata, filesystem collaborators, transient pools and persistent PHP-array caches.

## Imports and dependencies

```php
use vfs\storage\StorageEntry;
use vfs\storage\enums\EOwnerType;
```


## IOwnerStorageStrategy

### Declaration and architectural role

```php
interface IOwnerStorageStrategy
```


Source description (behavioral corrections are recorded in [Known discrepancies](Documentation-Discrepancies)):

Interface IOwnerStorageStrategy

Defines the contract for owner-specific storage registration logic (OCP).

Adding support for a new EOwnerType no longer requires modifying
StorageManager. Instead, a new strategy class implementing this
interface is created and registered — open for extension, closed
for modification.

### Constants, enum cases, traits and properties

No own constants, enum cases, traits or property declarations. Inherited members are documented on the parent reference page.

### Method index

| Method | Signature |
| --- | --- |
| [supports](#method-supports) | `public function supports(): EOwnerType` |
| [register](#method-register) | `public function register(StorageEntry $entry, string $ownerName): bool` |

<a id="method-supports"></a>

### `supports`

[Source line 23](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/vfs/storage/interfaces/IOwnerStorageStrategy.php#L23)

```php
public function supports(): EOwnerType;
```


Returns the EOwnerType this strategy handles.

Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

<a id="method-register"></a>

### `register`

[Source line 28](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/vfs/storage/interfaces/IOwnerStorageStrategy.php#L28)

```php
public function register(StorageEntry $entry, string $ownerName): bool;
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$entry` | `StorageEntry $entry` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |
| `$ownerName` | `string $ownerName` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


Executes the storage registration for this owner type.

Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

## Related types

- [vfs\storage\Storage](Internals-Vfs-Storage-Storage)

- [vfs\storage\StorageEntry](Internals-Vfs-Storage-StorageEntry)

- [vfs\storage\enums\EOwnerType](Internals-Vfs-Storage-Enums-EOwnerType)
