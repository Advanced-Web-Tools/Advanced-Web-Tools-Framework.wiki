# installer\package\PackageStorageTreeGenerator

[Framework Internals](Framework-Internals) · [Subsystem overview](Internals-Installation) · [Developer guide](Developer-Guide-Package-Lifecycle)

Source: [awt_src/classes/installer/package/PackageStorageTreeGenerator.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/installer/package/PackageStorageTreeGenerator.php) · Snapshot `8411f4287706`.

Installation validates archives and manifests, moves files, persists metadata, copies data into storage, invokes an optional hook and emits an event. These operations do not form one atomic transaction.

## Imports and dependencies

```php
use installer\interfaces\package\IPackageStorageTreeGenerator;
use vfs\storage\interfaces\IFileSystemService;
use vfs\storage\interfaces\IStorageRepository;
use vfs\storage\StorageEntry;
use vfs\storage\enums\EOwnerType;
```


## PackageStorageTreeGenerator

### Declaration and architectural role

```php
class PackageStorageTreeGenerator implements IPackageStorageTreeGenerator
```


### Constants, enum cases, traits and properties

Declarations below preserve visibility, type, default and modifiers exactly. A typed property without an initializer remains uninitialized until its constructor or another method assigns it. Mutable fields belong to this instance unless marked `static`; readonly fields can be initialized once. Constructor-promoted properties are also listed below.

| Member | Declaration | Purpose or source contract |
| --- | --- | --- |
| $storageTree | `private array $storageTree;` | Used by `__construct()`, `buildStorageTree()`, `generate()`, `getStorageTree()`, `scanDirectory()`. |
| $entries | `private array $entries;` | Used by `__construct()`, `generate()`, `registerItems()`. |
| Constructor-promoted | `private readonly IFileSystemService $fsService` | Initialized from the constructor argument; default expression is evaluated when the argument is omitted. |
| Constructor-promoted | `private readonly IStorageRepository $repository` | Initialized from the constructor argument; default expression is evaluated when the argument is omitted. |
| Constructor-promoted | `private string $source = ''` | Initialized from the constructor argument; default expression is evaluated when the argument is omitted. |
| Constructor-promoted | `private string $destination = ''` | Initialized from the constructor argument; default expression is evaluated when the argument is omitted. |
| Constructor-promoted | `private string $baseUrl = ''` | Initialized from the constructor argument; default expression is evaluated when the argument is omitted. |
| Constructor-promoted | `private int $packageId = 0` | Initialized from the constructor argument; default expression is evaluated when the argument is omitted. |

### Method index

