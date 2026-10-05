# `package\facade\PackageManifestFacade`

[Core index](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Reference) · [Package metadata guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Modules)

## Purpose

Facade for reading and validating package manifest data through a manifest service.

## How it works

Repositories read database rows; services hydrate metadata and dependencies; facades expose those services. The package/manifest reader validates installation JSON. Runtime dependency scheduling reads installed database metadata.

## Declaration and source

Source: [awt_src/classes/package/facade/PackageManifestFacade.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/awt_src/classes/package/facade/PackageManifestFacade.php) (declaration near line 12).

```php
class PackageManifestFacade
```

Related contracts and collaborators (including the parent reference where available):

- [`package\manifest\exceptions\ManifestReaderException`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Package-Manifest-Exceptions-ManifestReaderException)
- [`package\manifest\reader\ManifestReader`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Package-Manifest-Reader-ManifestReader)
- [`package\manifest\reader\interfaces\IManifestReader`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Package-Manifest-Reader-Interfaces-IManifestReader)
- [`package\manifest\service\ManifestService`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Package-Manifest-Service-ManifestService)
- [`package\manifest\service\interface\IManifestService`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Package-Manifest-Service-Interface-IManifestService)
- [`package\model\Package`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Package-Model-Package)

## Properties, constants, and enum cases

These are members declared in this file. Inherited members are documented on the parent reference. A typed property without a declaration default is uninitialized until assigned; constructor/setup assignments may initialize it. Private/protected members are implementation details.

### `$service`

```php
private IManifestService $service;
```

Used by `__construct()`, `getPackage()`, `getService()`. These operations describe how the state is initialized, read, or changed.

### `$reader`

```php
private IManifestReader $reader;
```

Used by `__construct()`, `getReader()`. These operations describe how the state is initialized, read, or changed.

## Methods

Signatures are copied from PHP declarations, including visibility, parameter types/defaults, and return types. Prose describes local behavior; expandable implementation blocks preserve exact conditions. Some older PHPDoc describes historical behavior—use the shown implementation and feature guide when they differ.

### `__construct()`

Initializes the instance and its dependencies. Constructor-promoted parameters also initialize the properties documented above.

```php
public function __construct(string $package)
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $package` | See signature for accepted type and optional default. |

Return contract: no explicit PHP return type.

Source PHPDoc declares: `ManifestReaderException`. Refer to the implementation below for the actual branches.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->reader = new ManifestReader($package);
        $this->service = new ManifestService($this->reader);
```

</details>

### `getPackage()`

Returns `$this->service->buildPackage()`.

```php
public function getPackage(): Package
```

Return contract: `Package`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->service->buildPackage();
```

</details>

### `getReader()`

Returns `$this->reader`.

```php
public function getReader(): IManifestReader
```

Return contract: `IManifestReader`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->reader;
```

</details>

### `getService()`

Returns `$this->service`.

```php
public function getService(): IManifestService
```

Return contract: `IManifestService`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->service;
```

</details>

## Example

The framework bootstrap supplies constants/autoloading. Variables such as $controller, $dispatcher, $db, and paths below represent dependencies already initialized by the caller.

```php
namespace package\facade;

use package\manifest\exceptions\ManifestReaderException;
use package\manifest\reader\interfaces\IManifestReader;
use package\manifest\reader\ManifestReader;
use package\manifest\service\interface\IManifestService;
use package\manifest\service\ManifestService;
use package\model\Package;

// The caller supplies an initialized PackageManifestFacade implementation/instance.
function inspectPackageManifestFacade(\package\facade\PackageManifestFacade $component): mixed
{
    return $component->getPackage();
}
```

For a complete feature workflow, see [Package metadata guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Modules).
