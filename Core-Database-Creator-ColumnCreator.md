# `database\creator\ColumnCreator`

[Core index](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Reference) · [Database and schema guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Database-And-Models)

## Purpose

Fluent builder for a database column definition, including its type, default, nullability, and keys.

## How it works

DatabaseManager delegates SQL construction to QueryBuilder and execution to IProvider. Values are bound; identifiers are validated. SELECT caches include bindings, writes invalidate the table, JOIN reads bypass caching, and managed transactions defer invalidation until commit.

## Declaration and source

Source: [awt_src/classes/database/creator/ColumnCreator.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/awt_src/classes/database/creator/ColumnCreator.php) (declaration near line 37).

```php
class ColumnCreator
```

Related contracts and collaborators (including the parent reference where available):

- [`database\creator\column\ColumnDefinition`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Database-Creator-Column-ColumnDefinition)
- [`database\creator\column\ColumnSQLBuilder`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Database-Creator-Column-ColumnSQLBuilder)

## Properties, constants, and enum cases

These are members declared in this file. Inherited members are documented on the parent reference. A typed property without a declaration default is uninitialized until assigned; constructor/setup assignments may initialize it. Private/protected members are implementation details.

### `$name`

```php
private string  $name             = '';
```

Declared default: `''`.

Used by `build()`, `getName()`. These operations describe how the state is initialized, read, or changed.

### `$type`

```php
private string  $type             = '';
```

Declared default: `''`.

Used by `build()`, `getType()`. These operations describe how the state is initialized, read, or changed.

### `$length`

```php
private string  $length           = '';
```

Declared default: `''`.

Used by `build()`. These operations describe how the state is initialized, read, or changed.

### `$nullable`

```php
private bool    $nullable         = false;
```

Declared default: `false`.

Used by `nullable()`, `build()`. These operations describe how the state is initialized, read, or changed.

### `$default`

```php
private string  $default          = '';
```

Declared default: `''`.

Used by `{closure}()`, `build()`. These operations describe how the state is initialized, read, or changed.

### `$defaultAsDefined`

```php
private bool    $defaultAsDefined = false;
```

Declared default: `false`.

Used by `{closure}()`, `build()`. These operations describe how the state is initialized, read, or changed.

### `$autoIncrement`

```php
private bool    $autoIncrement    = false;
```

Declared default: `false`.

Used by `autoIncrement()`, `build()`. These operations describe how the state is initialized, read, or changed.

### `$unsigned`

```php
private bool    $unsigned         = false;
```

Declared default: `false`.

Used by `unsigned()`, `build()`. These operations describe how the state is initialized, read, or changed.

### `$index`

```php
private string  $index            = '';
```

Declared default: `''`.

Used by `primary()`, `unique()`, `index()`, `build()`. These operations describe how the state is initialized, read, or changed.

### `$comment`

```php
private string  $comment          = '';
```

Declared default: `''`.

Used by `comment()`, `build()`. These operations describe how the state is initialized, read, or changed.

### `$after`

```php
private string  $after            = '';
```

Declared default: `''`.

Used by `after()`, `build()`. These operations describe how the state is initialized, read, or changed.

### `$enumValues`

```php
private array   $enumValues       = [];
```

Declared default: `[]`.

Used by `build()`. These operations describe how the state is initialized, read, or changed.

### `$fkTable`

```php
private ?string $fkTable          = null;
```

Declared default: `null`.

Used by `foreignKey()`, `build()`. These operations describe how the state is initialized, read, or changed.

### `$fkColumn`

```php
private ?string $fkColumn         = null;
```

Declared default: `null`.

Used by `foreignKey()`, `build()`. These operations describe how the state is initialized, read, or changed.

### `$onDelete`

```php
private ?string $onDelete         = null;
```

Declared default: `null`.

Used by `foreignKey()`, `build()`. These operations describe how the state is initialized, read, or changed.

### `$onUpdate`

```php
private ?string $onUpdate         = null;
```

Declared default: `null`.

Used by `foreignKey()`, `build()`. These operations describe how the state is initialized, read, or changed.

### `$sqlBuilder`

```php
private ColumnSQLBuilder $sqlBuilder;
```

