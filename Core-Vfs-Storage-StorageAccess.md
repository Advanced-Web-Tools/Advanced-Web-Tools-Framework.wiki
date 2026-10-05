# `vfs\storage\StorageAccess`

[Core index](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Reference) · [Virtual filesystem guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Storage-And-Resources)

## Purpose

Resolves and runs a stored middleware class before file delivery; failed authorization prevents delivery.

## How it works

Separate internal resource lookup, public HTTP asset access, persistent storage metadata, cache pools, and transient files. Resolving a physical resource internally does not make it publicly accessible. Storage middleware runs before delivery.

## Declaration and source

Source: [awt_src/classes/vfs/storage/StorageAccess.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/awt_src/classes/vfs/storage/StorageAccess.php) (declaration near line 7).

```php
final class StorageAccess
```

Related contracts and collaborators (including the parent reference where available):

- [`middleware\IMiddleware`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Middleware-IMiddleware)

## Properties, constants, and enum cases

These are members declared in this file. Inherited members are documented on the parent reference. A typed property without a declaration default is uninitialized until assigned; constructor/setup assignments may initialize it. Private/protected members are implementation details.

No properties, constants, or enum cases are declared directly.

## Methods

Signatures are copied from PHP declarations, including visibility, parameter types/defaults, and return types. Prose describes local behavior; expandable implementation blocks preserve exact conditions. Some older PHPDoc describes historical behavior—use the shown implementation and feature guide when they differ.

### `authorize()`

Runs the authorize operation.

```php
public static function authorize(StorageEntry $entry): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `StorageEntry $entry` | See signature for accepted type and optional default. |

Return contract: `void`.

Direct exception construction: `\LogicException`, `\RuntimeException`, `StorageAccessDenied`. Calls to collaborators can also propagate exceptions.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$class = $entry->getMiddleware();
        if ($class === null || $class === '') return;
        try {
            if (!class_exists($class) || !is_subclass_of($class, IMiddleware::class)) {
                throw new \LogicException('Storage middleware must implement IMiddleware.');
            }
            $middleware = new $class();
        } catch (\Throwable $e) {
            throw new \RuntimeException('Unable to resolve storage middleware.', previous: $e);
        }
        // Existing middleware may redirect, throw, or return void. Explicit false denies access.
        if ($middleware->handle() === false) throw new StorageAccessDenied('Storage access denied.');
```

</details>

## Example

The framework bootstrap supplies constants/autoloading. Variables such as $controller, $dispatcher, $db, and paths below represent dependencies already initialized by the caller.

```php
namespace vfs\storage;

use middleware\IMiddleware;

// Integration helper: caller supplies the initialized component and inputs.
function useStorageAccess(\vfs\storage\StorageAccess $component, StorageEntry $entry): void
{
    \vfs\storage\StorageAccess::authorize($entry);
}
```

For a complete feature workflow, see [Virtual filesystem guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Storage-And-Resources).
