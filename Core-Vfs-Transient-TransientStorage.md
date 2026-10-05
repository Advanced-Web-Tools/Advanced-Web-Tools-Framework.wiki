# `vfs\transient\TransientStorage`

[Core index](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Reference) · [Virtual filesystem guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Storage-And-Resources)

## Purpose

Selects framework cache/temp pools and manages files through validated relative names.

## How it works

Separate internal resource lookup, public HTTP asset access, persistent storage metadata, cache pools, and transient files. Resolving a physical resource internally does not make it publicly accessible. Storage middleware runs before delivery.

## Declaration and source

Source: [awt_src/classes/vfs/transient/TransientStorage.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/awt_src/classes/vfs/transient/TransientStorage.php) (declaration near line 9).

```php
class TransientStorage implements ITransientStorage
```

Related contracts and collaborators (including the parent reference where available):

- [`vfs\transient\enums\ETransientType`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Vfs-Transient-Enums-ETransientType)
- [`vfs\transient\interfaces\ITransientStorage`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Vfs-Transient-Interfaces-ITransientStorage)
- [`vfs\transient\interfaces\ITransientStorageEntry`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Vfs-Transient-Interfaces-ITransientStorageEntry)

## Properties, constants, and enum cases

These are members declared in this file. Inherited members are documented on the parent reference. A typed property without a declaration default is uninitialized until assigned; constructor/setup assignments may initialize it. Private/protected members are implementation details.

### `$currentPool`

```php
private string $currentPool;
```

Used by `__construct()`, `setPool()`, `setSubPool()`, `getFile()`, `createFile()`, `copyFile()`, `getFiles()`. These operations describe how the state is initialized, read, or changed.

### `$subPool`

```php
private string $subPool;
```

Used by `__construct()`, `setPool()`, `setSubPool()`. These operations describe how the state is initialized, read, or changed.

### `$basePool`

```php
private string $basePool;
```

Used by `__construct()`, `setPool()`, `setSubPool()`. These operations describe how the state is initialized, read, or changed.

### `$pools`

```php
private readonly array $pools;
```

Used by `__construct()`, `setPool()`, `moveFile()`. These operations describe how the state is initialized, read, or changed.

## Methods

Signatures are copied from PHP declarations, including visibility, parameter types/defaults, and return types. Prose describes local behavior; expandable implementation blocks preserve exact conditions. Some older PHPDoc describes historical behavior—use the shown implementation and feature guide when they differ.

### `__construct()`

Initializes the instance and its dependencies. Constructor-promoted parameters also initialize the properties documented above.

```php
public function __construct()
```

Return contract: no explicit PHP return type.

Direct exception construction: `\RuntimeException`. Calls to collaborators can also propagate exceptions.

Direct effects visible in this implementation: filesystem writes/moves/deletes.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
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
```

</details>

### `setPool()`

Runs the setPool operation. Updates `$this->basePool`, `$this->currentPool`, `$this->subPool`. Returns this instance for chaining on the successful path.

```php
public function setPool(string $pool): self
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $pool` | See signature for accepted type and optional default. |

Return contract: `self`.

Direct exception construction: `\InvalidArgumentException`. Calls to collaborators can also propagate exceptions.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
if (!isset($this->pools[$pool])) throw new \InvalidArgumentException("Unknown transient pool: {$pool}");
        $this->basePool = $this->pools[$pool];
        $this->currentPool = $this->basePool . DIRECTORY_SEPARATOR;
        $this->subPool = '';
        return $this;
```

</details>

### `setSubPool()`

Runs the setSubPool operation. Updates `$this->subPool`, `$this->currentPool`. Uses `assertRelativePath()`. Returns this instance for chaining on the successful path.

```php
public function setSubPool(string $subPool): self
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $subPool` | See signature for accepted type and optional default. |

Return contract: `self`.

Direct exception construction: `\RuntimeException`. Calls to collaborators can also propagate exceptions.

Direct effects visible in this implementation: filesystem writes/moves/deletes.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->assertRelativePath($subPool, true);
        $this->subPool = DIRECTORY_SEPARATOR . trim($subPool, DIRECTORY_SEPARATOR);

        $path = $this->basePool . $this->subPool;

        if (!is_dir($path) && !mkdir($path, 0755, true) && !is_dir($path)) {
            throw new \RuntimeException(sprintf('Directory "%s" was not created', $path));
        }

        $this->currentPool = $path . DIRECTORY_SEPARATOR;

        return $this;
```

</details>

### `getFile()`

Runs the getFile operation. Uses `assertRelativePath()`.

```php
public function getFile(string $name): ?ITransientStorageEntry
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $name` | See signature for accepted type and optional default. |

Return contract: `?ITransientStorageEntry`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->assertRelativePath($name);
        $path = $this->currentPool . $name;

        if (!is_file($path)) {
            return null;
        }

        return new TransientStorageEntry($name, $path);
```

</details>

### `createFile()`

Runs the createFile operation. Uses `assertRelativePath()`.

```php
public function createFile(
        string $name,
        ETransientType $type,
        string|array $content
    ): ITransientStorageEntry
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $name` | See signature for accepted type and optional default. |
| `ETransientType $type` | See signature for accepted type and optional default. |
| `string&#124;array $content` | See signature for accepted type and optional default. |

