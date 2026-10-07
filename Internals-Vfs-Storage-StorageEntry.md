# vfs\storage\StorageEntry

[Framework Internals](Framework-Internals) · [Subsystem overview](Internals-Storage) · [Developer guide](Developer-Guide-Storage-and-Caching)

Source: [awt_src/classes/vfs/storage/StorageEntry.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/vfs/storage/StorageEntry.php) · Snapshot `8411f4287706`.

VFS includes package resource lookup, database-backed file metadata, filesystem collaborators, transient pools and persistent PHP-array caches.

## Imports and dependencies

```php
use model\exceptions\ModelCreationException;
use model\Model;
use vfs\storage\enums\EOwnerType;
```


## StorageEntry

### Declaration and architectural role

```php
class StorageEntry extends Model
```


Source description (behavioral corrections are recorded in [Known discrepancies](Documentation-Discrepancies)):

Class StorageEntry

A pure data-model/entity (SRP). All file system concerns have been
removed and now live in LocalFileSystemService. This class is only
responsible for holding and validating storage entry state.

### Constants, enum cases, traits and properties

Declarations below preserve visibility, type, default and modifiers exactly. A typed property without an initializer remains uninitialized until its constructor or another method assigns it. Mutable fields belong to this instance unless marked `static`; readonly fields can be initialized once. Constructor-promoted properties are also listed below.

| Member | Declaration | Purpose or source contract |
| --- | --- | --- |
| $id | `public ?int $id;` | Used by `__construct()`, `setUrl()`, `getId()`. |
| $name | `public ?string $name = null;` | Used by `setName()`, `setUrl()`, `getName()`. |
| $path | `public ?string $path = null;` | Used by `setPath()`, `getPath()`. |
| $url | `public ?string $url = null;` | Used by `setUrl()`, `getUrl()`. |
| $size | `public ?int $size = null;` | Used by `setSize()`, `getSize()`. |
| $middleware | `public ?string $middleware = null;` | Used by `setMiddleware()`, `getMiddleware()`. |
| $lastModified | `public ?int $lastModified = 0;` | Used by `setLastModified()`, `getLastModified()`. |
| $ownerId | `public ?int $ownerId = null;` | Used by `setOwnerId()`, `getOwnerId()`. |
| $ownerType | `public string\|EOwnerType $ownerType = EOwnerType::USER;` | Used by `setOwnerType()`, `getOwnerType()`. |
| Constructor-promoted | `public function __construct(?int $id = null)` | Initialized from the constructor argument; default expression is evaluated when the argument is omitted. |

### Method index

