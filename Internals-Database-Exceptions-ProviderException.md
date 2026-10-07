# database\exceptions\ProviderException

[Framework Internals](Framework-Internals) · [Subsystem overview](Internals-Database) · [Developer guide](Developer-Guide-Database-and-Models)

Source: [awt_src/classes/database/exceptions/ProviderException.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/database/exceptions/ProviderException.php) · Snapshot `8411f4287706`.

DatabaseManager delegates SQL generation to QueryBuilder, execution to IProvider, and result caching to ICache. Schema builders use MySQL DDL and the framework table registry.

## Imports and dependencies

```php
use database\interface\IProvider;
use exception\ExceptionBase;
```


## ProviderException

### Declaration and architectural role

```php
class ProviderException extends ExceptionBase
```


### Constants, enum cases, traits and properties

Declarations below preserve visibility, type, default and modifiers exactly. A typed property without an initializer remains uninitialized until its constructor or another method assigns it. Mutable fields belong to this instance unless marked `static`; readonly fields can be initialized once. Constructor-promoted properties are also listed below.

| Member | Declaration | Purpose or source contract |
| --- | --- | --- |
| $provider | `private string $provider;` | Used by `__construct()`, `buildMessage()`. |
| Constructor-promoted | `public function __construct(string $provider` | Initialized from the constructor argument; default expression is evaluated when the argument is omitted. |

### Method index

| Method | Signature |
| --- | --- |
| [__construct](#method-__construct) | `public function __construct(string $provider, ?\Throwable $previous = null)` |
| [buildMessage](#method-buildmessage) | `public function buildMessage(): string` |

<a id="method-__construct"></a>

### `__construct`

[Source line 11](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/database/exceptions/ProviderException.php#L11)

```php
public function __construct(string $provider, ?\Throwable $previous = null)
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$provider` | `string $provider` | Database execution collaborator; transactions require ITransactionalProvider. |
| `$previous` | `?\Throwable $previous = null` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


State writes: `$this->provider`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function __construct(string $provider, ?\Throwable $previous = null)
    {
        $this->provider = $provider;
        parent::__construct($previous);
    }
```


</details>

<a id="method-buildmessage"></a>

### `buildMessage`

[Source line 17](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/database/exceptions/ProviderException.php#L17)

```php
public function buildMessage(): string
```


Return expressions (including local callbacks): `"Database error has occurred with provider {$this->provider} within {$this->context->contextName}."`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function buildMessage(): string
    {
        return "Database error has occurred with provider {$this->provider} within {$this->context->contextName}.";
    }
```


</details>

## Related types

- [database\interface\IProvider](Internals-Database-Interface-IProvider)

- [exception\ExceptionBase](Internals-Exception-ExceptionBase)
