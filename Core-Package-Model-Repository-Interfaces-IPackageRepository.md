# `package\model\repository\interfaces\IPackageRepository`

[Core index](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Reference) · [Package metadata guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Modules)

## Purpose

Defines the IPackageRepository contract for interchangeable implementations. Its methods specify the required operations and PHP type constraints.

## How it works

Repositories read database rows; services hydrate metadata and dependencies; facades expose those services. The package/manifest reader validates installation JSON. Runtime dependency scheduling reads installed database metadata.

## Declaration and source

Source: [awt_src/classes/package/model/repository/interfaces/IPackageRepository.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/awt_src/classes/package/model/repository/interfaces/IPackageRepository.php) (declaration near line 7).

```php
interface IPackageRepository
```

Related contracts and collaborators (including the parent reference where available):

- [`package\manifest\reader\interfaces\IManifestReader`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Package-Manifest-Reader-Interfaces-IManifestReader)

## Properties, constants, and enum cases

These are members declared in this file. Inherited members are documented on the parent reference. A typed property without a declaration default is uninitialized until assigned; constructor/setup assignments may initialize it. Private/protected members are implementation details.

No properties, constants, or enum cases are declared directly.

## Methods

Signatures are copied from PHP declarations, including visibility, parameter types/defaults, and return types. Prose describes local behavior; expandable implementation blocks preserve exact conditions. Some older PHPDoc describes historical behavior—use the shown implementation and feature guide when they differ.

### `getActive()`

Contract declaration: the implementation must supply this operation with the parameter and return types shown below.

```php
public function getActive(): array
```

Return contract: `array`.

### `getDisabled()`

Contract declaration: the implementation must supply this operation with the parameter and return types shown below.

```php
public function getDisabled(): array
```

Return contract: `array`.

### `getAll()`

Contract declaration: the implementation must supply this operation with the parameter and return types shown below.

```php
public function getAll(): array
```

Return contract: `array`.

### `getPackage()`

Contract declaration: the implementation must supply this operation with the parameter and return types shown below.

```php
public function getPackage(string $name): ?array
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $name` | See signature for accepted type and optional default. |

Return contract: `?array`.

### `newPackage()`

Contract declaration: the implementation must supply this operation with the parameter and return types shown below.

```php
public function newPackage(array $data): ?int
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `array $data` | See signature for accepted type and optional default. |

Return contract: `?int`.

## Example

The framework bootstrap supplies constants/autoloading. Variables such as $controller, $dispatcher, $db, and paths below represent dependencies already initialized by the caller.

```php
namespace package\model\repository\interfaces;

use package\manifest\reader\interfaces\IManifestReader;

// The caller supplies an initialized IPackageRepository implementation/instance.
function inspectIPackageRepository(\package\model\repository\interfaces\IPackageRepository $component): mixed
{
    return $component->getActive();
}
```

For a complete feature workflow, see [Package metadata guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Modules).
