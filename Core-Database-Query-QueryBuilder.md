# `database\query\QueryBuilder`

[Core index](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Reference) · [Database and schema guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Database-And-Models)

## Purpose

Builds prepared SQL and bound values; retains query clauses until a payload is built or the query state is replaced.

## How it works

DatabaseManager delegates SQL construction to QueryBuilder and execution to IProvider. Values are bound; identifiers are validated. SELECT caches include bindings, writes invalidate the table, JOIN reads bypass caching, and managed transactions defer invalidation until commit.

## Declaration and source

Source: [awt_src/classes/database/query/QueryBuilder.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/awt_src/classes/database/query/QueryBuilder.php) (declaration near line 23).

```php
class QueryBuilder
```

## Properties, constants, and enum cases

These are members declared in this file. Inherited members are documented on the parent reference. A typed property without a declaration default is uninitialized until assigned; constructor/setup assignments may initialize it. Private/protected members are implementation details.

### `$parameterIndex`

```php
private int $parameterIndex = 0;
```

Declared default: `0`.

Used by `placeholder()`, `reset()`. These operations describe how the state is initialized, read, or changed.

### `$table`

```php
private string $table        = '';
```

Declared default: `''`.

Used by `table()`, `getTable()`, `select()`, `buildSelect()`, `buildInsert()`, `buildUpdate()`, `buildDelete()`, `reset()`. These operations describe how the state is initialized, read, or changed.

### `$selectClause`

```php
private string $selectClause = '';
```

Declared default: `''`.

Used by `select()`, `buildSelect()`, `reset()`. These operations describe how the state is initialized, read, or changed.

### `$joins`

```php
private array  $joins        = [];
```

Declared default: `[]`.

Used by `join()`, `buildSelect()`, `reset()`. These operations describe how the state is initialized, read, or changed.

### `$whereClause`

```php
private string $whereClause  = '';
```

Declared default: `''`.

Used by `where()`, `appendWhere()`, `like()`, `buildSelect()`, `buildUpdate()`, `buildDelete()`, `reset()`. These operations describe how the state is initialized, read, or changed.

### `$bindings`

```php
private array  $bindings     = [];
```

Declared default: `[]`.

Used by `where()`, `predicate()`, `like()`, `buildSelect()`, `buildUpdate()`, `buildDelete()`, `reset()`. These operations describe how the state is initialized, read, or changed.

### `$conditions`

```php
private array  $conditions   = [];
```

Declared default: `[]`.

Used by `where()`, `predicate()`, `like()`, `buildSelect()`, `buildUpdate()`, `buildDelete()`, `reset()`. These operations describe how the state is initialized, read, or changed.

### `$orderByClauses`

```php
private array  $orderByClauses = [];
```

Declared default: `[]`.

Used by `orderBy()`, `buildSelect()`, `reset()`. These operations describe how the state is initialized, read, or changed.

### `$insertColumns`

```php
private array  $insertColumns   = [];
```

Declared default: `[]`.

Used by `insert()`, `buildInsert()`, `reset()`. These operations describe how the state is initialized, read, or changed.

### `$insertBindings`

```php
private array  $insertBindings  = [];
```

Declared default: `[]`.

Used by `insert()`, `buildInsert()`, `reset()`. These operations describe how the state is initialized, read, or changed.

## Methods

Signatures are copied from PHP declarations, including visibility, parameter types/defaults, and return types. Prose describes local behavior; expandable implementation blocks preserve exact conditions. Some older PHPDoc describes historical behavior—use the shown implementation and feature guide when they differ.

### `table()`

Runs the table operation. Updates `$this->table`. Uses `assertIdentifier()`. Returns this instance for chaining on the successful path.

```php
public function table(string $name): self
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $name` | See signature for accepted type and optional default. |

Return contract: `self`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->assertIdentifier($name);
        $this->table = $name;
        return $this;
```

</details>

### `getTable()`

Returns `$this->table`.

```php
public function getTable(): string
```

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->table;
```

</details>

### `insert()`

Prepare column / binding lists for a future INSERT. Updates `$this->insertColumns[]`, `$this->insertBindings[$this->placeholder()]`. Uses `assertIdentifier()`, `placeholder()`. Returns this instance for chaining on the successful path.

```php
public function insert(array $data): self
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `array $data` | See signature for accepted type and optional default. |

Return contract: `self`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
foreach ($data as $column => $value) {
            $this->assertIdentifier((string) $column, false);
            $this->insertColumns[] = $column;
            $this->insertBindings[$this->placeholder()] = $value;
        }
        return $this;
```

