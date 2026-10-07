# package\model\repository\PackageRepository

[Framework Internals](Framework-Internals) · [Subsystem overview](Internals-Packages) · [Developer guide](Developer-Guide-Package-Lifecycle)

Source: [awt_src/classes/package/model/repository/PackageRepository.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/package/model/repository/PackageRepository.php) · Snapshot `8411f4287706`.

Package metadata is persisted in awt_package. Manifest readers validate input and package services build installed models; startup executes enabled nonzero-type packages.

## Imports and dependencies

```php
use database\DatabaseManager;
use database\trait\DoNotCache;
use package\model\repository\interfaces\IPackageRepository;
```


## PackageRepository

### Declaration and architectural role

```php
class PackageRepository extends DatabaseManager implements IPackageRepository
```


### Constants, enum cases, traits and properties

Declarations below preserve visibility, type, default and modifiers exactly. A typed property without an initializer remains uninitialized until its constructor or another method assigns it. Mutable fields belong to this instance unless marked `static`; readonly fields can be initialized once. Constructor-promoted properties are also listed below.

| Member | Declaration | Purpose or source contract |
| --- | --- | --- |
| use DoNotCache | `use DoNotCache;` | Trait composition. |
| $append | `private array $append = [ "model_source" => "awt_package", "id_column" => "id", ];` | Used by `getActive()`, `getDisabled()`, `getAll()`, `getPackage()`, `getPackageById()`. |

### Method index

