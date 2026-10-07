# vfs\storage\interfaces\IStorageFacade

[Framework Internals](Framework-Internals) · [Subsystem overview](Internals-Storage) · [Developer guide](Developer-Guide-Storage-and-Caching)

Source: [awt_src/classes/vfs/storage/interfaces/IStorageFacade.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/vfs/storage/interfaces/IStorageFacade.php) · Snapshot `8411f4287706`.

VFS includes package resource lookup, database-backed file metadata, filesystem collaborators, transient pools and persistent PHP-array caches.

## Imports and dependencies

```php
use vfs\storage\StorageEntry;
use vfs\storage\enums\EOwnerType;
```


## IStorageFacade

### Declaration and architectural role

```php
interface IStorageFacade
```


Source description (behavioral corrections are recorded in [Known discrepancies](Documentation-Discrepancies)):

Interface IStorageFacade

Defines the public API for upload and download operations (ISP).
Sits in front of StorageManager and abstracts the full lifecycle
of receiving, registering, and serving files.

### Constants, enum cases, traits and properties

No own constants, enum cases, traits or property declarations. Inherited members are documented on the parent reference page.

### Method index

| Method | Signature |
| --- | --- |
| [upload](#method-upload) | `public function upload( array $file, EOwnerType $ownerType, ?int $ownerId = null, ?string $ownerName = null, ?string $middleware = null ): StorageEntry` |
| [uploadMultiple](#method-uploadmultiple) | `public function uploadMultiple( array $files, EOwnerType $ownerType, ?int $ownerId = null, ?string $ownerName = null, ?string $middleware = null ): array` |
| [download](#method-download) | `public function download(int $id, string $disposition = 'attachment'): void` |
| [normaliseMultiFileArray](#method-normalisemultifilearray) | `public function normaliseMultiFileArray(array $filesEntry): array` |

<a id="method-upload"></a>

### `upload`

[Source line 32](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/vfs/storage/interfaces/IStorageFacade.php#L32)

```php
public function upload(
        array      $file,
        EOwnerType $ownerType,
        ?int       $ownerId   = null,
        ?string    $ownerName = null,
        ?string    $middleware = null
    ): StorageEntry;
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$file` | `array $file` | A single entry from $_FILES (e.g. $_FILES['avatar']). |
| `$ownerType` | `EOwnerType $ownerType` | The owner type to register the file under. |
| `$ownerId` | `?int $ownerId = null` | Optional owner ID to associate with the entry. |
| `$ownerName` | `?string $ownerName = null` | Optional owner name used to resolve the storage path. |
| `$middleware` | `?string $middleware = null` | Optional middleware identifier stored on the entry. |


Upload a single file from an HTTP request.

@param array       $file      A single entry from $_FILES (e.g. $_FILES['avatar']).
@param EOwnerType  $ownerType The owner type to register the file under.
@param int|null    $ownerId   Optional owner ID to associate with the entry.
@param string|null $ownerName Optional owner name used to resolve the storage path.
                              Falls back to the event-dispatched context name when null.
@param string|null $middleware Optional middleware identifier stored on the entry.

@return StorageEntry The persisted entry for the uploaded file.

@throws \InvalidArgumentException if the file array is malformed or the upload failed.
@throws \RuntimeException         if the file cannot be moved or registered.

Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

<a id="method-uploadmultiple"></a>

### `uploadMultiple`

[Source line 58](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/vfs/storage/interfaces/IStorageFacade.php#L58)

```php
public function uploadMultiple(
        array      $files,
        EOwnerType $ownerType,
        ?int       $ownerId   = null,
        ?string    $ownerName = null,
        ?string    $middleware = null
    ): array;
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$files` | `array $files` | Array of individual file arrays. |
| `$ownerType` | `EOwnerType $ownerType` | The owner type to register each file under. |
| `$ownerId` | `?int $ownerId = null` | Optional owner ID shared across all entries. |
| `$ownerName` | `?string $ownerName = null` | Optional owner name shared across all entries. |
| `$middleware` | `?string $middleware = null` | Optional middleware identifier stored on each entry. |


Upload multiple files from an HTTP request.

Accepts the normalised multi-file format produced by
{@see self::normaliseMultiFileArray()} or a plain array of individual
file arrays (each matching the shape of a single $_FILES entry).

@param array       $files     Array of individual file arrays.
@param EOwnerType  $ownerType The owner type to register each file under.
@param int|null    $ownerId   Optional owner ID shared across all entries.
@param string|null $ownerName Optional owner name shared across all entries.
@param string|null $middleware Optional middleware identifier stored on each entry.

@return StorageEntry[] Persisted entries in the same order as $files.

@throws \InvalidArgumentException if any file entry is malformed.
@throws \RuntimeException         if any file cannot be moved or registered.

Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

<a id="method-download"></a>

### `download`

[Source line 77](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/vfs/storage/interfaces/IStorageFacade.php#L77)

```php
public function download(int $id, string $disposition = 'attachment'): void;
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$id` | `int $id` | The StorageEntry ID to download. |
| `$disposition` | `string $disposition = 'attachment'` | 'attachment' (force download) or 'inline' (browser preview). |


Stream a stored file to the client as a download.

Sends the appropriate headers (Content-Type, Content-Disposition,
Content-Length) and outputs the file contents, then terminates.

@param int    $id       The StorageEntry ID to download.
@param string $disposition 'attachment' (force download) or 'inline' (browser preview).

@throws \RuntimeException if the file does not exist on disk.

Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

<a id="method-normalisemultifilearray"></a>

### `normaliseMultiFileArray`

[Source line 106](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/vfs/storage/interfaces/IStorageFacade.php#L106)

```php
public function normaliseMultiFileArray(array $filesEntry): array;
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$filesEntry` | `array $filesEntry` | A raw $_FILES entry for a multi-file input. |


Normalise PHP's awkward multi-upload $_FILES structure into a plain
array of individual file arrays.

PHP turns <input name="files[]" multiple> into a structure where each
key ('name', 'tmp_name', etc.) holds a sub-array indexed by file
position, rather than an array of per-file associative arrays.
This helper inverts that structure.

Example input:
[
  'name'     => ['a.png', 'b.png'],
  'tmp_name' => ['/tmp/php001', '/tmp/php002'],
  'error'    => [0, 0],
  'size'     => [1024, 2048],
  'type'     => ['image/png', 'image/png'],
]

Example output:
[
  ['name' => 'a.png', 'tmp_name' => '/tmp/php001', 'error' => 0, 'size' => 1024, 'type' => 'image/png'],
  ['name' => 'b.png', 'tmp_name' => '/tmp/php002', 'error' => 0, 'size' => 2048, 'type' => 'image/png'],
]

@param array $filesEntry A raw $_FILES entry for a multi-file input.
@return array[]

Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

## Related types

- [vfs\storage\Storage](Internals-Vfs-Storage-Storage)

- [vfs\storage\StorageEntry](Internals-Vfs-Storage-StorageEntry)

- [vfs\storage\enums\EOwnerType](Internals-Vfs-Storage-Enums-EOwnerType)
