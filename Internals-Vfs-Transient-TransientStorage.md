# vfs\transient\TransientStorage

[Framework Internals](Framework-Internals) · [Subsystem overview](Internals-Storage) · [Developer guide](Developer-Guide-Storage-and-Caching)

Source: [awt_src/classes/vfs/transient/TransientStorage.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/vfs/transient/TransientStorage.php) · Snapshot `8411f4287706`.

VFS includes package resource lookup, database-backed file metadata, filesystem collaborators, transient pools and persistent PHP-array caches.

## Imports and dependencies

```php
use vfs\transient\enums\ETransientType;
use vfs\transient\interfaces\ITransientStorage;
use vfs\transient\interfaces\ITransientStorageEntry;
```


## TransientStorage

### Declaration and architectural role

```php
class TransientStorage implements ITransientStorage
```


### Constants, enum cases, traits and properties

Declarations below preserve visibility, type, default and modifiers exactly. A typed property without an initializer remains uninitialized until its constructor or another method assigns it. Mutable fields belong to this instance unless marked `static`; readonly fields can be initialized once. Constructor-promoted properties are also listed below.

| Member | Declaration | Purpose or source contract |
| --- | --- | --- |
| $currentPool | `private string $currentPool;` | Used by `__construct()`, `setPool()`, `setSubPool()`, `getFile()`, `createFile()`, `copyFile()`, `getFiles()`. |
| $subPool | `private string $subPool;` | Used by `__construct()`, `setPool()`, `setSubPool()`. |
| $basePool | `private string $basePool;` | Used by `__construct()`, `setPool()`, `setSubPool()`. |
| $pools | `private readonly array $pools;` | Used by `__construct()`, `setPool()`, `moveFile()`. |

### Method index

