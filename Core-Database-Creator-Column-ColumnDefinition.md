# `database\creator\column\ColumnDefinition`

[Core index](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Reference) · [Database and schema guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Database-And-Models)

## Purpose

Carries a column’s name, SQL type, modifiers, and default configuration.

## How it works

DatabaseManager delegates SQL construction to QueryBuilder and execution to IProvider. Values are bound; identifiers are validated. SELECT caches include bindings, writes invalidate the table, JOIN reads bypass caching, and managed transactions defer invalidation until commit.

## Declaration and source

Source: [awt_src/classes/database/creator/column/ColumnDefinition.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/awt_src/classes/database/creator/column/ColumnDefinition.php) (declaration near line 16).

```php
final class ColumnDefinition
```

## Properties, constants, and enum cases

These are members declared in this file. Inherited members are documented on the parent reference. A typed property without a declaration default is uninitialized until assigned; constructor/setup assignments may initialize it. Private/protected members are implementation details.

### `$name`

```php
public readonly string  $name;
```

Constructor-promoted property: initialized from the corresponding constructor argument. A default on that argument applies when omitted.

State supplied through construction or exposed to collaborators; no direct own-method reference is present in this file.

### `$type`

```php
public readonly string  $type;
```

Constructor-promoted property: initialized from the corresponding constructor argument. A default on that argument applies when omitted.

State supplied through construction or exposed to collaborators; no direct own-method reference is present in this file.

### `$length`

```php
public readonly string  $length             = '';
```

Declared default: `''`.

Constructor-promoted property: initialized from the corresponding constructor argument. A default on that argument applies when omitted.

State supplied through construction or exposed to collaborators; no direct own-method reference is present in this file.

### `$nullable`

```php
public readonly bool    $nullable            = false;
```

Declared default: `false`.

Constructor-promoted property: initialized from the corresponding constructor argument. A default on that argument applies when omitted.

State supplied through construction or exposed to collaborators; no direct own-method reference is present in this file.

### `$default`

```php
public readonly string  $default             = '';
```

Declared default: `''`.

Constructor-promoted property: initialized from the corresponding constructor argument. A default on that argument applies when omitted.

State supplied through construction or exposed to collaborators; no direct own-method reference is present in this file.

### `$defaultAsDefined`

```php
public readonly bool    $defaultAsDefined    = false;
```

Declared default: `false`.

Constructor-promoted property: initialized from the corresponding constructor argument. A default on that argument applies when omitted.

State supplied through construction or exposed to collaborators; no direct own-method reference is present in this file.

### `$autoIncrement`

```php
public readonly bool    $autoIncrement       = false;
```

Declared default: `false`.

Constructor-promoted property: initialized from the corresponding constructor argument. A default on that argument applies when omitted.

State supplied through construction or exposed to collaborators; no direct own-method reference is present in this file.

### `$unsigned`

```php
public readonly bool    $unsigned            = false;
```

Declared default: `false`.

Constructor-promoted property: initialized from the corresponding constructor argument. A default on that argument applies when omitted.

State supplied through construction or exposed to collaborators; no direct own-method reference is present in this file.

### `$index`

```php
public readonly string  $index               = '';
```

Declared default: `''`.

Constructor-promoted property: initialized from the corresponding constructor argument. A default on that argument applies when omitted.

State supplied through construction or exposed to collaborators; no direct own-method reference is present in this file.

### `$comment`

```php
public readonly string  $comment             = '';
```

Declared default: `''`.

Constructor-promoted property: initialized from the corresponding constructor argument. A default on that argument applies when omitted.

State supplied through construction or exposed to collaborators; no direct own-method reference is present in this file.

### `$after`

```php
public readonly string  $after               = '';
```

Declared default: `''`.

Constructor-promoted property: initialized from the corresponding constructor argument. A default on that argument applies when omitted.

State supplied through construction or exposed to collaborators; no direct own-method reference is present in this file.

### `$enumValues`

```php
public readonly array   $enumValues          = [];
```

Declared default: `[]`.

Constructor-promoted property: initialized from the corresponding constructor argument. A default on that argument applies when omitted.

State supplied through construction or exposed to collaborators; no direct own-method reference is present in this file.

### `$foreignKeyTable`

```php
public readonly ?string $foreignKeyTable     = null;
```

Declared default: `null`.

Constructor-promoted property: initialized from the corresponding constructor argument. A default on that argument applies when omitted.

State supplied through construction or exposed to collaborators; no direct own-method reference is present in this file.

### `$foreignKeyColumn`

```php
public readonly ?string $foreignKeyColumn    = null;
```

