# `package\model\repository\PackageRepository`

[Core index](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Reference) · [Package metadata guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Modules)

## Purpose

Reads and writes package database records behind a repository interface.

## How it works

Repositories read database rows; services hydrate metadata and dependencies; facades expose those services. The package/manifest reader validates installation JSON. Runtime dependency scheduling reads installed database metadata.

## Declaration and source

Source: [awt_src/classes/package/model/repository/PackageRepository.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/awt_src/classes/package/model/repository/PackageRepository.php) (declaration near line 10).

```php
class PackageRepository extends DatabaseManager implements IPackageRepository
```

Related contracts and collaborators (including the parent reference where available):

- [`database\DatabaseManager`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Database-DatabaseManager)
- [`database\trait\DoNotCache`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Database-Trait-DoNotCache)
- [`package\manifest\reader\interfaces\IManifestReader`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Package-Manifest-Reader-Interfaces-IManifestReader)
- [`package\model\repository\interfaces\IPackageRepository`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Package-Model-Repository-Interfaces-IPackageRepository)

## Properties, constants, and enum cases

These are members declared in this file. Inherited members are documented on the parent reference. A typed property without a declaration default is uninitialized until assigned; constructor/setup assignments may initialize it. Private/protected members are implementation details.

### `use DoNotCache;`

```php
use DoNotCache;
```

### `$append`

```php
private array $append = [
        "model_source" => "awt_package",
        "id_column" => "id",
    ];
```

Declared default: `[ "model_source" => "awt_package", "id_column" => "id", ]`.

Used by `getActive()`, `getDisabled()`, `getAll()`, `getPackage()`. These operations describe how the state is initialized, read, or changed.

## Methods

Signatures are copied from PHP declarations, including visibility, parameter types/defaults, and return types. Prose describes local behavior; expandable implementation blocks preserve exact conditions. Some older PHPDoc describes historical behavior—use the shown implementation and feature guide when they differ.

### `getActive()`

Runs the getActive operation. Uses `table()`.

```php
public function getActive(): array
```

Return contract: `array`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$results = $this->table('awt_package')->select()->where(["status" => 1])->orderBy("system_package", "DESC")->get();
        return array_map(fn($item) => array_merge($item, $this->append), $results);
```

</details>

### `getDisabled()`

Runs the getDisabled operation. Uses `table()`.

```php
public function getDisabled(): array
```

Return contract: `array`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$results = $this->table('awt_package')->select()->where(["status" => 0])->get();
        return array_map(fn($item) => array_merge($item, $this->append), $results);
```

</details>

### `getAll()`

Runs the getAll operation. Uses `table()`.

```php
public function getAll(): array
```

Return contract: `array`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$results = $this->table('awt_package')->select()->where([1 => 1])->get();
        return array_map(fn($item) => array_merge($item, $this->append), $results);
```

</details>

### `getPackage()`

Runs the getPackage operation. Uses `table()`.

```php
public function getPackage(string $name): ?array
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $name` | See signature for accepted type and optional default. |

Return contract: `?array`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$result = $this->table('awt_package')->select()->where(["name" => $name])->get()[0] ?? null;
        return $result ? array_merge($result, $this->append) : null;
```

</details>

### `newPackage()`

Runs the newPackage operation. Uses `table()`.

```php
public function newPackage(array $data): ?int
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `array $data` | See signature for accepted type and optional default. |

Return contract: `?int`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$data = array_intersect_key($data, array_flip([
            'name', 'author', 'description', 'icon', 'preview_image', 'version',
            'minimum_awt_version', 'maximum_awt_version', 'type', 'system_package',
            'license', 'license_url', 'dependencies', 'store_id', 'installed_by',
        ]));
        $data['dependencies'] = json_encode($data['dependencies'] ?? [], JSON_THROW_ON_ERROR);
        $data["installation_date"] = date("Y-m-d H:i:s");
        return $this->table('awt_package')->insert($data)->executeInsert();
```

</details>

## Example

The framework bootstrap supplies constants/autoloading. Variables such as $controller, $dispatcher, $db, and paths below represent dependencies already initialized by the caller.

```php
namespace package\model\repository;

use database\DatabaseManager;
use database\trait\DoNotCache;
use package\manifest\reader\interfaces\IManifestReader;
use package\model\repository\interfaces\IPackageRepository;

// The caller supplies an initialized PackageRepository implementation/instance.
function inspectPackageRepository(\package\model\repository\PackageRepository $component): mixed
{
    return $component->getActive();
}
```

For a complete feature workflow, see [Package metadata guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Modules).
