# `vfs\storage\StorageEntry`

[Core index](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Reference) · [Virtual filesystem guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Storage-And-Resources)

## Purpose

Carries a stored file’s display name, physical path, ownership, middleware, and public URL.

## How it works

Separate internal resource lookup, public HTTP asset access, persistent storage metadata, cache pools, and transient files. Resolving a physical resource internally does not make it publicly accessible. Storage middleware runs before delivery.

## Declaration and source

Source: [awt_src/classes/vfs/storage/StorageEntry.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/awt_src/classes/vfs/storage/StorageEntry.php) (declaration near line 16).

```php
class StorageEntry extends Model
```

Related contracts and collaborators (including the parent reference where available):

- [`model\Model`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Model-Model)
- [`model\exceptions\ModelCreationException`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Model-Exceptions-ModelCreationException)
- [`vfs\storage\enums\EOwnerType`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Vfs-Storage-Enums-EOwnerType)

## Properties, constants, and enum cases

These are members declared in this file. Inherited members are documented on the parent reference. A typed property without a declaration default is uninitialized until assigned; constructor/setup assignments may initialize it. Private/protected members are implementation details.

### `$id`

```php
public ?int        $id;
```

Used by `__construct()`, `setUrl()`, `getId()`. These operations describe how the state is initialized, read, or changed.

### `$name`

```php
public ?string     $name = null;
```

Declared default: `null`.

Used by `setName()`, `setUrl()`, `getName()`. These operations describe how the state is initialized, read, or changed.

### `$path`

```php
public ?string     $path = null;
```

Declared default: `null`.

Used by `setPath()`, `getPath()`. These operations describe how the state is initialized, read, or changed.

### `$url`

```php
public ?string     $url = null;
```

Declared default: `null`.

Used by `setUrl()`, `getUrl()`. These operations describe how the state is initialized, read, or changed.

### `$size`

```php
public ?int        $size = null;
```

Declared default: `null`.

Used by `setSize()`, `getSize()`. These operations describe how the state is initialized, read, or changed.

### `$middleware`

```php
public ?string     $middleware = null;
```

Declared default: `null`.

Used by `setMiddleware()`, `getMiddleware()`. These operations describe how the state is initialized, read, or changed.

### `$lastModified`

```php
public ?int        $lastModified = 0;
```

Declared default: `0`.

Used by `setLastModified()`, `getLastModified()`. These operations describe how the state is initialized, read, or changed.

### `$ownerId`

```php
public ?int        $ownerId = null;
```

Declared default: `null`.

Used by `setOwnerId()`, `getOwnerId()`. These operations describe how the state is initialized, read, or changed.

### `$ownerType`

```php
public string|EOwnerType $ownerType = EOwnerType::USER;
```

Declared default: `EOwnerType::USER`.

Used by `setOwnerType()`, `getOwnerType()`. These operations describe how the state is initialized, read, or changed.

## Methods

Signatures are copied from PHP declarations, including visibility, parameter types/defaults, and return types. Prose describes local behavior; expandable implementation blocks preserve exact conditions. Some older PHPDoc describes historical behavior—use the shown implementation and feature guide when they differ.

### `__construct()`

Initializes the instance and its dependencies. Constructor-promoted parameters also initialize the properties documented above.

```php
public function __construct(?int $id = null)
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `?int $id = null` | See signature for accepted type and optional default. |

Return contract: no explicit PHP return type.

Source PHPDoc declares: `ModelCreationException`. Refer to the implementation below for the actual branches.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
parent::__construct();

        $this->id = $id;
        $this->model_source = 'awt_storage';
        if ($this->id !== null) {
            $this->selectByID($this->id, 'awt_storage');
        }
```

</details>

### `setPath()`

Runs the setPath operation. Updates `$this->path`. Returns this instance for chaining on the successful path.

```php
public function setPath(string $path): self
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $path` | See signature for accepted type and optional default. |

Return contract: `self`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->path = $path;
        return $this;
```

</details>

### `setSize()`

Runs the setSize operation. Updates `$this->size`. Returns this instance for chaining on the successful path.

```php
public function setSize(int $size): self
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `int $size` | Pre-computed file size in bytes. |

