# `database\creator\TableWizard`

[Core index](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Reference) · [Database and schema guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Database-And-Models)

## Purpose

Creates and inspects database tables using column definitions and the configured schema registry.

## How it works

DatabaseManager delegates SQL construction to QueryBuilder and execution to IProvider. Values are bound; identifiers are validated. SELECT caches include bindings, writes invalidate the table, JOIN reads bypass caching, and managed transactions defer invalidation until commit.

## Declaration and source

Source: [awt_src/classes/database/creator/TableWizard.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/awt_src/classes/database/creator/TableWizard.php) (declaration near line 44).

```php
class TableWizard
```

Related contracts and collaborators (including the parent reference where available):

- [`database\DatabaseManager`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Database-DatabaseManager)
- [`database\cache\DatabaseCache`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Database-Cache-DatabaseCache)
- [`database\creator\column\ColumnSQLBuilder`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Database-Creator-Column-ColumnSQLBuilder)
- [`database\creator\interface\ITableRegistry`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Database-Creator-Interface-ITableRegistry)
- [`database\creator\interface\ITableSchemaProvider`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Database-Creator-Interface-ITableSchemaProvider)
- [`database\creator\table\TableRegistry`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Database-Creator-Table-TableRegistry)
- [`database\creator\table\TableSchemaProvider`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Database-Creator-Table-TableSchemaProvider)
- [`database\provider\DatabaseProvider`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Database-Provider-DatabaseProvider)
- [`database\query\QueryBuilder`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Database-Query-QueryBuilder)

## Properties, constants, and enum cases

These are members declared in this file. Inherited members are documented on the parent reference. A typed property without a declaration default is uninitialized until assigned; constructor/setup assignments may initialize it. Private/protected members are implementation details.

### `$columns`

```php
private array $columns = [];
```

Declared default: `[]`.

Columns queued for the next createTable() call.

### `$sqlBuilder`

```php
private ColumnSQLBuilder $sqlBuilder;
```

Used by `__construct()`, `createTable()`, `addColumnToTable()`, `modifyColumn()`. These operations describe how the state is initialized, read, or changed.

### `$creatorId`

```php
private readonly int                  $creatorId;
```

Constructor-promoted property: initialized from the corresponding constructor argument. A default on that argument applies when omitted.

Used by `createTable()`, `renameTable()`. These operations describe how the state is initialized, read, or changed.

### `$schema`

```php
private readonly ITableSchemaProvider $schema = new TableSchemaProvider(new DatabaseProvider());
```

Declared default: `new TableSchemaProvider(new DatabaseProvider())`.

Constructor-promoted property: initialized from the corresponding constructor argument. A default on that argument applies when omitted.

Used by `createTable()`, `dropTable()`, `renameTable()`, `addColumnToTable()`, `dropColumn()`, `modifyColumn()`, `renameColumn()`, `addIndex()`, `dropIndex()`. These operations describe how the state is initialized, read, or changed.

### `$registry`

```php
private readonly ITableRegistry       $registry = new TableRegistry(new DatabaseManager());
```

Declared default: `new TableRegistry(new DatabaseManager())`.

Constructor-promoted property: initialized from the corresponding constructor argument. A default on that argument applies when omitted.

Used by `createTable()`, `dropTable()`, `renameTable()`, `addColumnToTable()`, `dropColumn()`, `modifyColumn()`, `renameColumn()`, `tableExists()`, `columnExists()`. These operations describe how the state is initialized, read, or changed.

## Methods

Signatures are copied from PHP declarations, including visibility, parameter types/defaults, and return types. Prose describes local behavior; expandable implementation blocks preserve exact conditions. Some older PHPDoc describes historical behavior—use the shown implementation and feature guide when they differ.

### `__construct()`

Initializes the instance and its dependencies. Constructor-promoted parameters also initialize the properties documented above.

```php
public function __construct(
        private readonly int                  $creatorId,
        private readonly ITableSchemaProvider $schema = new TableSchemaProvider(new DatabaseProvider()),
        private readonly ITableRegistry       $registry = new TableRegistry(new DatabaseManager()),
    )
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `private readonly int $creatorId` | The package/plugin ID recorded against new tables. |
| `private readonly ITableSchemaProvider $schema = new TableSchemaProvider(new DatabaseProvider())` | Executes DDL against the database. |
| `private readonly ITableRegistry $registry = new TableRegistry(new DatabaseManager())` | Reads and writes the framework schema registry. |

Return contract: no explicit PHP return type.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->sqlBuilder = new ColumnSQLBuilder();
```

</details>

### `create()`

Convenience static constructor that wires the default concrete collaborators automatically.

```php
public static function create(int $creatorId): self
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `int $creatorId` | The package/plugin ID for the new tables. |

Return contract: `self`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$provider = new DatabaseProvider();
        $db       = new DatabaseManager($provider, new QueryBuilder(), new DatabaseCache());

        return new self(
            creatorId: $creatorId,
            schema:    new TableSchemaProvider($provider),
            registry:  new TableRegistry($db),
        );
```

