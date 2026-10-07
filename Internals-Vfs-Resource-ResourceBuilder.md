# vfs\resource\ResourceBuilder

[Framework Internals](Framework-Internals) · [Subsystem overview](Internals-Storage) · [Developer guide](Developer-Guide-Storage-and-Caching)

Source: [awt_src/classes/vfs/resource/ResourceBuilder.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/vfs/resource/ResourceBuilder.php) · Snapshot `8411f4287706`.

VFS includes package resource lookup, database-backed file metadata, filesystem collaborators, transient pools and persistent PHP-array caches.

## ResourceBuilder

### Declaration and architectural role

```php
class ResourceBuilder
```


### Constants, enum cases, traits and properties

Declarations below preserve visibility, type, default and modifiers exactly. A typed property without an initializer remains uninitialized until its constructor or another method assigns it. Mutable fields belong to this instance unless marked `static`; readonly fields can be initialized once. Constructor-promoted properties are also listed below.

| Member | Declaration | Purpose or source contract |
| --- | --- | --- |
| Constructor-promoted | `public function __construct(private string $path = PACKAGES)` | Initialized from the constructor argument; default expression is evaluated when the argument is omitted. |

### Method index

| Method | Signature |
| --- | --- |
| [__construct](#method-__construct) | `public function __construct(private string $path = PACKAGES)` |
| [build](#method-build) | `public function build(): array` |
| [directoryIterator](#method-directoryiterator) | `public static function directoryIterator(string $path, bool $recursive = false): array` |
| [scan](#method-scan) | `private static function scan(string $path, bool $recursive, array $ancestors): array` |

<a id="method-__construct"></a>

### `__construct`

[Source line 7](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/vfs/resource/ResourceBuilder.php#L7)

```php
public function __construct(private string $path = PACKAGES);
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$path` | `private string $path = PACKAGES` | Filesystem or route path as defined by the owning component; no universal path normalization is implied. |


Concrete no-op/default hook: this method performs no work. Override it where the lifecycle or extension contract calls for behavior.

<a id="method-build"></a>

### `build`

[Source line 8](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/vfs/resource/ResourceBuilder.php#L8)

```php
public function build(): array
```


Return expressions (including local callbacks): `self::directoryIterator($this->path, true)`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function build(): array { return self::directoryIterator($this->path, true); }
```


</details>

<a id="method-directoryiterator"></a>

### `directoryIterator`

[Source line 10](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/vfs/resource/ResourceBuilder.php#L10)

```php
public static function directoryIterator(string $path, bool $recursive = false): array
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$path` | `string $path` | Filesystem or route path as defined by the owning component; no universal path normalization is implied. |
| `$recursive` | `bool $recursive = false` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


Return expressions (including local callbacks): `self::scan($path, $recursive, [])`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public static function directoryIterator(string $path, bool $recursive = false): array
    {
        return self::scan($path, $recursive, []);
    }
```


</details>

<a id="method-scan"></a>

### `scan`

[Source line 15](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/vfs/resource/ResourceBuilder.php#L15)

```php
private static function scan(string $path, bool $recursive, array $ancestors): array
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$path` | `string $path` | Filesystem or route path as defined by the owning component; no universal path normalization is implied. |
| `$recursive` | `bool $recursive` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |
| `$ancestors` | `array $ancestors` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


Return expressions (including local callbacks): `[]`; `$names`; `$result`.

Explicit exceptions: `exceptions\ResourceException`. The guards in the implementation below show when each is raised; exceptions from collaborators also propagate unless caught.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
private static function scan(string $path, bool $recursive, array $ancestors): array
    {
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
    }
```


</details>
