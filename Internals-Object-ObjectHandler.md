# object\ObjectHandler

[Framework Internals](Framework-Internals) · [Subsystem overview](Internals-Objects) · [Developer guide](Developer-Guide-Events-and-Objects)

Source: [awt_src/classes/object/ObjectHandler.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/object/ObjectHandler.php) · Snapshot `8411f4287706`.

ObjectFactory configures lazy instances by file/class, constructor arguments, properties and ordered method calls. ObjectHandler chooses a concrete class declared by a file.

## ObjectHandler

### Declaration and architectural role

```php
class ObjectHandler
```


### Constants, enum cases, traits and properties

No own constants, enum cases, traits or property declarations. Inherited members are documented on the parent reference page.

### Method index

| Method | Signature |
| --- | --- |
| [classFromFile](#method-classfromfile) | `public static function classFromFile(string $filename): ?string` |
| [createObjectFromFile](#method-createobjectfromfile) | `public static function createObjectFromFile(string $filename): ?object` |

<a id="method-classfromfile"></a>

### `classFromFile`

[Source line 7](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/object/ObjectHandler.php#L7)

```php
public static function classFromFile(string $filename): ?string
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$filename` | `string $filename` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


Select a class declared by this file, rather than a dependency it autoloaded.

Return expressions (including local callbacks): `$class`; `null`.

Explicit exceptions: `\RuntimeException`. The guards in the implementation below show when each is raised; exceptions from collaborators also propagate unless caught.

External effects include `include_once`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
/** Select a class declared by this file, rather than a dependency it autoloaded. */
    public static function classFromFile(string $filename): ?string
    {
        $path = realpath($filename);
        if ($path === false || !is_file($path)) throw new \RuntimeException("File not found: {$filename}");
        include_once $path;
        foreach (get_declared_classes() as $class) {
            $reflection = new \ReflectionClass($class);
            if ($reflection->getFileName() === $path && !$reflection->isAbstract()) return $class;
        }
        return null;
    }
```


</details>

<a id="method-createobjectfromfile"></a>

### `createObjectFromFile`

[Source line 18](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/object/ObjectHandler.php#L18)

```php
public static function createObjectFromFile(string $filename): ?object
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$filename` | `string $filename` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


Return expressions (including local callbacks): `$class === null ? null : new $class()`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public static function createObjectFromFile(string $filename): ?object
    {
        $class = self::classFromFile($filename);
        return $class === null ? null : new $class();
    }
```


</details>
