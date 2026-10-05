# `database\interface\ITransactionalProvider`

[Core index](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Reference) · [Database and schema guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Database-And-Models)

## Purpose

Defines the ITransactionalProvider contract for interchangeable implementations. Its methods specify the required operations and PHP type constraints.

## How it works

DatabaseManager delegates SQL construction to QueryBuilder and execution to IProvider. Values are bound; identifiers are validated. SELECT caches include bindings, writes invalidate the table, JOIN reads bypass caching, and managed transactions defer invalidation until commit.

## Declaration and source

Source: [awt_src/classes/database/interface/ITransactionalProvider.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/awt_src/classes/database/interface/ITransactionalProvider.php) (declaration near line 5).

```php
interface ITransactionalProvider extends IProvider
```

Related contracts and collaborators (including the parent reference where available):

- [`database\interface\IProvider`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Database-Interface-IProvider)

## Properties, constants, and enum cases

These are members declared in this file. Inherited members are documented on the parent reference. A typed property without a declaration default is uninitialized until assigned; constructor/setup assignments may initialize it. Private/protected members are implementation details.

No properties, constants, or enum cases are declared directly.

## Methods

Signatures are copied from PHP declarations, including visibility, parameter types/defaults, and return types. Prose describes local behavior; expandable implementation blocks preserve exact conditions. Some older PHPDoc describes historical behavior—use the shown implementation and feature guide when they differ.

### `transaction()`

Contract declaration: the implementation must supply this operation with the parameter and return types shown below.

```php
public function transaction(callable $callback): mixed
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `callable $callback` | See signature for accepted type and optional default. |

Return contract: `mixed`.

### `inTransaction()`

Contract declaration: the implementation must supply this operation with the parameter and return types shown below.

```php
public function inTransaction(): bool
```

Return contract: `bool`.

### `afterCommit()`

Contract declaration: the implementation must supply this operation with the parameter and return types shown below.

```php
public function afterCommit(callable $callback): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `callable $callback` | See signature for accepted type and optional default. |

Return contract: `void`.

## Example

The framework bootstrap supplies constants/autoloading. Variables such as $controller, $dispatcher, $db, and paths below represent dependencies already initialized by the caller.

```php
namespace database\interface;

// Integration helper: caller supplies the initialized component and inputs.
function useITransactionalProvider(\database\interface\ITransactionalProvider $component, callable $callback): void
{
    $component->transaction($callback);
}
```

For a complete feature workflow, see [Database and schema guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Database-And-Models).
