# vfs\storage\FileName

[Framework Internals](Framework-Internals) · [Subsystem overview](Internals-Storage) · [Developer guide](Developer-Guide-Storage-and-Caching)

Source: [awt_src/classes/vfs/storage/FileName.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/vfs/storage/FileName.php) · Snapshot `8411f4287706`.

VFS includes package resource lookup, database-backed file metadata, filesystem collaborators, transient pools and persistent PHP-array caches.

## FileName

### Declaration and architectural role

```php
final class FileName
```


### Constants, enum cases, traits and properties

No own constants, enum cases, traits or property declarations. Inherited members are documented on the parent reference page.

### Method index

| Method | Signature |
| --- | --- |
| [unique](#method-unique) | `public static function unique(string $directory, string $source): string` |

<a id="method-unique"></a>

### `unique`

[Source line 7](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/vfs/storage/FileName.php#L7)

```php
public static function unique(string $directory, string $source): string
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$directory` | `string $directory` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |
| `$source` | `string $source` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


Return expressions (including local callbacks): `rtrim($directory, DIRECTORY_SEPARATOR) . DIRECTORY_SEPARATOR . bin2hex(random_bytes(24)) . ($extension === '' ? '' : '.' . $extension)`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public static function unique(string $directory, string $source): string
    {
        $extension = pathinfo($source, PATHINFO_EXTENSION);
        return rtrim($directory, DIRECTORY_SEPARATOR) . DIRECTORY_SEPARATOR . bin2hex(random_bytes(24))
            . ($extension === '' ? '' : '.' . $extension);
    }
```


</details>
