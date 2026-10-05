# `runtime\compatibility\LegacyRuntimeAdapter`

[Core index](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Reference) · [Package execution guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Modules)

## Purpose

Translates legacy API metadata and registries for execution by the native runtime engine.

## How it works

Package metadata is distinct from execution state. RuntimeLoader/Creator create state; RuntimeOrchestrator validates and orders execution; RuntimeExecutor injects context/registries and runs environmentSetup → setup → main. Linked components have independent flags and waits.

## Declaration and source

Source: [awt_src/classes/runtime/compatibility/LegacyRuntimeAdapter.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/awt_src/classes/runtime/compatibility/LegacyRuntimeAdapter.php) (declaration near line 9).

```php
final class LegacyRuntimeAdapter
```

Related contracts and collaborators (including the parent reference where available):

- [`packages\runtime\Runtime`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Packages-Runtime-Runtime)
- [`packages\runtime\api\RuntimeAPI`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Packages-Runtime-Api-RuntimeAPI)
- [`runtime\interface\IRuntime`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Runtime-Interface-IRuntime)

## Properties, constants, and enum cases

These are members declared in this file. Inherited members are documented on the parent reference. A typed property without a declaration default is uninitialized until assigned; constructor/setup assignments may initialize it. Private/protected members are implementation details.

No properties, constants, or enum cases are declared directly.

## Methods

Signatures are copied from PHP declarations, including visibility, parameter types/defaults, and return types. Prose describes local behavior; expandable implementation blocks preserve exact conditions. Some older PHPDoc describes historical behavior—use the shown implementation and feature guide when they differ.

### `installedPackage()`

Runs the installedPackage operation.

```php
public static function installedPackage(Runtime $origin): \package\model\InstalledPackage
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `Runtime $origin` | See signature for accepted type and optional default. |

Return contract: `\package\model\InstalledPackage`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$package = new \package\model\InstalledPackage();
        $package->fromArray([
            'id' => $origin->getId() ?? 0, 'name' => $origin->name,
            'version' => $origin->getVersion() ?? '0.0.0',
            'minimum_awt_version' => $origin->getMinimumAwtVersion(),
            'maximum_awt_version' => $origin->getMaximumAwtVersion(),
            'description' => $origin->description, 'author' => $origin->author,
            'icon' => $origin->icon, 'preview_image' => $origin->previewImage,
            'license' => $origin->license, 'license_url' => $origin->licenseUrl,
            'system_package' => $origin->systemPackage,
            'type' => isset($origin->packageType) ? match ($origin->packageType) {
                \packages\enums\EPackageType::System => 0,
                \packages\enums\EPackageType::Theme => 2,
                default => 1,
            } : 1,
            'status' => $origin->packageStatus === \packages\enums\EPackageStatus::Active,
            'installation_date' => $origin->getInstallationDate() ?? '',
            'store_id' => $origin->getStoreId(), 'installed_by' => $origin->getInstalledBy(),
            'dependencies' => $origin->dependencies,
        ]);
        $package->createDependencyCollection();
        return $package;
```

</details>

### `initialize()`

Runs the initialize operation.

```php
public static function initialize(RuntimeAPI $api, IRuntime $runtime): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `RuntimeAPI $api` | See signature for accepted type and optional default. |
| `IRuntime $runtime` | See signature for accepted type and optional default. |

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$package = $runtime->getPackage();
        $origin = new Runtime();
        $origin->setId($package->getId());
        $origin->name = $package->getName();
        $origin->setVersion($package->getVersion());
        $origin->setMinimumAwtVersion($package->getMinimumAwtVersion());
        $origin->setMaximumAwtVersion($package->getMaximumAwtVersion());
        $origin->description = $package->description;
        $origin->author = $package->author;
        $origin->icon = $package->icon;
        $origin->previewImage = $package->preview_image;
        $origin->license = $package->license;
        $origin->licenseUrl = $package->license_url;
        $origin->systemPackage = $package->system_package;
        $origin->dependencies = $package->getDependencies();
        $origin->packageType = match ($package->type) {
            2 => \packages\enums\EPackageType::Theme,
            default => \packages\enums\EPackageType::Plugin,
        };
        $origin->packageStatus = $package->status
            ? \packages\enums\EPackageStatus::Active : \packages\enums\EPackageStatus::Disabled;
        $origin->setStoreId($package->dynamicData['store_id'] ?? null);
        $origin->setInstalledBy($package->dynamicData['installed_by'] ?? null);
        $origin->setInstallationDate($package->installation_date);
        $origin->installedByUsername = (string) ($package->dynamicData['installed_by'] ?? 'AWT');
        $api->setInfo($origin);
```

</details>

### `inject()`

Runs the inject operation.

```php
public static function inject(RuntimeAPI $api, IRuntime $runtime, array $shared, array $passables): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `RuntimeAPI $api` | See signature for accepted type and optional default. |
| `IRuntime $runtime` | See signature for accepted type and optional default. |
| `array $shared` | See signature for accepted type and optional default. |
| `array $passables` | See signature for accepted type and optional default. |

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$api->setSharable($shared);
        $api->passable = $passables;
        $api->eventDispatcher = $runtime->getEventDispatcher();
```

</details>

## Example

The framework bootstrap supplies constants/autoloading. Variables such as $controller, $dispatcher, $db, and paths below represent dependencies already initialized by the caller.

```php
namespace runtime\compatibility;

use packages\runtime\api\RuntimeAPI;
use packages\runtime\Runtime;
use runtime\interface\IRuntime;

// Integration helper: caller supplies the initialized component and inputs.
function useLegacyRuntimeAdapter(\runtime\compatibility\LegacyRuntimeAdapter $component, Runtime $origin): void
{
    \runtime\compatibility\LegacyRuntimeAdapter::installedPackage($origin);
}
```

For a complete feature workflow, see [Package execution guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Modules).
