# `vfs\storage\StorageRepository`

[Core index](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Reference) · [Virtual filesystem guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Storage-And-Resources)

## Purpose

Persists and hydrates awt_storage metadata, including generated URLs and complete collections.

## How it works

Separate internal resource lookup, public HTTP asset access, persistent storage metadata, cache pools, and transient files. Resolving a physical resource internally does not make it publicly accessible. Storage middleware runs before delivery.

## Declaration and source

Source: [awt_src/classes/vfs/storage/StorageRepository.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/awt_src/classes/vfs/storage/StorageRepository.php) (declaration near line 17).

```php
class StorageRepository implements IStorageRepository
```

Related contracts and collaborators (including the parent reference where available):

- [`database\DatabaseManager`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Database-DatabaseManager)
- [`model\exceptions\ModelCRUDException`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Model-Exceptions-ModelCRUDException)
- [`vfs\storage\enums\EOwnerType`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Vfs-Storage-Enums-EOwnerType)
- [`vfs\storage\interfaces\IStorageRepository`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Vfs-Storage-Interfaces-IStorageRepository)

## Properties, constants, and enum cases

These are members declared in this file. Inherited members are documented on the parent reference. A typed property without a declaration default is uninitialized until assigned; constructor/setup assignments may initialize it. Private/protected members are implementation details.

### `$database`

```php
private DatabaseManager $database;
```

Used by `__construct()`, `fetchAll()`, `fetchById()`, `fetchByOwner()`, `fetchByName()`, `fetchByOwnerType()`, `fetchByOwnerTypeAndOwner()`, `fetchByOwnerAndName()`, `create()`, `update()`, `delete()`, `hydrateCollection()`. These operations describe how the state is initialized, read, or changed.

## Methods

Signatures are copied from PHP declarations, including visibility, parameter types/defaults, and return types. Prose describes local behavior; expandable implementation blocks preserve exact conditions. Some older PHPDoc describes historical behavior—use the shown implementation and feature guide when they differ.

### `__construct()`

Initializes the instance and its dependencies. Constructor-promoted parameters also initialize the properties documented above.

```php
public function __construct(?DatabaseManager $database = null)
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `?DatabaseManager $database = null` | See signature for accepted type and optional default. |

Return contract: no explicit PHP return type.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->database = $database ?? new DatabaseManager();
```

</details>

### `fetchAll()`

Runs the fetchAll operation. Uses `hydrateCollection()`.

```php
public function fetchAll(): array
```

Return contract: `array`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$rows = $this->database
            ->table('awt_storage')
            ->select()
            ->get();

        return $this->hydrateCollection($rows);
```

</details>

### `fetchById()`

Runs the fetchById operation. Uses `hydrateCollection()`.

```php
public function fetchById(int $id): StorageEntry
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `int $id` | See signature for accepted type and optional default. |

Return contract: `StorageEntry`.

Direct exception construction: `\OutOfBoundsException`. Calls to collaborators can also propagate exceptions.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$rows = $this->database->table('awt_storage')->select()->where(['id' => $id])->get(1);
        if ($rows === []) throw new \OutOfBoundsException("Storage entry not found: {$id}");
        return $this->hydrateCollection($rows)[0];
```

</details>

### `fetchByOwner()`

Runs the fetchByOwner operation. Uses `hydrateCollection()`.

```php
public function fetchByOwner(int $ownerId): array
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `int $ownerId` | See signature for accepted type and optional default. |

Return contract: `array`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$rows = $this->database
            ->table('awt_storage')
            ->select()
            ->where(['ownerId' => $ownerId])
            ->get();

        return $this->hydrateCollection($rows);
```

</details>

### `fetchByName()`

Runs the fetchByName operation. Uses `hydrateCollection()`.

```php
public function fetchByName(string $name): array
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $name` | See signature for accepted type and optional default. |

Return contract: `array`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$rows = $this->database
            ->table('awt_storage')
            ->select()
            ->where(['name' => $name])
            ->get();

        return $this->hydrateCollection($rows);
```

</details>

### `fetchByOwnerType()`

Runs the fetchByOwnerType operation. Uses `hydrateCollection()`.

```php
public function fetchByOwnerType(EOwnerType $ownerType): array
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `EOwnerType $ownerType` | See signature for accepted type and optional default. |

Return contract: `array`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$rows = $this->database
            ->table('awt_storage')
            ->select()
            ->where(['ownerType' => $ownerType->value])
            ->get();

        return $this->hydrateCollection($rows);
```

</details>

### `fetchByOwnerTypeAndOwner()`

Runs the fetchByOwnerTypeAndOwner operation. Uses `hydrateCollection()`.

```php
public function fetchByOwnerTypeAndOwner(EOwnerType $ownerType, int $ownerId): array
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `EOwnerType $ownerType` | See signature for accepted type and optional default. |
| `int $ownerId` | See signature for accepted type and optional default. |

Return contract: `array`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$rows = $this->database
            ->table('awt_storage')
            ->select()
            ->where(['ownerType' => $ownerType->value, 'ownerId' => $ownerId])
            ->get();

        return $this->hydrateCollection($rows);
```