Used by `__construct()`, `generateColumnSQL()`, `generateForeignKeySQL()`. These operations describe how the state is initialized, read, or changed.

## Methods

Signatures are copied from PHP declarations, including visibility, parameter types/defaults, and return types. Prose describes local behavior; expandable implementation blocks preserve exact conditions. Some older PHPDoc describes historical behavior—use the shown implementation and feature guide when they differ.

### `__construct()`

Initializes the instance and its dependencies. Constructor-promoted parameters also initialize the properties documented above.

```php
private function __construct()
```

Return contract: no explicit PHP return type.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->sqlBuilder = new ColumnSQLBuilder();
```

</details>

### `INT()`

Returns `self::make($name, 'INT', $length)`.

```php
public static function INT(string $name, string $length = '11'): self
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $name` | See signature for accepted type and optional default. |
| `string $length = '11'` | See signature for accepted type and optional default. |

Return contract: `self`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return self::make($name, 'INT', $length);
```

</details>

### `TINYINT()`

Returns `self::make($name, 'TINYINT', $length)`.

```php
public static function TINYINT(string $name, string $length = '1'): self
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $name` | See signature for accepted type and optional default. |
| `string $length = '1'` | See signature for accepted type and optional default. |

Return contract: `self`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return self::make($name, 'TINYINT', $length);
```

</details>

### `SMALLINT()`

Returns `self::make($name, 'SMALLINT', $length)`.

```php
public static function SMALLINT(string $name, string $length = '5'): self
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $name` | See signature for accepted type and optional default. |
| `string $length = '5'` | See signature for accepted type and optional default. |

Return contract: `self`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return self::make($name, 'SMALLINT', $length);
```

</details>

### `BIGINT()`

Returns `self::make($name, 'BIGINT', $length)`.

```php
public static function BIGINT(string $name, string $length = '20'): self
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $name` | See signature for accepted type and optional default. |
| `string $length = '20'` | See signature for accepted type and optional default. |

Return contract: `self`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return self::make($name, 'BIGINT', $length);
```

</details>

### `BOOLEAN()`

Returns `self::make($name, 'TINYINT', '1')->default('0')`.

```php
public static function BOOLEAN(string $name): self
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
return self::make($name, 'TINYINT', '1')->default('0');
```

</details>

### `FLOAT()`

Returns `self::make($name, 'FLOAT')`.

```php
public static function FLOAT(string $name): self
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
return self::make($name, 'FLOAT');
```

</details>

### `DOUBLE()`

Returns `self::make($name, 'DOUBLE')`.

```php
public static function DOUBLE(string $name): self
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
return self::make($name, 'DOUBLE');
```

</details>

### `DECIMAL()`

Returns `self::make($name, 'DECIMAL', $precisionScale)`.

```php
public static function DECIMAL(string $name, string $precisionScale = '10,2'): self
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $name` | See signature for accepted type and optional default. |
| `string $precisionScale = '10,2'` | See signature for accepted type and optional default. |

Return contract: `self`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return self::make($name, 'DECIMAL', $precisionScale);
```

</details>

### `VARCHAR()`

Returns `self::make($name, 'VARCHAR', $length)`.

```php
public static function VARCHAR(string $name, string $length): self
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $name` | See signature for accepted type and optional default. |
| `string $length` | See signature for accepted type and optional default. |

Return contract: `self`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return self::make($name, 'VARCHAR', $length);
```

</details>

### `CHAR()`

Returns `self::make($name, 'CHAR', $length)`.

```php
public static function CHAR(string $name, string $length): self
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $name` | See signature for accepted type and optional default. |
| `string $length` | See signature for accepted type and optional default. |

Return contract: `self`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return self::make($name, 'CHAR', $length);
```

</details>

### `TEXT()`

Returns `self::make($name, 'TEXT')`.

```php
public static function TEXT(string $name): self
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
return self::make($name, 'TEXT');
```

</details>

### `MEDIUMTEXT()`

Returns `self::make($name, 'MEDIUMTEXT')`.

```php
public static function MEDIUMTEXT(string $name): self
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
return self::make($name, 'MEDIUMTEXT');
```

</details>

### `LONGTEXT()`

Returns `self::make($name, 'LONGTEXT')`.

