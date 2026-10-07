# vfs\transient\interfaces\ITransientStorage

[Framework Internals](Framework-Internals) · [Subsystem overview](Internals-Storage) · [Developer guide](Developer-Guide-Storage-and-Caching)

Source: [awt_src/classes/vfs/transient/interfaces/ITransientStorage.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/vfs/transient/interfaces/ITransientStorage.php) · Snapshot `8411f4287706`.

VFS includes package resource lookup, database-backed file metadata, filesystem collaborators, transient pools and persistent PHP-array caches.

## Imports and dependencies

```php
use vfs\transient\enums\ETransientType;
```


## ITransientStorage

### Declaration and architectural role

```php
interface ITransientStorage
```


### Constants, enum cases, traits and properties

No own constants, enum cases, traits or property declarations. Inherited members are documented on the parent reference page.

### Method index

| Method | Signature |
| --- | --- |
| [setPool](#method-setpool) | `public function setPool(string $pool): self` |
| [setSubPool](#method-setsubpool) | `public function setSubPool(string $subPool): self` |
| [getFile](#method-getfile) | `public function getFile(string $name): ?ITransientStorageEntry` |
| [createFile](#method-createfile) | `public function createFile( string $name, ETransientType $type, string\|array $content ): ITransientStorageEntry` |
| [deleteFile](#method-deletefile) | `public function deleteFile(ITransientStorageEntry $file): bool` |
| [renameFile](#method-renamefile) | `public function renameFile( ITransientStorageEntry $file, string $newName ): ITransientStorageEntry` |
| [moveFile](#method-movefile) | `public function moveFile( ITransientStorageEntry $file, string $newPool ): ITransientStorageEntry` |
| [copyFile](#method-copyfile) | `public function copyFile( ITransientStorageEntry $file, string $newName ): ITransientStorageEntry` |
| [getFiles](#method-getfiles) | `public function getFiles(): array` |

<a id="method-setpool"></a>

### `setPool`

[Source line 9](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/vfs/transient/interfaces/ITransientStorage.php#L9)

```php
public function setPool(string $pool): self;
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$pool` | `string $pool` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

<a id="method-setsubpool"></a>

### `setSubPool`

[Source line 11](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/vfs/transient/interfaces/ITransientStorage.php#L11)

```php
public function setSubPool(string $subPool): self;
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$subPool` | `string $subPool` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

<a id="method-getfile"></a>

### `getFile`

[Source line 13](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/vfs/transient/interfaces/ITransientStorage.php#L13)

```php
public function getFile(string $name): ?ITransientStorageEntry;
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$name` | `string $name` | Named key/label selected by this API; its exact scope is shown by the implementation trace. |


Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

<a id="method-createfile"></a>

### `createFile`

[Source line 15](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/vfs/transient/interfaces/ITransientStorage.php#L15)

```php
public function createFile(
        string $name,
        ETransientType $type,
        string|array $content
    ): ITransientStorageEntry;
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$name` | `string $name` | Named key/label selected by this API; its exact scope is shown by the implementation trace. |
| `$type` | `ETransientType $type` | Expected class/type or enum selection according to the signature. |
| `$content` | `string\|array $content` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

<a id="method-deletefile"></a>

### `deleteFile`

[Source line 21](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/vfs/transient/interfaces/ITransientStorage.php#L21)

```php
public function deleteFile(ITransientStorageEntry $file): bool;
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$file` | `ITransientStorageEntry $file` | Uploaded file array, file object or path according to the declared contract. |


Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

<a id="method-renamefile"></a>

### `renameFile`

[Source line 23](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/vfs/transient/interfaces/ITransientStorage.php#L23)

```php
public function renameFile(
        ITransientStorageEntry $file,
        string $newName
    ): ITransientStorageEntry;
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$file` | `ITransientStorageEntry $file` | Uploaded file array, file object or path according to the declared contract. |
| `$newName` | `string $newName` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

<a id="method-movefile"></a>

### `moveFile`

[Source line 28](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/vfs/transient/interfaces/ITransientStorage.php#L28)

```php
public function moveFile(
        ITransientStorageEntry $file,
        string $newPool
    ): ITransientStorageEntry;
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$file` | `ITransientStorageEntry $file` | Uploaded file array, file object or path according to the declared contract. |
| `$newPool` | `string $newPool` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

<a id="method-copyfile"></a>

### `copyFile`

[Source line 33](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/vfs/transient/interfaces/ITransientStorage.php#L33)

```php
public function copyFile(
        ITransientStorageEntry $file,
        string $newName
    ): ITransientStorageEntry;
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$file` | `ITransientStorageEntry $file` | Uploaded file array, file object or path according to the declared contract. |
| `$newName` | `string $newName` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

<a id="method-getfiles"></a>

### `getFiles`

[Source line 41](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/vfs/transient/interfaces/ITransientStorage.php#L41)

```php
public function getFiles(): array;
```


@return ITransientStorageEntry[]

Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

## Related types

- [vfs\transient\enums\ETransientType](Internals-Vfs-Transient-Enums-ETransientType)
