# installer\interfaces\package\IExtractor

[Framework Internals](Framework-Internals) · [Subsystem overview](Internals-Installation) · [Developer guide](Developer-Guide-Package-Lifecycle)

Source: [awt_src/classes/installer/interfaces/package/IExtractor.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/installer/interfaces/package/IExtractor.php) · Snapshot `8411f4287706`.

Installation validates archives and manifests, moves files, persists metadata, copies data into storage, invokes an optional hook and emits an event. These operations do not form one atomic transaction.

## Imports and dependencies

```php
use RuntimeException;
use vfs\transient\interfaces\ITransientStorageEntry;
use ZipArchive;
```


## IExtractor

### Declaration and architectural role

```php
interface IExtractor
```


### Constants, enum cases, traits and properties

No own constants, enum cases, traits or property declarations. Inherited members are documented on the parent reference page.

### Method index

| Method | Signature |
| --- | --- |
| [extract](#method-extract) | `public function extract(): void` |
| [getZip](#method-getzip) | `public function getZip(): ZipArchive` |
| [getTarget](#method-gettarget) | `public function getTarget(): ITransientStorageEntry` |
| [getDestination](#method-getdestination) | `public function getDestination(): string` |
| [setTarget](#method-settarget) | `public function setTarget(ITransientStorageEntry $target): void` |
| [setDestination](#method-setdestination) | `public function setDestination(string $destination): void` |
| [zipVerify](#method-zipverify) | `public function zipVerify(): void` |

<a id="method-extract"></a>

### `extract`

[Source line 12](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/installer/interfaces/package/IExtractor.php#L12)

```php
public function extract(): void;
```


Extracts the zip file to the destination.
@return void

Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

<a id="method-getzip"></a>

### `getZip`

[Source line 18](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/installer/interfaces/package/IExtractor.php#L18)

```php
public function getZip(): ZipArchive;
```


Returns the zip archive.
@return ZipArchive

Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

<a id="method-gettarget"></a>

### `getTarget`

[Source line 24](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/installer/interfaces/package/IExtractor.php#L24)

```php
public function getTarget(): ITransientStorageEntry;
```


Returns the target entry.
@return ITransientStorageEntry

Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

<a id="method-getdestination"></a>

### `getDestination`

[Source line 30](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/installer/interfaces/package/IExtractor.php#L30)

```php
public function getDestination(): string;
```


Returns the destination path.
@return string

Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

<a id="method-settarget"></a>

### `setTarget`

[Source line 37](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/installer/interfaces/package/IExtractor.php#L37)

```php
public function setTarget(ITransientStorageEntry $target): void;
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$target` | `ITransientStorageEntry $target` | * @return void |


Sets the target entry.
@param ITransientStorageEntry $target
@return void

Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

<a id="method-setdestination"></a>

### `setDestination`

[Source line 45](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/installer/interfaces/package/IExtractor.php#L45)

```php
public function setDestination(string $destination): void;
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$destination` | `string $destination` | * @return void |


Sets the destination path.
@param string $destination
@return void

Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

<a id="method-zipverify"></a>

### `zipVerify`

[Source line 53](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/installer/interfaces/package/IExtractor.php#L53)

```php
public function zipVerify(): void;
```


Should throw an exception if the zip is invalid.

@throws RuntimeException
@return void

Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

## Related types

- [vfs\transient\interfaces\ITransientStorage](Internals-Vfs-Transient-Interfaces-ITransientStorage)

- [vfs\transient\interfaces\ITransientStorageEntry](Internals-Vfs-Transient-Interfaces-ITransientStorageEntry)
