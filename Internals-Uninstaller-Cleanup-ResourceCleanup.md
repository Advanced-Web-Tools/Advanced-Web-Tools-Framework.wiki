# uninstaller\cleanup\ResourceCleanup

[Framework Internals](Framework-Internals) · [Subsystem overview](Internals-Installation) · [Developer guide](Developer-Guide-Package-Lifecycle)

Source: [awt_src/classes/uninstaller/cleanup/ResourceCleanup.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/uninstaller/cleanup/ResourceCleanup.php) · Snapshot `8411f4287706`.

Uninstallation deletes the package record before attempting each cleanup collaborator. Failures are collected; cleanup continues and can leave partial state.

## Imports and dependencies

```php
use uninstaller\interfaces\IPackageCleanup;
use vfs\resource\ResourceCache;
```


## ResourceCleanup

### Declaration and architectural role

```php
class ResourceCleanup implements IPackageCleanup
```


### Constants, enum cases, traits and properties

Declarations below preserve visibility, type, default and modifiers exactly. A typed property without an initializer remains uninitialized until its constructor or another method assigns it. Mutable fields belong to this instance unless marked `static`; readonly fields can be initialized once. Constructor-promoted properties are also listed below.

| Member | Declaration | Purpose or source contract |
| --- | --- | --- |
| Constructor-promoted | `public function __construct(private readonly string $packageRoot)` | Initialized from the constructor argument; default expression is evaluated when the argument is omitted. |

### Method index

| Method | Signature |
| --- | --- |
| [__construct](#method-__construct) | `public function __construct(private readonly string $packageRoot)` |
| [clean](#method-clean) | `public function clean(int $id, string $name): array` |

<a id="method-__construct"></a>

### `__construct`

[Source line 10](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/uninstaller/cleanup/ResourceCleanup.php#L10)

```php
public function __construct(private readonly string $packageRoot);
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$packageRoot` | `private readonly string $packageRoot` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


Concrete no-op/default hook: this method performs no work. Override it where the lifecycle or extension contract calls for behavior.

<a id="method-clean"></a>

### `clean`

[Source line 12](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/uninstaller/cleanup/ResourceCleanup.php#L12)

```php
public function clean(int $id, string $name): array
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$id` | `int $id` | Record or runtime identifier selected by this operation. |
| `$name` | `string $name` | Named key/label selected by this API; its exact scope is shown by the implementation trace. |


Return expressions (including local callbacks): `ResourceCache::delete($name, $this->packageRoot) ? [] : ["Failed to delete resource entries for {$name}."]`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function clean(int $id, string $name): array
    {
        return ResourceCache::delete($name, $this->packageRoot)
            ? [] : ["Failed to delete resource entries for {$name}."];
    }
```


</details>

## Related types

- [uninstaller\interfaces\IPackageCleanup](Internals-Uninstaller-Interfaces-IPackageCleanup)

- [vfs\resource\Resource](Internals-Vfs-Resource-Resource)

- [vfs\resource\ResourceCache](Internals-Vfs-Resource-ResourceCache)
