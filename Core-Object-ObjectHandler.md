# `object\ObjectHandler`

[Core index](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Reference) · [Object creation guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Extending-The-Framework)

## Purpose

Discovers a class actually declared by a requested PHP file and optionally constructs an instance.

## How it works

ObjectFactory delays construction until create(), applies configured properties, then calls configured methods. ObjectHandler discovers classes declared by a file, including previously included files. ObjectCollection is an in-memory typed/indexed container.

## Declaration and source

Source: [awt_src/classes/object/ObjectHandler.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/awt_src/classes/object/ObjectHandler.php) (declaration near line 4).

```php
class ObjectHandler
```

## Properties, constants, and enum cases

These are members declared in this file. Inherited members are documented on the parent reference. A typed property without a declaration default is uninitialized until assigned; constructor/setup assignments may initialize it. Private/protected members are implementation details.

No properties, constants, or enum cases are declared directly.

## Methods

Signatures are copied from PHP declarations, including visibility, parameter types/defaults, and return types. Prose describes local behavior; expandable implementation blocks preserve exact conditions. Some older PHPDoc describes historical behavior—use the shown implementation and feature guide when they differ.

### `classFromFile()`

Select a class declared by this file, rather than a dependency it autoloaded.

```php
public static function classFromFile(string $filename): ?string
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $filename` | See signature for accepted type and optional default. |

Return contract: `?string`.

Direct exception construction: `\RuntimeException`. Calls to collaborators can also propagate exceptions.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$path = realpath($filename);
        if ($path === false || !is_file($path)) throw new \RuntimeException("File not found: {$filename}");
        include_once $path;
        foreach (get_declared_classes() as $class) {
            $reflection = new \ReflectionClass($class);
            if ($reflection->getFileName() === $path && !$reflection->isAbstract()) return $class;
        }
        return null;
```

</details>

### `createObjectFromFile()`

Runs the createObjectFromFile operation.

```php
public static function createObjectFromFile(string $filename): ?object
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $filename` | See signature for accepted type and optional default. |

Return contract: `?object`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$class = self::classFromFile($filename);
        return $class === null ? null : new $class();
```

</details>

## Example

The framework bootstrap supplies constants/autoloading. Variables such as $controller, $dispatcher, $db, and paths below represent dependencies already initialized by the caller.

```php
namespace object;

$className = \object\ObjectHandler::classFromFile($file);
$instance = \object\ObjectHandler::createObjectFromFile($file);
```

For a complete feature workflow, see [Object creation guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Extending-The-Framework).
