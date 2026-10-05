# `vfs\cache\CachePool`

[Core index](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Reference) · [Virtual filesystem guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Storage-And-Resources)

## Purpose

Configures a cache pool, entry validation rules, watched paths, and entry reads/writes.

## How it works

Separate internal resource lookup, public HTTP asset access, persistent storage metadata, cache pools, and transient files. Resolving a physical resource internally does not make it publicly accessible. Storage middleware runs before delivery.

## Declaration and source

Source: [awt_src/classes/vfs/cache/CachePool.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/awt_src/classes/vfs/cache/CachePool.php) (declaration near line 10).

```php
class CachePool
```

Related contracts and collaborators (including the parent reference where available):

- [`vfs\cache\enums\ECacheValidation`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Vfs-Cache-Enums-ECacheValidation)
- [`vfs\transient\TransientStorage`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Vfs-Transient-TransientStorage)
- [`vfs\transient\enums\ETransientType`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Vfs-Transient-Enums-ETransientType)
- [`vfs\transient\interfaces\ITransientStorage`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Vfs-Transient-Interfaces-ITransientStorage)

## Properties, constants, and enum cases

These are members declared in this file. Inherited members are documented on the parent reference. A typed property without a declaration default is uninitialized until assigned; constructor/setup assignments may initialize it. Private/protected members are implementation details.

### `$pool`

```php
public string $pool;
```

Used by `__construct()`. These operations describe how the state is initialized, read, or changed.

### `$watched`

```php
public array $watched = [];
```

Declared default: `[]`.

Used by `__construct()`, `createConfig()`, `setCache()`. These operations describe how the state is initialized, read, or changed.

### `$cacheValidation`

```php
public ECacheValidation $cacheValidation = ECacheValidation::NONE;
```

Declared default: `ECacheValidation::NONE`.

Used by `__construct()`, `createConfig()`, `setCache()`. These operations describe how the state is initialized, read, or changed.

### `$transientStorage`

```php
private ITransientStorage $transientStorage;
```

Used by `__construct()`, `createConfig()`, `setCache()`, `getCache()`, `deleteCache()`. These operations describe how the state is initialized, read, or changed.

## Methods

Signatures are copied from PHP declarations, including visibility, parameter types/defaults, and return types. Prose describes local behavior; expandable implementation blocks preserve exact conditions. Some older PHPDoc describes historical behavior—use the shown implementation and feature guide when they differ.

### `__construct()`

Initializes the instance and its dependencies. Constructor-promoted parameters also initialize the properties documented above.

```php
public function __construct(string $pool)
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $pool` | See signature for accepted type and optional default. |

Return contract: no explicit PHP return type.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->pool = $pool;
        $this->transientStorage = (new TransientStorage())->setPool('cache')->setSubPool($pool);
        $config = $this->transientStorage->getFile('config.json');
        if ($config !== null) {
            $config->loadContent();
            $data = is_string($config->content) ? json_decode($config->content, true) : null;
            if (is_array($data) && is_string($data['validation'] ?? null)) {
                $this->cacheValidation = ECacheValidation::tryFrom($data['validation']) ?? ECacheValidation::NONE;
                $this->watched = array_values(array_filter(is_array($data['watched'] ?? null) ? $data['watched'] : [], 'is_string'));
            }
        }
```

</details>

### `createConfig()`

Runs the createConfig operation. Updates `$this->cacheValidation`, `$this->watched`. Returns this instance for chaining on the successful path.

```php
public function createConfig(ECacheValidation $validation, array $watched): self
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `ECacheValidation $validation` | See signature for accepted type and optional default. |
| `array $watched` | See signature for accepted type and optional default. |

Return contract: `self`.

Direct exception construction: `\InvalidArgumentException`. Calls to collaborators can also propagate exceptions.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
foreach ($watched as $path) {
            if (!is_string($path) || $path === '') throw new \InvalidArgumentException('Watched paths must be nonempty strings.');
        }
        $this->cacheValidation = $validation;
        $this->watched = array_values(array_unique($watched));
        $this->transientStorage->createFile('config', ETransientType::JSON, json_encode([
            'validation' => $validation->value, 'watched' => $this->watched,
        ], JSON_THROW_ON_ERROR));
        return $this;
```

</details>

### `cacheFileName()`

Returns `hash('sha256', $name)`.

```php
private function cacheFileName(string $name): string
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $name` | See signature for accepted type and optional default. |

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return hash('sha256', $name);
```

</details>

### `setCache()`

Runs the setCache operation. Uses `snapshot()`, `cacheFileName()`.

```php
public function setCache(string $name, array $data): CacheEntry
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $name` | See signature for accepted type and optional default. |
| `array $data` | See signature for accepted type and optional default. |

Return contract: `CacheEntry`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$payload = ['version' => 2, 'time' => time(), 'validation' => $this->cacheValidation->value,
            'roots' => $this->watched, 'watched' => $this->snapshot($this->watched, $this->cacheValidation), 'data' => $data];
        $file = $this->transientStorage->createFile($this->cacheFileName($name), ETransientType::PHP, $payload);
        return new CacheEntry($name, $data, $file);