Return contract: `ITransientStorageEntry`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->assertRelativePath($name);
        $path = $this->currentPool . $name . "." . $type->value;

        $entry = new TransientStorageEntry($name, $path);
        $entry->write($content);

        return $entry;
```

</details>

### `deleteFile()`

Returns `$file->delete()`.

```php
public function deleteFile(ITransientStorageEntry $file): bool
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `ITransientStorageEntry $file` | See signature for accepted type and optional default. |

Return contract: `bool`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $file->delete();
```

</details>

### `renameFile()`

Runs the renameFile operation. Uses `assertRelativePath()`.

```php
public function renameFile(
        ITransientStorageEntry $file,
        string $newName
    ): ITransientStorageEntry
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `ITransientStorageEntry $file` | See signature for accepted type and optional default. |
| `string $newName` | See signature for accepted type and optional default. |

Return contract: `ITransientStorageEntry`.

Direct exception construction: `\RuntimeException`. Calls to collaborators can also propagate exceptions.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->assertRelativePath($newName);
        $newPath = dirname($file->getPath()) . DIRECTORY_SEPARATOR . $newName;

        if (!(new \vfs\storage\services\LocalFileSystemService())->move($file->getPath(), $newPath)) throw new \RuntimeException('Could not rename transient file.');

        return new TransientStorageEntry($newName, $newPath);
```

</details>

### `moveFile()`

Runs the moveFile operation.

```php
public function moveFile(
        ITransientStorageEntry $file,
        string $newPool
    ): ITransientStorageEntry
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `ITransientStorageEntry $file` | See signature for accepted type and optional default. |
| `string $newPool` | See signature for accepted type and optional default. |

Return contract: `ITransientStorageEntry`.

Direct exception construction: `\InvalidArgumentException`, `\RuntimeException`. Calls to collaborators can also propagate exceptions.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
if (!isset($this->pools[$newPool])) throw new \InvalidArgumentException("Unknown transient pool: {$newPool}");
        $target = $this->pools[$newPool] . DIRECTORY_SEPARATOR . basename($file->getPath());

        if (!(new \vfs\storage\services\LocalFileSystemService())->move($file->getPath(), $target)) throw new \RuntimeException('Could not move transient file.');

        return new TransientStorageEntry(basename($target), $target);
```

</details>

### `copyFile()`

Runs the copyFile operation. Uses `assertRelativePath()`.

```php
public function copyFile(
        ITransientStorageEntry $file,
        string $newName
    ): ITransientStorageEntry
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `ITransientStorageEntry $file` | See signature for accepted type and optional default. |
| `string $newName` | See signature for accepted type and optional default. |

Return contract: `ITransientStorageEntry`.

Direct exception construction: `\RuntimeException`. Calls to collaborators can also propagate exceptions.

Direct effects visible in this implementation: filesystem writes/moves/deletes.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->assertRelativePath($newName);
        $target = $this->currentPool . $newName;

        if (!(new \vfs\storage\services\LocalFileSystemService())->copy($file->getPath(), $target)) throw new \RuntimeException('Could not copy transient file.');

        return new TransientStorageEntry($newName, $target);
```

</details>

### `getFiles()`

Returns `$this->scan($this->currentPool)`.

```php
public function getFiles(): array
```

Return contract: `array`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->scan($this->currentPool);
```

</details>

### `scan()`

Runs the scan operation. Uses `scan()`.

```php
private function scan(string $path): array
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $path` | See signature for accepted type and optional default. |

Return contract: `array`.

Direct exception construction: `\RuntimeException`. Calls to collaborators can also propagate exceptions.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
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
```

</details>

### `assertRelativePath()`

Runs the assertRelativePath operation.

```php
private function assertRelativePath(string $name, bool $allowEmpty = false): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $name` | See signature for accepted type and optional default. |
| `bool $allowEmpty = false` | See signature for accepted type and optional default. |

Return contract: `void`.

Direct exception construction: `\InvalidArgumentException`. Calls to collaborators can also propagate exceptions.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
if (($name === '' && !$allowEmpty) || str_contains($name, "\0") || str_contains($name, '\\')
            || str_starts_with($name, '/') || preg_match('/^[a-z]:/i', $name)) {
            throw new \InvalidArgumentException('Transient paths must be relative.');
        }
        foreach (explode('/', $name) as $part) {
            if ($part === '..' || $part === '.') throw new \InvalidArgumentException('Transient paths cannot contain traversal segments.');
        }
```

</details>

## Example

The framework bootstrap supplies constants/autoloading. Variables such as $controller, $dispatcher, $db, and paths below represent dependencies already initialized by the caller.

```php
namespace vfs\transient;

use vfs\transient\enums\ETransientType;
use vfs\transient\interfaces\ITransientStorage;
use vfs\transient\interfaces\ITransientStorageEntry;

$storage = (new \vfs\transient\TransientStorage())->setPool('temp')->setSubPool('hello');
$file = $storage->createFile('message', \vfs\transient\enums\ETransientType::JSON, ['text' => 'Hello']);
$file->loadContent();
$content = $file->content;
```

For a complete feature workflow, see [Virtual filesystem guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Storage-And-Resources).
