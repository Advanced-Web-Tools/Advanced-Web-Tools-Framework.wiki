# `vfs\resource\Resource`

[Core index](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Reference) · [Virtual filesystem guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Storage-And-Resources)

## Purpose

Resolves internal package resource aliases to physical paths using package-aware cached directory maps.

## How it works

Separate internal resource lookup, public HTTP asset access, persistent storage metadata, cache pools, and transient files. Resolving a physical resource internally does not make it publicly accessible. Storage middleware runs before delivery.

## Declaration and source

Source: [awt_src/classes/vfs/resource/Resource.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/awt_src/classes/vfs/resource/Resource.php) (declaration near line 8).

```php
class Resource
```

Related contracts and collaborators (including the parent reference where available):

- [`vfs\resource\event\ContextRequestEvent`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Vfs-Resource-Event-ContextRequestEvent)
- [`vfs\resource\exceptions\ResourceException`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Vfs-Resource-Exceptions-ResourceException)

## Properties, constants, and enum cases

These are members declared in this file. Inherited members are documented on the parent reference. A typed property without a declaration default is uninitialized until assigned; constructor/setup assignments may initialize it. Private/protected members are implementation details.

### `$context`

```php
public string $context;
```

Used by `__construct()`, `parseAlias()`. These operations describe how the state is initialized, read, or changed.

### `$map`

```php
private array $map = [];
```

Declared default: `[]`.

Used by `buildResourceMap()`, `getResourceMap()`, `get()`. These operations describe how the state is initialized, read, or changed.

### `$path`

```php
private string $path;
```

Used by `__construct()`, `buildResourceMap()`, `get()`. These operations describe how the state is initialized, read, or changed.

## Methods

Signatures are copied from PHP declarations, including visibility, parameter types/defaults, and return types. Prose describes local behavior; expandable implementation blocks preserve exact conditions. Some older PHPDoc describes historical behavior—use the shown implementation and feature guide when they differ.

### `__construct()`

Initializes the instance and its dependencies. Constructor-promoted parameters also initialize the properties documented above.

```php
public function __construct(string $context = '', string $path = PACKAGES)
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $context = ''` | See signature for accepted type and optional default. |
| `string $path = PACKAGES` | See signature for accepted type and optional default. |

Return contract: no explicit PHP return type.

Direct exception construction: `ResourceException`. Calls to collaborators can also propagate exceptions.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
if ($context === '') {
            global $eventDispatcher;
            if (!isset($eventDispatcher)) throw new ResourceException('No resource context dispatcher is available.');
            $event = new ContextRequestEvent();
            $eventDispatcher->dispatch($event);
            $context = $event->context ?? '';
            if ($context === '') throw new ResourceException('No resource context was supplied.');
        }
        $this->context = $context;
        $this->path = rtrim($path, DIRECTORY_SEPARATOR);
```

</details>

### `buildResourceMap()`

Runs the buildResourceMap operation. Updates `$this->map`, `$this->map[$package]`. Returns this instance for chaining on the successful path.

```php
public function buildResourceMap(): self
```

Return contract: `self`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->map = [];
        foreach (ResourceBuilder::directoryIterator($this->path) as $package) {
            $directory = $this->path . DIRECTORY_SEPARATOR . $package;
            if (!is_dir($directory)) continue;
            $map = [$package => (new ResourceBuilder($directory))->build()];
            $this->map[$package] = $map[$package];
            ResourceCache::cache($package, [$directory], $map, $this->path);
        }
        return $this;
```

</details>

### `getResourceMap()`

Returns `$this->map`.

```php
public function getResourceMap(): array
```

Return contract: `array`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->map;
```

</details>

### `get()`

Resolve filename, relative/path, or Package:relative/path. Required resources throw when missing. Updates `$this->map`. Uses `parseAlias()`, `buildResourceMap()`, `findInArray()`.

```php
public function get(string $alias, bool $must = false): ?string
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $alias` | See signature for accepted type and optional default. |
| `bool $must = false` | See signature for accepted type and optional default. |

Return contract: `?string`.

Direct exception construction: `ResourceException`. Calls to collaborators can also propagate exceptions.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$parts = $this->parseAlias($alias);
        $found = null;
        if ($parts !== null) {
            [$package, $relative] = $parts;
            $cached = ResourceCache::get($package, $this->path);
            if (is_array($cached)) $this->map = $cached;
            else $this->buildResourceMap();
            $map = $this->map[$package] ?? [];
            if (!str_contains($relative, '/')) $found = $this->findInArray($map, $relative);
            else {
                $node = $map;
                foreach (explode('/', $relative) as $segment) {
                    if (!is_array($node) || !array_key_exists($segment, $node)) { $node = null; break; }
                    $node = $node[$segment];
                }
                if (is_string($node)) $found = $node;
            }
            if ($found !== null && !is_file($found)) $found = null;
        }
        if ($found === null && $must) throw new ResourceException("Resource not found: {$alias}");
        return $found;
```

</details>

### `findInArray()`

Runs the findInArray operation. Uses `findInArray()`.

```php
private function findInArray(array $array, string $name): ?string
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `array $array` | See signature for accepted type and optional default. |
| `string $name` | See signature for accepted type and optional default. |

Return contract: `?string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
if (isset($array[$name]) && is_string($array[$name])) return $array[$name];
        foreach ($array as $item) {
            if (is_array($item)) {
                $found = $this->findInArray($item, $name);
                if ($found !== null) return $found;
            }
        }
        return null;
```

</details>

### `parseAlias()`

Runs the parseAlias operation.

```php
private function parseAlias(string $alias): ?array
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $alias` | See signature for accepted type and optional default. |

Return contract: `?array`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$package = $this->context;
        if (str_contains($alias, ':')) {
            [$package, $alias] = explode(':', $alias, 2);
            $alias = ltrim($alias, '/');
        }
        if ($package === '' || str_contains($package, '/') || str_contains($package, '\\')
            || $package === '.' || $package === '..' || str_contains($package, "\0")) return null;
        if ($alias === '' || str_contains($alias, '\\') || str_contains($alias, "\0")) return null;
        foreach (explode('/', $alias) as $segment) {
            if ($segment === '' || $segment === '.' || $segment === '..') return null;
        }
        return [$package, $alias];
```

</details>

## Example

The framework bootstrap supplies constants/autoloading. Variables such as $controller, $dispatcher, $db, and paths below represent dependencies already initialized by the caller.

```php
namespace vfs\resource;

use vfs\resource\event\ContextRequestEvent;
use vfs\resource\exceptions\ResourceException;

$resources = new \vfs\resource\Resource('Hello');
$logoPath = $resources->get('views/assets/logo.png', must: true);
```

For a complete feature workflow, see [Virtual filesystem guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Storage-And-Resources).
