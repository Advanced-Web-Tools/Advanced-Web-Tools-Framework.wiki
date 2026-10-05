# `database\cache\DatabaseCache`

[Core index](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Reference) · [Database and schema guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Database-And-Models)

## Purpose

Caches query results using SQL and binding-aware keys and invalidates queries for affected tables.

## How it works

DatabaseManager delegates SQL construction to QueryBuilder and execution to IProvider. Values are bound; identifiers are validated. SELECT caches include bindings, writes invalidate the table, JOIN reads bypass caching, and managed transactions defer invalidation until commit.

## Declaration and source

Source: [awt_src/classes/database/cache/DatabaseCache.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/awt_src/classes/database/cache/DatabaseCache.php) (declaration near line 38).

```php
class DatabaseCache implements ICache
```

Related contracts and collaborators (including the parent reference where available):

- [`database\interface\ICache`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Database-Interface-ICache)
- [`vfs\cache\Cache`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Vfs-Cache-Cache)
- [`vfs\cache\enums\ECacheValidation`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Vfs-Cache-Enums-ECacheValidation)
- [`vfs\transient\TransientStorage`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Vfs-Transient-TransientStorage)
- [`vfs\transient\enums\ETransientType`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Vfs-Transient-Enums-ETransientType)
- [`vfs\transient\interfaces\ITransientStorage`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Vfs-Transient-Interfaces-ITransientStorage)
- [`vfs\transient\interfaces\ITransientStorageEntry`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Vfs-Transient-Interfaces-ITransientStorageEntry)

## Properties, constants, and enum cases

These are members declared in this file. Inherited members are documented on the parent reference. A typed property without a declaration default is uninitialized until assigned; constructor/setup assignments may initialize it. Private/protected members are implementation details.

### `INDEX_FILENAME`

```php
private const INDEX_FILENAME = 'linked_conditions';
```

Declared value: `'linked_conditions'`.

### `INDEX_FILE`

```php
private const INDEX_FILE     = 'linked_conditions.php';
```

Declared value: `'linked_conditions.php'`.

### `$cache`

```php
private Cache $cache;
```

Used by `__construct()`, `get()`, `set()`, `invalidate()`, `invalidateTable()`. These operations describe how the state is initialized, read, or changed.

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
$this->cache = new Cache();
```

</details>

### `get()`

{@inheritdoc}

```php
public function get(string $table, string $query): array|false
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $table` | See signature for accepted type and optional default. |
| `string $query` | See signature for accepted type and optional default. |

Return contract: `array&#124;false`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$result = $this->cache->pool($table)->getCache($query);
        return is_array($result) ? $result : false;
```

</details>

### `set()`

{@inheritdoc} Uses `makeStorage()`, `loadIndex()`, `saveIndex()`.

```php
public function set(string $table, string $query, array $result, array $conditions): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $table` | See signature for accepted type and optional default. |
| `string $query` | See signature for accepted type and optional default. |
| `array $result` | See signature for accepted type and optional default. |
| `array $conditions` | See signature for accepted type and optional default. |

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
// 1. Store the result rows.
        $this->cache->pool($table)->createConfig(ECacheValidation::EXPIRE, [])->setCache($query, $result);

        // 2. Update the condition index so we can later invalidate by column/value.
        $storage = $this->makeStorage($table);
        $index   = $this->loadIndex($storage);

        $index[$query] = $conditions;   // column → value map (may be empty for full-table SELECTs)

        $this->saveIndex($storage, $index);
```

</details>

### `invalidate()`

{@inheritdoc} Uses `makeStorage()`, `loadIndex()`, `shouldInvalidate()`, `saveIndex()`.

