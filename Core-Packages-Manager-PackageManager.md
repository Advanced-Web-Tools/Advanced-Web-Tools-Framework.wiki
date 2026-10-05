# `packages\manager\PackageManager`

[Core index](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Reference) · [Legacy packages guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Modules)

## Purpose

Legacy management facade for installed package status, removal, and metadata.

## How it works

These classes preserve existing package APIs. The web/CLI bootstrap executes packages through runtime\ classes. Legacy flags and two-argument getPassable calls are adapted. Do not interchange the native and legacy method signatures.

## Declaration and source

Source: [awt_src/classes/packages/manager/PackageManager.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/awt_src/classes/packages/manager/PackageManager.php) (declaration near line 20).

```php
class PackageManager
```

Related contracts and collaborators (including the parent reference where available):

- [`data\DataManager`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Data-DataManager)
- [`database\DatabaseManager`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Database-DatabaseManager)
- [`packages\Package`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Packages-Package)
- [`packages\enums\EPackageStatus`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Packages-Enums-EPackageStatus)
- [`packages\enums\EPackageType`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Packages-Enums-EPackageType)
- [`packages\runtime\Runtime`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Packages-Runtime-Runtime)

## Properties, constants, and enum cases

These are members declared in this file. Inherited members are documented on the parent reference. A typed property without a declaration default is uninitialized until assigned; constructor/setup assignments may initialize it. Private/protected members are implementation details.

### `$databaseManager`

```php
private DatabaseManager $databaseManager;
```

Used by `__construct()`, `disablePackage()`, `enablePackage()`, `fetchPackages()`, `removePackage()`. These operations describe how the state is initialized, read, or changed.

### `$packages`

```php
protected array $packages = [];
```

Declared default: `[]`.

Used by `addPackage()`, `getPackages()`, `removePackage()`. These operations describe how the state is initialized, read, or changed.

### `$active`

```php
protected array $active = [];
```

Declared default: `[]`.

Used by `getActive()`, `fetchPackages()`. These operations describe how the state is initialized, read, or changed.

### `$disabled`

```php
protected array $disabled = [];
```

Declared default: `[]`.

Used by `getDisabled()`, `fetchPackages()`. These operations describe how the state is initialized, read, or changed.

## Methods

Signatures are copied from PHP declarations, including visibility, parameter types/defaults, and return types. Prose describes local behavior; expandable implementation blocks preserve exact conditions. Some older PHPDoc describes historical behavior—use the shown implementation and feature guide when they differ.

### `__construct()`

Initializes the instance and its dependencies. Constructor-promoted parameters also initialize the properties documented above.

```php
public function __construct()
```

Return contract: no explicit PHP return type.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->databaseManager = new DatabaseManager();
```

</details>

### `addPackage()`

Adds a package to the internal packages array. Updates `$this->packages[$package->getId()]`.

```php
public function addPackage(Package $package): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `Package $package` | The package to be added. |

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->packages[$package->getId()] = $package;
```

</details>

### `getPackages()`

Returns `$this->packages`.

```php
public function getPackages(): array
```

Return contract: `array`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->packages;
```

</details>

### `getActive()`

Returns `$this->active`.

```php
public function getActive(): array
```

Return contract: `array`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->active;
```

</details>

### `getDisabled()`

Returns `$this->disabled`.

```php
public function getDisabled(): array
```

Return contract: `array`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->disabled;
```

</details>

### `disablePackage()`

Disables a package by updating its status in the database.

```php
public function disablePackage(int $id): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `int $id` | The ID of the package to be disabled. |

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->databaseManager->table("awt_package")->where(["id" => $id])->update(["status" => 0]);
```

</details>

### `enablePackage()`

Enables a package by updating its status in the database.

```php
public function enablePackage(int $id): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `int $id` | The ID of the package to be enabled. |

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->databaseManager->table("awt_package")->where(["id" => $id])->update(["status" => 1]);
```

</details>

### `fetchPackages()`

Fetches packages from the database and populates the internal packages array.
 This method retrieves package data, initializes Runtime objects, and categorizes them as active or disabled based on their status. Updates `$this->active[$package->name]`, `$this->disabled[$package->name]`. Uses `addPackage()`.

