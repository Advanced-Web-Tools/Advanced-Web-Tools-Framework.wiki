# database\interface\ITransactionalProvider

[Framework Internals](Framework-Internals) · [Subsystem overview](Internals-Database) · [Developer guide](Developer-Guide-Database-and-Models)

Source: [awt_src/classes/database/interface/ITransactionalProvider.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/database/interface/ITransactionalProvider.php) · Snapshot `8411f4287706`.

DatabaseManager delegates SQL generation to QueryBuilder, execution to IProvider, and result caching to ICache. Schema builders use MySQL DDL and the framework table registry.

## ITransactionalProvider

### Declaration and architectural role

```php
interface ITransactionalProvider extends IProvider
```


Source description (behavioral corrections are recorded in [Known discrepancies](Documentation-Discrepancies)):

Optional capability; existing IProvider implementations remain compatible.

### Constants, enum cases, traits and properties

No own constants, enum cases, traits or property declarations. Inherited members are documented on the parent reference page.

### Method index

| Method | Signature |
| --- | --- |
| [transaction](#method-transaction) | `public function transaction(callable $callback): mixed` |
| [inTransaction](#method-intransaction) | `public function inTransaction(): bool` |
| [afterCommit](#method-aftercommit) | `public function afterCommit(callable $callback): void` |

<a id="method-transaction"></a>

### `transaction`

[Source line 7](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/database/interface/ITransactionalProvider.php#L7)

```php
public function transaction(callable $callback): mixed;
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$callback` | `callable $callback` | Synchronous callback; its result/failure follows the return/transaction trace below. |


Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

<a id="method-intransaction"></a>

### `inTransaction`

[Source line 8](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/database/interface/ITransactionalProvider.php#L8)

```php
public function inTransaction(): bool;
```


Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

<a id="method-aftercommit"></a>

### `afterCommit`

[Source line 9](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/database/interface/ITransactionalProvider.php#L9)

```php
public function afterCommit(callable $callback): void;
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$callback` | `callable $callback` | Synchronous callback; its result/failure follows the return/transaction trace below. |


Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

## Related types

- [database\interface\IProvider](Internals-Database-Interface-IProvider)
