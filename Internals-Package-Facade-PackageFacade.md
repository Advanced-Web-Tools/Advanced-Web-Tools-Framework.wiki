# package\facade\PackageFacade

[Framework Internals](Framework-Internals) · [Subsystem overview](Internals-Packages) · [Developer guide](Developer-Guide-Package-Lifecycle)

Source: [awt_src/classes/package/facade/PackageFacade.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/package/facade/PackageFacade.php) · Snapshot `8411f4287706`.

Package metadata is persisted in awt_package. Manifest readers validate input and package services build installed models; startup executes enabled nonzero-type packages.

## Imports and dependencies

```php
use package\model\InstalledPackage;
use package\model\repository\interfaces\IPackageRepository;
use package\model\repository\PackageRepository;
use package\model\service\interface\IPackageService;
use package\model\service\PackageService;
```


## PackageFacade

### Declaration and architectural role

```php
class PackageFacade
```


Source description (behavioral corrections are recorded in [Known discrepancies](Documentation-Discrepancies)):

PackageFacade

Handles installed package database operations.

### Constants, enum cases, traits and properties

Declarations below preserve visibility, type, default and modifiers exactly. A typed property without an initializer remains uninitialized until its constructor or another method assigns it. Mutable fields belong to this instance unless marked `static`; readonly fields can be initialized once. Constructor-promoted properties are also listed below.

| Member | Declaration | Purpose or source contract |
| --- | --- | --- |
| $repository | `private IPackageRepository $repository;` | Used by `__construct()`, `getRepository()`. |
| $service | `private IPackageService $service;` | Used by `__construct()`, `getService()`, `getPackage()`, `getPackageById()`, `getInstalled()`, `enablePackage()`, `disablePackage()`, `getActive()`, `getDisabled()`. |
| Constructor-promoted | `public function __construct(?IPackageRepository $repository = null)` | Initialized from the constructor argument; default expression is evaluated when the argument is omitted. |

### Method index

