# `package\manifest\service\interface\IManifestService`

[Core index](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Reference) · [Package metadata guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Modules)

## Purpose

Defines the IManifestService contract for interchangeable implementations. Its methods specify the required operations and PHP type constraints.

## How it works

Repositories read database rows; services hydrate metadata and dependencies; facades expose those services. The package/manifest reader validates installation JSON. Runtime dependency scheduling reads installed database metadata.

## Declaration and source

Source: [awt_src/classes/package/manifest/service/interface/IManifestService.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/awt_src/classes/package/manifest/service/interface/IManifestService.php) (declaration near line 8).

```php
interface IManifestService
```

Related contracts and collaborators (including the parent reference where available):

- [`package\dependency\Dependency`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Package-Dependency-Dependency)
- [`package\manifest\reader\interfaces\IManifestReader`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Package-Manifest-Reader-Interfaces-IManifestReader)
- [`package\model\Package`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Package-Model-Package)

## Properties, constants, and enum cases

These are members declared in this file. Inherited members are documented on the parent reference. A typed property without a declaration default is uninitialized until assigned; constructor/setup assignments may initialize it. Private/protected members are implementation details.

No properties, constants, or enum cases are declared directly.

## Methods

Signatures are copied from PHP declarations, including visibility, parameter types/defaults, and return types. Prose describes local behavior; expandable implementation blocks preserve exact conditions. Some older PHPDoc describes historical behavior—use the shown implementation and feature guide when they differ.

### `__construct()`

Contract declaration: the implementation must supply this operation with the parameter and return types shown below.

```php
public function __construct(IManifestReader $reader)
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `IManifestReader $reader` | See signature for accepted type and optional default. |

Return contract: no explicit PHP return type.

### `buildPackage()`

Contract declaration: the implementation must supply this operation with the parameter and return types shown below.

```php
public function buildPackage(): Package
```

Return contract: `Package`.

### `buildDependency()`

Contract declaration: the implementation must supply this operation with the parameter and return types shown below.

```php
public function buildDependency(array $data): Dependency
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `array $data` | See signature for accepted type and optional default. |

Return contract: `Dependency`.

## Example

The framework bootstrap supplies constants/autoloading. Variables such as $controller, $dispatcher, $db, and paths below represent dependencies already initialized by the caller.

```php
namespace package\manifest\service\interface;

use package\dependency\Dependency;
use package\manifest\reader\interfaces\IManifestReader;
use package\model\Package;

// Integration helper: caller supplies the initialized component and inputs.
function useIManifestService(\package\manifest\service\interface\IManifestService $component): void
{
    $component->buildPackage();
}
```

For a complete feature workflow, see [Package metadata guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Modules).
