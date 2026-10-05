# `vfs\transient\TransientStorageEntry`

[Core index](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Reference) · [Virtual filesystem guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Storage-And-Resources)

## Purpose

Represents a transient file with type detection and read/write/delete operations.

## How it works

Separate internal resource lookup, public HTTP asset access, persistent storage metadata, cache pools, and transient files. Resolving a physical resource internally does not make it publicly accessible. Storage middleware runs before delivery.

## Declaration and source

Source: [awt_src/classes/vfs/transient/TransientStorageEntry.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/awt_src/classes/vfs/transient/TransientStorageEntry.php) (declaration near line 8).

```php
class TransientStorageEntry implements ITransientStorageEntry
```

Related contracts and collaborators (including the parent reference where available):

- [`vfs\transient\enums\ETransientType`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Vfs-Transient-Enums-ETransientType)
- [`vfs\transient\interfaces\ITransientStorageEntry`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Vfs-Transient-Interfaces-ITransientStorageEntry)

## Properties, constants, and enum cases

These are members declared in this file. Inherited members are documented on the parent reference. A typed property without a declaration default is uninitialized until assigned; constructor/setup assignments may initialize it. Private/protected members are implementation details.

### `$name`

```php
public string $name;
```

Used by `__construct()`, `getName()`. These operations describe how the state is initialized, read, or changed.

### `$path`

```php
public string $path;
```

Used by `__construct()`, `refresh()`, `loadContent()`, `write()`, `delete()`, `getPath()`, `__toString()`. These operations describe how the state is initialized, read, or changed.

### `$content`

```php
public string|array|null $content = null;
```

Declared default: `null`.

Used by `refresh()`, `loadContent()`, `write()`. These operations describe how the state is initialized, read, or changed.

### `$lastModified`

```php
public int $lastModified = 0;
```

Declared default: `0`.

Used by `refresh()`, `getLastModified()`. These operations describe how the state is initialized, read, or changed.

### `$type`

```php
public ETransientType $type = ETransientType::FILE;
```

Declared default: `ETransientType::FILE`.

Used by `refresh()`, `loadContent()`. These operations describe how the state is initialized, read, or changed.

### `$size`

```php
public int $size = 0;
```

Declared default: `0`.

Used by `refresh()`. These operations describe how the state is initialized, read, or changed.

## Methods

Signatures are copied from PHP declarations, including visibility, parameter types/defaults, and return types. Prose describes local behavior; expandable implementation blocks preserve exact conditions. Some older PHPDoc describes historical behavior—use the shown implementation and feature guide when they differ.

### `__construct()`

Initializes the instance and its dependencies. Constructor-promoted parameters also initialize the properties documented above.

```php
public function __construct(string $name, string $path)
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $name` | See signature for accepted type and optional default. |
| `string $path` | See signature for accepted type and optional default. |

Return contract: no explicit PHP return type.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->name = $name;
        $this->path = $path;

        $this->refresh();
```

</details>

### `refresh()`

Runs the refresh operation. Updates `$this->size`, `$this->lastModified`, `$this->content`, `$this->type`, `$this->size`, `$this->lastModified`. Returns this instance for chaining on the successful path.

```php
public function refresh(): self
```

Return contract: `self`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
clearstatcache(true, $this->path);
        if (!is_file($this->path)) {
            $this->size = 0;
            $this->lastModified = 0;
            $this->content = null;
            return $this;
        }

        $this->type = ETransientType::fromPath($this->path);
        $this->size = filesize($this->path);
        $this->lastModified = filemtime($this->path);

        return $this;
```

</details>

### `loadContent()`

Runs the loadContent operation. Updates `$this->type`, `$this->content`, `$this->type`. Uses `refresh()`. Returns this instance for chaining on the successful path.

```php
public function loadContent(): self
```

Return contract: `self`.

Direct exception construction: `\RuntimeException`. Calls to collaborators can also propagate exceptions.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->refresh();
        if (!is_file($this->path)) return $this;

        if (
            $this->type === ETransientType::FILE ||
            $this->type === ETransientType::TXT ||
            $this->type === ETransientType::HTML ||
            $this->type === ETransientType::JSON ||
            $this->type === ETransientType::XML ||
            $this->type === ETransientType::JS
        ) {
            $content = @file_get_contents($this->path);
            if ($content === false) throw new \RuntimeException("Cannot read transient file: {$this->path}");
            $this->content = $content;
            return $this;
        }

        if (
            $this->type === ETransientType::CACHE ||
            $this->type === ETransientType::PHP
        ) {
            $this->content = include $this->path;
        }

        return $this;
```

</details>

### `write()`

Runs the write operation. Updates `$this->content`. Uses `refresh()`.

```php
public function write(string|array $content): self
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string&#124;array $content` | See signature for accepted type and optional default. |

Return contract: `self`.

Direct exception construction: `\RuntimeException`. Calls to collaborators can also propagate exceptions.

Direct effects visible in this implementation: filesystem writes/moves/deletes.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$data = is_array($content)
            ? (ETransientType::fromPath($this->path) === ETransientType::JSON
                ? json_encode($content, JSON_THROW_ON_ERROR) : "<?php return " . var_export($content, true) . ";")
            : $content;
        $directory = dirname($this->path);
        $temporary = $directory . DIRECTORY_SEPARATOR . '.write-' . bin2hex(random_bytes(16));
        $handle = @fopen($temporary, 'xb');
        if ($handle === false) throw new \RuntimeException("Cannot create temporary file in {$directory}");
        try {
            $offset = 0;
            $length = strlen($data);
            while ($offset < $length) {
                $written = @fwrite($handle, substr($data, $offset));
                if ($written === false || $written === 0) throw new \RuntimeException("Cannot write file: {$this->path}");
                $offset += $written;
            }
            if (!@fflush($handle)) throw new \RuntimeException("Cannot flush file: {$this->path}");
            fclose($handle);
            $handle = null;
            if (!@rename($temporary, $this->path)) throw new \RuntimeException("Cannot replace file: {$this->path}");
            if (function_exists('opcache_invalidate')) opcache_invalidate($this->path, true);
        } finally {
            if (is_resource($handle)) fclose($handle);
            if (is_file($temporary)) unlink($temporary);
        }
        $this->content = $content;

        return $this->refresh();
```

</details>

### `delete()`

Runs the delete operation.

```php
public function delete(): bool
```

Return contract: `bool`.

Direct effects visible in this implementation: filesystem writes/moves/deletes.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
clearstatcache(true, $this->path);
        $deleted = (file_exists($this->path) || is_link($this->path)) && @unlink($this->path);
        if ($deleted && function_exists('opcache_invalidate')) opcache_invalidate($this->path, true);
        return $deleted;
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

### `__toString()`

Returns `$this->path`.

```php
public function __toString(): string
```

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->path;
```

</details>

## Example

The framework bootstrap supplies constants/autoloading. Variables such as $controller, $dispatcher, $db, and paths below represent dependencies already initialized by the caller.

```php
namespace vfs\transient;

use vfs\transient\enums\ETransientType;
use vfs\transient\interfaces\ITransientStorageEntry;

// The caller supplies an initialized TransientStorageEntry implementation/instance.
function inspectTransientStorageEntry(\vfs\transient\TransientStorageEntry $component): mixed
{
    return $component->getName();
}
```

For a complete feature workflow, see [Virtual filesystem guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Storage-And-Resources).