| Method | Signature |
| --- | --- |
| [__construct](#method-__construct) | `public function __construct()` |
| [setPool](#method-setpool) | `public function setPool(string $pool): self` |
| [setSubPool](#method-setsubpool) | `public function setSubPool(string $subPool): self` |
| [getFile](#method-getfile) | `public function getFile(string $name): ?ITransientStorageEntry` |
| [createFile](#method-createfile) | `public function createFile( string $name, ETransientType $type, string\|array $content ): ITransientStorageEntry` |
| [deleteFile](#method-deletefile) | `public function deleteFile(ITransientStorageEntry $file): bool` |
| [renameFile](#method-renamefile) | `public function renameFile( ITransientStorageEntry $file, string $newName ): ITransientStorageEntry` |
| [moveFile](#method-movefile) | `public function moveFile( ITransientStorageEntry $file, string $newPool ): ITransientStorageEntry` |
| [copyFile](#method-copyfile) | `public function copyFile( ITransientStorageEntry $file, string $newName ): ITransientStorageEntry` |
| [getFiles](#method-getfiles) | `public function getFiles(): array` |
| [scan](#method-scan) | `private function scan(string $path): array` |
| [assertRelativePath](#method-assertrelativepath) | `private function assertRelativePath(string $name, bool $allowEmpty = false): void` |

<a id="method-__construct"></a>

### `__construct`

[Source line 16](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/vfs/transient/TransientStorage.php#L16)

```php
public function __construct()
```


State writes: `$this->pools`, `$this->subPool`, `$this->basePool`, `$this->currentPool`.

Explicit exceptions: `\RuntimeException`. The guards in the implementation below show when each is raised; exceptions from collaborators also propagate unless caught.

External effects include `mkdir`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function __construct()
    {
        $this->pools = [
            "cache" => DATA . "storage/framework/cache",
            "temp" => DATA . "storage/framework/temp",
        ];

        foreach ($this->pools as $pool) {
            if (!is_dir($pool) && !mkdir($pool, 0755, true) && !is_dir($pool)) {
                throw new \RuntimeException(sprintf('Directory "%s" was not created', $pool));
            }
        }

        $this->subPool = DIRECTORY_SEPARATOR;
        $this->basePool = $this->pools["cache"];
        $this->currentPool = $this->basePool . DIRECTORY_SEPARATOR;
    }
```


</details>

<a id="method-setpool"></a>

### `setPool`

[Source line 34](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/vfs/transient/TransientStorage.php#L34)

```php
public function setPool(string $pool): self
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$pool` | `string $pool` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


State writes: `$this->basePool`, `$this->currentPool`, `$this->subPool`.

Return expressions (including local callbacks): `$this`.

Explicit exceptions: `\InvalidArgumentException`. The guards in the implementation below show when each is raised; exceptions from collaborators also propagate unless caught.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function setPool(string $pool): self
    {
        if (!isset($this->pools[$pool])) throw new \InvalidArgumentException("Unknown transient pool: {$pool}");
        $this->basePool = $this->pools[$pool];
        $this->currentPool = $this->basePool . DIRECTORY_SEPARATOR;
        $this->subPool = '';
        return $this;
    }
```


</details>

<a id="method-setsubpool"></a>

### `setSubPool`

[Source line 43](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/vfs/transient/TransientStorage.php#L43)

```php
public function setSubPool(string $subPool): self
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$subPool` | `string $subPool` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


State writes: `$this->subPool`, `$this->currentPool`.

Return expressions (including local callbacks): `$this`.

Explicit exceptions: `\RuntimeException`. The guards in the implementation below show when each is raised; exceptions from collaborators also propagate unless caught.

External effects include `mkdir`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function setSubPool(string $subPool): self
    {
        $this->assertRelativePath($subPool, true);
        $this->subPool = DIRECTORY_SEPARATOR . trim($subPool, DIRECTORY_SEPARATOR);

        $path = $this->basePool . $this->subPool;

        if (!is_dir($path) && !mkdir($path, 0755, true) && !is_dir($path)) {
            throw new \RuntimeException(sprintf('Directory "%s" was not created', $path));
        }

        $this->currentPool = $path . DIRECTORY_SEPARATOR;

        return $this;
    }
```


</details>

<a id="method-getfile"></a>

### `getFile`

[Source line 59](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/vfs/transient/TransientStorage.php#L59)

```php
public function getFile(string $name): ?ITransientStorageEntry
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$name` | `string $name` | Named key/label selected by this API; its exact scope is shown by the implementation trace. |


Return expressions (including local callbacks): `null`; `new TransientStorageEntry($name, $path)`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function getFile(string $name): ?ITransientStorageEntry
    {
        $this->assertRelativePath($name);
        $path = $this->currentPool . $name;

        if (!is_file($path)) {
            return null;
        }

        return new TransientStorageEntry($name, $path);
    }
```


</details>

<a id="method-createfile"></a>

### `createFile`

[Source line 71](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/vfs/transient/TransientStorage.php#L71)

```php
public function createFile(
        string $name,
        ETransientType $type,
        string|array $content
    ): ITransientStorageEntry
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$name` | `string $name` | Named key/label selected by this API; its exact scope is shown by the implementation trace. |
| `$type` | `ETransientType $type` | Expected class/type or enum selection according to the signature. |
| `$content` | `string\|array $content` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


Return expressions (including local callbacks): `$entry`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function createFile(
        string $name,
        ETransientType $type,
        string|array $content
    ): ITransientStorageEntry {

        $this->assertRelativePath($name);
        $path = $this->currentPool . $name . "." . $type->value;

        $entry = new TransientStorageEntry($name, $path);
        $entry->write($content);

        return $entry;
    }
```


</details>

<a id="method-deletefile"></a>

### `deleteFile`

[Source line 86](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/vfs/transient/TransientStorage.php#L86)

```php
public function deleteFile(ITransientStorageEntry $file): bool
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$file` | `ITransientStorageEntry $file` | Uploaded file array, file object or path according to the declared contract. |


Return expressions (including local callbacks): `$file->delete()`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function deleteFile(ITransientStorageEntry $file): bool
    {
        return $file->delete();
    }
```


</details>

<a id="method-renamefile"></a>

### `renameFile`

[Source line 91](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/vfs/transient/TransientStorage.php#L91)

```php
public function renameFile(
        ITransientStorageEntry $file,
        string $newName
    ): ITransientStorageEntry
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$file` | `ITransientStorageEntry $file` | Uploaded file array, file object or path according to the declared contract. |
| `$newName` | `string $newName` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


Return expressions (including local callbacks): `new TransientStorageEntry($newName, $newPath)`.

Explicit exceptions: `\RuntimeException`. The guards in the implementation below show when each is raised; exceptions from collaborators also propagate unless caught.

External effects include `rename`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function renameFile(
        ITransientStorageEntry $file,
        string $newName
    ): ITransientStorageEntry {

        $this->assertRelativePath($newName);
        $newPath = dirname($file->getPath()) . DIRECTORY_SEPARATOR . $newName;

        if (!(new \vfs\storage\services\LocalFileSystemService())->move($file->getPath(), $newPath)) throw new \RuntimeException('Could not rename transient file.');

        return new TransientStorageEntry($newName, $newPath);
    }
```


</details>

<a id="method-movefile"></a>

### `moveFile`

[Source line 104](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/vfs/transient/TransientStorage.php#L104)

```php
public function moveFile(
        ITransientStorageEntry $file,
        string $newPool
    ): ITransientStorageEntry
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$file` | `ITransientStorageEntry $file` | Uploaded file array, file object or path according to the declared contract. |
| `$newPool` | `string $newPool` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


Return expressions (including local callbacks): `new TransientStorageEntry(basename($target), $target)`.

Explicit exceptions: `\InvalidArgumentException`, `\RuntimeException`. The guards in the implementation below show when each is raised; exceptions from collaborators also propagate unless caught.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function moveFile(
        ITransientStorageEntry $file,
        string $newPool
    ): ITransientStorageEntry {

        if (!isset($this->pools[$newPool])) throw new \InvalidArgumentException("Unknown transient pool: {$newPool}");
        $target = $this->pools[$newPool] . DIRECTORY_SEPARATOR . basename($file->getPath());

        if (!(new \vfs\storage\services\LocalFileSystemService())->move($file->getPath(), $target)) throw new \RuntimeException('Could not move transient file.');

        return new TransientStorageEntry(basename($target), $target);
    }
```


</details>

<a id="method-copyfile"></a>

### `copyFile`

[Source line 117](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/vfs/transient/TransientStorage.php#L117)

```php
public function copyFile(
        ITransientStorageEntry $file,
        string $newName
    ): ITransientStorageEntry
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$file` | `ITransientStorageEntry $file` | Uploaded file array, file object or path according to the declared contract. |
| `$newName` | `string $newName` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


Return expressions (including local callbacks): `new TransientStorageEntry($newName, $target)`.

Explicit exceptions: `\RuntimeException`. The guards in the implementation below show when each is raised; exceptions from collaborators also propagate unless caught.

External effects include `copy`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function copyFile(
        ITransientStorageEntry $file,
        string $newName
    ): ITransientStorageEntry {

        $this->assertRelativePath($newName);
        $target = $this->currentPool . $newName;

        if (!(new \vfs\storage\services\LocalFileSystemService())->copy($file->getPath(), $target)) throw new \RuntimeException('Could not copy transient file.');

        return new TransientStorageEntry($newName, $target);
    }
```


</details>

<a id="method-getfiles"></a>

### `getFiles`

[Source line 130](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/vfs/transient/TransientStorage.php#L130)

```php
public function getFiles(): array
```


Return expressions (including local callbacks): `$this->scan($this->currentPool)`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function getFiles(): array
    {
        return $this->scan($this->currentPool);
    }
```


</details>

<a id="method-scan"></a>

### `scan`

[Source line 135](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/vfs/transient/TransientStorage.php#L135)

```php
private function scan(string $path): array
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$path` | `string $path` | Filesystem or route path as defined by the owning component; no universal path normalization is implied. |


Return expressions (including local callbacks): `$scannedFiles`.

Explicit exceptions: `\RuntimeException`. The guards in the implementation below show when each is raised; exceptions from collaborators also propagate unless caught.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
private function scan(string $path): array
    {
        $scannedFiles = [];

        $names = scandir($path);
        if ($names === false) throw new \RuntimeException("Cannot scan transient directory: {$path}");
        $files = array_diff($names, ['.', '..']);

        foreach ($files as $file) {

            $full = $path . DIRECTORY_SEPARATOR . $file;

            if (is_dir($full) && !is_link($full)) {
                $scannedFiles = array_merge($scannedFiles, $this->scan($full));
            } elseif (is_file($full)) {
                $scannedFiles[] =
                    new TransientStorageEntry($file, $full);
            }
        }

        return $scannedFiles;
    }
```


</details>

<a id="method-assertrelativepath"></a>

### `assertRelativePath`

[Source line 158](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/vfs/transient/TransientStorage.php#L158)

```php
private function assertRelativePath(string $name, bool $allowEmpty = false): void
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$name` | `string $name` | Named key/label selected by this API; its exact scope is shown by the implementation trace. |
| `$allowEmpty` | `bool $allowEmpty = false` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


Explicit exceptions: `\InvalidArgumentException`. The guards in the implementation below show when each is raised; exceptions from collaborators also propagate unless caught.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
private function assertRelativePath(string $name, bool $allowEmpty = false): void
    {
        if (($name === '' && !$allowEmpty) || str_contains($name, "\0") || str_contains($name, '\\')
            || str_starts_with($name, '/') || preg_match('/^[a-z]:/i', $name)) {
            throw new \InvalidArgumentException('Transient paths must be relative.');
        }
        foreach (explode('/', $name) as $part) {
            if ($part === '..' || $part === '.') throw new \InvalidArgumentException('Transient paths cannot contain traversal segments.');
        }
    }
```


</details>

## Related types

- [vfs\storage\services\LocalFileSystemService](Internals-Vfs-Storage-Services-LocalFileSystemService)

- [vfs\transient\enums\ETransientType](Internals-Vfs-Transient-Enums-ETransientType)

- [vfs\transient\interfaces\ITransientStorage](Internals-Vfs-Transient-Interfaces-ITransientStorage)

- [vfs\transient\interfaces\ITransientStorageEntry](Internals-Vfs-Transient-Interfaces-ITransientStorageEntry)
