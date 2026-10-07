# database\cache\DatabaseCache

[Framework Internals](Framework-Internals) · [Subsystem overview](Internals-Database) · [Developer guide](Developer-Guide-Database-and-Models)

Source: [awt_src/classes/database/cache/DatabaseCache.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/database/cache/DatabaseCache.php) · Snapshot `8411f4287706`.

DatabaseManager delegates SQL generation to QueryBuilder, execution to IProvider, and result caching to ICache. Schema builders use MySQL DDL and the framework table registry.

## Imports and dependencies

```php
use database\interface\ICache;
use vfs\cache\Cache;
use vfs\cache\enums\ECacheValidation;
use vfs\transient\enums\ETransientType;
use vfs\transient\interfaces\ITransientStorage;
use vfs\transient\interfaces\ITransientStorageEntry;
use vfs\transient\TransientStorage;
```


## DatabaseCache

### Declaration and architectural role

```php
class DatabaseCache implements ICache
```


Source description (behavioral corrections are recorded in [Known discrepancies](Documentation-Discrepancies)):

DbCache

Implements CacheInterface backed by the vfs Cache + TransientStorage layers.

Cache invalidation is condition-aware: each cached query is stored alongside
the raw WHERE column/value pairs that produced it.  A subsequent CUD
operation supplies its own WHERE conditions, and only the cached queries
whose conditions overlap are evicted — rather than blindly evicting by row ID.

This means UPDATE … WHERE name = 'Alice' correctly flushes every SELECT
that was filtered by name = 'Alice', without touching unrelated cache
entries for the same table.

Index structure (stored per table in linked_conditions.php):

  [
    'SELECT …' => [
      'column' => 'name',
      'value'  => 'Alice',
    ],
    'SELECT …' => [],    // empty = full-table scan, always invalidated
    …
  ]

### Constants, enum cases, traits and properties

Declarations below preserve visibility, type, default and modifiers exactly. A typed property without an initializer remains uninitialized until its constructor or another method assigns it. Mutable fields belong to this instance unless marked `static`; readonly fields can be initialized once. Constructor-promoted properties are also listed below.

| Member | Declaration | Purpose or source contract |
| --- | --- | --- |
| const INDEX_FILENAME | `private const INDEX_FILENAME = 'linked_conditions';` | State or definition consumed by the methods below; reads and writes are preserved in their implementation traces. |
| const INDEX_FILE | `private const INDEX_FILE = 'linked_conditions.php';` | State or definition consumed by the methods below; reads and writes are preserved in their implementation traces. |
| $cache | `private Cache $cache;` | Used by `__construct()`, `get()`, `set()`, `invalidate()`, `invalidateTable()`. |

### Method index

