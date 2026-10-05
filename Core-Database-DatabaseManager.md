# `database\DatabaseManager`

[Core index](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Reference) · [Database and schema guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Database-And-Models)

## Purpose

Coordinates the query builder, SQL provider, and result cache behind a fluent database API.

## How it works

DatabaseManager delegates SQL construction to QueryBuilder and execution to IProvider. Values are bound; identifiers are validated. SELECT caches include bindings, writes invalidate the table, JOIN reads bypass caching, and managed transactions defer invalidation until commit.

## Declaration and source

Source: [awt_src/classes/database/DatabaseManager.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/awt_src/classes/database/DatabaseManager.php) (declaration near line 31).

```php
class DatabaseManager
```

Related contracts and collaborators (including the parent reference where available):

- [`database\cache\DatabaseCache`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Database-Cache-DatabaseCache)
- [`database\interface\ICache`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Database-Interface-ICache)
- [`database\interface\IProvider`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Database-Interface-IProvider)
- [`database\provider\DatabaseProvider`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Database-Provider-DatabaseProvider)
- [`database\query\QueryBuilder`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Database-Query-QueryBuilder)
- [`database\trait\DoNotCache`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Database-Trait-DoNotCache)

## Properties, constants, and enum cases

These are members declared in this file. Inherited members are documented on the parent reference. A typed property without a declaration default is uninitialized until assigned; constructor/setup assignments may initialize it. Private/protected members are implementation details.

### `$tables`

```php
public array $tables = [];
```

Declared default: `[]`.

Source annotation: `array Holds the result of the last getTables() call for schema inspection.`.

### `$lastQuery`

```php
private string $lastQuery = '';
```

Declared default: `''`.

Source annotation: `string The SQL string produced by the most recently executed operation.`.

### `$cacheOn`

```php
private bool $cacheOn = true;
```

Declared default: `true`.

Source annotation: `bool Controls whether the cache is consulted on reads and populated`.

### `$provider`

```php
private IProvider    $provider = new DatabaseProvider();
```

Declared default: `new DatabaseProvider()`.

Constructor-promoted property: initialized from the corresponding constructor argument. A default on that argument applies when omitted.

Used by `useConnectionFrom()`, `executeInsert()`, `get()`, `update()`, `delete()`, `transaction()`, `canCache()`, `invalidateAfterWrite()`. These operations describe how the state is initialized, read, or changed.

### `$builder`

```php
private QueryBuilder $builder  = new QueryBuilder();
```

Declared default: `new QueryBuilder()`.

Constructor-promoted property: initialized from the corresponding constructor argument. A default on that argument applies when omitted.

Used by `useConnectionFrom()`, `table()`, `insert()`, `select()`, `join()`, `where()`, `andWhere()`, `orWhere()`, `joinOn()`, `like()`, `orderBy()`, `executeInsert()`, `get()`, `update()`, `delete()`, `queryTable()`. These operations describe how the state is initialized, read, or changed.

### `$cache`

```php
private ICache       $cache    = new DatabaseCache();
```

Declared default: `new DatabaseCache()`.

Constructor-promoted property: initialized from the corresponding constructor argument. A default on that argument applies when omitted.

Used by `useConnectionFrom()`, `get()`, `invalidateAfterWrite()`. These operations describe how the state is initialized, read, or changed.

## Methods

Signatures are copied from PHP declarations, including visibility, parameter types/defaults, and return types. Prose describes local behavior; expandable implementation blocks preserve exact conditions. Some older PHPDoc describes historical behavior—use the shown implementation and feature guide when they differ.

### `__construct()`

Initializes the instance and its dependencies. Constructor-promoted parameters also initialize the properties documented above.

