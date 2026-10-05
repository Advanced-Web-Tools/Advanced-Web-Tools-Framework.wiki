# `vfs\resource\ResourceBuilder`

[Core index](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Reference) · [Virtual filesystem guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Storage-And-Resources)

## Purpose

Recursively builds package file maps while avoiding directory-link cycles.

## How it works

Separate internal resource lookup, public HTTP asset access, persistent storage metadata, cache pools, and transient files. Resolving a physical resource internally does not make it publicly accessible. Storage middleware runs before delivery.

## Declaration and source

Source: [awt_src/classes/vfs/resource/ResourceBuilder.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/awt_src/classes/vfs/resource/ResourceBuilder.php) (declaration near line 5).

```php
class ResourceBuilder
```

## Properties, constants, and enum cases

These are members declared in this file. Inherited members are documented on the parent reference. A typed property without a declaration default is uninitialized until assigned; constructor/setup assignments may initialize it. Private/protected members are implementation details.

### `$path`

```php
private string $path = PACKAGES;
```

Declared default: `PACKAGES`.

Constructor-promoted property: initialized from the corresponding constructor argument. A default on that argument applies when omitted.

Used by `build()`. These operations describe how the state is initialized, read, or changed.

## Methods

Signatures are copied from PHP declarations, including visibility, parameter types/defaults, and return types. Prose describes local behavior; expandable implementation blocks preserve exact conditions. Some older PHPDoc describes historical behavior—use the shown implementation and feature guide when they differ.

### `__construct()`

There is no additional constructor body. Any constructor-promoted parameters initialize their corresponding properties.

```php
public function __construct(private string $path = PACKAGES)
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `private string $path = PACKAGES` | See signature for accepted type and optional default. |

Return contract: no explicit PHP return type.

### `build()`

Returns `self::directoryIterator($this->path, true)`.

```php
public function build(): array
```

Return contract: `array`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return self::directoryIterator($this->path, true);
```

</details>

### `directoryIterator()`

Returns `self::scan($path, $recursive, [])`.

```php
public static function directoryIterator(string $path, bool $recursive = false): array
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $path` | See signature for accepted type and optional default. |
| `bool $recursive = false` | See signature for accepted type and optional default. |

Return contract: `array`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return self::scan($path, $recursive, []);
```

</details>

### `scan()`

Runs the scan operation.

```php
private static function scan(string $path, bool $recursive, array $ancestors): array
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $path` | See signature for accepted type and optional default. |
| `bool $recursive` | See signature for accepted type and optional default. |
| `array $ancestors` | See signature for accepted type and optional default. |

Return contract: `array`.

Direct exception construction: `exceptions\ResourceException`. Calls to collaborators can also propagate exceptions.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
if (!is_dir($path)) return [];
        $real = realpath($path);
        if ($real === false || isset($ancestors[$real])) return [];
        $ancestors[$real] = true;
        $names = @scandir($path);
        if ($names === false) throw new exceptions\ResourceException("Cannot scan resource directory: {$path}");
        $names = array_values(array_diff($names, ['.', '..']));
        if (!$recursive) return $names;
        $result = [];
        foreach ($names as $name) {
            $file = $path . DIRECTORY_SEPARATOR . $name;
            if (is_dir($file)) {
                // Descendant directory links are excluded from maps and cache watches.
                if (!is_link($file)) $result[$name] = self::scan($file, true, $ancestors);
            } elseif (is_file($file)) $result[$name] = $file;
        }
        return $result;
```

</details>

## Example

The framework bootstrap supplies constants/autoloading. Variables such as $controller, $dispatcher, $db, and paths below represent dependencies already initialized by the caller.

```php
namespace vfs\resource;

// Integration helper: caller supplies the initialized component and inputs.
function useResourceBuilder(\vfs\resource\ResourceBuilder $component): void
{
    $component->build();
}
```

For a complete feature workflow, see [Virtual filesystem guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Storage-And-Resources).