| Method | Signature |
| --- | --- |
| [__construct](#method-__construct) | `public function __construct(?int $id = null)` |
| [setPath](#method-setpath) | `public function setPath(string $path): self` |
| [setSize](#method-setsize) | `public function setSize(int $size): self` |
| [setLastModified](#method-setlastmodified) | `public function setLastModified(int $lastModified): self` |
| [setName](#method-setname) | `public function setName(string $name): self` |
| [setUrl](#method-seturl) | `public function setUrl(?string $url = null): self` |
| [setMiddleware](#method-setmiddleware) | `public function setMiddleware(?string $middleware = null): self` |
| [setOwnerId](#method-setownerid) | `public function setOwnerId(?int $ownerId = null): self` |
| [setOwnerType](#method-setownertype) | `public function setOwnerType(?EOwnerType $ownerType = null): self` |
| [getOwnerId](#method-getownerid) | `public function getOwnerId(): ?int` |
| [getOwnerType](#method-getownertype) | `public function getOwnerType(): ?EOwnerType` |
| [getMiddleware](#method-getmiddleware) | `public function getMiddleware(): ?string` |
| [getPath](#method-getpath) | `public function getPath(): string` |
| [getUrl](#method-geturl) | `public function getUrl(): string` |
| [getName](#method-getname) | `public function getName(): string` |
| [getSize](#method-getsize) | `public function getSize(): int` |
| [getLastModified](#method-getlastmodified) | `public function getLastModified(): int` |
| [getId](#method-getid) | `public function getId(): ?int` |

<a id="method-__construct"></a>

### `__construct`

[Source line 31](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/vfs/storage/StorageEntry.php#L31)

```php
public function __construct(?int $id = null)
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$id` | `?int $id = null` | Record or runtime identifier selected by this operation. |


@throws ModelCreationException

State writes: `$this->id`, `$this->model_source`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
/**
     * @throws ModelCreationException
     */
    public function __construct(?int $id = null)
    {
        parent::__construct();

        $this->id = $id;
        $this->model_source = 'awt_storage';
        if ($this->id !== null) {
            $this->selectByID($this->id, 'awt_storage');
        }
    }
```


</details>

<a id="method-setpath"></a>

### `setPath`

[Source line 46](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/vfs/storage/StorageEntry.php#L46)

```php
public function setPath(string $path): self
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$path` | `string $path` | Filesystem or route path as defined by the owning component; no universal path normalization is implied. |


State writes: `$this->path`.

Return expressions (including local callbacks): `$this`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
// ----------------------------------------------------------------
    // Fluent setters
    // ----------------------------------------------------------------

    public function setPath(string $path): self
    {
        $this->path = $path;
        return $this;
    }
```


</details>

<a id="method-setsize"></a>

### `setSize`

[Source line 55](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/vfs/storage/StorageEntry.php#L55)

```php
public function setSize(int $size): self
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$size` | `int $size` | Pre-computed file size in bytes. |


@param int $size Pre-computed file size in bytes.

State writes: `$this->size`.

Return expressions (including local callbacks): `$this`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
/**
     * @param int $size Pre-computed file size in bytes.
     */
    public function setSize(int $size): self
    {
        $this->size = $size;
        return $this;
    }
```


</details>

<a id="method-setlastmodified"></a>

### `setLastModified`

[Source line 64](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/vfs/storage/StorageEntry.php#L64)

```php
public function setLastModified(int $lastModified): self
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$lastModified` | `int $lastModified` | Unix timestamp of the last modification. |


@param int $lastModified Unix timestamp of the last modification.

State writes: `$this->lastModified`.

Return expressions (including local callbacks): `$this`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
/**
     * @param int $lastModified Unix timestamp of the last modification.
     */
    public function setLastModified(int $lastModified): self
    {
        $this->lastModified = $lastModified;
        return $this;
    }
```


</details>

<a id="method-setname"></a>

### `setName`

[Source line 70](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/vfs/storage/StorageEntry.php#L70)

```php
public function setName(string $name): self
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$name` | `string $name` | Named key/label selected by this API; its exact scope is shown by the implementation trace. |


State writes: `$this->name`.

Return expressions (including local callbacks): `$this`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function setName(string $name): self
    {
        $this->name = $name;
        return $this;
    }
```


</details>

<a id="method-seturl"></a>

### `setUrl`

[Source line 79](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/vfs/storage/StorageEntry.php#L79)

```php
public function setUrl(?string $url = null): self
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$url` | `?string $url = null` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


Provide an explicit URL, or pass null to derive it from id + name.

State writes: `$this->url`.

Return expressions (including local callbacks): `$this`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
/**
     * Provide an explicit URL, or pass null to derive it from id + name.
     */
    public function setUrl(?string $url = null): self
    {
        $this->url = $url ?? '/storage/' . $this->id . '/' . rawurlencode($this->name ?? '');
        return $this;
    }
```


</details>

<a id="method-setmiddleware"></a>

### `setMiddleware`

[Source line 85](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/vfs/storage/StorageEntry.php#L85)

```php
public function setMiddleware(?string $middleware = null): self
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$middleware` | `?string $middleware = null` | Middleware object or class name according to the component; route and storage return handling differ. |


State writes: `$this->middleware`.

Return expressions (including local callbacks): `$this`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function setMiddleware(?string $middleware = null): self
    {
        $this->middleware = $middleware;
        return $this;
    }
```


</details>

<a id="method-setownerid"></a>

### `setOwnerId`

[Source line 91](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/vfs/storage/StorageEntry.php#L91)

```php
public function setOwnerId(?int $ownerId = null): self
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$ownerId` | `?int $ownerId = null` | Owning record ID or null. |


State writes: `$this->ownerId`.

Return expressions (including local callbacks): `$this`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function setOwnerId(?int $ownerId = null): self
    {
        $this->ownerId = $ownerId;
        return $this;
    }
```


</details>

<a id="method-setownertype"></a>

### `setOwnerType`

[Source line 97](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/vfs/storage/StorageEntry.php#L97)

```php
public function setOwnerType(?EOwnerType $ownerType = null): self
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$ownerType` | `?EOwnerType $ownerType = null` | Storage owner category; a matching registered strategy is required for registration. |


State writes: `$this->ownerType`.

Return expressions (including local callbacks): `$this`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function setOwnerType(?EOwnerType $ownerType = null): self
    {
        $this->ownerType = $ownerType ?? EOwnerType::USER;
        return $this;
    }
```


</details>

<a id="method-getownerid"></a>

### `getOwnerId`

[Source line 107](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/vfs/storage/StorageEntry.php#L107)

```php
public function getOwnerId(): ?int
```


Return expressions (including local callbacks): `$this->ownerId`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
// ----------------------------------------------------------------
    // Getters
    // ----------------------------------------------------------------

    public function getOwnerId(): ?int
    {
        return $this->ownerId;
    }
```


</details>

<a id="method-getownertype"></a>

### `getOwnerType`

[Source line 112](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/vfs/storage/StorageEntry.php#L112)

```php
public function getOwnerType(): ?EOwnerType
```


Return expressions (including local callbacks): `$this->ownerType instanceof EOwnerType ? $this->ownerType : EOwnerType::from($this->ownerType)`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function getOwnerType(): ?EOwnerType
    {
        return $this->ownerType instanceof EOwnerType ? $this->ownerType : EOwnerType::from($this->ownerType);
    }
```


</details>

<a id="method-getmiddleware"></a>

### `getMiddleware`

[Source line 117](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/vfs/storage/StorageEntry.php#L117)

```php
public function getMiddleware(): ?string
```


Return expressions (including local callbacks): `$this->middleware`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function getMiddleware(): ?string
    {
        return $this->middleware;
    }
```


</details>

<a id="method-getpath"></a>

### `getPath`

[Source line 122](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/vfs/storage/StorageEntry.php#L122)

```php
public function getPath(): string
```


Return expressions (including local callbacks): `$this->path`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function getPath(): string
    {
        return $this->path;
    }
```


</details>

<a id="method-geturl"></a>

### `getUrl`

[Source line 127](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/vfs/storage/StorageEntry.php#L127)

```php
public function getUrl(): string
```


Return expressions (including local callbacks): `$this->url`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function getUrl(): string
    {
        return $this->url;
    }
```


</details>

<a id="method-getname"></a>

### `getName`

[Source line 132](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/vfs/storage/StorageEntry.php#L132)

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

<a id="method-getsize"></a>

### `getSize`

[Source line 137](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/vfs/storage/StorageEntry.php#L137)

```php
public function getSize(): int
```


Return expressions (including local callbacks): `$this->size`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function getSize(): int
    {
        return $this->size;
    }
```


</details>

<a id="method-getlastmodified"></a>

### `getLastModified`

[Source line 142](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/vfs/storage/StorageEntry.php#L142)

```php
public function getLastModified(): int
```


Return expressions (including local callbacks): `$this->lastModified`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function getLastModified(): int
    {
        return $this->lastModified;
    }
```


</details>

<a id="method-getid"></a>

### `getId`

[Source line 147](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/vfs/storage/StorageEntry.php#L147)

```php
public function getId(): ?int
```


Return expressions (including local callbacks): `$this->id`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function getId(): ?int
    {
        return $this->id;
    }
```


</details>

## Related types

- [model\Model](Internals-Model-Model)

- [model\exceptions\ModelCreationException](Internals-Model-Exceptions-ModelCreationException)

- [vfs\storage\enums\EOwnerType](Internals-Vfs-Storage-Enums-EOwnerType)