```php
public function invalidate(string $table, array $cudConditions): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $table` | See signature for accepted type and optional default. |
| `array $cudConditions` | See signature for accepted type and optional default. |

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$storage = $this->makeStorage($table);
        $index   = $this->loadIndex($storage);

        if (empty($index)) {
            return;
        }

        $pool = $this->cache->pool($table);

        foreach ($index as $query => $cachedConditions) {
            if ($this->shouldInvalidate($cachedConditions, $cudConditions)) {
                $pool->deleteCache($query);
                unset($index[$query]);
            }
        }

        $this->saveIndex($storage, $index);
```

</details>

### `invalidateTable()`

{@inheritdoc} Uses `makeStorage()`, `loadIndex()`, `saveIndex()`.

```php
public function invalidateTable(string $table): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $table` | See signature for accepted type and optional default. |

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$storage = $this->makeStorage($table);
        $index   = $this->loadIndex($storage);
        $pool    = $this->cache->pool($table);

        foreach (array_keys($index) as $query) {
            $pool->deleteCache($query);
        }

        $this->saveIndex($storage, []);
```

</details>

### `shouldInvalidate()`

Decide whether a cached query should be evicted given the CUD conditions.

```php
private function shouldInvalidate(array $cachedConditions, array $cudConditions): bool
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `array $cachedConditions` | column → value map recorded when the query was cached. |
| `array $cudConditions` | column → value map from the CUD WHERE clause. |

Return contract: `bool`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
// Bulk CUD (no WHERE) → everything on this table is stale.
        if (empty($cudConditions)) {
            return true;
        }

        // Full-table SELECT (no WHERE when cached) → always stale after any CUD.
        if (empty($cachedConditions)) {
            return true;
        }

        // Overlap check: invalidate if any column+value pair matches.
        foreach ($cudConditions as $column => $value) {
            if (
                array_key_exists($column, $cachedConditions) &&
                $cachedConditions[$column] == $value
            ) {
                return true;
            }
        }

        return false;
```

</details>

### `makeStorage()`

Runs the makeStorage operation.

```php
private function makeStorage(string $table): ITransientStorage
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $table` | See signature for accepted type and optional default. |

Return contract: `ITransientStorage`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$storage = new TransientStorage();
        $storage->setPool('cache')->setSubPool($table);
        return $storage;
```

</details>

### `loadIndex()`

Load the condition index for a table. Returns an empty array when no index file exists yet.

```php
private function loadIndex(ITransientStorage $storage): array
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `ITransientStorage $storage` | See signature for accepted type and optional default. |

Return contract: `array`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$file = $storage->getFile(self::INDEX_FILE);

        if ($file === null) {
            return [];
        }

        $data = require $file->getPath();
        return is_array($data) ? $data : [];
```

</details>

### `saveIndex()`

Persist the condition index back to disk.
 Creates the file on first write; overwrites on subsequent writes.

```php
private function saveIndex(ITransientStorage $storage, array $index): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `ITransientStorage $storage` | See signature for accepted type and optional default. |
| `array $index` | See signature for accepted type and optional default. |

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$export  = '<?php return ' . var_export($index, true) . ';';
        $file    = $storage->getFile(self::INDEX_FILE);

        if ($file === null) {
            $storage->createFile(self::INDEX_FILENAME, ETransientType::PHP, $export);
        } else {
            $file->write($index);
        }
```

</details>

## Example

The framework bootstrap supplies constants/autoloading. Variables such as $controller, $dispatcher, $db, and paths below represent dependencies already initialized by the caller.

```php
namespace database\cache;

use database\interface\ICache;
use vfs\cache\Cache;
use vfs\cache\enums\ECacheValidation;
use vfs\transient\enums\ETransientType;
use vfs\transient\interfaces\ITransientStorage;
use vfs\transient\interfaces\ITransientStorageEntry;
use vfs\transient\TransientStorage;

// Integration helper: caller supplies the initialized component and inputs.
function useDatabaseCache(\database\cache\DatabaseCache $component, string $table, string $query): void
{
    $component->get($table, $query);
}
```

For a complete feature workflow, see [Database and schema guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Database-And-Models).
