# `vfs\storage\services\LocalFileSystemService`

[Core index](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Reference) · [Virtual filesystem guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Storage-And-Resources)

## Purpose

Wraps local filesystem operations with explicit results and refuses destructive destination overwrites.

## How it works

Separate internal resource lookup, public HTTP asset access, persistent storage metadata, cache pools, and transient files. Resolving a physical resource internally does not make it publicly accessible. Storage middleware runs before delivery.

## Declaration and source

Source: [awt_src/classes/vfs/storage/services/LocalFileSystemService.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/awt_src/classes/vfs/storage/services/LocalFileSystemService.php) (declaration near line 7).

```php
class LocalFileSystemService implements IFileSystemService
```

Related contracts and collaborators (including the parent reference where available):

- [`vfs\storage\interfaces\IFileSystemService`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Vfs-Storage-Interfaces-IFileSystemService)

## Properties, constants, and enum cases

These are members declared in this file. Inherited members are documented on the parent reference. A typed property without a declaration default is uninitialized until assigned; constructor/setup assignments may initialize it. Private/protected members are implementation details.

No properties, constants, or enum cases are declared directly.

## Methods

Signatures are copied from PHP declarations, including visibility, parameter types/defaults, and return types. Prose describes local behavior; expandable implementation blocks preserve exact conditions. Some older PHPDoc describes historical behavior—use the shown implementation and feature guide when they differ.

### `move()`

Runs the move operation. Uses `copy()`.

```php
public function move(string $sourcePath, string $destinationPath): bool
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $sourcePath` | See signature for accepted type and optional default. |
| `string $destinationPath` | See signature for accepted type and optional default. |

Return contract: `bool`.

Direct effects visible in this implementation: filesystem writes/moves/deletes.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
if ($sourcePath === $destinationPath) return is_file($sourcePath);
        if (!is_file($sourcePath) || file_exists($destinationPath) || is_link($destinationPath)) return false;
        // link() creates the destination exclusively, preventing concurrent overwrites.
        if (@link($sourcePath, $destinationPath)) {
            if (@unlink($sourcePath)) return true;
            @unlink($destinationPath);
            return false;
        }
        // Cross-filesystem moves use the same exclusive destination creation.
        $mtime = filemtime($sourcePath);
        if (!$this->copy($sourcePath, $destinationPath)) return false;
        if ($mtime !== false) @touch($destinationPath, $mtime);
        if (@unlink($sourcePath)) return true;
        @unlink($destinationPath);
        return false;
```

</details>

### `copy()`

Runs the copy operation.

```php
public function copy(string $sourcePath, string $destinationPath): bool
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $sourcePath` | See signature for accepted type and optional default. |
| `string $destinationPath` | See signature for accepted type and optional default. |

Return contract: `bool`.

Direct effects visible in this implementation: filesystem writes/moves/deletes.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
if (!is_file($sourcePath)) return false;
        $source = @fopen($sourcePath, 'rb');
        if ($source === false) return false;
        $target = @fopen($destinationPath, 'xb');
        if ($target === false) { fclose($source); return false; }
        $expected = fstat($source)['size'];
        $written = @stream_copy_to_stream($source, $target);
        $flushed = @fflush($target);
        fclose($source);
        fclose($target);
        if ($written === false || $written !== $expected || !$flushed) {
            @unlink($destinationPath);
            return false;
        }
        clearstatcache(true, $destinationPath);
        return true;
```

</details>

### `delete()`

Returns `@unlink($path)`.

```php
public function delete(string $path): bool
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $path` | See signature for accepted type and optional default. |

Return contract: `bool`.

Direct effects visible in this implementation: filesystem writes/moves/deletes.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return @unlink($path);
```

</details>

### `rename()`

Returns `$this->move($sourcePath, $destinationPath)`.

```php
public function rename(string $sourcePath, string $destinationPath): bool
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $sourcePath` | See signature for accepted type and optional default. |
| `string $destinationPath` | See signature for accepted type and optional default. |

Return contract: `bool`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->move($sourcePath, $destinationPath);
```

</details>

### `fileSize()`

Runs the fileSize operation.

```php
public function fileSize(string $path): int
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $path` | See signature for accepted type and optional default. |

Return contract: `int`.

Direct exception construction: `\RuntimeException`. Calls to collaborators can also propagate exceptions.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
clearstatcache(true, $path);
        $size = @filesize($path);
        if ($size === false) throw new \RuntimeException("Unable to determine file size for: {$path}");
        return $size;
```

</details>

### `lastModified()`

Runs the lastModified operation.

```php
public function lastModified(string $path): int
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $path` | See signature for accepted type and optional default. |

Return contract: `int`.

Direct exception construction: `\RuntimeException`. Calls to collaborators can also propagate exceptions.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
clearstatcache(true, $path);
        $mtime = @filemtime($path);
        if ($mtime === false) throw new \RuntimeException("Unable to determine last modified time for: {$path}");
        return $mtime;
```

</details>

### `exists()`

Runs the exists operation.

```php
public function exists(string $path): bool
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $path` | See signature for accepted type and optional default. |

Return contract: `bool`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
clearstatcache(true, $path); return file_exists($path) || is_link($path);
```

</details>

### `makeDirectory()`

Runs the makeDirectory operation.

```php
public function makeDirectory(string $path, int $permissions = 0755, bool $recursive = true): bool
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $path` | See signature for accepted type and optional default. |
| `int $permissions = 0755` | See signature for accepted type and optional default. |
| `bool $recursive = true` | See signature for accepted type and optional default. |

Return contract: `bool`.

Direct effects visible in this implementation: filesystem writes/moves/deletes.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
if (is_dir($path)) return true;
        @mkdir($path, $permissions, $recursive);
        return is_dir($path);
```

</details>

## Example

The framework bootstrap supplies constants/autoloading. Variables such as $controller, $dispatcher, $db, and paths below represent dependencies already initialized by the caller.

```php
namespace vfs\storage\services;

use vfs\storage\interfaces\IFileSystemService;

// Integration helper: caller supplies the initialized component and inputs.
function useLocalFileSystemService(\vfs\storage\services\LocalFileSystemService $component, string $sourcePath, string $destinationPath): void
{
    $component->move($sourcePath, $destinationPath);
}
```

For a complete feature workflow, see [Virtual filesystem guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Storage-And-Resources).
