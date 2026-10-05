# `installer\package\PackageStorageTreeGenerator`

[Core index](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Reference) · [Installation guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Modules)

## Purpose

Builds package data storage entries, moves data into public storage, and registers metadata.

## How it works

The active CLI path uses installer/package classes and installer/interfaces/package contracts. Extraction and verification precede movement, database registration, data registration, and hooks. Installation spans filesystem and database operations; it is not one atomic cross-system transaction.

## Declaration and source

Source: [awt_src/classes/installer/package/PackageStorageTreeGenerator.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/awt_src/classes/installer/package/PackageStorageTreeGenerator.php) (declaration near line 11).

```php
class PackageStorageTreeGenerator implements IPackageStorageTreeGenerator
```

Related contracts and collaborators (including the parent reference where available):

- [`installer\interfaces\package\IPackageStorageTreeGenerator`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Installer-Interfaces-Package-IPackageStorageTreeGenerator)
- [`vfs\storage\StorageEntry`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Vfs-Storage-StorageEntry)
- [`vfs\storage\enums\EOwnerType`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Vfs-Storage-Enums-EOwnerType)
- [`vfs\storage\interfaces\IFileSystemService`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Vfs-Storage-Interfaces-IFileSystemService)
- [`vfs\storage\interfaces\IStorageRepository`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Vfs-Storage-Interfaces-IStorageRepository)

## Properties, constants, and enum cases

These are members declared in this file. Inherited members are documented on the parent reference. A typed property without a declaration default is uninitialized until assigned; constructor/setup assignments may initialize it. Private/protected members are implementation details.

### `$storageTree`

```php
private array $storageTree;
```

Used by `__construct()`, `buildStorageTree()`, `generate()`, `getStorageTree()`, `scanDirectory()`. These operations describe how the state is initialized, read, or changed.

### `$entries`

```php
private array $entries;
```

Used by `__construct()`, `generate()`, `registerItems()`. These operations describe how the state is initialized, read, or changed.

### `$fsService`

```php
private readonly IFileSystemService $fsService;
```

Constructor-promoted property: initialized from the corresponding constructor argument. A default on that argument applies when omitted.

Used by `generate()`, `replaceAsset()`. These operations describe how the state is initialized, read, or changed.

### `$repository`

```php
private readonly IStorageRepository $repository;
```

Constructor-promoted property: initialized from the corresponding constructor argument. A default on that argument applies when omitted.

Used by `registerItems()`. These operations describe how the state is initialized, read, or changed.

### `$source`

```php
private string $source = '';
```

Declared default: `''`.

Constructor-promoted property: initialized from the corresponding constructor argument. A default on that argument applies when omitted.

Used by `setSource()`, `buildStorageTree()`, `generate()`, `scanDirectory()`. These operations describe how the state is initialized, read, or changed.

### `$destination`

```php
private string $destination = '';
```

Declared default: `''`.

Constructor-promoted property: initialized from the corresponding constructor argument. A default on that argument applies when omitted.

Used by `setDestination()`, `generate()`. These operations describe how the state is initialized, read, or changed.

### `$baseUrl`

```php
private string $baseUrl = '';
```

Declared default: `''`.

Constructor-promoted property: initialized from the corresponding constructor argument. A default on that argument applies when omitted.

Used by `setBaseUrl()`, `generate()`. These operations describe how the state is initialized, read, or changed.

### `$packageId`

```php
private int $packageId = 0;
```

Declared default: `0`.

Constructor-promoted property: initialized from the corresponding constructor argument. A default on that argument applies when omitted.

Used by `setPackageId()`, `generate()`. These operations describe how the state is initialized, read, or changed.

## Methods

Signatures are copied from PHP declarations, including visibility, parameter types/defaults, and return types. Prose describes local behavior; expandable implementation blocks preserve exact conditions. Some older PHPDoc describes historical behavior—use the shown implementation and feature guide when they differ.

### `__construct()`

Initializes the instance and its dependencies. Constructor-promoted parameters also initialize the properties documented above.

```php
public function __construct(
        private readonly IFileSystemService $fsService,
        private readonly IStorageRepository $repository,
        private string $source = '',
        private string $destination = '',
        private string $baseUrl = '',
        private int $packageId = 0,
    )
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `private readonly IFileSystemService $fsService` | See signature for accepted type and optional default. |
| `private readonly IStorageRepository $repository` | See signature for accepted type and optional default. |
| `private string $source = ''` | See signature for accepted type and optional default. |
| `private string $destination = ''` | See signature for accepted type and optional default. |
| `private string $baseUrl = ''` | See signature for accepted type and optional default. |
| `private int $packageId = 0` | See signature for accepted type and optional default. |

Return contract: no explicit PHP return type.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->storageTree = ['directories' => [], 'files' => []];
        $this->entries = [];
```

</details>

### `setSource()`

Runs the setSource operation. Updates `$this->source`.

```php
public function setSource(string $source): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $source` | See signature for accepted type and optional default. |

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->source = $source;
```

</details>

### `setDestination()`

Runs the setDestination operation. Updates `$this->destination`.

```php
public function setDestination(string $destination): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $destination` | See signature for accepted type and optional default. |

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->destination = $destination;
```

</details>

### `setPackageId()`

Runs the setPackageId operation. Updates `$this->packageId`.

```php
public function setPackageId(int $packageId): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `int $packageId` | See signature for accepted type and optional default. |

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->packageId = $packageId;
```

</details>

### `setBaseUrl()`

Runs the setBaseUrl operation. Updates `$this->baseUrl`.