| Method | Signature |
| --- | --- |
| [__construct](#method-__construct) | `public function __construct(?IPackageRepository $repository = null)` |
| [getService](#method-getservice) | `public function getService(): IPackageService` |
| [getRepository](#method-getrepository) | `public function getRepository(): IPackageRepository` |
| [getPackage](#method-getpackage) | `public function getPackage(string $name): ?InstalledPackage` |
| [getPackageById](#method-getpackagebyid) | `public function getPackageById(int $id): InstalledPackage` |
| [getInstalled](#method-getinstalled) | `public function getInstalled(): array` |
| [enablePackage](#method-enablepackage) | `public function enablePackage(int $id): void` |
| [disablePackage](#method-disablepackage) | `public function disablePackage(int $id): void` |
| [removePackage](#method-removepackage) | `public function removePackage(int $id, bool $purge = false): void` |
| [getActive](#method-getactive) | `public function getActive(): array` |
| [getDisabled](#method-getdisabled) | `public function getDisabled(): array` |

<a id="method-__construct"></a>

### `__construct`

[Source line 22](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/package/facade/PackageFacade.php#L22)

```php
public function __construct(?IPackageRepository $repository = null)
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$repository` | `?IPackageRepository $repository = null` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


State writes: `$this->repository`, `$this->service`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function __construct(?IPackageRepository $repository = null)
    {
        $this->repository = $repository ?? new PackageRepository();
        $this->service = new PackageService($this->repository);
    }
```


</details>

<a id="method-getservice"></a>

### `getService`

[Source line 28](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/package/facade/PackageFacade.php#L28)

```php
public function getService(): IPackageService
```


Return expressions (including local callbacks): `$this->service`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function getService(): IPackageService
    {
        return $this->service;
    }
```


</details>

<a id="method-getrepository"></a>

### `getRepository`

[Source line 33](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/package/facade/PackageFacade.php#L33)

```php
public function getRepository(): IPackageRepository
```


Return expressions (including local callbacks): `$this->repository`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function getRepository(): IPackageRepository
    {
        return $this->repository;
    }
```


</details>

<a id="method-getpackage"></a>

### `getPackage`

[Source line 38](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/package/facade/PackageFacade.php#L38)

```php
public function getPackage(string $name): ?InstalledPackage
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$name` | `string $name` | Named key/label selected by this API; its exact scope is shown by the implementation trace. |


Return expressions (including local callbacks): `$this->service->getPackage($name)`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function getPackage(string $name): ?InstalledPackage
    {
        return $this->service->getPackage($name);
    }
```


</details>

<a id="method-getpackagebyid"></a>

### `getPackageById`

[Source line 43](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/package/facade/PackageFacade.php#L43)

```php
public function getPackageById(int $id): InstalledPackage
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$id` | `int $id` | Record or runtime identifier selected by this operation. |


Return expressions (including local callbacks): `$this->service->getPackageById($id) ?? throw new \OutOfBoundsException("Package with ID {$id} not found.")`.

Explicit exceptions: `\OutOfBoundsException`. The guards in the implementation below show when each is raised; exceptions from collaborators also propagate unless caught.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function getPackageById(int $id): InstalledPackage
    {
        return $this->service->getPackageById($id) ?? throw new \OutOfBoundsException("Package with ID {$id} not found.");
    }
```


</details>

<a id="method-getinstalled"></a>

### `getInstalled`

[Source line 48](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/package/facade/PackageFacade.php#L48)

```php
public function getInstalled(): array
```


Return expressions (including local callbacks): `$this->service->getInstalled()`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function getInstalled(): array { return $this->service->getInstalled(); }
```


</details>

<a id="method-enablepackage"></a>

### `enablePackage`

[Source line 49](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/package/facade/PackageFacade.php#L49)

```php
public function enablePackage(int $id): void
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$id` | `int $id` | Record or runtime identifier selected by this operation. |


Computes or delegates the operation shown below; no explicit receiver property assignment or throw occurs in this method.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function enablePackage(int $id): void { $this->service->enablePackage($id); }
```


</details>

<a id="method-disablepackage"></a>

### `disablePackage`

[Source line 50](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/package/facade/PackageFacade.php#L50)

```php
public function disablePackage(int $id): void
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$id` | `int $id` | Record or runtime identifier selected by this operation. |


Computes or delegates the operation shown below; no explicit receiver property assignment or throw occurs in this method.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function disablePackage(int $id): void { $this->service->disablePackage($id); }
```


</details>

<a id="method-removepackage"></a>

### `removePackage`

[Source line 53](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/package/facade/PackageFacade.php#L53)

```php
public function removePackage(int $id, bool $purge = false): void
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$id` | `int $id` | Record or runtime identifier selected by this operation. |
| `$purge` | `bool $purge = false` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


Remove code and resource records; purge also removes owned storage and tables.

Explicit exceptions: `\RuntimeException`. The guards in the implementation below show when each is raised; exceptions from collaborators also propagate unless caught.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
/** Remove code and resource records; purge also removes owned storage and tables. */
    public function removePackage(int $id, bool $purge = false): void
    {
        $steps = $purge ? null : [
            new \uninstaller\cleanup\PackageFilesCleanup(PACKAGES),
            new \uninstaller\cleanup\ResourceCleanup(PACKAGES),
        ];
        $uninstaller = new \uninstaller\PackageUninstaller($steps, $this);
        if (!$uninstaller->uninstall($id)) {
            throw new \RuntimeException(implode("\n", $uninstaller->getErrors()));
        }
    }
```


</details>

<a id="method-getactive"></a>

### `getActive`

[Source line 65](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/package/facade/PackageFacade.php#L65)

```php
public function getActive(): array
```


Return expressions (including local callbacks): `$this->service->getActive()`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function getActive(): array
    {
        return $this->service->getActive();
    }
```


</details>

<a id="method-getdisabled"></a>

### `getDisabled`

[Source line 70](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/package/facade/PackageFacade.php#L70)

```php
public function getDisabled(): array
```


Return expressions (including local callbacks): `$this->service->getDisabled()`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function getDisabled(): array
    {
        return $this->service->getDisabled();
    }
```


</details>

## Related types

- [package\model\InstalledPackage](Internals-Package-Model-InstalledPackage)

- [package\model\repository\PackageRepository](Internals-Package-Model-Repository-PackageRepository)

- [package\model\repository\interfaces\IPackageRepository](Internals-Package-Model-Repository-Interfaces-IPackageRepository)

- [package\model\service\PackageService](Internals-Package-Model-Service-PackageService)

- [package\model\service\interface\IPackageService](Internals-Package-Model-Service-Interface-IPackageService)

- [uninstaller\PackageUninstaller](Internals-Uninstaller-PackageUninstaller)

- [uninstaller\cleanup\PackageFilesCleanup](Internals-Uninstaller-Cleanup-PackageFilesCleanup)

- [uninstaller\cleanup\ResourceCleanup](Internals-Uninstaller-Cleanup-ResourceCleanup)
