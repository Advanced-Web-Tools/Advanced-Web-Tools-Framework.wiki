# database\creator\column\ColumnSQLBuilder

[Framework Internals](Framework-Internals) · [Subsystem overview](Internals-Database) · [Developer guide](Developer-Guide-Database-and-Models)

Source: [awt_src/classes/database/creator/column/ColumnSQLBuilder.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/database/creator/column/ColumnSQLBuilder.php) · Snapshot `8411f4287706`.

DatabaseManager delegates SQL generation to QueryBuilder, execution to IProvider, and result caching to ICache. Schema builders use MySQL DDL and the framework table registry.

## ColumnSQLBuilder

### Declaration and architectural role

```php
class ColumnSQLBuilder
```


Source description (behavioral corrections are recorded in [Known discrepancies](Documentation-Discrepancies)):

ColumnSQLBuilder

Sole responsibility: generate SQL fragments from a ColumnDefinition.
It holds no state of its own; every method is a pure transformation of
the definition it receives.

Three kinds of SQL are produced:

  buildColumnSQL()        The column definition clause used inside CREATE TABLE
                          or ALTER TABLE ADD COLUMN / MODIFY COLUMN.

  buildForeignKeySQL()    The FOREIGN KEY … REFERENCES … constraint clause,
                          used as a separate statement in ALTER TABLE or as
                          a trailing clause inside CREATE TABLE.

  buildIndexSQL()         A standalone CREATE INDEX statement for columns
                          whose index type is INDEX (non-primary, non-unique).
                          Primary and unique indexes are inlined by buildColumnSQL().

### Constants, enum cases, traits and properties

Declarations below preserve visibility, type, default and modifiers exactly. A typed property without an initializer remains uninitialized until its constructor or another method assigns it. Mutable fields belong to this instance unless marked `static`; readonly fields can be initialized once. Constructor-promoted properties are also listed below.

| Member | Declaration | Purpose or source contract |
| --- | --- | --- |
| const UNQUOTED_DEFAULTS | `private const UNQUOTED_DEFAULTS = [ 'CURRENT_TIMESTAMP', 'CURRENT_DATE', 'CURRENT_TIME', 'NOW()', 'NULL', 'TRUE', 'FALSE', '0', '1', ];` | SQL keyword defaults that must not be wrapped in single quotes. Comparisons are performed case-insensitively. |

### Method index