```php
public static function LONGTEXT(string $name): self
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
return self::make($name, 'LONGTEXT');
```

</details>

### `DATE()`

Returns `self::make($name, 'DATE')`.

```php
public static function DATE(string $name): self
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
return self::make($name, 'DATE');
```

</details>

### `DATETIME()`

Returns `self::make($name, 'DATETIME')`.

```php
public static function DATETIME(string $name): self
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
return self::make($name, 'DATETIME');
```

</details>

### `TIMESTAMP()`

Returns `self::make($name, 'TIMESTAMP')`.

```php
public static function TIMESTAMP(string $name): self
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
return self::make($name, 'TIMESTAMP');
```

</details>

### `ENUM()`

Enforces that the column value is one of the provided strings.

```php
public static function ENUM(string $name, array $values): self
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $name` | Column name. |
| `array $values` | Allowed values. |

Return contract: `self`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$instance             = self::make($name, 'ENUM');
        $instance->enumValues = $values;
        return $instance;
```

</details>

### `SET()`

Allows storing zero or more values from the provided set, as a comma-separated string.

```php
public static function SET(string $name, array $values): self
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $name` | Column name. |
| `array $values` | Allowed values. |

Return contract: `self`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$instance             = self::make($name, 'SET');
        $instance->enumValues = $values;
        return $instance;
```

</details>

### `BLOB()`

Returns `self::make($name, 'BLOB')`.

```php
public static function BLOB(string $name): self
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
return self::make($name, 'BLOB');
```

</details>

### `JSON()`

Returns `self::make($name, 'JSON')`.

```php
public static function JSON(string $name): self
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
return self::make($name, 'JSON');
```

</details>

### `{closure}()`

Set a DEFAULT value for the column. Updates `$this->default`, `$this->defaultAsDefined`. Returns this instance for chaining on the successful path.

```php
public function default(string $value, bool $asDefined = false): self
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $value` | The default value or expression. |
| `bool $asDefined = false` | When true, the value is emitted verbatim without |

Return contract: `self`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->default          = $value;
        $this->defaultAsDefined = $asDefined;
        return $this;
```

</details>

### `autoIncrement()`

Mark the column AUTO_INCREMENT. Only valid on integer primary keys. Updates `$this->autoIncrement`. Returns this instance for chaining on the successful path.

```php
public function autoIncrement(): self
```

Return contract: `self`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->autoIncrement = true;
        return $this;
```

</details>

### `nullable()`

Allow NULL values. Omitting this makes the column NOT NULL. Updates `$this->nullable`. Returns this instance for chaining on the successful path.

```php
public function nullable(): self
```

Return contract: `self`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->nullable = true;
        return $this;
```

</details>

### `unsigned()`

Add UNSIGNED to the column definition. Silently ignored for non-numeric types. Updates `$this->unsigned`. Returns this instance for chaining on the successful path.

```php
public function unsigned(): self
```

Return contract: `self`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->unsigned = true;
        return $this;
```

</details>

### `primary()`

Mark this column as the PRIMARY KEY. Updates `$this->index`. Returns this instance for chaining on the successful path.

```php
public function primary(): self
```

Return contract: `self`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->index = 'PRIMARY';
        return $this;
```

</details>

### `unique()`

Add a UNIQUE constraint to the column. Updates `$this->index`. Returns this instance for chaining on the successful path.

```php
public function unique(): self
```

Return contract: `self`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->index = 'UNIQUE';
        return $this;
```

</details>

### `index()`

Create a regular (non-unique) index on this column. The index is emitted as a separate CREATE INDEX statement by TableWizard rather than being inlined into the column definition. Updates `$this->index`. Returns this instance for chaining on the successful path.

```php
public function index(): self
```

Return contract: `self`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->index = 'INDEX';
        return $this;
```

</details>

### `comment()`

Add a human-readable COMMENT to the column, stored in information_schema. Updates `$this->comment`. Returns this instance for chaining on the successful path.

```php
public function comment(string $text): self
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $text` | The comment text. |

Return contract: `self`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->comment = $text;
        return $this;
```

</details>

### `after()`

Position this column immediately after another in ALTER TABLE ADD COLUMN statements. Has no effect inside CREATE TABLE (column order is determined by the order columns are added to TableWizard). Updates `$this->after`. Returns this instance for chaining on the successful path.

