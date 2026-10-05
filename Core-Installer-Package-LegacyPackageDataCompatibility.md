# `installer\package\LegacyPackageDataCompatibility`

[Core index](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Reference) · [Installation guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Modules)

## Purpose

Preserves legacy awt_data records and package media locations alongside canonical storage entries.

## How it works

The active CLI path uses installer/package classes and installer/interfaces/package contracts. Extraction and verification precede movement, database registration, data registration, and hooks. Installation spans filesystem and database operations; it is not one atomic cross-system transaction.

## Declaration and source

Source: [awt_src/classes/installer/package/LegacyPackageDataCompatibility.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/awt_src/classes/installer/package/LegacyPackageDataCompatibility.php) (declaration near line 7).

```php
final readonly class LegacyPackageDataCompatibility
```

Related contracts and collaborators (including the parent reference where available):

- [`database\DatabaseManager`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Database-DatabaseManager)

## Properties, constants, and enum cases

These are members declared in this file. Inherited members are documented on the parent reference. A typed property without a declaration default is uninitialized until assigned; constructor/setup assignments may initialize it. Private/protected members are implementation details.

### `$database`

```php
private DatabaseManager $database = new DatabaseManager();
```

Declared default: `new DatabaseManager()`.

Constructor-promoted property: initialized from the corresponding constructor argument. A default on that argument applies when omitted.

Used by `register()`. These operations describe how the state is initialized, read, or changed.

## Methods

Signatures are copied from PHP declarations, including visibility, parameter types/defaults, and return types. Prose describes local behavior; expandable implementation blocks preserve exact conditions. Some older PHPDoc describes historical behavior—use the shown implementation and feature guide when they differ.

### `__construct()`

There is no additional constructor body. Any constructor-promoted parameters initialize their corresponding properties.

```php
public function __construct(private DatabaseManager $database = new DatabaseManager())
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `private DatabaseManager $database = new DatabaseManager()` | See signature for accepted type and optional default. |

Return contract: no explicit PHP return type.

### `register()`

Runs the register operation.

```php
public function register(string $source, int $packageId, string $packageName, array $manifest): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $source` | See signature for accepted type and optional default. |
| `int $packageId` | See signature for accepted type and optional default. |
| `string $packageName` | See signature for accepted type and optional default. |
| `array $manifest` | See signature for accepted type and optional default. |

Return contract: `void`.

Direct exception construction: `\RuntimeException`. Calls to collaborators can also propagate exceptions.

Direct effects visible in this implementation: filesystem writes/moves/deletes.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$urls = [];
        foreach (['audio', 'image', 'video', 'icon', 'other', 'document'] as $type) {
            $directory = $source . '/' . $type;
            if (!is_dir($directory)) continue;
            $iterator = new \RecursiveIteratorIterator(new \RecursiveDirectoryIterator($directory, \FilesystemIterator::SKIP_DOTS));
            foreach ($iterator as $file) {
                if (!$file->isFile()) continue;
                $name = substr($file->getPathname(), strlen($directory) + 1);
                $destination = DATA . "media/packages/{$type}/{$packageName}/{$name}";
                $parent = dirname($destination);
                if (!is_dir($parent) && !mkdir($parent, 0755, true) && !is_dir($parent)) {
                    throw new \RuntimeException("Cannot create legacy package data directory: {$parent}");
                }
                if (!copy($file->getPathname(), $destination)) throw new \RuntimeException("Cannot copy package data: {$name}");
                $this->database->table('awt_data')->insert([
                    'ownerType' => 'Package', 'ownerName' => $packageName, 'ownerId' => $packageId,
                    'dataType' => $type, 'dataName' => $name,
                ])->executeInsert();
                $urls[$name] = "/awt_data/media/packages/{$type}/{$packageName}/{$name}";
            }
        }
        $update = [];
        foreach (['icon', 'preview_image'] as $field) {
            if (isset($manifest[$field], $urls[$manifest[$field]])) $update[$field] = $urls[$manifest[$field]];
        }
        if ($update !== []) $this->database->table('awt_package')->where(['id' => $packageId])->update($update);
```

</details>

## Example

The framework bootstrap supplies constants/autoloading. Variables such as $controller, $dispatcher, $db, and paths below represent dependencies already initialized by the caller.

```php
namespace installer\package;

use database\DatabaseManager;

// Integration helper: caller supplies the initialized component and inputs.
function useLegacyPackageDataCompatibility(\installer\package\LegacyPackageDataCompatibility $component, string $source, int $packageId, string $packageName, array $manifest): void
{
    $component->register($source, $packageId, $packageName, $manifest);
}
```

For a complete feature workflow, see [Installation guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Modules).
