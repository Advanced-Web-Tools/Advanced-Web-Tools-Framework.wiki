# `vfs\storage\Storage`

[Core index](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Reference) · [Virtual filesystem guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Storage-And-Resources)

## Purpose

Self-wiring upload/download facade over filesystem operations and database-backed storage metadata.

## How it works

Separate internal resource lookup, public HTTP asset access, persistent storage metadata, cache pools, and transient files. Resolving a physical resource internally does not make it publicly accessible. Storage middleware runs before delivery.

## Declaration and source

Source: [awt_src/classes/vfs/storage/Storage.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/awt_src/classes/vfs/storage/Storage.php) (declaration near line 26).

```php
class Storage implements IStorageFacade
```

Related contracts and collaborators (including the parent reference where available):

- [`vfs\storage\enums\EOwnerType`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Vfs-Storage-Enums-EOwnerType)
- [`vfs\storage\interfaces\IFileSystemService`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Vfs-Storage-Interfaces-IFileSystemService)
- [`vfs\storage\interfaces\IStorageFacade`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Vfs-Storage-Interfaces-IStorageFacade)
- [`vfs\storage\interfaces\IStorageManager`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Vfs-Storage-Interfaces-IStorageManager)
- [`vfs\storage\services\LocalFileSystemService`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Vfs-Storage-Services-LocalFileSystemService)
- [`vfs\storage\strategies\PackageOwnerStorageStrategy`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Vfs-Storage-Strategies-PackageOwnerStorageStrategy)

## Properties, constants, and enum cases

These are members declared in this file. Inherited members are documented on the parent reference. A typed property without a declaration default is uninitialized until assigned; constructor/setup assignments may initialize it. Private/protected members are implementation details.

### `STAGING_DIR`

```php
private const STAGING_DIR = 'staging' . DIRECTORY_SEPARATOR;
```

Declared value: `'staging' . DIRECTORY_SEPARATOR`.

### `$manager`

```php
private IStorageManager   $manager;
```

Used by `__construct()`, `upload()`, `download()`. These operations describe how the state is initialized, read, or changed.

### `$fileSystem`

```php
private IFileSystemService $fileSystem;
```

Used by `__construct()`, `upload()`, `download()`, `buildDefaultManager()`, `stageUploadedFile()`, `buildEntry()`, `sendDownloadHeaders()`. These operations describe how the state is initialized, read, or changed.

### `$basePath`

```php
private readonly string $basePath    = DATA . 'storage' . DIRECTORY_SEPARATOR . 'public' . DIRECTORY_SEPARATOR;
```

Declared default: `DATA . 'storage' . DIRECTORY_SEPARATOR . 'public' . DIRECTORY_SEPARATOR`.

Constructor-promoted property: initialized from the corresponding constructor argument. A default on that argument applies when omitted.

Used by `buildDefaultManager()`, `stageUploadedFile()`. These operations describe how the state is initialized, read, or changed.

## Methods

Signatures are copied from PHP declarations, including visibility, parameter types/defaults, and return types. Prose describes local behavior; expandable implementation blocks preserve exact conditions. Some older PHPDoc describes historical behavior—use the shown implementation and feature guide when they differ.

### `__construct()`

Initializes the instance and its dependencies. Constructor-promoted parameters also initialize the properties documented above.

```php
public function __construct(
        private readonly string $basePath    = DATA . 'storage' . DIRECTORY_SEPARATOR . 'public' . DIRECTORY_SEPARATOR,
        ?IStorageManager        $manager     = null,
        ?IFileSystemService     $fileSystem  = null
    )
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `private readonly string $basePath = DATA . 'storage' . DIRECTORY_SEPARATOR . 'public' . DIRECTORY_SEPARATOR` | Absolute path to the storage root. |
| `?IStorageManager $manager = null` | Override for testing / custom implementations. |
| `?IFileSystemService $fileSystem = null` | Override for testing / custom implementations. |

Return contract: no explicit PHP return type.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->fileSystem = $fileSystem ?? new LocalFileSystemService();
        $this->manager    = $manager    ?? $this->buildDefaultManager();
```

</details>

### `upload()`

Runs the upload operation. Uses `assertValidFileArray()`, `stageUploadedFile()`, `buildEntry()`.

