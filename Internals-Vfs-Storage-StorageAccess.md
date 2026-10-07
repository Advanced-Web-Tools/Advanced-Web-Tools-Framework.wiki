# vfs\storage\StorageAccess

[Framework Internals](Framework-Internals) · [Subsystem overview](Internals-Storage) · [Developer guide](Developer-Guide-Storage-and-Caching)

Source: [awt_src/classes/vfs/storage/StorageAccess.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/vfs/storage/StorageAccess.php) · Snapshot `8411f4287706`.

VFS includes package resource lookup, database-backed file metadata, filesystem collaborators, transient pools and persistent PHP-array caches.

## Imports and dependencies

```php
use middleware\IMiddleware;
```


## StorageAccess

### Declaration and architectural role

```php
final class StorageAccess
```


### Constants, enum cases, traits and properties

No own constants, enum cases, traits or property declarations. Inherited members are documented on the parent reference page.

### Method index

| Method | Signature |
| --- | --- |
| [authorize](#method-authorize) | `public static function authorize(StorageEntry $entry): void` |

<a id="method-authorize"></a>

### `authorize`

[Source line 9](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/vfs/storage/StorageAccess.php#L9)

```php
public static function authorize(StorageEntry $entry): void
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$entry` | `StorageEntry $entry` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


Return expressions (including local callbacks): `void. Explicit false denies access. if ($middleware->handle() === false) throw new StorageAccessDenied('Storage access denied.')`.

Explicit exceptions: `\LogicException`, `\RuntimeException`, `StorageAccessDenied`. The guards in the implementation below show when each is raised; exceptions from collaborators also propagate unless caught.

Failure handling catches `\Throwable`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public static function authorize(StorageEntry $entry): void
    {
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
    }
```


</details>

## Related types

- [middleware\IMiddleware](Internals-Middleware-IMiddleware)
