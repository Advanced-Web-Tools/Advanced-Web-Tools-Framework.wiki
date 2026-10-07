# package\manifest\service\interface\IManifestService

[Framework Internals](Framework-Internals) · [Subsystem overview](Internals-Packages) · [Developer guide](Developer-Guide-Package-Lifecycle)

Source: [awt_src/classes/package/manifest/service/interface/IManifestService.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/package/manifest/service/interface/IManifestService.php) · Snapshot `8411f4287706`.

Package metadata is persisted in awt_package. Manifest readers validate input and package services build installed models; startup executes enabled nonzero-type packages.

## Imports and dependencies

```php
use package\dependency\Dependency;
use package\manifest\reader\interfaces\IManifestReader;
use package\model\Package;
```


## IManifestService

### Declaration and architectural role

```php
interface IManifestService
```


### Constants, enum cases, traits and properties

Declarations below preserve visibility, type, default and modifiers exactly. A typed property without an initializer remains uninitialized until its constructor or another method assigns it. Mutable fields belong to this instance unless marked `static`; readonly fields can be initialized once. Constructor-promoted properties are also listed below.

| Member | Declaration | Purpose or source contract |
| --- | --- | --- |
| Constructor-promoted | `public function __construct(IManifestReader $reader)` | Initialized from the constructor argument; default expression is evaluated when the argument is omitted. |

### Method index

| Method | Signature |
| --- | --- |
| [__construct](#method-__construct) | `public function __construct(IManifestReader $reader)` |
| [buildPackage](#method-buildpackage) | `public function buildPackage(): Package` |
| [buildDependency](#method-builddependency) | `public function buildDependency(array $data): Dependency` |

<a id="method-__construct"></a>

### `__construct`

[Source line 9](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/package/manifest/service/interface/IManifestService.php#L9)

```php
public function __construct(IManifestReader $reader);
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$reader` | `IManifestReader $reader` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

<a id="method-buildpackage"></a>

### `buildPackage`

[Source line 10](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/package/manifest/service/interface/IManifestService.php#L10)

```php
public function buildPackage(): Package;
```


Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

<a id="method-builddependency"></a>

### `buildDependency`

[Source line 11](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/package/manifest/service/interface/IManifestService.php#L11)

```php
public function buildDependency(array $data): Dependency;
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$data` | `array $data` | Input data array or payload; see allowed fields and validation guards below. |


Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

## Related types

- [package\dependency\Dependency](Internals-Package-Dependency-Dependency)

- [package\manifest\reader\interfaces\IManifestReader](Internals-Package-Manifest-Reader-Interfaces-IManifestReader)

- [package\model\Package](Internals-Package-Model-Package)