```php
public function upload(
        array      $file,
        EOwnerType $ownerType,
        ?int       $ownerId    = null,
        ?string    $ownerName  = null,
        ?string    $middleware = null
    ): StorageEntry
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `array $file` | See signature for accepted type and optional default. |
| `EOwnerType $ownerType` | See signature for accepted type and optional default. |
| `?int $ownerId = null` | See signature for accepted type and optional default. |
| `?string $ownerName = null` | See signature for accepted type and optional default. |
| `?string $middleware = null` | See signature for accepted type and optional default. |

Return contract: `StorageEntry`.

Direct exception construction: `\RuntimeException`. Calls to collaborators can also propagate exceptions.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->assertValidFileArray($file);

        $stagingPath = $this->stageUploadedFile($file);

        try {
            $entry = $this->buildEntry($file['name'], $stagingPath, $ownerType, $ownerId, $middleware);
            if (!$this->manager->registerLocal($entry, $ownerName)) throw new \RuntimeException('Failed to register uploaded file.');
            return $entry;
        } catch (\Throwable $e) {
            if ($this->fileSystem->exists($stagingPath) && !$this->fileSystem->delete($stagingPath)) {
                throw new \RuntimeException("Could not clean up staged upload: {$stagingPath}", previous: $e);
            }
            throw $e;
        }
```

</details>

### `uploadMultiple()`

Runs the uploadMultiple operation. Uses `upload()`.

```php
public function uploadMultiple(
        array      $files,
        EOwnerType $ownerType,
        ?int       $ownerId    = null,
        ?string    $ownerName  = null,
        ?string    $middleware = null
    ): array
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `array $files` | See signature for accepted type and optional default. |
| `EOwnerType $ownerType` | See signature for accepted type and optional default. |
| `?int $ownerId = null` | See signature for accepted type and optional default. |
| `?string $ownerName = null` | See signature for accepted type and optional default. |
| `?string $middleware = null` | See signature for accepted type and optional default. |

Return contract: `array`.

Direct exception construction: `\RuntimeException`. Calls to collaborators can also propagate exceptions.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$entries = [];

        foreach ($files as $index => $file) {
            try {
                $entries[] = $this->upload($file, $ownerType, $ownerId, $ownerName, $middleware);
            } catch (\Throwable $e) {
                $name = is_array($file) && is_string($file['name'] ?? null) ? $file['name'] : 'unknown';
                throw new \RuntimeException(
                    "Failed to upload file at index {$index} ('{$name}'): " . $e->getMessage(),
                    previous: $e
                );
            }
        }

        return $entries;
```

</details>

### `download()`

Runs the download operation. Uses `sendDownloadHeaders()`.

```php
public function download(int $id, string $disposition = 'attachment'): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `int $id` | See signature for accepted type and optional default. |
| `string $disposition = 'attachment'` | See signature for accepted type and optional default. |

Return contract: `void`.

Direct exception construction: `\RuntimeException`. Calls to collaborators can also propagate exceptions.

Direct effects visible in this implementation: output, process termination.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$entry = $this->manager->get($id);
        StorageAccess::authorize($entry);
        $path  = $entry->getPath();

        if (!$this->fileSystem->exists($path)) {
            throw new \RuntimeException(
                "File not found on disk for storage entry {$id}: {$path}"
            );
        }

        $this->sendDownloadHeaders($entry, $disposition);

        readfile($path);
        exit;
```

</details>

### `normaliseMultiFileArray()`

Runs the normaliseMultiFileArray operation.

```php
public function normaliseMultiFileArray(array $filesEntry): array
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `array $filesEntry` | See signature for accepted type and optional default. |

Return contract: `array`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$keys   = ['name', 'tmp_name', 'error', 'size', 'type'];
        $count  = count($filesEntry['name'] ?? []);
        $result = [];

        for ($i = 0; $i < $count; $i++) {
            $single = [];
            foreach ($keys as $key) {
                $single[$key] = $filesEntry[$key][$i] ?? null;
            }
            $result[] = $single;
        }

        return $result;
```

</details>

### `buildDefaultManager()`

Build the default StorageManager with all known strategies pre-registered. Adding a new EOwnerType strategy only requires registering it here (OCP).

```php
private function buildDefaultManager(): StorageManager
```

Return contract: `StorageManager`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$repository = new StorageRepository();

        $strategies = [
            new PackageOwnerStorageStrategy($this->fileSystem, $repository, $this->basePath),
            // Register additional strategies here as new EOwnerTypes are introduced:
            // new UserOwnerStorageStrategy($this->fileSystem, $repository, $this->basePath),
            // new SystemOwnerStorageStrategy($this->fileSystem, $repository, $this->basePath),
        ];

        return new StorageManager($repository, $this->fileSystem, $strategies);
```

</details>

### `assertValidFileArray()`

Runs the assertValidFileArray operation.

```php
private function assertValidFileArray(array $file): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `array $file` | See signature for accepted type and optional default. |

