# `database\provider\DatabaseProvider`

[Core index](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Reference) · [Database and schema guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Database-And-Models)

## Purpose

Executes prepared statements through a lazily opened PDO connection and supports transactions/savepoints.

## How it works

DatabaseManager delegates SQL construction to QueryBuilder and execution to IProvider. Values are bound; identifiers are validated. SELECT caches include bindings, writes invalidate the table, JOIN reads bypass caching, and managed transactions defer invalidation until commit.

## Declaration and source

Source: [awt_src/classes/database/provider/DatabaseProvider.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/awt_src/classes/database/provider/DatabaseProvider.php) (declaration near line 25).

```php
class DatabaseProvider implements \database\interface\ITransactionalProvider
```

Related contracts and collaborators (including the parent reference where available):

- [`database\exceptions\ProviderException`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Database-Exceptions-ProviderException)
- [`database\interface\IProvider`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Database-Interface-IProvider)

## Properties, constants, and enum cases

These are members declared in this file. Inherited members are documented on the parent reference. A typed property without a declaration default is uninitialized until assigned; constructor/setup assignments may initialize it. Private/protected members are implementation details.

### `$pdo`

```php
private ?PDO $pdo = null;
```

Declared default: `null`.

Used by `connection()`. These operations describe how the state is initialized, read, or changed.

### `$transactionFrames`

```php
private static ?\WeakMap $transactionFrames = null;
```

Declared default: `null`.

Commit callbacks are shared by providers using the same PDO connection.

## Methods

Signatures are copied from PHP declarations, including visibility, parameter types/defaults, and return types. Prose describes local behavior; expandable implementation blocks preserve exact conditions. Some older PHPDoc describes historical behavior—use the shown implementation and feature guide when they differ.

### `__construct()`

There is no additional constructor body. Any constructor-promoted parameters initialize their corresponding properties.

```php
public function __construct()
```

Return contract: no explicit PHP return type.

Source PHPDoc declares: `ProviderException`. Refer to the implementation below for the actual branches.

### `connection()`

Runs the connection operation. Updates `$this->pdo`.

```php
private function connection(): PDO
```

Return contract: `PDO`.

Direct exception construction: `ProviderException`. Calls to collaborators can also propagate exceptions.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
if ($this->pdo !== null) return $this->pdo;
        global $shared;
        if (!isset($shared['DBEngine']['PDO'])) {
            $dsn = DB_TYPE . ':host=' . DB_HOSTNAME . ';dbname=' . DB_NAME;
            try {
                $shared['DBEngine']['PDO'] = new PDO($dsn, DB_USERNAME, DB_PASSWORD, [
                    PDO::ATTR_ERRMODE => PDO::ERRMODE_EXCEPTION,
                    PDO::ATTR_PERSISTENT => true,
                ]);
            } catch (PDOException $e) {
                throw new ProviderException("Default", $e);
            }
        }
        return $this->pdo = $shared['DBEngine']['PDO'];
```

</details>

### `execute()`

{@inheritdoc}
 Nulls, booleans and integers use their PDO types; other scalars use PARAM_STR. Uses `connection()`.

```php
public function execute(string $sql, array $bindings = []): PDOStatement
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $sql` | See signature for accepted type and optional default. |
| `array $bindings = []` | See signature for accepted type and optional default. |

Return contract: `PDOStatement`.

Direct exception construction: `ProviderException`. Calls to collaborators can also propagate exceptions.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$stmt = $this->connection()->prepare($sql);

        foreach ($bindings as $placeholder => $value) {
            $type = match (true) {
                $value === null => PDO::PARAM_NULL,
                is_bool($value) => PDO::PARAM_BOOL,
                is_int($value) => PDO::PARAM_INT,
                default => PDO::PARAM_STR,
            };
            $stmt->bindValue($placeholder, $value, $type);
        }

        try {
            $stmt->execute();
        } catch (PDOException $e) {
            $stmt->closeCursor();

            throw new ProviderException("Default", $e);
        }

        return $stmt;
```

</details>

### `inTransaction()`

Returns `$this->connection()->inTransaction()`.

```php
public function inTransaction(): bool
```

Return contract: `bool`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->connection()->inTransaction();
```

</details>

### `transaction()`

Runs the transaction operation. Uses `connection()`.

```php
public function transaction(callable $callback): mixed
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `callable $callback` | See signature for accepted type and optional default. |

Return contract: `mixed`.

Direct exception construction: `\LogicException`. Calls to collaborators can also propagate exceptions.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$pdo = $this->connection();
        self::$transactionFrames ??= new \WeakMap();
        $frames = self::$transactionFrames[$pdo] ?? [];
        $depth = count($frames);
        if ($depth === 0 && $pdo->inTransaction()) {
            throw new \LogicException('A transaction is already active outside the provider.');
        }
        $savepoint = 'awt_transaction_' . $depth;
        if ($depth === 0) $pdo->beginTransaction();
        else $pdo->exec('SAVEPOINT ' . $savepoint);
        $frames[] = [];
        self::$transactionFrames[$pdo] = $frames;
        try {
            $result = $callback();
            if ($depth === 0) $pdo->commit();
            else $pdo->exec('RELEASE SAVEPOINT ' . $savepoint);
        } catch (\Throwable $e) {
            if ($pdo->inTransaction()) {
                if ($depth === 0) $pdo->rollBack();
                else {
                    $pdo->exec('ROLLBACK TO SAVEPOINT ' . $savepoint);
                    $pdo->exec('RELEASE SAVEPOINT ' . $savepoint);
                }
            }
            $frames = self::$transactionFrames[$pdo];
            array_pop($frames);
            self::$transactionFrames[$pdo] = $frames;
            throw $e;
        }
        $frames = self::$transactionFrames[$pdo];
        $callbacks = array_pop($frames);
        if ($depth > 0) $frames[$depth - 1] = [...$frames[$depth - 1], ...$callbacks];
        self::$transactionFrames[$pdo] = $frames;
        // Callback failures happen after commit and must never trigger rollback.
        $failure = null;
        if ($depth === 0) foreach ($callbacks as $afterCommit) {
            try { $afterCommit(); } catch (\Throwable $e) { $failure ??= $e; }
        }
        if ($failure !== null) throw $failure;
        return $result;
```

</details>

### `afterCommit()`

Runs the afterCommit operation. Uses `connection()`.

```php
public function afterCommit(callable $callback): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `callable $callback` | See signature for accepted type and optional default. |

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$pdo = $this->connection();
        $frames = self::$transactionFrames[$pdo] ?? [];
        if ($frames === []) { $callback(); return; }
        $frames[count($frames) - 1][] = $callback;
        self::$transactionFrames[$pdo] = $frames;
```

</details>

### `lastInsertId()`

Returns `(int) $this->connection()->lastInsertId()`.

```php
public function lastInsertId(): int
```

Return contract: `int`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return (int) $this->connection()->lastInsertId();
```

</details>

## Example

The framework bootstrap supplies constants/autoloading. Variables such as $controller, $dispatcher, $db, and paths below represent dependencies already initialized by the caller.

```php
namespace database\provider;

use database\exceptions\ProviderException;
use database\interface\IProvider;
use PDO;
use PDOException;
use PDOStatement;
use RuntimeException;

// Integration helper: caller supplies the initialized component and inputs.
function useDatabaseProvider(\database\provider\DatabaseProvider $component, string $sql, array $bindings = []): void
{
    $component->execute($sql, $bindings);
}
```

For a complete feature workflow, see [Database and schema guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Database-And-Models).
