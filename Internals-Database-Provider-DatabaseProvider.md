# database\provider\DatabaseProvider

[Framework Internals](Framework-Internals) · [Subsystem overview](Internals-Database) · [Developer guide](Developer-Guide-Database-and-Models)

Source: [awt_src/classes/database/provider/DatabaseProvider.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/database/provider/DatabaseProvider.php) · Snapshot `8411f4287706`.

DatabaseManager delegates SQL generation to QueryBuilder, execution to IProvider, and result caching to ICache. Schema builders use MySQL DDL and the framework table registry.

## Imports and dependencies

```php
use database\exceptions\ProviderException;
use database\interface\IProvider;
use PDO;
use PDOException;
use PDOStatement;
use RuntimeException;
```


## DatabaseProvider

### Declaration and architectural role

```php
class DatabaseProvider implements \database\interface\ITransactionalProvider
```


Source description (behavioral corrections are recorded in [Known discrepancies](Documentation-Discrepancies)):

DatabaseProvider

Manages the PDO connection and is the only class allowed to talk to the
database directly.  It reuses a single PDO instance stored in the global
$shared registry (the same strategy as the original DatabaseManager) so
that you never open more connections than necessary across a request.

Throws RuntimeException on connection failure instead of calling die(),
allowing calling code to handle the error gracefully.

### Constants, enum cases, traits and properties

Declarations below preserve visibility, type, default and modifiers exactly. A typed property without an initializer remains uninitialized until its constructor or another method assigns it. Mutable fields belong to this instance unless marked `static`; readonly fields can be initialized once. Constructor-promoted properties are also listed below.

| Member | Declaration | Purpose or source contract |
| --- | --- | --- |
| $pdo | `private ?PDO $pdo = null;` | Used by `connection()`. |
| $transactionFrames | `private static ?\WeakMap $transactionFrames = null;` | Commit callbacks are shared by providers using the same PDO connection. |

### Method index

| Method | Signature |
| --- | --- |
| [__construct](#method-__construct) | `public function __construct()` |
| [connection](#method-connection) | `private function connection(): PDO` |
| [execute](#method-execute) | `public function execute(string $sql, array $bindings = []): PDOStatement` |
| [inTransaction](#method-intransaction) | `public function inTransaction(): bool` |
| [transaction](#method-transaction) | `public function transaction(callable $callback): mixed` |
| [afterCommit](#method-aftercommit) | `public function afterCommit(callable $callback): void` |
| [lastInsertId](#method-lastinsertid) | `public function lastInsertId(): int` |

<a id="method-__construct"></a>

### `__construct`

[Source line 34](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/database/provider/DatabaseProvider.php#L34)

```php
public function __construct();
```


@throws ProviderException

Concrete no-op/default hook: this method performs no work. Override it where the lifecycle or extension contract calls for behavior.

<a id="method-connection"></a>

### `connection`

[Source line 36](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/database/provider/DatabaseProvider.php#L36)

```php
private function connection(): PDO
```


State writes: `$this->pdo`.

Return expressions (including local callbacks): `$this->pdo`; `$this->pdo = $shared['DBEngine']['PDO']`.

Explicit exceptions: `ProviderException`. The guards in the implementation below show when each is raised; exceptions from collaborators also propagate unless caught.

Failure handling catches `PDOException`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
private function connection(): PDO
    {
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
    }
```


</details>

<a id="method-execute"></a>

### `execute`

[Source line 60](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/database/provider/DatabaseProvider.php#L60)

```php
public function execute(string $sql, array $bindings = []): PDOStatement
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$sql` | `string $sql` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |
| `$bindings` | `array $bindings = []` | SQL placeholder/value map passed to prepared execution. |


{@inheritdoc}

Nulls, booleans and integers use their PDO types; other scalars use PARAM_STR.
@throws ProviderException

Return expressions (including local callbacks): `$stmt`.

Explicit exceptions: `ProviderException`. The guards in the implementation below show when each is raised; exceptions from collaborators also propagate unless caught.

Failure handling catches `PDOException`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
/**
     * {@inheritdoc}
     *
     * Nulls, booleans and integers use their PDO types; other scalars use PARAM_STR.
     * @throws ProviderException
     */
    public function execute(string $sql, array $bindings = []): PDOStatement
    {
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
    }
```


</details>

<a id="method-intransaction"></a>

### `inTransaction`

[Source line 85](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/database/provider/DatabaseProvider.php#L85)

```php
public function inTransaction(): bool
```


Return expressions (including local callbacks): `$this->connection()->inTransaction()`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function inTransaction(): bool { return $this->connection()->inTransaction(); }
```


</details>

<a id="method-transaction"></a>

### `transaction`

[Source line 87](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/database/provider/DatabaseProvider.php#L87)

```php
public function transaction(callable $callback): mixed
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$callback` | `callable $callback` | Synchronous callback; its result/failure follows the return/transaction trace below. |


State writes: `self::$transactionFrames`.

Return expressions (including local callbacks): `$result`.

Explicit exceptions: `\LogicException`. The guards in the implementation below show when each is raised; exceptions from collaborators also propagate unless caught.

Failure handling catches `\Throwable`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function transaction(callable $callback): mixed
    {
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
    }
```


</details>

<a id="method-aftercommit"></a>

### `afterCommit`

[Source line 131](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/database/provider/DatabaseProvider.php#L131)

```php
public function afterCommit(callable $callback): void
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$callback` | `callable $callback` | Synchronous callback; its result/failure follows the return/transaction trace below. |


Delegates to `connection()`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function afterCommit(callable $callback): void
    {
        $pdo = $this->connection();
        $frames = self::$transactionFrames[$pdo] ?? [];
        if ($frames === []) { $callback(); return; }
        $frames[count($frames) - 1][] = $callback;
        self::$transactionFrames[$pdo] = $frames;
    }
```


</details>

<a id="method-lastinsertid"></a>

### `lastInsertId`

[Source line 141](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/database/provider/DatabaseProvider.php#L141)

```php
public function lastInsertId(): int
```


{@inheritdoc}

Return expressions (including local callbacks): `(int) $this->connection()->lastInsertId()`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
/** {@inheritdoc} */
    public function lastInsertId(): int
    {
        return (int) $this->connection()->lastInsertId();
    }
```


</details>

## Related types

- [database\exceptions\ProviderException](Internals-Database-Exceptions-ProviderException)

- [database\interface\IProvider](Internals-Database-Interface-IProvider)

- [database\interface\ITransactionalProvider](Internals-Database-Interface-ITransactionalProvider)
