# package\model\service\PackageService

[Framework Internals](Framework-Internals) · [Subsystem overview](Internals-Packages) · [Developer guide](Developer-Guide-Package-Lifecycle)

Source: [awt_src/classes/package/model/service/PackageService.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/package/model/service/PackageService.php) · Snapshot `8411f4287706`.

Package metadata is persisted in awt_package. Manifest readers validate input and package services build installed models; startup executes enabled nonzero-type packages.

## Imports and dependencies

```php
use package\model\InstalledPackage;
use package\model\repository\interfaces\IPackageRepository;
use package\model\service\interface\IPackageService;
```


## PackageService

### Declaration and architectural role

```php
class PackageService implements IPackageService
```


### Constants, enum cases, traits and properties

Declarations below preserve visibility, type, default and modifiers exactly. A typed property without an initializer remains uninitialized until its constructor or another method assigns it. Mutable fields belong to this instance unless marked `static`; readonly fields can be initialized once. Constructor-promoted properties are also listed below.

| Member | Declaration | Purpose or source contract |
| --- | --- | --- |
| Constructor-promoted | `private readonly IPackageRepository $repository` | Initialized from the constructor argument; default expression is evaluated when the argument is omitted. |

### Method index

| Method | Signature |
| --- | --- |
| [__construct](#method-__construct) | `public function __construct( private readonly IPackageRepository $repository )` |
| [getActive](#method-getactive) | `public function getActive(): array` |
| [getDisabled](#method-getdisabled) | `public function getDisabled(): array` |
| [getInstalled](#method-getinstalled) | `public function getInstalled(): array` |
| [getPackage](#method-getpackage) | `public function getPackage(string $name): ?InstalledPackage` |
| [getPackageById](#method-getpackagebyid) | `public function getPackageById(int $id): ?InstalledPackage` |
| [enablePackage](#method-enablepackage) | `public function enablePackage(int $id): void` |
| [disablePackage](#method-disablepackage) | `public function disablePackage(int $id): void` |
| [setStatus](#method-setstatus) | `private function setStatus(int $id, bool $status): void` |
| [mapPackages](#method-mappackages) | `private function mapPackages(array $data): array` |
| [mapPackage](#method-mappackage) | `private function mapPackage(array $data): InstalledPackage` |

<a id="method-__construct"></a>

### `__construct`

[Source line 11](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/package/model/service/PackageService.php#L11)

```php
public function __construct(
        private readonly IPackageRepository $repository
    );
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$repository` | `private readonly IPackageRepository $repository` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


Concrete no-op/default hook: this method performs no work. Override it where the lifecycle or extension contract calls for behavior.

<a id="method-getactive"></a>

### `getActive`

[Source line 16](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/package/model/service/PackageService.php#L16)

```php
public function getActive(): array
```


Return expressions (including local callbacks): `$this->mapPackages($res)`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function getActive(): array
    {
        $res = $this->repository->getActive();
        return $this->mapPackages($res);
    }
```


</details>

<a id="method-getdisabled"></a>

### `getDisabled`

[Source line 22](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/package/model/service/PackageService.php#L22)

```php
public function getDisabled(): array
```


Return expressions (including local callbacks): `$this->mapPackages($res)`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function getDisabled(): array
    {
        $res = $this->repository->getDisabled();
        return $this->mapPackages($res);
    }
```


</details>

<a id="method-getinstalled"></a>

### `getInstalled`

[Source line 29](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/package/model/service/PackageService.php#L29)

```php
public function getInstalled(): array
```


Return expressions (including local callbacks): `$this->mapPackages($res)`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function getInstalled(): array
    {
        $res = $this->repository->getAll();
        return $this->mapPackages($res);
    }
```


</details>

<a id="method-getpackage"></a>

### `getPackage`

[Source line 35](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/package/model/service/PackageService.php#L35)

```php
public function getPackage(string $name): ?InstalledPackage
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$name` | `string $name` | Named key/label selected by this API; its exact scope is shown by the implementation trace. |


Return expressions (including local callbacks): `null`; `$this->mapPackage($res)`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function getPackage(string $name): ?InstalledPackage
    {
        $res = $this->repository->getPackage($name);

        if (!$res) return null;

        return $this->mapPackage($res);
    }
```


</details>

<a id="method-getpackagebyid"></a>

### `getPackageById`

[Source line 44](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/package/model/service/PackageService.php#L44)

```php
public function getPackageById(int $id): ?InstalledPackage
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$id` | `int $id` | Record or runtime identifier selected by this operation. |


Return expressions (including local callbacks): `$data === null ? null : $this->mapPackage($data)`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function getPackageById(int $id): ?InstalledPackage
    {
        $data = $this->repository->getPackageById($id);
        return $data === null ? null : $this->mapPackage($data);
    }
```


</details>

<a id="method-enablepackage"></a>

### `enablePackage`

[Source line 50](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/package/model/service/PackageService.php#L50)

```php
public function enablePackage(int $id): void
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$id` | `int $id` | Record or runtime identifier selected by this operation. |


Delegates to `setStatus()`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function enablePackage(int $id): void { $this->setStatus($id, true); }
```


</details>

<a id="method-disablepackage"></a>

### `disablePackage`

[Source line 51](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/package/model/service/PackageService.php#L51)

```php
public function disablePackage(int $id): void
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$id` | `int $id` | Record or runtime identifier selected by this operation. |


Delegates to `setStatus()`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function disablePackage(int $id): void { $this->setStatus($id, false); }
```


</details>

<a id="method-setstatus"></a>

### `setStatus`

[Source line 53](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/package/model/service/PackageService.php#L53)

```php
private function setStatus(int $id, bool $status): void
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$id` | `int $id` | Record or runtime identifier selected by this operation. |
| `$status` | `bool $status` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


Explicit exceptions: `\OutOfBoundsException`, `\RuntimeException`. The guards in the implementation below show when each is raised; exceptions from collaborators also propagate unless caught.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
private function setStatus(int $id, bool $status): void
    {
        $package = $this->repository->getPackageById($id);
        if ($package === null) {
            throw new \OutOfBoundsException("Package with ID {$id} not found.");
        }
        if ((bool) $package['status'] === $status) return;
        if (!$this->repository->setStatus($id, $status)) {
            throw new \RuntimeException('Failed to persist package status.');
        }
    }
```


</details>

<a id="method-mappackages"></a>

### `mapPackages`

[Source line 65](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/package/model/service/PackageService.php#L65)

```php
private function mapPackages(array $data): array
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$data` | `array $data` | Input data array or payload; see allowed fields and validation guards below. |


Return expressions (including local callbacks): `array_map(fn($item) => $this->mapPackage($item), $data)`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
private function mapPackages(array $data): array
    {
        return array_map(fn($item) => $this->mapPackage($item), $data);
    }
```


</details>

<a id="method-mappackage"></a>

### `mapPackage`

[Source line 70](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/package/model/service/PackageService.php#L70)

```php
private function mapPackage(array $data): InstalledPackage
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$data` | `array $data` | Input data array or payload; see allowed fields and validation guards below. |


Return expressions (including local callbacks): `$package`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
private function mapPackage(array $data): InstalledPackage
    {
        $package = new InstalledPackage();
        $data['dependencies'] = $data['dependencies'] ?? [];
        if ($this->repository instanceof \database\DatabaseManager) {
            $package->useConnectionFrom($this->repository);
        }
        $package->hydrateRow($data, 'awt_package', 'id');
        $package->createDependencyCollection();
        return $package;
    }
```


</details>

## Related types

- [database\DatabaseManager](Internals-Database-DatabaseManager)

- [package\model\InstalledPackage](Internals-Package-Model-InstalledPackage)

- [package\model\repository\interfaces\IPackageRepository](Internals-Package-Model-Repository-Interfaces-IPackageRepository)

- [package\model\service\interface\IPackageService](Internals-Package-Model-Service-Interface-IPackageService)
