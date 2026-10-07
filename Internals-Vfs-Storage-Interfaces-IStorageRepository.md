# vfs\storage\interfaces\IStorageRepository

[Framework Internals](Framework-Internals) · [Subsystem overview](Internals-Storage) · [Developer guide](Developer-Guide-Storage-and-Caching)

Source: [awt_src/classes/vfs/storage/interfaces/IStorageRepository.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/vfs/storage/interfaces/IStorageRepository.php) · Snapshot `8411f4287706`.

VFS includes package resource lookup, database-backed file metadata, filesystem collaborators, transient pools and persistent PHP-array caches.

## Imports and dependencies

```php
use vfs\storage\StorageEntry;
use vfs\storage\enums\EOwnerType;
```


## IStorageRepository

### Declaration and architectural role

```php
interface IStorageRepository
```


Source description (behavioral corrections are recorded in [Known discrepancies](Documentation-Discrepancies)):

Interface IStorageRepository

Defines the persistence contract for StorageEntry objects (DIP).
High-level modules (StorageManager) depend on this abstraction,
not the concrete StorageRepository class.

### Constants, enum cases, traits and properties

No own constants, enum cases, traits or property declarations. Inherited members are documented on the parent reference page.

### Method index

| Method | Signature |
| --- | --- |
| [fetchAll](#method-fetchall) | `public function fetchAll(): array` |
| [fetchById](#method-fetchbyid) | `public function fetchById(int $id): StorageEntry` |
| [fetchByOwner](#method-fetchbyowner) | `public function fetchByOwner(int $ownerId): array` |
| [fetchByName](#method-fetchbyname) | `public function fetchByName(string $name): array` |
| [fetchByOwnerType](#method-fetchbyownertype) | `public function fetchByOwnerType(EOwnerType $ownerType): array` |
| [fetchByOwnerTypeAndOwner](#method-fetchbyownertypeandowner) | `public function fetchByOwnerTypeAndOwner(EOwnerType $ownerType, int $ownerId): array` |
| [fetchByOwnerAndName](#method-fetchbyownerandname) | `public function fetchByOwnerAndName(int $ownerId, string $name): ?StorageEntry` |
| [create](#method-create) | `public function create(StorageEntry $entry): StorageEntry` |
| [update](#method-update) | `public function update(StorageEntry $entry): bool` |
| [delete](#method-delete) | `public function delete(StorageEntry $entry): bool` |

<a id="method-fetchall"></a>

### `fetchAll`

[Source line 17](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/vfs/storage/interfaces/IStorageRepository.php#L17)

```php
public function fetchAll(): array;
```


Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

<a id="method-fetchbyid"></a>

### `fetchById`

[Source line 19](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/vfs/storage/interfaces/IStorageRepository.php#L19)

```php
public function fetchById(int $id): StorageEntry;
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$id` | `int $id` | Record or runtime identifier selected by this operation. |


Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

<a id="method-fetchbyowner"></a>

### `fetchByOwner`

[Source line 21](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/vfs/storage/interfaces/IStorageRepository.php#L21)

```php
public function fetchByOwner(int $ownerId): array;
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$ownerId` | `int $ownerId` | Owning record ID or null. |


Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

<a id="method-fetchbyname"></a>

### `fetchByName`

[Source line 23](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/vfs/storage/interfaces/IStorageRepository.php#L23)

```php
public function fetchByName(string $name): array;
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$name` | `string $name` | Named key/label selected by this API; its exact scope is shown by the implementation trace. |


Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

<a id="method-fetchbyownertype"></a>

### `fetchByOwnerType`

[Source line 25](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/vfs/storage/interfaces/IStorageRepository.php#L25)

```php
public function fetchByOwnerType(EOwnerType $ownerType): array;
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$ownerType` | `EOwnerType $ownerType` | Storage owner category; a matching registered strategy is required for registration. |


Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

<a id="method-fetchbyownertypeandowner"></a>

### `fetchByOwnerTypeAndOwner`

[Source line 27](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/vfs/storage/interfaces/IStorageRepository.php#L27)

```php
public function fetchByOwnerTypeAndOwner(EOwnerType $ownerType, int $ownerId): array;
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$ownerType` | `EOwnerType $ownerType` | Storage owner category; a matching registered strategy is required for registration. |
| `$ownerId` | `int $ownerId` | Owning record ID or null. |


Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

<a id="method-fetchbyownerandname"></a>

### `fetchByOwnerAndName`

[Source line 29](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/vfs/storage/interfaces/IStorageRepository.php#L29)

```php
public function fetchByOwnerAndName(int $ownerId, string $name): ?StorageEntry;
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$ownerId` | `int $ownerId` | Owning record ID or null. |
| `$name` | `string $name` | Named key/label selected by this API; its exact scope is shown by the implementation trace. |


Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

<a id="method-create"></a>

### `create`

[Source line 31](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/vfs/storage/interfaces/IStorageRepository.php#L31)

```php
public function create(StorageEntry $entry): StorageEntry;
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$entry` | `StorageEntry $entry` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

<a id="method-update"></a>

### `update`

[Source line 33](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/vfs/storage/interfaces/IStorageRepository.php#L33)

```php
public function update(StorageEntry $entry): bool;
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$entry` | `StorageEntry $entry` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

<a id="method-delete"></a>

### `delete`

[Source line 35](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/vfs/storage/interfaces/IStorageRepository.php#L35)

```php
public function delete(StorageEntry $entry): bool;
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$entry` | `StorageEntry $entry` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

## Related types

- [vfs\storage\Storage](Internals-Vfs-Storage-Storage)

- [vfs\storage\StorageEntry](Internals-Vfs-Storage-StorageEntry)

- [vfs\storage\enums\EOwnerType](Internals-Vfs-Storage-Enums-EOwnerType)