</details>

### `select()`

Set the SELECT … FROM clause. Updates `$this->selectClause`. Returns this instance for chaining on the successful path.

```php
public function select(array $columns = ['*']): self
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `array $columns = ['*']` | See signature for accepted type and optional default. |

Return contract: `self`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->selectClause = 'SELECT ' . implode(', ', $columns) . " FROM {$this->table}";
        return $this;
```

</details>

### `join()`

Runs the join operation. Updates `$this->joins[]`. Uses `assertIdentifier()`. Returns this instance for chaining on the successful path.

```php
public function join(string $table, string $on, string $type = 'INNER'): self
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $table` | See signature for accepted type and optional default. |
| `string $on` | See signature for accepted type and optional default. |
| `string $type = 'INNER'` | See signature for accepted type and optional default. |

Return contract: `self`.

Direct exception construction: `\InvalidArgumentException`. Calls to collaborators can also propagate exceptions.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->assertIdentifier($table);
        $type = strtoupper($type);
        if (!in_array($type, ['INNER', 'LEFT', 'RIGHT', 'LEFT OUTER', 'RIGHT OUTER', 'CROSS'], true)) {
            throw new \InvalidArgumentException('Unsupported JOIN type.');
        }
        // Legacy ON expressions are trusted SQL. Use joinOn() with external identifiers.
        $this->joins[] = " {$type} JOIN {$table} ON {$on}";
        return $this;
```

</details>

### `where()`

Add a WHERE … = … (or != …) clause.
 Every column/value pair is also recorded in $this->conditions so that the cache layer can later invalidate by matching WHERE criteria. Updates `$this->bindings`, `$this->conditions`, `$this->whereClause`. Uses `predicate()`. Returns this instance for chaining on the successful path.

```php
public function where(array $conditions, bool $useNot = false, string $conjunction = 'AND'): self
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `array $conditions` | See signature for accepted type and optional default. |
| `bool $useNot = false` | See signature for accepted type and optional default. |
| `string $conjunction = 'AND'` | See signature for accepted type and optional default. |

Return contract: `self`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
// Preserve legacy replacement semantics, but discard replaced bindings.
        $this->bindings = [];
        $this->conditions = [];
        $this->whereClause = $conditions === [] ? '' : ' WHERE ' . $this->predicate($conditions, $useNot ? '!=' : '=', $conjunction);
        return $this;
```

</details>

### `andWhere()`

Returns `$this->appendWhere($conditions, $useNot, 'AND')`.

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
return $this->appendWhere($conditions, $useNot, 'AND');
```

</details>

### `orWhere()`

Returns `$this->appendWhere($conditions, $useNot, 'OR')`.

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
return $this->appendWhere($conditions, $useNot, 'OR');
```

</details>

### `appendWhere()`

Runs the appendWhere operation. Updates `$this->whereClause`. Uses `predicate()`. Returns this instance for chaining on the successful path.

```php
private function appendWhere(array $conditions, bool $useNot, string $conjunction): self
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `array $conditions` | See signature for accepted type and optional default. |
| `bool $useNot` | See signature for accepted type and optional default. |
| `string $conjunction` | See signature for accepted type and optional default. |

Return contract: `self`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
if ($conditions === []) return $this;
        $predicate = $this->predicate($conditions, $useNot ? '!=' : '=', 'AND');
        $this->whereClause = $this->whereClause === '' ? ' WHERE ' . $predicate
            : ' WHERE (' . substr($this->whereClause, 7) . ') ' . $conjunction . ' (' . $predicate . ')';
        return $this;
```

</details>

### `predicate()`

Runs the predicate operation. Updates `$this->conditions[$column]`, `$this->bindings[$placeholder]`. Uses `assertIdentifier()`, `placeholder()`, `sanitiseConjunction()`.

```php
private function predicate(array $conditions, string $operator, string $conjunction): string
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `array $conditions` | See signature for accepted type and optional default. |
| `string $operator` | See signature for accepted type and optional default. |
| `string $conjunction` | See signature for accepted type and optional default. |

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$clauses = [];
        foreach ($conditions as $column => $value) {
            $this->assertIdentifier((string) $column, true, true);
            $this->conditions[$column] = $value;
            if ($value === null && in_array($operator, ['=', '!='], true)) {
                $clauses[] = $column . ($operator === '=' ? ' IS NULL' : ' IS NOT NULL');
            } else {
                $placeholder = $this->placeholder();
                $clauses[] = "{$column} {$operator} {$placeholder}";
                $this->bindings[$placeholder] = $value;
            }
        }
        return implode(' ' . $this->sanitiseConjunction($conjunction) . ' ', $clauses);
