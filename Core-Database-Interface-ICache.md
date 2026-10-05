# `database\interface\ICache`

[Core index](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Reference) · [Database and schema guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Database-And-Models)

## Purpose

Defines the ICache contract for interchangeable implementations. Its methods specify the required operations and PHP type constraints.

## How it works

DatabaseManager delegates SQL construction to QueryBuilder and execution to IProvider. Values are bound; identifiers are validated. SELECT caches include bindings, writes invalidate the table, JOIN reads bypass caching, and managed transactions defer invalidation until commit.

## Declaration and source

Source: [awt_src/classes/database/interface/ICache.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/awt_src/classes/database/interface/ICache.php) (declaration near line 13).

```php
interface ICache
```

## Properties, constants, and enum cases

These are members declared in this file. Inherited members are documented on the parent reference. A typed property without a declaration default is uninitialized until assigned; constructor/setup assignments may initialize it. Private/protected members are implementation details.

No properties, constants, or enum cases are declared directly.

## Methods

Signatures are copied from PHP declarations, including visibility, parameter types/defaults, and return types. Prose describes local behavior; expandable implementation blocks preserve exact conditions. Some older PHPDoc describes historical behavior—use the shown implementation and feature guide when they differ.

### `get()`

Contract declaration: the implementation must supply this operation with the parameter and return types shown below.

```php
public function get(string $table, string $query): array|false
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $table` | The primary table the query targets. |
| `string $query` | The opaque query cache key. |

Return contract: `array&#124;false`.

### `set()`

Contract declaration: the implementation must supply this operation with the parameter and return types shown below.

```php
public function set(string $table, string $query, array $result, array $conditions): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $table` | The primary table. |
| `string $query` | The opaque query cache key. |
| `array $result` | The rows to cache. |
| `array $conditions` | Raw column → value WHERE pairs (used for |

Return contract: `void`.

### `invalidate()`

Contract declaration: the implementation must supply this operation with the parameter and return types shown below.

```php
public function invalidate(string $table, array $cudConditions): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $table` | The table being mutated. |
| `array $cudConditions` | Raw column → value pairs from the CUD WHERE clause. |

Return contract: `void`.

### `invalidateTable()`

Contract declaration: the implementation must supply this operation with the parameter and return types shown below.

```php
public function invalidateTable(string $table): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $table` | See signature for accepted type and optional default. |

Return contract: `void`.

## Example

The framework bootstrap supplies constants/autoloading. Variables such as $controller, $dispatcher, $db, and paths below represent dependencies already initialized by the caller.

```php
namespace database\interface;

// Integration helper: caller supplies the initialized component and inputs.
function useICache(\database\interface\ICache $component, string $table, string $query): void
{
    $component->get($table, $query);
}
```

For a complete feature workflow, see [Database and schema guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Database-And-Models).