| Method | Signature |
| --- | --- |
| [getActive](#method-getactive) | `public function getActive(): array` |
| [getDisabled](#method-getdisabled) | `public function getDisabled(): array` |
| [getAll](#method-getall) | `public function getAll(): array` |
| [getPackage](#method-getpackage) | `public function getPackage(string $name): ?array` |
| [getPackageById](#method-getpackagebyid) | `public function getPackageById(int $id): ?array` |
| [setStatus](#method-setstatus) | `public function setStatus(int $id, bool $status): bool` |
| [updatePackage](#method-updatepackage) | `public function updatePackage(int $id, array $data): bool` |
| [newPackage](#method-newpackage) | `public function newPackage(array $data): ?int` |
| [manifestData](#method-manifestdata) | `private function manifestData(array $data): array` |

<a id="method-getactive"></a>

### `getActive`

[Source line 19](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/package/model/repository/PackageRepository.php#L19)

```php
public function getActive(): array
```


Return expressions (including local callbacks): `array_map(fn($item) => array_merge($item, $this->append), $results)`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function getActive(): array
    {
        $results = $this->table('awt_package')->select()->where(["status" => 1])->orderBy("system_package", "DESC")->get();
        return array_map(fn($item) => array_merge($item, $this->append), $results);
    }
```


</details>

<a id="method-getdisabled"></a>

### `getDisabled`

[Source line 25](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/package/model/repository/PackageRepository.php#L25)

```php
public function getDisabled(): array
```


Return expressions (including local callbacks): `array_map(fn($item) => array_merge($item, $this->append), $results)`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function getDisabled(): array
    {
        $results = $this->table('awt_package')->select()->where(["status" => 0])->get();
        return array_map(fn($item) => array_merge($item, $this->append), $results);

    }
```


</details>

<a id="method-getall"></a>

### `getAll`

[Source line 32](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/package/model/repository/PackageRepository.php#L32)

```php
public function getAll(): array
```


Return expressions (including local callbacks): `array_map(fn($item) => array_merge($item, $this->append), $results)`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function getAll(): array
    {
        $results = $this->table('awt_package')->select()->where([1 => 1])->get();
        return array_map(fn($item) => array_merge($item, $this->append), $results);
    }
```


</details>

<a id="method-getpackage"></a>

### `getPackage`

[Source line 38](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/package/model/repository/PackageRepository.php#L38)

```php
public function getPackage(string $name): ?array
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$name` | `string $name` | Named key/label selected by this API; its exact scope is shown by the implementation trace. |


Return expressions (including local callbacks): `$result ? array_merge($result, $this->append) : null`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function getPackage(string $name): ?array
    {
        $result = $this->table('awt_package')->select()->where(["name" => $name])->get()[0] ?? null;
        return $result ? array_merge($result, $this->append) : null;
    }
```


</details>

<a id="method-getpackagebyid"></a>

### `getPackageById`

[Source line 44](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/package/model/repository/PackageRepository.php#L44)

```php
public function getPackageById(int $id): ?array
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$id` | `int $id` | Record or runtime identifier selected by this operation. |


Return expressions (including local callbacks): `$result ? array_merge($result, $this->append) : null`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function getPackageById(int $id): ?array
    {
        $result = $this->table('awt_package')->select()->where(['id' => $id])->get()[0] ?? null;
        return $result ? array_merge($result, $this->append) : null;
    }
```


</details>

<a id="method-setstatus"></a>

### `setStatus`

[Source line 50](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/package/model/repository/PackageRepository.php#L50)

```php
public function setStatus(int $id, bool $status): bool
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$id` | `int $id` | Record or runtime identifier selected by this operation. |
| `$status` | `bool $status` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


Return expressions (including local callbacks): `$this->table('awt_package')->where(['id' => $id])->update(['status' => (int) $status])`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function setStatus(int $id, bool $status): bool
    {
        return $this->table('awt_package')->where(['id' => $id])->update(['status' => (int) $status]);
    }
```


</details>

<a id="method-updatepackage"></a>

### `updatePackage`

[Source line 55](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/package/model/repository/PackageRepository.php#L55)

```php
public function updatePackage(int $id, array $data): bool
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$id` | `int $id` | Record or runtime identifier selected by this operation. |
| `$data` | `array $data` | Input data array or payload; see allowed fields and validation guards below. |


Return expressions (including local callbacks): `false`; `true`; `$this->table('awt_package')->where(['id' => $id])->update($data)`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function updatePackage(int $id, array $data): bool
    {
        $data = $this->manifestData($data);
        if (!empty($data['system_package'])) $data['status'] = 1;
        $existing = $this->getPackageById($id);
        if ($existing === null) return false;
        $changed = false;
        foreach ($data as $key => $value) {
            if (!array_key_exists($key, $existing)
                || ($value === null ? $existing[$key] !== null : $existing[$key] === null || (string) $existing[$key] !== (string) $value)) {
                $changed = true;
                break;
            }
        }
        // MySQL reports zero affected rows when identical metadata is written.
        if (!$changed) return true;
        return $this->table('awt_package')->where(['id' => $id])->update($data);
    }
```


</details>

<a id="method-newpackage"></a>

### `newPackage`

[Source line 74](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/package/model/repository/PackageRepository.php#L74)

```php
public function newPackage(array $data): ?int
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$data` | `array $data` | Input data array or payload; see allowed fields and validation guards below. |


Return expressions (including local callbacks): `$this->table('awt_package')->insert($data)->executeInsert()`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function newPackage(array $data): ?int
    {
        $data = $this->manifestData($data);
        $data['status'] = !empty($data['system_package']) ? 1 : 0;
        $data['installation_date'] = date('Y-m-d H:i:s');
        return $this->table('awt_package')->insert($data)->executeInsert();
    }
```


</details>

<a id="method-manifestdata"></a>

### `manifestData`

[Source line 82](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/package/model/repository/PackageRepository.php#L82)

```php
private function manifestData(array $data): array
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$data` | `array $data` | Input data array or payload; see allowed fields and validation guards below. |


Return expressions (including local callbacks): `$data`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
private function manifestData(array $data): array
    {
        $data = array_intersect_key($data, array_flip([
            'name', 'author', 'description', 'icon', 'preview_image', 'version',
            'minimum_awt_version', 'maximum_awt_version', 'type', 'system_package',
            'license', 'license_url', 'dependencies', 'store_id',
        ]));
        $data['dependencies'] = json_encode($data['dependencies'] ?? [], JSON_THROW_ON_ERROR);
        return $data;
    }
```


</details>

## Related types

- [database\DatabaseManager](Internals-Database-DatabaseManager)

- [database\trait\DoNotCache](Internals-Database-Trait-DoNotCache)

- [package\model\repository\interfaces\IPackageRepository](Internals-Package-Model-Repository-Interfaces-IPackageRepository)
