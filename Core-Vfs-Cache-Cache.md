# `vfs\cache\Cache`

[Core index](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Reference) · [Virtual filesystem guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Storage-And-Resources)

## Purpose

Static facade providing named CachePool instances and array cache get/set/delete operations.

## How it works

Separate internal resource lookup, public HTTP asset access, persistent storage metadata, cache pools, and transient files. Resolving a physical resource internally does not make it publicly accessible. Storage middleware runs before delivery.

## Declaration and source

Source: [awt_src/classes/vfs/cache/Cache.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/awt_src/classes/vfs/cache/Cache.php) (declaration near line 5).

```php
class Cache
```

## Properties, constants, and enum cases

These are members declared in this file. Inherited members are documented on the parent reference. A typed property without a declaration default is uninitialized until assigned; constructor/setup assignments may initialize it. Private/protected members are implementation details.

### `$pools`

```php
private static array $pools = [];
```

Declared default: `[]`.

Used by `pool()`. These operations describe how the state is initialized, read, or changed.

## Methods

Signatures are copied from PHP declarations, including visibility, parameter types/defaults, and return types. Prose describes local behavior; expandable implementation blocks preserve exact conditions. Some older PHPDoc describes historical behavior—use the shown implementation and feature guide when they differ.

### `pool()`

Runs the pool operation.

```php
public static function pool(string $name): CachePool
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $name` | See signature for accepted type and optional default. |

Return contract: `CachePool`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
if (!isset(self::$pools[$name])) {
            self::$pools[$name] = new CachePool($name);
        }

        return self::$pools[$name];
```

</details>

### `get()`

Returns `self::pool($pool)->getCache($key)`.

```php
public static function get(string $pool, string $key): bool|array
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $pool` | See signature for accepted type and optional default. |
| `string $key` | See signature for accepted type and optional default. |

Return contract: `bool&#124;array`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return self::pool($pool)->getCache($key);
```

</details>

### `set()`

Returns `self::pool($pool)->setCache($key, $data)`.

```php
public static function set(string $pool, string $key, array $data): CacheEntry
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $pool` | See signature for accepted type and optional default. |
| `string $key` | See signature for accepted type and optional default. |
| `array $data` | See signature for accepted type and optional default. |

Return contract: `CacheEntry`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return self::pool($pool)->setCache($key, $data);
```

</details>

### `delete()`

Returns `self::pool($pool)->deleteCache($key)`.

```php
public static function delete(string $pool, string $key): bool
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $pool` | See signature for accepted type and optional default. |
| `string $key` | See signature for accepted type and optional default. |

Return contract: `bool`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return self::pool($pool)->deleteCache($key);
```

</details>

## Example

The framework bootstrap supplies constants/autoloading. Variables such as $controller, $dispatcher, $db, and paths below represent dependencies already initialized by the caller.

```php
namespace vfs\cache;

\vfs\cache\Cache::set('hello', 'greeting', ['text' => 'Hello Ada']);
$payload = \vfs\cache\Cache::get('hello', 'greeting'); // array or false
```

For a complete feature workflow, see [Virtual filesystem guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Storage-And-Resources).
