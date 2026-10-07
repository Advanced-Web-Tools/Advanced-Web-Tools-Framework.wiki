# runtime\exceptions\RuntimeException

[Framework Internals](Framework-Internals) · [Subsystem overview](Internals-Runtime) · [Developer guide](Developer-Guide-Runtimes)

Source: [awt_src/classes/runtime/exceptions/RuntimeException.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/runtime/exceptions/RuntimeException.php) · Snapshot `8411f4287706`.

Runtime state, package API classes, loader, executor and orchestrator have separate responsibilities. Dependency validation precedes package code and nested execution restores context.

## Imports and dependencies

```php
use runtime\enums\ERuntimeExceptionsMessage;
```


## RuntimeException

### Declaration and architectural role

```php
class RuntimeException extends \RuntimeException
```


Source description (behavioral corrections are recorded in [Known discrepancies](Documentation-Discrepancies)):

Diagnostics can be raised before a package context exists.

### Constants, enum cases, traits and properties

Declarations below preserve visibility, type, default and modifiers exactly. A typed property without an initializer remains uninitialized until its constructor or another method assigns it. Mutable fields belong to this instance unless marked `static`; readonly fields can be initialized once. Constructor-promoted properties are also listed below.

| Member | Declaration | Purpose or source contract |
| --- | --- | --- |
| Constructor-promoted | `public function __construct(string\|ERuntimeExceptionsMessage $message` | Initialized from the constructor argument; default expression is evaluated when the argument is omitted. |

### Method index

| Method | Signature |
| --- | --- |
| [__construct](#method-__construct) | `public function __construct(string\|ERuntimeExceptionsMessage $message, ?\Throwable $previous = null)` |

<a id="method-__construct"></a>

### `__construct`

[Source line 9](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/runtime/exceptions/RuntimeException.php#L9)

```php
public function __construct(string|ERuntimeExceptionsMessage $message, ?\Throwable $previous = null)
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$message` | `string\|ERuntimeExceptionsMessage $message` | Response or exception message text. |
| `$previous` | `?\Throwable $previous = null` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


Computes or delegates the operation shown below; no explicit receiver property assignment or throw occurs in this method.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function __construct(string|ERuntimeExceptionsMessage $message, ?\Throwable $previous = null)
    {
        parent::__construct($message instanceof ERuntimeExceptionsMessage ? $message->value : $message, 0, $previous);
    }
```


</details>

## Related types

- [runtime\enums\ERuntimeExceptionsMessage](Internals-Runtime-Enums-ERuntimeExceptionsMessage)
