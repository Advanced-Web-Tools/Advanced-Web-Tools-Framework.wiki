# `database\query\QueryPayload`

[Core index](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Reference) · [Database and schema guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Database-And-Models)

## Purpose

Carries SQL, bindings, primary table, and conditions from the builder to execution/caching.

## How it works

DatabaseManager delegates SQL construction to QueryBuilder and execution to IProvider. Values are bound; identifiers are validated. SELECT caches include bindings, writes invalidate the table, JOIN reads bypass caching, and managed transactions defer invalidation until commit.

## Declaration and source

Source: [awt_src/classes/database/query/QueryPayload.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/awt_src/classes/database/query/QueryPayload.php) (declaration near line 14).

```php
final class QueryPayload
```

## Properties, constants, and enum cases

These are members declared in this file. Inherited members are documented on the parent reference. A typed property without a declaration default is uninitialized until assigned; constructor/setup assignments may initialize it. Private/protected members are implementation details.

### `$sql`

```php
public readonly string $sql;
```

Constructor-promoted property: initialized from the corresponding constructor argument. A default on that argument applies when omitted.

Prepared-statement SQL string.

State supplied through construction or exposed to collaborators; no direct own-method reference is present in this file.

### `$bindings`

```php
public readonly array  $bindings;
```

Constructor-promoted property: initialized from the corresponding constructor argument. A default on that argument applies when omitted.

Placeholder → value map for PDO binding.

State supplied through construction or exposed to collaborators; no direct own-method reference is present in this file.

### `$table`

```php
public readonly string $table;
```

Constructor-promoted property: initialized from the corresponding constructor argument. A default on that argument applies when omitted.

The primary table this query targets.

State supplied through construction or exposed to collaborators; no direct own-method reference is present in this file.

### `$conditions`

```php
public readonly array  $conditions = [];
```

Declared default: `[]`.

Constructor-promoted property: initialized from the corresponding constructor argument. A default on that argument applies when omitted.

Raw column → value pairs from the WHERE clause, used by the cache layer for fine-grained invalidation.

State supplied through construction or exposed to collaborators; no direct own-method reference is present in this file.

## Methods

Signatures are copied from PHP declarations, including visibility, parameter types/defaults, and return types. Prose describes local behavior; expandable implementation blocks preserve exact conditions. Some older PHPDoc describes historical behavior—use the shown implementation and feature guide when they differ.

### `__construct()`

There is no additional constructor body. Any constructor-promoted parameters initialize their corresponding properties.

```php
public function __construct(
        public readonly string $sql,
        public readonly array  $bindings,
        public readonly string $table,
        public readonly array  $conditions = [],
    )
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `public readonly string $sql` | See signature for accepted type and optional default. |
| `public readonly array $bindings` | See signature for accepted type and optional default. |
| `public readonly string $table` | See signature for accepted type and optional default. |
| `public readonly array $conditions = []` | See signature for accepted type and optional default. |

Return contract: no explicit PHP return type.

## Example

The framework bootstrap supplies constants/autoloading. Variables such as $controller, $dispatcher, $db, and paths below represent dependencies already initialized by the caller.

```php
namespace database\query;

// Build the value/component from explicit caller-provided inputs.
function createQueryPayload(string $sql, array  $bindings, string $table, array  $conditions = []): \database\query\QueryPayload
{
    return new \database\query\QueryPayload($sql, $bindings, $table, $conditions);
}
```

For a complete feature workflow, see [Database and schema guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Database-And-Models).
