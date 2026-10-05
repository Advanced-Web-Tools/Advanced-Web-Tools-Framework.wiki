# `package\model\service\interface\IPackageService`

[Core index](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Reference) · [Package metadata guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Modules)

## Purpose

Defines the IPackageService contract for interchangeable implementations. Its methods specify the required operations and PHP type constraints.

## How it works

Repositories read database rows; services hydrate metadata and dependencies; facades expose those services. The package/manifest reader validates installation JSON. Runtime dependency scheduling reads installed database metadata.

## Declaration and source

Source: [awt_src/classes/package/model/service/interface/IPackageService.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/awt_src/classes/package/model/service/interface/IPackageService.php) (declaration near line 8).

```php
interface IPackageService
```

Related contracts and collaborators (including the parent reference where available):

- [`package\model\InstalledPackage`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Package-Model-InstalledPackage)
- [`package\model\repository\interfaces\IPackageRepository`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Package-Model-Repository-Interfaces-IPackageRepository)

## Properties, constants, and enum cases

These are members declared in this file. Inherited members are documented on the parent reference. A typed property without a declaration default is uninitialized until assigned; constructor/setup assignments may initialize it. Private/protected members are implementation details.

No properties, constants, or enum cases are declared directly.

## Methods

Signatures are copied from PHP declarations, including visibility, parameter types/defaults, and return types. Prose describes local behavior; expandable implementation blocks preserve exact conditions. Some older PHPDoc describes historical behavior—use the shown implementation and feature guide when they differ.

### `__construct()`

Contract declaration: the implementation must supply this operation with the parameter and return types shown below.

```php
public function __construct(
        IPackageRepository $repository
    )
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `IPackageRepository $repository` | See signature for accepted type and optional default. |

Return contract: no explicit PHP return type.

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

### `getInstalled()`

Contract declaration: the implementation must supply this operation with the parameter and return types shown below.

```php
public function getInstalled(): array
```

Return contract: `array`.

### `getPackage()`

Contract declaration: the implementation must supply this operation with the parameter and return types shown below.

```php
public function getPackage(string $name): ?InstalledPackage
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $name` | See signature for accepted type and optional default. |

Return contract: `?InstalledPackage`.

## Example

The framework bootstrap supplies constants/autoloading. Variables such as $controller, $dispatcher, $db, and paths below represent dependencies already initialized by the caller.

```php
namespace package\model\service\interface;

use package\model\InstalledPackage;
use package\model\repository\interfaces\IPackageRepository;

// The caller supplies an initialized IPackageService implementation/instance.
function inspectIPackageService(\package\model\service\interface\IPackageService $component): mixed
{
    return $component->getActive();
}
```

For a complete feature workflow, see [Package metadata guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Modules).
