# database\interface\IProvider

[Framework Internals](Framework-Internals) · [Subsystem overview](Internals-Database) · [Developer guide](Developer-Guide-Database-and-Models)

Source: [awt_src/classes/database/interface/IProvider.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/database/interface/IProvider.php) · Snapshot `8411f4287706`.

DatabaseManager delegates SQL generation to QueryBuilder, execution to IProvider, and result caching to ICache. Schema builders use MySQL DDL and the framework table registry.

## Imports and dependencies

```php
use PDOStatement;
```


## IProvider

### Declaration and architectural role

```php
interface IProvider
```


Source description (behavioral corrections are recorded in [Known discrepancies](Documentation-Discrepancies)):

Contract for a database execution provider.

Decouples the rest of the system from the concrete PDO implementation,
making it easy to swap drivers or inject test doubles.

### Constants, enum cases, traits and properties

No own constants, enum cases, traits or property declarations. Inherited members are documented on the parent reference page.

### Method index

| Method | Signature |
| --- | --- |
| [execute](#method-execute) | `public function execute(string $sql, array $bindings = []): PDOStatement` |
| [lastInsertId](#method-lastinsertid) | `public function lastInsertId(): int` |

<a id="method-execute"></a>

### `execute`

[Source line 23](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/database/interface/IProvider.php#L23)

```php
public function execute(string $sql, array $bindings = []): PDOStatement;
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$sql` | `string $sql` | Parameterised SQL string. |
| `$bindings` | `array $bindings = []` | Placeholder → value map. |


Prepare, bind, and execute a SQL statement.

@param string $sql      Parameterised SQL string.
@param array  $bindings Placeholder → value map.

@return PDOStatement The executed (open cursor) statement.

Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

<a id="method-lastinsertid"></a>

### `lastInsertId`

[Source line 28](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/database/interface/IProvider.php#L28)

```php
public function lastInsertId(): int;
```


Return the auto-increment ID produced by the last INSERT.

Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.
