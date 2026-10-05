# `installer\package\Extractor`

[Core index](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Reference) · [Installation guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Modules)

## Purpose

Extracts a package archive to a staging destination after validating archive entries.

## How it works

The active CLI path uses installer/package classes and installer/interfaces/package contracts. Extraction and verification precede movement, database registration, data registration, and hooks. Installation spans filesystem and database operations; it is not one atomic cross-system transaction.

**Historical duplicate:** this file declares the same namespace/name as a canonical installer file. The framework autoloader maps that name to the canonical path, not this nested tree. This page records the historical file separately; do not include both definitions in one process.

## Declaration and source

Source: [awt_src/classes/installer/interfaces/installer/package/Extractor.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/awt_src/classes/installer/interfaces/installer/package/Extractor.php) (declaration near line 10).

```php
class Extractor implements IExtractor
```

Related contracts and collaborators (including the parent reference where available):

- [`installer\interfaces\package\IExtractor`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Installer-Interfaces-Package-IExtractor)
- [`vfs\transient\interfaces\ITransientStorageEntry`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Vfs-Transient-Interfaces-ITransientStorageEntry)

## Properties, constants, and enum cases

These are members declared in this file. Inherited members are documented on the parent reference. A typed property without a declaration default is uninitialized until assigned; constructor/setup assignments may initialize it. Private/protected members are implementation details.

### `$zip`

```php
private ZipArchive $zip;
```

Constructor-promoted property: initialized from the corresponding constructor argument. A default on that argument applies when omitted.

Used by `extract()`, `getZip()`, `zipVerify()`. These operations describe how the state is initialized, read, or changed.

### `$target`

```php
private ITransientStorageEntry $target;
```

Constructor-promoted property: initialized from the corresponding constructor argument. A default on that argument applies when omitted.

Used by `extract()`, `getTarget()`, `setTarget()`. These operations describe how the state is initialized, read, or changed.

### `$destination`

```php
private string $destination;
```

Constructor-promoted property: initialized from the corresponding constructor argument. A default on that argument applies when omitted.

Used by `extract()`, `getDestination()`, `setDestination()`, `makeDestination()`. These operations describe how the state is initialized, read, or changed.

## Methods

Signatures are copied from PHP declarations, including visibility, parameter types/defaults, and return types. Prose describes local behavior; expandable implementation blocks preserve exact conditions. Some older PHPDoc describes historical behavior—use the shown implementation and feature guide when they differ.

### `__construct()`

There is no additional constructor body. Any constructor-promoted parameters initialize their corresponding properties.

```php
public function __construct(
        private ZipArchive $zip,
        private ITransientStorageEntry $target,
        private string $destination
    )
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `private ZipArchive $zip` | See signature for accepted type and optional default. |
| `private ITransientStorageEntry $target` | See signature for accepted type and optional default. |
| `private string $destination` | See signature for accepted type and optional default. |

Return contract: no explicit PHP return type.

### `extract()`

Runs the extract operation. Updates `$this->destination`. Uses `makeDestination()`, `zipVerify()`.

```php
public function extract(): void
```

Return contract: `void`.

Source PHPDoc declares: `\packages\exceptions\RuntimeException`. Refer to the implementation below for the actual branches.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->destination .= hash("md5", $this->target->getName());
        $this->makeDestination();

        $this->zip->open($this->target->getPath());
        $this->zipVerify();

        $this->zip->extractTo($this->destination);
```

</details>

### `getZip()`

Returns `$this->zip`.

```php
public function getZip(): ZipArchive
```

Return contract: `ZipArchive`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->zip;
```

</details>

### `getTarget()`

Returns `$this->target`.

```php
public function getTarget(): ITransientStorageEntry
```

Return contract: `ITransientStorageEntry`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->target;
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

### `setTarget()`

Runs the setTarget operation. Updates `$this->target`.

```php
public function setTarget(ITransientStorageEntry $target): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `ITransientStorageEntry $target` | See signature for accepted type and optional default. |

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->target = $target;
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

### `zipVerify()`

Runs the zipVerify operation.

```php
public function zipVerify(): void
```

Return contract: `void`.

Direct exception construction: `RuntimeException`. Calls to collaborators can also propagate exceptions.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
if($this->zip->status !== ZipArchive::ER_OK){
            throw new RuntimeException("There was an error extracting the package. ZIP status: {$this->zip->status}");
        }
```

</details>

### `makeDestination()`

Runs the makeDestination operation.

```php
private function makeDestination(): void
```

Return contract: `void`.

Direct exception construction: `RuntimeException`. Calls to collaborators can also propagate exceptions.

Direct effects visible in this implementation: filesystem writes/moves/deletes.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
if(!is_dir($this->destination) && !mkdir($concurrentDirectory = $this->destination, 0755, true) && !is_dir($concurrentDirectory)) {
            throw new RuntimeException(sprintf('Directory "%s" was not created', $concurrentDirectory));
        }
```

</details>

## Example

The framework bootstrap supplies constants/autoloading. Variables such as $controller, $dispatcher, $db, and paths below represent dependencies already initialized by the caller.

```php
namespace installer\package;

use installer\interfaces\package\IExtractor;
use RuntimeException;
use vfs\transient\interfaces\ITransientStorageEntry;
use ZipArchive;

// The caller supplies an initialized Extractor implementation/instance.
function inspectExtractor(\installer\package\Extractor $component): mixed
{
    return $component->getZip();
}
```

For a complete feature workflow, see [Installation guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Modules).
