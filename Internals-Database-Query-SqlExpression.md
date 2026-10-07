# database\query\SqlExpression

[Framework Internals](Framework-Internals) · [Subsystem overview](Internals-Database) · [Developer guide](Developer-Guide-Database-and-Models)

Source: [awt_src/classes/database/query/SqlExpression.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/database/query/SqlExpression.php) · Snapshot `8411f4287706`.

DatabaseManager delegates SQL generation to QueryBuilder, execution to IProvider, and result caching to ICache. Schema builders use MySQL DDL and the framework table registry.

## SqlExpression

### Declaration and architectural role

```php
final readonly class SqlExpression
```


Source description (behavioral corrections are recorded in [Known discrepancies](Documentation-Discrepancies)):

Explicit supported SQL defaults; ordinary values remain bound parameters.

### Constants, enum cases, traits and properties

Declarations below preserve visibility, type, default and modifiers exactly. A typed property without an initializer remains uninitialized until its constructor or another method assigns it. Mutable fields belong to this instance unless marked `static`; readonly fields can be initialized once. Constructor-promoted properties are also listed below.

| Member | Declaration | Purpose or source contract |
| --- | --- | --- |
| $sql | `public string $sql;` | Used by `__construct()`. |
| Constructor-promoted | `public function __construct(string $sql)` | Initialized from the constructor argument; default expression is evaluated when the argument is omitted. |

### Method index

| Method | Signature |
| --- | --- |
| [__construct](#method-__construct) | `public function __construct(string $sql)` |

<a id="method-__construct"></a>

### `__construct`

[Source line 8](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/database/query/SqlExpression.php#L8)

```php
public function __construct(string $sql)
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$sql` | `string $sql` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


State writes: `$this->sql`.

Explicit exceptions: `\InvalidArgumentException`. The guards in the implementation below show when each is raised; exceptions from collaborators also propagate unless caught.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function __construct(string $sql)
    {
        $sql = strtoupper($sql);
        if (!in_array($sql, ['DEFAULT', 'CURRENT_TIMESTAMP'], true)) {
            throw new \InvalidArgumentException('Unsupported SQL expression.');
        }
        $this->sql = $sql;
    }
```


</details>
