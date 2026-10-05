# `installer\package\VerifyStructure`

[Core index](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Reference) · [Installation guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Modules)

## Purpose

Checks the extracted package layout required by the installer.

## How it works

The active CLI path uses installer/package classes and installer/interfaces/package contracts. Extraction and verification precede movement, database registration, data registration, and hooks. Installation spans filesystem and database operations; it is not one atomic cross-system transaction.

**Historical duplicate:** this file declares the same namespace/name as a canonical installer file. The framework autoloader maps that name to the canonical path, not this nested tree. This page records the historical file separately; do not include both definitions in one process.

## Declaration and source

Source: [awt_src/classes/installer/interfaces/installer/package/VerifyStructure.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/awt_src/classes/installer/interfaces/installer/package/VerifyStructure.php) (declaration near line 8).

```php
class VerifyStructure implements IVerifyStructure
```

Related contracts and collaborators (including the parent reference where available):

- [`installer\interfaces\package\IVerifyStructure`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Installer-Interfaces-Package-IVerifyStructure)

## Properties, constants, and enum cases

These are members declared in this file. Inherited members are documented on the parent reference. A typed property without a declaration default is uninitialized until assigned; constructor/setup assignments may initialize it. Private/protected members are implementation details.

### `$required`

```php
private array $required;
```

Used by `addFile()`, `addDirectory()`, `verify()`. These operations describe how the state is initialized, read, or changed.

### `$scanned`

```php
private array $scanned;
```

Used by `__construct()`, `verify()`, `scanDirectory()`. These operations describe how the state is initialized, read, or changed.

### `$root`

```php
private readonly string $root;
```

Constructor-promoted property: initialized from the corresponding constructor argument. A default on that argument applies when omitted.

Used by `verify()`, `generateStructure()`, `scanDirectory()`. These operations describe how the state is initialized, read, or changed.

## Methods

Signatures are copied from PHP declarations, including visibility, parameter types/defaults, and return types. Prose describes local behavior; expandable implementation blocks preserve exact conditions. Some older PHPDoc describes historical behavior—use the shown implementation and feature guide when they differ.

### `__construct()`

Initializes the instance and its dependencies. Constructor-promoted parameters also initialize the properties documented above.

```php
public function __construct(
        private readonly string $root
    )
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `private readonly string $root` | See signature for accepted type and optional default. |

Return contract: no explicit PHP return type.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->scanned = [
            "directories" => [],
            "files" => []
        ];
```

</details>

### `addFile()`

Runs the addFile operation. Updates `$this->required["files"][]`. Returns this instance for chaining on the successful path.

```php
public function addFile(string $file): IVerifyStructure
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $file` | See signature for accepted type and optional default. |

Return contract: `IVerifyStructure`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->required["files"][] = $file;
        return $this;
```

</details>

### `addDirectory()`

Runs the addDirectory operation. Updates `$this->required["directories"][]`. Returns this instance for chaining on the successful path.

```php
public function addDirectory(string $dir): IVerifyStructure
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $dir` | See signature for accepted type and optional default. |

Return contract: `IVerifyStructure`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->required["directories"][] = $dir;
        return $this;
```

</details>

### `verify()`

Runs the verify operation. Uses `generateStructure()`.

```php
public function verify(): bool
```

Return contract: `bool`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->generateStructure();

        foreach ($this->required["files"] ?? [] as $file) {
            if (!in_array($file, $this->scanned["files"], true)
                || !is_readable($this->root . DIRECTORY_SEPARATOR . $file)) {
                return false;
            }
        }

        foreach ($this->required["directories"] ?? [] as $dir) {
            if (!in_array($dir, $this->scanned["directories"], true)) {
                return false;
            }
        }

        return true;
```

</details>

### `generateStructure()`

Runs the generateStructure operation. Uses `scanDirectory()`.

```php
private function generateStructure(): void
```

Return contract: `void`.

Direct exception construction: `RuntimeException`. Calls to collaborators can also propagate exceptions.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
if(!is_dir($this->root)) {
            throw new RuntimeException("Root directory of the package does not exist. $this->root");
        }

        $this->scanDirectory($this->root);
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
            $relativePath = substr($fullPath, strlen($this->root) + 1);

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

use installer\interfaces\package\IVerifyStructure;
use RuntimeException;

// Integration helper: caller supplies the initialized component and inputs.
function useVerifyStructure(\installer\package\VerifyStructure $component, string $file): void
{
    $component->addFile($file);
}
```

For a complete feature workflow, see [Installation guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Modules).