| Method | Signature |
| --- | --- |
| [__construct](#method-__construct) | `public function __construct()` |
| [get](#method-get) | `public function get(string $table, string $query): array\|false` |
| [set](#method-set) | `public function set(string $table, string $query, array $result, array $conditions): void` |
| [invalidate](#method-invalidate) | `public function invalidate(string $table, array $cudConditions): void` |
| [invalidateTable](#method-invalidatetable) | `public function invalidateTable(string $table): void` |
| [shouldInvalidate](#method-shouldinvalidate) | `private function shouldInvalidate(array $cachedConditions, array $cudConditions): bool` |
| [makeStorage](#method-makestorage) | `private function makeStorage(string $table): ITransientStorage` |
| [loadIndex](#method-loadindex) | `private function loadIndex(ITransientStorage $storage): array` |
| [saveIndex](#method-saveindex) | `private function saveIndex(ITransientStorage $storage, array $index): void` |

<a id="method-__construct"></a>

### `__construct`

[Source line 45](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/database/cache/DatabaseCache.php#L45)

```php
public function __construct()
```


State writes: `$this->cache`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function __construct()
    {
        $this->cache = new Cache();
    }
```


</details>

<a id="method-get"></a>

### `get`

[Source line 55](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/database/cache/DatabaseCache.php#L55)

```php
public function get(string $table, string $query): array|false
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$table` | `string $table` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |
| `$query` | `string $query` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


{@inheritdoc}

Return expressions (including local callbacks): `is_array($result) ? $result : false`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
// -------------------------------------------------------------------------
    // CacheInterface
    // -------------------------------------------------------------------------

    /** {@inheritdoc} */
    public function get(string $table, string $query): array|false
    {
        $result = $this->cache->pool($table)->getCache($query);
        return is_array($result) ? $result : false;
    }
```


</details>

<a id="method-set"></a>

### `set`

[Source line 62](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/database/cache/DatabaseCache.php#L62)

```php
public function set(string $table, string $query, array $result, array $conditions): void
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$table` | `string $table` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |
| `$query` | `string $query` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |
| `$result` | `array $result` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |
| `$conditions` | `array $conditions` | Column/value predicate map; values are bound and identifiers validated by QueryBuilder. |


{@inheritdoc}

Delegates to `makeStorage()`, `loadIndex()`, `saveIndex()`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
/** {@inheritdoc} */
    public function set(string $table, string $query, array $result, array $conditions): void
    {
        // 1. Store the result rows.
        $this->cache->pool($table)->createConfig(ECacheValidation::EXPIRE, [])->setCache($query, $result);

        // 2. Update the condition index so we can later invalidate by column/value.
        $storage = $this->makeStorage($table);
        $index   = $this->loadIndex($storage);

        $index[$query] = $conditions;   // column → value map (may be empty for full-table SELECTs)

        $this->saveIndex($storage, $index);
    }
```


</details>

<a id="method-invalidate"></a>

### `invalidate`

[Source line 77](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/database/cache/DatabaseCache.php#L77)

```php
public function invalidate(string $table, array $cudConditions): void
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$table` | `string $table` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |
| `$cudConditions` | `array $cudConditions` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


{@inheritdoc}

Delegates to `makeStorage()`, `loadIndex()`, `shouldInvalidate()`, `saveIndex()`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
/** {@inheritdoc} */
    public function invalidate(string $table, array $cudConditions): void
    {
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
    }
```


</details>

<a id="method-invalidatetable"></a>

### `invalidateTable`

[Source line 99](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/database/cache/DatabaseCache.php#L99)

```php
public function invalidateTable(string $table): void
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$table` | `string $table` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


{@inheritdoc}

Delegates to `makeStorage()`, `loadIndex()`, `saveIndex()`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
/** {@inheritdoc} */
    public function invalidateTable(string $table): void
    {
        $storage = $this->makeStorage($table);
        $index   = $this->loadIndex($storage);
        $pool    = $this->cache->pool($table);

        foreach (array_keys($index) as $query) {
            $pool->deleteCache($query);
        }

        $this->saveIndex($storage, []);
    }
```


</details>

<a id="method-shouldinvalidate"></a>

### `shouldInvalidate`

[Source line 122](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/database/cache/DatabaseCache.php#L122)

```php
private function shouldInvalidate(array $cachedConditions, array $cudConditions): bool
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$cachedConditions` | `array $cachedConditions` | column → value map recorded when the query was cached. |
| `$cudConditions` | `array $cudConditions` | column → value map from the CUD WHERE clause. |


Decide whether a cached query should be evicted given the CUD conditions.

@param array $cachedConditions  column → value map recorded when the query was cached.
@param array $cudConditions     column → value map from the CUD WHERE clause.

Return expressions (including local callbacks): `true`; `false`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
// -------------------------------------------------------------------------
    // Invalidation logic
    // -------------------------------------------------------------------------

    /**
     * Decide whether a cached query should be evicted given the CUD conditions.
     *
     * @param array $cachedConditions  column → value map recorded when the query was cached.
     * @param array $cudConditions     column → value map from the CUD WHERE clause.
     */
    private function shouldInvalidate(array $cachedConditions, array $cudConditions): bool
    {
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
    }
```


</details>

<a id="method-makestorage"></a>

### `makeStorage`

[Source line 151](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/database/cache/DatabaseCache.php#L151)

```php
private function makeStorage(string $table): ITransientStorage
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$table` | `string $table` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


Return expressions (including local callbacks): `$storage`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
// -------------------------------------------------------------------------
    // Index persistence helpers
    // -------------------------------------------------------------------------

    private function makeStorage(string $table): ITransientStorage
    {
        $storage = new TransientStorage();
        $storage->setPool('cache')->setSubPool($table);
        return $storage;
    }
```


</details>

<a id="method-loadindex"></a>

### `loadIndex`

[Source line 164](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/database/cache/DatabaseCache.php#L164)

```php
private function loadIndex(ITransientStorage $storage): array
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$storage` | `ITransientStorage $storage` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


Load the condition index for a table.
Returns an empty array when no index file exists yet.

@return array<string, array<string, mixed>>

Return expressions (including local callbacks): `[]`; `is_array($data) ? $data : []`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
/**
     * Load the condition index for a table.
     * Returns an empty array when no index file exists yet.
     *
     * @return array<string, array<string, mixed>>
     */
    private function loadIndex(ITransientStorage $storage): array
    {
        $file = $storage->getFile(self::INDEX_FILE);

        if ($file === null) {
            return [];
        }

        $data = require $file->getPath();
        return is_array($data) ? $data : [];
    }
```


</details>

<a id="method-saveindex"></a>

### `saveIndex`

[Source line 183](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/database/cache/DatabaseCache.php#L183)

```php
private function saveIndex(ITransientStorage $storage, array $index): void
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$storage` | `ITransientStorage $storage` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |
| `$index` | `array $index` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


Persist the condition index back to disk.

Creates the file on first write; overwrites on subsequent writes.

@param array<string, array<string, mixed>> $index

Return expressions (including local callbacks): `' . var_export($index, true) . '`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
/**
     * Persist the condition index back to disk.
     *
     * Creates the file on first write; overwrites on subsequent writes.
     *
     * @param array<string, array<string, mixed>> $index
     */
    private function saveIndex(ITransientStorage $storage, array $index): void
    {
        $export  = '<?php return ' . var_export($index, true) . ';';
        $file    = $storage->getFile(self::INDEX_FILE);

        if ($file === null) {
            $storage->createFile(self::INDEX_FILENAME, ETransientType::PHP, $export);
        } else {
            $file->write($index);
        }
    }
```


</details>

## Related types

- [database\interface\ICache](Internals-Database-Interface-ICache)

- [vfs\cache\Cache](Internals-Vfs-Cache-Cache)

- [vfs\cache\enums\ECacheValidation](Internals-Vfs-Cache-Enums-ECacheValidation)

- [vfs\transient\TransientStorage](Internals-Vfs-Transient-TransientStorage)

- [vfs\transient\enums\ETransientType](Internals-Vfs-Transient-Enums-ETransientType)

- [vfs\transient\interfaces\ITransientStorage](Internals-Vfs-Transient-Interfaces-ITransientStorage)

- [vfs\transient\interfaces\ITransientStorageEntry](Internals-Vfs-Transient-Interfaces-ITransientStorageEntry)
