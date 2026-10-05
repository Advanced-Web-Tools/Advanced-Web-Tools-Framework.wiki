# `package\model\service\PackageService`

[Core index](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Reference) · [Package metadata guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Modules)

## Purpose

Hydrates package repository rows into InstalledPackage objects and dependency collections.

## How it works

Repositories read database rows; services hydrate metadata and dependencies; facades expose those services. The package/manifest reader validates installation JSON. Runtime dependency scheduling reads installed database metadata.

## Declaration and source

Source: [awt_src/classes/package/model/service/PackageService.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/awt_src/classes/package/model/service/PackageService.php) (declaration near line 9).

```php
class PackageService implements IPackageService
```

Related contracts and collaborators (including the parent reference where available):

- [`package\model\InstalledPackage`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Package-Model-InstalledPackage)
- [`package\model\repository\interfaces\IPackageRepository`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Package-Model-Repository-Interfaces-IPackageRepository)
- [`package\model\service\interface\IPackageService`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Package-Model-Service-Interface-IPackageService)

## Properties, constants, and enum cases

These are members declared in this file. Inherited members are documented on the parent reference. A typed property without a declaration default is uninitialized until assigned; constructor/setup assignments may initialize it. Private/protected members are implementation details.

### `$repository`

```php
private readonly IPackageRepository $repository;
```

Constructor-promoted property: initialized from the corresponding constructor argument. A default on that argument applies when omitted.

Used by `getActive()`, `getDisabled()`, `getInstalled()`, `getPackage()`. These operations describe how the state is initialized, read, or changed.

## Methods

Signatures are copied from PHP declarations, including visibility, parameter types/defaults, and return types. Prose describes local behavior; expandable implementation blocks preserve exact conditions. Some older PHPDoc describes historical behavior—use the shown implementation and feature guide when they differ.

### `__construct()`

There is no additional constructor body. Any constructor-promoted parameters initialize their corresponding properties.

```php
public function __construct(
        private readonly IPackageRepository $repository
    )
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `private readonly IPackageRepository $repository` | See signature for accepted type and optional default. |

Return contract: no explicit PHP return type.

### `getActive()`

Runs the getActive operation. Uses `mapPackages()`.

```php
public function getActive(): array
```

Return contract: `array`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$res = $this->repository->getActive();
        return $this->mapPackages($res);
```

</details>

### `getDisabled()`

Runs the getDisabled operation. Uses `mapPackages()`.

```php
public function getDisabled(): array
```

Return contract: `array`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$res = $this->repository->getDisabled();
        return $this->mapPackages($res);
```

</details>

### `getInstalled()`

Runs the getInstalled operation. Uses `mapPackages()`.

```php
public function getInstalled(): array
```

Return contract: `array`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$res = $this->repository->getAll();
        return $this->mapPackages($res);
```

</details>

### `getPackage()`

Runs the getPackage operation. Uses `mapPackage()`.

```php
public function getPackage(string $name): ?InstalledPackage
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $name` | See signature for accepted type and optional default. |

Return contract: `?InstalledPackage`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$res = $this->repository->getPackage($name);

        if (!$res) return null;

        return $this->mapPackage($res);
```

</details>

### `mapPackages()`

Returns `array_map(fn($item) => $this->mapPackage($item), $data)`.

```php
private function mapPackages(array $data): array
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `array $data` | See signature for accepted type and optional default. |

Return contract: `array`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return array_map(fn($item) => $this->mapPackage($item), $data);
```

</details>

### `mapPackage()`

Runs the mapPackage operation.

```php
private function mapPackage(array $data): InstalledPackage
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `array $data` | See signature for accepted type and optional default. |

Return contract: `InstalledPackage`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$package = new InstalledPackage();
        $data['dependencies'] = $data['dependencies'] ?? [];
        $package->fromArray($data);
        $package->createDependencyCollection();
        return $package;
```

</details>

## Example

The framework bootstrap supplies constants/autoloading. Variables such as $controller, $dispatcher, $db, and paths below represent dependencies already initialized by the caller.

```php
namespace package\model\service;

use package\model\InstalledPackage;
use package\model\repository\interfaces\IPackageRepository;
use package\model\service\interface\IPackageService;

// The caller supplies an initialized PackageService implementation/instance.
function inspectPackageService(\package\model\service\PackageService $component): mixed
{
    return $component->getActive();
}
```

For a complete feature workflow, see [Package metadata guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Modules).