</details>

### `addColumn()`

Queue a column to be included in the next createTable() call. Has no effect on existing tables; use addColumnToTable() for that. Updates `$this->columns[]`. Returns this instance for chaining on the successful path.

```php
public function addColumn(ColumnCreator $column): self
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `ColumnCreator $column` | The column definition to queue. |

Return contract: `self`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->columns[] = $column;
        return $this;
```

</details>

### `createTable()`

Create a new database table from the columns queued via addColumn().
 The table is built with ENGINE=InnoDB and utf8mb4_general_ci collation. Foreign key constraints are appended as trailing clauses inside the CREATE TABLE statement, separate from the column definitions. Regular (non-unique) INDEX columns are created as standalone statements after the table itself has been created.
 On success, the table and all its columns are recorded in the registry. The column queue is cleared after each call regardless of outcome. Updates `$this->columns`.

```php
public function createTable(string $tableName): bool
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $tableName` | The name of the table to create. |

Return contract: `bool`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
if ($this->registry->tableExists($tableName)) {
            return false;
        }

        $columnClauses     = [];
        $foreignKeyClauses = [];

        foreach ($this->columns as $column) {
            $def                = $column->build();
            $columnClauses[]    = $this->sqlBuilder->buildColumnSQL($def);

            $fk = $this->sqlBuilder->buildForeignKeySQL($def);
            if ($fk !== null) {
                $foreignKeyClauses[] = $fk;
            }
        }

        $allClauses = implode(",\n    ", array_merge($columnClauses, $foreignKeyClauses));
        $sql        = "CREATE TABLE `{$tableName}` (\n    {$allClauses}\n) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_general_ci;";

        $result = $this->schema->executeDDL($sql);

        if ($result) {
            $tableId = $this->registry->registerTable($tableName, $this->creatorId);

            foreach ($this->columns as $column) {
                $def = $column->build();
                $this->registry->registerColumn($tableId, $def->name, $def->type);

                // Standalone index statements are run after the table exists.
                $indexSQL = $this->sqlBuilder->buildIndexSQL($tableName, $def);
                if ($indexSQL !== null) {
                    $this->schema->executeDDL($indexSQL);
                }
            }
        }

        $this->columns = [];
        return $result;
```

</details>

### `dropTable()`

Drop a table from the database and remove all of its entries from the framework schema registry.

```php
public function dropTable(string $tableName): bool
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $tableName` | The table to drop. |

Return contract: `bool`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
if (!$this->registry->tableExists($tableName)) {
            return false;
        }

        $result = $this->schema->executeDDL("DROP TABLE `{$tableName}`");

        if ($result) {
            $this->registry->unregisterTable($tableName);
        }

        return $result;
```

</details>

### `renameTable()`

Rename an existing table and update its entry in the registry.

```php
public function renameTable(string $from, string $to): bool
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $from` | Current table name. |
| `string $to` | New table name. |

Return contract: `bool`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
if (!$this->registry->tableExists($from)) {
            return false;
        }

        $result = $this->schema->executeDDL("RENAME TABLE `{$from}` TO `{$to}`");

        if ($result) {
            // Re-register the table under the new name, preserving the creator ID.
            $tableId = $this->registry->getTableId($from);
            $this->registry->unregisterTable($from);
            // registerTable creates a new entry; we pass the original creator ID.
            $this->registry->registerTable($to, $this->creatorId);
        }

        return $result;
```

</details>

### `addColumnToTable()`

Add a new column to an existing table.
 When the column carries a foreign key, the ADD COLUMN and ADD FOREIGN KEY statements are issued as two separate ALTER TABLE calls. Concatenating a FOREIGN KEY clause directly onto ADD COLUMN is invalid SQL.
 When the column carries a regular INDEX, a standalone CREATE INDEX statement is issued after the column is added.

```php
public function addColumnToTable(string $tableName, ColumnCreator $column): bool
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $tableName` | The table to alter. |
| `ColumnCreator $column` | The column to add. |

Return contract: `bool`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
if ($this->registry->columnExists($tableName, $column->getName())) {
            return false;
        }

        $def    = $column->build();
        $result = $this->schema->executeDDL(
            "ALTER TABLE `{$tableName}` ADD COLUMN " . $this->sqlBuilder->buildColumnSQL($def)
        );

        if (!$result) {
            return false;
        }

        // Foreign key must be a separate ALTER TABLE statement.
        $fkSQL = $this->sqlBuilder->buildForeignKeySQL($def);
        if ($fkSQL !== null) {
            $this->schema->executeDDL("ALTER TABLE `{$tableName}` ADD {$fkSQL}");
        }

        // Standalone index statement when the column is marked INDEX.
        $indexSQL = $this->sqlBuilder->buildIndexSQL($tableName, $def);
        if ($indexSQL !== null) {
            $this->schema->executeDDL($indexSQL);
        }

        $tableId = $this->registry->getTableId($tableName);
        if ($tableId !== null) {
            $this->registry->registerColumn($tableId, $def->name, $def->type);
        }

        return true;
```

