# database\creator\ColumnCreator

[Framework Internals](Framework-Internals) · [Subsystem overview](Internals-Database) · [Developer guide](Developer-Guide-Database-and-Models)

Source: [awt_src/classes/database/creator/ColumnCreator.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/database/creator/ColumnCreator.php) · Snapshot `8411f4287706`.

DatabaseManager delegates SQL generation to QueryBuilder, execution to IProvider, and result caching to ICache. Schema builders use MySQL DDL and the framework table registry.

## Imports and dependencies

```php
use database\creator\column\ColumnDefinition;
use database\creator\column\ColumnSQLBuilder;
```


## ColumnCreator

### Declaration and architectural role

```php
class ColumnCreator
```


Source description (behavioral corrections are recorded in [Known discrepancies](Documentation-Discrepancies)):

ColumnCreator

Facade that exposes a fluent, readable API for defining database columns.
Every static factory method returns a new instance pre-configured with
the chosen SQL type. Modifier methods then chain onto that instance to
add constraints, defaults, indexes, and foreign keys.

Internally, all state is accumulated into a ColumnDefinition value object
and all SQL generation is delegated to ColumnSQLBuilder. ColumnCreator
itself contains no SQL logic.

Usage:

  ColumnCreator::INT('user_id', '11')
      ->unsigned()
      ->foreignKey('users', 'id', onDelete: 'CASCADE')

  ColumnCreator::VARCHAR('slug', '255')
      ->unique()
      ->default('untitled')

  ColumnCreator::DECIMAL('price', '10,2')
      ->unsigned()
      ->default('0.00')

  ColumnCreator::ENUM('status', ['draft', 'published', 'archived'])
      ->default('draft')

### Constants, enum cases, traits and properties

Declarations below preserve visibility, type, default and modifiers exactly. A typed property without an initializer remains uninitialized until its constructor or another method assigns it. Mutable fields belong to this instance unless marked `static`; readonly fields can be initialized once. Constructor-promoted properties are also listed below.

| Member | Declaration | Purpose or source contract |
| --- | --- | --- |
| $name | `private string $name = '';` | Used by `build()`, `getName()`, `make()`. |
| $type | `private string $type = '';` | Used by `build()`, `getType()`, `make()`. |
| $length | `private string $length = '';` | Used by `build()`, `make()`. |
| $nullable | `private bool $nullable = false;` | Used by `nullable()`, `build()`. |
| $default | `private string $default = '';` | Used by `BOOLEAN()`, `default()`, `build()`. |
| $defaultAsDefined | `private bool $defaultAsDefined = false;` | Used by `default()`, `build()`. |
| $autoIncrement | `private bool $autoIncrement = false;` | Used by `autoIncrement()`, `build()`. |
| $unsigned | `private bool $unsigned = false;` | Used by `unsigned()`, `build()`. |
| $index | `private string $index = '';` | Used by `primary()`, `unique()`, `index()`, `build()`. |
| $comment | `private string $comment = '';` | Used by `comment()`, `build()`. |
| $after | `private string $after = '';` | Used by `after()`, `build()`. |
| $enumValues | `private array $enumValues = [];` | Used by `ENUM()`, `SET()`, `build()`. |
| $fkTable | `private ?string $fkTable = null;` | Used by `foreignKey()`, `build()`. |
| $fkColumn | `private ?string $fkColumn = null;` | Used by `foreignKey()`, `build()`. |
| $onDelete | `private ?string $onDelete = null;` | Used by `foreignKey()`, `build()`. |
| $onUpdate | `private ?string $onUpdate = null;` | Used by `foreignKey()`, `build()`. |
| $sqlBuilder | `private ColumnSQLBuilder $sqlBuilder;` | Used by `__construct()`, `generateColumnSQL()`, `generateForeignKeySQL()`. |

### Method index

