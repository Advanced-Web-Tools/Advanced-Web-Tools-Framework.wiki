# `database\exceptions\ProviderException`

[Core index](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Reference) · [Database and schema guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Database-And-Models)

## Purpose

Reports failures in database and schema. Constructor and context details are recorded below; inherited Throwable methods retain PHP behavior.

## How it works

DatabaseManager delegates SQL construction to QueryBuilder and execution to IProvider. Values are bound; identifiers are validated. SELECT caches include bindings, writes invalidate the table, JOIN reads bypass caching, and managed transactions defer invalidation until commit.

## Declaration and source

Source: [awt_src/classes/database/exceptions/ProviderException.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/awt_src/classes/database/exceptions/ProviderException.php) (declaration near line 8).

```php
class ProviderException extends ExceptionBase
```

Related contracts and collaborators (including the parent reference where available):

- [`database\interface\IProvider`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Database-Interface-IProvider)
- [`exception\ExceptionBase`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Exception-ExceptionBase)

## Properties, constants, and enum cases

These are members declared in this file. Inherited members are documented on the parent reference. A typed property without a declaration default is uninitialized until assigned; constructor/setup assignments may initialize it. Private/protected members are implementation details.

### `$provider`

```php
private string $provider;
```

Used by `__construct()`, `buildMessage()`. These operations describe how the state is initialized, read, or changed.

## Methods

Signatures are copied from PHP declarations, including visibility, parameter types/defaults, and return types. Prose describes local behavior; expandable implementation blocks preserve exact conditions. Some older PHPDoc describes historical behavior—use the shown implementation and feature guide when they differ.

### `__construct()`

Initializes the instance and its dependencies. Constructor-promoted parameters also initialize the properties documented above.

```php
public function __construct(string $provider, ?\Throwable $previous = null)
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $provider` | See signature for accepted type and optional default. |
| `?\Throwable $previous = null` | See signature for accepted type and optional default. |

Return contract: no explicit PHP return type.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->provider = $provider;
        parent::__construct($previous);
```

</details>

### `buildMessage()`

Returns `"Database error has occurred with provider {$this->provider} within {$this->context->contextName}."`.

```php
public function buildMessage(): string
```

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return "Database error has occurred with provider {$this->provider} within {$this->context->contextName}.";
```

</details>

## Example

The framework bootstrap supplies constants/autoloading. Variables such as $controller, $dispatcher, $db, and paths below represent dependencies already initialized by the caller.

```php
namespace database\exceptions;

use database\interface\IProvider;
use exception\ExceptionBase;

// Integration helper: caller supplies the initialized component and inputs.
function useProviderException(\database\exceptions\ProviderException $component): void
{
    $component->buildMessage();
}
```

For a complete feature workflow, see [Database and schema guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Database-And-Models).
