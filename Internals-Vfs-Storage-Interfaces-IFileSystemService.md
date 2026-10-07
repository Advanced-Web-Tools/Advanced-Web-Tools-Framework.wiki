# vfs\storage\interfaces\IFileSystemService

[Framework Internals](Framework-Internals) · [Subsystem overview](Internals-Storage) · [Developer guide](Developer-Guide-Storage-and-Caching)

Source: [awt_src/classes/vfs/storage/interfaces/IFileSystemService.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/vfs/storage/interfaces/IFileSystemService.php) · Snapshot `8411f4287706`.

VFS includes package resource lookup, database-backed file metadata, filesystem collaborators, transient pools and persistent PHP-array caches.

## IFileSystemService

### Declaration and architectural role

```php
interface IFileSystemService
```


Source description (behavioral corrections are recorded in [Known discrepancies](Documentation-Discrepancies)):

Interface IFileSystemService

Abstracts all file system I/O operations (SRP + DIP).
StorageManager depends on this contract, not a concrete implementation.

### Constants, enum cases, traits and properties

No own constants, enum cases, traits or property declarations. Inherited members are documented on the parent reference page.

### Method index

| Method | Signature |
| --- | --- |
| [move](#method-move) | `public function move(string $sourcePath, string $destinationPath): bool` |
| [copy](#method-copy) | `public function copy(string $sourcePath, string $destinationPath): bool` |
| [delete](#method-delete) | `public function delete(string $path): bool` |
| [rename](#method-rename) | `public function rename(string $sourcePath, string $destinationPath): bool` |
| [fileSize](#method-filesize) | `public function fileSize(string $path): int` |
| [lastModified](#method-lastmodified) | `public function lastModified(string $path): int` |
| [exists](#method-exists) | `public function exists(string $path): bool` |
| [makeDirectory](#method-makedirectory) | `public function makeDirectory(string $path, int $permissions = 0755, bool $recursive = true): bool` |

<a id="method-move"></a>

### `move`

[Source line 13](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/vfs/storage/interfaces/IFileSystemService.php#L13)

```php
public function move(string $sourcePath, string $destinationPath): bool;
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$sourcePath` | `string $sourcePath` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |
| `$destinationPath` | `string $destinationPath` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

<a id="method-copy"></a>

### `copy`

[Source line 15](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/vfs/storage/interfaces/IFileSystemService.php#L15)

```php
public function copy(string $sourcePath, string $destinationPath): bool;
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$sourcePath` | `string $sourcePath` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |
| `$destinationPath` | `string $destinationPath` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

<a id="method-delete"></a>

### `delete`

[Source line 17](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/vfs/storage/interfaces/IFileSystemService.php#L17)

```php
public function delete(string $path): bool;
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$path` | `string $path` | Filesystem or route path as defined by the owning component; no universal path normalization is implied. |


Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

<a id="method-rename"></a>

### `rename`

[Source line 19](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/vfs/storage/interfaces/IFileSystemService.php#L19)

```php
public function rename(string $sourcePath, string $destinationPath): bool;
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$sourcePath` | `string $sourcePath` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |
| `$destinationPath` | `string $destinationPath` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

<a id="method-filesize"></a>

### `fileSize`

[Source line 21](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/vfs/storage/interfaces/IFileSystemService.php#L21)

```php
public function fileSize(string $path): int;
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$path` | `string $path` | Filesystem or route path as defined by the owning component; no universal path normalization is implied. |


Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

<a id="method-lastmodified"></a>

### `lastModified`

[Source line 23](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/vfs/storage/interfaces/IFileSystemService.php#L23)

```php
public function lastModified(string $path): int;
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$path` | `string $path` | Filesystem or route path as defined by the owning component; no universal path normalization is implied. |


Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

<a id="method-exists"></a>

### `exists`

[Source line 25](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/vfs/storage/interfaces/IFileSystemService.php#L25)

```php
public function exists(string $path): bool;
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$path` | `string $path` | Filesystem or route path as defined by the owning component; no universal path normalization is implied. |


Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

<a id="method-makedirectory"></a>

### `makeDirectory`

[Source line 27](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/vfs/storage/interfaces/IFileSystemService.php#L27)

```php
public function makeDirectory(string $path, int $permissions = 0755, bool $recursive = true): bool;
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$path` | `string $path` | Filesystem or route path as defined by the owning component; no universal path normalization is implied. |
| `$permissions` | `int $permissions = 0755` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |
| `$recursive` | `bool $recursive = true` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.
