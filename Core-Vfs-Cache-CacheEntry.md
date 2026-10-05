# `vfs\cache\CacheEntry`

[Core index](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Reference) · [Virtual filesystem guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Storage-And-Resources)

## Purpose

Carries a cache entry’s payload and validation snapshot, and persists/checks its validity.

## How it works

Separate internal resource lookup, public HTTP asset access, persistent storage metadata, cache pools, and transient files. Resolving a physical resource internally does not make it publicly accessible. Storage middleware runs before delivery.

## Declaration and source

Source: [awt_src/classes/vfs/cache/CacheEntry.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/awt_src/classes/vfs/cache/CacheEntry.php) (declaration near line 7).

```php
class CacheEntry
```

Related contracts and collaborators (including the parent reference where available):

- [`vfs\transient\interfaces\ITransientStorageEntry`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Vfs-Transient-Interfaces-ITransientStorageEntry)

## Properties, constants, and enum cases

These are members declared in this file. Inherited members are documented on the parent reference. A typed property without a declaration default is uninitialized until assigned; constructor/setup assignments may initialize it. Private/protected members are implementation details.

### `$name`

```php
private string $name;
```

Used by `__construct()`, `getName()`. These operations describe how the state is initialized, read, or changed.

### `$content`

```php
private array $content;
```

Used by `__construct()`, `getContent()`. These operations describe how the state is initialized, read, or changed.

### `$entry`

```php
private ITransientStorageEntry $entry;
```

Used by `__construct()`, `getStorageEntry()`, `getLastModified()`. These operations describe how the state is initialized, read, or changed.

## Methods

Signatures are copied from PHP declarations, including visibility, parameter types/defaults, and return types. Prose describes local behavior; expandable implementation blocks preserve exact conditions. Some older PHPDoc describes historical behavior—use the shown implementation and feature guide when they differ.

### `__construct()`

Initializes the instance and its dependencies. Constructor-promoted parameters also initialize the properties documented above.

```php
public function __construct(string $name, array $content, ITransientStorageEntry $entry)
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $name` | See signature for accepted type and optional default. |
| `array $content` | See signature for accepted type and optional default. |
| `ITransientStorageEntry $entry` | See signature for accepted type and optional default. |

Return contract: no explicit PHP return type.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->name = $name;
        $this->content = $content;
        $this->entry = $entry;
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

### `getContent()`

Returns `$this->content`.

```php
public function getContent(): array
```

Return contract: `array`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->content;
```

</details>

### `getStorageEntry()`

Returns `$this->entry`.

```php
public function getStorageEntry(): ITransientStorageEntry
```

Return contract: `ITransientStorageEntry`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->entry;
```

</details>

### `getLastModified()`

Returns `$this->entry->getLastModified()`.

```php
public function getLastModified(): int
```

Return contract: `int`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->entry->getLastModified();
```

</details>

## Example

The framework bootstrap supplies constants/autoloading. Variables such as $controller, $dispatcher, $db, and paths below represent dependencies already initialized by the caller.

```php
namespace vfs\cache;

use vfs\transient\interfaces\ITransientStorageEntry;

// The caller supplies an initialized CacheEntry implementation/instance.
function inspectCacheEntry(\vfs\cache\CacheEntry $component): mixed
{
    return $component->getName();
}
```

For a complete feature workflow, see [Virtual filesystem guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Storage-And-Resources).