```

</details>

### `placeholder()`

Returns `':p' . ++$this->parameterIndex`.

```php
private function placeholder(): string
```

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return ':p' . ++$this->parameterIndex;
```

</details>

### `assertIdentifier()`

Runs the assertIdentifier operation.

```php
private function assertIdentifier(string $identifier, bool $qualified = true, bool $numeric = false): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $identifier` | See signature for accepted type and optional default. |
| `bool $qualified = true` | See signature for accepted type and optional default. |
| `bool $numeric = false` | See signature for accepted type and optional default. |

Return contract: `void`.

Direct exception construction: `\InvalidArgumentException`. Calls to collaborators can also propagate exceptions.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
if ($numeric && preg_match('/^[0-9]+$/D', $identifier)) return;
        $part = '(?:[A-Za-z_][A-Za-z0-9_]*|`[A-Za-z_][A-Za-z0-9_]*`)';
        $pattern = $qualified ? '/^' . $part . '(?:\\.' . $part . ')*$/D' : '/^' . $part . '$/D';
        if (!preg_match($pattern, $identifier)) throw new \InvalidArgumentException("Invalid SQL identifier: {$identifier}");
```

</details>

### `joinOn()`

Runs the joinOn operation. Uses `assertIdentifier()`, `join()`.

```php
public function joinOn(string $table, string $leftColumn, string $rightColumn, string $type = 'INNER'): self
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $table` | See signature for accepted type and optional default. |
| `string $leftColumn` | See signature for accepted type and optional default. |
| `string $rightColumn` | See signature for accepted type and optional default. |
| `string $type = 'INNER'` | See signature for accepted type and optional default. |

Return contract: `self`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->assertIdentifier($leftColumn);
        $this->assertIdentifier($rightColumn);
        return $this->join($table, "{$leftColumn} = {$rightColumn}", $type);
```

</details>

### `like()`

Add a WHERE … LIKE … clause. Updates `$this->bindings`, `$this->conditions`, `$this->whereClause`. Uses `predicate()`. Returns this instance for chaining on the successful path.

```php
public function like(array $conditions, bool $useNot = false): self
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
$this->bindings = [];
        $this->conditions = [];
        $this->whereClause = $conditions === [] ? '' : ' WHERE ' . $this->predicate($conditions, $useNot ? 'NOT LIKE' : 'LIKE', 'AND');
        return $this;
```

</details>

### `orderBy()`

Runs the orderBy operation. Updates `$this->orderByClauses[]`. Uses `assertIdentifier()`. Returns this instance for chaining on the successful path.

```php
public function orderBy(string $column, string $direction = 'ASC'): self
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $column` | See signature for accepted type and optional default. |
| `string $direction = 'ASC'` | See signature for accepted type and optional default. |

Return contract: `self`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->assertIdentifier($column);
        $direction              = strtoupper($direction) === 'DESC' ? 'DESC' : 'ASC';
        $this->orderByClauses[] = "{$column} {$direction}";
        return $this;
```

</details>

### `buildSelect()`

Runs the buildSelect operation.

```php
public function buildSelect(?int $limit = null, ?int $offset = null): QueryPayload
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `?int $limit = null` | See signature for accepted type and optional default. |
| `?int $offset = null` | See signature for accepted type and optional default. |

Return contract: `QueryPayload`.

Direct exception construction: `\InvalidArgumentException`. Calls to collaborators can also propagate exceptions.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
if (($limit !== null && $limit < 0) || ($offset !== null && $offset < 0)) {
            throw new \InvalidArgumentException('Pagination values must be nonnegative.');
        }
        $sql      = $this->selectClause . implode('', $this->joins) . $this->whereClause;
        $bindings = $this->bindings;

        if (!empty($this->orderByClauses)) {
            $sql .= ' ORDER BY ' . implode(', ', $this->orderByClauses);
        }

        if ($limit !== null) {
            $sql             .= ' LIMIT :limit';
            $bindings[':limit'] = $limit;

            if ($offset !== null) {
                $sql               .= ' OFFSET :offset';
                $bindings[':offset'] = $offset;
            }
        }

        return new QueryPayload($sql, $bindings, $this->table, $this->conditions);