Declared default: `null`.

Constructor-promoted property: initialized from the corresponding constructor argument. A default on that argument applies when omitted.

State supplied through construction or exposed to collaborators; no direct own-method reference is present in this file.

### `$onDelete`

```php
public readonly ?string $onDelete            = null;
```

Declared default: `null`.

Constructor-promoted property: initialized from the corresponding constructor argument. A default on that argument applies when omitted.

State supplied through construction or exposed to collaborators; no direct own-method reference is present in this file.

### `$onUpdate`

```php
public readonly ?string $onUpdate            = null;
```

Declared default: `null`.

Constructor-promoted property: initialized from the corresponding constructor argument. A default on that argument applies when omitted.

State supplied through construction or exposed to collaborators; no direct own-method reference is present in this file.

## Methods

Signatures are copied from PHP declarations, including visibility, parameter types/defaults, and return types. Prose describes local behavior; expandable implementation blocks preserve exact conditions. Some older PHPDoc describes historical behavior—use the shown implementation and feature guide when they differ.

### `__construct()`

There is no additional constructor body. Any constructor-promoted parameters initialize their corresponding properties.

```php
public function __construct(
        public readonly string  $name,
        public readonly string  $type,
        public readonly string  $length             = '',
        public readonly bool    $nullable            = false,
        public readonly string  $default             = '',
        public readonly bool    $defaultAsDefined    = false,
        public readonly bool    $autoIncrement       = false,
        public readonly bool    $unsigned            = false,
        public readonly string  $index               = '',
        public readonly string  $comment             = '',
        public readonly string  $after               = '',
        public readonly array   $enumValues          = [],
        public readonly ?string $foreignKeyTable     = null,
        public readonly ?string $foreignKeyColumn    = null,
        public readonly ?string $onDelete            = null,
        public readonly ?string $onUpdate            = null,
    )
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `public readonly string $name` | Column name. |
| `public readonly string $type` | SQL type keyword: INT, VARCHAR, TEXT, etc. |
| `public readonly string $length = ''` | Length/precision qualifier, e.g. "11" or "10,2". |
| `public readonly bool $nullable = false` | When true, the column accepts NULL values. |
| `public readonly string $default = ''` | Default value expression. Empty means no DEFAULT clause. |
| `public readonly bool $defaultAsDefined = false` | When true, $default is emitted verbatim without quoting |
| `public readonly bool $autoIncrement = false` | Adds AUTO_INCREMENT to the column definition. |
| `public readonly bool $unsigned = false` | Adds UNSIGNED to numeric column definitions. |
| `public readonly string $index = ''` | Index type to inline: PRIMARY, UNIQUE, INDEX, or empty. |
| `public readonly string $comment = ''` | Optional column comment stored in the schema. |
| `public readonly string $after = ''` | When non-empty, appends AFTER `column` to ALTER TABLE |
| `public readonly array $enumValues = []` | Ordered list of allowed values for ENUM and SET columns. |
| `public readonly ?string $foreignKeyTable = null` | Target table for a FOREIGN KEY constraint, or null. |
| `public readonly ?string $foreignKeyColumn = null` | Target column for a FOREIGN KEY constraint, or null. |
| `public readonly ?string $onDelete = null` | ON DELETE action: CASCADE, SET NULL, RESTRICT, etc. |
| `public readonly ?string $onUpdate = null` | ON UPDATE action: CASCADE, SET NULL, RESTRICT, etc. |

Return contract: no explicit PHP return type.

## Example

The framework bootstrap supplies constants/autoloading. Variables such as $controller, $dispatcher, $db, and paths below represent dependencies already initialized by the caller.

```php
namespace database\creator\column;

// Build the value/component from explicit caller-provided inputs.
function createColumnDefinition(string  $name, string  $type, string  $length             = '', bool    $nullable            = false, string  $default             = '', bool    $defaultAsDefined    = false, bool    $autoIncrement       = false, bool    $unsigned            = false, string  $index               = '', string  $comment             = '', string  $after               = '', array   $enumValues          = [], ?string $foreignKeyTable     = null, ?string $foreignKeyColumn    = null, ?string $onDelete            = null, ?string $onUpdate            = null): \database\creator\column\ColumnDefinition
{
    return new \database\creator\column\ColumnDefinition($name, $type, $length, $nullable, $default, $defaultAsDefined, $autoIncrement, $unsigned, $index, $comment, $after, $enumValues, $foreignKeyTable, $foreignKeyColumn, $onDelete, $onUpdate);
}
```

For a complete feature workflow, see [Database and schema guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Database-And-Models).
