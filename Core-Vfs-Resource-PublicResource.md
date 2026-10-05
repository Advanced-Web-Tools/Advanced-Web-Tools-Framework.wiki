# `vfs\resource\PublicResource`

[Core index](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Reference) · [Virtual filesystem guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Storage-And-Resources)

## Purpose

Resolves an HTTP package asset path only when its real location and extension satisfy public resource rules.

## How it works

Separate internal resource lookup, public HTTP asset access, persistent storage metadata, cache pools, and transient files. Resolving a physical resource internally does not make it publicly accessible. Storage middleware runs before delivery.

## Declaration and source

Source: [awt_src/classes/vfs/resource/PublicResource.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/awt_src/classes/vfs/resource/PublicResource.php) (declaration near line 6).

```php
final class PublicResource
```

## Properties, constants, and enum cases

These are members declared in this file. Inherited members are documented on the parent reference. A typed property without a declaration default is uninitialized until assigned; constructor/setup assignments may initialize it. Private/protected members are implementation details.

### `EXTENSIONS`

```php
private const EXTENSIONS = ['json', 'txt', 'xml', 'html', 'htm', 'css', 'js', 'mjs', 'png', 'jpg', 'jpeg', 'gif', 'webp', 'svg', 'ico',
        'bmp', 'avif', 'tiff', 'mp4', 'webm', 'ogv', 'mov', 'mp3', 'wav', 'ogg', 'oga', 'aac', 'flac',
        'm4a', 'weba', 'woff', 'woff2', 'ttf', 'otf', 'eot', 'pdf'];
```

Declared value: `['json', 'txt', 'xml', 'html', 'htm', 'css', 'js', 'mjs', 'png', 'jpg', 'jpeg', 'gif', 'webp', 'svg', 'ico', 'bmp', 'avif', 'tiff', 'mp4', 'webm', 'ogv', 'mov', 'mp3', 'wav', 'ogg', 'oga', 'aac', 'flac', 'm4a', 'weba', 'woff', 'woff2', 'ttf', 'otf', 'eot', 'pdf']`.

### `DIRECTORIES`

```php
private const DIRECTORIES = ['assets', 'public', 'views/assets', 'data', 'css', 'js', 'images', 'fonts', 'videos', 'audio'];
```

Declared value: `['assets', 'public', 'views/assets', 'data', 'css', 'js', 'images', 'fonts', 'videos', 'audio']`.

## Methods

Signatures are copied from PHP declarations, including visibility, parameter types/defaults, and return types. Prose describes local behavior; expandable implementation blocks preserve exact conditions. Some older PHPDoc describes historical behavior—use the shown implementation and feature guide when they differ.

### `allows()`

Runs the allows operation.

```php
public static function allows(string $package, string $path, string $root = PACKAGES): bool
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $package` | See signature for accepted type and optional default. |
| `string $path` | See signature for accepted type and optional default. |
| `string $root = PACKAGES` | See signature for accepted type and optional default. |

Return contract: `bool`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$directory = realpath(rtrim($root, DIRECTORY_SEPARATOR) . DIRECTORY_SEPARATOR . $package);
        $file = realpath($path);
        if ($directory === false || $file === false || !is_file($file) || !is_readable($file)
            || !str_starts_with($file, $directory . DIRECTORY_SEPARATOR)) return false;
        $relative = str_replace(DIRECTORY_SEPARATOR, '/', substr($file, strlen($directory) + 1));
        foreach (explode('/', $relative) as $segment) if (str_starts_with($segment, '.')) return false;
        if (!in_array(strtolower(pathinfo($file, PATHINFO_EXTENSION)), self::EXTENSIONS, true)) return false;
        foreach (self::DIRECTORIES as $allowed) {
            if (str_starts_with($relative, $allowed . '/')) return true;
        }
        return false;
```

</details>

## Example

The framework bootstrap supplies constants/autoloading. Variables such as $controller, $dispatcher, $db, and paths below represent dependencies already initialized by the caller.

```php
namespace vfs\resource;

// Integration helper: caller supplies the initialized component and inputs.
function usePublicResource(\vfs\resource\PublicResource $component, string $package, string $path, string $root = PACKAGES): void
{
    \vfs\resource\PublicResource::allows($package, $path, $root);
}
```

For a complete feature workflow, see [Virtual filesystem guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Storage-And-Resources).
