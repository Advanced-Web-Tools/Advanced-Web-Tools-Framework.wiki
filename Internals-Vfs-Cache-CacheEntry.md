# vfs\cache\CacheEntry

[Framework Internals](Framework-Internals) · [Subsystem overview](Internals-Storage) · [Developer guide](Developer-Guide-Storage-and-Caching)

Source: [awt_src/classes/vfs/cache/CacheEntry.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/vfs/cache/CacheEntry.php) · Snapshot `8411f4287706`.

VFS includes package resource lookup, database-backed file metadata, filesystem collaborators, transient pools and persistent PHP-array caches.

## Imports and dependencies

```php
use vfs\transient\interfaces\ITransientStorageEntry;
```


## CacheEntry

### Declaration and architectural role

```php
class CacheEntry
```


### Constants, enum cases, traits and properties

Declarations below preserve visibility, type, default and modifiers exactly. A typed property without an initializer remains uninitialized until its constructor or another method assigns it. Mutable fields belong to this instance unless marked `static`; readonly fields can be initialized once. Constructor-promoted properties are also listed below.

| Member | Declaration | Purpose or source contract |
| --- | --- | --- |
| $name | `private string $name;` | Used by `__construct()`, `getName()`. |
| $content | `private array $content;` | Used by `__construct()`, `getContent()`. |
| $entry | `private ITransientStorageEntry $entry;` | Used by `__construct()`, `getStorageEntry()`, `getLastModified()`. |
| Constructor-promoted | `public function __construct(string $name` | Initialized from the constructor argument; default expression is evaluated when the argument is omitted. |

### Method index

| Method | Signature |
| --- | --- |
| [__construct](#method-__construct) | `public function __construct(string $name, array $content, ITransientStorageEntry $entry)` |
| [getName](#method-getname) | `public function getName(): string` |
| [getContent](#method-getcontent) | `public function getContent(): array` |
| [getStorageEntry](#method-getstorageentry) | `public function getStorageEntry(): ITransientStorageEntry` |
| [getLastModified](#method-getlastmodified) | `public function getLastModified(): int` |

<a id="method-__construct"></a>

### `__construct`

[Source line 13](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/vfs/cache/CacheEntry.php#L13)

```php
public function __construct(string $name, array $content, ITransientStorageEntry $entry)
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$name` | `string $name` | Named key/label selected by this API; its exact scope is shown by the implementation trace. |
| `$content` | `array $content` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |
| `$entry` | `ITransientStorageEntry $entry` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


State writes: `$this->name`, `$this->content`, `$this->entry`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function __construct(string $name, array $content, ITransientStorageEntry $entry)
    {
        $this->name = $name;
        $this->content = $content;
        $this->entry = $entry;
    }
```


</details>

<a id="method-getname"></a>

### `getName`

[Source line 20](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/vfs/cache/CacheEntry.php#L20)

```php
public function getName(): string
```


Return expressions (including local callbacks): `$this->name`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function getName(): string
    {
        return $this->name;
    }
```


</details>

<a id="method-getcontent"></a>

### `getContent`

[Source line 25](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/vfs/cache/CacheEntry.php#L25)

```php
public function getContent(): array
```


Return expressions (including local callbacks): `$this->content`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function getContent(): array
    {
        return $this->content;
    }
```


</details>

<a id="method-getstorageentry"></a>

### `getStorageEntry`

[Source line 30](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/vfs/cache/CacheEntry.php#L30)

```php
public function getStorageEntry(): ITransientStorageEntry
```


Return expressions (including local callbacks): `$this->entry`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function getStorageEntry(): ITransientStorageEntry
    {
        return $this->entry;
    }
```


</details>

<a id="method-getlastmodified"></a>

### `getLastModified`

[Source line 35](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/vfs/cache/CacheEntry.php#L35)

```php
public function getLastModified(): int
```


Return expressions (including local callbacks): `$this->entry->getLastModified()`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function getLastModified(): int
    {
        return $this->entry->getLastModified();
    }
```


</details>

## Related types

- [vfs\transient\interfaces\ITransientStorage](Internals-Vfs-Transient-Interfaces-ITransientStorage)

- [vfs\transient\interfaces\ITransientStorageEntry](Internals-Vfs-Transient-Interfaces-ITransientStorageEntry)