| Method | Signature |
| --- | --- |
| [__construct](#method-__construct) | `private function __construct()` |
| [INT](#method-int) | `public static function INT(string $name, string $length = '11'): self` |
| [TINYINT](#method-tinyint) | `public static function TINYINT(string $name, string $length = '1'): self` |
| [SMALLINT](#method-smallint) | `public static function SMALLINT(string $name, string $length = '5'): self` |
| [BIGINT](#method-bigint) | `public static function BIGINT(string $name, string $length = '20'): self` |
| [BOOLEAN](#method-boolean) | `public static function BOOLEAN(string $name): self` |
| [FLOAT](#method-float) | `public static function FLOAT(string $name): self` |
| [DOUBLE](#method-double) | `public static function DOUBLE(string $name): self` |
| [DECIMAL](#method-decimal) | `public static function DECIMAL(string $name, string $precisionScale = '10,2'): self` |
| [VARCHAR](#method-varchar) | `public static function VARCHAR(string $name, string $length): self` |
| [CHAR](#method-char) | `public static function CHAR(string $name, string $length): self` |
| [TEXT](#method-text) | `public static function TEXT(string $name): self` |
| [MEDIUMTEXT](#method-mediumtext) | `public static function MEDIUMTEXT(string $name): self` |
| [LONGTEXT](#method-longtext) | `public static function LONGTEXT(string $name): self` |
| [DATE](#method-date) | `public static function DATE(string $name): self` |
| [DATETIME](#method-datetime) | `public static function DATETIME(string $name): self` |
| [TIMESTAMP](#method-timestamp) | `public static function TIMESTAMP(string $name): self` |
| [ENUM](#method-enum) | `public static function ENUM(string $name, array $values): self` |
| [SET](#method-set) | `public static function SET(string $name, array $values): self` |
| [BLOB](#method-blob) | `public static function BLOB(string $name): self` |
| [JSON](#method-json) | `public static function JSON(string $name): self` |
| [default](#method-default) | `public function default(string $value, bool $asDefined = false): self` |
| [autoIncrement](#method-autoincrement) | `public function autoIncrement(): self` |
| [nullable](#method-nullable) | `public function nullable(): self` |
| [unsigned](#method-unsigned) | `public function unsigned(): self` |
| [primary](#method-primary) | `public function primary(): self` |
| [unique](#method-unique) | `public function unique(): self` |
| [index](#method-index) | `public function index(): self` |
| [comment](#method-comment) | `public function comment(string $text): self` |
| [after](#method-after) | `public function after(string $columnName): self` |
| [foreignKey](#method-foreignkey) | `public function foreignKey( string $referenceTable, string $referenceColumn, ?string $onDelete = null, ?string $onUpdate = null, ): self` |
| [build](#method-build) | `public function build(): ColumnDefinition` |
| [generateColumnSQL](#method-generatecolumnsql) | `public function generateColumnSQL(): string` |
| [generateForeignKeySQL](#method-generateforeignkeysql) | `public function generateForeignKeySQL(): ?string` |
| [getName](#method-getname) | `public function getName(): string` |
| [getType](#method-gettype) | `public function getType(): string` |
| [make](#method-make) | `private static function make(string $name, string $type, string $length = ''): self` |

<a id="method-__construct"></a>

### `__construct`

[Source line 61](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/database/creator/ColumnCreator.php#L61)

```php
private function __construct()
```


State writes: `$this->sqlBuilder`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
private function __construct()
    {
        $this->sqlBuilder = new ColumnSQLBuilder();
    }
```


</details>

<a id="method-int"></a>

### `INT`

[Source line 71](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/database/creator/ColumnCreator.php#L71)

```php
public static function INT(string $name, string $length = '11'): self
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$name` | `string $name` | Named key/label selected by this API; its exact scope is shown by the implementation trace. |
| `$length` | `string $length = '11'` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


Standard signed/unsigned integer. Pass length as a string, e.g. "11".

Return expressions (including local callbacks): `self::make($name, 'INT', $length)`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
// =========================================================================
    // Static factory methods — one per supported SQL type
    // =========================================================================

    /** Standard signed/unsigned integer. Pass length as a string, e.g. "11". */
    public static function INT(string $name, string $length = '11'): self
    {
        return self::make($name, 'INT', $length);
    }
```


</details>

<a id="method-tinyint"></a>

### `TINYINT`

[Source line 77](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/database/creator/ColumnCreator.php#L77)

```php
public static function TINYINT(string $name, string $length = '1'): self
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$name` | `string $name` | Named key/label selected by this API; its exact scope is shown by the implementation trace. |
| `$length` | `string $length = '1'` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


1-byte integer. Commonly used for boolean flags as TINYINT(1).

Return expressions (including local callbacks): `self::make($name, 'TINYINT', $length)`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
/** 1-byte integer. Commonly used for boolean flags as TINYINT(1). */
    public static function TINYINT(string $name, string $length = '1'): self
    {
        return self::make($name, 'TINYINT', $length);
    }
```


</details>

<a id="method-smallint"></a>

### `SMALLINT`

[Source line 83](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/database/creator/ColumnCreator.php#L83)

```php
public static function SMALLINT(string $name, string $length = '5'): self
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$name` | `string $name` | Named key/label selected by this API; its exact scope is shown by the implementation trace. |
| `$length` | `string $length = '5'` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


2-byte integer.

Return expressions (including local callbacks): `self::make($name, 'SMALLINT', $length)`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
/** 2-byte integer. */
    public static function SMALLINT(string $name, string $length = '5'): self
    {
        return self::make($name, 'SMALLINT', $length);
    }
```


</details>

<a id="method-bigint"></a>

### `BIGINT`

[Source line 89](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/database/creator/ColumnCreator.php#L89)

```php
public static function BIGINT(string $name, string $length = '20'): self
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$name` | `string $name` | Named key/label selected by this API; its exact scope is shown by the implementation trace. |
| `$length` | `string $length = '20'` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


8-byte integer. Use for IDs on large tables.

Return expressions (including local callbacks): `self::make($name, 'BIGINT', $length)`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
/** 8-byte integer. Use for IDs on large tables. */
    public static function BIGINT(string $name, string $length = '20'): self
    {
        return self::make($name, 'BIGINT', $length);
    }
```


</details>

<a id="method-boolean"></a>

### `BOOLEAN`

[Source line 98](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/database/creator/ColumnCreator.php#L98)

```php
public static function BOOLEAN(string $name): self
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$name` | `string $name` | Named key/label selected by this API; its exact scope is shown by the implementation trace. |


Boolean column stored as TINYINT(1).
Defaults to 0 (false) unless overridden with ->default('1').

Return expressions (including local callbacks): `self::make($name, 'TINYINT', '1')->default('0')`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
/**
     * Boolean column stored as TINYINT(1).
     * Defaults to 0 (false) unless overridden with ->default('1').
     */
    public static function BOOLEAN(string $name): self
    {
        return self::make($name, 'TINYINT', '1')->default('0');
    }
```


</details>

<a id="method-float"></a>

### `FLOAT`

[Source line 104](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/database/creator/ColumnCreator.php#L104)

```php
public static function FLOAT(string $name): self
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$name` | `string $name` | Named key/label selected by this API; its exact scope is shown by the implementation trace. |


Single-precision floating point.

Return expressions (including local callbacks): `self::make($name, 'FLOAT')`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
/** Single-precision floating point. */
    public static function FLOAT(string $name): self
    {
        return self::make($name, 'FLOAT');
    }
```


</details>

<a id="method-double"></a>

### `DOUBLE`

[Source line 110](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/database/creator/ColumnCreator.php#L110)

```php
public static function DOUBLE(string $name): self
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$name` | `string $name` | Named key/label selected by this API; its exact scope is shown by the implementation trace. |


Double-precision floating point.

Return expressions (including local callbacks): `self::make($name, 'DOUBLE')`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
/** Double-precision floating point. */
    public static function DOUBLE(string $name): self
    {
        return self::make($name, 'DOUBLE');
    }
```


</details>

<a id="method-decimal"></a>

### `DECIMAL`

[Source line 119](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/database/creator/ColumnCreator.php#L119)

```php
public static function DECIMAL(string $name, string $precisionScale = '10,2'): self
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$name` | `string $name` | Named key/label selected by this API; its exact scope is shown by the implementation trace. |
| `$precisionScale` | `string $precisionScale = '10,2'` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


Fixed-precision decimal. Pass precision and scale as "precision,scale",
e.g. "10,2" for a number up to 99999999.99.

Return expressions (including local callbacks): `self::make($name, 'DECIMAL', $precisionScale)`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
/**
     * Fixed-precision decimal. Pass precision and scale as "precision,scale",
     * e.g. "10,2" for a number up to 99999999.99.
     */
    public static function DECIMAL(string $name, string $precisionScale = '10,2'): self
    {
        return self::make($name, 'DECIMAL', $precisionScale);
    }
```


</details>

<a id="method-varchar"></a>

### `VARCHAR`

[Source line 125](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/database/creator/ColumnCreator.php#L125)

```php
public static function VARCHAR(string $name, string $length): self
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$name` | `string $name` | Named key/label selected by this API; its exact scope is shown by the implementation trace. |
| `$length` | `string $length` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


Variable-length string up to 65,535 bytes. Length is required.

Return expressions (including local callbacks): `self::make($name, 'VARCHAR', $length)`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
/** Variable-length string up to 65,535 bytes. Length is required. */
    public static function VARCHAR(string $name, string $length): self
    {
        return self::make($name, 'VARCHAR', $length);
    }
```


</details>

<a id="method-char"></a>

### `CHAR`

[Source line 131](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/database/creator/ColumnCreator.php#L131)

```php
public static function CHAR(string $name, string $length): self
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$name` | `string $name` | Named key/label selected by this API; its exact scope is shown by the implementation trace. |
| `$length` | `string $length` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


Fixed-length string. Pads shorter values with spaces.

Return expressions (including local callbacks): `self::make($name, 'CHAR', $length)`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
/** Fixed-length string. Pads shorter values with spaces. */
    public static function CHAR(string $name, string $length): self
    {
        return self::make($name, 'CHAR', $length);
    }
```


</details>

<a id="method-text"></a>

### `TEXT`

[Source line 137](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/database/creator/ColumnCreator.php#L137)

```php
public static function TEXT(string $name): self
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$name` | `string $name` | Named key/label selected by this API; its exact scope is shown by the implementation trace. |


Up to 65,535 characters of text.

Return expressions (including local callbacks): `self::make($name, 'TEXT')`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
/** Up to 65,535 characters of text. */
    public static function TEXT(string $name): self
    {
        return self::make($name, 'TEXT');
    }
```


</details>

<a id="method-mediumtext"></a>

### `MEDIUMTEXT`

[Source line 143](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/database/creator/ColumnCreator.php#L143)

```php
public static function MEDIUMTEXT(string $name): self
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$name` | `string $name` | Named key/label selected by this API; its exact scope is shown by the implementation trace. |


Up to 16,777,215 characters of text.

Return expressions (including local callbacks): `self::make($name, 'MEDIUMTEXT')`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
/** Up to 16,777,215 characters of text. */
    public static function MEDIUMTEXT(string $name): self
    {
        return self::make($name, 'MEDIUMTEXT');
    }
```


</details>

<a id="method-longtext"></a>

### `LONGTEXT`

[Source line 149](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/database/creator/ColumnCreator.php#L149)

```php
public static function LONGTEXT(string $name): self
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$name` | `string $name` | Named key/label selected by this API; its exact scope is shown by the implementation trace. |


Up to 4,294,967,295 characters of text.

Return expressions (including local callbacks): `self::make($name, 'LONGTEXT')`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
/** Up to 4,294,967,295 characters of text. */
    public static function LONGTEXT(string $name): self
    {
        return self::make($name, 'LONGTEXT');
    }
```


</details>

<a id="method-date"></a>

### `DATE`

[Source line 158](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/database/creator/ColumnCreator.php#L158)

```php
public static function DATE(string $name): self
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$name` | `string $name` | Named key/label selected by this API; its exact scope is shown by the implementation trace. |


DATE stores year, month, and day (no time component).
Use DATETIME() or TIMESTAMP() when time is needed.

Return expressions (including local callbacks): `self::make($name, 'DATE')`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
/**
     * DATE stores year, month, and day (no time component).
     * Use DATETIME() or TIMESTAMP() when time is needed.
     */
    public static function DATE(string $name): self
    {
        return self::make($name, 'DATE');
    }
```


</details>

<a id="method-datetime"></a>

### `DATETIME`

[Source line 164](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/database/creator/ColumnCreator.php#L164)

```php
public static function DATETIME(string $name): self
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$name` | `string $name` | Named key/label selected by this API; its exact scope is shown by the implementation trace. |


Date and time stored in the database timezone. Range: 1000-01-01 to 9999-12-31.

Return expressions (including local callbacks): `self::make($name, 'DATETIME')`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
/** Date and time stored in the database timezone. Range: 1000-01-01 to 9999-12-31. */
    public static function DATETIME(string $name): self
    {
        return self::make($name, 'DATETIME');
    }
```


</details>

<a id="method-timestamp"></a>

### `TIMESTAMP`

[Source line 173](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/database/creator/ColumnCreator.php#L173)

```php
public static function TIMESTAMP(string $name): self
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$name` | `string $name` | Named key/label selected by this API; its exact scope is shown by the implementation trace. |


Date and time stored as UTC, displayed in the connection timezone.
Range: 1970-01-01 to 2038-01-19.

Return expressions (including local callbacks): `self::make($name, 'TIMESTAMP')`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
/**
     * Date and time stored as UTC, displayed in the connection timezone.
     * Range: 1970-01-01 to 2038-01-19.
     */
    public static function TIMESTAMP(string $name): self
    {
        return self::make($name, 'TIMESTAMP');
    }
```


</details>

<a id="method-enum"></a>

### `ENUM`

[Source line 184](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/database/creator/ColumnCreator.php#L184)

```php
public static function ENUM(string $name, array $values): self
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$name` | `string $name` | Column name. |
| `$values` | `array $values` | Allowed values. |


Enforces that the column value is one of the provided strings.

@param string   $name   Column name.
@param string[] $values Allowed values.

Return expressions (including local callbacks): `$instance`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
/**
     * Enforces that the column value is one of the provided strings.
     *
     * @param string   $name   Column name.
     * @param string[] $values Allowed values.
     */
    public static function ENUM(string $name, array $values): self
    {
        $instance             = self::make($name, 'ENUM');
        $instance->enumValues = $values;
        return $instance;
    }
```


</details>

<a id="method-set"></a>

### `SET`

[Source line 198](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/database/creator/ColumnCreator.php#L198)

```php
public static function SET(string $name, array $values): self
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$name` | `string $name` | Column name. |
| `$values` | `array $values` | Allowed values. |


Allows storing zero or more values from the provided set, as a
comma-separated string.

@param string   $name   Column name.
@param string[] $values Allowed values.

Return expressions (including local callbacks): `$instance`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
/**
     * Allows storing zero or more values from the provided set, as a
     * comma-separated string.
     *
     * @param string   $name   Column name.
     * @param string[] $values Allowed values.
     */
    public static function SET(string $name, array $values): self
    {
        $instance             = self::make($name, 'SET');
        $instance->enumValues = $values;
        return $instance;
    }
```


</details>

<a id="method-blob"></a>

### `BLOB`

[Source line 206](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/database/creator/ColumnCreator.php#L206)

```php
public static function BLOB(string $name): self
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$name` | `string $name` | Named key/label selected by this API; its exact scope is shown by the implementation trace. |


Binary large object, up to 65,535 bytes.

Return expressions (including local callbacks): `self::make($name, 'BLOB')`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
/** Binary large object, up to 65,535 bytes. */
    public static function BLOB(string $name): self
    {
        return self::make($name, 'BLOB');
    }
```


</details>

<a id="method-json"></a>

### `JSON`

[Source line 215](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/database/creator/ColumnCreator.php#L215)

```php
public static function JSON(string $name): self
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$name` | `string $name` | Named key/label selected by this API; its exact scope is shown by the implementation trace. |


JSON column with native validation and path-expression support
(MySQL 5.7.8+ / MariaDB 10.2+).

Return expressions (including local callbacks): `self::make($name, 'JSON')`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
/**
     * JSON column with native validation and path-expression support
     * (MySQL 5.7.8+ / MariaDB 10.2+).
     */
    public static function JSON(string $name): self
    {
        return self::make($name, 'JSON');
    }
```


</details>

<a id="method-default"></a>

### `default`

[Source line 232](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/database/creator/ColumnCreator.php#L232)

```php
public function default(string $value, bool $asDefined = false): self
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$value` | `string $value` | The default value or expression. |
| `$asDefined` | `bool $asDefined = false` | When true, the value is emitted verbatim without |


Set a DEFAULT value for the column.

@param string $value      The default value or expression.
@param bool   $asDefined  When true, the value is emitted verbatim without
                          quoting. Use for SQL expressions such as NOW() or
                          custom raw expressions not in the built-in list.

State writes: `$this->default`, `$this->defaultAsDefined`.

Return expressions (including local callbacks): `$this`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
// =========================================================================
    // Modifier methods
    // =========================================================================

    /**
     * Set a DEFAULT value for the column.
     *
     * @param string $value      The default value or expression.
     * @param bool   $asDefined  When true, the value is emitted verbatim without
     *                           quoting. Use for SQL expressions such as NOW() or
     *                           custom raw expressions not in the built-in list.
     */
    public function default(string $value, bool $asDefined = false): self
    {
        $this->default          = $value;
        $this->defaultAsDefined = $asDefined;
        return $this;
    }
```


</details>

<a id="method-autoincrement"></a>

### `autoIncrement`

[Source line 240](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/database/creator/ColumnCreator.php#L240)

```php
public function autoIncrement(): self
```


Mark the column AUTO_INCREMENT. Only valid on integer primary keys.

State writes: `$this->autoIncrement`.

Return expressions (including local callbacks): `$this`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
/** Mark the column AUTO_INCREMENT. Only valid on integer primary keys. */
    public function autoIncrement(): self
    {
        $this->autoIncrement = true;
        return $this;
    }
```


</details>

<a id="method-nullable"></a>

### `nullable`

[Source line 247](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/database/creator/ColumnCreator.php#L247)

```php
public function nullable(): self
```


Allow NULL values. Omitting this makes the column NOT NULL.

State writes: `$this->nullable`.

Return expressions (including local callbacks): `$this`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
/** Allow NULL values. Omitting this makes the column NOT NULL. */
    public function nullable(): self
    {
        $this->nullable = true;
        return $this;
    }
```


</details>

<a id="method-unsigned"></a>

### `unsigned`

[Source line 257](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/database/creator/ColumnCreator.php#L257)

```php
public function unsigned(): self
```


Add UNSIGNED to the column definition.
Silently ignored for non-numeric types.

State writes: `$this->unsigned`.

Return expressions (including local callbacks): `$this`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
/**
     * Add UNSIGNED to the column definition.
     * Silently ignored for non-numeric types.
     */
    public function unsigned(): self
    {
        $this->unsigned = true;
        return $this;
    }
```


</details>

<a id="method-primary"></a>

### `primary`

[Source line 264](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/database/creator/ColumnCreator.php#L264)

```php
public function primary(): self
```


Mark this column as the PRIMARY KEY.

State writes: `$this->index`.

Return expressions (including local callbacks): `$this`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
/** Mark this column as the PRIMARY KEY. */
    public function primary(): self
    {
        $this->index = 'PRIMARY';
        return $this;
    }
```


</details>

<a id="method-unique"></a>

### `unique`

[Source line 271](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/database/creator/ColumnCreator.php#L271)

```php
public function unique(): self
```


Add a UNIQUE constraint to the column.

State writes: `$this->index`.

Return expressions (including local callbacks): `$this`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
/** Add a UNIQUE constraint to the column. */
    public function unique(): self
    {
        $this->index = 'UNIQUE';
        return $this;
    }
```


</details>

<a id="method-index"></a>

### `index`

[Source line 282](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/database/creator/ColumnCreator.php#L282)

```php
public function index(): self
```


Create a regular (non-unique) index on this column.
The index is emitted as a separate CREATE INDEX statement by TableWizard
rather than being inlined into the column definition.

State writes: `$this->index`.

Return expressions (including local callbacks): `$this`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
/**
     * Create a regular (non-unique) index on this column.
     * The index is emitted as a separate CREATE INDEX statement by TableWizard
     * rather than being inlined into the column definition.
     */
    public function index(): self
    {
        $this->index = 'INDEX';
        return $this;
    }
```


</details>

<a id="method-comment"></a>

### `comment`

[Source line 293](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/database/creator/ColumnCreator.php#L293)

```php
public function comment(string $text): self
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$text` | `string $text` | The comment text. |


Add a human-readable COMMENT to the column, stored in information_schema.

@param string $text The comment text.

State writes: `$this->comment`.

Return expressions (including local callbacks): `$this`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
/**
     * Add a human-readable COMMENT to the column, stored in information_schema.
     *
     * @param string $text The comment text.
     */
    public function comment(string $text): self
    {
        $this->comment = $text;
        return $this;
    }
```


</details>

<a id="method-after"></a>

### `after`

[Source line 306](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/database/creator/ColumnCreator.php#L306)

```php
public function after(string $columnName): self
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$columnName` | `string $columnName` | The column this one should follow. |


Position this column immediately after another in ALTER TABLE ADD COLUMN
statements. Has no effect inside CREATE TABLE (column order is determined
by the order columns are added to TableWizard).

@param string $columnName The column this one should follow.

State writes: `$this->after`.

Return expressions (including local callbacks): `$this`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
/**
     * Position this column immediately after another in ALTER TABLE ADD COLUMN
     * statements. Has no effect inside CREATE TABLE (column order is determined
     * by the order columns are added to TableWizard).
     *
     * @param string $columnName The column this one should follow.
     */
    public function after(string $columnName): self
    {
        $this->after = $columnName;
        return $this;
    }
```


</details>

<a id="method-foreignkey"></a>

### `foreignKey`

[Source line 320](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/database/creator/ColumnCreator.php#L320)

```php
public function foreignKey(
        string  $referenceTable,
        string  $referenceColumn,
        ?string $onDelete = null,
        ?string $onUpdate = null,
    ): self
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$referenceTable` | `string $referenceTable` | The table being referenced. |
| `$referenceColumn` | `string $referenceColumn` | The column in the referenced table. |
| `$onDelete` | `?string $onDelete = null` | ON DELETE action: CASCADE, SET NULL, RESTRICT, NO ACTION. |
| `$onUpdate` | `?string $onUpdate = null` | ON UPDATE action: CASCADE, SET NULL, RESTRICT, NO ACTION. |


Define a FOREIGN KEY constraint on this column.

@param string      $referenceTable  The table being referenced.
@param string      $referenceColumn The column in the referenced table.
@param string|null $onDelete        ON DELETE action: CASCADE, SET NULL, RESTRICT, NO ACTION.
@param string|null $onUpdate        ON UPDATE action: CASCADE, SET NULL, RESTRICT, NO ACTION.

State writes: `$this->fkTable`, `$this->fkColumn`, `$this->onDelete`, `$this->onUpdate`.

Return expressions (including local callbacks): `$this`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
/**
     * Define a FOREIGN KEY constraint on this column.
     *
     * @param string      $referenceTable  The table being referenced.
     * @param string      $referenceColumn The column in the referenced table.
     * @param string|null $onDelete        ON DELETE action: CASCADE, SET NULL, RESTRICT, NO ACTION.
     * @param string|null $onUpdate        ON UPDATE action: CASCADE, SET NULL, RESTRICT, NO ACTION.
     */
    public function foreignKey(
        string  $referenceTable,
        string  $referenceColumn,
        ?string $onDelete = null,
        ?string $onUpdate = null,
    ): self {
        $this->fkTable  = $referenceTable;
        $this->fkColumn = $referenceColumn;
        $this->onDelete = $onDelete;
        $this->onUpdate = $onUpdate;
        return $this;
    }
```


</details>

<a id="method-build"></a>

### `build`

[Source line 341](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/database/creator/ColumnCreator.php#L341)

```php
public function build(): ColumnDefinition
```


Seal the accumulated state into an immutable ColumnDefinition.
Called internally by TableWizard; rarely needed in application code.

Return expressions (including local callbacks): `new ColumnDefinition( name: $this->name, type: $this->type, length: $this->length, nullable: $this->nullable, default: $this->default, defaultAsDefined: $this->defaultAsDefined, autoIncrement: $this->autoIncrement, unsigned: $this->unsigned, index: $this->index, comment: $this->comment, after: $this->after, enumValues: $this->enumValues, foreignKeyTable: $this->fkTable, foreignKeyColumn: $this->fkColumn, onDelete: $this->onDelete, onUpdate: $this->onUpdate, )`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
// =========================================================================
    // Build and SQL generation
    // =========================================================================

    /**
     * Seal the accumulated state into an immutable ColumnDefinition.
     * Called internally by TableWizard; rarely needed in application code.
     */
    public function build(): ColumnDefinition
    {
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
    }
```


</details>

<a id="method-generatecolumnsql"></a>

### `generateColumnSQL`

[Source line 367](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/database/creator/ColumnCreator.php#L367)

```php
public function generateColumnSQL(): string
```


Generate the column definition SQL fragment.
Delegates to ColumnSQLBuilder; no SQL logic lives here.

Return expressions (including local callbacks): `$this->sqlBuilder->buildColumnSQL($this->build())`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
/**
     * Generate the column definition SQL fragment.
     * Delegates to ColumnSQLBuilder; no SQL logic lives here.
     */
    public function generateColumnSQL(): string
    {
        return $this->sqlBuilder->buildColumnSQL($this->build());
    }
```


</details>

<a id="method-generateforeignkeysql"></a>

### `generateForeignKeySQL`

[Source line 376](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/database/creator/ColumnCreator.php#L376)

```php
public function generateForeignKeySQL(): ?string
```


Generate the FOREIGN KEY constraint clause, or null when no foreign key
is defined. Delegates to ColumnSQLBuilder.

Return expressions (including local callbacks): `$this->sqlBuilder->buildForeignKeySQL($this->build())`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
/**
     * Generate the FOREIGN KEY constraint clause, or null when no foreign key
     * is defined. Delegates to ColumnSQLBuilder.
     */
    public function generateForeignKeySQL(): ?string
    {
        return $this->sqlBuilder->buildForeignKeySQL($this->build());
    }
```


</details>

<a id="method-getname"></a>

### `getName`

[Source line 385](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/database/creator/ColumnCreator.php#L385)

```php
public function getName(): string
```


Return the column name. Used by TableWizard for registry lookups and
duplicate detection without needing to build the full definition.

Return expressions (including local callbacks): `$this->name`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
/**
     * Return the column name. Used by TableWizard for registry lookups and
     * duplicate detection without needing to build the full definition.
     */
    public function getName(): string
    {
        return $this->name;
    }
```


</details>

<a id="method-gettype"></a>

### `getType`

[Source line 394](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/database/creator/ColumnCreator.php#L394)

```php
public function getType(): string
```


Return the SQL type keyword. Used by TableWizard when recording the column
in the schema registry.

Return expressions (including local callbacks): `$this->type`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
/**
     * Return the SQL type keyword. Used by TableWizard when recording the column
     * in the schema registry.
     */
    public function getType(): string
    {
        return $this->type;
    }
```


</details>

<a id="method-make"></a>

### `make`

[Source line 404](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/database/creator/ColumnCreator.php#L404)

```php
private static function make(string $name, string $type, string $length = ''): self
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$name` | `string $name` | Named key/label selected by this API; its exact scope is shown by the implementation trace. |
| `$type` | `string $type` | Expected class/type or enum selection according to the signature. |
| `$length` | `string $length = ''` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


Centralised instance factory used by all static type methods.

Return expressions (including local callbacks): `$instance`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
// =========================================================================
    // Private helpers
    // =========================================================================

    /** Centralised instance factory used by all static type methods. */
    private static function make(string $name, string $type, string $length = ''): self
    {
        $instance         = new self();
        $instance->name   = $name;
        $instance->type   = $type;
        $instance->length = $length;
        return $instance;
    }
```


</details>

## Related types

- [database\creator\column\ColumnDefinition](Internals-Database-Creator-Column-ColumnDefinition)

- [database\creator\column\ColumnSQLBuilder](Internals-Database-Creator-Column-ColumnSQLBuilder)
