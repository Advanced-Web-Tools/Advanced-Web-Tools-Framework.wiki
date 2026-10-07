# vfs\resource\ResourceCache

[Framework Internals](Framework-Internals) · [Subsystem overview](Internals-Storage) · [Developer guide](Developer-Guide-Storage-and-Caching)

Source: [awt_src/classes/vfs/resource/ResourceCache.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/vfs/resource/ResourceCache.php) · Snapshot `8411f4287706`.

VFS includes package resource lookup, database-backed file metadata, filesystem collaborators, transient pools and persistent PHP-array caches.

## Imports and dependencies

```php
use vfs\cache\Cache;
use vfs\cache\enums\ECacheValidation;
```


## ResourceCache

### Declaration and architectural role

```php
class ResourceCache
```


### Constants, enum cases, traits and properties

No own constants, enum cases, traits or property declarations. Inherited members are documented on the parent reference page.

### Method index

| Method | Signature |
| --- | --- |
| [cache](#method-cache) | `public static function cache(string $context, array $watch, array $content, string $root = PACKAGES): void` |
| [get](#method-get) | `public static function get(string $context, string $root = PACKAGES): array\|bool` |
| [delete](#method-delete) | `public static function delete(string $context, string $root = PACKAGES): bool` |
| [key](#method-key) | `private static function key(string $context, string $root): string` |

<a id="method-cache"></a>

### `cache`

[Source line 10](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/vfs/resource/ResourceCache.php#L10)

```php
public static function cache(string $context, array $watch, array $content, string $root = PACKAGES): void
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$context` | `string $context` | Package context object or package name according to the declared type. |
| `$watch` | `array $watch` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |
| `$content` | `array $content` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |
| `$root` | `string $root = PACKAGES` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


Computes or delegates the operation shown below; no explicit receiver property assignment or throw occurs in this method.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public static function cache(string $context, array $watch, array $content, string $root = PACKAGES): void
    {
        $cache = new Cache();
        $cache->pool("resource")->createConfig(ECacheValidation::MODIFIED, $watch)->setCache(self::key($context, $root), $content);
    }
```


</details>

<a id="method-get"></a>

### `get`

[Source line 16](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/vfs/resource/ResourceCache.php#L16)

```php
public static function get(string $context, string $root = PACKAGES): array|bool
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$context` | `string $context` | Package context object or package name according to the declared type. |
| `$root` | `string $root = PACKAGES` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


Return expressions (including local callbacks): `Cache::get("resource", self::key($context, $root))`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public static function get(string $context, string $root = PACKAGES): array|bool
    {
        return Cache::get("resource", self::key($context, $root));
    }
```


</details>

<a id="method-delete"></a>

### `delete`

[Source line 22](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/vfs/resource/ResourceCache.php#L22)

```php
public static function delete(string $context, string $root = PACKAGES): bool
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$context` | `string $context` | Package context object or package name according to the declared type. |
| `$root` | `string $root = PACKAGES` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


Remove the package resource map; an absent map is already clean.

Return expressions (including local callbacks): `Cache::pool('resource')->deleteCache(self::key($context, $root), true)`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
/** Remove the package resource map; an absent map is already clean. */
    public static function delete(string $context, string $root = PACKAGES): bool
    {
        return Cache::pool('resource')->deleteCache(self::key($context, $root), true);
    }
```


</details>

<a id="method-key"></a>

### `key`

[Source line 27](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/vfs/resource/ResourceCache.php#L27)

```php
private static function key(string $context, string $root): string
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$context` | `string $context` | Package context object or package name according to the declared type. |
| `$root` | `string $root` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


Return expressions (including local callbacks): `$context . '@' . hash('sha256', realpath($root) ?: rtrim($root, DIRECTORY_SEPARATOR))`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
private static function key(string $context, string $root): string
    {
        return $context . '@' . hash('sha256', realpath($root) ?: rtrim($root, DIRECTORY_SEPARATOR));
    }
```


</details>

## Related types

- [vfs\cache\Cache](Internals-Vfs-Cache-Cache)

- [vfs\cache\enums\ECacheValidation](Internals-Vfs-Cache-Enums-ECacheValidation)