```php
public function __construct(
        private IProvider    $provider = new DatabaseProvider(),
        private QueryBuilder $builder  = new QueryBuilder(),
        private ICache       $cache    = new DatabaseCache(),
    )
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `private IProvider $provider = new DatabaseProvider()` | Executes SQL against the database. |
| `private QueryBuilder $builder = new QueryBuilder()` | Assembles SQL strings and bindings from fluent calls. |
| `private ICache $cache = new DatabaseCache()` | Stores and invalidates cached query results. |

Return contract: no explicit PHP return type.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->cacheOn = !in_array(DoNotCache::class, self::class_uses_recursive($this));
```

</details>

### `useConnectionFrom()`

Reuse a connection/cache while keeping query-building state independent. Updates `$this->provider`, `$this->cache`, `$this->builder`. Returns this instance for chaining on the successful path.

```php
public function useConnectionFrom(DatabaseManager $source): static
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `DatabaseManager $source` | See signature for accepted type and optional default. |

Return contract: `static`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->provider = $source->provider;
        $this->cache = $source->cache;
        $this->builder = new QueryBuilder();
        return $this;
```

</details>

### `table()`

Set the table all subsequent query clauses will target. Returns this instance for chaining on the successful path.

```php
public function table(string $name): self
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $name` | Table name. |

Return contract: `self`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->builder->table($name);
        return $this;
```

</details>

### `insert()`

Prepare column/value pairs for an INSERT statement. Must be followed by executeInsert() to run the query. Returns this instance for chaining on the successful path.

```php
public function insert(array $data): self
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `array $data` | Associative array of column => value pairs to insert. |

Return contract: `self`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->builder->insert($data);
        return $this;
```

</details>

### `select()`

Set the column list for a SELECT statement. Defaults to wildcard (*) when no columns are provided. Returns this instance for chaining on the successful path.

```php
public function select(array $columns = ['*']): self
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `array $columns = ['*']` | List of column names or expressions to select. |

Return contract: `self`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->builder->select($columns);
        return $this;
```

</details>

### `join()`

Append a JOIN clause to the current SELECT query. Multiple calls append multiple joins in the order they are called. Returns this instance for chaining on the successful path.

```php
public function join(string $table, string $on, string $type = 'INNER'): self
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $table` | The table to join. |
| `string $on` | The ON condition (e.g. "posts.user_id = users.id"). |
| `string $type = 'INNER'` | Join type: INNER, LEFT, RIGHT, etc. Defaults to INNER. |

Return contract: `self`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->builder->join($table, $on, $type);
        return $this;
```

</details>

### `where()`

Add a WHERE clause using equality (or inequality) conditions.
 All column/value pairs are recorded and later forwarded to the cache layer so that CUD operations can evict only the cache entries whose conditions overlap with the mutation. Returns this instance for chaining on the successful path.

```php
public function where(array $conditions, bool $useNot = false, string $conjunction = 'AND'): self
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `array $conditions` | Associative array of column => value pairs. |
| `bool $useNot = false` | When true, uses != instead of = for all conditions. |
| `string $conjunction = 'AND'` | Logical operator joining multiple conditions: AND or OR. |

Return contract: `self`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->builder->where($conditions, $useNot, $conjunction);
        return $this;
```

</details>

### `andWhere()`

Runs the andWhere operation. Returns this instance for chaining on the successful path.

```php
public function andWhere(array $conditions, bool $useNot = false): self
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `array $conditions` | See signature for accepted type and optional default. |
| `bool $useNot = false` | See signature for accepted type and optional default. |

Return contract: `self`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->builder->andWhere($conditions, $useNot);
        return $this;
```

</details>

### `orWhere()`

Runs the orWhere operation. Returns this instance for chaining on the successful path.

```php
public function orWhere(array $conditions, bool $useNot = false): self
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `array $conditions` | See signature for accepted type and optional default. |
| `bool $useNot = false` | See signature for accepted type and optional default. |

Return contract: `self`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->builder->orWhere($conditions, $useNot);
        return $this;
```

</details>

### `joinOn()`

Runs the joinOn operation. Returns this instance for chaining on the successful path.