| Method | Signature |
| --- | --- |
| [buildColumnSQL](#method-buildcolumnsql) | `public function buildColumnSQL(ColumnDefinition $def): string` |
| [buildForeignKeySQL](#method-buildforeignkeysql) | `public function buildForeignKeySQL(ColumnDefinition $def): ?string` |
| [buildIndexSQL](#method-buildindexsql) | `public function buildIndexSQL(string $table, ColumnDefinition $def): ?string` |
| [buildDefaultClause](#method-builddefaultclause) | `private function buildDefaultClause(string $value, bool $asDefined): string` |
| [isNumericType](#method-isnumerictype) | `private function isNumericType(string $type): bool` |

<a id="method-buildcolumnsql"></a>

### `buildColumnSQL`

[Source line 56](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/database/creator/column/ColumnSQLBuilder.php#L56)

```php
public function buildColumnSQL(ColumnDefinition $def): string
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$def` | `ColumnDefinition $def` | The column to generate SQL for. |


Generate the column definition SQL fragment.

Covers: type, length, UNSIGNED, NULL/NOT NULL, DEFAULT, AUTO_INCREMENT,
inline PRIMARY KEY / UNIQUE, COMMENT, and AFTER positioning.

For ENUM and SET types the $enumValues list on the definition is used
to build the parenthesised value list instead of $length.

@param ColumnDefinition $def The column to generate SQL for.

@return string SQL fragment suitable for use in CREATE TABLE or ALTER TABLE.

Return expressions (including local callbacks): `$sql`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
/**
     * Generate the column definition SQL fragment.
     *
     * Covers: type, length, UNSIGNED, NULL/NOT NULL, DEFAULT, AUTO_INCREMENT,
     * inline PRIMARY KEY / UNIQUE, COMMENT, and AFTER positioning.
     *
     * For ENUM and SET types the $enumValues list on the definition is used
     * to build the parenthesised value list instead of $length.
     *
     * @param ColumnDefinition $def The column to generate SQL for.
     *
     * @return string SQL fragment suitable for use in CREATE TABLE or ALTER TABLE.
     */
    public function buildColumnSQL(ColumnDefinition $def): string
    {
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
    }
```


</details>

<a id="method-buildforeignkeysql"></a>

### `buildForeignKeySQL`

[Source line 112](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/database/creator/column/ColumnSQLBuilder.php#L112)

```php
public function buildForeignKeySQL(ColumnDefinition $def): ?string
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$def` | `ColumnDefinition $def` | The column whose foreign key to generate. |


Generate an ADD FOREIGN KEY constraint clause.

In a CREATE TABLE this is appended as a trailing element of the column
list. In an ALTER TABLE it becomes a separate ADD CONSTRAINT statement.

Returns null when the definition carries no foreign key configuration.

@param ColumnDefinition $def The column whose foreign key to generate.

@return string|null The constraint clause, or null if none is defined.

Return expressions (including local callbacks): `null`; `$sql`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
/**
     * Generate an ADD FOREIGN KEY constraint clause.
     *
     * In a CREATE TABLE this is appended as a trailing element of the column
     * list. In an ALTER TABLE it becomes a separate ADD CONSTRAINT statement.
     *
     * Returns null when the definition carries no foreign key configuration.
     *
     * @param ColumnDefinition $def The column whose foreign key to generate.
     *
     * @return string|null The constraint clause, or null if none is defined.
     */
    public function buildForeignKeySQL(ColumnDefinition $def): ?string
    {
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
    }
```


</details>

<a id="method-buildindexsql"></a>

### `buildIndexSQL`

[Source line 143](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/database/creator/column/ColumnSQLBuilder.php#L143)

```php
public function buildIndexSQL(string $table, ColumnDefinition $def): ?string
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$table` | `string $table` | The table the index belongs to. |
| `$def` | `ColumnDefinition $def` | The column to index. |


Generate a standalone CREATE INDEX statement for non-inline indexes.

Only emits SQL when the definition's index type is INDEX; primary and
unique indexes are already inlined by buildColumnSQL() and do not need
a separate statement.

@param string           $table The table the index belongs to.
@param ColumnDefinition $def   The column to index.

@return string|null A CREATE INDEX statement, or null when not applicable.

Return expressions (including local callbacks): `null`; `"CREATE INDEX {$indexName} ON {$table} ({$def->name})"`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
/**
     * Generate a standalone CREATE INDEX statement for non-inline indexes.
     *
     * Only emits SQL when the definition's index type is INDEX; primary and
     * unique indexes are already inlined by buildColumnSQL() and do not need
     * a separate statement.
     *
     * @param string           $table The table the index belongs to.
     * @param ColumnDefinition $def   The column to index.
     *
     * @return string|null A CREATE INDEX statement, or null when not applicable.
     */
    public function buildIndexSQL(string $table, ColumnDefinition $def): ?string
    {
        if ($def->index !== 'INDEX') {
            return null;
        }

        $indexName = "idx_{$table}_{$def->name}";
        return "CREATE INDEX `{$indexName}` ON `{$table}` (`{$def->name}`)";
    }
```


</details>

<a id="method-builddefaultclause"></a>

### `buildDefaultClause`

[Source line 161](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/database/creator/column/ColumnSQLBuilder.php#L161)

```php
private function buildDefaultClause(string $value, bool $asDefined): string
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$value` | `string $value` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |
| `$asDefined` | `bool $asDefined` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


Build the DEFAULT … clause, choosing whether to quote the value based
on whether it is a known SQL keyword expression.

Return expressions (including local callbacks): `" DEFAULT {$value}"`; `" DEFAULT '{$escaped}'"`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
// -------------------------------------------------------------------------
    // Helpers
    // -------------------------------------------------------------------------

    /**
     * Build the DEFAULT … clause, choosing whether to quote the value based
     * on whether it is a known SQL keyword expression.
     */
    private function buildDefaultClause(string $value, bool $asDefined): string
    {
        if ($asDefined || in_array(strtoupper($value), self::UNQUOTED_DEFAULTS, true)) {
            return " DEFAULT {$value}";
        }

        $escaped = str_replace("'", "''", $value);
        return " DEFAULT '{$escaped}'";
    }
```


</details>

<a id="method-isnumerictype"></a>

### `isNumericType`

[Source line 174](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/database/creator/column/ColumnSQLBuilder.php#L174)

```php
private function isNumericType(string $type): bool
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$type` | `string $type` | Expected class/type or enum selection according to the signature. |


Return true when the SQL type keyword accepts the UNSIGNED modifier.

Return expressions (including local callbacks): `in_array(strtoupper($type), [ 'TINYINT', 'SMALLINT', 'MEDIUMINT', 'INT', 'BIGINT', 'FLOAT', 'DOUBLE', 'DECIMAL', ], true)`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
/**
     * Return true when the SQL type keyword accepts the UNSIGNED modifier.
     */
    private function isNumericType(string $type): bool
    {
        return in_array(strtoupper($type), [
            'TINYINT', 'SMALLINT', 'MEDIUMINT', 'INT', 'BIGINT',
            'FLOAT', 'DOUBLE', 'DECIMAL',
        ], true);
    }
```


</details>
