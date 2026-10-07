# installer\interfaces\package\IPackageStorageTreeGenerator

[Framework Internals](Framework-Internals) · [Subsystem overview](Internals-Installation) · [Developer guide](Developer-Guide-Package-Lifecycle)

Source: [awt_src/classes/installer/interfaces/package/IPackageStorageTreeGenerator.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/installer/interfaces/package/IPackageStorageTreeGenerator.php) · Snapshot `8411f4287706`.

Installation validates archives and manifests, moves files, persists metadata, copies data into storage, invokes an optional hook and emits an event. These operations do not form one atomic transaction.

## IPackageStorageTreeGenerator

### Declaration and architectural role

```php
interface IPackageStorageTreeGenerator
```


### Constants, enum cases, traits and properties

No own constants, enum cases, traits or property declarations. Inherited members are documented on the parent reference page.

### Method index

| Method | Signature |
| --- | --- |
| [registerItems](#method-registeritems) | `public function registerItems(): bool` |
| [generate](#method-generate) | `public function generate(): self` |
| [getStorageTree](#method-getstoragetree) | `public function getStorageTree(): array` |
| [buildStorageTree](#method-buildstoragetree) | `public function buildStorageTree(): self` |
| [setSource](#method-setsource) | `public function setSource(string $source): void` |
| [setDestination](#method-setdestination) | `public function setDestination(string $destination): void` |
| [setPackageId](#method-setpackageid) | `public function setPackageId(int $packageId): void` |
| [setBaseUrl](#method-setbaseurl) | `public function setBaseUrl(string $baseUrl): void` |

<a id="method-registeritems"></a>

### `registerItems`

[Source line 12](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/installer/interfaces/package/IPackageStorageTreeGenerator.php#L12)

```php
public function registerItems(): bool;
```


Registers all items from the storage tree into the database.
@return bool

Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

<a id="method-generate"></a>

### `generate`

[Source line 19](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/installer/interfaces/package/IPackageStorageTreeGenerator.php#L19)

```php
public function generate(): self;
```


Generates the storage tree for the package in ``awt_data/public/packages/<name>`` directory.
Also copies all files and directories from the ``data`` directory of the package to the ``awt_data/public/packages/<name>`` directory.
@return self

Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

<a id="method-getstoragetree"></a>

### `getStorageTree`

[Source line 25](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/installer/interfaces/package/IPackageStorageTreeGenerator.php#L25)

```php
public function getStorageTree(): array;
```


Returns the storage tree.
@return array

Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

<a id="method-buildstoragetree"></a>

### `buildStorageTree`

[Source line 31](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/installer/interfaces/package/IPackageStorageTreeGenerator.php#L31)

```php
public function buildStorageTree(): self;
```


Takes the ```/data/``` directory which is located in the package root and builds a storage tree recursively.
@return self

Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

<a id="method-setsource"></a>

### `setSource`

[Source line 38](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/installer/interfaces/package/IPackageStorageTreeGenerator.php#L38)

```php
public function setSource(string $source): void;
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$source` | `string $source` | * @return void |


Sets the source directory (package's ``data/`` directory).
@param string $source
@return void

Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

<a id="method-setdestination"></a>

### `setDestination`

[Source line 45](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/installer/interfaces/package/IPackageStorageTreeGenerator.php#L45)

```php
public function setDestination(string $destination): void;
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$destination` | `string $destination` | * @return void |


Sets the destination directory (public packages directory).
@param string $destination
@return void

Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

<a id="method-setpackageid"></a>

### `setPackageId`

[Source line 52](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/installer/interfaces/package/IPackageStorageTreeGenerator.php#L52)

```php
public function setPackageId(int $packageId): void;
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$packageId` | `int $packageId` | * @return void |


Sets the package ID used when registering storage entries.
@param int $packageId
@return void

Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

<a id="method-setbaseurl"></a>

### `setBaseUrl`

[Source line 59](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/installer/interfaces/package/IPackageStorageTreeGenerator.php#L59)

```php
public function setBaseUrl(string $baseUrl): void;
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$baseUrl` | `string $baseUrl` | * @return void |


Sets the base URL for public access to the package's data files.
@param string $baseUrl
@return void

Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.
