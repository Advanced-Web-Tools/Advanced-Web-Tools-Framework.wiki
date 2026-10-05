# `installer\interfaces\package\IPackageStorageTreeGenerator`

[Core index](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Reference) · [Installation guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Modules)

## Purpose

Defines the IPackageStorageTreeGenerator contract for interchangeable implementations. Its methods specify the required operations and PHP type constraints.

## How it works

The active CLI path uses installer/package classes and installer/interfaces/package contracts. Extraction and verification precede movement, database registration, data registration, and hooks. Installation spans filesystem and database operations; it is not one atomic cross-system transaction.

## Declaration and source

Source: [awt_src/classes/installer/interfaces/package/IPackageStorageTreeGenerator.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/awt_src/classes/installer/interfaces/package/IPackageStorageTreeGenerator.php) (declaration near line 5).

```php
interface IPackageStorageTreeGenerator
```

## Properties, constants, and enum cases

These are members declared in this file. Inherited members are documented on the parent reference. A typed property without a declaration default is uninitialized until assigned; constructor/setup assignments may initialize it. Private/protected members are implementation details.

No properties, constants, or enum cases are declared directly.

## Methods

Signatures are copied from PHP declarations, including visibility, parameter types/defaults, and return types. Prose describes local behavior; expandable implementation blocks preserve exact conditions. Some older PHPDoc describes historical behavior—use the shown implementation and feature guide when they differ.

### `registerItems()`

Contract declaration: the implementation must supply this operation with the parameter and return types shown below.

```php
public function registerItems(): bool
```

Return contract: `bool`.

### `generate()`

Contract declaration: the implementation must supply this operation with the parameter and return types shown below.

```php
public function generate(): self
```

Return contract: `self`.

### `getStorageTree()`

Contract declaration: the implementation must supply this operation with the parameter and return types shown below.

```php
public function getStorageTree(): array
```

Return contract: `array`.

### `buildStorageTree()`

Contract declaration: the implementation must supply this operation with the parameter and return types shown below.

```php
public function buildStorageTree(): self
```

Return contract: `self`.

### `setSource()`

Contract declaration: the implementation must supply this operation with the parameter and return types shown below.

```php
public function setSource(string $source): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $source` | * @return void |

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

### `setPackageId()`

Contract declaration: the implementation must supply this operation with the parameter and return types shown below.

```php
public function setPackageId(int $packageId): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `int $packageId` | * @return void |

Return contract: `void`.

### `setBaseUrl()`

Contract declaration: the implementation must supply this operation with the parameter and return types shown below.

```php
public function setBaseUrl(string $baseUrl): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $baseUrl` | * @return void |

Return contract: `void`.

## Example

The framework bootstrap supplies constants/autoloading. Variables such as $controller, $dispatcher, $db, and paths below represent dependencies already initialized by the caller.

```php
namespace installer\interfaces\package;

// The caller supplies an initialized IPackageStorageTreeGenerator implementation/instance.
function inspectIPackageStorageTreeGenerator(\installer\interfaces\package\IPackageStorageTreeGenerator $component): mixed
{
    return $component->getStorageTree();
}
```

For a complete feature workflow, see [Installation guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Modules).
