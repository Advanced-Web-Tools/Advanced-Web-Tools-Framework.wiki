# vfs\storage\services\LocalFileSystemService

[Framework Internals](Framework-Internals) · [Subsystem overview](Internals-Storage) · [Developer guide](Developer-Guide-Storage-and-Caching)

Source: [awt_src/classes/vfs/storage/services/LocalFileSystemService.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/vfs/storage/services/LocalFileSystemService.php) · Snapshot `8411f4287706`.

VFS includes package resource lookup, database-backed file metadata, filesystem collaborators, transient pools and persistent PHP-array caches.

## Imports and dependencies

```php
use vfs\storage\interfaces\IFileSystemService;
```


## LocalFileSystemService

### Declaration and architectural role

```php
class LocalFileSystemService implements IFileSystemService
```


### Constants, enum cases, traits and properties

No own constants, enum cases, traits or property declarations. Inherited members are documented on the parent reference page.

### Method index

| Method | Signature |
| --- | --- |
| [move](#method-move) | `public function move(string $sourcePath, string $destinationPath): bool` |
| [copy](#method-copy) | `public function copy(string $sourcePath, string $destinationPath): bool` |
| [delete](#method-delete) | `public function delete(string $path): bool` |
| [rename](#method-rename) | `public function rename(string $sourcePath, string $destinationPath): bool` |
| [fileSize](#method-filesize) | `public function fileSize(string $path): int` |
| [lastModified](#method-lastmodified) | `public function lastModified(string $path): int` |
| [exists](#method-exists) | `public function exists(string $path): bool` |
| [makeDirectory](#method-makedirectory) | `public function makeDirectory(string $path, int $permissions = 0755, bool $recursive = true): bool` |

<a id="method-move"></a>

### `move`

[Source line 9](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/vfs/storage/services/LocalFileSystemService.php#L9)

```php
public function move(string $sourcePath, string $destinationPath): bool
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$sourcePath` | `string $sourcePath` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |
| `$destinationPath` | `string $destinationPath` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


Return expressions (including local callbacks): `is_file($sourcePath)`; `false`; `true`.

External effects include `unlink`, `copy`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function move(string $sourcePath, string $destinationPath): bool
    {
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
    }
```


</details>

<a id="method-copy"></a>

### `copy`

[Source line 28](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/vfs/storage/services/LocalFileSystemService.php#L28)

```php
public function copy(string $sourcePath, string $destinationPath): bool
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$sourcePath` | `string $sourcePath` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |
| `$destinationPath` | `string $destinationPath` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


Return expressions (including local callbacks): `false`; `true`.

External effects include `unlink`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function copy(string $sourcePath, string $destinationPath): bool
    {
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
    }
```


</details>

<a id="method-delete"></a>

### `delete`

[Source line 48](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/vfs/storage/services/LocalFileSystemService.php#L48)

```php
public function delete(string $path): bool
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$path` | `string $path` | Filesystem or route path as defined by the owning component; no universal path normalization is implied. |


Return expressions (including local callbacks): `@unlink($path)`.

External effects include `unlink`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function delete(string $path): bool { return @unlink($path); }
```


</details>

<a id="method-rename"></a>

### `rename`

[Source line 49](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/vfs/storage/services/LocalFileSystemService.php#L49)

```php
public function rename(string $sourcePath, string $destinationPath): bool
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$sourcePath` | `string $sourcePath` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |
| `$destinationPath` | `string $destinationPath` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


Return expressions (including local callbacks): `$this->move($sourcePath, $destinationPath)`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function rename(string $sourcePath, string $destinationPath): bool { return $this->move($sourcePath, $destinationPath); }
```


</details>

<a id="method-filesize"></a>

### `fileSize`

[Source line 51](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/vfs/storage/services/LocalFileSystemService.php#L51)

```php
public function fileSize(string $path): int
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$path` | `string $path` | Filesystem or route path as defined by the owning component; no universal path normalization is implied. |


Return expressions (including local callbacks): `$size`.

Explicit exceptions: `\RuntimeException`. The guards in the implementation below show when each is raised; exceptions from collaborators also propagate unless caught.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function fileSize(string $path): int
    {
        clearstatcache(true, $path);
        $size = @filesize($path);
        if ($size === false) throw new \RuntimeException("Unable to determine file size for: {$path}");
        return $size;
    }
```


</details>

<a id="method-lastmodified"></a>

### `lastModified`

[Source line 59](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/vfs/storage/services/LocalFileSystemService.php#L59)

```php
public function lastModified(string $path): int
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$path` | `string $path` | Filesystem or route path as defined by the owning component; no universal path normalization is implied. |


Return expressions (including local callbacks): `$mtime`.

Explicit exceptions: `\RuntimeException`. The guards in the implementation below show when each is raised; exceptions from collaborators also propagate unless caught.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function lastModified(string $path): int
    {
        clearstatcache(true, $path);
        $mtime = @filemtime($path);
        if ($mtime === false) throw new \RuntimeException("Unable to determine last modified time for: {$path}");
        return $mtime;
    }
```


</details>

<a id="method-exists"></a>

### `exists`

[Source line 67](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/vfs/storage/services/LocalFileSystemService.php#L67)

```php
public function exists(string $path): bool
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$path` | `string $path` | Filesystem or route path as defined by the owning component; no universal path normalization is implied. |


Return expressions (including local callbacks): `file_exists($path) || is_link($path)`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function exists(string $path): bool { clearstatcache(true, $path); return file_exists($path) || is_link($path); }
```


</details>

<a id="method-makedirectory"></a>

### `makeDirectory`

[Source line 69](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/vfs/storage/services/LocalFileSystemService.php#L69)

```php
public function makeDirectory(string $path, int $permissions = 0755, bool $recursive = true): bool
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$path` | `string $path` | Filesystem or route path as defined by the owning component; no universal path normalization is implied. |
| `$permissions` | `int $permissions = 0755` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |
| `$recursive` | `bool $recursive = true` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


Return expressions (including local callbacks): `true`; `is_dir($path)`.

External effects include `mkdir`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function makeDirectory(string $path, int $permissions = 0755, bool $recursive = true): bool
    {
        if (is_dir($path)) return true;
        @mkdir($path, $permissions, $recursive);
        return is_dir($path);
    }
```


</details>

## Related types

- [vfs\storage\interfaces\IFileSystemService](Internals-Vfs-Storage-Interfaces-IFileSystemService)