```php
public function setBaseUrl(string $baseUrl): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $baseUrl` | See signature for accepted type and optional default. |

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->baseUrl = $baseUrl;
```

</details>

### `buildStorageTree()`

Runs the buildStorageTree operation. Updates `$this->storageTree`. Uses `scanDirectory()`. Returns this instance for chaining on the successful path.

```php
public function buildStorageTree(): IPackageStorageTreeGenerator
```

Return contract: `IPackageStorageTreeGenerator`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->storageTree = ['directories' => [], 'files' => []];

        if (is_dir($this->source)) {
            $this->scanDirectory($this->source);
        }

        return $this;
```

</details>

### `generate()`

Runs the generate operation. Updates `$this->entries`, `$this->entries[]`. Uses `replaceAsset()`. Returns this instance for chaining on the successful path.

```php
public function generate(): IPackageStorageTreeGenerator
```

Return contract: `IPackageStorageTreeGenerator`.

Direct exception construction: `\RuntimeException`. Calls to collaborators can also propagate exceptions.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->entries = [];
        if (!$this->fsService->makeDirectory($this->destination)) throw new \RuntimeException('Could not create package storage directory.');

        foreach ($this->storageTree['directories'] as $dir) {
            if (!$this->fsService->makeDirectory($this->destination . DIRECTORY_SEPARATOR . $dir)) throw new \RuntimeException('Could not create package asset directory.');
        }

        foreach ($this->storageTree['files'] as $relPath) {
            $srcPath  = $this->source . DIRECTORY_SEPARATOR . $relPath;
            $destPath = $this->destination . DIRECTORY_SEPARATOR . $relPath;

            $this->replaceAsset($srcPath, $destPath);

            $entry = new StorageEntry();
            $entry->setName(basename($relPath))
                  ->setPath($destPath)
                  ->setUrl($this->baseUrl . '/' . str_replace(DIRECTORY_SEPARATOR, '/', $relPath))
                  ->setSize($this->fsService->fileSize($destPath))
                  ->setLastModified($this->fsService->lastModified($destPath))
                  ->setOwnerType(EOwnerType::PACKAGE)
                  ->setOwnerId($this->packageId);

            $this->entries[] = $entry;
        }

        return $this;
```

</details>

### `replaceAsset()`

Runs the replaceAsset operation.

```php
private function replaceAsset(string $source, string $destination): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $source` | See signature for accepted type and optional default. |
| `string $destination` | See signature for accepted type and optional default. |

Return contract: `void`.

Direct exception construction: `\RuntimeException`. Calls to collaborators can also propagate exceptions.

Direct effects visible in this implementation: filesystem writes/moves/deletes.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$staged = \vfs\storage\FileName::unique(dirname($destination), $destination);
        if (!$this->fsService->copy($source, $staged)) throw new \RuntimeException("Could not copy package asset: {$source}");
        $backup = null;
        try {
            if ($this->fsService->exists($destination)) {
                $backup = \vfs\storage\FileName::unique(dirname($destination), $destination);
                if (!$this->fsService->move($destination, $backup)) throw new \RuntimeException("Could not back up package asset: {$destination}");
            }
            if (!$this->fsService->move($staged, $destination)) {
                if ($backup !== null && !$this->fsService->move($backup, $destination)) {
                    throw new \RuntimeException("Could not restore package asset; backup remains at {$backup}");
                }
                throw new \RuntimeException("Could not replace package asset: {$destination}");
            }
            if ($backup !== null && !$this->fsService->delete($backup)) throw new \RuntimeException("Could not clean up package asset backup: {$backup}");
        } finally {
            if ($this->fsService->exists($staged) && !$this->fsService->delete($staged)) {
                throw new \RuntimeException("Could not clean up staged package asset: {$staged}");
            }
        }
```

</details>

### `getStorageTree()`

Returns `$this->storageTree`.

```php
public function getStorageTree(): array
```

Return contract: `array`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->storageTree;
```

</details>

### `registerItems()`

Runs the registerItems operation.

```php
public function registerItems(): bool
```

Return contract: `bool`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
foreach ($this->entries as $entry) {
            $this->repository->create($entry);
        }

        return true;
```

</details>

### `scanDirectory()`

Runs the scanDirectory operation. Updates `$this->storageTree['directories'][]`, `$this->storageTree['files'][]`. Uses `scanDirectory()`.

```php
private function scanDirectory(string $dir): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $dir` | See signature for accepted type and optional default. |

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$scan = scandir($dir);
        unset($scan[0], $scan[1]);

        foreach ($scan as $item) {
            $fullPath = $dir . DIRECTORY_SEPARATOR . $item;
            $relPath  = substr($fullPath, strlen($this->source) + 1);

            if (is_dir($fullPath)) {
                $this->storageTree['directories'][] = $relPath;
                $this->scanDirectory($fullPath);
            } else {
                $this->storageTree['files'][] = $relPath;
            }
        }
```

</details>

## Example

The framework bootstrap supplies constants/autoloading. Variables such as $controller, $dispatcher, $db, and paths below represent dependencies already initialized by the caller.

```php
namespace installer\package;

use installer\interfaces\package\IPackageStorageTreeGenerator;
use vfs\storage\interfaces\IFileSystemService;
use vfs\storage\interfaces\IStorageRepository;
use vfs\storage\StorageEntry;
use vfs\storage\enums\EOwnerType;

// The caller supplies an initialized PackageStorageTreeGenerator implementation/instance.
function inspectPackageStorageTreeGenerator(\installer\package\PackageStorageTreeGenerator $component): mixed
{
    return $component->getStorageTree();
}
```

For a complete feature workflow, see [Installation guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Modules).