| Method | Signature |
| --- | --- |
| [__construct](#method-__construct) | `public function __construct( private readonly IFileSystemService $fsService, private readonly IStorageRepository $repository, private string $source = '', private string $destination = '', private string $baseUrl = '', private int $packageId = 0, )` |
| [setSource](#method-setsource) | `public function setSource(string $source): void` |
| [setDestination](#method-setdestination) | `public function setDestination(string $destination): void` |
| [setPackageId](#method-setpackageid) | `public function setPackageId(int $packageId): void` |
| [setBaseUrl](#method-setbaseurl) | `public function setBaseUrl(string $baseUrl): void` |
| [buildStorageTree](#method-buildstoragetree) | `public function buildStorageTree(): IPackageStorageTreeGenerator` |
| [generate](#method-generate) | `public function generate(): IPackageStorageTreeGenerator` |
| [replaceAsset](#method-replaceasset) | `private function replaceAsset(string $source, string $destination): void` |
| [getStorageTree](#method-getstoragetree) | `public function getStorageTree(): array` |
| [registerItems](#method-registeritems) | `public function registerItems(): bool` |
| [scanDirectory](#method-scandirectory) | `private function scanDirectory(string $dir): void` |

<a id="method-__construct"></a>

### `__construct`

[Source line 16](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/installer/package/PackageStorageTreeGenerator.php#L16)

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

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$fsService` | `private readonly IFileSystemService $fsService` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |
| `$repository` | `private readonly IStorageRepository $repository` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |
| `$source` | `private string $source = ''` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |
| `$destination` | `private string $destination = ''` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |
| `$baseUrl` | `private string $baseUrl = ''` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |
| `$packageId` | `private int $packageId = 0` | Installed package ID used for metadata/schema/storage ownership. |


State writes: `$this->storageTree`, `$this->entries`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function __construct(
        private readonly IFileSystemService $fsService,
        private readonly IStorageRepository $repository,
        private string $source = '',
        private string $destination = '',
        private string $baseUrl = '',
        private int $packageId = 0,
    ) {
        $this->storageTree = ['directories' => [], 'files' => []];
        $this->entries = [];
    }
```


</details>

<a id="method-setsource"></a>

### `setSource`

[Source line 31](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/installer/package/PackageStorageTreeGenerator.php#L31)

```php
public function setSource(string $source): void
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$source` | `string $source` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


State writes: `$this->source`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
/**
     * @inheritDoc
     */
    public function setSource(string $source): void
    {
        $this->source = $source;
    }
```


</details>

<a id="method-setdestination"></a>

### `setDestination`

[Source line 39](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/installer/package/PackageStorageTreeGenerator.php#L39)

```php
public function setDestination(string $destination): void
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$destination` | `string $destination` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


State writes: `$this->destination`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
/**
     * @inheritDoc
     */
    public function setDestination(string $destination): void
    {
        $this->destination = $destination;
    }
```


</details>

<a id="method-setpackageid"></a>

### `setPackageId`

[Source line 47](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/installer/package/PackageStorageTreeGenerator.php#L47)

```php
public function setPackageId(int $packageId): void
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$packageId` | `int $packageId` | Installed package ID used for metadata/schema/storage ownership. |


State writes: `$this->packageId`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
/**
     * @inheritDoc
     */
    public function setPackageId(int $packageId): void
    {
        $this->packageId = $packageId;
    }
```


</details>

<a id="method-setbaseurl"></a>

### `setBaseUrl`

[Source line 55](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/installer/package/PackageStorageTreeGenerator.php#L55)

```php
public function setBaseUrl(string $baseUrl): void
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$baseUrl` | `string $baseUrl` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


State writes: `$this->baseUrl`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
/**
     * @inheritDoc
     */
    public function setBaseUrl(string $baseUrl): void
    {
        $this->baseUrl = $baseUrl;
    }
```


</details>

<a id="method-buildstoragetree"></a>

### `buildStorageTree`

[Source line 63](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/installer/package/PackageStorageTreeGenerator.php#L63)

```php
public function buildStorageTree(): IPackageStorageTreeGenerator
```


State writes: `$this->storageTree`.

Return expressions (including local callbacks): `$this`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
/**
     * @inheritDoc
     */
    public function buildStorageTree(): IPackageStorageTreeGenerator
    {
        $this->storageTree = ['directories' => [], 'files' => []];

        if (is_dir($this->source)) {
            $this->scanDirectory($this->source);
        }

        return $this;
    }
```


</details>

<a id="method-generate"></a>

### `generate`

[Source line 77](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/installer/package/PackageStorageTreeGenerator.php#L77)

```php
public function generate(): IPackageStorageTreeGenerator
```


State writes: `$this->entries`, `$this->entries[]`.

Return expressions (including local callbacks): `$this`.

Explicit exceptions: `\RuntimeException`. The guards in the implementation below show when each is raised; exceptions from collaborators also propagate unless caught.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
/**
     * @inheritDoc
     */
    public function generate(): IPackageStorageTreeGenerator
    {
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
    }
```


</details>

<a id="method-replaceasset"></a>

### `replaceAsset`

[Source line 107](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/installer/package/PackageStorageTreeGenerator.php#L107)

```php
private function replaceAsset(string $source, string $destination): void
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$source` | `string $source` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |
| `$destination` | `string $destination` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


Explicit exceptions: `\RuntimeException`. The guards in the implementation below show when each is raised; exceptions from collaborators also propagate unless caught.

External effects include `copy`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
private function replaceAsset(string $source, string $destination): void
    {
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
    }
```


</details>

<a id="method-getstoragetree"></a>

### `getStorageTree`

[Source line 134](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/installer/package/PackageStorageTreeGenerator.php#L134)

```php
public function getStorageTree(): array
```


Return expressions (including local callbacks): `$this->storageTree`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
/**
     * @inheritDoc
     */
    public function getStorageTree(): array
    {
        return $this->storageTree;
    }
```


</details>

<a id="method-registeritems"></a>

### `registerItems`

[Source line 142](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/installer/package/PackageStorageTreeGenerator.php#L142)

```php
public function registerItems(): bool
```


Return expressions (including local callbacks): `true`.

Explicit exceptions: `\RuntimeException`. The guards in the implementation below show when each is raised; exceptions from collaborators also propagate unless caught.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
/**
     * @inheritDoc
     */
    public function registerItems(): bool
    {
        $existing = [];
        foreach ($this->repository->fetchByOwnerTypeAndOwner(EOwnerType::PACKAGE, $this->packageId) as $entry) {
            $existing[$entry->getPath()] = $entry;
        }
        foreach ($this->entries as $entry) {
            $previous = $existing[$entry->getPath()] ?? null;
            if ($previous === null) {
                $this->repository->create($entry);
            } else {
                $entry->id = $previous->id;
                $entry->setModelId($previous->id);
                $changed = false;
                foreach (['name', 'path', 'url', 'size', 'middleware', 'lastModified', 'ownerId', 'ownerType'] as $field) {
                    $before = $previous->$field;
                    $after = $entry->$field;
                    if ($before instanceof EOwnerType) $before = $before->value;
                    if ($after instanceof EOwnerType) $after = $after->value;
                    if ($before !== $after) { $changed = true; break; }
                }
                if ($changed && !$this->repository->update($entry)) throw new \RuntimeException('Failed to update package asset registration.');
            }
        }

        return true;
    }
```


</details>

<a id="method-scandirectory"></a>

### `scanDirectory`

[Source line 170](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/installer/package/PackageStorageTreeGenerator.php#L170)

```php
private function scanDirectory(string $dir): void
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$dir` | `string $dir` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


State writes: `$this->storageTree['directories'][]`, `$this->storageTree['files'][]`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
private function scanDirectory(string $dir): void
    {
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
    }
```


</details>

## Related types

- [installer\interfaces\package\IPackageStorageTreeGenerator](Internals-Installer-Interfaces-Package-IPackageStorageTreeGenerator)

- [vfs\storage\FileName](Internals-Vfs-Storage-FileName)

- [vfs\storage\Storage](Internals-Vfs-Storage-Storage)

- [vfs\storage\StorageEntry](Internals-Vfs-Storage-StorageEntry)

- [vfs\storage\enums\EOwnerType](Internals-Vfs-Storage-Enums-EOwnerType)

- [vfs\storage\interfaces\IFileSystemService](Internals-Vfs-Storage-Interfaces-IFileSystemService)

- [vfs\storage\interfaces\IStorageRepository](Internals-Vfs-Storage-Interfaces-IStorageRepository)