</details>

### `dropColumn()`

Remove a column from an existing table.

```php
public function dropColumn(string $tableName, string $columnName): bool
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $tableName` | The table to alter. |
| `string $columnName` | The column to drop. |

Return contract: `bool`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
if (!$this->registry->columnExists($tableName, $columnName)) {
            return false;
        }

        $result = $this->schema->executeDDL(
            "ALTER TABLE `{$tableName}` DROP COLUMN `{$columnName}`"
        );

        if ($result) {
            $this->registry->unregisterColumn($tableName, $columnName);
        }

        return $result;
```

</details>

### `modifyColumn()`

Change the definition of an existing column (type, length, nullability, default, etc.) using MODIFY COLUMN.
 The column must already exist. To rename a column, use renameColumn().

```php
public function modifyColumn(string $tableName, ColumnCreator $column): bool
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $tableName` | The table to alter. |
| `ColumnCreator $column` | The new column definition. The name must |

Return contract: `bool`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
if (!$this->registry->columnExists($tableName, $column->getName())) {
            return false;
        }

        $def    = $column->build();
        $result = $this->schema->executeDDL(
            "ALTER TABLE `{$tableName}` MODIFY COLUMN " . $this->sqlBuilder->buildColumnSQL($def)
        );

        if ($result) {
            $this->registry->updateColumnType($tableName, $def->name, $def->type);
        }

        return $result;
```

</details>

### `renameColumn()`

Rename a column using ALTER TABLE RENAME COLUMN.
 Requires MySQL 8.0+ or MariaDB 10.5.2+. On older engines, use modifyColumn() with the new name and full type definition instead.

```php
public function renameColumn(string $tableName, string $from, string $to): bool
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $tableName` | The table to alter. |
| `string $from` | The current column name. |
| `string $to` | The new column name. |

Return contract: `bool`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
if (!$this->registry->columnExists($tableName, $from)) {
            return false;
        }

        $result = $this->schema->executeDDL(
            "ALTER TABLE `{$tableName}` RENAME COLUMN `{$from}` TO `{$to}`"
        );

        if ($result) {
            $this->registry->renameColumn($tableName, $from, $to);
        }

        return $result;
```

</details>

### `addIndex()`

Add a named index to a column on an existing table.

```php
public function addIndex(
        string $tableName,
        string $columnName,
        string $indexType = 'INDEX',
        string $indexName = '',
    ): bool
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $tableName` | The table to add the index to. |
| `string $columnName` | The column to index. |
| `string $indexType = 'INDEX'` | INDEX or UNIQUE. Defaults to INDEX. |
| `string $indexName = ''` | Optional custom index name. When empty, a name |

Return contract: `bool`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$indexType = strtoupper($indexType);
        $name      = $indexName !== '' ? $indexName : "idx_{$tableName}_{$columnName}";

        $sql = match ($indexType) {
            'UNIQUE' => "CREATE UNIQUE INDEX `{$name}` ON `{$tableName}` (`{$columnName}`)",
            default  => "CREATE INDEX `{$name}` ON `{$tableName}` (`{$columnName}`)",
        };

        return $this->schema->executeDDL($sql);
```

</details>

### `dropIndex()`

Returns `$this->schema->executeDDL( "DROP INDEX \`{$indexName}\` ON \`{$tableName}\`" )`.

```php
public function dropIndex(string $tableName, string $indexName): bool
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $tableName` | The table that owns the index. |
| `string $indexName` | The index name to drop. |

Return contract: `bool`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->schema->executeDDL(
            "DROP INDEX `{$indexName}` ON `{$tableName}`"
        );
```

</details>

### `tableExists()`

Returns `$this->registry->tableExists($name)`.

```php
public function tableExists(string $name): bool
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $name` | The table name to check. |

Return contract: `bool`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->registry->tableExists($name);
```

</details>

### `columnExists()`

Returns `$this->registry->columnExists($table, $column)`.

```php
public function columnExists(string $table, string $column): bool
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $table` | The table to inspect. |
| `string $column` | The column name to check. |

Return contract: `bool`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->registry->columnExists($table, $column);
```

</details>

## Example

The framework bootstrap supplies constants/autoloading. Variables such as $controller, $dispatcher, $db, and paths below represent dependencies already initialized by the caller.

```php
namespace database\creator;

use database\cache\DatabaseCache;
use database\creator\column\ColumnSQLBuilder;
use database\creator\interface\ITableRegistry;
use database\creator\interface\ITableSchemaProvider;
use database\creator\table\TableRegistry;
use database\creator\table\TableSchemaProvider;
use database\DatabaseManager;
use database\provider\DatabaseProvider;
use database\query\QueryBuilder;

// Integration helper: caller supplies the initialized component and inputs.
function useTableWizard(\database\creator\TableWizard $component, int $creatorId): void
{
    \database\creator\TableWizard::create($creatorId);
}
```

For a complete feature workflow, see [Database and schema guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Database-And-Models).