```php
public function after(string $columnName): self
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $columnName` | The column this one should follow. |

Return contract: `self`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->after = $columnName;
        return $this;
```

</details>

### `foreignKey()`

Define a FOREIGN KEY constraint on this column. Updates `$this->fkTable`, `$this->fkColumn`, `$this->onDelete`, `$this->onUpdate`. Returns this instance for chaining on the successful path.

```php
public function foreignKey(
        string  $referenceTable,
        string  $referenceColumn,
        ?string $onDelete = null,
        ?string $onUpdate = null,
    ): self
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $referenceTable` | The table being referenced. |
| `string $referenceColumn` | The column in the referenced table. |
| `?string $onDelete = null` | ON DELETE action: CASCADE, SET NULL, RESTRICT, NO ACTION. |
| `?string $onUpdate = null` | ON UPDATE action: CASCADE, SET NULL, RESTRICT, NO ACTION. |

Return contract: `self`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->fkTable  = $referenceTable;
        $this->fkColumn = $referenceColumn;
        $this->onDelete = $onDelete;
        $this->onUpdate = $onUpdate;
        return $this;
```

</details>

### `build()`

Returns `new ColumnDefinition( name: $this->name, type: $this->type, length: $this->length, nullable: $this->nullable, default: $this->default, defaultAsDefined: $this->defaultAsDefined, autoIncrement: $this->autoIncrement, unsigned: $this->unsigned, index: $this->index, comment: $this->comment, after: $this->after, enumValues: $this->enumValues, foreignKeyTable: $this->fkTable, foreignKeyColumn: $this->fkColumn, onDelete: $this->onDelete, onUpdate: $this->onUpdate, )`.

```php
public function build(): ColumnDefinition
```

Return contract: `ColumnDefinition`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return new ColumnDefinition(
            name:             $this->name,
            type:             $this->type,
            length:           $this->length,
            nullable:         $this->nullable,
            default:          $this->default,
            defaultAsDefined: $this->defaultAsDefined,
            autoIncrement:    $this->autoIncrement,
            unsigned:         $this->unsigned,
            index:            $this->index,
            comment:          $this->comment,
            after:            $this->after,
            enumValues:       $this->enumValues,
            foreignKeyTable:  $this->fkTable,
            foreignKeyColumn: $this->fkColumn,
            onDelete:         $this->onDelete,
            onUpdate:         $this->onUpdate,
        );
```

</details>

### `generateColumnSQL()`

Returns `$this->sqlBuilder->buildColumnSQL($this->build())`.

```php
public function generateColumnSQL(): string
```

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->sqlBuilder->buildColumnSQL($this->build());
```

</details>

### `generateForeignKeySQL()`

Returns `$this->sqlBuilder->buildForeignKeySQL($this->build())`.

```php
public function generateForeignKeySQL(): ?string
```

Return contract: `?string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->sqlBuilder->buildForeignKeySQL($this->build());
```

</details>

### `getName()`

Returns `$this->name`.

```php
public function getName(): string
```

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->name;
```

</details>

### `getType()`

Returns `$this->type`.

```php
public function getType(): string
```

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->type;
```

</details>

### `make()`

Centralised instance factory used by all static type methods.

```php
private static function make(string $name, string $type, string $length = ''): self
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $name` | See signature for accepted type and optional default. |
| `string $type` | See signature for accepted type and optional default. |
| `string $length = ''` | See signature for accepted type and optional default. |

Return contract: `self`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$instance         = new self();
        $instance->name   = $name;
        $instance->type   = $type;
        $instance->length = $length;
        return $instance;
```

</details>

## Example

The framework bootstrap supplies constants/autoloading. Variables such as $controller, $dispatcher, $db, and paths below represent dependencies already initialized by the caller.

```php
namespace database\creator;

use database\creator\column\ColumnDefinition;
use database\creator\column\ColumnSQLBuilder;

// The caller supplies an initialized ColumnCreator implementation/instance.
function inspectColumnCreator(\database\creator\ColumnCreator $component): mixed
{
    return $component->getName();
}
```

For a complete feature workflow, see [Database and schema guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Database-And-Models).