Return contract: `self`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->size = $size;
        return $this;
```

</details>

### `setLastModified()`

Runs the setLastModified operation. Updates `$this->lastModified`. Returns this instance for chaining on the successful path.

```php
public function setLastModified(int $lastModified): self
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `int $lastModified` | Unix timestamp of the last modification. |

Return contract: `self`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->lastModified = $lastModified;
        return $this;
```

</details>

### `setName()`

Runs the setName operation. Updates `$this->name`. Returns this instance for chaining on the successful path.

```php
public function setName(string $name): self
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $name` | See signature for accepted type and optional default. |

Return contract: `self`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->name = $name;
        return $this;
```

</details>

### `setUrl()`

Provide an explicit URL, or pass null to derive it from id + name. Updates `$this->url`. Returns this instance for chaining on the successful path.

```php
public function setUrl(?string $url = null): self
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `?string $url = null` | See signature for accepted type and optional default. |

Return contract: `self`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->url = $url ?? '/storage/' . $this->id . '/' . rawurlencode($this->name ?? '');
        return $this;
```

</details>

### `setMiddleware()`

Runs the setMiddleware operation. Updates `$this->middleware`. Returns this instance for chaining on the successful path.

```php
public function setMiddleware(?string $middleware = null): self
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `?string $middleware = null` | See signature for accepted type and optional default. |

Return contract: `self`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->middleware = $middleware;
        return $this;
```

</details>

### `setOwnerId()`

Runs the setOwnerId operation. Updates `$this->ownerId`. Returns this instance for chaining on the successful path.

```php
public function setOwnerId(?int $ownerId = null): self
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `?int $ownerId = null` | See signature for accepted type and optional default. |

Return contract: `self`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->ownerId = $ownerId;
        return $this;
```

</details>

### `setOwnerType()`

Runs the setOwnerType operation. Updates `$this->ownerType`. Returns this instance for chaining on the successful path.

```php
public function setOwnerType(?EOwnerType $ownerType = null): self
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `?EOwnerType $ownerType = null` | See signature for accepted type and optional default. |

Return contract: `self`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->ownerType = $ownerType ?? EOwnerType::USER;
        return $this;
```

</details>

### `getOwnerId()`

Returns `$this->ownerId`.

```php
public function getOwnerId(): ?int
```

Return contract: `?int`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->ownerId;
```

</details>

### `getOwnerType()`

Returns `$this->ownerType instanceof EOwnerType ? $this->ownerType : EOwnerType::from($this->ownerType)`.

```php
public function getOwnerType(): ?EOwnerType
```

Return contract: `?EOwnerType`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->ownerType instanceof EOwnerType ? $this->ownerType : EOwnerType::from($this->ownerType);
```

</details>

### `getMiddleware()`

Returns `$this->middleware`.

```php
public function getMiddleware(): ?string
```

Return contract: `?string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->middleware;
```

</details>

### `getPath()`

Returns `$this->path`.

```php
public function getPath(): string
```

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->path;
```

</details>

### `getUrl()`

Returns `$this->url`.

```php
public function getUrl(): string
```

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->url;
```

</details>

### `getName()`

Returns `$this->name`.

```php
public function getName(): string
```

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->name;
```

</details>

### `getSize()`

Returns `$this->size`.

```php
public function getSize(): int
```

Return contract: `int`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->size;
```

</details>

### `getLastModified()`

Returns `$this->lastModified`.

```php
public function getLastModified(): int
```

Return contract: `int`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->lastModified;
```

</details>

### `getId()`

Returns `$this->id`.

```php
public function getId(): ?int
```

Return contract: `?int`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->id;
```

</details>

## Example

The framework bootstrap supplies constants/autoloading. Variables such as $controller, $dispatcher, $db, and paths below represent dependencies already initialized by the caller.

```php
namespace vfs\storage;

use model\exceptions\ModelCreationException;
use model\Model;
use vfs\storage\enums\EOwnerType;

// The caller supplies an initialized StorageEntry implementation/instance.
function inspectStorageEntry(\vfs\storage\StorageEntry $component): mixed
{
    return $component->getOwnerId();
}
```

For a complete feature workflow, see [Virtual filesystem guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Storage-And-Resources).