```php
public function joinOn(string $table, string $left, string $right, string $type = 'INNER'): self
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $table` | See signature for accepted type and optional default. |
| `string $left` | See signature for accepted type and optional default. |
| `string $right` | See signature for accepted type and optional default. |
| `string $type = 'INNER'` | See signature for accepted type and optional default. |

Return contract: `self`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->builder->joinOn($table, $left, $right, $type);
        return $this;
```

</details>

### `first()`

Returns `$this->get(1)[0] ?? null`.

```php
public function first(): ?array
```

Return contract: `?array`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->get(1)[0] ?? null;
```

</details>

### `like()`

Add a WHERE clause using LIKE pattern matching. Returns this instance for chaining on the successful path.

```php
public function like(array $conditions, bool $useNot = false): self
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `array $conditions` | Associative array of column => pattern pairs. |
| `bool $useNot = false` | When true, uses NOT LIKE instead of LIKE. |

Return contract: `self`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->builder->like($conditions, $useNot);
        return $this;
```

</details>

### `orderBy()`

Append an ORDER BY expression to the SELECT query. Multiple calls append multiple sort expressions in the order called. Returns this instance for chaining on the successful path.

```php
public function orderBy(string $column, string $direction = 'ASC'): self
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $column` | The column to sort by. |
| `string $direction = 'ASC'` | ASC or DESC. Defaults to ASC. |

Return contract: `self`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->builder->orderBy($column, $direction);
        return $this;
```

</details>

### `executeInsert()`

Execute the INSERT prepared by insert() and return the new row's ID.
 After a successful insert, all cached queries for the target table are invalidated. Because an INSERT carries no WHERE conditions, there is no basis for a narrower eviction; the entire table cache is flushed. Updates `$this->lastQuery`. Uses `invalidateAfterWrite()`.

```php
public function executeInsert(): ?int
```

Return contract: `?int`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$payload = $this->builder->buildInsert();
        $this->builder->reset();

        $stmt = $this->provider->execute($payload->sql, $payload->bindings);
        $stmt->closeCursor();

        $id = $this->provider->lastInsertId();

        $this->invalidateAfterWrite($payload->table);

        $this->lastQuery = $payload->sql;
        self::showDebugTrace();

        return $id ?: null;
```

</details>

### `get()`

Execute the SELECT prepared by select(), where(), join(), and orderBy(), then return all matching rows as an associative array.
 Read path when caching is active: 1. Check the cache. On a hit, return the stored rows immediately. 2. On a miss, execute the query against the database. 3. Store the result in the cache, indexed by the SQL string and the raw WHERE conditions, then return the rows.
 When the DoNotCache trait is present, steps 1 and 3 are skipped and the database is always queried directly. Updates `$this->lastQuery`. Uses `canCache()`.

```php
public function get(?int $limit = null, ?int $offset = null): array
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `?int $limit = null` | Maximum number of rows to return. |
| `?int $offset = null` | Number of rows to skip before returning results. |

Return contract: `array`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$payload = $this->builder->buildSelect($limit, $offset);
        $this->builder->reset();

        $this->lastQuery = $payload->sql;
        self::showDebugTrace();

        // Include binding values and types; never reuse pre-refactor SQL-only entries.
        $cacheKey = 'v2:' . hash('sha256', serialize([$payload->sql, $payload->bindings]));
        if ($this->canCache($payload->sql)) {
            $cached = $this->cache->get($payload->table, $cacheKey);
            if ($cached !== false) {
                return $cached;
            }
        }

        $stmt   = $this->provider->execute($payload->sql, $payload->bindings);
        $result = $stmt->fetchAll(PDO::FETCH_ASSOC);
        $stmt->closeCursor();

        if ($this->canCache($payload->sql))
            $this->cache->set($payload->table, $cacheKey, $result, $payload->conditions);

        return $result;
```

</details>

### `update()`

