# cli\commands\PackageManager\Install

[Framework Internals](Framework-Internals) · [Subsystem overview](Internals-CLI) · [Developer guide](Developer-Guide-Configuration-and-CLI)

Source: [awt_src/classes/cli/commands/PackageManager/Install.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/cli/commands/PackageManager/Install.php) · Snapshot `8411f4287706`.

The CLI registers command objects and executes one command, then returns to a readline loop. Help and clear have special handling in the loop.

## Imports and dependencies

```php
use installer\package\Extractor;
use installer\package\PackageInstaller;
use installer\package\PackageMover;
use installer\package\PackageStorageTreeGenerator;
use JsonException;
use package\manifest\exceptions\ManifestReaderException;
use package\model\repository\PackageRepository;
use vfs\storage\services\LocalFileSystemService;
use vfs\storage\StorageRepository;
use vfs\transient\TransientStorageEntry;
use ZipArchive;
```


## Install

### Declaration and architectural role

```php
readonly class Install
```


### Constants, enum cases, traits and properties

Declarations below preserve visibility, type, default and modifiers exactly. A typed property without an initializer remains uninitialized until its constructor or another method assigns it. Mutable fields belong to this instance unless marked `static`; readonly fields can be initialized once. Constructor-promoted properties are also listed below.

| Member | Declaration | Purpose or source contract |
| --- | --- | --- |
| Constructor-promoted | `private string $packagePath` | Initialized from the constructor argument; default expression is evaluated when the argument is omitted. |

### Method index

| Method | Signature |
| --- | --- |
| [__construct](#method-__construct) | `public function __construct( private string $packagePath )` |
| [install](#method-install) | `public function install(): void` |

<a id="method-__construct"></a>

### `__construct`

[Source line 19](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/cli/commands/PackageManager/Install.php#L19)

```php
public function __construct(
        private string $packagePath
    );
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$packagePath` | `private string $packagePath` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


Concrete no-op/default hook: this method performs no work. Override it where the lifecycle or extension contract calls for behavior.

<a id="method-install"></a>

### `install`

[Source line 28](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/cli/commands/PackageManager/Install.php#L28)

```php
public function install(): void
```


@throws ManifestReaderException
@throws JsonException

Computes or delegates the operation shown below; no explicit receiver property assignment or throw occurs in this method.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
/**
     * @throws ManifestReaderException
     * @throws JsonException
     */
    public function install(): void
    {
        $temp = TEMP . 'installer';

        $entry = new TransientStorageEntry("target", $this->packagePath);
        $extractor = new Extractor(new ZipArchive(), $entry, $temp);
        $mover = new PackageMover($temp, PACKAGES);
        $treeGenerator = new PackageStorageTreeGenerator(
            new LocalFileSystemService(),
            new StorageRepository()
        );

        $repo = new PackageRepository();

        $packageInstaller = new PackageInstaller(
            $extractor,
            $mover,
            $treeGenerator,
            $repo
        );

        $packageInstaller->install();
    }
```


</details>

## Related types

- [installer\package\Extractor](Internals-Installer-Package-Extractor)

- [installer\package\PackageInstaller](Internals-Installer-Package-PackageInstaller)

- [installer\package\PackageMover](Internals-Installer-Package-PackageMover)

- [installer\package\PackageStorageTreeGenerator](Internals-Installer-Package-PackageStorageTreeGenerator)

- [package\manifest\exceptions\ManifestReaderException](Internals-Package-Manifest-Exceptions-ManifestReaderException)

- [package\model\repository\PackageRepository](Internals-Package-Model-Repository-PackageRepository)

- [vfs\storage\Storage](Internals-Vfs-Storage-Storage)

- [vfs\storage\StorageRepository](Internals-Vfs-Storage-StorageRepository)

- [vfs\storage\services\LocalFileSystemService](Internals-Vfs-Storage-Services-LocalFileSystemService)

- [vfs\transient\TransientStorage](Internals-Vfs-Transient-TransientStorage)

- [vfs\transient\TransientStorageEntry](Internals-Vfs-Transient-TransientStorageEntry)