Return contract: `void`.

Direct exception construction: `\InvalidArgumentException`. Calls to collaborators can also propagate exceptions.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
foreach (['name', 'tmp_name', 'error', 'size'] as $key) {
            if (!array_key_exists($key, $file)) {
                throw new \InvalidArgumentException("Missing key '{$key}' in file array.");
            }
        }

        if ($file['error'] !== UPLOAD_ERR_OK) {
            throw new \InvalidArgumentException(
                "Upload failed for '{$file['name']}' with PHP error code {$file['error']}."
            );
        }

        if (empty($file['tmp_name']) || !is_uploaded_file($file['tmp_name'])) {
            throw new \InvalidArgumentException(
                "Invalid or missing temp file for '{$file['name']}'."
            );
        }
```

</details>

### `stageUploadedFile()`

Move the uploaded temp file to staging and return its new path.

```php
private function stageUploadedFile(array $file): string
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `array $file` | See signature for accepted type and optional default. |

Return contract: `string`.

Direct exception construction: `\RuntimeException`. Calls to collaborators can also propagate exceptions.

Direct effects visible in this implementation: filesystem writes/moves/deletes.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$stagingDir = rtrim($this->basePath, DIRECTORY_SEPARATOR) . DIRECTORY_SEPARATOR . self::STAGING_DIR;

        if (!$this->fileSystem->makeDirectory($stagingDir)) throw new \RuntimeException('Could not create upload staging directory.');

        $destination = FileName::unique($stagingDir, $file['name']);

        if (!move_uploaded_file($file['tmp_name'], $destination)) {
            throw new \RuntimeException(
                "Could not move uploaded file '{$file['name']}' to staging directory."
            );
        }

        return $destination;
```

</details>

### `buildEntry()`

Runs the buildEntry operation.

```php
private function buildEntry(
        string     $originalName,
        string     $stagedPath,
        EOwnerType $ownerType,
        ?int       $ownerId,
        ?string    $middleware
    ): StorageEntry
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $originalName` | See signature for accepted type and optional default. |
| `string $stagedPath` | See signature for accepted type and optional default. |
| `EOwnerType $ownerType` | See signature for accepted type and optional default. |
| `?int $ownerId` | See signature for accepted type and optional default. |
| `?string $middleware` | See signature for accepted type and optional default. |

Return contract: `StorageEntry`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$entry = new StorageEntry();

        $entry->setName($originalName)
            ->setPath($stagedPath)
            ->setSize($this->fileSystem->fileSize($stagedPath))
            ->setLastModified($this->fileSystem->lastModified($stagedPath))
            ->setOwnerType($ownerType)
            ->setOwnerId($ownerId)
            ->setMiddleware($middleware);

        return $entry;
```

</details>

### `sendDownloadHeaders()`

Runs the sendDownloadHeaders operation.

```php
private function sendDownloadHeaders(StorageEntry $entry, string $disposition): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `StorageEntry $entry` | See signature for accepted type and optional default. |
| `string $disposition` | See signature for accepted type and optional default. |

Return contract: `void`.

Direct effects visible in this implementation: HTTP headers/status.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
if (!in_array($disposition, ['attachment', 'inline'], true)) {
            $disposition = 'attachment';
        }

        header('Content-Type: application/octet-stream');
        header('Content-Disposition: ' . $disposition . '; filename="' . addcslashes(str_replace(["\r", "\n"], '', basename($entry->getName())), '"\\') . '"');
        header('Content-Length: ' . $this->fileSystem->fileSize($entry->getPath()));
        header('Cache-Control: no-cache, must-revalidate');
        header('Pragma: no-cache');
```

</details>

## Example

The framework bootstrap supplies constants/autoloading. Variables such as $controller, $dispatcher, $db, and paths below represent dependencies already initialized by the caller.

```php
namespace vfs\storage;

use vfs\storage\enums\EOwnerType;
use vfs\storage\interfaces\IFileSystemService;
use vfs\storage\interfaces\IStorageFacade;
use vfs\storage\interfaces\IStorageManager;
use vfs\storage\services\LocalFileSystemService;
use vfs\storage\strategies\PackageOwnerStorageStrategy;

// Integration helper: caller supplies the initialized component and inputs.
function useStorage(\vfs\storage\Storage $component, array      $file, EOwnerType $ownerType, ?int       $ownerId    = null, ?string    $ownerName  = null, ?string    $middleware = null): void
{
    $component->upload($file, $ownerType, $ownerId, $ownerName, $middleware);
}
```

For a complete feature workflow, see [Virtual filesystem guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Storage-And-Resources).