Execute the UPDATE prepared by where() and return whether any rows changed.
 After execution, all cached queries for the table are invalidated. This also covers predicates on columns different from the mutation filter. Updates `$this->lastQuery`. Uses `invalidateAfterWrite()`.

```php
public function update(array $data): bool
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `array $data` | Associative array of column => new value pairs to set. |

Return contract: `bool`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$payload = $this->builder->buildUpdate($data);
        $this->builder->reset();

        $stmt   = $this->provider->execute($payload->sql, $payload->bindings);
        $result = $stmt->rowCount() > 0;
        $stmt->closeCursor();

        $this->invalidateAfterWrite($payload->table);

        $this->lastQuery = $payload->sql;
        self::showDebugTrace();

        return $result;
```

</details>

### `delete()`

Execute the DELETE prepared by where() and return whether any rows were removed.
 Calling delete() without a preceding where() call throws a LogicException. To delete all rows intentionally, use where(['1' => '1']) first.
 All cached queries for the table are invalidated, as with update(). Updates `$this->lastQuery`. Uses `invalidateAfterWrite()`.

```php
public function delete(): bool
```

Return contract: `bool`.

Source PHPDoc declares: `\LogicException`. Refer to the implementation below for the actual branches.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$payload = $this->builder->buildDelete();
        $this->builder->reset();

        $stmt   = $this->provider->execute($payload->sql, $payload->bindings);
        $result = $stmt->rowCount() > 0;
        $stmt->closeCursor();

        $this->invalidateAfterWrite($payload->table);

        $this->lastQuery = $payload->sql;
        self::showDebugTrace();

        return $result;
```

</details>

### `transaction()`

Runs the transaction operation.

```php
public function transaction(callable $callback): mixed
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `callable $callback` | See signature for accepted type and optional default. |

Return contract: `mixed`.

Direct exception construction: `\LogicException`. Calls to collaborators can also propagate exceptions.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
if (!$this->provider instanceof \database\interface\ITransactionalProvider) {
            throw new \LogicException('This provider does not support transactions.');
        }
        return $this->provider->transaction(fn() => $callback($this));
```

</details>

### `canCache()`

Returns `$this->cacheOn && $this->builderSupportsCaching($sql) && !($this->provider instanceof \database\interface\ITransactionalProvider && $this->provider->inTransaction())`.

```php
private function canCache(string $sql): bool
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $sql` | See signature for accepted type and optional default. |

Return contract: `bool`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->cacheOn && $this->builderSupportsCaching($sql)
            && !($this->provider instanceof \database\interface\ITransactionalProvider && $this->provider->inTransaction());
```

</details>

### `invalidateAfterWrite()`

Runs the invalidateAfterWrite operation.

```php
private function invalidateAfterWrite(string $table): void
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
$cache = $this->cache;
        if ($this->provider instanceof \database\interface\ITransactionalProvider) {
            $this->provider->afterCommit(fn() => $cache->invalidateTable($table));
        } else $cache->invalidateTable($table);
```

</details>

### `queryTable()`

Returns `$this->builder->getTable()`.

```php
protected function queryTable(): string
```

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->builder->getTable();
```

</details>

### `builderSupportsCaching()`

Runs the builderSupportsCaching operation.

```php
private function builderSupportsCaching(string $sql): bool
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $sql` | See signature for accepted type and optional default. |

Return contract: `bool`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
// Join results also depend on other tables. Bypass caching until the cache
        // can track all referenced tables rather than only the primary table.
        return !preg_match('/\bJOIN\b/i', $sql);
```

</details>

### `getTables()`

Fetch all table and column definitions from the framework schema tables and store them in $this->tables for use by checkTable() and checkColumn().
 Results go through the normal get() path and are cached like any other SELECT query. Updates `$this->tables`. Uses `table()`. Returns this instance for chaining on the successful path.

```php
public function getTables(): self
```

Return contract: `self`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->tables = $this->table('awt_table')
            ->select(['*'])
            ->where(['1' => 1])
            ->join('awt_table_structure', 'awt_table.id = awt_table_structure.table_id')
            ->get();

        return $this;
