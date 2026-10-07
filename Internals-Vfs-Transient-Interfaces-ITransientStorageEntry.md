# vfs\transient\interfaces\ITransientStorageEntry

[Framework Internals](Framework-Internals) · [Subsystem overview](Internals-Storage) · [Developer guide](Developer-Guide-Storage-and-Caching)

Source: [awt_src/classes/vfs/transient/interfaces/ITransientStorageEntry.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/vfs/transient/interfaces/ITransientStorageEntry.php) · Snapshot `8411f4287706`.

VFS includes package resource lookup, database-backed file metadata, filesystem collaborators, transient pools and persistent PHP-array caches.

## Imports and dependencies

```php
use vfs\transient\enums\ETransientType;
```


## ITransientStorageEntry

### Declaration and architectural role

```php
interface ITransientStorageEntry
```


### Constants, enum cases, traits and properties

No own constants, enum cases, traits or property declarations. Inherited members are documented on the parent reference page.

### Method index

| Method | Signature |
| --- | --- |
| [refresh](#method-refresh) | `public function refresh(): self` |
| [loadContent](#method-loadcontent) | `public function loadContent(): self` |
| [write](#method-write) | `public function write(string\|array $content): self` |
| [delete](#method-delete) | `public function delete(): bool` |
| [getName](#method-getname) | `public function getName(): string` |
| [getPath](#method-getpath) | `public function getPath(): string` |
| [getLastModified](#method-getlastmodified) | `public function getLastModified(): int` |
| [__toString](#method-__tostring) | `public function __toString(): string` |

<a id="method-refresh"></a>

### `refresh`

[Source line 9](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/vfs/transient/interfaces/ITransientStorageEntry.php#L9)

```php
public function refresh(): self;
```


Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

<a id="method-loadcontent"></a>

### `loadContent`

[Source line 11](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/vfs/transient/interfaces/ITransientStorageEntry.php#L11)

```php
public function loadContent(): self;
```


Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

<a id="method-write"></a>

### `write`

[Source line 13](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/vfs/transient/interfaces/ITransientStorageEntry.php#L13)

```php
public function write(string|array $content): self;
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$content` | `string\|array $content` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

<a id="method-delete"></a>

### `delete`

[Source line 15](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/vfs/transient/interfaces/ITransientStorageEntry.php#L15)

```php
public function delete(): bool;
```


Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

<a id="method-getname"></a>

### `getName`

[Source line 17](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/vfs/transient/interfaces/ITransientStorageEntry.php#L17)

```php
public function getName(): string;
```


Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

<a id="method-getpath"></a>

### `getPath`

[Source line 19](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/vfs/transient/interfaces/ITransientStorageEntry.php#L19)

```php
public function getPath(): string;
```


Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

<a id="method-getlastmodified"></a>

### `getLastModified`

[Source line 21](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/vfs/transient/interfaces/ITransientStorageEntry.php#L21)

```php
public function getLastModified(): int;
```


Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

<a id="method-__tostring"></a>

### `__toString`

[Source line 23](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/vfs/transient/interfaces/ITransientStorageEntry.php#L23)

```php
public function __toString(): string;
```


Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

## Related types

- [vfs\transient\enums\ETransientType](Internals-Vfs-Transient-Enums-ETransientType)
