# package\facade\PackageManifestFacade

[Framework Internals](Framework-Internals) · [Subsystem overview](Internals-Packages) · [Developer guide](Developer-Guide-Package-Lifecycle)

Source: [awt_src/classes/package/facade/PackageManifestFacade.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/package/facade/PackageManifestFacade.php) · Snapshot `8411f4287706`.

Package metadata is persisted in awt_package. Manifest readers validate input and package services build installed models; startup executes enabled nonzero-type packages.

## Imports and dependencies

```php
use package\manifest\exceptions\ManifestReaderException;
use package\manifest\reader\interfaces\IManifestReader;
use package\manifest\reader\ManifestReader;
use package\manifest\service\interface\IManifestService;
use package\manifest\service\ManifestService;
use package\model\Package;
```


## PackageManifestFacade

### Declaration and architectural role

```php
class PackageManifestFacade
```


### Constants, enum cases, traits and properties

Declarations below preserve visibility, type, default and modifiers exactly. A typed property without an initializer remains uninitialized until its constructor or another method assigns it. Mutable fields belong to this instance unless marked `static`; readonly fields can be initialized once. Constructor-promoted properties are also listed below.

| Member | Declaration | Purpose or source contract |
| --- | --- | --- |
| $service | `private IManifestService $service;` | Used by `__construct()`, `getPackage()`, `getService()`. |
| $reader | `private IManifestReader $reader;` | Used by `__construct()`, `getReader()`. |
| Constructor-promoted | `public function __construct(string $package)` | Initialized from the constructor argument; default expression is evaluated when the argument is omitted. |

### Method index

| Method | Signature |
| --- | --- |
| [__construct](#method-__construct) | `public function __construct(string $package)` |
| [getPackage](#method-getpackage) | `public function getPackage(): Package` |
| [getReader](#method-getreader) | `public function getReader(): IManifestReader` |
| [getService](#method-getservice) | `public function getService(): IManifestService` |

<a id="method-__construct"></a>

### `__construct`

[Source line 21](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/package/facade/PackageManifestFacade.php#L21)

```php
public function __construct(string $package)
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$package` | `string $package` | Package identifier or InstalledPackage metadata as indicated by the declared type. |


@throws ManifestReaderException

State writes: `$this->reader`, `$this->service`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
/**
     * @throws ManifestReaderException
     */
    public function __construct(string $package)
    {
        $this->reader = new ManifestReader($package);
        $this->service = new ManifestService($this->reader);
    }
```


</details>

<a id="method-getpackage"></a>

### `getPackage`

[Source line 27](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/package/facade/PackageManifestFacade.php#L27)

```php
public function getPackage(): Package
```


Return expressions (including local callbacks): `$this->service->buildPackage()`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function getPackage(): Package
    {
        return $this->service->buildPackage();
    }
```


</details>

<a id="method-getreader"></a>

### `getReader`

[Source line 32](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/package/facade/PackageManifestFacade.php#L32)

```php
public function getReader(): IManifestReader
```


Return expressions (including local callbacks): `$this->reader`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function getReader(): IManifestReader
    {
        return $this->reader;
    }
```


</details>

<a id="method-getservice"></a>

### `getService`

[Source line 37](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/package/facade/PackageManifestFacade.php#L37)

```php
public function getService(): IManifestService
```


Return expressions (including local callbacks): `$this->service`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function getService(): IManifestService
    {
        return $this->service;
    }
```


</details>

## Related types

- [package\manifest\exceptions\ManifestReaderException](Internals-Package-Manifest-Exceptions-ManifestReaderException)

- [package\manifest\reader\ManifestReader](Internals-Package-Manifest-Reader-ManifestReader)

- [package\manifest\reader\interfaces\IManifestReader](Internals-Package-Manifest-Reader-Interfaces-IManifestReader)

- [package\manifest\service\ManifestService](Internals-Package-Manifest-Service-ManifestService)

- [package\manifest\service\interface\IManifestService](Internals-Package-Manifest-Service-Interface-IManifestService)

- [package\model\Package](Internals-Package-Model-Package)
