# vfs\cache\Cache

[Framework Internals](Framework-Internals) · [Subsystem overview](Internals-Storage) · [Developer guide](Developer-Guide-Storage-and-Caching)

Source: [awt_src/classes/vfs/cache/Cache.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/vfs/cache/Cache.php) · Snapshot `8411f4287706`.

VFS includes package resource lookup, database-backed file metadata, filesystem collaborators, transient pools and persistent PHP-array caches.

## Cache

### Declaration and architectural role

```php
class Cache
```


### Constants, enum cases, traits and properties

Declarations below preserve visibility, type, default and modifiers exactly. A typed property without an initializer remains uninitialized until its constructor or another method assigns it. Mutable fields belong to this instance unless marked `static`; readonly fields can be initialized once. Constructor-promoted properties are also listed below.

| Member | Declaration | Purpose or source contract |
| --- | --- | --- |
| $pools | `private static array $pools = [];` | Used by `pool()`. |

### Method index

| Method | Signature |
| --- | --- |
| [pool](#method-pool) | `public static function pool(string $name): CachePool` |
| [get](#method-get) | `public static function get(string $pool, string $key): bool\|array` |
| [set](#method-set) | `public static function set(string $pool, string $key, array $data): CacheEntry` |
| [delete](#method-delete) | `public static function delete(string $pool, string $key): bool` |

<a id="method-pool"></a>

### `pool`

[Source line 9](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/vfs/cache/Cache.php#L9)

```php
public static function pool(string $name): CachePool
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$name` | `string $name` | Named key/label selected by this API; its exact scope is shown by the implementation trace. |


Return expressions (including local callbacks): `self::$pools[$name]`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public static function pool(string $name): CachePool
    {
        if (!isset(self::$pools[$name])) {
            self::$pools[$name] = new CachePool($name);
        }

        return self::$pools[$name];
    }
```


</details>

<a id="method-get"></a>

### `get`

[Source line 18](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/vfs/cache/Cache.php#L18)

```php
public static function get(string $pool, string $key): bool|array
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$pool` | `string $pool` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |
| `$key` | `string $key` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


Return expressions (including local callbacks): `self::pool($pool)->getCache($key)`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public static function get(string $pool, string $key): bool|array
    {
        return self::pool($pool)->getCache($key);
    }
```


</details>

<a id="method-set"></a>

### `set`

[Source line 23](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/vfs/cache/Cache.php#L23)

```php
public static function set(string $pool, string $key, array $data): CacheEntry
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$pool` | `string $pool` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |
| `$key` | `string $key` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |
| `$data` | `array $data` | Input data array or payload; see allowed fields and validation guards below. |


Return expressions (including local callbacks): `self::pool($pool)->setCache($key, $data)`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public static function set(string $pool, string $key, array $data): CacheEntry
    {
        return self::pool($pool)->setCache($key, $data);
    }
```


</details>

<a id="method-delete"></a>

### `delete`

[Source line 28](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/vfs/cache/Cache.php#L28)

```php
public static function delete(string $pool, string $key): bool
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$pool` | `string $pool` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |
| `$key` | `string $key` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


Return expressions (including local callbacks): `self::pool($pool)->deleteCache($key)`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public static function delete(string $pool, string $key): bool
    {
        return self::pool($pool)->deleteCache($key);
    }
```


</details>
