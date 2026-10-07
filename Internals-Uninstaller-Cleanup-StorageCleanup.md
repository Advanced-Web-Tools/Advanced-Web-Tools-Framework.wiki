# uninstaller\cleanup\StorageCleanup

[Framework Internals](Framework-Internals) · [Subsystem overview](Internals-Installation) · [Developer guide](Developer-Guide-Package-Lifecycle)

Source: [awt_src/classes/uninstaller/cleanup/StorageCleanup.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/uninstaller/cleanup/StorageCleanup.php) · Snapshot `8411f4287706`.

Uninstallation deletes the package record before attempting each cleanup collaborator. Failures are collected; cleanup continues and can leave partial state.

## Imports and dependencies

```php
use uninstaller\interfaces\IPackageCleanup;
use vfs\storage\enums\EOwnerType;
use vfs\storage\interfaces\IFileSystemService;
use vfs\storage\interfaces\IStorageRepository;
```


## StorageCleanup

### Declaration and architectural role

```php
class StorageCleanup implements IPackageCleanup
```


### Constants, enum cases, traits and properties

Declarations below preserve visibility, type, default and modifiers exactly. A typed property without an initializer remains uninitialized until its constructor or another method assigns it. Mutable fields belong to this instance unless marked `static`; readonly fields can be initialized once. Constructor-promoted properties are also listed below.

| Member | Declaration | Purpose or source contract |
| --- | --- | --- |
| Constructor-promoted | `private readonly IStorageRepository $repository` | Initialized from the constructor argument; default expression is evaluated when the argument is omitted. |
| Constructor-promoted | `private readonly IFileSystemService $fileSystem` | Initialized from the constructor argument; default expression is evaluated when the argument is omitted. |

### Method index

| Method | Signature |
| --- | --- |
| [__construct](#method-__construct) | `public function __construct( private readonly IStorageRepository $repository, private readonly IFileSystemService $fileSystem, )` |
| [clean](#method-clean) | `public function clean(int $id, string $name): array` |

<a id="method-__construct"></a>

### `__construct`

[Source line 12](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/uninstaller/cleanup/StorageCleanup.php#L12)

```php
public function __construct(
        private readonly IStorageRepository $repository,
        private readonly IFileSystemService $fileSystem,
    );
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$repository` | `private readonly IStorageRepository $repository` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |
| `$fileSystem` | `private readonly IFileSystemService $fileSystem` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


Concrete no-op/default hook: this method performs no work. Override it where the lifecycle or extension contract calls for behavior.

<a id="method-clean"></a>

### `clean`

[Source line 17](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/uninstaller/cleanup/StorageCleanup.php#L17)

```php
public function clean(int $id, string $name): array
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$id` | `int $id` | Record or runtime identifier selected by this operation. |
| `$name` | `string $name` | Named key/label selected by this API; its exact scope is shown by the implementation trace. |


Return expressions (including local callbacks): `$errors`.

Explicit exceptions: `\RuntimeException`. The guards in the implementation below show when each is raised; exceptions from collaborators also propagate unless caught.

Failure handling catches `\Throwable`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function clean(int $id, string $name): array
    {
        $errors = [];
        foreach ($this->repository->fetchByOwnerTypeAndOwner(EOwnerType::PACKAGE, $id) as $entry) {
            try {
                $path = $entry->getPath();
                if ($this->fileSystem->exists($path) && !$this->fileSystem->delete($path)) {
                    throw new \RuntimeException("Failed to delete storage file: {$path}");
                }
                // Keep the record on file deletion failure so cleanup can be retried.
                if (!$this->repository->delete($entry)) {
                    throw new \RuntimeException('Failed to purge storage record.');
                }
            } catch (\Throwable $error) {
                $errors[] = 'Storage entry ' . $entry->getId() . ': ' . $error->getMessage();
            }
        }
        return $errors;
    }
```


</details>

## Related types

- [uninstaller\interfaces\IPackageCleanup](Internals-Uninstaller-Interfaces-IPackageCleanup)

- [vfs\storage\enums\EOwnerType](Internals-Vfs-Storage-Enums-EOwnerType)

- [vfs\storage\interfaces\IFileSystemService](Internals-Vfs-Storage-Interfaces-IFileSystemService)

- [vfs\storage\interfaces\IStorageRepository](Internals-Vfs-Storage-Interfaces-IStorageRepository)