```

</details>

### `getCache()`

Runs the getCache operation. Uses `cacheFileName()`, `validate()`.

```php
public function getCache(string $name): bool|array
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $name` | See signature for accepted type and optional default. |

Return contract: `bool&#124;array`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$entry = $this->transientStorage->getFile($this->cacheFileName($name) . '.php');
        if ($entry === null) return false;
        try {
            $data = @include $entry->getPath();
            if (is_array($data) && $this->validate($data)) return $data['data'];
        } catch (\Throwable $e) {
            // A corrupt or obsolete cache is a miss; application data is rebuilt.
        }
        $this->transientStorage->deleteFile($entry);
        return false;
```

</details>

### `deleteCache()`

Runs the deleteCache operation. Uses `cacheFileName()`.

```php
public function deleteCache(string $name): bool
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $name` | See signature for accepted type and optional default. |

Return contract: `bool`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$entry = $this->transientStorage->getFile($this->cacheFileName($name) . '.php');
        return $entry !== null && $this->transientStorage->deleteFile($entry);
```

</details>

### `validate()`

Runs the validate operation. Uses `snapshot()`.

```php
private function validate(array $data): bool
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `array $data` | See signature for accepted type and optional default. |

Return contract: `bool`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
if (($data['version'] ?? null) !== 2 || !is_array($data['data'] ?? null)
            || !is_int($data['time'] ?? null) || !is_string($data['validation'] ?? null)) return false;
        $mode = ECacheValidation::tryFrom($data['validation']);
        if ($mode === null) return false;
        return match ($mode) {
            ECacheValidation::NONE => true,
            ECacheValidation::EXPIRE => time() - $data['time'] < 3600,
            ECacheValidation::EXPIRE_LONGER => time() - $data['time'] < 86400,
            ECacheValidation::MODIFIED, ECacheValidation::HASH =>
                is_array($data['roots'] ?? null) && is_array($data['watched'] ?? null)
                && $this->snapshot($data['roots'], $mode) === $data['watched'],
        };
```

</details>

### `snapshot()`

Runs the snapshot operation. Uses `watch()`.

```php
private function snapshot(array $paths, ECacheValidation $mode): array
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `array $paths` | See signature for accepted type and optional default. |
| `ECacheValidation $mode` | See signature for accepted type and optional default. |

Return contract: `array`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
if ($mode !== ECacheValidation::MODIFIED && $mode !== ECacheValidation::HASH) return [];
        $result = [];
        foreach ($paths as $path) $this->watch($path, $mode, $result, true);
        ksort($result);
        return $result;
```

</details>

### `watch()`

Runs the watch operation. Uses `watch()`.

```php
private function watch(string $path, ECacheValidation $mode, array &$result, bool $root = false): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $path` | See signature for accepted type and optional default. |
| `ECacheValidation $mode` | See signature for accepted type and optional default. |
| `array &$result` | See signature for accepted type and optional default. |
| `bool $root = false` | See signature for accepted type and optional default. |

Return contract: `void`.

Direct exception construction: `\RuntimeException`. Calls to collaborators can also propagate exceptions.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
clearstatcache(true, $path);
        if (is_link($path)) {
            $result[$path] = ['link' => readlink($path), 'target' => realpath($path)];
            // Do not recurse through directory links: package trees may contain cycles.
            if (!is_file($path) && !$root) return;
        }
        if (is_dir($path)) {
            $names = @scandir($path);
            if ($names === false) throw new \RuntimeException("Cannot scan watched directory: {$path}");
            $names = array_values(array_diff($names, ['.', '..']));
            $result[$path] = ($result[$path] ?? []) + ['directory' => $names];
            foreach ($names as $name) $this->watch(rtrim($path, DIRECTORY_SEPARATOR) . DIRECTORY_SEPARATOR . $name, $mode, $result);
        } elseif (is_file($path)) {
            $stat = @stat($path);
            if ($stat === false) throw new \RuntimeException("Cannot stat watched file: {$path}");
            $signature = ['mtime' => $stat['mtime'], 'ctime' => $stat['ctime'], 'size' => $stat['size']];
            if ($mode === ECacheValidation::HASH) {
                $hash = @hash_file('sha256', $path);
                if ($hash === false) throw new \RuntimeException("Cannot hash watched file: {$path}");
                $signature['hash'] = $hash;
            }
            $result[$path] = ($result[$path] ?? []) + $signature;
        } else $result[$path] = ['missing' => true];
```

</details>

## Example

The framework bootstrap supplies constants/autoloading. Variables such as $controller, $dispatcher, $db, and paths below represent dependencies already initialized by the caller.

```php
namespace vfs\cache;

use vfs\cache\enums\ECacheValidation;
use vfs\transient\enums\ETransientType;
use vfs\transient\interfaces\ITransientStorage;
use vfs\transient\TransientStorage;

// Integration helper: caller supplies the initialized component and inputs.
function useCachePool(\vfs\cache\CachePool $component, ECacheValidation $validation, array $watched): void
{
    $component->createConfig($validation, $watched);
}
```

For a complete feature workflow, see [Virtual filesystem guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Storage-And-Resources).
