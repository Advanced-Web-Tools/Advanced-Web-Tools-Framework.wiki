# `database\creator\column\ColumnSQLBuilder`

[Core index](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Reference) · [Database and schema guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Database-And-Models)

## Purpose

Converts a column definition into an SQL fragment for table creation.

## How it works

DatabaseManager delegates SQL construction to QueryBuilder and execution to IProvider. Values are bound; identifiers are validated. SELECT caches include bindings, writes invalidate the table, JOIN reads bypass caching, and managed transactions defer invalidation until commit.

## Declaration and source

Source: [awt_src/classes/database/creator/column/ColumnSQLBuilder.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/awt_src/classes/database/creator/column/ColumnSQLBuilder.php) (declaration near line 25).

```php
class ColumnSQLBuilder
```

## Properties, constants, and enum cases

These are members declared in this file. Inherited members are documented on the parent reference. A typed property without a declaration default is uninitialized until assigned; constructor/setup assignments may initialize it. Private/protected members are implementation details.

### `UNQUOTED_DEFAULTS`

```php
private const UNQUOTED_DEFAULTS = [
        'CURRENT_TIMESTAMP',
        'CURRENT_DATE',
        'CURRENT_TIME',
        'NOW()',
        'NULL',
        'TRUE',
        'FALSE',
        '0',
        '1',
    ];
```

Declared value: `[ 'CURRENT_TIMESTAMP', 'CURRENT_DATE', 'CURRENT_TIME', 'NOW()', 'NULL', 'TRUE', 'FALSE', '0', '1', ]`.

SQL keyword defaults that must not be wrapped in single quotes.
Comparisons are performed case-insensitively.

## Methods

Signatures are copied from PHP declarations, including visibility, parameter types/defaults, and return types. Prose describes local behavior; expandable implementation blocks preserve exact conditions. Some older PHPDoc describes historical behavior—use the shown implementation and feature guide when they differ.

### `buildColumnSQL()`

Generate the column definition SQL fragment.
 Covers: type, length, UNSIGNED, NULL/NOT NULL, DEFAULT, AUTO_INCREMENT, inline PRIMARY KEY / UNIQUE, COMMENT, and AFTER positioning.
 For ENUM and SET types the $enumValues list on the definition is used to build the parenthesised value list instead of $length. Uses `isNumericType()`, `buildDefaultClause()`.

```php
public function buildColumnSQL(ColumnDefinition $def): string
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `ColumnDefinition $def` | The column to generate SQL for. |

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$sql = "`{$def->name}` {$def->type}";

        // ENUM and SET derive their parenthesised list from $enumValues.
        if (in_array($def->type, ['ENUM', 'SET'], true) && !empty($def->enumValues)) {
            $quoted = array_map(fn(string $v) => "'{$v}'", $def->enumValues);
            $sql   .= '(' . implode(', ', $quoted) . ')';
        } elseif ($def->length !== '') {
            $sql .= "({$def->length})";
        }

        if ($def->unsigned && $this->isNumericType($def->type)) {
            $sql .= ' UNSIGNED';
        }

        $sql .= $def->nullable ? ' NULL' : ' NOT NULL';

        if ($def->default !== '') {
            $sql .= $this->buildDefaultClause($def->default, $def->defaultAsDefined);
        }

        if ($def->autoIncrement) {
            $sql .= ' AUTO_INCREMENT';
        }

        if ($def->index === 'PRIMARY') {
            $sql .= ' PRIMARY KEY';
        } elseif ($def->index === 'UNIQUE') {
            $sql .= ' UNIQUE';
        }

        if ($def->comment !== '') {
            $escaped = str_replace("'", "''", $def->comment);
            $sql    .= " COMMENT '{$escaped}'";
        }

        if ($def->after !== '') {
            $sql .= " AFTER `{$def->after}`";
        }

        return $sql;
```

</details>

### `buildForeignKeySQL()`

Generate an ADD FOREIGN KEY constraint clause.
 In a CREATE TABLE this is appended as a trailing element of the column list. In an ALTER TABLE it becomes a separate ADD CONSTRAINT statement.
 Returns null when the definition carries no foreign key configuration.

```php
public function buildForeignKeySQL(ColumnDefinition $def): ?string
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `ColumnDefinition $def` | The column whose foreign key to generate. |

Return contract: `?string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
if ($def->foreignKeyTable === null || $def->foreignKeyColumn === null) {
            return null;
        }

        $sql = "FOREIGN KEY (`{$def->name}`) REFERENCES `{$def->foreignKeyTable}`(`{$def->foreignKeyColumn}`)";

        if ($def->onDelete !== null) {
            $sql .= " ON DELETE {$def->onDelete}";
        }

        if ($def->onUpdate !== null) {
            $sql .= " ON UPDATE {$def->onUpdate}";
        }

        return $sql;
```

</details>

### `buildIndexSQL()`

Generate a standalone CREATE INDEX statement for non-inline indexes.
 Only emits SQL when the definition's index type is INDEX; primary and unique indexes are already inlined by buildColumnSQL() and do not need a separate statement.

```php
public function buildIndexSQL(string $table, ColumnDefinition $def): ?string
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $table` | The table the index belongs to. |
| `ColumnDefinition $def` | The column to index. |

Return contract: `?string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
if ($def->index !== 'INDEX') {
            return null;
        }

        $indexName = "idx_{$table}_{$def->name}";
        return "CREATE INDEX `{$indexName}` ON `{$table}` (`{$def->name}`)";
```

</details>

### `buildDefaultClause()`

Build the DEFAULT … clause, choosing whether to quote the value based on whether it is a known SQL keyword expression.

```php
private function buildDefaultClause(string $value, bool $asDefined): string
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $value` | See signature for accepted type and optional default. |
| `bool $asDefined` | See signature for accepted type and optional default. |

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
if ($asDefined || in_array(strtoupper($value), self::UNQUOTED_DEFAULTS, true)) {
            return " DEFAULT {$value}";
        }

        $escaped = str_replace("'", "''", $value);
        return " DEFAULT '{$escaped}'";
```

</details>

### `isNumericType()`

Returns `in_array(strtoupper($type), [ 'TINYINT', 'SMALLINT', 'MEDIUMINT', 'INT', 'BIGINT', 'FLOAT', 'DOUBLE', 'DECIMAL', ], true)`.

```php
private function isNumericType(string $type): bool
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $type` | See signature for accepted type and optional default. |

Return contract: `bool`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return in_array(strtoupper($type), [
            'TINYINT', 'SMALLINT', 'MEDIUMINT', 'INT', 'BIGINT',
            'FLOAT', 'DOUBLE', 'DECIMAL',
        ], true);
```

</details>

## Example

The framework bootstrap supplies constants/autoloading. Variables such as $controller, $dispatcher, $db, and paths below represent dependencies already initialized by the caller.

```php
namespace database\creator\column;

// Integration helper: caller supplies the initialized component and inputs.
function useColumnSQLBuilder(\database\creator\column\ColumnSQLBuilder $component, ColumnDefinition $def): void
{
    $component->buildColumnSQL($def);
}
```

For a complete feature workflow, see [Database and schema guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Database-And-Models).
