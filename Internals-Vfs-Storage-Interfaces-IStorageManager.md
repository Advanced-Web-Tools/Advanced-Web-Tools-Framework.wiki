# vfs\storage\interfaces\IStorageManager

[Framework Internals](Framework-Internals) · [Subsystem overview](Internals-Storage) · [Developer guide](Developer-Guide-Storage-and-Caching)

Source: [awt_src/classes/vfs/storage/interfaces/IStorageManager.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/vfs/storage/interfaces/IStorageManager.php) · Snapshot `8411f4287706`.

VFS includes package resource lookup, database-backed file metadata, filesystem collaborators, transient pools and persistent PHP-array caches.

## Imports and dependencies

```php
use vfs\storage\StorageEntry;
```


## IStorageManager

### Declaration and architectural role

```php
interface IStorageManager
```


Source description (behavioral corrections are recorded in [Known discrepancies](Documentation-Discrepancies)):

Interface IStorageManager

Defines the public API for storage orchestration (ISP).
Clients depend only on the methods they actually use.

### Constants, enum cases, traits and properties

No own constants, enum cases, traits or property declarations. Inherited members are documented on the parent reference page.

### Method index

| Method | Signature |
| --- | --- |
| [get](#method-get) | `public function get(int $id): StorageEntry` |
| [move](#method-move) | `public function move(int $id, string $location): bool` |
| [delete](#method-delete) | `public function delete(int $id): bool` |
| [rename](#method-rename) | `public function rename(int $id, string $name): bool` |
| [copy](#method-copy) | `public function copy(int $id): StorageEntry` |
| [registerLocal](#method-registerlocal) | `public function registerLocal(StorageEntry $entry, string $ownerName): bool` |

<a id="method-get"></a>

### `get`

[Source line 15](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/vfs/storage/interfaces/IStorageManager.php#L15)

```php
public function get(int $id): StorageEntry;
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$id` | `int $id` | Record or runtime identifier selected by this operation. |


Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

<a id="method-move"></a>

### `move`

[Source line 17](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/vfs/storage/interfaces/IStorageManager.php#L17)

```php
public function move(int $id, string $location): bool;
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$id` | `int $id` | Record or runtime identifier selected by this operation. |
| `$location` | `string $location` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

<a id="method-delete"></a>

### `delete`

[Source line 19](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/vfs/storage/interfaces/IStorageManager.php#L19)

```php
public function delete(int $id): bool;
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$id` | `int $id` | Record or runtime identifier selected by this operation. |


Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

<a id="method-rename"></a>

### `rename`

[Source line 21](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/vfs/storage/interfaces/IStorageManager.php#L21)

```php
public function rename(int $id, string $name): bool;
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$id` | `int $id` | Record or runtime identifier selected by this operation. |
| `$name` | `string $name` | Named key/label selected by this API; its exact scope is shown by the implementation trace. |


Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

<a id="method-copy"></a>

### `copy`

[Source line 23](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/vfs/storage/interfaces/IStorageManager.php#L23)

```php
public function copy(int $id): StorageEntry;
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$id` | `int $id` | Record or runtime identifier selected by this operation. |


Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

<a id="method-registerlocal"></a>

### `registerLocal`

[Source line 25](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/vfs/storage/interfaces/IStorageManager.php#L25)

```php
public function registerLocal(StorageEntry $entry, string $ownerName): bool;
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$entry` | `StorageEntry $entry` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |
| `$ownerName` | `string $ownerName` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

## Related types

- [vfs\storage\Storage](Internals-Vfs-Storage-Storage)

- [vfs\storage\StorageEntry](Internals-Vfs-Storage-StorageEntry)
