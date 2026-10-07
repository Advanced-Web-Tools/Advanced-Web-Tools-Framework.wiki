# package\manifest\service\ManifestService

[Framework Internals](Framework-Internals) · [Subsystem overview](Internals-Packages) · [Developer guide](Developer-Guide-Package-Lifecycle)

Source: [awt_src/classes/package/manifest/service/ManifestService.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/package/manifest/service/ManifestService.php) · Snapshot `8411f4287706`.

Package metadata is persisted in awt_package. Manifest readers validate input and package services build installed models; startup executes enabled nonzero-type packages.

## Imports and dependencies

```php
use package\dependency\Dependency;
use package\manifest\reader\interfaces\IManifestReader;
use package\manifest\service\interface\IManifestService;
use package\model\Package;
```


## ManifestService

### Declaration and architectural role

```php
class ManifestService implements IManifestService
```


### Constants, enum cases, traits and properties

Declarations below preserve visibility, type, default and modifiers exactly. A typed property without an initializer remains uninitialized until its constructor or another method assigns it. Mutable fields belong to this instance unless marked `static`; readonly fields can be initialized once. Constructor-promoted properties are also listed below.

| Member | Declaration | Purpose or source contract |
| --- | --- | --- |
| Constructor-promoted | `private readonly IManifestReader $reader` | Initialized from the constructor argument; default expression is evaluated when the argument is omitted. |

### Method index

| Method | Signature |
| --- | --- |
| [__construct](#method-__construct) | `public function __construct( private readonly IManifestReader $reader )` |
| [buildPackage](#method-buildpackage) | `public function buildPackage(): Package` |
| [buildDependencies](#method-builddependencies) | `private function buildDependencies(array $data, Package $package): Package` |
| [buildDependency](#method-builddependency) | `public function buildDependency(array $data): Dependency` |

<a id="method-__construct"></a>

### `__construct`

[Source line 12](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/package/manifest/service/ManifestService.php#L12)

```php
public function __construct(
        private readonly IManifestReader $reader
    );
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$reader` | `private readonly IManifestReader $reader` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


Concrete no-op/default hook: this method performs no work. Override it where the lifecycle or extension contract calls for behavior.

<a id="method-buildpackage"></a>

### `buildPackage`

[Source line 18](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/package/manifest/service/ManifestService.php#L18)

```php
public function buildPackage(): Package
```


Return expressions (including local callbacks): `$this->buildDependencies($deps, $package)`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function buildPackage(): Package
    {
        $manifest = $this->reader->getManifest();
        $deps = $manifest['dependencies'] ?? [];

        if( !is_array($deps))
            $deps = [];

        unset($manifest['dependencies']);

        $package = new Package();

        $package->setDependencies($deps);
        $package->fromArray($manifest);

        return $this->buildDependencies($deps, $package);
    }
```


</details>

<a id="method-builddependencies"></a>

### `buildDependencies`

[Source line 36](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/package/manifest/service/ManifestService.php#L36)

```php
private function buildDependencies(array $data, Package $package): Package
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$data` | `array $data` | Input data array or payload; see allowed fields and validation guards below. |
| `$package` | `Package $package` | Package identifier or InstalledPackage metadata as indicated by the declared type. |


Return expressions (including local callbacks): `$package`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
private function buildDependencies(array $data, Package $package): Package
    {
        foreach ($data as $dep) {
            $package->dependenciesCollection->add($this->buildDependency($dep));
        }
        return $package;
    }
```


</details>

<a id="method-builddependency"></a>

### `buildDependency`

[Source line 44](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/package/manifest/service/ManifestService.php#L44)

```php
public function buildDependency(array $data): Dependency
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$data` | `array $data` | Input data array or payload; see allowed fields and validation guards below. |


Return expressions (including local callbacks): `Dependency::fromArray($data)`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function buildDependency(array $data): Dependency
    {
        return Dependency::fromArray($data);
    }
```


</details>

## Related types

- [package\dependency\Dependency](Internals-Package-Dependency-Dependency)

- [package\manifest\reader\interfaces\IManifestReader](Internals-Package-Manifest-Reader-Interfaces-IManifestReader)

- [package\manifest\service\interface\IManifestService](Internals-Package-Manifest-Service-Interface-IManifestService)

- [package\model\Package](Internals-Package-Model-Package)
