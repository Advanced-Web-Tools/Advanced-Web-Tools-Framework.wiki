# `vfs\resource\ResourceCache`

[Core index](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Reference) · [Virtual filesystem guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Storage-And-Resources)

## Purpose

Stores/retrieves resource maps keyed by package and root path, with watched directory validation.

## How it works

Separate internal resource lookup, public HTTP asset access, persistent storage metadata, cache pools, and transient files. Resolving a physical resource internally does not make it publicly accessible. Storage middleware runs before delivery.

## Declaration and source

Source: [awt_src/classes/vfs/resource/ResourceCache.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/awt_src/classes/vfs/resource/ResourceCache.php) (declaration near line 8).

```php
class ResourceCache
```

Related contracts and collaborators (including the parent reference where available):

- [`vfs\cache\Cache`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Vfs-Cache-Cache)
- [`vfs\cache\enums\ECacheValidation`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Vfs-Cache-Enums-ECacheValidation)

## Properties, constants, and enum cases

These are members declared in this file. Inherited members are documented on the parent reference. A typed property without a declaration default is uninitialized until assigned; constructor/setup assignments may initialize it. Private/protected members are implementation details.

No properties, constants, or enum cases are declared directly.

## Methods

Signatures are copied from PHP declarations, including visibility, parameter types/defaults, and return types. Prose describes local behavior; expandable implementation blocks preserve exact conditions. Some older PHPDoc describes historical behavior—use the shown implementation and feature guide when they differ.

### `cache()`

Runs the cache operation.

```php
public static function cache(string $context, array $watch, array $content, string $root = PACKAGES): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $context` | See signature for accepted type and optional default. |
| `array $watch` | See signature for accepted type and optional default. |
| `array $content` | See signature for accepted type and optional default. |
| `string $root = PACKAGES` | See signature for accepted type and optional default. |

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$cache = new Cache();
        $cache->pool("resource")->createConfig(ECacheValidation::MODIFIED, $watch)->setCache(self::key($context, $root), $content);
```

</details>

### `get()`

Returns `Cache::get("resource", self::key($context, $root))`.

```php
public static function get(string $context, string $root = PACKAGES): array|bool
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $context` | See signature for accepted type and optional default. |
| `string $root = PACKAGES` | See signature for accepted type and optional default. |

Return contract: `array&#124;bool`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return Cache::get("resource", self::key($context, $root));
```

</details>

### `key()`

Returns `$context . '@' . hash('sha256', realpath($root) ?: rtrim($root, DIRECTORY_SEPARATOR))`.

```php
private static function key(string $context, string $root): string
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $context` | See signature for accepted type and optional default. |
| `string $root` | See signature for accepted type and optional default. |

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $context . '@' . hash('sha256', realpath($root) ?: rtrim($root, DIRECTORY_SEPARATOR));
```

</details>

## Example

The framework bootstrap supplies constants/autoloading. Variables such as $controller, $dispatcher, $db, and paths below represent dependencies already initialized by the caller.

```php
namespace vfs\resource;

use vfs\cache\Cache;
use vfs\cache\enums\ECacheValidation;

// Integration helper: caller supplies the initialized component and inputs.
function useResourceCache(\vfs\resource\ResourceCache $component, string $context, array $watch, array $content, string $root = PACKAGES): void
{
    \vfs\resource\ResourceCache::cache($context, $watch, $content, $root);
}
```

For a complete feature workflow, see [Virtual filesystem guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Storage-And-Resources).
