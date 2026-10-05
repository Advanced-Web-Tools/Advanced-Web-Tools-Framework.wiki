# `installer\package\PackageMover`

[Core index](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Reference) · [Installation guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Modules)

## Purpose

Moves a staged package tree to its destination and handles intentional replacement paths.

## How it works

The active CLI path uses installer/package classes and installer/interfaces/package contracts. Extraction and verification precede movement, database registration, data registration, and hooks. Installation spans filesystem and database operations; it is not one atomic cross-system transaction.

**Historical duplicate:** this file declares the same namespace/name as a canonical installer file. The framework autoloader maps that name to the canonical path, not this nested tree. This page records the historical file separately; do not include both definitions in one process.

## Declaration and source

Source: [awt_src/classes/installer/interfaces/installer/package/PackageMover.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/awt_src/classes/installer/interfaces/installer/package/PackageMover.php) (declaration near line 8).

```php
class PackageMover implements IPackageMover
```

Related contracts and collaborators (including the parent reference where available):

- [`installer\interfaces\package\IPackageMover`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Installer-Interfaces-Package-IPackageMover)

## Properties, constants, and enum cases

These are members declared in this file. Inherited members are documented on the parent reference. A typed property without a declaration default is uninitialized until assigned; constructor/setup assignments may initialize it. Private/protected members are implementation details.

### `$source`

```php
private string $source;
```

Used by `__construct()`, `move()`, `getSource()`, `setSource()`, `scanDirectory()`. These operations describe how the state is initialized, read, or changed.

### `$destination`

```php
private string $destination;
```

Used by `__construct()`, `move()`, `getDestination()`, `setDestination()`. These operations describe how the state is initialized, read, or changed.

### `$scanned`

```php
private array $scanned;
```

Used by `__construct()`, `move()`, `scanDirectory()`. These operations describe how the state is initialized, read, or changed.

## Methods

Signatures are copied from PHP declarations, including visibility, parameter types/defaults, and return types. Prose describes local behavior; expandable implementation blocks preserve exact conditions. Some older PHPDoc describes historical behavior—use the shown implementation and feature guide when they differ.

### `__construct()`

Initializes the instance and its dependencies. Constructor-promoted parameters also initialize the properties documented above.

```php
public function __construct(string $source, string $destination)
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $source` | See signature for accepted type and optional default. |
| `string $destination` | See signature for accepted type and optional default. |

Return contract: no explicit PHP return type.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->source = $source;
        $this->destination = $destination;
        $this->scanned = [
            "directories" => [],
            "files" => []
        ];
```

</details>

### `move()`

Runs the move operation. Uses `scanDirectory()`.

```php
public function move(): void
```

Return contract: `void`.

Direct exception construction: `RuntimeException`. Calls to collaborators can also propagate exceptions.

Direct effects visible in this implementation: filesystem writes/moves/deletes.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
if (!is_dir($this->source)) {
            throw new RuntimeException("Source directory does not exist: {$this->source}");
        }

        if (!is_dir($this->destination)) {
            throw new RuntimeException("Destination directory does not exist: {$this->destination}");
        }

        $this->scanDirectory($this->source);

        foreach ($this->scanned["directories"] as $dir) {
            $destDir = $this->destination . DIRECTORY_SEPARATOR . $dir;
            if (!is_dir($destDir) && !mkdir($destDir, 0755, true) && !is_dir($destDir)) {
                throw new RuntimeException("Failed to create directory: {$destDir}");
            }
        }

        foreach ($this->scanned["files"] as $file) {
            $srcFile = $this->source . DIRECTORY_SEPARATOR . $file;
            $destFile = $this->destination . DIRECTORY_SEPARATOR . $file;
            if (!rename($srcFile, $destFile)) {
                throw new RuntimeException("Failed to move file from {$srcFile} to {$destFile}");
            }
        }

        foreach (array_reverse($this->scanned["directories"]) as $dir) {
            rmdir($this->source . DIRECTORY_SEPARATOR . $dir);
        }
        rmdir($this->source);
```

</details>

### `getSource()`

Returns `$this->source`.

```php
public function getSource(): string
```

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->source;
```

</details>

### `getDestination()`

Returns `$this->destination`.

```php
public function getDestination(): string
```

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->destination;
```

</details>

### `setSource()`

Runs the setSource operation. Updates `$this->source`.

```php
public function setSource(string $source): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $source` | See signature for accepted type and optional default. |

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->source = $source;
```

</details>

### `setDestination()`

Runs the setDestination operation. Updates `$this->destination`.

```php
public function setDestination(string $destination): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $destination` | See signature for accepted type and optional default. |

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->destination = $destination;
```

</details>

### `scanDirectory()`

Runs the scanDirectory operation. Updates `$this->scanned["directories"][]`, `$this->scanned["files"][]`. Uses `scanDirectory()`.

```php
private function scanDirectory(string $dir): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $dir` | See signature for accepted type and optional default. |

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$scan = scandir($dir);
        unset($scan[0], $scan[1]);

        foreach($scan as $entry) {
            $fullPath = $dir . DIRECTORY_SEPARATOR . $entry;
            $relativePath = substr($fullPath, strlen($this->source) + 1);

            if(is_dir($fullPath)) {
                $this->scanned["directories"][] = $relativePath;
                $this->scanDirectory($fullPath);
            } else {
                $this->scanned["files"][] = $relativePath;
            }
        }
```

</details>

## Example

The framework bootstrap supplies constants/autoloading. Variables such as $controller, $dispatcher, $db, and paths below represent dependencies already initialized by the caller.

```php
namespace installer\package;

use installer\interfaces\package\IPackageMover;
use RuntimeException;

// The caller supplies an initialized PackageMover implementation/instance.
function inspectPackageMover(\installer\package\PackageMover $component): mixed
{
    return $component->getSource();
}
```

For a complete feature workflow, see [Installation guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Modules).