```

</details>

### `checkTable()`

Check whether a table with the given name exists in the schema.
 Calls getTables() automatically if the schema has not been loaded yet. Uses `getTables()`.

```php
public function checkTable(string $table): bool
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $table` | The table name to look for. |

Return contract: `bool`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
if (empty($this->tables)) {
            $this->getTables();
        }

        foreach ($this->tables as $row) {
            if (isset($row['name']) && $row['name'] === $table) {
                return true;
            }
        }

        return false;
```

</details>

### `checkColumn()`

Check whether a specific column exists within a specific table.
 Calls getTables() automatically if the schema has not been loaded yet. Uses `getTables()`.

```php
public function checkColumn(string $table, string $column): bool
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $table` | The table to inspect. |
| `string $column` | The column name to look for within that table. |

Return contract: `bool`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
if (empty($this->tables)) {
            $this->getTables();
        }

        foreach ($this->tables as $row) {
            if (
                isset($row['name'], $row['column_name']) &&
                $row['name'] === $table &&
                $row['column_name'] === $column
            ) {
                return true;
            }
        }

        return false;
```

</details>

### `getLastQuery()`

Returns `$this->lastQuery`.

```php
public function getLastQuery(): string
```

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->lastQuery;
```

</details>

### `showDebugTrace()`

Print a chain of file/line references showing where the current SQL call originated. Output is suppressed unless both DEBUG and SHOW_SQL_CONNECTIONS_CALLS constants are defined and truthy.

```php
private static function showDebugTrace(): void
```

Return contract: `void`.

Direct effects visible in this implementation: output.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
if (!defined('DEBUG') || !DEBUG) {
            return;
        }

        if (!defined('SHOW_SQL_CONNECTIONS_CALLS') || !SHOW_SQL_CONNECTIONS_CALLS) {
            return;
        }

        echo 'SQL called by: ' . self::getCallerChain() . '<br>';
```

</details>

### `getCallerChain()`

Build a human-readable call chain from the current backtrace.
 Frames are reversed so the outermost caller appears first, making it easier to trace the origin of a query through layers of nested calls.

```php
private static function getCallerChain(): string
```

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$frames = debug_backtrace(DEBUG_BACKTRACE_IGNORE_ARGS);
        $parts  = [];

        foreach ($frames as $frame) {
            if (isset($frame['file'])) {
                $parts[] = basename($frame['file']) . ':' . ($frame['line'] ?? '?');
            }
        }

        return implode(' -> ', array_reverse($parts));
```

</details>

### `class_uses_recursive()`

Collect all traits used by a class and its full parent chain.
 PHP's built-in class_uses() only inspects the class it is directly given and does not walk up the inheritance tree. This method merges the trait lists for the given class and every parent class, ensuring that traits declared anywhere in the hierarchy are detected.
 Used at construction time to determine whether the DoNotCache trait is present on the concrete class being instantiated.

```php
private static function class_uses_recursive(object|string $class): array
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `object&#124;string $class` | The object instance or fully-qualified class name to inspect. |

Return contract: `array`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$results = [];

        foreach (array_merge([$class], class_parents($class)) as $c) {
            $results += class_uses($c);
        }

        return array_unique($results);
```

</details>

## Example

The framework bootstrap supplies constants/autoloading. Variables such as $controller, $dispatcher, $db, and paths below represent dependencies already initialized by the caller.

```php
namespace database;

use database\cache\DatabaseCache;
use database\interface\ICache;
use database\interface\IProvider;
use database\provider\DatabaseProvider;
use database\query\QueryBuilder;
use database\trait\DoNotCache;
use PDO;

$db = new \database\DatabaseManager();
$rows = $db->table('products')->select()
    ->where(['active' => true])->andWhere(['deleted_at' => null])->get(20, 0);
```

For a complete feature workflow, see [Database and schema guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Database-And-Models).
