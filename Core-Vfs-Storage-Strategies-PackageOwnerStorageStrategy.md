# `vfs\storage\strategies\PackageOwnerStorageStrategy`

[Core index](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Reference) · [Virtual filesystem guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Storage-And-Resources)

## Purpose

Places package-owned files under the configured package storage root and coordinates metadata updates.

## How it works

Separate internal resource lookup, public HTTP asset access, persistent storage metadata, cache pools, and transient files. Resolving a physical resource internally does not make it publicly accessible. Storage middleware runs before delivery.

## Declaration and source

Source: [awt_src/classes/vfs/storage/strategies/PackageOwnerStorageStrategy.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/awt_src/classes/vfs/storage/strategies/PackageOwnerStorageStrategy.php) (declaration near line 18).

```php
class PackageOwnerStorageStrategy implements IOwnerStorageStrategy
```

Related contracts and collaborators (including the parent reference where available):

- [`database\DatabaseManager`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Database-DatabaseManager)
- [`vfs\storage\StorageEntry`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Vfs-Storage-StorageEntry)
- [`vfs\storage\enums\EOwnerType`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Vfs-Storage-Enums-EOwnerType)
- [`vfs\storage\interfaces\IFileSystemService`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Vfs-Storage-Interfaces-IFileSystemService)
- [`vfs\storage\interfaces\IOwnerStorageStrategy`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Vfs-Storage-Interfaces-IOwnerStorageStrategy)
- [`vfs\storage\interfaces\IStorageRepository`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Vfs-Storage-Interfaces-IStorageRepository)

## Properties, constants, and enum cases

These are members declared in this file. Inherited members are documented on the parent reference. A typed property without a declaration default is uninitialized until assigned; constructor/setup assignments may initialize it. Private/protected members are implementation details.

### `PACKAGES_DIR`

```php
private const PACKAGES_DIR = 'packages';
```

Declared value: `'packages'`.

### `$fileSystem`

```php
private readonly IFileSystemService $fileSystem;
```

Constructor-promoted property: initialized from the corresponding constructor argument. A default on that argument applies when omitted.

Used by `register()`. These operations describe how the state is initialized, read, or changed.

### `$repository`

```php
private readonly IStorageRepository $repository;
```

Constructor-promoted property: initialized from the corresponding constructor argument. A default on that argument applies when omitted.

Used by `register()`. These operations describe how the state is initialized, read, or changed.

### `$storageBasePath`

```php
private readonly string             $storageBasePath;
```

Constructor-promoted property: initialized from the corresponding constructor argument. A default on that argument applies when omitted.

Used by `register()`. These operations describe how the state is initialized, read, or changed.

## Methods

Signatures are copied from PHP declarations, including visibility, parameter types/defaults, and return types. Prose describes local behavior; expandable implementation blocks preserve exact conditions. Some older PHPDoc describes historical behavior—use the shown implementation and feature guide when they differ.

### `__construct()`

There is no additional constructor body. Any constructor-promoted parameters initialize their corresponding properties.

```php
public function __construct(
        private readonly IFileSystemService $fileSystem,
        private readonly IStorageRepository $repository,
        private readonly string             $storageBasePath
    )
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `private readonly IFileSystemService $fileSystem` | See signature for accepted type and optional default. |
| `private readonly IStorageRepository $repository` | See signature for accepted type and optional default. |
| `private readonly string $storageBasePath` | See signature for accepted type and optional default. |

Return contract: no explicit PHP return type.

### `supports()`

Returns `EOwnerType::PACKAGE`.

```php
public function supports(): EOwnerType
```

Return contract: `EOwnerType`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return EOwnerType::PACKAGE;
```

</details>

### `register()`

Runs the register operation.

```php
public function register(StorageEntry $entry, string $ownerName): bool
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `StorageEntry $entry` | See signature for accepted type and optional default. |
| `string $ownerName` | See signature for accepted type and optional default. |

Return contract: `bool`.

Direct exception construction: `\InvalidArgumentException`, `\OutOfBoundsException`, `\RuntimeException`. Calls to collaborators can also propagate exceptions.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
if ($ownerName === '' || $ownerName === '.' || $ownerName === '..' || preg_match('/[\\\\\/\x00]/', $ownerName)) {
            throw new \InvalidArgumentException('Owner name must be a single directory name.');
        }
        if ($entry->getOwnerId() === null) {
            $rows = (new DatabaseManager())->table('awt_package')->select(['id'])->where(['name' => $ownerName])->get(1);
            if ($rows === []) throw new \OutOfBoundsException("Package not found: {$ownerName}");
            $entry->setOwnerId($rows[0]['id']);
        }
        $directory = rtrim($this->storageBasePath, DIRECTORY_SEPARATOR) . DIRECTORY_SEPARATOR
            . self::PACKAGES_DIR . DIRECTORY_SEPARATOR . $ownerName;
        if (!$this->fileSystem->makeDirectory($directory)) throw new \RuntimeException("Could not create directory: {$directory}");
        $oldPath = $entry->getPath();
        $oldUrl = $entry->url;
        $destination = \vfs\storage\FileName::unique($directory, $oldPath);
        if (!$this->fileSystem->move($oldPath, $destination)) throw new \RuntimeException('Could not move storage file.');
        try {
            $entry->setPath($destination)->setSize($this->fileSystem->fileSize($destination))
                ->setLastModified($this->fileSystem->lastModified($destination));
            $created = $this->repository->create($entry);
            if ($created->id === null) throw new \RuntimeException('Failed to register storage entry.');
            return true;
        } catch (\Throwable $e) {
            if (!$this->fileSystem->move($destination, $oldPath)) {
                throw new \RuntimeException("Could not restore failed registration; file remains at {$destination}.", previous: $e);
            }
            $entry->setPath($oldPath);
            $entry->url = $oldUrl;
            throw $e;
        }
```

</details>

## Example

The framework bootstrap supplies constants/autoloading. Variables such as $controller, $dispatcher, $db, and paths below represent dependencies already initialized by the caller.

```php
namespace vfs\storage\strategies;

use database\DatabaseManager;
use vfs\storage\interfaces\IFileSystemService;
use vfs\storage\interfaces\IOwnerStorageStrategy;
use vfs\storage\interfaces\IStorageRepository;
use vfs\storage\enums\EOwnerType;
use vfs\storage\StorageEntry;

// Integration helper: caller supplies the initialized component and inputs.
function usePackageOwnerStorageStrategy(\vfs\storage\strategies\PackageOwnerStorageStrategy $component): void
{
    $component->supports();
}
```

For a complete feature workflow, see [Virtual filesystem guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Storage-And-Resources).