</details>

### `fetchByOwnerAndName()`

Runs the fetchByOwnerAndName operation. Uses `hydrateCollection()`.

```php
public function fetchByOwnerAndName(int $ownerId, string $name): ?StorageEntry
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `int $ownerId` | See signature for accepted type and optional default. |
| `string $name` | See signature for accepted type and optional default. |

Return contract: `?StorageEntry`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$rows = $this->database
            ->table('awt_storage')
            ->select()
            ->where(['ownerId' => $ownerId, 'name' => $name])
            ->get();

        if (empty($rows)) {
            return null;
        }

        return $this->hydrateCollection($rows)[0];
```

</details>

### `create()`

Runs the create operation. Uses `data()`, `update()`.

```php
public function create(StorageEntry $entry): StorageEntry
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `StorageEntry $entry` | See signature for accepted type and optional default. |

Return contract: `StorageEntry`.

Direct exception construction: `\RuntimeException`. Calls to collaborators can also propagate exceptions.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$oldId = $entry->id;
        $oldUrl = $entry->url;
        try {
            return $this->database->transaction(function () use ($entry, $oldUrl): StorageEntry {
                $id = $this->database->table('awt_storage')->insert($this->data($entry))->executeInsert();
                if ($id === null) throw new \RuntimeException('Failed to register storage entry.');
                $entry->id = $id;
                $entry->setUrl($oldUrl);
                if (!$this->update($entry)) throw new \RuntimeException('Failed to persist storage URL.');
                $entry->setModelId($id);
                return $entry;
            });
        } catch (\Throwable $e) {
            $entry->id = $oldId;
            $entry->url = $oldUrl;
            if ($oldId !== null) $entry->setModelId($oldId);
            throw $e;
        }
```

</details>

### `update()`

Runs the update operation. Uses `data()`.

```php
public function update(StorageEntry $entry): bool
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `StorageEntry $entry` | See signature for accepted type and optional default. |

Return contract: `bool`.

Direct exception construction: `\LogicException`. Calls to collaborators can also propagate exceptions.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
if ($entry->id === null) throw new \LogicException('Cannot update an unregistered storage entry.');
        return $this->database->table('awt_storage')->where(['id' => $entry->id])->update($this->data($entry));
```

</details>

### `delete()`

Runs the delete operation.

```php
public function delete(StorageEntry $entry): bool
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `StorageEntry $entry` | See signature for accepted type and optional default. |

Return contract: `bool`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
if ($entry->id === null) return false;
        return $this->database->table('awt_storage')->where(['id' => $entry->id])->delete();
```

</details>

### `data()`

Returns `[ 'name' => $entry->name, 'path' => $entry->path, 'url' => $entry->url, 'size' => $entry->size, 'middleware' => $entry->middleware, 'lastModified' => $entry->lastModified, 'ownerId' => $entry->ownerId, 'ownerType' => $entry->ownerType instanceof EOwnerType ? $entry->ownerType->value : $entry->ownerType, ]`.

```php
private function data(StorageEntry $entry): array
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `StorageEntry $entry` | See signature for accepted type and optional default. |

Return contract: `array`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return [
            'name' => $entry->name, 'path' => $entry->path, 'url' => $entry->url,
            'size' => $entry->size, 'middleware' => $entry->middleware,
            'lastModified' => $entry->lastModified, 'ownerId' => $entry->ownerId,
            'ownerType' => $entry->ownerType instanceof EOwnerType ? $entry->ownerType->value : $entry->ownerType,
        ];
```

</details>

### `hydrateCollection()`

Returns `array_map( fn(array $row): StorageEntry => (new StorageEntry())->useConnectionFrom($this->database)->hydrateRow($row, 'awt_storage', 'id'), $rows )`.

```php
private function hydrateCollection(array $rows): array
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `array $rows` | * @return StorageEntry[] |

Return contract: `array`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return array_map(
            fn(array $row): StorageEntry => (new StorageEntry())->useConnectionFrom($this->database)->hydrateRow($row, 'awt_storage', 'id'),
            $rows
        );
```

</details>

## Example

The framework bootstrap supplies constants/autoloading. Variables such as $controller, $dispatcher, $db, and paths below represent dependencies already initialized by the caller.

```php
namespace vfs\storage;

use database\DatabaseManager;
use model\exceptions\ModelCRUDException;
use vfs\storage\interfaces\IStorageRepository;
use vfs\storage\enums\EOwnerType;

// Integration helper: caller supplies the initialized component and inputs.
function useStorageRepository(\vfs\storage\StorageRepository $component): void
{
    $component->fetchAll();
}
```

For a complete feature workflow, see [Virtual filesystem guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Storage-And-Resources).
