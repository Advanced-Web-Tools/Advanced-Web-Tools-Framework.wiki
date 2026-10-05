# `database\creator\table\TableRegistry`

[Core index](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Reference) · [Database and schema guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Database-And-Models)

## Purpose

Maintains framework table metadata used for schema queries and model table inference.

## How it works

DatabaseManager delegates SQL construction to QueryBuilder and execution to IProvider. Values are bound; identifiers are validated. SELECT caches include bindings, writes invalidate the table, JOIN reads bypass caching, and managed transactions defer invalidation until commit.

## Declaration and source

Source: [awt_src/classes/database/creator/table/TableRegistry.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/awt_src/classes/database/creator/table/TableRegistry.php) (declaration near line 22).

```php
class TableRegistry implements ITableRegistry
```

Related contracts and collaborators (including the parent reference where available):

- [`database\DatabaseManager`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Database-DatabaseManager)
- [`database\creator\interface\ITableRegistry`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Database-Creator-Interface-ITableRegistry)

## Properties, constants, and enum cases

These are members declared in this file. Inherited members are documented on the parent reference. A typed property without a declaration default is uninitialized until assigned; constructor/setup assignments may initialize it. Private/protected members are implementation details.

### `$db`

```php
private readonly DatabaseManager $db;
```

Constructor-promoted property: initialized from the corresponding constructor argument. A default on that argument applies when omitted.

Used by `tableExists()`, `columnExists()`, `getTableId()`, `registerTable()`, `registerColumn()`, `unregisterTable()`, `unregisterColumn()`, `updateColumnType()`, `renameColumn()`. These operations describe how the state is initialized, read, or changed.

## Methods

Signatures are copied from PHP declarations, including visibility, parameter types/defaults, and return types. Prose describes local behavior; expandable implementation blocks preserve exact conditions. Some older PHPDoc describes historical behavior—use the shown implementation and feature guide when they differ.

### `__construct()`

There is no additional constructor body. Any constructor-promoted parameters initialize their corresponding properties.

```php
public function __construct(
        private readonly DatabaseManager $db,
    )
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `private readonly DatabaseManager $db` | The database manager used for all registry queries. |

Return contract: no explicit PHP return type.

### `tableExists()`

{@inheritdoc}

```php
public function tableExists(string $name): bool
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $name` | See signature for accepted type and optional default. |

Return contract: `bool`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$rows = $this->db
            ->table('awt_table')
            ->select(['id'])
            ->where(['name' => $name])
            ->get();

        return !empty($rows);
```

</details>

### `columnExists()`

{@inheritdoc} Uses `getTableId()`.

```php
public function columnExists(string $table, string $column): bool
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $table` | See signature for accepted type and optional default. |
| `string $column` | See signature for accepted type and optional default. |

Return contract: `bool`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$tableId = $this->getTableId($table);

        if ($tableId === null) {
            return false;
        }

        $rows = $this->db
            ->table('awt_table_structure')
            ->select(['id'])
            ->where(['table_id' => $tableId, 'column_name' => $column])
            ->get();

        return !empty($rows);
```

</details>

### `getTableId()`

{@inheritdoc}

```php
public function getTableId(string $name): ?int
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $name` | See signature for accepted type and optional default. |

Return contract: `?int`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$rows = $this->db
            ->table('awt_table')
            ->select(['id'])
            ->where(['name' => $name])
            ->get();

        return !empty($rows) ? (int) $rows[0]['id'] : null;
```

</details>

### `registerTable()`

Returns `(int) $this->db ->table('awt_table') ->insert(['name' => $name, 'creator' => $creatorId]) ->executeInsert()`.

```php
public function registerTable(string $name, int $creatorId): int
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $name` | See signature for accepted type and optional default. |
| `int $creatorId` | See signature for accepted type and optional default. |

Return contract: `int`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return (int) $this->db
            ->table('awt_table')
            ->insert(['name' => $name, 'creator' => $creatorId])
            ->executeInsert();
```

</details>

### `registerColumn()`

{@inheritdoc}

```php
public function registerColumn(int $tableId, string $columnName, string $columnType): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `int $tableId` | See signature for accepted type and optional default. |
| `string $columnName` | See signature for accepted type and optional default. |
| `string $columnType` | See signature for accepted type and optional default. |

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->db
            ->table('awt_table_structure')
            ->insert([
                'table_id'    => $tableId,
                'column_name' => $columnName,
                'column_type' => strtolower($columnType),
            ])
            ->executeInsert();
```

</details>

### `unregisterTable()`

{@inheritdoc} Uses `getTableId()`.

```php
public function unregisterTable(string $name): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $name` | See signature for accepted type and optional default. |

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$tableId = $this->getTableId($name);

        if ($tableId === null) {
            return;
        }

        // Remove all column entries first to satisfy any foreign key constraints
        // on awt_table_structure that reference awt_table.id.
        $this->db
            ->table('awt_table_structure')
            ->where(['table_id' => $tableId])
            ->delete();

        $this->db
            ->table('awt_table')
            ->where(['id' => $tableId])
            ->delete();
```

</details>

### `unregisterColumn()`

{@inheritdoc} Uses `getTableId()`.

```php
public function unregisterColumn(string $table, string $column): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $table` | See signature for accepted type and optional default. |
| `string $column` | See signature for accepted type and optional default. |

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$tableId = $this->getTableId($table);

        if ($tableId === null) {
            return;
        }

        $this->db
            ->table('awt_table_structure')
            ->where(['table_id' => $tableId, 'column_name' => $column])
            ->delete();
```

</details>

### `updateColumnType()`

{@inheritdoc} Uses `getTableId()`.

```php
public function updateColumnType(string $table, string $column, string $newType): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $table` | See signature for accepted type and optional default. |
| `string $column` | See signature for accepted type and optional default. |
| `string $newType` | See signature for accepted type and optional default. |

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$tableId = $this->getTableId($table);

        if ($tableId === null) {
            return;
        }

        $this->db
            ->table('awt_table_structure')
            ->where(['table_id' => $tableId, 'column_name' => $column])
            ->update(['column_type' => strtolower($newType)]);
```

</details>

### `renameColumn()`

{@inheritdoc} Uses `getTableId()`.

```php
public function renameColumn(string $table, string $oldName, string $newName): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $table` | See signature for accepted type and optional default. |
| `string $oldName` | See signature for accepted type and optional default. |
| `string $newName` | See signature for accepted type and optional default. |

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$tableId = $this->getTableId($table);

        if ($tableId === null) {
            return;
        }

        $this->db
            ->table('awt_table_structure')
            ->where(['table_id' => $tableId, 'column_name' => $oldName])
            ->update(['column_name' => $newName]);
```

</details>

## Example

The framework bootstrap supplies constants/autoloading. Variables such as $controller, $dispatcher, $db, and paths below represent dependencies already initialized by the caller.

```php
namespace database\creator\table;

use database\creator\interface\ITableRegistry;
use database\DatabaseManager;

// Integration helper: caller supplies the initialized component and inputs.
function useTableRegistry(\database\creator\table\TableRegistry $component, string $name): void
{
    $component->tableExists($name);
}
```

For a complete feature workflow, see [Database and schema guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Database-And-Models).