```

</details>

### `buildInsert()`

Runs the buildInsert operation. Updates `$this->insertColumns`.

```php
public function buildInsert(): QueryPayload
```

Return contract: `QueryPayload`.

Direct exception construction: `\InvalidArgumentException`. Calls to collaborators can also propagate exceptions.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
if ($this->insertColumns === []) throw new \InvalidArgumentException('Cannot insert an empty attribute list.');
        if (count($this->insertColumns) !== count($this->insertBindings)) {
            throw new \InvalidArgumentException('Column count does not match value count.');
        }

        $sql = sprintf(
            'INSERT INTO %s (%s) VALUES (%s)',
            $this->table,
            implode(', ', $this->insertColumns),
            implode(', ', array_keys($this->insertBindings))
        );

        return new QueryPayload($sql, $this->insertBindings, $this->table, []);
```

</details>

### `buildUpdate()`

Build an UPDATE query.
 SET bindings use the prefix "set_" to avoid placeholder collisions when the same column appears in both SET and WHERE (e.g. UPDATE t SET name=? WHERE name=?). Uses `assertIdentifier()`, `placeholder()`.

```php
public function buildUpdate(array $data): QueryPayload
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `array $data` | See signature for accepted type and optional default. |

Return contract: `QueryPayload`.

Direct exception construction: `\InvalidArgumentException`. Calls to collaborators can also propagate exceptions.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
if ($data === []) throw new \InvalidArgumentException('Cannot update an empty attribute list.');
        $setClauses  = [];
        $setBindings = [];

        foreach ($data as $column => $value) {
            $this->assertIdentifier((string) $column, false);
            if ($value instanceof SqlExpression || $value === 'DEFAULT') {
                $expression = $value instanceof SqlExpression ? $value->sql : 'DEFAULT';
                $setClauses[] = "{$column} = {$expression}";
            } else {
                $placeholder = $this->placeholder();
                $setClauses[]           = "{$column} = {$placeholder}";
                $setBindings[$placeholder] = $value instanceof BoundValue ? $value->value : $value;
            }
        }

        $sql      = "UPDATE {$this->table} SET " . implode(', ', $setClauses) . $this->whereClause;
        $bindings = array_merge($setBindings, $this->bindings);

        return new QueryPayload($sql, $bindings, $this->table, $this->conditions);
```

</details>

### `buildDelete()`

Build a DELETE query — refuses to build without a WHERE clause. Updates `$this->whereClause`.

```php
public function buildDelete(): QueryPayload
```

Return contract: `QueryPayload`.

Direct exception construction: `\LogicException`. Calls to collaborators can also propagate exceptions.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
if ($this->whereClause === '') {
            throw new \LogicException(
                'DELETE without a WHERE clause is not allowed. ' .
                "Use ->where(['1' => '1']) if a full-table delete is truly intended."
            );
        }

        $sql = "DELETE FROM {$this->table}" . $this->whereClause;
        return new QueryPayload($sql, $this->bindings, $this->table, $this->conditions);
```

</details>

### `reset()`

Runs the reset operation. Updates `$this->parameterIndex`, `$this->table`, `$this->selectClause`, `$this->joins`, `$this->whereClause`, `$this->bindings`, `$this->conditions`, `$this->orderByClauses`, `$this->insertColumns`, `$this->insertBindings`.

```php
public function reset(): void
```

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->parameterIndex = 0;
        $this->table           = '';
        $this->selectClause    = '';
        $this->joins           = [];
        $this->whereClause     = '';
        $this->bindings        = [];
        $this->conditions      = [];
        $this->orderByClauses  = [];
        $this->insertColumns   = [];
        $this->insertBindings  = [];
```

</details>

### `sanitiseConjunction()`

Runs the sanitiseConjunction operation.

```php
private function sanitiseConjunction(string $conjunction): string
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $conjunction` | See signature for accepted type and optional default. |

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$upper = strtoupper($conjunction);
        return in_array($upper, ['AND', 'OR'], true) ? $upper : 'AND';
```

</details>

## Example

The framework bootstrap supplies constants/autoloading. Variables such as $controller, $dispatcher, $db, and paths below represent dependencies already initialized by the caller.

```php
namespace database\query;

$builder = new \database\query\QueryBuilder();
$payload = $builder->table('products')->select()->where(['id' => 1])->buildSelect(1, 0);
```

For a complete feature workflow, see [Database and schema guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Database-And-Models).
