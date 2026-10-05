# `package\manifest\service\ManifestService`

[Core index](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Reference) · [Package metadata guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Modules)

## Purpose

Provides manifest reading and validation through an injected reader.

## How it works

Repositories read database rows; services hydrate metadata and dependencies; facades expose those services. The package/manifest reader validates installation JSON. Runtime dependency scheduling reads installed database metadata.

## Declaration and source

Source: [awt_src/classes/package/manifest/service/ManifestService.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/awt_src/classes/package/manifest/service/ManifestService.php) (declaration near line 10).

```php
class ManifestService implements IManifestService
```

Related contracts and collaborators (including the parent reference where available):

- [`package\dependency\Dependency`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Package-Dependency-Dependency)
- [`package\manifest\reader\interfaces\IManifestReader`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Package-Manifest-Reader-Interfaces-IManifestReader)
- [`package\manifest\service\interface\IManifestService`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Package-Manifest-Service-Interface-IManifestService)
- [`package\model\Package`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Package-Model-Package)

## Properties, constants, and enum cases

These are members declared in this file. Inherited members are documented on the parent reference. A typed property without a declaration default is uninitialized until assigned; constructor/setup assignments may initialize it. Private/protected members are implementation details.

### `$reader`

```php
private readonly IManifestReader $reader;
```

Constructor-promoted property: initialized from the corresponding constructor argument. A default on that argument applies when omitted.

Used by `buildPackage()`. These operations describe how the state is initialized, read, or changed.

## Methods

Signatures are copied from PHP declarations, including visibility, parameter types/defaults, and return types. Prose describes local behavior; expandable implementation blocks preserve exact conditions. Some older PHPDoc describes historical behavior—use the shown implementation and feature guide when they differ.

### `__construct()`

There is no additional constructor body. Any constructor-promoted parameters initialize their corresponding properties.

```php
public function __construct(
        private readonly IManifestReader $reader
    )
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `private readonly IManifestReader $reader` | See signature for accepted type and optional default. |

Return contract: no explicit PHP return type.

### `buildPackage()`

Runs the buildPackage operation. Uses `buildDependencies()`.

```php
public function buildPackage(): Package
```

Return contract: `Package`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$manifest = $this->reader->getManifest();
        $deps = $manifest['dependencies'] ?? [];

        if( !is_array($deps))
            $deps = [];

        unset($manifest['dependencies']);

        $package = new Package();

        $package->setDependencies($deps);
        $package->fromArray($manifest);

        return $this->buildDependencies($deps, $package);
```

</details>

### `buildDependencies()`

Runs the buildDependencies operation. Uses `buildDependency()`.

```php
private function buildDependencies(array $data, Package $package): Package
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `array $data` | See signature for accepted type and optional default. |
| `Package $package` | See signature for accepted type and optional default. |

Return contract: `Package`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
foreach ($data as $dep) {
            $package->dependenciesCollection->add($this->buildDependency($dep));
        }
        return $package;
```

</details>

### `buildDependency()`

Returns `Dependency::fromArray($data)`.

```php
public function buildDependency(array $data): Dependency
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `array $data` | See signature for accepted type and optional default. |

Return contract: `Dependency`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return Dependency::fromArray($data);
```

</details>

## Example

The framework bootstrap supplies constants/autoloading. Variables such as $controller, $dispatcher, $db, and paths below represent dependencies already initialized by the caller.

```php
namespace package\manifest\service;

use package\dependency\Dependency;
use package\manifest\reader\interfaces\IManifestReader;
use package\manifest\service\interface\IManifestService;
use package\model\Package;

// Integration helper: caller supplies the initialized component and inputs.
function useManifestService(\package\manifest\service\ManifestService $component): void
{
    $component->buildPackage();
}
```

For a complete feature workflow, see [Package metadata guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Modules).