```php
public function fetchPackages(): void
```

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$packages = $this->databaseManager
            ->table("awt_package")
            ->select()
            ->where(["type" => 0], true)
            ->orderBy("system_package", "DESC")
            ->get();

        foreach ($packages as $packageData) {
            $package = new Runtime();

            $package->setId($packageData['id']);
            $package->setStoreID($packageData['store_id']);
            $package->name = $packageData['name'];
            $dependencies = $packageData['dependencies'] ?? [];
            $package->dependencies = is_string($dependencies) ? json_decode($dependencies, true, 512, JSON_THROW_ON_ERROR) : $dependencies;
            $package->description = $packageData['description'];
            $package->icon = $packageData['icon'];
            $package->previewImage = $packageData['preview_image'];
            $package->license = $packageData['license'];
            $package->licenseUrl = $packageData['license_url'];
            $package->author = $packageData['author'];
            $package->setVersion($packageData['version']);
            $package->setMinimumAwtVersion($packageData['minimum_awt_version']);
            $package->setMaximumAwtVersion($packageData['maximum_awt_version']);
            $package->setInstallationDate($packageData['installation_date']);
            $package->installedByUsername = $packageData['installed_by'] == null ? 'AWT' : $packageData['installed_by'];

            switch ($packageData['type']) {
                case 1:
                    $package->setPackageType(EPackageType::Plugin);
                    break;
                case 2:
                    $package->setPackageType(EPackageType::Theme);
                    break;
            }

            if($packageData["system_package"] == 1) {
                $package->systemPackage = true;
            }

            if ((int) $packageData['status'] === 1) {
                $package->packageStatus = EPackageStatus::Active;
            }

            $this->addPackage($package);

            if ($package->packageStatus === EPackageStatus::Active) {
                $this->active[$package->name] = $package;
            } else {
                $this->disabled[$package->name] = $package;
            }
        }
```

</details>

### `removePackage()`

Runs the removePackage operation. Uses `removeFiles()`.

```php
public function removePackage(int $id, bool $purge = false): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `int $id` | See signature for accepted type and optional default. |
| `bool $purge = false` | See signature for accepted type and optional default. |

Return contract: `void`.

Direct exception construction: `\Exception`. Calls to collaborators can also propagate exceptions.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
if(!array_key_exists($id, $this->packages)) {
            throw new \Exception("Package with ID $id not found.<br>Did you forget to call fetchPackages() before removing a package?");
        }

        if($purge) {
            $dataManager = new DataManager();
            $dataManager->purgeByOwnerId($id);
        }

        $this->databaseManager->table("awt_package")->where(["id" => $id])->delete();
        $this->removeFiles(PACKAGES . $this->packages[$id]->name . DIRECTORY_SEPARATOR);
```

</details>

### `removeFiles()`

Runs the removeFiles operation. Uses `removeFiles()`.

```php
private function removeFiles(string $dir): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $dir` | See signature for accepted type and optional default. |

Return contract: `void`.

Direct effects visible in this implementation: filesystem writes/moves/deletes.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
if(!file_exists($dir) || !is_dir($dir)) {
            return;
        }

        $scan = array_diff(scandir($dir), ['.', '..']);

        foreach ($scan as $item) {
            $childPath = $dir . DIRECTORY_SEPARATOR . $item;

            if (is_dir($childPath) && !is_link($childPath)) {
                $this->removeFiles($childPath);
            } else {
                unlink($childPath);
            }
        }

        rmdir($dir);
```

</details>

## Example

The framework bootstrap supplies constants/autoloading. Variables such as $controller, $dispatcher, $db, and paths below represent dependencies already initialized by the caller.

```php
namespace packages\manager;

use data\DataManager;
use database\DatabaseManager;
use packages\enums\EPackageStatus;
use packages\enums\EPackageType;
use packages\Package;
use packages\runtime\Runtime;

// The caller supplies an initialized PackageManager implementation/instance.
function inspectPackageManager(\packages\manager\PackageManager $component): mixed
{
    return $component->getPackages();
}
```

For a complete feature workflow, see [Legacy packages guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Modules).
