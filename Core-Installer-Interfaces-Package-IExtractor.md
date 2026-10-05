# `installer\interfaces\package\IExtractor`

[Core index](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Reference) · [Installation guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Modules)

## Purpose

Defines the IExtractor contract for interchangeable implementations. Its methods specify the required operations and PHP type constraints.

## How it works

The active CLI path uses installer/package classes and installer/interfaces/package contracts. Extraction and verification precede movement, database registration, data registration, and hooks. Installation spans filesystem and database operations; it is not one atomic cross-system transaction.

## Declaration and source

Source: [awt_src/classes/installer/interfaces/package/IExtractor.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/awt_src/classes/installer/interfaces/package/IExtractor.php) (declaration near line 6).

```php
interface IExtractor
```

Related contracts and collaborators (including the parent reference where available):

- [`packages\exceptions\RuntimeException`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Packages-Exceptions-RuntimeException)
- [`vfs\transient\interfaces\ITransientStorageEntry`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Vfs-Transient-Interfaces-ITransientStorageEntry)

## Properties, constants, and enum cases

These are members declared in this file. Inherited members are documented on the parent reference. A typed property without a declaration default is uninitialized until assigned; constructor/setup assignments may initialize it. Private/protected members are implementation details.

No properties, constants, or enum cases are declared directly.

## Methods

Signatures are copied from PHP declarations, including visibility, parameter types/defaults, and return types. Prose describes local behavior; expandable implementation blocks preserve exact conditions. Some older PHPDoc describes historical behavior—use the shown implementation and feature guide when they differ.

### `extract()`

Contract declaration: the implementation must supply this operation with the parameter and return types shown below.

```php
public function extract(): void
```

Return contract: `void`.

### `getZip()`

Contract declaration: the implementation must supply this operation with the parameter and return types shown below.

```php
public function getZip(): ZipArchive
```

Return contract: `ZipArchive`.

### `getTarget()`

Contract declaration: the implementation must supply this operation with the parameter and return types shown below.

```php
public function getTarget(): ITransientStorageEntry
```

Return contract: `ITransientStorageEntry`.

### `getDestination()`

Contract declaration: the implementation must supply this operation with the parameter and return types shown below.

```php
public function getDestination(): string
```

Return contract: `string`.

### `setTarget()`

Contract declaration: the implementation must supply this operation with the parameter and return types shown below.

```php
public function setTarget(ITransientStorageEntry $target): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `ITransientStorageEntry $target` | * @return void |

Return contract: `void`.

### `setDestination()`

Contract declaration: the implementation must supply this operation with the parameter and return types shown below.

```php
public function setDestination(string $destination): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $destination` | * @return void |

Return contract: `void`.

### `zipVerify()`

Contract declaration: the implementation must supply this operation with the parameter and return types shown below.

```php
public function zipVerify(): void
```

Return contract: `void`.

Source PHPDoc declares: `RuntimeException`. Refer to the implementation below for the actual branches.

## Example

The framework bootstrap supplies constants/autoloading. Variables such as $controller, $dispatcher, $db, and paths below represent dependencies already initialized by the caller.

```php
namespace installer\interfaces\package;

use packages\exceptions\RuntimeException;
use vfs\transient\interfaces\ITransientStorageEntry;
use ZipArchive;

// The caller supplies an initialized IExtractor implementation/instance.
function inspectIExtractor(\installer\interfaces\package\IExtractor $component): mixed
{
    return $component->getZip();
}
```

For a complete feature workflow, see [Installation guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Modules).
