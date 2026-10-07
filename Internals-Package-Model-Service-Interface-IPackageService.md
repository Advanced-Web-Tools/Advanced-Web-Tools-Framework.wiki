# package\model\service\interface\IPackageService

[Framework Internals](Framework-Internals) · [Subsystem overview](Internals-Packages) · [Developer guide](Developer-Guide-Package-Lifecycle)

Source: [awt_src/classes/package/model/service/interface/IPackageService.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/package/model/service/interface/IPackageService.php) · Snapshot `8411f4287706`.

Package metadata is persisted in awt_package. Manifest readers validate input and package services build installed models; startup executes enabled nonzero-type packages.

## Imports and dependencies

```php
use package\model\InstalledPackage;
use package\model\repository\interfaces\IPackageRepository;
```


## IPackageService

### Declaration and architectural role

```php
interface IPackageService
```


### Constants, enum cases, traits and properties

Declarations below preserve visibility, type, default and modifiers exactly. A typed property without an initializer remains uninitialized until its constructor or another method assigns it. Mutable fields belong to this instance unless marked `static`; readonly fields can be initialized once. Constructor-promoted properties are also listed below.

| Member | Declaration | Purpose or source contract |
| --- | --- | --- |

### Method index

| Method | Signature |
| --- | --- |
| [__construct](#method-__construct) | `public function __construct( IPackageRepository $repository )` |
| [getActive](#method-getactive) | `public function getActive(): array` |
| [getDisabled](#method-getdisabled) | `public function getDisabled(): array` |
| [getInstalled](#method-getinstalled) | `public function getInstalled(): array` |
| [getPackageById](#method-getpackagebyid) | `public function getPackageById(int $id): ?InstalledPackage` |
| [enablePackage](#method-enablepackage) | `public function enablePackage(int $id): void` |
| [disablePackage](#method-disablepackage) | `public function disablePackage(int $id): void` |
| [getPackage](#method-getpackage) | `public function getPackage(string $name): ?InstalledPackage` |

<a id="method-__construct"></a>

### `__construct`

[Source line 10](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/package/model/service/interface/IPackageService.php#L10)

```php
public function __construct(
        IPackageRepository $repository
    );
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$repository` | `IPackageRepository $repository` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

<a id="method-getactive"></a>

### `getActive`

[Source line 14](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/package/model/service/interface/IPackageService.php#L14)

```php
public function getActive(): array;
```


Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

<a id="method-getdisabled"></a>

### `getDisabled`

[Source line 16](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/package/model/service/interface/IPackageService.php#L16)

```php
public function getDisabled(): array;
```


Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

<a id="method-getinstalled"></a>

### `getInstalled`

[Source line 18](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/package/model/service/interface/IPackageService.php#L18)

```php
public function getInstalled(): array;
```


Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

<a id="method-getpackagebyid"></a>

### `getPackageById`

[Source line 20](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/package/model/service/interface/IPackageService.php#L20)

```php
public function getPackageById(int $id): ?InstalledPackage;
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$id` | `int $id` | Record or runtime identifier selected by this operation. |


Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

<a id="method-enablepackage"></a>

### `enablePackage`

[Source line 22](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/package/model/service/interface/IPackageService.php#L22)

```php
public function enablePackage(int $id): void;
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$id` | `int $id` | Record or runtime identifier selected by this operation. |


Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

<a id="method-disablepackage"></a>

### `disablePackage`

[Source line 24](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/package/model/service/interface/IPackageService.php#L24)

```php
public function disablePackage(int $id): void;
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$id` | `int $id` | Record or runtime identifier selected by this operation. |


Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

<a id="method-getpackage"></a>

### `getPackage`

[Source line 26](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/package/model/service/interface/IPackageService.php#L26)

```php
public function getPackage(string $name): ?InstalledPackage;
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$name` | `string $name` | Named key/label selected by this API; its exact scope is shown by the implementation trace. |


Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

## Related types

- [package\model\InstalledPackage](Internals-Package-Model-InstalledPackage)

- [package\model\repository\interfaces\IPackageRepository](Internals-Package-Model-Repository-Interfaces-IPackageRepository)
