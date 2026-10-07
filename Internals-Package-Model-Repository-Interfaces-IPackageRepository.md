# package\model\repository\interfaces\IPackageRepository

[Framework Internals](Framework-Internals) · [Subsystem overview](Internals-Packages) · [Developer guide](Developer-Guide-Package-Lifecycle)

Source: [awt_src/classes/package/model/repository/interfaces/IPackageRepository.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/package/model/repository/interfaces/IPackageRepository.php) · Snapshot `8411f4287706`.

Package metadata is persisted in awt_package. Manifest readers validate input and package services build installed models; startup executes enabled nonzero-type packages.

## IPackageRepository

### Declaration and architectural role

```php
interface IPackageRepository
```


### Constants, enum cases, traits and properties

No own constants, enum cases, traits or property declarations. Inherited members are documented on the parent reference page.

### Method index

| Method | Signature |
| --- | --- |
| [getActive](#method-getactive) | `public function getActive(): array` |
| [getDisabled](#method-getdisabled) | `public function getDisabled(): array` |
| [getAll](#method-getall) | `public function getAll(): array` |
| [getPackage](#method-getpackage) | `public function getPackage(string $name): ?array` |
| [getPackageById](#method-getpackagebyid) | `public function getPackageById(int $id): ?array` |
| [setStatus](#method-setstatus) | `public function setStatus(int $id, bool $status): bool` |
| [updatePackage](#method-updatepackage) | `public function updatePackage(int $id, array $data): bool` |
| [newPackage](#method-newpackage) | `public function newPackage(array $data): ?int` |

<a id="method-getactive"></a>

### `getActive`

[Source line 8](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/package/model/repository/interfaces/IPackageRepository.php#L8)

```php
public function getActive(): array;
```


Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

<a id="method-getdisabled"></a>

### `getDisabled`

[Source line 10](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/package/model/repository/interfaces/IPackageRepository.php#L10)

```php
public function getDisabled(): array;
```


Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

<a id="method-getall"></a>

### `getAll`

[Source line 12](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/package/model/repository/interfaces/IPackageRepository.php#L12)

```php
public function getAll(): array;
```


Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

<a id="method-getpackage"></a>

### `getPackage`

[Source line 14](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/package/model/repository/interfaces/IPackageRepository.php#L14)

```php
public function getPackage(string $name): ?array;
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$name` | `string $name` | Named key/label selected by this API; its exact scope is shown by the implementation trace. |


Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

<a id="method-getpackagebyid"></a>

### `getPackageById`

[Source line 16](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/package/model/repository/interfaces/IPackageRepository.php#L16)

```php
public function getPackageById(int $id): ?array;
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$id` | `int $id` | Record or runtime identifier selected by this operation. |


Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

<a id="method-setstatus"></a>

### `setStatus`

[Source line 18](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/package/model/repository/interfaces/IPackageRepository.php#L18)

```php
public function setStatus(int $id, bool $status): bool;
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$id` | `int $id` | Record or runtime identifier selected by this operation. |
| `$status` | `bool $status` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

<a id="method-updatepackage"></a>

### `updatePackage`

[Source line 20](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/package/model/repository/interfaces/IPackageRepository.php#L20)

```php
public function updatePackage(int $id, array $data): bool;
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$id` | `int $id` | Record or runtime identifier selected by this operation. |
| `$data` | `array $data` | Input data array or payload; see allowed fields and validation guards below. |


Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

<a id="method-newpackage"></a>

### `newPackage`

[Source line 22](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/package/model/repository/interfaces/IPackageRepository.php#L22)

```php
public function newPackage(array $data): ?int;
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$data` | `array $data` | Input data array or payload; see allowed fields and validation guards below. |


Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.
